# FpeUtils

`guru.nicks.commons.utils.crypto.FpeUtils` — module `commons-utils`.

Format-preserving encryption (FPE) for sequence values: encrypt a database-style sequence number so the result keeps the same length and alphabet (e.g. an 8-digit decimal stays an 8-digit decimal). Based on BouncyCastle FF3-1 (default) and FF1 engines.

## Overview

- `createFf31SequenceEncryptor(...)`: FF3-1 — the algorithm used by Visa and other major players; calls AES once per round, so it is fast.
- `createFf1SequenceEncryptor(...)`: FF1 — more secure but much slower; kept mostly for backward compatibility.
- `SequenceEncryptor.getNextEncrypted()`: takes the next value from a `Supplier` (e.g. a DB sequence), left-pads it, encrypts it, and guarantees the result is never all-zero.
- `SequenceEncryptor.decrypt(String)`: recovers the padded original value.
- Implementations are safe for concurrent use: the stateful (non-thread-safe) FPE engines are accessed under `synchronized` internally.
- Deterministic and injective: same key/tweak/input always yields the same output, and distinct inputs yield distinct outputs.

## Quick Start

```java
import guru.nicks.commons.utils.crypto.FpeUtils;

import java.nio.charset.StandardCharsets;
import java.util.concurrent.atomic.AtomicLong;

AtomicLong sequence = new AtomicLong(0);

FpeUtils.SequenceEncryptor encryptor = FpeUtils.createFf31SequenceEncryptor(
        sequence::incrementAndGet,     // next sequence value supplier
        "0123456789",                  // alphabet: 10..256 chars, no duplicates
        8,                             // left-pad positions (>= 6 for a decimal alphabet)
        '0',                           // pad character: must belong to the alphabet
        "secretkey16bytes".getBytes(StandardCharsets.UTF_8),  // AES key: 128/192/256 bits
        "7bytes!".getBytes(StandardCharsets.UTF_8));          // tweak: 7 bytes (56 bits)

String encrypted = encryptor.getNextEncrypted();  // e.g. "25113153" for sequence value 1
String decrypted = encryptor.decrypt(encrypted);  // "00000001" - padding included!
long original = Long.parseLong(decrypted);        // -> 1
```

## Examples

### Encrypting sequence values

`getNextEncrypted()` pads the raw sequence value first, so short inputs stay encryptable. Encryption is deterministic: encrypting `12345` twice (same key/tweak) yields `"58114689"` both times.

```java
import guru.nicks.commons.utils.crypto.FpeUtils;

import java.nio.charset.StandardCharsets;

// setup as in Quick Start, supplier returning "12345"
String encrypted = encryptor.getNextEncrypted();   // -> "58114689"

// supplier returning "123456789" (longer than the padding width: no padding happens)
String encrypted2 = encryptor.getNextEncrypted();  // -> "559969780"
```

### Decrypting

The decrypted value is the **padded** one — strip the padding yourself, e.g. with `Long.parseLong`.

```java
import guru.nicks.commons.utils.crypto.FpeUtils;

String decrypted = encryptor.decrypt("25113153");  // -> "00000001"
String decrypted2 = encryptor.decrypt("559969780"); // -> "123456789"

long id = Long.parseLong(decrypted);               // -> 1
```

### Non-decimal alphabets

Any alphabet of 10..256 distinct characters works; for non-decimal alphabets only 4 pad positions are required (32^4 > 1,000,000 variants). If an encrypted value contains a character outside the alphabet, decryption throws.

```java
import guru.nicks.commons.utils.crypto.FpeUtils;

import java.nio.charset.StandardCharsets;

FpeUtils.SequenceEncryptor alphanumeric = FpeUtils.createFf31SequenceEncryptor(
        () -> "abc", "01234abcdey", 6, '0',
        "secretkey16bytes".getBytes(StandardCharsets.UTF_8),
        "7bytes!".getBytes(StandardCharsets.UTF_8));

String encrypted = alphanumeric.getNextEncrypted();  // -> "3a1ay4"
String decrypted = alphanumeric.decrypt(encrypted);  // -> "00000a" - note: pad char is '0'

alphanumeric.decrypt("not-a-number");                // IllegalArgumentException:
                                                     // "Input character is missing from the alphabet"
```

### All-zero mitigation

An all-zero result cannot be used with modulo-based check digits, so `getNextEncrypted()` re-requests the next sequence value until the encrypted result is not all-zero. If the supplier returns the same value twice in a row, an `IllegalStateException` is thrown to prevent an eternal loop.

```java
import guru.nicks.commons.utils.crypto.FpeUtils;

import java.nio.charset.StandardCharsets;
import java.util.Iterator;
import java.util.List;
import java.util.function.Supplier;

// with this key/tweak, sequence value 465579 encrypts to "000000" (6 positions),
// so the supplier must return a different next value
Iterator<String> values = List.of("465579", "465580").iterator();
Supplier<String> supplier = values::next;

FpeUtils.SequenceEncryptor encryptor = FpeUtils.createFf31SequenceEncryptor(
        supplier, "0123456789", 6, '0',
        "secretkey16bytes".getBytes(StandardCharsets.UTF_8),
        "7bytes!".getBytes(StandardCharsets.UTF_8));

String encrypted = encryptor.getNextEncrypted();  // -> "948434" (from 465580, not all-zero)
```

## Notes

- **Validation**: alphabet length must be 10..256 with no duplicates; decimal-only alphabets require `leftPadPositions >= 6` (10^6 = 1,000,000 input variants, per NIST), other alphabets `>= 4`; the pad character must belong to the alphabet. Blank sequence values from the supplier are rejected.
- **Key/tweak sizes** are checked by the BouncyCastle engine: AES key of 128/192/256 bits (16/24/32 bytes), FF3-1 tweak of 56 bits (7 bytes). Violations throw at encryptor creation.
- **Determinism** means the same key + tweak always maps a sequence value to the same output — do not use for data that must look random per call ([CryptoUtils.aesEncrypt](CryptoUtils.md) is the right tool there).
- **Thread-safety**: safe to share one encryptor across threads; concurrent calls are serialized around the underlying engine.
- Decryption with a different alphabet or key yields garbage or `IllegalArgumentException` ("Invalid character index found after decryption").
- Error messages never echo the offending input character — it may be part of a secret.
- Encryptors are immutable; create them once (e.g. as a Spring bean) and reuse.

## See Also

- [CryptoUtils](CryptoUtils.md) — randomized AES-GCM encryption for general data
- [ChecksumUtils](ChecksumUtils.md) — compute check digits for the encrypted identifiers
- [DammChecksumUtils](DammChecksumUtils.md) — why all-zero outputs are avoided
- [FpeUtils.feature](../../../../../../src/test/resources/cucumber/crypto/FpeUtils.feature)
- [Module README](../../../../../../README.md)
