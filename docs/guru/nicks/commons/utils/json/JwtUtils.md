# JwtUtils

`guru.nicks.commons.utils.json.JwtUtils` — module `commons-utils`.

Static utility class for reading identity-related values out of JWT claims (user ID, username, authorities, locale, audience) and for creating self-verified signed JWTs. Works with any Spring Security `JwtClaimAccessor` implementation.

## Overview

- `retrieveUserId(...)`: subject claim, optionally prefixed by the JWT provider's `customUserIdPrefix` (e.g. `google_`), paired with the resolved `JwtProvider`.
- `retrieveUsername(...)`: first non-blank value among `preferred_username` and `username`.
- `retrieveAuthorities(...)`: parses Keycloak roles or Cognito `cognito:groups` from array- or comma-separated claims; returns an empty set for foreign (external) providers — a deliberate trust boundary.
- `retrieveUserLocale(...)`: parses the `locale` claim, cached, falls back to `DEFAULT_USER_LOCALE` (`Locale.US`).
- `retrieveAzpOrAud(...)`: `azp` claim (set for `grant_type=client_credentials`) or `aud` audience.
- `createSignedJwt(...)`: signs a JWT and verifies the signature with the given RSA key before returning it.
- All claim errors surface as Spring Security `BadJwtException` / `JwtException`; missing arguments raise `IllegalArgumentException`.

## Quick Start

```java
import guru.nicks.commons.utils.json.JwtUtils;
import org.apache.commons.lang3.tuple.Pair;
import org.springframework.security.oauth2.jwt.Jwt;
import org.springframework.security.core.context.SecurityContextHolder;

import java.util.Locale;
import java.util.Set;

Jwt jwt = (Jwt) SecurityContextHolder.getContext().getAuthentication().getPrincipal();

Pair<String, guru.nicks.commons.auth.domain.JwtProvider> userId = JwtUtils.retrieveUserId(jwt);
Set<String> authorities = JwtUtils.retrieveAuthorities(jwt, userId.getRight());
Locale locale = JwtUtils.retrieveUserLocale(jwt);
```

## Examples

### Reading the user ID with `retrieveUserId(JwtClaimAccessor)`

Returns the `sub` claim prefixed (if the issuer matches a known `JwtProvider`) plus the provider itself; `Pair.getRight()` is `null` for local tokens. Throws `BadJwtException` when the subject is missing, blank, or malformed.

```java
import guru.nicks.commons.auth.domain.JwtProvider;
import guru.nicks.commons.utils.json.JwtUtils;
import org.apache.commons.lang3.tuple.Pair;
import org.springframework.security.oauth2.jwt.JwtClaimAccessor;

Pair<String, JwtProvider> result = JwtUtils.retrieveUserId(jwt);

String userId = result.getLeft();        // e.g. "google_1234567890" for Google-issued tokens,
                                         // plain "sub" value for local tokens
JwtProvider provider = result.getRight(); // JwtProvider.GOOGLE or null (local)
```

### Reading the username with `retrieveUsername(JwtClaimAccessor)`

Tries the `preferred_username` claim first, then `username`; blank or invalid values are skipped.

```java
import guru.nicks.commons.utils.json.JwtUtils;

import java.util.Optional;

String username = JwtUtils.retrieveUsername(jwt).orElse("anonymous");
```

### Reading authorities with `retrieveAuthorities(JwtClaimAccessor, JwtProvider)`

Accepts array claims or comma-separated strings and returns unique values. Pass the provider resolved by `retrieveUserId`: for non-null (foreign) providers the method deliberately returns an empty set — authorities from external tokens are not trusted. Values are taken as-is, without validation.

```java
import guru.nicks.commons.auth.domain.JwtProvider;
import guru.nicks.commons.utils.json.JwtUtils;

import java.util.Set;

// local token (jwtProvider == null): parses Keycloak realm/resource roles,
// then 'cognito:groups', else empty set
Set<String> localAuthorities = JwtUtils.retrieveAuthorities(jwt, null);

// foreign token: always empty - do not trust authorities from external providers
Set<String> foreignAuthorities = JwtUtils.retrieveAuthorities(jwt, JwtProvider.GOOGLE);
```

### Reading the user locale with `retrieveUserLocale(JwtClaimAccessor)`

Parses the `locale` claim (`LocaleUtils.toLocale`); a missing or malformed claim falls back to `DEFAULT_USER_LOCALE` (`Locale.US`). Parse results are cached, so repeated calls are cheap.

