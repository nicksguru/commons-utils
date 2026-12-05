# LocaleUtils

`guru.nicks.commons.utils.text.LocaleUtils` — module `commons-utils`.

Resolves the user's locale priority list by combining the OpenID Connect profile language with the HTTP `Accept-Language` header. Reach for it when picking content language (i18n, message bundles, date/number formatting) in a web request where both sources may or may not be available.

## Overview

- Single entry point: `resolveLocalePriority(Authentication, HttpServletRequest, Collection<Locale>)`.
- Priority order: 1) language code from the OIDC profile of the current `Authentication`, 2) locales parsed from the `Accept-Language` header.
- Only locales present in `supportedLocales` are returned; priority order is preserved and duplicates removed.
- Both `authentication` and `httpServletRequest` may be `null`; the result is never `null` (but may be empty).
- Header parsing is delegated to `HttpRequestUtils.parseAcceptLanguageHttpHeader(...)`.

## Quick Start

```java
import guru.nicks.commons.utils.text.LocaleUtils;
import jakarta.servlet.http.HttpServletRequest;
import org.springframework.security.core.Authentication;

import java.util.List;
import java.util.Locale;

List<Locale> supportedLocales = List.of(Locale.ENGLISH, Locale.GERMAN, new Locale("uk"));

List<Locale> priority = LocaleUtils.resolveLocalePriority(
        authentication,     // current Authentication, may be null
        request,            // current HttpServletRequest, may be null
        supportedLocales);
// e.g. OIDC profile language 'de' + Accept-Language preferring 'en' -> [de, en]

Locale locale = priority.stream().findFirst().orElse(Locale.ENGLISH); // fallback
```

## Examples

### Pick the best locale with a fallback

The first element of the result is the preferred locale; combine with `orElse` for a default when nothing matched.

```java
import guru.nicks.commons.utils.text.LocaleUtils;

import java.util.List;
import java.util.Locale;

List<Locale> priority = LocaleUtils.resolveLocalePriority(
        authentication, request, List.of(Locale.ENGLISH, Locale.GERMAN));

Locale best = priority.isEmpty() ? Locale.ENGLISH : priority.get(0);
```

### Anonymous or non-OIDC users

If `authentication` is `null`, not authenticated, or its principal is not an `OpenIdConnectData`, only the `Accept-Language` header is consulted. If the request is `null` too, the result is empty.

```java
import guru.nicks.commons.utils.text.LocaleUtils;

import java.util.List;
import java.util.Locale;

// no authentication context at all (e.g. background job, anonymous endpoint)
List<Locale> headerOnly = LocaleUtils.resolveLocalePriority(
        null, request, List.of(Locale.ENGLISH, Locale.GERMAN));

// neither source available
List<Locale> none = LocaleUtils.resolveLocalePriority(
        null, null, List.of(Locale.ENGLISH, Locale.GERMAN));
// -> []
```

### Iterate the whole priority list

All returned locales are guaranteed to be from `supportedLocales`, so downstream code can iterate safely (e.g. building a `CandidateLocale` list or formatting per locale).

```java
import guru.nicks.commons.utils.text.LocaleUtils;

import java.util.List;
import java.util.Locale;

List<Locale> supported = List.of(Locale.ENGLISH, Locale.GERMAN, new Locale("uk"));

for (Locale locale : LocaleUtils.resolveLocalePriority(authentication, request, supported)) {
    // every 'locale' is contained in 'supported', in priority order, no duplicates
    render(locale);
}
```

## Notes

- **Null handling:** `authentication` and `httpServletRequest` are optional (`@Nullable`); `supportedLocales` must not be `null` — an empty `supportedLocales` collection short-circuits to an empty list, a `null` one throws `IllegalArgumentException`.
- **OIDC source:** the profile language is taken only when the principal implements `guru.nicks.commons.auth.domain.OpenIdConnectData` and its `getLanguageCode()` is non-blank; blank/unsupported tags produce a locale with an empty language name, which is filtered out.
- **Result contract:** never `null`, possibly empty, priority-ordered, duplicate-free, and every element is contained in `supportedLocales`.
- **Dependencies:** needs Spring Security (`Authentication`) and Jakarta Servlet (`HttpServletRequest`) on the classpath — typical in Spring Boot web apps.
- **Thread-safety:** stateless static method — safe for concurrent use.

## See Also

- [HttpRequestUtils](../HttpRequestUtils.md) — the `Accept-Language` header parser used under the hood
- [TextUtils](TextUtils.md) — sibling text utilities
- [Module README](../../../../../../README.md)
