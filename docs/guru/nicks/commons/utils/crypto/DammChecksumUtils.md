# DammChecksumUtils

`guru.nicks.commons.utils.crypto.DammChecksumUtils` — module `commons-utils`.

Generates and validates [Damm checksums](https://en.wikipedia.org/wiki/Damm_algorithm) (check **characters**, not just digits). Three ready-made configurations cover decimal, Crockford Base32, and alphanumeric inputs; any radix + alphabet combination can be built with `Impl`.

## Overview

- Preconfigured instances: `DECIMAL` (radix 10), `CROCKFORD_BASE32` (radix 32), `ALPHANUMERIC` (radix 62) — payload and checksum always belong to the same alphabet.
- `Impl.compute(String)`: returns a single check character, evenly distributed across the alphabet.
- `Impl.isValid(String)`: validates a `payload + checksum` string; never throws on content errors — returns `false`.
- Custom setups via `new Impl(DammRadix.R32, "...")`: the radix does **not** imply a fixed alphabet — any N distinct characters work under radix N.
- Fast validation: O(n), zero allocations (256-entry `char` → index lookup table).
- Instances are immutable; `compute`/`isValid` are pure functions.

## Quick Start

```java
import guru.nicks.commons.utils.crypto.DammChecksumUtils;

// compute a check character and append it to the payload
char check = DammChecksumUtils.DECIMAL.compute("1234");   // -> '0'
String value = "1234" + check;                             // "12340"

// validate later
boolean ok = DammChecksumUtils.DECIMAL.isValid("12340");  // -> true
```

## Examples

### Predefined configurations

```java
import guru.nicks.commons.utils.crypto.DammChecksumUtils;

// decimal digits (same table as the Wikipedia article / online check tools)
DammChecksumUtils.DECIMAL.compute("1234");     // -> '0'
DammChecksumUtils.DECIMAL.compute("12345");    // -> '9'

// Crockford Base32 (no I, L, O, U)
DammChecksumUtils.CROCKFORD_BASE32.compute("ABC");    // -> '1'
DammChecksumUtils.CROCKFORD_BASE32.compute("123AB");  // -> '5'

// full alphanumeric (0-9, A-Z, a-z)
DammChecksumUtils.ALPHANUMERIC.compute("123AB");  // -> 'u'
DammChecksumUtils.ALPHANUMERIC.compute("zzzzz");  // -> 'D'
```

### Validation

`isValid` expects payload + checksum concatenated. It returns `false` (never throws) for `null`, blank strings, strings shorter than 2 characters, characters outside the alphabet, and wrong checksums.

```java
import guru.nicks.commons.utils.crypto.DammChecksumUtils;

DammChecksumUtils.DECIMAL.isValid("12340");       // -> true
DammChecksumUtils.DECIMAL.isValid("123450");      // -> false (wrong checksum)
DammChecksumUtils.DECIMAL.isValid("12A34");       // -> false (character outside the alphabet)
DammChecksumUtils.DECIMAL.isValid("");            // -> false
DammChecksumUtils.DECIMAL.isValid(null);          // -> false

DammChecksumUtils.CROCKFORD_BASE32.isValid("123AB5");  // -> true
DammChecksumUtils.ALPHANUMERIC.isValid("123ABu");      // -> true
```

### Error detection properties

Like the Damm algorithm in general, every configuration detects all single-character substitutions and all adjacent transpositions — the classic typos in hand-typed identifiers.

```java
import guru.nicks.commons.utils.crypto.DammChecksumUtils;

// "12340" is valid; single-digit corruption and adjacent swap are always caught
DammChecksumUtils.DECIMAL.isValid("02340");  // -> false
DammChecksumUtils.DECIMAL.isValid("21340");  // -> false

DammChecksumUtils.CROCKFORD_BASE32.isValid("ABC1");  // -> true
DammChecksumUtils.CROCKFORD_BASE32.isValid("AB01");  // -> false (substitution)
DammChecksumUtils.CROCKFORD_BASE32.isValid("BAC1");  // -> false (transposition)
```

### Custom radix + alphabet

The alphabet length must exactly equal the radix, contain no duplicates, and use extended-ASCII characters only (code points 0..255). Radixes other than `R10`/`R32`/`R62` would require downloading official Damm quasigroup tables manually — stick to the predefined ones.

```java
import guru.nicks.commons.utils.crypto.DammChecksumUtils;
import guru.nicks.commons.utils.text.TextUtils;

// lowercase Base32 flavor: radix 32, any 32 distinct characters
DammChecksumUtils.Impl lowerBase32 =
        new DammChecksumUtils.Impl(DammChecksumUtils.DammRadix.R32,
                "0123456789abcdefghijklmnopqrstuv");

char check = lowerBase32.compute("hello");  // every character must belong to the alphabet
```

```java
import guru.nicks.commons.utils.crypto.DammChecksumUtils;
import guru.nicks.commons.utils.text.TextUtils;

// the predefined instances use TextUtils alphabets, e.g.:
TextUtils.CROCKFORD_BASE32_ALPHABET;  // "0123456789ABCDEFGHJKMNPQRSTVWXYZ"
TextUtils.ALPHANUMERIC_ALPHABET;      // 62 chars: digits + A-Z + a-z
```

## Notes

- `compute` throws `IllegalArgumentException` for `null`/empty payloads or characters not in the alphabet ("Input character not in alphabet"); `isValid` converts all of those conditions into `false`.
- `DammRadix.R10` is the same table as in the Wikipedia article, so checksums match the online check tools.
- Alphabets are limited to extended ASCII (0..255); a character outside that range fails the `Impl` constructor.
- `isValid` requires at least 2 characters (at least one payload character + one checksum character).
- Check digits are a cheap input sanity filter, not a security mechanism.

## See Also

- [ChecksumUtils](ChecksumUtils.md) — check-digit projection onto arbitrary alphabets via `HashUtils.DAMM_DIGIT`
- [HashUtils](HashUtils.md) — `DAMM_DIGIT` delegates to `DammChecksumUtils.DECIMAL`
- `guru.nicks.commons.validation.CrockfordBase32DammLongValidator` — bean-validation glue for Crockford Base32 `long`s
- [DammChecksumUtils.feature](../../../../../../src/test/resources/cucumber/crypto/DammChecksumUtils.feature)
- [Module README](../../../../../../README.md)
