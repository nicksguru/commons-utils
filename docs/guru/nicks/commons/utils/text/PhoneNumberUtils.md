# PhoneNumberUtils

`guru.nicks.commons.utils.text.PhoneNumberUtils` — module `commons-utils`.

Static utility class for validating and normalizing international phone numbers, backed by Google's libphonenumber (`com.google.i18n.phonenumbers.PhoneNumberUtil`). Use it to check user-supplied phone input and to store it in a canonical E.164 form.

## Overview

- `isValidInternationalPhoneNumber(String)` — `true` only if the number parses *and* is valid per libphonenumber metadata (real country code + valid number for the detected country).
- `normalizeInternationalPhoneNumber(String)` — parses and returns the number in E.164 format (`+15551112222`).
- Textual prefixes and punctuation around the number ("Tel.:", dashes, spaces, parentheses) are ignored by the parser.
- No default region is used: the number must carry its own country code (typically a `+` prefix).
- Both methods are stateless and thread-safe (a shared libphonenumber singleton is used internally).

## Quick Start

```java
import guru.nicks.commons.utils.text.PhoneNumberUtils;

boolean valid = PhoneNumberUtils.isValidInternationalPhoneNumber("Phone: +44 7911 123456");
// -> true   (text around the number is ignored)

String e164 = PhoneNumberUtils.normalizeInternationalPhoneNumber("Tel.: +1 (555) - 111 2222 -");
// -> "+15551112222"
```

## Examples

### Validating user input

Validation means: parseable as an international number, known country code, and a valid suffix for that country. Anything else — garbage text, missing country code, unassigned codes — yields `false` (no exception).

```java
import guru.nicks.commons.utils.text.PhoneNumberUtils;

PhoneNumberUtils.isValidInternationalPhoneNumber("+61 4 1234 5678"); // true
PhoneNumberUtils.isValidInternationalPhoneNumber("+1-555-123-4567"); // false (invalid US suffix)
PhoneNumberUtils.isValidInternationalPhoneNumber("+999999999999");   // false (unassigned country code 999)
PhoneNumberUtils.isValidInternationalPhoneNumber("555-123-4567");    // false (no country code)
PhoneNumberUtils.isValidInternationalPhoneNumber("abcdefg");         // false
```

### Normalizing to E.164

Returns the number formatted as E.164 (`+[country code][national number]`), suitable for storage and exact-match lookups. Parsing failures (no country code, number too short for the detected country, etc.) throw `IllegalArgumentException`.

```java
import guru.nicks.commons.utils.text.PhoneNumberUtils;

String e164 = PhoneNumberUtils.normalizeInternationalPhoneNumber(
        "Let's write something here: +1 (55 5) 1 2 3 1 2  3 1");
// -> "+15551231231"

String compact = PhoneNumberUtils.normalizeInternationalPhoneNumber("+1-555-123-4567");
// -> "+15551234567"
```

### Validate-then-normalize flow

Note that `normalizeInternationalPhoneNumber` does *not* check number validity — only parseability. Combine both calls when you need strict validation.

```java
import guru.nicks.commons.utils.text.PhoneNumberUtils;

String raw = "+1 (555) 123-4567";

if (PhoneNumberUtils.isValidInternationalPhoneNumber(raw)) {
    String stored = PhoneNumberUtils.normalizeInternationalPhoneNumber(raw);
    // -> "+15551234567"
} else {
    // reject the input
}
```

## Notes

- **Country code required:** methods pass no default region to the parser, so a number without its country code (e.g. `555-123-4567`) is never valid and fails to normalize.
- **Normalization ≠ validation:** `normalizeInternationalPhoneNumber("+1-555-123-4567")` succeeds (returns `+15551234567`) even though `isValidInternationalPhoneNumber` says `false` for the same input — formatting only requires a successful parse.
- `normalizeInternationalPhoneNumber` throws `IllegalArgumentException` wrapping the underlying libphonenumber parse error message.
- `isValidInternationalPhoneNumber` never throws — parse failures are reported as `false`.
- The result format is fixed at `PhoneNumberUtil.PhoneNumberFormat.E164`; no other formats are exposed.

## See Also

- [TextUtils](TextUtils.md) — general string tokenization/cleanup helpers
- [FullTextSearchUtils](FullTextSearchUtils.md) — text search pipeline
- [Module README](../../../../../../README.md)
- Cucumber tests: [PhoneNumberUtils.feature](../../../../../../src/test/resources/cucumber/text/PhoneNumberUtils.feature)
