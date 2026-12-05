# ReflectionUtils

`guru.nicks.commons.utils.ReflectionUtils` — module `commons-utils`.

Cached reflection helpers: class-hierarchy discovery, method search by annotation or predicate, resolution of
materialized generic type arguments, and tolerant object instantiation. Use it at application startup or in framework
code where you need to inspect types repeatedly without paying reflection costs every time.

## Overview

- `getClassHierarchy(Class)` — all superclasses and superinterfaces, breadth-first, cached (24h sliding TTL).
- `getClassHierarchyMethods(Class)` / `findHierarchyMethods(Class, Predicate)` — declared methods across the whole
  hierarchy; bridge and synthetic methods are excluded.
- `findAnnotatedMethods(Class, Class<? extends Annotation>)` — methods annotated directly or via Spring's
  **merged/ meta-annotations** (`AnnotatedElementUtils.hasAnnotation`), cached.
- `findMaterializedGenericType(...)` / `findFirstMaterializedGenericType(...)` — resolve `Concrete` →
  `implements Generic<ConcreteT, ...>` to the actual class used for `T`.
- `instantiateEvenWithoutDefaultConstructor(Class)` / `instantiateWithConstructor(Class, Object)` — instantiation
  helpers throwing `BeanInstantiationException` on failure.
- `isScalar(Object)` — `null`, `String`, `Number`, `Boolean`, `Character`, or primitive check.
- All classes annotated with Lombok `@UtilityClass` are called statically.

## Quick Start

```java
import guru.nicks.commons.utils.ReflectionUtils;

import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.util.List;

public class Demo {

    @Retention(RetentionPolicy.RUNTIME)
    public @interface EventHandler {
    }

    static class BaseHandler {
        @EventHandler
        void onBaseEvent() {
        }
    }

    static class OrderHandler extends BaseHandler {
        @EventHandler
        void onOrderCreated() {
        }
    }

    public static void main(String[] args) {
        // onOrderCreated() + inherited onBaseEvent()
        List<java.lang.reflect.Method> handlers =
                ReflectionUtils.findAnnotatedMethods(OrderHandler.class, EventHandler.class);

        handlers.forEach(m -> System.out.println(m.getName()));
    }

}
```

## Examples

### Class hierarchy discovery

The result always starts with the given class; `Object` is placed last. Interfaces are visited breadth-first and
sorted by name for deterministic order.

```java
import guru.nicks.commons.utils.ReflectionUtils;

import java.util.Set;

Set<Class<?>> hierarchy = ReflectionUtils.getClassHierarchy(ArrayList.class);
// [java.util.ArrayList, ..., java.util.AbstractList, ..., java.util.Collection, ..., java.lang.Object]
```

### Search methods by predicate

`findHierarchyMethods` filters the (cached) set of declared methods of the class **and** all its ancestors.

```java
import guru.nicks.commons.utils.ReflectionUtils;

import java.lang.reflect.Method;
import java.lang.reflect.Modifier;
import java.util.List;

List<Method> publicSetters = ReflectionUtils.findHierarchyMethods(UserDto.class,
        method -> method.getName().startsWith("set")
                  && method.getParameterCount() == 1
                  && Modifier.isPublic(method.getModifiers()));
```

### Resolve a materialized generic type

Given `interface Repository<T, ID>` and `class UserRepository implements Repository<User, Long>`, resolve which class
the type argument stands for. Subclasses of the generic parent match too, and the search covers the whole hierarchy.

```java
import guru.nicks.commons.utils.ReflectionUtils;

import java.util.Optional;

interface Repository<T, ID> {
}

class UserRepository implements Repository<User, Long> {
}

Optional<Class<? extends Long>> idType =
        ReflectionUtils.findMaterializedGenericType(UserRepository.class, Repository.class, Long.class);
// Optional[class java.lang.Long]

Optional<Class<?>> firstTypeArg =
        ReflectionUtils.findFirstMaterializedGenericType(UserRepository.class, Repository.class);
// Optional[class User] - simply the first materialized type argument
```

If several inherited type arguments match `genericType`, the **first** one is returned — this is part of the contract.

### Instantiate objects

```java
import guru.nicks.commons.utils.ReflectionUtils;
import org.springframework.beans.BeanInstantiationException;

// no default constructor needed (fallback: Objenesis, which BYPASSES field initializers)
Cache cache = ReflectionUtils.instantiateEvenWithoutDefaultConstructor(Cache.class);

// calls the matching single-argument constructor (org.apache.commons.beanutils.ConstructorUtils)
User user = ReflectionUtils.instantiateWithConstructor(User.class, "alice");
```

Prefer `org.springframework.beans.BeanUtils.instantiateClass(Class)` in regular code;
`instantiateEvenWithoutDefaultConstructor` is a last resort because Objenesis skips field initializers.

### Scalar check

```java
ReflectionUtils.isScalar("hello"); // true
ReflectionUtils.isScalar(42);      // true
ReflectionUtils.isScalar(null);    // true
ReflectionUtils.isScalar(OrderStatus.NEW); // false - enums are NOT scalars (serialization is governed by @JsonValue)
ReflectionUtils.isScalar(List.of());       // false
```

## Notes

- All discovery methods are backed by Caffeine caches that expire **24 hours after last access** — intended for
  startup-time use; results reflect the classes as loaded, so re-defining classes at runtime won't be picked up after
  caching.
- `getClassHierarchyMethods` skips bridge and synthetic methods; because of type erasure, generic parameter/return
  types appear as `Object` in discovered signatures.
- `findAnnotatedMethods` sees meta-annotations (annotations annotated on other annotations) thanks to Spring's
  `AnnotatedElementUtils`.
- `instantiateEvenWithoutDefaultConstructor` may return objects with **uninitialized fields** (Objenesis bypasses
  field initializers); `instantiateWithConstructor` reports any failure as `BeanInstantiationException`.
- `isScalar` takes the object itself, not its `Class`.

## See Also

- [TransformUtils](TransformUtils.md) — its `stringify(...)` relies on `isScalar(Object)`
- [Resilience4jUtils](Resilience4jUtils.md) — programmatic resilience artifacts for non-bean classes
- [Module README](../../../../../README.md)
- [ReflectionUtils.feature](../../../../../src/test/resources/cucumber/ReflectionUtils.feature) — BDD scenarios
