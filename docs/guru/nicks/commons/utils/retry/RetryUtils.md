# RetryUtils
`guru.nicks.commons.utils.retry.RetryUtils` — module `commons-utils`.

Static utility that executes a function with exponential backoff until it succeeds or the retry budget (from [RetryConfig](RetryConfig.md)) is exhausted. Use it to wrap flaky calls — remote services, lock acquisition, I/O — without scattering hand-written retry loops.

## Overview
- `getWithRetry(config, code, exceptionLogger)` — runs `code`, retrying on any `Exception` with growing delays.
- Backoff math: `nextDelay = baseDelay * growthFactor^retriesMade`, driven by your `RetryConfig`.
- A `RetryUtils.Context` object is handed to both the code and the logger, exposing `getRetriesMade()`, `getNextDelay()`, etc.
- The exception logger runs after **every** failed attempt, including the final one; exceptions thrown *by the logger* are logged and swallowed.
- Honors thread interruption: retries abort instead of busy-retrying with zero delay.
- Runs on the calling thread (blocking `Thread.sleep` between attempts) — not for reactive code.

## Quick Start
```java
import guru.nicks.commons.utils.retry.RetryConfig;
import guru.nicks.commons.utils.retry.RetryUtils;

import java.time.Duration;

String result = RetryUtils.getWithRetry(
        new RetryConfig() {
            @Override
            public Duration getBaseDelay() {
                return Duration.ofSeconds(10);
            }

            @Override
            public int getMaxRetryAttempts() {
                return 3; // initial attempt + 3 retries = 4 attempts max
            }
        },
        context -> callFlakyService(),                                   // code to run
        (e, context) -> log.error("Attempt #{} failed: {}",
                context.getRetriesMade(), e.getMessage(), e));           // exception logger
```

Or with the full default configuration (10 s delay, factor 1.5, 7 retries):

```java
String result = RetryUtils.getWithRetry(new RetryConfig() {}, ctx -> callFlakyService(), (e, ctx) -> {});
```

## Examples

### Returning a value from a flaky call
The code is a `Function<Context, T>`; the first successful result is returned:

```java
import guru.nicks.commons.utils.retry.RetryConfig;
import guru.nicks.commons.utils.retry.RetryUtils;

import java.util.UUID;

RetryConfig config = new RetryConfig() {};

UUID id = RetryUtils.getWithRetry(
        config,
        context -> remoteClient.fetchUuid(),           // may throw; retried on failure
        (e, context) -> log.warn("Fetch failed, retry #{} next delay {}: {}",
                context.getRetriesMade(), context.getNextDelay(), e.getMessage()));
```

### Inspecting `Context` inside the retried code
`Context.getRetriesMade()` is `0` during the initial attempt, `1` during the first retry, and so on:

```java
String data = RetryUtils.getWithRetry(config, context -> {
        if (context.getRetriesMade() > 0) {
            log.info("Re-attempt #{} with next delay {}", context.getRetriesMade(), context.getNextDelay());
        }
        return remoteClient.fetchData();
    },
    (e, context) -> log.error("Attempt failed", e));
```

### Logging with a method reference
The logger is a `BiConsumer<Exception, Context>` — any matching method works. It is invoked even after the attempt that exhausts the retry budget:

```java
private void logRetryFailure(Exception e, RetryUtils.Context context) {
    log.error("Attempt #{} of {} failed: {}", context.getRetriesMade(),
            context.getMaxRetryAttempts() + 1, e.getMessage(), e);
}

// usage
String result = RetryUtils.getWithRetry(config, ctx -> callService(), this::logRetryFailure);
```

### No retries — single attempt
With `getMaxRetryAttempts() == 0`, the code runs once and any exception propagates immediately:

```java
RetryConfig noRetry = new RetryConfig() {
    @Override
    public int getMaxRetryAttempts() {
        return 0;
    }
};

String result = RetryUtils.getWithRetry(noRetry, ctx -> callService(), (e, ctx) -> log.error("Failed: {}", e.getMessage()));
```

## Notes
- **Attempt counting:** the first attempt is not a retry; `maxRetryAttempts = 3` means up to 4 executions total. In the logger, `Context.getRetriesMade()` is `1` after the very first failure.
- **Failure propagation:** when the budget is exhausted, the last exception thrown by `code` is rethrown as-is — including checked exceptions (the method uses Lombok `@SneakyThrows`), so a `catch` for checked types may be flagged by the compiler as unreachable.
- **Logger failures are contained:** an exception thrown inside `exceptionLogger` is logged (not propagated), and the retry loop continues or aborts as configured.
- **Interruption:** if the thread is interrupted while sleeping between attempts, the interrupt flag is restored and an `IllegalStateException` is thrown — retries are abandoned rather than busy-retrying.
- **Blocking:** attempts and sleeps happen on the caller's thread; don't use it inside event-loop/reactive threads.
- **Validation:** `null` config/code/logger throw `NullPointerException`; negative base delay, negative max retries, or non-positive factor throw `IllegalArgumentException` when the retry starts.
- The class is a Lombok `@UtilityClass`: call `RetryUtils.getWithRetry(...)` statically, never instantiate it.

## See Also
- [RetryConfig](RetryConfig.md) — configuring delays and retry budgets
- [Module README](../../../../../../README.md)
- Cucumber tests: [RetryUtils.feature](../../../../../../src/test/resources/cucumber/retry/RetryUtils.feature)
