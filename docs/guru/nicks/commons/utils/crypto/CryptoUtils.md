# CryptoUtils

`guru.nicks.commons.utils.crypto.CryptoUtils` — module `commons-utils`.

Static encryption/decryption utilities: AES-256-GCM with PBKDF2 key derivation, RSA-OAEP, HMAC-SHA-512, and Base64 helpers.

## Overview

- `aesEncrypt` / `aesDecrypt`: AES-256 in GCM mode; keys are derived from any (even short) secret with PBKDF2 (`PBKDF2WithHmacSHA256`, 600,000 iterations). Output format: `[salt(16) | IV(12) | ciphertext+tag]` — only `aesDecrypt` understands it.
- `rsaEncrypt` / `rsaDecrypt`: RSA with OAEP/SHA-256 padding (`RSA/ECB/OAEPWithSHA-256AndMGF1Padding`).
- `calculateHmacSha512`: HMAC-SHA-512 over arbitrary bytes with a `String` secret.
- `encodeBase64` / `decodeBase64`: thin Base64 wrappers.
- GCM is enforced internally: ECB/CBC would fail an internal sanity check.
- Null/empty arguments fail fast with `IllegalArgumentException` (via `ValiDsl`).

## Quick Start

```java
import guru.nicks.commons.utils.crypto.CryptoUtils;

import java.nio.charset.StandardCharsets;

byte[] plainText = "hello".getBytes(StandardCharsets.UTF_8);

byte[] encrypted = CryptoUtils.aesEncrypt(plainText, "my-secret-key");
byte[] decrypted = CryptoUtils.aesDecrypt(encrypted, "my-secret-key");
// new String(decrypted, StandardCharsets.UTF_8) -> "hello"
```

## Examples

### AES round trip

Every encryption generates a fresh random salt and IV, so identical plaintexts never produce identical ciphertexts. The secret can be arbitrarily short — PBKDF2 stretches it to a 256-bit key.

```java
import guru.nicks.commons.utils.crypto.CryptoUtils;

import java.nio.charset.StandardCharsets;

byte[] encrypted = CryptoUtils.aesEncrypt("Simple text".getBytes(StandardCharsets.UTF_8), "password12356789");
// differs on every call (random salt + IV)

byte[] decrypted = CryptoUtils.aesDecrypt(encrypted, "password12356789");
// -> "Simple text"
```

### RSA round trip

RSA is meant for small payloads (it cannot process data longer than the key modulus minus OAEP overhead). Keys are standard `java.security.PublicKey` / `PrivateKey` objects — see [PemUtils](PemUtils.md) for loading them from PEM.

```java
import guru.nicks.commons.utils.crypto.CryptoUtils;

import java.nio.charset.StandardCharsets;
import java.security.PrivateKey;
import java.security.PublicKey;

PublicKey publicKey = /* e.g. PemUtils.retrievePublicKeyFromKeyPair(...) */;
PrivateKey privateKey = /* e.g. PemUtils.retrievePrivateKeyFromKeyPair(...) */;

byte[] encrypted = CryptoUtils.rsaEncrypt("Secret message".getBytes(StandardCharsets.UTF_8), publicKey);
byte[] decrypted = CryptoUtils.rsaDecrypt(encrypted, privateKey);
```

### HMAC-SHA-512

```java
import guru.nicks.commons.utils.crypto.CryptoUtils;
import guru.nicks.commons.utils.crypto.HashUtils;

import java.nio.charset.StandardCharsets;

byte[] hmac = CryptoUtils.calculateHmacSha512(
        "Message to authenticate".getBytes(StandardCharsets.UTF_8), "secretKey123");

String hmacBase64 = CryptoUtils.encodeBase64(hmac);
// -> "vEG9KxtuiZPWwYJrdrcnKczMwzz0hR9XYfbnzRYQNZwu7vpXvARajorm1gj2I2aAfRXIw8G71L5IJUgHOPMYcw=="
```

### Base64 helpers

```java
import guru.nicks.commons.utils.crypto.CryptoUtils;

import java.nio.charset.StandardCharsets;

String encoded = CryptoUtils.encodeBase64("Hello World".getBytes(StandardCharsets.UTF_8));
// -> "SGVsbG8gV29ybGQ="

byte[] decoded = CryptoUtils.decodeBase64(encoded);
```

## Notes

- **Checked exceptions**: all crypto methods throw `GeneralSecurityException` sneakily (Lombok `@SneakyThrows`) — no `try`/`catch` or `throws` needed at call sites, but failures still propagate as exceptions.
- **Wrong key or corrupted ciphertext**: `aesDecrypt` fails on the GCM authentication tag check (the 128-bit tag detects tampering and wrong keys); `rsaDecrypt` throws on garbage input. Neither returns meaningless bytes.
- **AES output is non-deterministic** by design (fresh random 16-byte salt + 12-byte IV per call). If you need a deterministic, injective cipher for sequences, use [FpeUtils](FpeUtils.md) instead.
- **PBKDF2 with 600,000 iterations** is intentionally slow (~100 ms scale) — fine for protecting fields at rest, not for bulk data or per-request hot paths.
- IV (12 bytes) and salt (16 bytes) are prepended in plain — they are not secret; the secret is only the `String` key you supply.
- Secret keys are passed as `String`s — avoid logging them and prefer loading them from a secrets store.
- No method accepts `null` (and `secretKey` must be non-empty); violations throw `IllegalArgumentException`.

## See Also

- [PemUtils](PemUtils.md) — parse PEM into `PublicKey` / `PrivateKey` for the RSA methods
- [HashUtils](HashUtils.md) — plain digests and check-digit algorithms
- [FpeUtils](FpeUtils.md) — format-preserving encryption for sequence values
- [CryptoUtils.feature](../../../../../../src/test/resources/cucumber/crypto/CryptoUtils.feature)
- [Module README](../../../../../../README.md)
