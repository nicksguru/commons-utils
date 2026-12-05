# RetryConfig
`guru.nicks.commons.utils.retry.RetryConfig` — module `commons-utils`.

An interface describing the parameters of exponential-backoff retry logic. It is a configuration holder consumed by [RetryUtils](RetryUtils.md); you normally implement it (anonymously, or as a Spring bean) to tune delays and retry budgets, and pass it to `RetryUtils.getWithRetry(...)`.

## Overview
- Three tunables, each with a default implementation:
  - `getBaseDelay()` — delay before the first retry (default `DEFAULT_BASE_DELAY` = 10 s).
  - `getGrowthFactor()` — exponent base for backoff growth (default `DEFAULT_FACTOR` = 1.5).
  - `getMaxRetryAttempts()` — max. retries, **not** counting the initial attempt (default `DEFAULT_MAX_RETRY_ATTEMPTS` = 7); `0` means no retries.
- All methods are `default`, so you only override what you need.
- Maximum total waiting time is `baseDelay * (factor^0 + factor^1 + ... + factor^n)`. With the defaults (10 s, 1.5, 7 retries) that is ≈ 5.3 minutes.
- Values are validated by `RetryUtils` when a retry starts, not by the config itself.

## Quick Start
The interface has no abstract methods, so it cannot be targeted by a lambda — use an anonymous class (or a named class / bean):

```java
import guru.nicks.commons.utils.retry.RetryConfig;
import guru.nicks.commons.utils.retry.RetryUtils;

import java.time.Duration;

RetryConfig config = new RetryConfig() {
    @Override
    public Duration getBaseDelay() {
        return Duration.ofSeconds(2);
    }

    @Override
    public int getMaxRetryAttempts() {
        return 3; // 1 initial attempt + 3 retries = up to 4 attempts
    }
    // getGrowthFactor() stays at the default 1.5
};

String result = RetryUtils.getWithRetry(config, ctx -> callFlakyService(), (e, ctx) -> log.warn("Retry failed", e));
```

## Examples

### Using the all-default configuration
If the defaults (10 s base delay, factor 1.5, 7 retries) suit you, an empty anonymous class is enough:

```java
import guru.nicks.commons.utils.retry.RetryConfig;
import guru.nicks.commons.utils.retry.RetryUtils;

String value = RetryUtils.getWithRetry(new RetryConfig() {}, ctx -> fetchValue(), (e, ctx) -> {});
```

### Overriding only the growth factor
Fast-growing backoff for expensive operations (e.g. avoid hammering a rate-limited API):

```java
import guru.nicks.commons.utils.retry.RetryConfig;

import java.time.Duration;

RetryConfig slowBackoff = new RetryConfig() {
    @Override
    public float getGrowthFactor() {
        return 2.0F; // delays: 10s, 20s, 40s, 80s, ...
    }
};
```

### Reading the built-in defaults
The defaults are public constants — useful for deriving custom values from them:

```java
import guru.nicks.commons.utils.retry.RetryConfig;

import java.time.Duration;

RetryConfig derived = new RetryConfig() {
    @Override
    public Duration getBaseDelay() {
        return RetryConfig.DEFAULT_BASE_DELAY.multipliedBy(2); // 20 s
    }

    @Override
    public int getMaxRetryAttempts() {
        return RetryConfig.DEFAULT_MAX_RETRY_ATTEMPTS - 4;    // 3 retries
    }
    // DEFAULT_FACTOR = 1.5F
};
```

### No retries: fail on the first error
`getMaxRetryAttempts() == 0` means a single attempt, no waiting between anything:

```java
RetryConfig noRetry = new RetryConfig() {
    @Override
    public int getMaxRetryAttempts() {
        return 0;
    }
};
```

## Notes
- `getMaxRetryAttempts()` counts retries only: the initial attempt is separate, so `7` means up to 8 total attempts.
- Retry delay sequence: attempt 1 fails → wait `baseDelay * factor^0`, attempt 2 fails → wait `baseDelay * factor^1`, etc.
- Invalid values (`null`/negative base delay, non-positive factor, negative max retries) cause `IllegalArgumentException` / `NullPointerException` at retry time inside `RetryUtils` — validate early if the config comes from user input.
- Prefer defining one reusable config bean over anonymous classes scattered through the codebase.

## See Also
- [RetryUtils](RetryUtils.md) — executes code using this configuration
- [Module README](../../../../../../README.md)
- Cucumber tests exercising this config: [RetryUtils.feature](../../../../../../src/test/resources/cucumber/retry/RetryUtils.feature)
