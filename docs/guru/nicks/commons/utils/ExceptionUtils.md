# ExceptionUtils

`guru.nicks.commons.utils.ExceptionUtils` — module `commons-utils`.

A Lombok `@UtilityClass` (all methods are static) for exception handling chores: compact log-friendly stack traces, unwrapping reflection wrappers, sneaky rethrows, and creating exceptions from a cause via cached factory functions.

## Overview

- `formatWithCompactStackTrace(...)`: one-line message + root cause + stack trace with trivial infrastructure frames (reflection, servlet/filter machinery, proxies, HTTP clients, containers) omitted.
- `unwrapInvocationTargetException(...)`: peels off up to 100 nested `InvocationTargetException` layers.
- `sneakyThrow(...)`: rethrow checked exceptions without declaring them.
- `getExceptionFactory(...)` / `getBusinessExceptionFactory(...)`: cached `Function<Throwable, ...>` factories that instantiate exception classes via their `(Throwable)` constructor (MethodHandle-based, faster than plain reflection).

## Quick Start

```java
import guru.nicks.commons.utils.ExceptionUtils;

try {
    someService.callRemoteApi();
} catch (RuntimeException e) {
    // compact, log-friendly representation instead of dozens of framework frames
    log.error(ExceptionUtils.formatWithCompactStackTrace(e));
}
```

## Examples

### Compact stack trace for logging

```java
import guru.nicks.commons.utils.ExceptionUtils;

String formatted = ExceptionUtils.formatWithCompactStackTrace(someThrowable);
// Shape: "com.example.MyException('boom') with root cause: java.net.ConnectException('timeout').
//        Stack trace with trivial frames omitted:
//            at com.example.MyService.call(...)"
```

Frames whose class name starts with any prefix in `ExceptionUtils.OMITTED_CLASS_PREFIXES` (e.g. `org.springframework.aop.framework.`, `jakarta.servlet.`, `feign.`) are dropped. A `null` argument yields an empty string.

### Unwrapping reflection wrappers

Spring controllers (3.5.3+) and `Method.invoke` often hide the real exception behind `InvocationTargetException` — sometimes several layers deep:

```java
import guru.nicks.commons.utils.ExceptionUtils;

Throwable real = ExceptionUtils.unwrapInvocationTargetException(invocationTargetException);
// circular references are guarded: at most 100 layers are unwrapped
```

### Sneaky throw (exception transparency)

```java
import guru.nicks.commons.utils.ExceptionUtils;
import java.io.IOException;

// rethrow a checked exception without declaring it, keeping the original instance unwrapped
void transmit(byte[] data) {
    try {
        socket.write(data);
    } catch (IOException e) {
        throw ExceptionUtils.sneakyThrow(e);
    }
}
```

Passing `null` results in a `NullPointerException`, mirroring plain `throw null` semantics.

### Exception factories

The exception class must have (together with the class itself) a **public** constructor accepting a `(nullable) Throwable`; otherwise an `IllegalStateException` is thrown on first use.

```java
import guru.nicks.commons.exception.BusinessException;
import guru.nicks.commons.utils.ExceptionUtils;

import java.util.function.Function;

public class OrderNotFoundException extends BusinessException {
    public OrderNotFoundException(Throwable cause) {
        super(cause);
    }
}

Function<Throwable, BusinessException> factory =
        ExceptionUtils.getBusinessExceptionFactory(OrderNotFoundException.class);

BusinessException e = factory.apply(originalCause);
```

For plain `RuntimeException` subclasses the same works via `getExceptionFactory(OrderNotFoundException.class)`-style call:

```java
Function<Throwable, RuntimeException> runtimeFactory =
        ExceptionUtils.getExceptionFactory(IllegalStateException.class);
```

Factories are cached per class in a Caffeine cache with *weak keys*, so dynamically loaded classes do not pin their classloaders.

## Notes

- `formatWithCompactStackTrace(null)` returns `""`, never throws.
- Don't confuse this class with Apache Commons `org.apache.commons.lang3.exception.ExceptionUtils` (used internally for root-cause resolution).
- Factory caches are bounded (`CacheConstants.DEFAULT_CAFFEINE_CACHE_CAPACITY` = 300 entries) with weak keys — safe for dynamic classloading environments.
- `sneakyThrow` is declared `throws T`, so `throw ExceptionUtils.sneakyThrow(e);` satisfies the compiler that the method can terminate; it never returns normally.
- The `OMITTED_CLASS_PREFIXES` set is public and immutable (`Set.of`) — extend it only via your own copy, not by mutation.

## See Also

- Cucumber feature: [ExceptionUtils.feature](../../../../../src/test/resources/cucumber/ExceptionUtils.feature)
- [FutureUtils](FutureUtils.md) — parallel execution utilities that also log failures
- [Module README](../../../../../README.md)
