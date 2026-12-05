# [Nicks.Guru](https://nicks.guru) Commons Utils

![Latest version](https://img.shields.io/maven-central/v/guru.nicks.commons/utils?filter=!25.*&label=Latest%20version:&cacheSeconds=10800)
:rocket:
![Release date](https://img.shields.io/maven-central/last-update/guru.nicks.commons/utils?label=&color=orange&cacheSeconds=10800)

Utility classes.

## Versioning

The version format is inspired by [Scalver](https://scalver.org) and looks like `M.yymmdd.N` (in UTC timezone), where:

* `M`  - major version, same as in [SemVer](https://semver.org): starts from 0, increments in case of backwards
  incompatibility
* `yy` - year minus 2000: 25 for 2025, 100 for 2100
* `mm` - month (zero-padded): 01 = Jan, 02 = Feb, 12 = Dec
* `dd` - day of month (zero-padded): 01 to 31
* `N`  - incremental build number, starts from 0 every day

## Usage

See full version history on
[Maven Central](https://central.sonatype.com/namespace/guru.nicks.commons), use as follows:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>guru.nicks.commons</groupId>
            <artifactId>bom</artifactId>
            <!-- 400.* for Sprint Boot 4; 300.* for Spring Boot 3 -->
            <version>400.261119.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
<dependency>
    <groupId>guru.nicks.commons</groupId>
    <artifactId>utils</artifactId>
</dependency>
</dependencies>
```

## Documentation

To browse the API documentation, click [here](https://nicks.guru/commons/commons-utils/apidocs).

This software adheres to the BDD (Behavior-Driven Development) approach. See module usage examples in Cucumber
test [scenarios](src/test/resources/cucumber/) and [steps](src/test/java/guru/nicks/cucumber/).

### Usage Examples

Copy-paste-ready boilerplate for the classes of this module, one page per class (docs mirror the package structure).

#### `guru.nicks.commons.utils` — core utilities

| Class                                                                     | Purpose                                                                                                              |
|---------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| [DurationStatistics](docs/guru/nicks/commons/utils/DurationStatistics.md) | Lock-free, thread-safe per-key execution-time / call-count statistics with human-readable averages                   |
| [ExceptionUtils](docs/guru/nicks/commons/utils/ExceptionUtils.md)         | Compact log-friendly stack traces, cause unwrapping, sneaky-throw, cached exception factories                        |
| [FutureUtils](docs/guru/nicks/commons/utils/FutureUtils.md)               | Run `Supplier`/`Runnable` batches in parallel on virtual threads with concurrency limits and MDC propagation         |
| [HttpRequestUtils](docs/guru/nicks/commons/utils/HttpRequestUtils.md)     | Servlet helpers: client IP behind proxy, `Accept-Language` negotiation, defensive headers, `Content-Disposition`     |
| [InMemoryCacheUtils](docs/guru/nicks/commons/utils/InMemoryCacheUtils.md) | Registers Caffeine `CacheManager` beans (default + TTL-named like `memory-5minutes`) for `@Cacheable`                |
| [JvmUtils](docs/guru/nicks/commons/utils/JvmUtils.md)                     | Cached (120 s TTL) JVM max/free heap memory as Spring `DataSize`                                                     |
| [LockUtils](docs/guru/nicks/commons/utils/LockUtils.md)                   | `StampedLock` helpers: optimistic-read-with-retry and exclusive write-lock blocks                                    |
| [ReflectionUtils](docs/guru/nicks/commons/utils/ReflectionUtils.md)       | Cached reflection: class hierarchy / method discovery, generic type-argument resolution, tolerant instantiation      |
| [Resilience4jUtils](docs/guru/nicks/commons/utils/Resilience4jUtils.md)   | Programmatic creation of shared default Resilience4j `Retry` / `CircuitBreaker` / `RateLimiter` instances            |
| [ResourceUtils](docs/guru/nicks/commons/utils/ResourceUtils.md)           | Classpath resource lookup / read with path-traversal-safe filenames and in-memory caching                            |
| [TransformUtils](docs/guru/nicks/commons/utils/TransformUtils.md)         | Conversion helpers: lambda adapters, `Iterable` to mutable list / set / map with chained mappers, JSON `stringify()` |
| [UuidUtils](docs/guru/nicks/commons/utils/UuidUtils.md)                   | Time-sortable UUIDv7, random UUIDv4, Crockford Base32 encode/decode, fast `parse()`                                  |

#### `utils.auth` — authentication

| Class                                                                | Purpose                                                                                      |
|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| [AuthUtils](docs/guru/nicks/commons/utils/auth/AuthUtils.md)         | Parse `Authorization: Basic ...` headers into `BasicAuthCredentials`, access-token checksums |
| [KeycloakUtils](docs/guru/nicks/commons/utils/auth/KeycloakUtils.md) | Extract and merge Keycloak realm-level and client-level JWT roles                            |

#### `utils.compressor` — compression

| Class                                                                                  | Purpose                                                                         |
|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
| [GzipCompressorUtils](docs/guru/nicks/commons/utils/compressor/GzipCompressorUtils.md) | In-memory GZIP compression of `byte[]` via JDK streams (max interoperability)   |
| [ZipCompressorUtils](docs/guru/nicks/commons/utils/compressor/ZipCompressorUtils.md)   | Compress `byte[]` into a single-entry ZIP archive and read the first entry back |
| [ZstdCompressorUtils](docs/guru/nicks/commons/utils/compressor/ZstdCompressorUtils.md) | Fast Zstd compression with frame checksum and a 50 MB decompression-bomb limit  |

#### `utils.crypto` — cryptography

| Class                                                                          | Purpose                                                                                                      |
|--------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| [ChecksumUtils](docs/guru/nicks/commons/utils/crypto/ChecksumUtils.md)         | SHA-256 checksum over canonical (key-sorted) JSON, check digits projected onto arbitrary alphabets           |
| [CryptoUtils](docs/guru/nicks/commons/utils/crypto/CryptoUtils.md)             | AES-256-GCM with PBKDF2, RSA-OAEP encrypt/decrypt, HMAC-SHA-512, Base64 helpers                              |
| [DammChecksumUtils](docs/guru/nicks/commons/utils/crypto/DammChecksumUtils.md) | Damm check characters for decimal / Crockford Base32 / alphanumeric strings                                  |
| [FpeUtils](docs/guru/nicks/commons/utils/crypto/FpeUtils.md)                   | FF3-1/FF1 format-preserving encryption of sequence values                                                    |
| [HashUtils](docs/guru/nicks/commons/utils/crypto/HashUtils.md)                 | Uniform enum over hash algorithms (XXHASH3, SHA-256, SHA3-256) and check digits (Luhn, ISIN, Verhoeff, Damm) |
| [PemUtils](docs/guru/nicks/commons/utils/crypto/PemUtils.md)                   | PEM repair (`fixPem`), key extraction from key pairs, JCA `Key` to PEM encoding                              |

#### `utils.json` — JSON / JWT

| Class                                                        | Purpose                                                                                                |
|--------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| [JsonUtils](docs/guru/nicks/commons/utils/json/JsonUtils.md) | Canonical JSON (sorted keys, normalized numbers) and sensitive-field masking for logging               |
| [JwkUtils](docs/guru/nicks/commons/utils/json/JwkUtils.md)   | JWKS lifecycle: fetch with `Cache-Control`-based expiration, RSA key extraction, `JwtDecoder` creation |
| [JwtUtils](docs/guru/nicks/commons/utils/json/JwtUtils.md)   | JWT claim readers (user ID, username, locale) plus self-verified signed-JWT creation                   |

#### `utils.retry` — retries

| Class                                                             | Purpose                                                                              |
|-------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [RetryConfig](docs/guru/nicks/commons/utils/retry/RetryConfig.md) | Exponential-backoff configuration interface (base delay, growth factor, max retries) |
| [RetryUtils](docs/guru/nicks/commons/utils/retry/RetryUtils.md)   | Run code with exponential-backoff retries and per-attempt logging                    |

#### `utils.text` — text processing

| Class                                                                            | Purpose                                                                                                 |
|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [CsvUtils](docs/guru/nicks/commons/utils/text/CsvUtils.md)                       | CSV parsing into typed beans/records via Jackson (header row, case-insensitive columns)                 |
| [EnglishUtils](docs/guru/nicks/commons/utils/text/EnglishUtils.md)               | English lemmatization (`ran` to `run`, `geese` to `goose`) and stop-word detection                      |
| [FullTextSearchUtils](docs/guru/nicks/commons/utils/text/FullTextSearchUtils.md) | FTS pipeline: single-pass text collection with checksum, plain/weighted tsvector ngram data             |
| [LocaleUtils](docs/guru/nicks/commons/utils/text/LocaleUtils.md)                 | User locale resolution: OIDC profile language + `Accept-Language` header, filtered to supported locales |
| [NgramUtils](docs/guru/nicks/commons/utils/text/NgramUtils.md)                   | Character n-grams for full-text search (prefix/infix modes, EN/RU lemma augmentation, weighted tiers)   |
| [NgramUtilsConfig](docs/guru/nicks/commons/utils/text/NgramUtilsConfig.md)       | Ngram/FTS tuning knobs: lengths, caps, accent reduction, English/Russian morphology                     |
| [PhoneNumberUtils](docs/guru/nicks/commons/utils/text/PhoneNumberUtils.md)       | Validation and E.164 normalization of international phone numbers via libphonenumber                    |
| [RussianUtils](docs/guru/nicks/commons/utils/text/RussianUtils.md)               | Russian lemmatization (`люди` to `человек`), optional `com.github.demidko:aot` dependency               |
| [TextUtils](docs/guru/nicks/commons/utils/text/TextUtils.md)                     | Word/comma/whitespace tokenization, unique-word collection, accent/punctuation cleanup, alphabets       |
| [TimeUtils](docs/guru/nicks/commons/utils/text/TimeUtils.md)                     | Human-readable duration formatting, `H:M:S` parsing, application-wide custom epoch                      |

## AI Tip

Grab a 10% discount on **GLM Coding Plan**.

🚀 Full support for 10+ top coding tools such as Claude Code, Cursor, Cline, Kilo Code, Roo Code, Sweep AI - starting at
just $3 per month. **[Subscribe now](https://z.ai/subscribe?ic=FQFBJRY7RM)** and take advantage of the limited-time
offer.

![score](assets/glm47-score.png)

## Disclaimer

THIS CODE IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING BUT NOT LIMITED
TO THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. USE AT YOUR OWN RISK.

Copyright © 2025-2026 [nicks.guru](https://nicks.guru). All rights reserved.
