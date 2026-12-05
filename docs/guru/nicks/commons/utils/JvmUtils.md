# JvmUtils

`guru.nicks.commons.utils.JvmUtils` — module `commons-utils`.

A Lombok `@UtilityClass` (all members are static) that reports JVM heap memory (max/free) as Spring `DataSize` values, caching results for a short TTL because `Runtime` calls are relatively expensive. Reach for it when you need memory figures for health checks, adaptive throttling, or logging.

## Overview

- `getMaxMemory()`: maximum heap available to the JVM (`-Xmx`), cached for 120 seconds.
- `getFreeMemory()`: free heap memory, cached for the same TTL.
- Both return `org.springframework.util.unit.DataSize` (convert with `.toMegabytes()`, `.toBytes()`, etc.).
- `invalidateCache()`: drops cached values (mainly for tests).
- Nested `DirectMemoryAccessor`: uncached raw `Runtime` accessors (`@VisibleForTesting`).

## Quick Start

```java
import guru.nicks.commons.utils.JvmUtils;

import org.springframework.util.unit.DataSize;

DataSize maxMemory = JvmUtils.getMaxMemory();
DataSize freeMemory = JvmUtils.getFreeMemory();

long maxMegabytes = maxMemory.toMegabytes();
```

## Examples

### Report memory figures

```java
import guru.nicks.commons.utils.JvmUtils;

import org.springframework.util.unit.DataSize;

public void logMemoryPressure() {
    DataSize max = JvmUtils.getMaxMemory();
    DataSize free = JvmUtils.getFreeMemory();

    double usedPercent = 100.0 * (max.toBytes() - free.toBytes()) / max.toBytes();
    // values may be up to 120 seconds stale (cached)
}
```

### Force fresh values (e.g. in tests)

```java
import guru.nicks.commons.utils.JvmUtils;

JvmUtils.invalidateCache(); // next getMaxMemory()/getFreeMemory() call re-reads the JVM

DataSize freshFreeMemory = JvmUtils.getFreeMemory();
```

### Bypass the cache entirely

The nested `DirectMemoryAccessor` class exposes raw, uncached `Runtime` values:

```java
import guru.nicks.commons.utils.JvmUtils.DirectMemoryAccessor;

long totalBytes = DirectMemoryAccessor.getTotalMemoryBytes();
long maxBytes = DirectMemoryAccessor.getMaxMemoryBytes();
long freeBytes = DirectMemoryAccessor.getFreeMemoryBytes();
```

Intended primarily for testing cache-expiration logic, not for production hot paths.

## Notes

- **Staleness**: values are cached for `JvmUtils.CACHE_TTL_SECONDS` (120) seconds — do not rely on them as a real-time memory gauge; call `invalidateCache()` when a fresh snapshot is essential.
- **No `-Xmx` set**: `Runtime.maxMemory()` returns `Long.MAX_VALUE`; `getMaxMemory()` maps that case to the *total* memory instead, so callers get a sane number.
- **Scope**: "free memory" is free JVM *heap* (`Runtime.freeMemory()`), not free operating-system RAM.
- **Thread safety**: the internal cache is a Caffeine cache, so all methods are thread-safe.
- The cache TTL is exposed as the public constant `CACHE_TTL_SECONDS` (120).

## See Also

- Cucumber feature: [JvmUtils.feature](../../../../../src/test/resources/cucumber/JvmUtils.feature)
- [DurationStatistics](DurationStatistics.md) — lock-free execution-time statistics
- [Module README](../../../../../README.md)
