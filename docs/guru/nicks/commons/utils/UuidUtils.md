# UuidUtils

`guru.nicks.commons.utils.UuidUtils` — module `commons-utils`.

UUID generation and encoding helpers intended as a replacement for plain `java.util.UUID` calls: time-sortable
UUIDv7, random UUIDv4, Crockford Base32 encoding/decoding, and fast string parsing. Powered by the
[uuid-creator](https://github.com/f4b6a3/uuid-creator) library.

## Overview

- `generateUuidV7()` — time-ordered UUID (millisecond prefix + intra-millisecond counter): lexicographically
  sortable, DB-index friendly.
- `generateUuidV4()` — random UUID for IDs exposed to the public (reveals nothing about creation time).
- `encodeToCrockfordBase32(UUID)` / `decodeFromCrockfordBase32(String)` — 26-character encoding; sort order of the
  original UUID is preserved in the encoded form.
- `parse(String)` — like `UUID.fromString(String)` but faster; throws `InvalidUuidException` on bad input.
- All classes annotated with Lombok `@UtilityClass` are called statically.

## Quick Start

```java
import guru.nicks.commons.utils.UuidUtils;

import java.util.UUID;

public class OrderService {

    public String createOrder() {
        // time-sortable primary key: adjacent-in-time rows stay adjacent on disk (better index locality)
        UUID orderId = UuidUtils.generateUuidV7();

        return UuidUtils.encodeToCrockfordBase32(orderId); // 26 chars, still sortable
    }

}
```

## Examples

### Generate UUIDv7 (sortable)

```java
import guru.nicks.commons.utils.UuidUtils;

import java.util.UUID;

UUID a = UuidUtils.generateUuidV7();
UUID b = UuidUtils.generateUuidV7();
// a < b lexicographically (time prefix, then an incrementing counter within the same millisecond)
```

### Generate UUIDv4 (random, public-safe)

```java
import guru.nicks.commons.utils.UuidUtils;

import java.util.UUID;

UUID publicId = UuidUtils.generateUuidV4(); // nothing about creation time can be inferred
```

### Crockford Base32 encode / decode

```java
import guru.nicks.commons.utils.UuidUtils;

import java.util.UUID;

UUID uuid = UuidUtils.parse("f81d4fae-7dec-11d0-a765-00a0c91e6bf6");
String encoded = UuidUtils.encodeToCrockfordBase32(uuid);
// "Z0EMZBKXXG8X19V502GCJ7KBYR" - 26 alphanumeric characters, no dashes

UUID decoded = UuidUtils.decodeFromCrockfordBase32(encoded);
// same UUID as before
```

Because the encoding preserves sort order, sorting encoded UUIDv7 strings sorts them the same way as the raw UUIDs.

### Parse a UUID string

```java
import guru.nicks.commons.utils.UuidUtils;

import com.github.f4b6a3.uuid.exception.InvalidUuidException;
import java.util.UUID;

try {
    UUID uuid = UuidUtils.parse("0181be8a-e592-73d4-8504-09b220ad9b8c");
} catch (InvalidUuidException e) {
    // malformed input - same situations where UUID.fromString would throw IllegalArgumentException
}
```

## Notes

- **UUIDv7 leaks creation time.** Anyone who sees the ID can extract the millisecond timestamp of record creation — a
  potential security/business risk. Shifting the epoch with a secret delta does not help: two IDs created by the same
  party reveal the delta. For publicly visible IDs use `generateUuidV4()`.
- UUIDv7's counter starts at a random value each millisecond, so IDs from the same millisecond are still ordered.
- `decodeFromCrockfordBase32` and `parse` throw `com.github.f4b6a3.uuid.exception.InvalidUuidException` (a
  `RuntimeException`) on invalid input.
- The Crockford encoding produces uppercase, 26-character strings (verified by the Cucumber scenarios).
- Thread-safe: generation and codec calls may be made from any number of threads.

## See Also

- [TextUtils](text/TextUtils.md) — provides the Crockford Base32 alphabet used by the codec
- `guru.nicks.commons.sortableid.TimeSortableId` — composite time-sortable IDs built on similar ideas
- [Module README](../../../../../README.md)
- [UuidUtils.feature](../../../../../src/test/resources/cucumber/UuidUtils.feature) — BDD scenarios (version checks,
  round-trip encoding, sort-order preservation)
