---
layout: post
title: "Spring Security: Multiple Logins per Account Without a Custom UserDetails Implementation"
date: 2026-12-06
description: "Store the account UUID in the standard Spring Security username column and keep logins in a separate table: several logins per account, a stable JWT subject, and the standard JdbcUserDetailsManager, without a custom UserDetails implementation."
tags: [java, spring, spring-boot, spring-security, postgresql, jdbc, oauth2, authentication]
---

**Account UUID in the standard `username` column, logins in a separate table, and one `UserDetailsService` bridge instead of a custom `UserDetails`**

Full code and tests: <https://github.com/java-backend-architecture/login-authentication-boilerplate/tree/main> (monolith with login), <https://github.com/java-backend-architecture/auth-server-boilerplate> (authorization server)

**In short.** The `username` column in the standard Spring Security schema does not have to hold a login: you can store the account UUID there and move logins (for example, email addresses) to a separate `logins` table. This lets one account have several logins, and they can be changed without touching the account itself. The key adaptation rests on one small component, the `loginUserDetailsService` bridge, which finds the account by the login a user enters. No custom `UserDetails` implementation is needed, and the standard `JdbcUserDetailsManager`, password change and authorities continue to work unchanged. The account UUID is used as the JWT subject (`sub`) instead of the login, so changing a login does not change the token subject.

## 1. The problem

In the standard JDBC schema of Spring Security, the primary key of the `users` table is called `username`, and there is no separate account identifier.

One approach is to create a separate table of surrogate keys and enrich the security context with custom code. But interfering with the standard mechanism has consequences. For example, a custom `UserDetails` used as the principal ends up in the serialized authorization attributes stored in `oauth2_authorization` when the JDBC store is used, and restoring it may require Jackson configuration. An example with mixins is covered in section 2.5 of this article (in Russian): <https://habr.com/ru/companies/nauka/articles/938970/>

There are other inconveniences:

- If the username is an email address or a phone number, this personal data ends up in the readable part of the JWT. In a signed JWT (JWS), the claims are not encrypted and are available to anyone who has the token. A stable account identifier is enough to identify the subject.
- Changing a username turns into a custom task; there is no standard mechanism for it.

## 2. The idea

Nothing in Spring's JDBC user model requires `username` to be a login typed by a person. So we can store the account UUID there and move the logins, which may contain personal data (such as email addresses or phone numbers), to a separate `logins` table.

In other words, we swap the surrogate and natural keys.

Separating a stable subject identifier from changeable sign-in identifiers is a familiar identity and access management (IAM) pattern. This article shows how to implement it using standard Spring Security components, without a custom `UserDetails` implementation.

```sql
-- Spring Security-compatible schema (PostgreSQL). username here is the account UUID
-- stored as a string. The key never changes, so ON UPDATE CASCADE is not needed.
--
-- Plain VARCHAR is case-sensitive in PostgreSQL. Case-insensitivity for logins is
-- provided by the application: logins are normalized (stripped, lower case) before
-- every insert and lookup, see Logins.normalize.
CREATE TABLE users (
    username VARCHAR(50)  NOT NULL,
    password VARCHAR(500) NOT NULL,
    enabled  BOOLEAN      NOT NULL,

    CONSTRAINT pk_users PRIMARY KEY (username)
);

CREATE TABLE authorities (
    username  VARCHAR(50) NOT NULL,
    authority VARCHAR(50) NOT NULL,

    CONSTRAINT fk_authorities_users
        FOREIGN KEY (username) REFERENCES users (username) ON DELETE CASCADE
);

CREATE UNIQUE INDEX ix_auth_username ON authorities (username, authority);

-- Logins (email, phone, etc.) -> account key.
-- An account may have several logins. Adding, removing or changing a login
-- touches only this table; the account key stays the same.
--
-- Logins are stored normalized. The application normalizes before every write;
-- the CHECK below is a safety net for writes that bypass the code (manual SQL, imports).
-- Together with the primary key it makes logins unique over the normalized value.
--
-- Notes:
--   * trim() in PostgreSQL strips spaces only, Java strip() strips all Unicode
--     whitespace, so the code stays the source of truth.
--   * lower() for non-ASCII characters depends on the database collation,
--     the code uses Locale.ROOT.
CREATE TABLE logins (
    login   VARCHAR(254) NOT NULL,
    user_id VARCHAR(50)  NOT NULL,

    CONSTRAINT pk_logins PRIMARY KEY (login),
    CONSTRAINT ck_logins_normalized CHECK (login <> '' AND login = lower(trim(login))),
    CONSTRAINT fk_logins_users
        FOREIGN KEY (user_id) REFERENCES users (username) ON DELETE CASCADE
);

CREATE INDEX ix_logins_user_id ON logins (user_id);
```

