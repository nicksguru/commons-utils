# RussianUtils

`guru.nicks.commons.utils.text.RussianUtils` — module `commons-utils`.

Static utility class for Russian lemmatization (reducing words to their base form) built on the AOT morphology library. Use it to match Russian word forms during search: `человека`, `люди` → `человек`; `словами` → `слово`. This is the engine behind `NgramUtilsConfig.tryRussianMorphAnalysis()`.

## Overview

- `getWordLemma(String)` — converts a Russian word to its base (dictionary) form, handling irregular forms like `люди` → `человек`.
- `findWordMeanings(String)` — raw lookup of all morphological meanings (`List<WordformMeaning>`) of a word.
- The optional `com.github.demidko:aot` library is loaded lazily via method handles; the class itself compiles/works whether or not the JAR is present at runtime.
- Input is normalized automatically: stripped and lowercased with `Locale.ROOT` (JVM default locale does not matter).
- Unrecognized words (non-Russian, containing punctuation) are returned unchanged by `getWordLemma`.
- Initialization is attempted once and is thread-safe (`synchronized`).

## Quick Start

```java
import guru.nicks.commons.utils.text.RussianUtils;

String lemma = RussianUtils.getWordLemma("человека");
// -> "человек"   (genitive case reduced to the base form)

String lemma2 = RussianUtils.getWordLemma("люди");
// -> "человек"   (irregular plural: completely different singular)
```

## Examples

### Lemmatizing Russian words

The word is lowercased and stripped before lookup; inflected forms of the same word collapse to one lemma.

```java
import guru.nicks.commons.utils.text.RussianUtils;

RussianUtils.getWordLemma("словами");  // -> "слово"  (instrumental plural)
RussianUtils.getWordLemma("слов");     // -> "слово"  (genitive plural)
RussianUtils.getWordLemma("окне");     // -> "окно"   (prepositional singular)
RussianUtils.getWordLemma("ТЕСТА");    // -> "тест"   (case is normalized first)
```

### Unrecognized words are returned as-is

Words that the dictionary does not know — non-Russian words, or words containing punctuation characters — come back unchanged (lowercased).

```java
import guru.nicks.commons.utils.text.RussianUtils;

RussianUtils.getWordLemma("test");    // -> "test"   (non-Russian word)
RussianUtils.getWordLemma("люди,");   // -> "люди,"  (punctuation makes it unrecognizable)
```

### Raw morphological meanings lookup

`findWordMeanings(String)` returns the full list of `com.github.demidko.aot.WordformMeaning` entries for a word; the list is empty for unknown (e.g. any non-Russian) words. `getWordLemma` lemmatizes the first meaning internally.

```java
import com.github.demidko.aot.WordformMeaning;
import guru.nicks.commons.utils.text.RussianUtils;

import java.util.List;

List<WordformMeaning> meanings = RussianUtils.findWordMeanings("словами");
// non-empty for known Russian words

List<WordformMeaning> none = RussianUtils.findWordMeanings("unknownword");
// -> []   (empty list, no exception)
```

## Notes

- **Optional dependency:** the `com.github.demidko:aot` JAR must be on the classpath. Without it, both methods throw `IllegalStateException` on first call ("Failed to initialize morphology methods"). Initialization is attempted only once per JVM — a failed attempt is never retried.
- `getWordLemma` throws `IllegalStateException` also when the underlying analysis fails at runtime; the cause is wrapped into the exception message.
- **Blank input:** `getWordLemma` returns blank input as-is (no lowercase applied); `findWordMeanings` returns an empty list.
- Non-blank input is always `strip()`ed and lowercased with `Locale.ROOT` before lookup, so the result never depends on the JVM default locale.
- When several meanings exist, the lemma of the **first** one is used.
- Thread-safety: the one-time initialization is `synchronized`; method handles are safe for concurrent calls after that.
- Performance: the AOT lookup is a dictionary hit per word — for bulk text processing prefer going through [NgramUtils](NgramUtils.md) with `tryRussianMorphAnalysis()` enabled, which limits work to unique words.

## See Also

- [NgramUtils](NgramUtils.md), [NgramUtilsConfig](NgramUtilsConfig.md) — where this class plugs into ngram generation
- [EnglishUtils](EnglishUtils.md) — the English counterpart (lemmatization + stop words)
- [TextUtils](TextUtils.md) — tokenization helpers
- [Module README](../../../../../../README.md)
- Cucumber tests: [RussianUtils.feature](../../../../../../src/test/resources/cucumber/text/RussianUtils.feature)
