# ZipCompressorUtils

`guru.nicks.commons.utils.compressor.ZipCompressorUtils` — module `commons-utils`.

Stateless utility that compresses a `byte[]` into a single-entry ZIP archive and reads it back.
Choose it when the target system expects the ZIP container format specifically (`.zip` files,
ZIP-based protocols); for plain byte compression prefer GZIP or Zstd.

## Overview

- Compress and decompress `byte[]` in one call, JDK-only (`java.util.zip`), no extra dependencies.
- `compress(...)` wraps the payload in a ZIP entry named `data` (ZIP cannot store unnamed bytes).
- `decompress(...)` returns the contents of the **first** entry of the archive.
- `IOException`s are sneaky-thrown (Lombok `@SneakyThrows`): no checked-exception ceremony for callers.
- Round-trip safe: `decompress(compress(x))` returns exactly `x`, including empty input.

## Quick Start

```java
import guru.nicks.commons.utils.compressor.ZipCompressorUtils;

byte[] original = "Hello World".getBytes(java.nio.charset.StandardCharsets.UTF_8);

byte[] zipped = ZipCompressorUtils.compress(original);
byte[] restored = ZipCompressorUtils.decompress(zipped);

assert java.util.Arrays.equals(original, restored);
```

## Examples

### Compress a byte array

Produces a complete ZIP archive containing one entry named `data` with your bytes as its content.

```java
byte[] csv = "id,name\n1,nicks\n".getBytes(StandardCharsets.UTF_8);
byte[] zipArchive = ZipCompressorUtils.compress(csv);
// zipArchive is a valid ZIP file: it can be listed/unzipped with any ZIP tool,
// and the entry is always named "data"
```

### Decompress a byte array

Reads the first entry of the ZIP stream and returns its uncompressed content.

```java
byte[] zipArchive = ...;           // ZIP data from cache, DB, or network
byte[] plain = ZipCompressorUtils.decompress(zipArchive);
```

### Handling archives without entries

`decompress(...)` fails explicitly when the input contains no ZIP entry at all — the sneaky-thrown
`IOException` carries the message `No entries found in ZIP data`.

```java
try {
    byte[] plain = ZipCompressorUtils.decompress(untrustedBytes);
} catch (IOException e) {
    // corrupt input, or a zero-entry ZIP archive
    log.warn("Bad ZIP payload", e);
}
```

## Notes

- **Single-entry contract.** `compress(...)` always creates exactly one entry named `data`;
  `decompress(...)` reads only the **first** entry and silently ignores any remaining entries.
  It is *not* a general-purpose multi-file ZIP API.
- **Entry name is fixed.** Decompression does not check the entry name — any single-entry ZIP is
  accepted regardless of what its entry is called.
- **No null handling.** `compress(null)` / `decompress(null)` throw a `NullPointerException`;
  guard at your call site if `null` is possible.
- **Errors are unchecked.** Both methods are annotated `@SneakyThrows(IOException.class)`:
  corrupt input surfaces as a sneaky-thrown `IOException` without a `throws` declaration.
- **ZIP container overhead.** Local/central directory records add ~150+ bytes, so small inputs
  often grow in size; this format is a poor choice for tiny payloads.
- **JDK-only, single-threaded.** Default JDK deflate level, no dictionary support, no encryption.

## See Also

- [GzipCompressorUtils](GzipCompressorUtils.md) — GZIP: same API, less container overhead
- [ZstdCompressorUtils](ZstdCompressorUtils.md) — faster/stronger Zstd with decompression-size limit
- [Module README](../../../../../../README.md)
- [ZipCompressorUtils.feature](../../../../../../src/test/resources/cucumber/compressor/ZipCompressorUtils.feature) — behavior specification (round-trip, null and invalid input)