## 3. Security configuration

Instead of building our own user model, we use Spring's standard `User` class and `JdbcUserDetailsManager`, adding only a bridge: given the login a user enters, it finds the permanent account identifier.

```java
@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/login", "/register", "/error").permitAll()
                        .anyRequest().authenticated())
                .formLogin(form -> form
                        .loginPage("/login")
                        .defaultSuccessUrl("/", true))
                .build();
    }

    // Standard manager: works with the users/authorities schema as is.
    // Used for registration (createUser) and password change (changePassword).
    @Bean
    JdbcUserDetailsManager jdbcUserDetailsManager(
            DataSource dataSource,
            PasswordEncoder passwordEncoder) {

        var users = new JdbcUserDetailsManager(dataSource);

        var provider = new DaoAuthenticationProvider(users);
        provider.setPasswordEncoder(passwordEncoder);

        users.setAuthenticationManager(new ProviderManager(provider));

        return users;
    }

    // Bridge between what a person types (any of their logins) and the account key
    // (UUID in users.username). loadUserByUsername(UUID) returns a regular User whose
    // getUsername() is the UUID, so the principal name and the token "sub" are the UUID
    // and do not depend on adding, removing or changing logins.
    @Bean
    UserDetailsService loginUserDetailsService(JdbcClient jdbc, JdbcUserDetailsManager users) {
        return login -> {
            String userId = jdbc.sql("select user_id from logins where login = :login")
                    .param("login", Logins.normalize(login))
                    .query(String.class)
                    .optional()
                    .orElseThrow(() -> new UsernameNotFoundException(login));
            return users.loadUserByUsername(userId);
        };
    }

    // Two UserDetailsService beans (the manager and our bridge) cannot be resolved
    // automatically, so the provider is configured explicitly.
    @Bean
    DaoAuthenticationProvider daoAuthenticationProvider(
            @Qualifier("loginUserDetailsService") UserDetailsService loginUserDetailsService,
            PasswordEncoder passwordEncoder) {
        DaoAuthenticationProvider provider = new DaoAuthenticationProvider(loginUserDetailsService);
        provider.setPasswordEncoder(passwordEncoder);
        return provider;
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return PasswordEncoderFactories.createDelegatingPasswordEncoder();
    }
}
```

The key to the approach is the `loginUserDetailsService` bridge. We do not create our own `UserDetails`, do not rewrite `JdbcUserDetailsManager`, and do not change how authorities are stored.

## 4. Registration

The account is created by the standard manager; the key is a generated UUID. The login is stored separately, in the same transaction.

```java
@Service
@RequiredArgsConstructor
public class RegistrationService {

    private final JdbcClient jdbc;
    private final JdbcUserDetailsManager users;
    private final PasswordEncoder passwordEncoder;

    @Transactional
    public RegistrationResult register(RegistrationForm form) {
        if (!form.password().equals(form.confirmPassword())) {
            return RegistrationResult.PASSWORDS_MISMATCH;
        }

        /*Validate before anything is written, otherwise an early return would commit
        a user without a login.*/
        String normalized = Logins.normalize(form.email());
        if (normalized.isEmpty()) {
            return RegistrationResult.INVALID;
        }

        // The account key is generated here; the login is stored separately in logins.
        String userId = UUID.randomUUID().toString();

        users.createUser(User.withUsername(userId)
                .password(passwordEncoder.encode(form.password()))
                .authorities("ROLE_USER")
                .build());

        try {
            jdbc.sql("insert into logins (login, user_id) values (:login, :userId)")
                    .param("login", normalized)
                    .param("userId", userId)
                    .update();
            return RegistrationResult.OK;
        } catch (DuplicateKeyException e) {
            /*The exception is swallowed, so the rollback of the already inserted
            users/authorities rows has to be requested manually.*/
            TransactionAspectSupport.currentTransactionStatus().setRollbackOnly();
            return RegistrationResult.EMAIL_TAKEN;
        }
    }
}
```

