# DurationStatistics

`guru.nicks.commons.utils.DurationStatistics` — module `commons-utils`.

Accumulates call counts and total execution time per key (typically a request URI) in a lock-free, thread-safe way, and renders a short human-readable summary. Reach for it when you need lightweight "how slow is this endpoint on average?" statistics without a metrics backend.

## Overview

- Per-key statistics stored in a bounded Caffeine cache: `maximumSize(maxKeys)` + `expireAfterWrite(retentionPeriod)`, which caps RAM usage under DoS or many unique URIs.
- Lock-free accumulation via `LongAccumulator` — updates may be *deferred* under high concurrency, so reported values are approximate.
- One call (`accumulateMillis`) both records a data point and returns the updated summary string.
- Values saturate at `Long.MAX_VALUE` instead of overflowing.
- Inner `DurationAccumulator` can be used standalone as a simple call-count/total-time accumulator.

## Quick Start

```java
import guru.nicks.commons.utils.DurationStatistics;

import java.time.Duration;

// retain statistics for at most 1000 distinct URIs, for 30 days each
var stats = new DurationStatistics(1_000, Duration.ofDays(30));

// e.g. at the end of a request handler / filter
long tookMillis = 42; // measure your request duration here
String summary = stats.accumulateMillis("/api/orders", tookMillis);
// e.g. "42ms average after 1.2k calls during past 30 days" ("" on the very first call,
// because the asynchronous update is not visible yet)
```

Constructor arguments are validated (`IllegalArgumentException` on failure): `maxKeys` must be zero or positive, `retentionPeriod` must be strictly positive.

## Examples

### Recording a call and getting the summary

```java
DurationStatistics stats = new DurationStatistics(10_000, Duration.ofDays(7));

// null key is treated as an empty string; negative millis are ignored
String summary = stats.accumulateMillis(null, -5);
```

The returned string embeds the retention period in human form, e.g.:

```text
123ms average after 4.5k calls during past 7 days
```

### Standalone accumulator (no cache)

`DurationAccumulator` is a public static nested class usable on its own:

```java
import guru.nicks.commons.utils.DurationStatistics.DurationAccumulator;

var accumulator = new DurationAccumulator();

double average = accumulator.accumulateMillis(120); // adds 1 call + 120ms, returns average
long calls = accumulator.getTotalCalls();           // 1
long totalMillis = accumulator.getTotalMillis();    // 120

double avgAgain = accumulator.getAverageMillis();   // 120.0, or -1 if no calls yet
```

### Building your own keyed statistics

The outer class is just a Caffeine cache of `DurationAccumulator`s; if you want the raw accumulators per key, wrap them yourself:

```java
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;
import guru.nicks.commons.utils.DurationStatistics.DurationAccumulator;

import java.time.Duration;

Cache<String, DurationAccumulator> cache = Caffeine.newBuilder()
        .maximumSize(1_000)
        .expireAfterWrite(Duration.ofDays(30))
        .build();

DurationAccumulator acc = cache.get("/api/orders", key -> new DurationAccumulator());
double avg = acc.accumulateMillis(75);
```

## Notes

- **Approximate values**: both counters use `LongAccumulator`. Under contention, updates are deferred and may be temporarily invisible — `accumulateMillis` can therefore return `""` right after a call, and `getTotalCalls()`/`getAverageMillis()` should not be treated as exact.
- **Saturation**: if a counter would exceed `Long.MAX_VALUE`, it is pinned at `Long.MAX_VALUE` forever.
- **Negative millis are ignored** (no call is counted); `null` keys become `""`.
- **Eviction**: with more unique keys than `maxKeys`, old entries are evicted, silently resetting their statistics. After `retentionPeriod` of inactivity (write-time based), an entry's statistics start from scratch.
- The `@RequiredArgsConstructor` on the class also implies a constructor taking `(Cache, String)` — use the public `(int maxKeys, Duration retentionPeriod)` constructor instead; the cache field is implementation detail.

## See Also

- [TimeUtils](text/TimeUtils.md) — renders the retention period in human form inside the summary string
- [TextUtils](text/TextUtils.md) — formats the call count magnitude (e.g. `1.2k`)
- [Module README](../../../../../README.md)
