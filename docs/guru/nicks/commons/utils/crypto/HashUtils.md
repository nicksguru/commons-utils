# HashUtils

`guru.nicks.commons.utils.crypto.HashUtils` — module `commons-utils`.

An enum acting as a uniform interface over hash algorithms (fast non-crypto, crypto-grade) and check-digit algorithms. Produces raw bytes or lowercase hex strings.

## Overview

- Crypto-grade: `SHA_256` (fixed 32 bytes), `SHA3_256` (truncatable to any length 1..32), both via BouncyCastle/Commons codec.
- Non-crypto but very fast: `XXHASH3` (fixed 8 bytes) — good for cache keys and dedup, **not** resistant to adversarial collisions.
- Check digits (result is one byte holding a decimal digit): `LUHN_DIGIT`, `ISIN_DIGIT`, `VERHOEFF_DIGIT`, `DAMM_DIGIT`.
- API: `compute(byte[])`, `compute(byte[], int hashLengthBytes)`, plus `computeHex(...)` variants; `getMaxHashLengthBytes()` / `getDefaultHashLengthBytes()` for introspection.
- Constant instances — enums are immutable and thread-safe (the shared xxHash3 function is stateless; the SHA3 sponge is created per call).
- Pairs with `ChecksumUtils.computeExtendedCheckDigit(...)` via a `::compute` method reference.

## Quick Start

```java
import guru.nicks.commons.utils.crypto.HashUtils;

import java.nio.charset.StandardCharsets;

byte[] data = "test data".getBytes(StandardCharsets.UTF_8);

String hexDigest = HashUtils.SHA_256.computeHex(data);  // 64 lowercase hex chars
byte[] fastHash = HashUtils.XXHASH3.compute(data);      // 8 bytes, very fast
```

## Examples

### Crypto-grade digests

`SHA_256` only accepts its full length (32 bytes). `SHA3_256` is the only truncatable algorithm: any length from 1 to 32 bytes, always computed from SHA3-256 (never SHA3-512, whose output is not a prefix — kept consistent by design).

```java
import guru.nicks.commons.utils.crypto.HashUtils;

import java.nio.charset.StandardCharsets;

byte[] data = "test data".getBytes(StandardCharsets.UTF_8);

HashUtils.SHA_256.computeHex(data);        // 32 bytes as 64 hex chars
HashUtils.SHA3_256.computeHex(data);       // default: 32 bytes
HashUtils.SHA3_256.computeHex(data, 16);   // truncated to 16 bytes (32 hex chars)
HashUtils.SHA3_256.computeHex(data, 128);  // IllegalArgumentException (max is 32)
```

### Fast non-crypto hashing

xxHash3 in 64-bit mode: excellent speed, randomness, and dispersion — but given a hash value, a colliding input can be generated algorithmically, without brute force. Converting the result to a native `long` may yield a negative value.

```java
import com.google.common.primitives.Longs;
import guru.nicks.commons.utils.crypto.HashUtils;

import java.nio.charset.StandardCharsets;

byte[] hash = HashUtils.XXHASH3.compute("test data".getBytes(StandardCharsets.UTF_8)); // 8 bytes
Long asLong = Longs.fromByteArray(hash);  // may be negative - fine for keys, not for display
```

### Check digits

The digit algorithms return exactly 1 byte holding a decimal digit — decode as a UTF-8 string to read it. Luhn/ISIN reject all-zero input (all modulo-based algorithms do); Verhoeff and Damm tolerate it.

```java
import guru.nicks.commons.utils.crypto.HashUtils;

import java.nio.charset.StandardCharsets;

String luhn = new String(HashUtils.LUHN_DIGIT.compute("7992739871".getBytes(StandardCharsets.UTF_8)),
        StandardCharsets.UTF_8);          // -> "3"

String verhoeff = new String(HashUtils.VERHOEFF_DIGIT.compute("236".getBytes(StandardCharsets.UTF_8)),
        StandardCharsets.UTF_8);          // -> "3"

new String(HashUtils.VERHOEFF_DIGIT.compute("0000".getBytes(StandardCharsets.UTF_8)),
        StandardCharsets.UTF_8);          // -> "7" (all-zero input is OK)

HashUtils.LUHN_DIGIT.compute("000000".getBytes(StandardCharsets.UTF_8)); // IllegalArgumentException (all-zero)
```

### Check-digit algorithm notes

```java
import guru.nicks.commons.utils.crypto.HashUtils;

import java.nio.charset.StandardCharsets;

// LUHN_DIGIT: decimal strings only (credit-card style); blank/all-zero/non-numeric -> IllegalArgumentException
// ISIN_DIGIT: alphanumeric strings; A=0, B=1, ..., Z=35
//             WARNING: lowercase letters are treated as uppercase (Character.getNumericValue)
// VERHOEFF_DIGIT: decimal strings only; catches more errors than Luhn, tolerates all-zero
// DAMM_DIGIT: decimal strings only; tolerates all-zero; delegates to DammChecksumUtils.DECIMAL

// pass the ISIN body WITHOUT its check digit (11 chars)
String isin = new String(HashUtils.ISIN_DIGIT.compute("US037833100".getBytes(StandardCharsets.UTF_8)),
        StandardCharsets.UTF_8);          // -> "5" (making the full ISIN US0378331005)
```

### Using with ChecksumUtils

```java
import guru.nicks.commons.utils.crypto.ChecksumUtils;
import guru.nicks.commons.utils.crypto.HashUtils;

char checkDigit = ChecksumUtils.computeExtendedCheckDigit(
        "7992739871", HashUtils.LUHN_DIGIT::compute, "0123456789");  // -> '3'
```

### Introspection

```java
import guru.nicks.commons.utils.crypto.HashUtils;

HashUtils.XXHASH3.getMaxHashLengthBytes();        // -> 8
HashUtils.SHA3_256.getMaxHashLengthBytes();       // -> 32
HashUtils.SHA3_256.getDefaultHashLengthBytes();   // -> 32 (default = max unless overridden)
```

## Notes

- **Which algorithm when**: XXHASH3 for in-memory keys/dedup; SHA-256 for content fingerprints and checksums stored in DB; SHA3_256 when a shorter digest is needed; digit algorithms for human-typed identifiers.
- **Length validation**: all algorithms reject unsupported lengths with `IllegalArgumentException` (`XXHASH3` and `SHA_256` only accept their max length; digit algorithms only 1 byte).
- `computeHex` returns **lowercase** hex (Commons codec `Hex.encodeHexString`).
- Luhn: blank, all-zero, or non-numeric input throws `IllegalArgumentException`; ISIN: additionally non-alphanumeric input; Verhoeff/Damm: non-decimal input (all-zero accepted).
- The DAMM_DIGIT result is emitted as a raw byte; for decimal digits this is identical to the UTF-8 encoding used by the other digit algorithms.
- SHA3 truncation always shortens the SHA3-256 output, so `compute(x, n)` is a prefix-consistent digest family.
- Enum constants are stateless and thread-safe; do not add mutable state to them.

## See Also

- [ChecksumUtils](ChecksumUtils.md) — `computeExtendedCheckDigit(..., HashUtils.LUHN_DIGIT::compute, alphabet)`
- [DammChecksumUtils](DammChecksumUtils.md) — full-alphabet Damm checksums behind `DAMM_DIGIT`
- [CryptoUtils](CryptoUtils.md) — HMAC and encryption utilities
- [HashUtils.feature](../../../../../../src/test/resources/cucumber/crypto/HashUtils.feature)
- [Module README](../../../../../../README.md)