## 5. Managing logins

```java
@Service
@RequiredArgsConstructor
public class AccountLoginsService {
    private final JdbcClient jdbc;

    public List<String> logins(String userId) {
        return jdbc.sql("select login from logins where user_id = :userId order by login")
                .param("userId", userId)
                .query(String.class)
                .list();
    }

    // The primary key on login guarantees uniqueness across all accounts.
    public AddLoginResult add(String userId, String login) {
        String normalized = Logins.normalize(login);
        if (normalized.isEmpty()) {
            return AddLoginResult.INVALID;
        }
        try {
            jdbc.sql("insert into logins (login, user_id) values (:login, :userId)")
                    .param("login", normalized)
                    .param("userId", userId)
                    .update();
            return AddLoginResult.OK;
        } catch (DuplicateKeyException e) {
            return AddLoginResult.TAKEN;
        }
    }

    // The last login cannot be removed, otherwise the account becomes unreachable.
    // The account row is locked first so concurrent removals run one after another.
    // userId comes from the session, never from the form.
    @Transactional
    public RemoveLoginResult remove(String userId, String login) {
        // Lock only: the result is not needed. The row is held until the transaction ends.
        jdbc.sql("select username from users where username = :userId for update")
                .param("userId", userId)
                .query(String.class)
                .optional();

        int deleted = jdbc.sql("""
                        delete from logins
                        where login = :login and user_id = :userId
                          and (select count(*) from logins where user_id = :userId) > 1
                        """)
                .param("login", Logins.normalize(login))
                .param("userId", userId)
                .update();
        // 0 rows: this is the last login, or the login does not belong to the account
        return deleted == 0 ? RemoveLoginResult.LAST_LOGIN : RemoveLoginResult.OK;
    }
}
```

The entered login is used only to look up the account. The account UUID becomes the principal name and is used as the JWT subject (`sub`). We manage the natural identifiers freely: we add, remove and keep several at once.

All the default Spring mechanisms continue to work as usual. For example, password change:

```java
@Service
@RequiredArgsConstructor
public class PasswordChangeService {

    private static final int MIN_LENGTH = 8;

    private final JdbcUserDetailsManager users;
    private final PasswordEncoder passwordEncoder;

    public PasswordChangeResult change(PasswordChangeForm form) {

        if (!form.newPassword().equals(form.confirmPassword())) {
            return PasswordChangeResult.PASSWORDS_MISMATCH;
        }

        if (form.newPassword().length() < MIN_LENGTH) {
            return PasswordChangeResult.TOO_SHORT;
        }

        try {
            // Standard flow: the manager takes the account (UUID) from the SecurityContext
            // and re-checks the old password through its own AuthenticationManager
            // (see SecurityConfig). It does not encode, so the new hash is built here.
            users.changePassword(
                    form.oldPassword(),
                    Objects.requireNonNull(
                            passwordEncoder.encode(form.newPassword())
                    )
            );
            return PasswordChangeResult.OK;
        } catch (BadCredentialsException e) {
            return PasswordChangeResult.WRONG_OLD_PASSWORD;
        }
    }
}
```

## 6. Authorization server

This key arrangement makes it possible to turn the application into an authorization server: it is enough to add a few standard beans to the security configuration and the standard Spring Authorization Server tables to the schema. The manager, the login bridge, the provider and the password encoder stay unchanged.

Below is only what is added to the configuration above. The `JWKSource`, `JwtDecoder` and `AuthorizationServerSettings` are provided by Spring Boot auto-configuration.

