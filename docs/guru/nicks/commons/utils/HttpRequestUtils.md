# HttpRequestUtils

`guru.nicks.commons.utils.HttpRequestUtils` — module `commons-utils`.

A Lombok `@UtilityClass` (all methods are static) with servlet-oriented HTTP helpers: resolve the real client IP behind a reverse proxy, negotiate locales from `Accept-Language`, set response headers defensively, resolve status codes fast, and build safe `Content-Disposition` headers for file downloads.

## Overview

- `getRemoteIpBehindProxy(...)`: reads trusted proxy headers (CloudFlare `CF-Connecting-IP`, `X-Real-IP`), validates that the value really is an IP, falls back to `request.getRemoteAddr()`.
- `parseAcceptLanguageHttpHeader(...)`: maps the raw `Accept-Language` header onto your allowed `Locale` list, ordered by client priority.
- `setNonBlankHeader(...)`: joins non-blank header values with `,` and sets the header only if the result is non-blank.
- `resolveHttpStatus(int)`: cached `HttpStatus` lookup (Caffeine, 14-day access-based TTL) — faster than Spring's linear-scan `HttpStatus.resolve(int)`.
- `createContentDispositionHeaderValue(...)`: sanitizes a filename (no CRLF → no header injection, no path separators, no control chars, URL-encoded) for `inline`/`attachment` downloads.

## Quick Start

```java
import guru.nicks.commons.utils.HttpRequestUtils;

import jakarta.servlet.http.HttpServletRequest;

String clientIp = HttpRequestUtils.getRemoteIpBehindProxy(request);
```

## Examples

### Resolve client IP behind a proxy

```java
import guru.nicks.commons.utils.HttpRequestUtils;

import jakarta.servlet.http.HttpServletRequest;

public String clientAddress(HttpServletRequest request) {
    // checks CF-Connecting-IP, then X-Real-IP (both must contain a valid IP),
    // otherwise request.getRemoteAddr()
    return HttpRequestUtils.getRemoteIpBehindProxy(request);
}
```

The trusted header list is exposed as `HttpRequestUtils.POSSIBLE_PROXIED_CLIENT_IP_HEADERS` and **order matters**: the first header holding a parseable, non-`unknown` IP wins.

### Negotiate locale from Accept-Language

```java
import guru.nicks.commons.utils.HttpRequestUtils;

import jakarta.servlet.http.HttpServletRequest;

import java.util.List;
import java.util.Locale;

List<Locale> supported = List.of(Locale.ENGLISH, Locale.GERMAN, Locale.JAPANESE);

List<Locale> requested = HttpRequestUtils.parseAcceptLanguageHttpHeader(request, supported);
// header "de-DE,ja;q=0.8,en" -> [Locale.GERMAN, Locale.JAPANESE, Locale.ENGLISH]
```

Locales outside the allowed list are skipped; a missing/blank header returns an empty list. The raw header is read (not `request.getLocales()`), so no server-default locale leaks in — useful outside web threads too (e.g. deserializing Kafka messages).

### Set a response header only when there is content

```java
import guru.nicks.commons.utils.HttpRequestUtils;

import jakarta.servlet.http.HttpServletResponse;

import java.util.List;

boolean wasSet = HttpRequestUtils.setNonBlankHeader(
        response,
        "X-RateLimit-Remaining",
        List.of(limitHeader, null, "  ")); // null/blank items are skipped
// header set only if at least one non-blank value remains; joined with ','
```

### Resolve HTTP status from an int (cached)

```java
import guru.nicks.commons.utils.HttpRequestUtils;

import org.springframework.http.HttpStatus;

HttpStatus status = HttpRequestUtils.resolveHttpStatus(429)
        .orElse(HttpStatus.INTERNAL_SERVER_ERROR);
```

### Safe Content-Disposition for file downloads

```java
import guru.nicks.commons.utils.HttpRequestUtils;

import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.HttpHeaders;

response.setHeader(HttpHeaders.CONTENT_DISPOSITION,
        HttpRequestUtils.createContentDispositionHeaderValue(
                "attachment",
                () -> reportService.buildFilename()));
// e.g.: attachment; filename="q3%20report.pdf"
```

`type` must be `"inline"`, `"attachment"` or `null` (→ `inline`); anything else throws `ValidationException` (cause: `BindException` with error code `Enumeration`, field `contentDisposition`). The filename is validated non-blank and sanitized: CR/LF, `/`+`\`, and control characters are removed, then it is URL-encoded (spaces become `%20`, not `+`).

## Notes

- **Proxy trust**: `X-Forwarded-For` is deliberately *not* consulted — it can be forged when no legitimate proxy header is present. `getRemoteIpBehindProxy` may still return a proxy/NAT address (or, with Undertow, a hostname) when no trusted header matches.
- **Filename encoding**: `createContentDispositionHeaderValue` URL-encodes the filename; decode it on the client side. Invalid `type` also surfaces as a structured Spring validation error, suitable for `@ControllerAdvice` rendering.
- **Non-web contexts**: `parseAcceptLanguageHttpHeader` swallows runtime failures when no request is bound to the thread (e.g. Kafka consumers calling it through a proxy) and returns an empty list.
- **Status cache**: `resolveHttpStatus` caches results for 14 days (access-based TTL), so frequently used codes effectively never expire; unknown codes yield `Optional.empty()`.

## See Also

- Cucumber feature: [HttpRequestUtils.feature](../../../../../src/test/resources/cucumber/HttpRequestUtils.feature)
- [LocaleUtils](text/LocaleUtils.md) — locale-related helpers
- [Module README](../../../../../README.md)
