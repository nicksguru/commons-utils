# EnglishUtils

`guru.nicks.commons.utils.text.EnglishUtils` — module `commons-utils`.

English morphology helpers: lemmatization (base form of a word) and stop word detection. Reach for it when indexing or searching English text and word forms like 'ran'/'geese'/'better' should match 'run'/'goose'/'good'.

## Overview

- `getWordLemma(String)` maps an English word to its base form, covering ~350 common irregular verbs, nouns and adjectives, with algorithmic stemming (RiTa) as fallback.
- Stop words ('the', 'a', 'was', ...) are not filtered during lemmatization — they are processed too ('was' → 'be').
- `stopWord(String)` / `stopWord(String, boolean)` check a small hand-picked stop word list (articles, prepositions, pronouns, auxiliary verbs).
- Input is normalized internally (trimmed, lowercased with `Locale.ROOT`), so `'  GEese '` works.
- Lemma lookups are cached (Caffeine); results are returned unchanged for words not recognized as English (e.g. containing punctuation).

## Quick Start

```java
import guru.nicks.commons.utils.text.EnglishUtils;

String lemma1 = EnglishUtils.getWordLemma("ran");
// -> "run"

String lemma2 = EnglishUtils.getWordLemma("geese");
// -> "goose"

String lemma3 = EnglishUtils.getWordLemma("cats");
// -> "cat"

boolean stop = EnglishUtils.stopWord("The");
// -> true
```

## Examples

### Lemmatize a single word

The word is lowercased and trimmed first; irregular forms are looked up in an internal map, anything else goes through RiTa stemming. Recognized English words return the lemma; unrecognized input (punctuation, other languages) is returned as-is.

```java
import guru.nicks.commons.utils.text.EnglishUtils;

EnglishUtils.getWordLemma("Was");      // -> "be"   (irregular, normalized first)
EnglishUtils.getWordLemma("running");  // -> "run"  (regular, stemmer)
EnglishUtils.getWordLemma("children"); // -> "child"
EnglishUtils.getWordLemma("better");   // -> "good" (irregular adjective)
EnglishUtils.getWordLemma("was,");     // -> "was," (punctuation -> returned unchanged)
EnglishUtils.getWordLemma("");         // -> ""     (blank input is returned as-is)
```

### Stop word detection

The 1-arg overload normalizes the word itself (trim + lowercase). Use it for raw user input.

```java
import guru.nicks.commons.utils.text.EnglishUtils;

EnglishUtils.stopWord("the");    // -> true
EnglishUtils.stopWord("  IT ");  // -> true (normalized internally)
EnglishUtils.stopWord("cat");    // -> false
EnglishUtils.stopWord("");       // -> false (blank words are never stop words)
```

### Fast path for pre-normalized words

The 2-arg overload with `alreadyNormalized = true` skips normalization for speed. Only pass `true` for words that are already lowercase and trimmed — such as those produced by `TextUtils.collectUniqueWords(String, boolean)`. Mixed case or untrimmed input gives wrong results on this path.

```java
import guru.nicks.commons.utils.text.EnglishUtils;

EnglishUtils.stopWord("was", true);  // -> true  (input is already lowercase/trimmed)
EnglishUtils.stopWord("The", true);  // -> false (WRONG: 'The' is not normalized)
EnglishUtils.stopWord("The", false); // -> true  (1-arg behavior)
```

### Typical search-pipeline usage

Indexing code usually tokenizes first, then lemmatizes/filters per word.

```java
import guru.nicks.commons.utils.text.EnglishUtils;
import guru.nicks.commons.utils.text.TextUtils;

import java.util.Set;

Set<String> words = TextUtils.collectUniqueWords("The geese ran away", true);
for (String word : words) {
    if (EnglishUtils.stopWord(word, true)) {   // fast path: words are normalized already
        continue;
    }
    String lemma = EnglishUtils.getWordLemma(word);
    // "the" -> skipped, "geese" -> "goose", "ran" -> "run", "away" -> "away"
}
```

## Notes

- **Single words only:** pass one word at a time; a whole sentence is not lemmatized (unrecognized tokens come back unchanged).
- **Punctuation blocks recognition:** `'was,'` is not recognized as English and is returned as-is — strip punctuation first (e.g. with `TextUtils.collectUniqueWords(String, boolean)`).
- **Stemmer quirks:** regular words rely on RiTa stemming, so some outputs are crude stems rather than dictionary forms (`'slowly'` → `'slowli'`, `'bigger'` → `'bigger'`). Irregular forms are exact.
- **Stop words in lemmatization:** `getWordLemma` deliberately does *not* drop stop words — `'was'` becomes `'be'`; use `stopWord(...)` to filter them out yourself.
- **Locale independence:** normalization uses `Locale.ROOT`, so results don't depend on the JVM default locale (e.g. Turkish dot-less-i).
- **Thread-safety:** stateless static methods; lemma lookups are internally cached (Caffeine) — safe for concurrent use.

## See Also

- [NgramUtils](NgramUtils.md) — consumes lemmas/stop words to build search ngrams
- [NgramUtilsConfig](NgramUtilsConfig.md) — the `tryEnglishMorphAnalysis()` switch controlling this class
- [RussianUtils](RussianUtils.md) — the Russian counterpart
- [TextUtils](TextUtils.md) — tokenization (`collectUniqueWords`)
- [Module README](../../../../../../README.md)
- Cucumber tests: [EnglishUtils.feature](../../../../../../src/test/resources/cucumber/text/EnglishUtils.feature)
