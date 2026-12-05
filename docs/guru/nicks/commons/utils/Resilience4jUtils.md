# Resilience4jUtils

`guru.nicks.commons.utils.Resilience4jUtils` — module `commons-utils`.

Creates shared Resilience4j `Retry`, `CircuitBreaker` and `RateLimiter` instances with default settings for
**programmatic** use in non-bean classes (plain services, helpers, static contexts). For Spring beans, prefer storing
Resilience4j settings in application config and using annotations such as `@Retry` instead.

## Overview

- One shared registry per artifact type (retry / circuit breaker / rate limiter), created with
  `RetryRegistry.ofDefaults()` etc.
- Same name → same instance: calling a factory twice with the same name returns the already-created artifact.
- Default settings come from `RetryConfig`, `CircuitBreakerConfig`, `RateLimiterConfig` of Resilience4j.
- All classes annotated with Lombok `@UtilityClass` are called statically.
- For customized settings, register the artifact under your name in the underlying registry first — this utility
  returns existing instances by name.

## Quick Start

```java
import guru.nicks.commons.utils.Resilience4jUtils;

import io.github.resilience4j.circuitbreaker.CallNotPermittedException;
import io.github.resilience4j.circuitbreaker.CircuitBreaker;
import io.github.resilience4j.ratelimiter.RequestNotPermitted;
import io.github.resilience4j.ratelimiter.RateLimiter;
import io.github.resilience4j.retry.Retry;

public class PaymentGatewayClient {

    private final Retry retry = Resilience4jUtils.createDefaultRetrier("paymentGateway");
    private final CircuitBreaker circuitBreaker = Resilience4jUtils.createDefaultCircuitBreaker("paymentGateway");
    private final RateLimiter rateLimiter = Resilience4jUtils.createDefaultRateLimiter("paymentGateway");

    public String charge(String orderId) {
        return rateLimiter.executeSupplier(() ->
                circuitBreaker.executeSupplier(() ->
                        retry.executeSupplier(() -> doCharge(orderId))));
    }

    private String doCharge(String orderId) {
        return "charged:" + orderId;
    }

}
```

## Examples

### Retry

```java
import guru.nicks.commons.utils.Resilience4jUtils;
import io.github.resilience4j.retry.Retry;

Retry retry = Resilience4jUtils.createDefaultRetrier("flaky-downstream");

String result = retry.executeSupplier(() -> unreliableRemoteCall());
// after all attempts fail, the ORIGINAL exception is re-thrown
```

### Circuit breaker

```java
import guru.nicks.commons.utils.Resilience4jUtils;
import io.github.resilience4j.circuitbreaker.CallNotPermittedException;
import io.github.resilience4j.circuitbreaker.CircuitBreaker;

CircuitBreaker breaker = Resilience4jUtils.createDefaultCircuitBreaker("downstream-api");

try {
    breaker.executeSupplier(() -> callRemoteApi());
} catch (CallNotPermittedException e) {
    // circuit is OPEN - fail fast without hitting the remote API
}
```

### Rate limiter

```java
import guru.nicks.commons.utils.Resilience4jUtils;
import io.github.resilience4j.ratelimiter.RateLimiter;
import io.github.resilience4j.ratelimiter.RequestNotPermitted;

RateLimiter limiter = Resilience4jUtils.createDefaultRateLimiter("expensive-operation");

try {
    limiter.executeSupplier(() -> performExpensiveOperation());
} catch (RequestNotPermitted e) {
    // rate limit exceeded for this period
}
```

### Name-based reuse

```java
// both calls return the SAME Retry instance (shared static registry, one per artifact type)
Retry a = Resilience4jUtils.createDefaultRetrier("email-sender");
Retry b = Resilience4jUtils.createDefaultRetrier("email-sender");
// a == b
```

## Notes

- This utility is for **non-bean** code. In Spring beans, configure Resilience4j via application config
  (`resilience4j.*` properties) and annotate methods with `@Retry`, `@CircuitBreaker`, `@RateLimiter` instead.
- Instances live in static registries shared by the whole JVM; names are the only isolation mechanism — pick unique,
  stable names.
- Only **default** configurations can be created through this utility; to tune limits, thresholds and durations, work
  with the underlying Resilience4j registries directly.
- Exceptions to catch: `CallNotPermittedException` (open circuit), `RequestNotPermitted` (rate limit). After retries
  are exhausted, the last original exception propagates.

## See Also

- [RetryUtils](retry/RetryUtils.md) — retry logic built on the module's own configuration
- [FutureUtils](FutureUtils.md) — async helpers to combine with resilience decorators
- [Module README](../../../../../README.md)
- [Resilience4jUtils.feature](../../../../../src/test/resources/cucumber/Resilience4jUtils.feature) — BDD scenarios
