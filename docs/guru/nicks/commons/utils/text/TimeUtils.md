# TimeUtils

`guru.nicks.commons.utils.text.TimeUtils` — module `commons-utils`.

Static utility class for time/duration chores: human-readable duration formatting, `H:M:S` parsing, millisecond-to-seconds conversion with fixed precision, and durations measured from an application-wide custom epoch. Use it to display durations to users and to work with a shifted time origin (e.g. counting uptime from application start).

## Overview

- `humanFormatDuration(Duration)` — "5 days 4 minutes 3 seconds"-style output; `null` yields `""`.
- `convertHmsDurationToSeconds(String)` — parses `h:m:s` (e.g. `1:2:3` → `3723`); blank yields `0`, invalid format throws `IllegalArgumentException`.
- `setCustomEpoch(Instant)` / `getCustomEpoch()` / `getDurationSinceCustomEpoch(Instant)` — application-wide time origin; if never set, the Unix epoch is used silently.
- `convertMillisToSeconds(long[, int])` and `round(double, int)` — `BigDecimal` conversions with `HALF_UP` rounding.
- The custom epoch field is `volatile` — write it once at startup, read from request threads safely.

## Quick Start

```java
import guru.nicks.commons.utils.text.TimeUtils;

import java.time.Duration;

String pretty = TimeUtils.humanFormatDuration(Duration.ofMinutes(90));
// -> "1 hour 30 minutes"

long seconds = TimeUtils.convertHmsDurationToSeconds("1:2:3");
// -> 3723
```

## Examples

### Human-readable durations

Zero elements are suppressed; the largest unit is days. Sub-second precision appears only when the whole duration is shorter than a second (and at least a millisecond) — otherwise it would print a confusing "0 seconds".

```java
import guru.nicks.commons.utils.text.TimeUtils;

import java.time.Duration;

TimeUtils.humanFormatDuration(Duration.ofDays(2).plusHours(3)); // -> "2 days 3 hours"
TimeUtils.humanFormatDuration(Duration.ofSeconds(90));          // -> "1 minute 30 seconds"
TimeUtils.humanFormatDuration(Duration.ofMillis(150));          // -> "0.15 seconds"
TimeUtils.humanFormatDuration(Duration.ZERO);                   // -> "0 seconds"
TimeUtils.humanFormatDuration(null);                            // -> ""
```

### Parsing `H:M:S` into seconds

All three components must be present (use `0` for absent ones); colons may be surrounded by spaces. Components are parsed as unsigned ints but the math is `long`, so hours far beyond `Integer.MAX_VALUE` seconds are fine.

```java
import guru.nicks.commons.utils.text.TimeUtils;

TimeUtils.convertHmsDurationToSeconds("0:12:34"); // -> 754
TimeUtils.convertHmsDurationToSeconds("0:0:12");  // -> 12
TimeUtils.convertHmsDurationToSeconds("1:2:3");   // -> 3723
TimeUtils.convertHmsDurationToSeconds("596524:0:0"); // -> 2147486400 (beyond int range)
TimeUtils.convertHmsDurationToSeconds(null);      // -> 0 (blank input yields 0)
```

### Working with a custom epoch

Set the application-wide epoch once at startup; afterwards `getDurationSinceCustomEpoch(Instant)` measures durations from it, preserving nanoseconds. If `setCustomEpoch` was never called, the method silently falls back to the Unix epoch.

```java
import guru.nicks.commons.utils.text.TimeUtils;

import java.time.Duration;
import java.time.Instant;

// once, e.g. in a startup bean
TimeUtils.setCustomEpoch(Instant.parse("2026-01-01T00:00:00Z"));

Instant customEpoch = TimeUtils.getCustomEpoch(); // -> 2026-01-01T00:00:00Z

Duration uptime = TimeUtils.getDurationSinceCustomEpoch(Instant.now());
// duration since the custom epoch, nanoseconds preserved
```

### Milliseconds to seconds with fixed precision

`convertMillisToSeconds(long)` defaults to 3 fraction digits; the overload takes any precision. Both round `HALF_UP` via `round(double, int)`.

```java
import guru.nicks.commons.utils.text.TimeUtils;

import java.math.BigDecimal;

BigDecimal a = TimeUtils.convertMillisToSeconds(1500);
// -> 1.500   (scale 3)

BigDecimal b = TimeUtils.convertMillisToSeconds(1234, 2);
// -> 1.23

BigDecimal c = TimeUtils.round(2.675, 2);
// -> 2.68   (HALF_UP rounding of a BigDecimal built via valueOf, not new Double)
```

## Notes

- **Global state:** `setCustomEpoch` mutates static state — call it once at startup, not per request. `getCustomEpoch()` throws `IllegalArgumentException` if the epoch was never set.
- `getDurationSinceCustomEpoch(Instant)` throws `IllegalArgumentException` if the timestamp is earlier than the custom epoch (this check only applies when a custom epoch is set).
- **Sub-second formatting:** `humanFormatDuration` drops sub-second remainders for durations ≥ 1 second (`Duration.ofMillis(2500)` → `"2 seconds"`); millis are shown only for sub-second durations (`"0.15 seconds"`).
- `humanFormatDuration(Duration)` returns `""` (not `null`) for a `null` argument.
- `convertHmsDurationToSeconds` tolerates spaces *around colons* (`"1 : 2 : 3"`) but not leading/trailing whitespace of the whole string (`" 1:2:3"` throws `IllegalArgumentException`). Each component must be a non-negative integer.
- `convertHmsDurationToSeconds` returns `0` for `null`/blank input rather than throwing.
- Rounding is always `RoundingMode.HALF_UP`; results are `BigDecimal` (immutable, exact).

## See Also

- [DurationStatistics](../DurationStatistics.md) — measuring/durations statistics around code blocks
- [TextUtils](TextUtils.md) — string helpers
- [Module README](../../../../../../README.md)
- Cucumber tests: [TimeUtils.feature](../../../../../../src/test/resources/cucumber/text/TimeUtils.feature)