```java
import guru.nicks.commons.utils.json.JwtUtils;

import java.util.Locale;

Locale locale = JwtUtils.retrieveUserLocale(jwt); // never null
Locale fallback = JwtUtils.DEFAULT_USER_LOCALE;   // Locale.US, public constant
```

### Reading AZP or AUD with `retrieveAzpOrAud(JwtClaimAccessor)`

Returns the authorized-party claim (`azp`) if present — it is set for `grant_type=client_credentials` (programmatic server-to-server clients) — otherwise the audience (`aud`). Both single strings and arrays are handled.

```java
import guru.nicks.commons.utils.json.JwtUtils;

import java.util.Set;

Set<String> azpOrAud = JwtUtils.retrieveAzpOrAud(jwt); // never null
```

### Reading any claim as a collection with `getClaimAsCollection(JwtClaimAccessor, String)`

Normalizes a claim to a collection: collections pass through, scalars become a single-element list, missing claims become an empty list.

```java
import guru.nicks.commons.utils.json.JwtUtils;
import org.springframework.security.oauth2.jwt.JwtClaimNames;

import java.util.Collection;

Collection<?> audiences = JwtUtils.getClaimAsCollection(jwt, JwtClaimNames.AUD);
```

### Creating a signed JWT with `createSignedJwt(JWSHeader, JWSSigner, JWTClaimsSet, RSAKey)`

Signs the JWT and immediately verifies the signature with the given RSA key to catch broken key/signer configurations early. Throws `JwtException` if signing or verification fails.

```java
import com.nimbusds.jose.JWSAlgorithm;
import com.nimbusds.jose.JWSHeader;
import com.nimbusds.jose.crypto.RSASSASigner;
import com.nimbusds.jose.jwk.KeyUse;
import com.nimbusds.jose.jwk.RSAKey;
import com.nimbusds.jose.jwk.gen.RSAKeyGenerator;
import com.nimbusds.jwt.JWTClaimsSet;
import com.nimbusds.jwt.SignedJWT;
import guru.nicks.commons.utils.json.JwtUtils;

import java.time.Duration;
import java.time.Instant;
import java.util.Date;
import java.util.UUID;

// generate or load an RSA key (JWK form; generate() throws JOSEException)
RSAKey rsaJwk = new RSAKeyGenerator(2048)
        .keyID(UUID.randomUUID().toString())
        .keyUse(KeyUse.SIGNATURE)
        .generate();

var header = new JWSHeader.Builder(JWSAlgorithm.RS256)
        .keyID(rsaJwk.getKeyID())
        .build();
var claims = new JWTClaimsSet.Builder()
        .subject("user-123")
        .issuer("https://my-application.example.com")
        .expirationTime(Date.from(Instant.now().plus(Duration.ofMinutes(10))))
        .claim("preferred_username", "john.doe")
        .build();

SignedJWT jwt = JwtUtils.createSignedJwt(
        header,
        new RSASSASigner(rsaJwk.toRSAPrivateKey()), // signer
        claims,
        rsaJwk);                                    // same key verifies the signature

String serialized = jwt.serialize();
```

## Notes

- **Trust boundary**: `retrieveAuthorities(jwt, jwtProvider)` returns an empty set whenever `jwtProvider != null` — authorities found in tokens issued by external providers (Google, etc.) are never trusted. Only pass `null` for local tokens.
- **User ID prefixing**: for known issuers (see `JwtProvider.findByJwtIssuer`), the subject gets a provider-specific prefix (e.g. `google_`) so IDs from different origins cannot collide. Tokens proxied through Keycloak lose their original issuer and are treated as local.
- **Subject validation**: subjects longer than 255 chars or containing line breaks, NUL bytes, or leading/trailing whitespace are rejected with `BadJwtException` in `retrieveUserId`.
- **Locale caching**: `retrieveUserLocale` caches parsed locales in a bounded Caffeine cache (max 50 entries, 1 hour expire-after-access); malformed claims log a warning and fall back to `Locale.US`.
- **Null handling**: all methods require a non-null `JwtClaimAccessor` (`IllegalArgumentException` otherwise); value-returning methods never return `null` — they use `Optional` or fall back to defaults.

## See Also

- [JsonUtils](JsonUtils.md), [JwkUtils](JwkUtils.md)
- `guru.nicks.commons.auth.domain.JwtProvider` — issuer-to-provider mapping used by `retrieveUserId`
- [Module README](../../../../../../README.md)
- Cucumber tests: [JwtUtils.feature](../../../../../../src/test/resources/cucumber/json/JwtUtils.feature)
