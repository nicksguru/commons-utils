# FutureUtils

`guru.nicks.commons.utils.FutureUtils` — module `commons-utils`.

A Lombok `@UtilityClass` (all members are static) for running `Supplier`/`Runnable` batches in parallel on virtual threads with an optional concurrency limit, plus MDC-aware task submission so log context survives thread hops.

## Overview

- `getInParallel(...)`: run `Supplier<T>` tasks concurrently, await completion, return results **in input order**.
- `runInParallel(...)`: same for side-effect-only `Runnable` tasks (no results).
- Concurrency is limited by a semaphore — the point is to cap memory-/IO-heavy workers, not threads (virtual threads scale to millions).
- `VIRTUAL_THREAD_EXECUTOR`: shared unbounded virtual-thread-per-task `Executor`, intended to be reused everywhere.
- `captureMdcForChildThreads()`: wraps the shared executor to propagate (and clear) a snapshot of the caller's SLF4J `MDC` to child threads.

## Quick Start

```java
import guru.nicks.commons.utils.FutureUtils;

import java.util.List;

List<String> results = FutureUtils.getInParallel(
        List.of(
                () -> fetchUserProfile("alice"),
                () -> fetchUserProfile("bob"),
                () -> fetchUserProfile("carol")),
        3); // max concurrent tasks

// results.size() == 3, in the same order as the tasks; blocks until all tasks complete
```

## Examples

### Run suppliers with a concurrency limit

```java
import guru.nicks.commons.utils.FutureUtils;

import java.util.Collection;
import java.util.List;
import java.util.function.Supplier;

Collection<Supplier<byte[]>> tasks = orderIds.stream()
        .<Supplier<byte[]>>map(id -> () -> pdfService.render(id))
        .toList();

// at most 10 heavy renders in flight at any moment
List<byte[]> pdfs = FutureUtils.getInParallel(tasks, 10);
```

The 1-arg overload `getInParallel(tasks)` runs everything at once (batch size = task count). `null` or empty input returns `List.of()`.

### Run side-effect tasks (fire and await)

```java
import guru.nicks.commons.utils.FutureUtils;

import java.util.List;

FutureUtils.runInParallel(
        List.of(
                () -> emailService.sendWelcome(user),
                () -> searchService.reindex(user)),
        4); // 2-arg form limits concurrency

// 1-arg form: runInParallel(tasks) launches all tasks at once and waits
```

Method returns after **all** tasks finish; a failing task is logged (ERROR level with task number) and propagates via `join()` as `CompletionException`.

### Preserve MDC across async boundaries

Plain `CompletableFuture.supplyAsync` loses the caller's MDC (trace IDs, tenant IDs). Capture it once and pass the wrapped executor:

```java
import guru.nicks.commons.utils.FutureUtils;

import java.util.concurrent.CompletableFuture;
import java.util.concurrent.Executor;

// snapshot of THIS thread's MDC, taken at this line
Executor mdcExecutor = FutureUtils.captureMdcForChildThreads();

var future = CompletableFuture.supplyAsync(() -> orderService.load(orderId), mdcExecutor);
// logs inside orderService.load see the parent thread's %X values
```

Or use the shared virtual-thread executor directly when MDC does not matter:

```java
import guru.nicks.commons.utils.FutureUtils;

var future = CompletableFuture.runAsync(
        () -> heavyJob.execute(), FutureUtils.VIRTUAL_THREAD_EXECUTOR);
```

## Notes

- **Blocking API**: `getInParallel`/`runInParallel` block until every future completes; a failed future surfaces as `CompletionException` from the underlying `join()`.
- **Null tasks are not dropped**: a `null` element in the task collection becomes a failed future (`CompletionException` wrapping `IllegalArgumentException`), preserving 1:1 index correspondence with the input.
- **Validation**: `maxConcurrentTasks <= 0` throws `IllegalArgumentException`, but only when the task collection is non-empty.
- **Interruption**: acquiring a semaphore permit on an interrupted thread throws `IllegalStateException` (after re-interrupting); already submitted tasks still complete, but their results are lost.
- **MDC snapshot timing**: the context is captured exactly once — when `captureMdcForChildThreads()` is called — not per task. The executor clears MDC after each task, so it can be reused safely.
- Every failed task is logged by the utility itself (`log.error`), so callers rarely need to add their own logging on `CompletionException`.

## See Also

- Cucumber feature: [FutureUtils.feature](../../../../../src/test/resources/cucumber/FutureUtils.feature)
- [TransformUtils](TransformUtils.md) — collection/supplier helpers used internally by `runInParallel`
- [LockUtils](LockUtils.md) — synchronization utilities
- [Module README](../../../../../README.md)
