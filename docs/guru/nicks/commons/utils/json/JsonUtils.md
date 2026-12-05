# JsonUtils

`guru.nicks.commons.utils.json.JsonUtils` — module `commons-utils`.

Static utility class for producing **canonical JSON** (deterministic output for checksums, cache keys, and diffing) and for **masking sensitive fields** before logging JSON payloads.

## Overview

- `sortObjectKeys(...)`: serializes any object to JSON with object keys sorted alphabetically, `Set` elements sorted, and `BigDecimal` values normalized — two equal inputs always produce byte-identical output.
- Scalars (`String`, `Number`, `Boolean`, `Character`, primitives) are returned via `toString()`; `null` returns `null`.
- `maskSensitiveJsonFields(...)`: replaces values of fields whose names look sensitive (username, mail, phone, passw, card, token, etc.) with `**MASKED**`.
- Overloads accept `String` or `byte[]` (UTF-8).
- Dates serialize as ISO-8601 (`JavaTimeModule` registered, `WRITE_DATES_AS_TIMESTAMPS` disabled).
- Stateless and thread-safe: the internal `ObjectMapper` is a shared, immutable singleton.

## Quick Start

```java
import guru.nicks.commons.utils.json.JsonUtils;

import java.util.Map;

String canonical = JsonUtils.sortObjectKeys(Map.of("zip", 123, "name", "Anna"));
// -> {"name":"Anna","zip":123}  (keys sorted alphabetically)

String safeForLogs = JsonUtils.maskSensitiveJsonFields(
        "{\"username\":\"john\",\"password\":\"s3cret\",\"age\":30}");
// -> {"username":**MASKED**,"password":**MASKED**,"age":30}
```

## Examples

### Canonical JSON with `sortObjectKeys(Object)`

Object keys are sorted in a single serialization pass; arrays keep their order, only object keys are reordered.

```java
import guru.nicks.commons.utils.json.JsonUtils;

import java.util.Map;

String json = JsonUtils.sortObjectKeys(Map.of("lastName", "Doe", "firstName", "John"));
// -> {"firstName":"John","lastName":"Doe"}
```

### Equal sets produce identical output

A top-level non-sorted `Set` is converted to a `TreeSet`, and sets nested in POJO fields / map values are sorted by a registered serializer. Elements must be mutually `Comparable`, otherwise a `ClassCastException` is thrown.

```java
import guru.nicks.commons.utils.json.JsonUtils;

import java.util.LinkedHashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

var first = new LinkedHashSet<String>(List.of("cherry", "apple", "banana"));
var second = Set.copyOf(List.of("banana", "cherry", "apple")); // different iteration order

JsonUtils.sortObjectKeys(first);  // ["apple","banana","cherry"]
JsonUtils.sortObjectKeys(second); // identical output -> stable cache keys / checksums

String a = JsonUtils.sortObjectKeys(Map.of("tags", first));
String b = JsonUtils.sortObjectKeys(Map.of("tags", second));
// a.equals(b) == true
```

### Nested sets and `BigDecimal` normalization

Nested sets are sorted too; `BigDecimal` values lose trailing zeros and any zero collapses to plain `0`.

```java
import guru.nicks.commons.utils.json.JsonUtils;

import java.math.BigDecimal;
import java.util.LinkedHashSet;
import java.util.List;

record User(String name, java.util.Set<String> roles, BigDecimal balance) {}

String json = JsonUtils.sortObjectKeys(new User("Ann",
        new LinkedHashSet<>(List.of("admin", "user")),
        new BigDecimal("100.500")));
// -> {"balance":100.5,"name":"Ann","roles":["admin","user"]}
```

### Scalars and `null`

Scalars are returned as their `toString()` representation; `null` input yields `null` output.

```java
JsonUtils.sortObjectKeys(42);    // "42"
JsonUtils.sortObjectKeys(true);  // "true"
JsonUtils.sortObjectKeys("hi");  // "hi"
JsonUtils.sortObjectKeys(null);  // null
```

### Masking sensitive fields

Field names matching sensitive substrings (case-insensitive: `username`, `mail`, `birth`, `phone`, `passw`, `card`, `tok`, ...) have their values replaced by `**MASKED**`. Non-sensitive fields (`age`, `someNumber`, ...) are kept intact.

```java
import guru.nicks.commons.utils.json.JsonUtils;

String masked = JsonUtils.maskSensitiveJsonFields(
        "{\"username\":\"john.doe\",\"email\":\"john@example.com\",\"age\":30,\"isActive\":true}");
// -> {"username":**MASKED**,"email":**MASKED**,"age":30,"isActive":true}
```

### Masking a `byte[]` payload

Convenience overload for raw bytes (e.g. an HTTP response body). Returns `null` for `null` or empty arrays.

```java
import guru.nicks.commons.utils.json.JsonUtils;

import java.nio.charset.StandardCharsets;

byte[] payload = "{\"password\":\"s3cret\"}".getBytes(StandardCharsets.UTF_8);
String masked = JsonUtils.maskSensitiveJsonFields(payload);
// -> {"password":**MASKED**}
```

## Notes

- **Masked output is NOT valid JSON**: masked values lose their surrounding quotes (booleans/numbers never had them), so don't feed the result back to a JSON parser — it is meant for logs only.
- Masking is regex-based on field *name substrings*; it is a best-effort filter, not a guarantee. Review the substring list before relying on it for new field names.
- `sortObjectKeys` throws `IllegalArgumentException` on serialization failure and `ClassCastException` if an unsorted set contains non-comparable elements.
- Sets inside the input are converted to sorted form for serialization only — the original objects are never mutated.
- Empty/blank input: `maskSensitiveJsonFields(String)` returns the argument as-is (blank strings pass through); the `byte[]` overload returns `null` for `null`/empty input.

## See Also

- [JwkUtils](JwkUtils.md), [JwtUtils](JwtUtils.md)
- [Module README](../../../../../../README.md)
- Cucumber tests: [JsonUtils.feature](../../../../../../src/test/resources/cucumber/json/JsonUtils.feature)
