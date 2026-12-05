# TransformUtils

`guru.nicks.commons.utils.TransformUtils` — module `commons-utils`.

Everyday conversion helpers: lambda adapters (`Runnable` → `Supplier`, `Consumer` → `Function`), `Iterable` →
list/set/map with 1–3 chained mappers, and a JSON-based `stringify()` safe for logging arbitrary objects. Use it to
avoid hand-writing stream plumbing and null-guard boilerplate.

## Overview

- `toSupplier(Runnable)` / `toFunction(Consumer)` — adapt void-returning lambdas to value-returning functional
  interfaces.
- `toList`, `toSet`, `toMap` — map any `Iterable` (may be `null`) into **mutable** collections; `null` source yields
  an empty collection.
- Up to three mappers can be chained without calling `Function.andThen()` manually.
- `stringify(obj)` / `stringify(obj, prettyPrint)` — `null` → `""`, scalars as-is, everything else as JSON; errors
  masked as `[JSON ERROR]`.
- All classes annotated with Lombok `@UtilityClass` are called statically.

## Quick Start

```java
import guru.nicks.commons.utils.TransformUtils;

import java.util.List;
import java.util.Set;

public class Demo {

    record User(String name, String email) {
    }

    public static void main(String[] args) {
        List<User> users = List.of(
                new User("alice", "alice@example.com"),
                new User("bob", "bob@example.com"));

        // extract names (method references can't be chained with .andThen(), the overload can)
        List<String> upperNames = TransformUtils.toList(users,
                User::name, String::toUpperCase);
        // [ALICE, BOB]

        Set<String> domains = TransformUtils.toSet(users,
                User::email, email -> email.substring(email.indexOf('@') + 1));
        // [example.com] (LinkedHashSet - insertion order preserved)
    }

}
```

## Examples

### Lambda adapters

```java
import guru.nicks.commons.utils.TransformUtils;

import java.util.function.Function;
import java.util.function.Supplier;

// methods that demand a Supplier but your code is a void Runnable
Supplier<Void> closer = TransformUtils.toSupplier(() -> resource.close());
LockUtils.withExclusiveLock(lock, TransformUtils.toSupplier(() -> state.reset()));

// same idea for Consumer -> Function
Function<String, Void> logger = TransformUtils.toFunction(msg -> log.info("{}", msg));
```

### Iterable → list / set

```java
import guru.nicks.commons.utils.TransformUtils;

import java.util.List;
import java.util.SequencedSet;

List<Integer> lengths = TransformUtils.toList(words, String::length);
List<String> upper = TransformUtils.toList(words,
        String::trim, String::toUpperCase);                        // 2 mappers
List<String> prefixed = TransformUtils.toList(words,
        String::trim, String::toUpperCase, s -> "*" + s);          // 3 mappers

// single-mapper toSet returns SequencedSet (LinkedHashSet): order = encounter order
SequencedSet<String> unique = TransformUtils.toSet(words, String::toLowerCase);
```

Returns are always **mutable** — important for Hibernate: assigning an immutable list/set to an entity breaks saving,
because Hibernate clears the collection first.

### Iterable → map

```java
import guru.nicks.commons.utils.TransformUtils;

import java.util.Map;

// key = user id, value = the whole object
Map<Long, User> byId = TransformUtils.toMap(users, User::id);

// separate key and value extractors
Map<Long, String> idToName = TransformUtils.toMap(users, User::id, User::name);
// duplicate keys: the LAST encountered entry wins (consistent with Map#put)
```

### stringify() for logging

```java
import guru.nicks.commons.utils.TransformUtils;

TransformUtils.stringify(42);            // "42" - scalar, toString()
TransformUtils.stringify(null);          // ""   (not "null"!)
TransformUtils.stringify(user);          // one-line JSON, e.g. {"id":1,"name":"alice"}
TransformUtils.stringify(user, true);    // pretty-printed multi-line JSON

// convenient in Optional chains
userOpt.map(TransformUtils::stringify);
```

Non-scalar objects are serialized with a private `ObjectMapper` (Java time supported, dates written as ISO strings,
not timestamps). Serialization errors never propagate — the literal `[JSON ERROR]` is returned instead.

## Notes

- `stringify(null)` returns the **empty string** (callers depend on this), and enums are not scalars — they are
  serialized as JSON (unless they carry a Jackson `@JsonValue`).
- `stringify` is relatively slow (each call serializes via Jackson); avoid it in time-critical hot paths just for
  logging.
- `toList` returns `ArrayList`, `toSet` returns `LinkedHashSet`, `toMap` returns a map built by
  `Collectors.toMap(...)` — all mutable, as required by Hibernate entity collections.
- A `null` source iterable is not an error: `toList`/`toSet` return an empty collection, `toMap` an empty map.
- The single-mapper `toSet` returns `SequencedSet<R>` (Java 21+); the two- and three-mapper overloads are declared to
  return plain `Set`.

## See Also

- [JsonUtils](json/JsonUtils.md) — full-featured JSON (de)serialization when you need more than stringify
- [ReflectionUtils](ReflectionUtils.md) — the scalar definition (`isScalar`) used by `stringify`
- [LockUtils](LockUtils.md) — consumes `toSupplier(Runnable)` for void blocks
- [Module README](../../../../../README.md)
- [TransformUtils.feature](../../../../../src/test/resources/cucumber/TransformUtils.feature) — BDD scenarios
