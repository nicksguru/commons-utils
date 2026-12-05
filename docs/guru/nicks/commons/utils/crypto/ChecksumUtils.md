# ChecksumUtils

`guru.nicks.commons.utils.crypto.ChecksumUtils` — module `commons-utils`.

Static utility class for content checksums and check digits: stable SHA-256 checksums over canonical (key-sorted) JSON, and single check characters projected onto arbitrary alphabets.

## Overview

- `computeJsonChecksum(Object)`: SHA-256 of the canonical JSON produced by `JsonUtils.sortObjectKeys(Object)`, Base64-encoded — deterministic for equal inputs regardless of key order.
- `null` input is treated as an empty string: no `NullPointerException`, no `null` return value.
- `computeExtendedCheckDigit(...)`: extends any integer-producing check-digit algorithm (e.g. `HashUtils.LUHN_DIGIT`, `HashUtils.DAMM_DIGIT`) to arbitrary strings and custom alphabets.
- `isValidExtendedCheckDigit(...)`: validates a payload ending with such a check character; returns `false` instead of throwing on bad payload content.
- Arguments are validated up-front (`IllegalArgumentException` on blank/invalid values).

## Quick Start

```java
import guru.nicks.commons.utils.crypto.ChecksumUtils;

import java.util.Map;

// equal objects produce equal checksums, whatever the key order was
String checksum = ChecksumUtils.computeJsonChecksum(Map.of("name", "test1", "email", "test1@example.com"));
```

## Examples

### Canonical JSON checksum

The object is serialized to JSON with keys sorted (see `JsonUtils.sortObjectKeys`), then hashed with SHA-256 and Base64-encoded.

```java
import guru.nicks.commons.utils.crypto.ChecksumUtils;

import java.util.Map;

ChecksumUtils.computeJsonChecksum(Map.of("email", "test1@example.com", "name", "test1"));
// -> "A7F47u2e+3Ap5ezlGE569UMpxCk55NPJks3ZriSjH6c="

ChecksumUtils.computeJsonChecksum(null);    // checksum of "" - null is safe
ChecksumUtils.computeJsonChecksum("test");  // -> "n4bQgYhMfWWaL+qgxVrQFaO/TxsrC4Is0V1sFbDwCgg="
```

### Check digit over a custom alphabet

Pass a check-digit algorithm as `UnaryOperator<byte[]>` (a method reference such as `HashUtils.LUHN_DIGIT::compute`) and an alphabet. The returned character always belongs to that alphabet (with rollover when the algorithm result exceeds the alphabet length).

```java
import guru.nicks.commons.utils.crypto.ChecksumUtils;
import guru.nicks.commons.utils.crypto.HashUtils;

// decimal payloads are passed to the algorithm as-is (credit-card compatibility)
char digit = ChecksumUtils.computeExtendedCheckDigit(
        "7992739871", HashUtils.LUHN_DIGIT::compute, "0123456789");
// -> '3'

// the same digit projected onto a short alphabet: 3 mod 3 = 0 -> 'a' (rollover)
char letter = ChecksumUtils.computeExtendedCheckDigit(
        "7992739871", HashUtils.LUHN_DIGIT::compute, "abc");
// -> 'a'

// non-decimal payloads are first converted to Unicode code points (decimal digits),
// so decimal-only algorithms like DAMM_DIGIT still work
char custom = ChecksumUtils.computeExtendedCheckDigit(
        "user-42", HashUtils.DAMM_DIGIT::compute, "0123456789");
```

### Validating a value with check digit

The last character of the string is treated as the checksum; everything before it is re-hashed and compared.

```java
import guru.nicks.commons.utils.crypto.ChecksumUtils;
import guru.nicks.commons.utils.crypto.HashUtils;

ChecksumUtils.isValidExtendedCheckDigit("79927398713", HashUtils.LUHN_DIGIT::compute, "0123456789");
// -> true ("7992739871" + check digit '3')

ChecksumUtils.isValidExtendedCheckDigit("79927398714", HashUtils.LUHN_DIGIT::compute, "0123456789");
// -> false (wrong checksum)

ChecksumUtils.isValidExtendedCheckDigit(null, HashUtils.LUHN_DIGIT::compute, "0123456789"); // -> false
ChecksumUtils.isValidExtendedCheckDigit("1", HashUtils.LUHN_DIGIT::compute, "0123456789");  // -> false (no room for checksum)
```

## Notes

- **DB storage**: Base64 is case-sensitive, so checksum columns must be case-sensitive too: `VARCHAR(255) COLLATE utf8mb4_bin` (MySQL) or `VARCHAR(255) COLLATE "C"` (PostgreSQL).
- `computeJsonChecksum` deliberately uses SHA-256: well optimized in Java (SIMD), FIPS-friendly. BLAKE3 (not FIPS-certified, no measured speedup) and Canonical CBOR (no performance gain) were evaluated and rejected.
- Check digits are **not crypto-grade** — they are a cheap pre-DB-validation to reduce database pressure, nothing more.
- If `algorithm` produces a decimal digit (Luhn, Damm, Verhoeff do), only the first 10 alphabet characters are effectively used, weakening the checksum for larger alphabets.
- Algorithm semantics leak through: `LUHN_DIGIT` and `ISIN_DIGIT` throw `IllegalArgumentException` on all-zero input; `DAMM_DIGIT` accepts all-zero but requires decimal-only payload. Negative algorithm results are inverted (`BigInteger.abs()`).
- `NumberFormatException` is thrown if the algorithm does not return a parseable integer string.
- All methods are `static` (Lombok `@UtilityClass`); the class is stateless and thread-safe.

## See Also

- [HashUtils](HashUtils.md) — algorithms usable as the `algorithm` argument
- [DammChecksumUtils](DammChecksumUtils.md) — full-alphabet Damm checksums (stronger than digit projection)
- [JsonUtils](../json/JsonUtils.md) — canonical JSON details behind `computeJsonChecksum`
- `guru.nicks.commons.validation.CrockfordBase32DammLongValidator` — bean-validation glue
- [ChecksumUtils.feature](../../../../../../src/test/resources/cucumber/crypto/ChecksumUtils.feature)
- [Module README](../../../../../../README.md)
