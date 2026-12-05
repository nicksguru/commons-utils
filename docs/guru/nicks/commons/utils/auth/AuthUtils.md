# AuthUtils
`guru.nicks.commons.utils.auth.AuthUtils` — module `commons-utils`.

Static utility class for small auth-related tasks: parsing HTTP `Authorization: Basic ...` headers and computing a collision-resistant checksum of access tokens (e.g. JWTs). Reach for it when you need to turn a Basic Auth header into credentials, or when you need a stable, short identifier for a token (e.g. to track blocked tokens or log them without storing the token itself).

## Overview
- `calculateAccessTokenChecksum(...)` — deterministic checksum combining SHA-256 and XXHash64, so a hash collision in one algorithm is not matched by the other.
- `parseBasicAuthHeader(...)` — decodes a `Basic` header into a `BasicAuthCredentials` (username + password), RFC 7617-compliant (password may contain `:`).
- `BEARER_AUTH_TYPE` / `BEARER_AUTH_PREFIX` constants (`"Bearer"` / `"Bearer "`) for building `Authorization` header values.
- All arguments are validated with the project's `ValiDsl` checks; failures throw standard runtime exceptions.
- Stateless and thread-safe.

## Quick Start
```java
import guru.nicks.commons.auth.domain.BasicAuthCredentials;
import guru.nicks.commons.utils.auth.AuthUtils;

// Parse an inbound Authorization header
BasicAuthCredentials creds = AuthUtils.parseBasicAuthHeader("Basic dXNlcjpwYXNz"); // "user:pass"
String username = creds.getUsername();
String password = creds.getPassword();

// Fingerprint a token (e.g. for a blocked-token lookup)
String checksum = AuthUtils.calculateAccessTokenChecksum(accessToken);
```

## Examples

### Parsing a Basic Auth header
The header must start with the `Basic ` prefix followed by Base64-encoded `username:password`. Returns a `BasicAuthCredentials` object:

```java
import guru.nicks.commons.auth.domain.BasicAuthCredentials;
import guru.nicks.commons.utils.auth.AuthUtils;

String header = "Basic dXNlcjpwYXNz"; // what you get from HttpServletRequest.getHeader("Authorization")

BasicAuthCredentials creds = AuthUtils.parseBasicAuthHeader(header);

if (creds.hasUsername() && creds.hasPassword()) {
    authenticate(creds.getUsername(), creds.getPassword());
}
```

`BasicAuthCredentials` can also produce the header value again (`creds.convertToHeaderValue()`), so round-tripping works.

### Passwords containing colons
Per RFC 7617, the split happens at the **first** colon only — everything after it is the password:

```java
// "dXNlcjpwQHNzczp3b3Jk" is Base64 of "user:p@ss:word" — password is "p@ss:word", not "p@ss"
BasicAuthCredentials creds = AuthUtils.parseBasicAuthHeader("Basic dXNlcjpwQHNzczp3b3Jk");
```

### Calculating an access token checksum
The result is a single string of the form `sha256[<hex>]_xxh64[<hex>]`. It is stable across JVM runs and intended to identify tokens without storing them (e.g. in a blocked-tokens cache):

```java
import guru.nicks.commons.utils.auth.AuthUtils;

String checksum = AuthUtils.calculateAccessTokenChecksum(accessTokenValue);
// format: sha256[<64 hex chars>]_xxh64[<16 hex chars>]

if (blockedTokenChecksums.contains(checksum)) {
    throw new AccessDeniedException("Token is blocked");
}
```

### Bearer header constants
Build `Authorization` values without hand-typing the scheme:

```java
import guru.nicks.commons.utils.auth.AuthUtils;

String authHeader = AuthUtils.BEARER_AUTH_PREFIX + accessToken; // "Bearer <token>"
```

## Notes
- `calculateAccessTokenChecksum(null)` throws `NullPointerException`; blank/whitespace-only input throws `IllegalArgumentException`.
- `parseBasicAuthHeader(...)` throws `IllegalArgumentException` if the header is blank, does not start with `Basic `, or is not valid Base64 (`java.util.Base64` decoder).
- The checksum format deliberately avoids `=`, `:` and other special characters because it is also used inside JMX bean search strings — do not change the format if you rely on that.
- The dual SHA-256 + XXHash64 combination exists to prevent collisions when denying blocked tokens; XXHash64 alone is fast but not cryptographic-grade.
- The class is a Lombok `@UtilityClass`: call methods statically (`AuthUtils.parseBasicAuthHeader(...)`), never instantiate it.

## See Also
- [KeycloakUtils](KeycloakUtils.md) — Keycloak-specific JWT claim parsing
- [Module README](../../../../../../README.md)
- Cucumber tests: [AuthUtils.feature](../../../../../../src/test/resources/cucumber/auth/AuthUtils.feature)
