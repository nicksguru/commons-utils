# ZstdCompressorUtils

`guru.nicks.commons.utils.compressor.ZstdCompressorUtils` — module `commons-utils`.

Stateless utility for in-memory Zstandard (Zstd) compression of `byte[]` payloads, backed by the
`zstd-jni` native library. Prefer it over GZIP/ZIP when you need the best speed-to-ratio trade-off
and protection against decompression bombs; avoid it when the recipient cannot handle Zstd frames.

## Overview

- Compress and decompress `byte[]` in one call using Zstd level 3 with an embedded frame checksum.
- **Decompression bomb protection**: a hard upper bound, `MAX_DECOMPRESSED_SIZE` (50 MB), is
  enforced *before* allocating the output buffer.
- Allocates the output buffer exactly: `compress(...)` embeds the frame content size, so
  `decompress(...)` never over-allocates.
- Frames without a declared content size (e.g. produced by streaming compression) and non-Zstd
  data are rejected with `IllegalArgumentException`.
- Requires the `com.github.luben:zstd-jni` dependency (ships platform-specific native libraries).

## Quick Start

```java
import guru.nicks.commons.utils.compressor.ZstdCompressorUtils;

byte[] original = "Hello World".getBytes(java.nio.charset.StandardCharsets.UTF_8);

byte[] compressed = ZstdCompressorUtils.compress(original);
byte[] restored = ZstdCompressorUtils.decompress(compressed);

assert java.util.Arrays.equals(original, restored);
```

## Examples

### Compress a byte array

Compresses at level 3 with frame checksums enabled (integrity verification on decompression).
The frame carries the original content size, enabling the fast-path decompression below.

```java
byte[] json = "{\"name\":\"nicks\"}".getBytes(StandardCharsets.UTF_8);
byte[] zstdFrame = ZstdCompressorUtils.compress(json);
```

### Decompress a byte array

Reads the declared content size from the frame header, validates it against
`MAX_DECOMPRESSED_SIZE`, then decompresses into an exactly-sized buffer.

```java
byte[] zstdFrame = ...;            // Zstd data from cache, DB, or network
byte[] plain = ZstdCompressorUtils.decompress(zstdFrame);
```

### Handling rejected frames

Untrusted or foreign-produced frames can fail decompression; the failure mode is a single
`IllegalArgumentException` whose message distinguishes the cases.

```java
try {
    byte[] plain = ZstdCompressorUtils.decompress(untrustedBytes);
} catch (IllegalArgumentException e) {
    // message covers all three cases:
    //  - content size unknown (streamed frame without a pledged size)
    //  - not a Zstd frame at all
    //  - declared size exceeds MAX_DECOMPRESSED_SIZE (50 MB)
    log.warn("Rejecting Zstd payload: {}", e.getMessage());
}
```

### Checking the size limit

`MAX_DECOMPRESSED_SIZE` is a public constant — use it to pre-validate sizes elsewhere or to
document the cap in your own API.

```java
import static guru.nicks.commons.utils.compressor.ZstdCompressorUtils.MAX_DECOMPRESSED_SIZE;

if (expectedUncompressedSize > MAX_DECOMPRESSED_SIZE) {
    throw new IllegalArgumentException("Payload too large for Zstd decompression");
}
```

## Notes

- **Size must be embedded.** `decompress(...)` relies on `Zstd.getFrameContentSize(...)`. Frames
  created by *streaming* Zstd compression (no pledged content size, reported as `-1`) are rejected,
  even though a streaming decoder could handle them; likewise `-2` means the input is not a Zstd
  frame. Only wrap payloads with `compress(byte[])` if you need round-trips through this utility.
- **50 MB cap is intentional.** A frame whose declared content size exceeds
  `MAX_DECOMPRESSED_SIZE` (50 MB) throws `IllegalArgumentException` before any allocation —
  do not lower your guard by feeding it attacker-controlled data without expecting this.
- **No null handling.** `compress(null)` throws (the Cucumber spec expects a `null` mention in the
  message); `decompress(null)` fails as "not a Zstd frame". Guard at your call site.
- **Native library dependency.** Compression/decompression runs through `zstd-jni` JNI bindings;
  the artifact bundles natives for common platforms, but exotic architectures/OSes may not work.
  `commons-io` is used only for the `ONE_MB` constant.
- **Fixed settings.** Compression level (`3`) and checksum flag (`true`) are private constants —
  there is no per-call configuration. Zstd frame checksums (CRC) protect against corruption but
  are unrelated to application-level checksums.

## See Also

- [GzipCompressorUtils](GzipCompressorUtils.md) — JDK-only GZIP alternative, no native dependency
- [ZipCompressorUtils](ZipCompressorUtils.md) — ZIP container format for tool interoperability
- [Module README](../../../../../../README.md)
- [ZstdCompressorUtils.feature](../../../../../../src/test/resources/cucumber/compressor/ZstdCompressorUtils.feature) — behavior specification (round-trip, null input, unknown/oversized frames)
