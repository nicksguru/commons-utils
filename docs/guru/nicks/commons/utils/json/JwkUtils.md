# JwkUtils

`guru.nicks.commons.utils.json.JwkUtils` — module `commons-utils`.

Static utility class for working with JWK / JWKS (JSON Web Key Sets, RFC 7517): fetching and caching keys from auth providers, extracting RSA public keys, building JWT decoders, and converting PEM key material to JWKs.

## Overview

- `fetchJwkSet(...)`: downloads a JWKS endpoint, validates it, and honors the `Cache-Control` header (e.g. from Google) to compute a `JwkInfo` expiration date.
- `extractPublicKeys(...)`: extracts RSA public keys from a `JwkInfo`, stripping private key parts via `toPublicJWKSet()`.
- `createJwtDecoder(...)`: builds a Spring Security `JwtDecoder` that verifies signatures with a given RSA public key.
- `findSmallestExpirationDate(...)`: earliest expiration across a collection of `JwkInfo` objects (e.g. to schedule a keys refresh).
- `parsePemToJwk(...)`: converts a PEM-encoded key pair to a Nimbus `JWK`.
- All failures (`JOSEException`, `RestClientException`, parse errors) are wrapped in Spring Security's `JwtException` for uniform handling.

## Quick Start

```java
import guru.nicks.commons.auth.domain.JwkInfo;
import guru.nicks.commons.utils.json.JwkUtils;
import org.springframework.security.oauth2.jwt.JwtDecoder;
import org.springframework.web.client.RestClient;

import java.security.interfaces.RSAPublicKey;
import java.util.List;

RestClient restClient = RestClient.create();
JwkInfo jwkInfo = JwkUtils.fetchJwkSet(
        "google", "https://www.googleapis.com/oauth2/v3/certs", restClient);

List<RSAPublicKey> publicKeys = JwkUtils.extractPublicKeys(jwkInfo);
JwtDecoder decoder = JwkUtils.createJwtDecoder(publicKeys.get(0));
```

## Examples

### Fetching a JWK set with `fetchJwkSet(String, String, RestClient)`

Performs an HTTP GET, parses the body as a `JWKSet`, and assigns `JwkInfo.getExpirationDate()` from the `Cache-Control` `max-age` directive. Blank bodies, unparseable JSON, or key-less sets throw `JwtException`.

```java
import guru.nicks.commons.auth.domain.JwkInfo;
import guru.nicks.commons.utils.json.JwkUtils;
import org.springframework.web.client.RestClient;

RestClient restClient = RestClient.create();
JwkInfo jwkInfo = JwkUtils.fetchJwkSet(
        "google",                                    // authProviderId: label stored in JwkInfo
        "https://www.googleapis.com/oauth2/v3/certs", // JWKS endpoint
        restClient);

jwkInfo.getAuthProviderId();  // "google"
jwkInfo.getKeys();            // com.nimbusds.jose.jwk.JWKSet
jwkInfo.getExpirationDate();  // Instant.now() + max-age, or null if the header is missing/negative
```

### Extracting RSA public keys with `extractPublicKeys(JwkInfo)`

Returns one `RSAPublicKey` per key in the set. Private parts are stripped (`toPublicJWKSet()`); a key that is not a valid RSA key raises `JwtException`.

```java
import guru.nicks.commons.auth.domain.JwkInfo;
import guru.nicks.commons.utils.json.JwkUtils;

import java.security.interfaces.RSAPublicKey;
import java.util.List;

List<RSAPublicKey> publicKeys = JwkUtils.extractPublicKeys(jwkInfo);
publicKeys.forEach(key -> System.out.println(key.getAlgorithm())); // e.g. "RSA"
```

### Creating a JWT decoder with `createJwtDecoder(RSAPublicKey)`

Builds a `NimbusJwtDecoder` for the given public key. Keys whose `getAlgorithm()` reports plain `"RSA"` are treated as `RS256`; otherwise the algorithm name is mapped to a `SignatureAlgorithm` value.

```java
import guru.nicks.commons.utils.json.JwkUtils;
import org.springframework.security.oauth2.jwt.JwtDecoder;

import java.security.interfaces.RSAPublicKey;

JwtDecoder decoder = JwkUtils.createJwtDecoder(publicKey);
org.springframework.security.oauth2.jwt.Jwt jwt = decoder.decode(tokenString);
```

### Scheduling a refresh with `findSmallestExpirationDate(Collection)`

Returns the smallest non-null `JwkInfo.getExpirationDate()` in the collection — it may already be in the past, signaling that keys must be re-fetched immediately. `Optional.empty()` means no key carries an expiration date.

```java
import guru.nicks.commons.auth.domain.JwkInfo;
import guru.nicks.commons.utils.json.JwkUtils;

import java.time.Instant;
import java.util.List;

List<JwkInfo> cachedKeys = List.of(googleKeys, auth0Keys);
Instant earliestExpiry = JwkUtils.findSmallestExpirationDate(cachedKeys).orElse(null);
// null -> keys never expire; otherwise re-fetch JWKS when this instant is reached
```

### Converting PEM to JWK with `parsePemToJwk(String)`

Accepts PEM-encoded key material (formatting is normalized first via `PemUtils.fixPem`). Use `JWK.toPublicJWK()` before persisting or sharing the result if the private part is not needed.

```java
import com.nimbusds.jose.jwk.JWK;
import guru.nicks.commons.utils.json.JwkUtils;

JWK jwk = JwkUtils.parsePemToJwk(pemKeyPair);
JWK publicOnly = jwk.toPublicJWK(); // strip the private key when it's not needed
```

## Notes

- **Security**: `fetchJwkSet` trusts the JWKS endpoint; only pass URLs of trusted auth providers. `extractPublicKeys` intentionally works on the *public* JWK set, but `parsePemToJwk` returns a JWK that may contain the private key — call `toPublicJWK()` before exposing it.
- **Expiration**: `JwkInfo.getExpirationDate()` is `null` when the server sends no `Cache-Control` header or `max-age < 0` (keys never expire). An unparseable header is logged and treated as "never expires".
- **Key type**: `extractPublicKeys` only supports RSA keys; EC or oct keys cause a `JwtException`.
- **Error model**: all HTTP, parsing, and conversion failures surface as Spring Security `JwtException` (with the original cause attached), so callers need a single catch clause.
- Arguments are validated (`null`/blank checks) and rejected with `IllegalArgumentException`.

## See Also

- [JsonUtils](JsonUtils.md), [JwtUtils](JwtUtils.md)
- `guru.nicks.commons.auth.domain.JwkInfo` — the domain object returned by `fetchJwkSet`
- [Module README](../../../../../../README.md)
- Cucumber tests: [JwkUtils.feature](../../../../../../src/test/resources/cucumber/json/JwkUtils.feature)