```java
// Chain 1: authorization server protocol endpoints (/oauth2/**, /.well-known/**, /userinfo).
@Bean
@Order(1)
SecurityFilterChain authorizationServerChain(HttpSecurity http) throws Exception {
    OAuth2AuthorizationServerConfigurer configurer = new OAuth2AuthorizationServerConfigurer();

    http
            .securityMatcher(configurer.getEndpointsMatcher())
            .with(configurer, as -> as.oidc(Customizer.withDefaults()))
            .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
            // Validates the access token on /userinfo.
            .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()))
            // Browser requests to /oauth2/authorize are sent to our own sign-in page.
            .exceptionHandling(ex -> ex.defaultAuthenticationEntryPointFor(
                    new LoginUrlAuthenticationEntryPoint("/login"),
                    new MediaTypeRequestMatcher(MediaType.TEXT_HTML)));

    return http.build();
}

// Chain 2: our UI (sign-in, registration, account pages). The former securityFilterChain,
// now with @Order(2) and one change: false means "after sign-in go back to the saved
// /oauth2/authorize request".
@Bean
@Order(2)
SecurityFilterChain defaultChain(HttpSecurity http) throws Exception {
    return http
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/login", "/register", "/error").permitAll()
                    .anyRequest().authenticated())
            .formLogin(form -> form
                    .loginPage("/login")
                    .defaultSuccessUrl("/", false))
            .build();
}

// Default JDBC storage: clients go to oauth2_registered_client.
@Bean
RegisteredClientRepository registeredClientRepository(JdbcTemplate jdbcTemplate) {
    return new JdbcRegisteredClientRepository(jdbcTemplate);
}

// Default JDBC storage: codes and tokens go to oauth2_authorization,
// principal_name there is the account UUID.
@Bean
OAuth2AuthorizationService authorizationService(
        JdbcTemplate jdbcTemplate,
        RegisteredClientRepository registeredClientRepository) {
    return new JdbcOAuth2AuthorizationService(jdbcTemplate, registeredClientRepository);
}
```

We get a working authorization server without any custom `UserDetails` implementations. The access and ID tokens contain `sub` = the account UUID, and `/userinfo` returns the same subject identifier, regardless of which login the user signed in with.

## 7. The cost of this approach

- An extra query at sign-in: login → UUID → user.
- `getName()` now returns the UUID, so the display name is loaded separately (for example, from `logins`).
- Registration writes to two tables (`users` and `logins`) in one transaction.
- Login normalization is the application's responsibility; the CHECK constraint in the schema is only a safety net against writes that bypass the code.
- Removing a login does not revoke tokens and sessions that have already been issued: they are bound to the account (UUID), not to the login. If revocation is needed, it requires a separate mechanism.

## 8. Conclusion

A login becomes an attribute of an account, not its identity. All sign-in methods lead to a single account with a shared password and shared authorities. The account identifier (UUID) does not change when logins are added, removed or replaced, so the rest of the system does not notice these changes. It also does not depend on where authentication happens: the model is the same in a monolith and in a separate authorization server. Spring Security does not force these concepts together: the name `username` does not oblige you to store a login in it.

The solution fits when you need a stable account identifier and several ways to sign in using standard Spring Security classes, and its cost is listed above.

Whether to enrich the security context is up to the specific application. The proposed model does not get in the way: the context can be extended with standard Spring Security means.

## 9. Code and tests

- monolith with login: <https://github.com/java-backend-architecture/login-authentication-boilerplate/tree/main>
- authorization server: <https://github.com/java-backend-architecture/auth-server-boilerplate>

Covered by tests:

- registration creates an account keyed by a UUID in the standard tables; a failed registration leaves no account without a login;
- signing in with any of the account's logins leads to the same account;
- adding and removing a login does not change the account key; the last login cannot be removed;
- the password belongs to the account, not to a login;
- `sub` = the account UUID in the access token and the ID token issued for sign-in with any login; `/userinfo` accepts the token and rejects a request without one.
