# TextUtils

`guru.nicks.commons.utils.text.TextUtils` — module `commons-utils`.

Static utility class for everyday text processing: splitting strings into words or comma-separated items, collecting unique lowercased words (the tokenization used by the ngram pipeline), accent reduction, punctuation removal, and a few string/alphabet helpers. Use it whenever you need predictable, locale-independent word handling.

## Overview

- `collectUniqueWords(String, boolean)` — unique, alphabetically sorted, lowercase words; the canonical tokenization for search indexing.
- `splitIntoWords(String)` / `splitByComma(String)` / `splitByWhitespaces(String)` — non-unique splits with character case preserved.
- `removePunctuation(String)` / `reduceAccents(String)` — cleanup (`ä → a`, Russian `ё → е`); both return `null` for `null` input.
- `getMagnitudeOfCount(long)` — human-readable magnitude ("tens of", "a million", ...).
- `notAllZeroes(String)` — guards all-zero strings (some checksum algorithms throw on them).
- Ready-to-use alphabets: `DECIMAL_ALPHABET`, `CROCKFORD_BASE32_ALPHABET`, `ALPHANUMERIC_ALPHABET`, plus `ANY_WHITESPACE` for building regexes.
- Stateless and thread-safe; regexes are pre-compiled.

## Quick Start

```java
import guru.nicks.commons.utils.text.TextUtils;

import java.util.SortedSet;

SortedSet<String> words = TextUtils.collectUniqueWords("Têst, tèSt, tésT", true);
// -> [test]   (accented characters reduced, lowercased, deduplicated, sorted)
```

## Examples

### Collecting unique words for search/indexing

Splitting is done on punctuation and any whitespace. Numbers count as words. Output is a *modifiable* `TreeSet` in alphabetical order; blank input yields an empty (modifiable) set.

```java
import guru.nicks.commons.utils.text.TextUtils;

import java.util.SortedSet;

SortedSet<String> a = TextUtils.collectUniqueWords("test TEst", true);
// -> [test]   (case-insensitive deduplication)

SortedSet<String> b = TextUtils.collectUniqueWords("test 12-3_12", true);
// -> [12, 3, test]   ('12' < '3' < 'test' alphabetically)

SortedSet<String> c = TextUtils.collectUniqueWords("ёлка", true);
// -> [елка]   (Russian 'ё' reduced to 'е')
```

### Splitting into words

Splits on punctuation (`!#$%&'()*+,-./:;<=>?@[\]^_`{ |}~`) and all whitespace variants, preserving character case and duplicates.

```java
import guru.nicks.commons.utils.text.TextUtils;

import java.util.List;

List<String> words = TextUtils.splitIntoWords("test-TEst");
// -> [test, TEst]

List<String> more = TextUtils.splitIntoWords("test\n12_3");
// -> [test, 12, 3]   (underscore is punctuation)
```

### Splitting by comma or whitespace

`splitByComma` tolerates optional whitespace around each comma and drops empty items; duplicates are kept (wrap the result in a `Set` to deduplicate).

```java
import guru.nicks.commons.utils.text.TextUtils;

import java.util.List;

List<String> csv = TextUtils.splitByComma(",,test1 , test2 ,,  ");
// -> [test1, test2]

List<String> kept = TextUtils.splitByComma("test1, TEst2,test1");
// -> [test1, TEst2, test1]   (case and duplicates preserved)

List<String> bySpace = TextUtils.splitByWhitespaces("a  b\tc");
// -> [a, b, c]
```

### Removing punctuation and reducing accents

`removePunctuation` splits the string into words and joins them with single spaces. `reduceAccents` maps accented characters to their base ones (Unicode normalization) and special-cases Russian `ё/Ё → е/Е`. Both pass `null` through as `null`.

```java
import guru.nicks.commons.utils.text.TextUtils;

String clean = TextUtils.removePunctuation("test1,test2");
// -> "test1 test2"

String ascii = TextUtils.reduceAccents("test-á,é,í,ó,ú,ý");
// -> "test-a,e,i,o,u,y"

String russian = TextUtils.reduceAccents("test-ёЁ");
// -> "test-еЕ"
```

### Human-readable magnitude of a count

Qualitative ranges: exact milestones ("ten", "a million"), just above ("more than a million"), and plural ranges ("tens of", "millions of").

```java
import guru.nicks.commons.utils.text.TextUtils;

TextUtils.getMagnitudeOfCount(0);          // -> "zero"
TextUtils.getMagnitudeOfCount(5);          // -> "several"
TextUtils.getMagnitudeOfCount(11);         // -> "more than ten"
TextUtils.getMagnitudeOfCount(50);         // -> "tens of"
TextUtils.getMagnitudeOfCount(1_500_000);  // -> "more than a million"
```

### All-zero guard for checksum algorithms

Returns `true` unless the string consists of `0` characters only; `null`/blank also count as "not all zeroes".

```java
import guru.nicks.commons.utils.text.TextUtils;

TextUtils.notAllZeroes("0001");  // -> true
TextUtils.notAllZeroes("0000");  // -> false (must not be fed to modulo-based checksums)
TextUtils.notAllZeroes(null);    // -> true
```

### Ready-made alphabets and whitespace regex fragment

```java
import guru.nicks.commons.utils.text.TextUtils;

import java.util.regex.Pattern;

TextUtils.DECIMAL_ALPHABET;         // "0123456789"
TextUtils.CROCKFORD_BASE32_ALPHABET; // "0123456789ABCDEFGHJKMNPQRSTVWXYZ" (uppercase, no I/L/O/U — sortable)
TextUtils.ALPHANUMERIC_ALPHABET;    // 62 chars: digits + lower + upper Latin letters

// embed into your own regex: matches ALL whitespace kinds (ASCII + Unicode)
Pattern splitter = Pattern.compile("[" + TextUtils.ANY_WHITESPACE + "]+");
```

## Notes

- **Null/empty handling:** all `split*`/`collectUniqueWords` methods return an empty *modifiable* collection for `null`/blank input; `removePunctuation`/`reduceAccents` return `null` for `null`.
- **Locale independence:** lowercasing uses `Locale.ROOT` (avoids e.g. the Turkish dotless-i problem) — results never depend on the JVM default locale.
- **Whitespace regex caveat:** `javaSpaceChar` does not match `\r\n\t\v`, and `javaWhitespace` does not match Unicode spaces — `ANY_WHITESPACE` combines both, use it instead of `\s`.
- `splitByComma` splits on *any* comma surrounded by optional whitespace, so quoted CSV fields are not supported — use [CsvUtils](CsvUtils.md) for real CSV.
- `collectUniqueWords` result is a modifiable `TreeSet`; all `split*` results are modifiable `ArrayList`s — callers may mutate them freely.

## See Also

- [NgramUtils](NgramUtils.md) — consumes `collectUniqueWords(...)` for ngram generation
- [EnglishUtils](EnglishUtils.md), [RussianUtils](RussianUtils.md) — lemmatization on top of this tokenization
- [CsvUtils](CsvUtils.md) — proper CSV parsing
- [FullTextSearchUtils](FullTextSearchUtils.md) — search pipeline
- [Module README](../../../../../../README.md)
- Cucumber tests: [TextUtils.feature](../../../../../../src/test/resources/cucumber/text/TextUtils.feature)
