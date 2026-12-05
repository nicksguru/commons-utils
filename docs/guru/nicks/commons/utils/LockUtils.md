# LockUtils

`guru.nicks.commons.utils.LockUtils` — module `commons-utils`.

Lambda-style helpers around a single `java.util.concurrent.locks.StampedLock`: run a value-producing block either
optimistically (with automatic retry under a pessimistic read lock) or under the exclusive write lock. Use it whenever
you guard an in-memory structure with a `StampedLock` and don't want to hand-manage stamps.

## Overview

- `withOptimisticReadOrRetry(...)` — try an optimistic read first (usually lock-free), fall back to a blocking read
  lock only if a writer intervened.
- `withExclusiveLock(...)` — acquire the write lock, run the block, always release.
- Both methods accept a `Supplier<T>`; the result may be `null`. Use
  [TransformUtils.toSupplier(Runnable)](TransformUtils.md) to wrap a `Runnable`.
- Arguments are validated up front (`lock`, `resultSupplier` must not be `null`; the message contains the argument
  name).
- All classes annotated with Lombok `@UtilityClass` are called statically.

## Quick Start

```java
import guru.nicks.commons.utils.LockUtils;

import java.util.concurrent.locks.StampedLock;

public class PointHistory {

    private final StampedLock lock = new StampedLock();
    private volatile double x, y;

    public double distanceFromOrigin() {
        // lock-free in the common case; blocks only if a writer holds the lock
        return LockUtils.withOptimisticReadOrRetry(lock, () -> Math.sqrt(x * x + y * y));
    }

    public void move(double newX, double newY) {
        LockUtils.withExclusiveLock(lock, () -> {
            x = newX;
            y = newY;
            return null; // Supplier<Void>
        });
    }

}
```

## Examples

### Optimistic read with automatic retry

The supplier runs once against an optimistic stamp. If the stamp fails validation (a write lock was acquired in the
meantime), the supplier is executed **again** under a real read lock and that result is returned. If a write lock is
already held when the call starts (`tryOptimisticRead()` returns stamp `0`), the wasted optimistic pass is skipped and
the supplier runs once, under the read lock.

```java
List<String> snapshot = LockUtils.withOptimisticReadOrRetry(lock, () -> List.copyOf(items));
```

Keep the supplier **side-effect free** — it may run more than once under contention.

### Exclusive (write) lock

Waits until the lock is released by its current holder, runs the block, and releases the lock even if the block throws.

```java
String updated = LockUtils.withExclusiveLock(lock, () -> {
    items.add("new-item");
    return "ok";
});
```

### Wrapping a Runnable instead of a Supplier

The methods require a `Supplier`; convert void blocks with [TransformUtils](TransformUtils.md):

```java
import static guru.nicks.commons.utils.TransformUtils.toSupplier;

LockUtils.withExclusiveLock(lock, toSupplier(() -> counter.incrementAndGet()));
```

## Notes

- The optimistic path may **re-execute** the supplier (at most twice: once optimistically, once under the read lock).
  Never pass a supplier with side effects (counters, I/O, sends).
- If the write lock is already held on entry, the optimistic attempt is skipped entirely — the supplier is not invoked
  against a stamp that can never validate.
- Results may be `null`; both methods are annotated `@Nullable`.
- Single-`StampedLock` scope: both methods assume the same lock guards the data the supplier reads/writes. No
  deadlock detection is performed — do not call `withExclusiveLock` re-entrantly on the same lock from the same thread
  while holding it.

## See Also

- [TransformUtils](TransformUtils.md) — `toSupplier(Runnable)` / `toFunction(Consumer)` converters
- [ReflectionUtils](ReflectionUtils.md) — cached, thread-safe reflection helpers
- [Module README](../../../../../README.md)
- [LockUtils.feature](../../../../../src/test/resources/cucumber/LockUtils.feature) — BDD scenarios (contention,
  retry counts, null-argument handling)
