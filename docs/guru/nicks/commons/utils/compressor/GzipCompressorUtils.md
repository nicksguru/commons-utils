# GzipCompressorUtils

`guru.nicks.commons.utils.compressor.GzipCompressorUtils` — module `commons-utils`.

Stateless utility for in-memory GZIP compression of `byte[]` payloads. Reach for it when you need
the widest interoperability (GZIP is understood by every platform, HTTP `Content-Encoding: gzip`,
`.gz` files) and streaming/decompression-on-read matters more than raw compression speed.

## Overview

- Compress and decompress `byte[]` in one call — no stream boilerplate.
- Uses the JDK's built-in `java.util.zip` streams: no extra dependencies.
- `IOException`s are sneaky-thrown (via Lombok `@SneakyThrows`): no checked-exception ceremony for callers.
- Round-trip safe: `decompress(compress(x))` returns exactly `x`, including empty input.

## Quick Start

```java
import guru.nicks.commons.utils.compressor.GzipCompressorUtils;

byte[] original = "Hello World".getBytes(java.nio.charset.StandardCharsets.UTF_8);

byte[] compressed = GzipCompressorUtils.compress(original);
byte[] restored = GzipCompressorUtils.decompress(compressed);

assert java.util.Arrays.equals(original, restored);
```

## Examples

### Compress a byte array

Wraps the input in a `GZIPOutputStream` and returns the finished GZIP frame. Works for any
payload, including empty arrays.

```java
byte[] json = "{\"name\":\"nicks\"}".getBytes(StandardCharsets.UTF_8);
byte[] gzipped = GzipCompressorUtils.compress(json);
// gzipped is a valid GZIP stream, e.g. suitable for a .gz file or gzip HTTP body
```

### Decompress a byte array

Reads the whole GZIP stream into a new array using an internal 1 KiB buffer.

```java
byte[] gzipped = ...;                  // GZIP data from cache, DB, or network
byte[] plain = GzipCompressorUtils.decompress(gzipped);
```

### Round-trip in a persistence layer

Typical usage pattern: shrink a large blob before storing it.

```java
byte[] payload = serialize(largeObject);

byte[] stored = GzipCompressorUtils.compress(payload);
repository.save(stored);

// later
byte[] loaded = GzipCompressorUtils.decompress(repository.load());
```

## Notes

- **No null handling.** `compress(null)` / `decompress(null)` throw a `NullPointerException`
  (there is no Javadoc contract for `null` inputs); guard at your call site if `null` is possible.
- **Errors are unchecked.** Both methods are annotated `@SneakyThrows(IOException.class)`, so
  corrupt input surfaces as a sneaky-thrown `IOException` without a `throws` declaration —
  catch it explicitly around `decompress(...)` if input is not trusted.
- **GZIP header overhead.** A GZIP frame carries a header/trailer (~20 bytes), so tiny inputs may
    come out *larger* than the original; empty input compresses to a small non-empty frame.
- **JDK-only, single-threaded.** Compression level is the JDK default; no dictionary support.
  For faster, stronger compression with size pre-checks, see `ZstdCompressorUtils`.

## See Also

- [ZipCompressorUtils](ZipCompressorUtils.md) — same byte[]-in/byte[]-out shape, ZIP container format
- [ZstdCompressorUtils](ZstdCompressorUtils.md) — faster/stronger Zstd with decompression-size limit
- [Module README](../../../../../../README.md)
- [GzipCompressorUtils.feature](../../../../../../src/test/resources/cucumber/compressor/GzipCompressorUtils.feature) — behavior specification (round-trip, null and invalid input)
