# InMemoryCacheUtils

`guru.nicks.commons.utils.InMemoryCacheUtils` — module `commons-utils`.

A Lombok `@UtilityClass` (all methods are static) that registers Caffeine-backed `CacheManager` beans in the Spring `ApplicationContext`, driven by `CacheProperties` (`cache.*` configuration properties). It replaces the default cache manager and creates extra ones named after fixed TTL values, so `@Cacheable` annotations can pick a TTL just by bean name.

## Overview

- `replaceDefaultCacheManager(...)`: registers a **primary** cache manager bean `cacheManagerOverridden` with the default TTL (30 days by default) — used by `@Cacheable` without an explicit `cacheManager` attribute.
- `configureAdditionalCacheManagers(...)`: creates one cache manager per configured duration (minutes/hours/days), named `memory-<value><unit>`, e.g. `memory-5minutes`, `memory-1hours`, `memory-7days`.
- Each cache caps entries (`maxEntriesPerCacheManager`) and expires entries after write (TTL), with eager eviction of expired entries via `Scheduler.systemScheduler()`.
- Optionally transaction-aware: when `cache.transactionAware=true`, managers are wrapped in `TransactionAwareCacheManagerProxy`.
- Must run early — before beans whose `@Cacheable` methods need the managers.

## Quick Start

```java
import guru.nicks.commons.cache.domain.CacheProperties;
import guru.nicks.commons.utils.InMemoryCacheUtils;

import org.springframework.boot.context.properties.bind.Binder;
import org.springframework.context.ApplicationContextInitializer;
import org.springframework.context.support.GenericApplicationContext;

public class CacheManagersInitializer
        implements ApplicationContextInitializer<GenericApplicationContext> {

    @Override
    public void initialize(GenericApplicationContext appContext) {
        // binds the 'cache.*' properties into CacheProperties
        CacheProperties cacheProperties = Binder.get(appContext.getEnvironment())
                .bind("cache", CacheProperties.class)
                .get();

        InMemoryCacheUtils.replaceDefaultCacheManager(cacheProperties, appContext);
        InMemoryCacheUtils.configureAdditionalCacheManagers(cacheProperties, appContext);
    }
}
```

Register the initializer via `application.yml` (`context.initializer.classes=guru.nicks...CacheManagersInitializer`) or in tests, so it executes before application beans are created.

## Examples

### Using a TTL-named cache manager in @Cacheable

```java
import org.springframework.cache.annotation.Cacheable;

import java.util.List;

public class ExchangeRateService {

    // 5-minute TTL: bean registered by configureAdditionalCacheManagers()
    @Cacheable(cacheNames = "exchangeRates", key = "#currency", cacheManager = "memory-5minutes")
    public Rate getRate(String currency) {
        return remoteApi.fetchRate(currency); // only executed on cache miss
    }

    // no cacheManager attribute -> the primary (overridden default) manager, 30-day TTL
    @Cacheable(cacheNames = "staticCountryList", key = "#locale")
    public List<String> getCountries(String locale) {
        return geoService.loadCountries(locale);
    }
}
```

Manager bean names follow `CacheConstants.MEMORY_CACHE_MANAGER_PREFIX` (`memory-`) + the TTL string, e.g. `memory-1minutes`, `memory-30minutes`, `memory-2hours`, `memory-24hours`, `memory-1days`, `memory-30days`.

### Configuration properties driving the setup

```yaml
cache:
  transaction-aware: false          # true -> wrap managers in TransactionAwareCacheManagerProxy
  in-memory:
    max-entries-per-cache-manager: 10000
    # defaultTimeToLive defaults to 30 days (CacheConstants.DEFAULT_TTL)
```

Supported TTLs are hardcoded in `CacheProperties.Durations`: 1–30 minutes, 1–24 hours, and 1/3/7/14/30/90/365 days — the same names are usable in `@Cacheable(cacheManager = ...)`.

## Notes

- **Proxy limitation**: only results of *public* bean methods can be cached with `@Cacheable` (Spring AOP proxies); internal/self-invocations are not cached.
- **Transaction awareness is opt-in and subtle**: with `transactionAware=true`, put/evict operations are deferred until the surrounding Spring transaction commits — caching becomes dependent on transaction boundaries, which can surprise (`InMemoryCacheUtils` logs a warning when enabled).
- **The original `cacheManager` bean is not removed**: the new default is a separate bean named `cacheManagerOverridden`, marked primary; `@Cacheable` without an explicit manager resolves to the primary bean.
- **Capacity & TTL per manager**: every manager has `maximumSize(maxEntriesPerCacheManager)` and `expireAfterWrite(ttl)`; expired entries are evicted eagerly by the system scheduler, not only on access.
- Runs outside of ordinary bean lifecycle — call it only from an initializer/post-processor, never from a `@Bean` method producing the managers themselves.

## See Also

- Cucumber cache features: [CaffeineEntryExpirationCondition.feature](../../../../../src/test/resources/cucumber/cache/CaffeineEntryExpirationCondition.feature)
- [JvmUtils](JvmUtils.md) — another Caffeine-backed utility (JVM memory caching)
- [Resilience4jUtils](Resilience4jUtils.md) — resilience helpers often combined with caching
- [Module README](../../../../../README.md)
