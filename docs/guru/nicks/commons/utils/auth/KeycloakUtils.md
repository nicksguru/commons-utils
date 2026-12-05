# KeycloakUtils
`guru.nicks.commons.utils.auth.KeycloakUtils` — module `commons-utils`.

Utility class for parsing Keycloak-specific JWT claims. Currently it extracts the roles embedded in a Keycloak JWT — realm-level roles (under the `realm_access` claim) and client-level roles (under `resource_access`) — and merges them into one sorted set.

## Overview
- Merges `realm_access.roles` and every client's `resource_access.<clientId>.roles` from a JWT.
- Returns `Optional<SortedSet<String>>`: a `TreeSet`, so roles are deduplicated and sorted (handy for stable logging or checksums).
- `Optional.empty()` means the JWT contained **no** Keycloak-style role container at all (not merely "no roles").
- Works with anything implementing Spring Security's `JwtClaimAccessor` — e.g. `org.springframework.security.oauth2.jwt.Jwt`.
- Blank/null role entries are silently skipped; no exceptions on unexpected claim shapes.

## Quick Start
```java
import guru.nicks.commons.utils.auth.KeycloakUtils;
import org.springframework.security.oauth2.jwt.Jwt;

// jwt is typically obtained from Spring Security's JwtAuthenticationToken
Optional<SortedSet<String>> roles = KeycloakUtils.tryParseRoles(jwt);

roles.ifPresent(sortedRoles -> checkAccess(principal, sortedRoles)); // e.g. ["admin", "inventory-reader", "user"]
```

## Examples

### Extracting roles from a Spring Security `Jwt`
Given a token with Keycloak claims like:

```json
{
  "realm_access": { "roles": ["user", "admin"] },
  "resource_access": {
    "inventory-client": { "roles": ["inventory-reader"] },
    "billing-client":   { "roles": ["admin"] }
  }
}
```

parsing yields the union of all of them:

```java
import guru.nicks.commons.utils.auth.KeycloakUtils;
import org.springframework.security.oauth2.jwt.Jwt;

Jwt jwt = Jwt.withTokenValue("token-value")
        .header("alg", "RS256")
        .claim("realm_access", Map.of("roles", List.of("user", "admin")))
        .claim("resource_access", Map.of(
                "inventory-client", Map.of("roles", List.of("inventory-reader")),
                "billing-client", Map.of("roles", List.of("admin"))))
        .build();

Optional<SortedSet<String>> roles = KeycloakUtils.tryParseRoles(jwt);
// roles.get() → ["admin", "inventory-reader", "user"] (sorted, deduplicated)
```

### Distinguishing "no Keycloak claims" from "no roles"
`Optional.empty()` signals the absence of the `realm_access` / `resource_access` containers — e.g. a token issued by a non-Keycloak provider:

```java
Optional<SortedSet<String>> roles = KeycloakUtils.tryParseRoles(jwt);

if (roles.isEmpty()) {
    // not a Keycloak-shaped token; fall back to other role sources
    return resolveRolesFromDatabase(principal);
}
// empty set here means: Keycloak claims present, but no roles assigned
return roles.get();
```

### Using claim name constants
The claim names (`realm_access`, `resource_access`, `roles`) are available via the `CustomJwtClaim` enum if you need to inspect them yourself:

```java
import guru.nicks.commons.auth.domain.CustomJwtClaim;

String realmAccessClaim = CustomJwtClaim.KEYCLOAK_REALM_ACCESS.getJwtName(); // "realm_access"
Map<String, Object> realmAccess = jwt.getClaimAsMap(realmAccessClaim);
```

## Notes
- `tryParseRoles(null)` throws `IllegalArgumentException`.
- The result is a `SortedSet` (`TreeSet`): stable iteration order, no duplicates — suitable as input for checksum computation or logging.
- Role values are read leniently: only `Map` claims with a `Collection` under `roles` are considered; non-collection values and blank entries are ignored rather than throwing.
- Duplicate roles across realm and clients are collapsed by the `TreeSet`.
- Stateless and thread-safe.
- The class is a Lombok `@UtilityClass`: call methods statically (`KeycloakUtils.tryParseRoles(...)`), never instantiate it.

## See Also
- [AuthUtils](AuthUtils.md) — Basic Auth parsing and token checksums
- [JsonUtils](../json/JsonUtils.md) — general JSON utilities
- [Module README](../../../../../../README.md)
- Cucumber tests: [KeycloakUtils.feature](../../../../../../src/test/resources/cucumber/auth/KeycloakUtils.feature)
