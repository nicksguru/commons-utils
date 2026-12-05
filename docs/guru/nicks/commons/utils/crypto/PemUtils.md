# PemUtils

`guru.nicks.commons.utils.crypto.PemUtils` — module `commons-utils`.

Static utilities for PEM-encoded cryptographic keys: repairing broken PEM linebreaks, extracting private/public keys from key pairs, parsing standalone public keys, and encoding JCA keys back to PEM. Built on BouncyCastle (`PEMParser` / `JcaPEMWriter`).

## Overview

- `retrievePrivateKeyFromKeyPair(String)` / `retrievePublicKeyFromKeyPair(String)`: parse a PEM key pair and return `java.security.PrivateKey` / `PublicKey`.
- `parsePublicKey(String)`: parse a standalone `-----BEGIN PUBLIC KEY-----` block (X.509 `SubjectPublicKeyInfo`).
- `encodeToPem(Key)`: serialize any JCA `Key` to a PEM string.
- `fixPem(String)`: repairs PEM strings that are missing linebreaks after `-----BEGIN ... KEY-----` and before `-----END ... KEY-----`; every parse method applies it automatically, so single-line PEM strings from config/ENV are parseable.
- Blank input fails fast with `IllegalArgumentException`; IO/parse errors are thrown sneakily (Lombok `@SneakyThrows`) — no checked exceptions at call sites.

## Quick Start

```java
import guru.nicks.commons.utils.crypto.PemUtils;

import java.security.PrivateKey;
import java.security.PublicKey;

String KEY_PAIR_PEM = """
        -----BEGIN PRIVATE KEY-----
        ...base64...
        -----END PRIVATE KEY-----
        """;

PrivateKey privateKey = PemUtils.retrievePrivateKeyFromKeyPair(KEY_PAIR_PEM);
PublicKey publicKey = PemUtils.retrievePublicKeyFromKeyPair(KEY_PAIR_PEM);
```

## Examples

### Extracting keys from a key pair

```java
import guru.nicks.commons.utils.crypto.PemUtils;

import java.security.PrivateKey;
import java.security.PublicKey;

PrivateKey privateKey = PemUtils.retrievePrivateKeyFromKeyPair(KEY_PAIR_PEM);
PublicKey publicKey = PemUtils.retrievePublicKeyFromKeyPair(KEY_PAIR_PEM);

// then use them for RSA, e.g. with CryptoUtils:
// CryptoUtils.rsaEncrypt(data, publicKey);
// CryptoUtils.rsaDecrypt(encrypted, privateKey);
```

### Parsing a standalone public key

```java
import guru.nicks.commons.utils.crypto.PemUtils;

import java.security.PublicKey;

String PUBLIC_KEY_PEM = """
        -----BEGIN PUBLIC KEY-----
        ...base64...
        -----END PUBLIC KEY-----
        """;

PublicKey publicKey = PemUtils.parsePublicKey(PUBLIC_KEY_PEM);
```

### Encoding a key to PEM

```java
import guru.nicks.commons.utils.crypto.PemUtils;

import java.security.PrivateKey;

String pem = PemUtils.encodeToPem(privateKey);
// -> multi-line PEM string with BEGIN/END markers
```

### Repairing broken PEM (missing linebreaks)

PEM values pasted into config files or ENV variables often lose their linebreaks around the BEGIN/END markers, which makes them unparseable. `fixPem` inserts the missing `\n`; all parse methods call it internally, so you rarely need it directly.

```java
import guru.nicks.commons.utils.crypto.PemUtils;

PemUtils.fixPem("-----BEGIN PRIVATE KEY-----ABC");
// -> "-----BEGIN PRIVATE KEY-----\nABC"

PemUtils.fixPem("ABC-----END PRIVATE KEY-----");
// -> "ABC\n-----END PRIVATE KEY-----"

PemUtils.fixPem("-----BEGIN PRIVATE KEY-----ABC-----END PRIVATE KEY-----");
// -> "-----BEGIN PRIVATE KEY-----\nABC\n-----END PRIVATE KEY-----"

// already-correct input is returned unchanged
PemUtils.fixPem("-----BEGIN PUBLIC KEY-----\nABC");
// -> "-----BEGIN PUBLIC KEY-----\nABC"
```

## Notes

- Blank PEM input throws `IllegalArgumentException` in every method.
- `fixPem` handles markers of the form `-----BEGIN [RSA|...]? [PRIVATE|PUBLIC] KEY-----` (works for `RSA PRIVATE KEY`, `EC PRIVATE KEY`, plain `PUBLIC KEY`, etc.); it only touches linebreaks — it does not validate or decode the Base64 body.
- Parse errors (`IOException` from BouncyCastle) and casting failures are rethrown unchecked (`@SneakyThrows`); e.g. calling `parsePublicKey` on a key-pair PEM or `retrievePrivateKeyFromKeyPair` on a public-key-only PEM will fail.
- `encodeToPem(Key)` output always goes through `fixPem`, so single-line safety holds on the way out too.
- PEM files usually contain **unencrypted** private keys — treat PEM strings as secrets: do not log them, load them from a secrets store, and restrict file permissions when storing them.

## See Also

- [CryptoUtils](CryptoUtils.md) — RSA encrypt/decrypt consuming the `PublicKey`/`PrivateKey` parsed here
- [HashUtils](HashUtils.md)
- [FpeUtils](FpeUtils.md)
- [PemUtils.feature](../../../../../../src/test/resources/cucumber/crypto/PemUtils.feature)
- [Module README](../../../../../../README.md)
