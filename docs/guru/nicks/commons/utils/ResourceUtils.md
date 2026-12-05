# ResourceUtils

`guru.nicks.commons.utils.ResourceUtils` — module `commons-utils`.

Classpath resource helpers built on Spring's `PathMatchingResourcePatternResolver`: find and read resources (usually
packaged inside a JAR) safely, optionally through a content cache, plus small utilities for build tags and content
type guessing. Use it whenever code needs to ship data files with the application and read them at runtime.

## Overview

- `findResource` / `getResource` / `getResources` — locate resources by path + filename or Ant-like pattern.
- `findAndCacheResource` / `getAndCacheResource` — same, backed by an in-memory Caffeine cache (~10x faster for hot
  resources; max 20 MB total, entries over 1 MB are not cached).
- `getResourceAsString` — read a resource fully as UTF-8 text.
- `loadResourcesToCache(directory)` — preload every file of a directory (not subdirectories) into the cache.
- `getAppBuildTag()` — stable per-build tag from Git commit ID / build time / current time, checksummed and cached.
- `guessContentType(filename)` — `MediaType` by file extension; `normalizePathPrefix(path)` — path normalization.
- All classes annotated with Lombok `@UtilityClass` are called statically.

## Quick Start

```java
import guru.nicks.commons.utils.ResourceUtils;

import guru.nicks.commons.utils.ResourceUtils.CacheEntry;

public class BannerService {

    public byte[] loadBanner() {
        // path is trusted (app config); filename would come from web requests and is normalized inside
        CacheEntry entry = ResourceUtils.getAndCacheResource("/images", "banner.png");

        return entry.content(); // byte[]; also: contentLength(), contentType(), checksum()
    }

}
```

## Examples

### Find or read resources

```java
import guru.nicks.commons.utils.ResourceUtils;

import org.springframework.core.io.Resource;
import java.util.List;
import java.util.NoSuchElementException;
import java.util.Optional;

Optional<Resource> found = ResourceUtils.findResource("/config", "app-defaults.yaml");
if (found.isPresent()) {
    Resource resource = found.get();
}

// throws NoSuchElementException when missing
Resource resource = ResourceUtils.getResource("/config", "app-defaults.yaml");

// full text, UTF-8; throws NoSuchElementException when missing or unreadable
String text = ResourceUtils.getResourceAsString("/sql", "schema.sql");

// pattern matching: all files in /images/, but NOT in its subdirectories
List<Resource> images = ResourceUtils.getResources("/images/*");
```

### Cached access for frequently needed resources

```java
import guru.nicks.commons.utils.ResourceUtils;
import guru.nicks.commons.utils.ResourceUtils.CacheEntry;

import java.util.NoSuchElementException;
import java.util.Optional;

Optional<CacheEntry> maybe = ResourceUtils.findAndCacheResource("/templates", "welcome.html");

CacheEntry entry = ResourceUtils.getAndCacheResource("/templates", "welcome.html");
byte[] content = entry.content();
long length = entry.contentLength();       // long
String checksum = entry.checksum();        // e.g. for HTTP ETag / cache-busting URLs
```

Preload a whole directory once at startup so first requests are cache hits:

```java
ResourceUtils.loadResourcesToCache("/images");
```

### Build tag

```java
import guru.nicks.commons.utils.ResourceUtils;

String buildTag = ResourceUtils.getAppBuildTag();
// value order: Git commit ID -> build time -> current time; computed once, then cached
```

### Content type by extension

```java
import guru.nicks.commons.utils.ResourceUtils;

ResourceUtils.guessContentType("photo.jpg");  // image/jpeg
ResourceUtils.guessContentType("logo.PNG");   // image/png
ResourceUtils.guessContentType("anim.gif");   // image/gif
ResourceUtils.guessContentType("data.bin");   // application/octet-stream (fallback)
ResourceUtils.guessContentType(null);         // application/octet-stream
```

### Path normalization

```java
import guru.nicks.commons.utils.ResourceUtils;

ResourceUtils.normalizePathPrefix("/images");   // "/images/"
ResourceUtils.normalizePathPrefix("/images/");  // "/images/"
ResourceUtils.normalizePathPrefix("");          // system-dependent separator (or just "/")
```

## Notes

- **Untrusted filenames are safe**: `filename` is normalized (`FilenameUtils.normalize(name, true)`), so `../`
  traversal above `path` is impossible; `path` is expected from app config and is trusted.
- The cache holds raw bytes keyed by resource path, TTL 1 day refreshed on access (hot entries never expire); total
  weight ≤ 20 MB, entries whose content exceeds 1 MB are re-read on every call instead of being cached.
- Cache misses are not cached: a resource that does not exist keeps costing a lookup on each call.
- `CacheEntry` is a record with a `byte[]` field, so its `equals()`/`hashCode()` use array identity — entries are
  keyed by path and never compared by content.
- `getAppBuildTag()` falls back to current time if Spring build/git info beans are unavailable; the value is a JSON
  checksum, so it is stable within one JVM run. Transform it (e.g. to hex) before using it in URLs or filenames.
- `getResources(...)` throws (wrapping `IOException`) only if the pattern itself cannot be resolved; missing files are
  simply filtered out (`Resource::exists`).

## See Also

- [ChecksumUtils](crypto/ChecksumUtils.md) — JSON checksum used by `CacheEntry.checksum()` and `getAppBuildTag()`
- [TransformUtils](TransformUtils.md) — stringify cached entries for logging
- [DurationStatistics](DurationStatistics.md) — measure how hot the cached path actually is
- [Module README](../../../../../README.md)
- [ResourceUtils.feature](../../../../../src/test/resources/cucumber/ResourceUtils.feature) — BDD scenarios
