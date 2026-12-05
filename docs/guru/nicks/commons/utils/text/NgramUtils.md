# NgramUtils

`guru.nicks.commons.utils.text.NgramUtils` — module `commons-utils`.

Static utility class that splits text into character n-grams for full-text search. Use it to build search indexes (and to tokenize search queries the same way) so that partial, accented, or inflected user input still matches: the more ngrams match, the higher the search score.

## Overview

- Three modes (nested enum `Mode`): `PREFIX` (ngrams from each word's 1st letter), `INFIX` (from the 2nd letter on), `ALL` (prefix ngrams first, then infix).
- English words are augmented with lemma ngrams (`ran` also yields ngrams of `run`, `geese` of `goose`) — lemmas are *added*, original words are kept for relevancy.
- English stop words (`the`, `was`, ...) produce no ngrams at all (when English morph analysis is on, the default).
- Russian lemmatization (`люди` → `человек`) is opt-in via `NgramUtilsConfig.tryRussianMorphAnalysis()` and requires the optional `com.github.demidko:aot` JAR.
- Output is a modifiable `SequencedSet<String>` capped at `NgramUtilsConfig.getMaxNgramCount()`; prefix ngrams go first and take precedence when the cap truncates.
- `createWeightedNgrams(...)` wraps the same sequence in the `WeightedNgram` record, tagging each ngram with its priority tier (prefix = high priority).

## Quick Start

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.SequencedSet;

SequencedSet<String> ngrams = NgramUtils.createNgrams(
        "tests", NgramUtils.Mode.PREFIX, NgramUtilsConfig.DEFAULT);
// -> [tes, test, tests]   (creation order: ngrams of the word 'test'/'tests')
```

## Examples

### Prefix ngrams from raw text

`Mode.PREFIX` produces, per word, all substrings starting at its 1st letter with length from `getMinNgramLength()` (3) to `getMaxPrefixNgramLength()` (6). The input is lowercased and (by default, `isReduceAccents()` = `true`) accent-reduced before tokenization, e.g. `TêSt` becomes `test`.

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.SequencedSet;

SequencedSet<String> ngrams = NgramUtils.createNgrams(
        "TêSt", NgramUtils.Mode.PREFIX, NgramUtilsConfig.DEFAULT);
// -> [tes, test]
```

### All ngrams: prefixes first, infixes after

`Mode.ALL` fills the set with prefix ngrams first, then infix trigrams (from the 2nd letter, up to `getMaxInfixNgramLength()`, 3 by default). Word iteration follows the alphabetically sorted unique words.

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.SequencedSet;

SequencedSet<String> all = NgramUtils.createNgrams(
        "tests", NgramUtils.Mode.ALL, NgramUtilsConfig.DEFAULT);
// -> [tes, test, tests, est, sts]

SequencedSet<String> infix = NgramUtils.createNgrams(
        "tests", NgramUtils.Mode.INFIX, NgramUtilsConfig.DEFAULT);
// -> [est, sts]
```

### English morphology: lemmas and stop words

With the default config (`tryEnglishMorphAnalysis()` = `true`), irregular words are augmented with their lemma (`KEPT` → ngrams of `keep`, `ran` → of `run`). Stop words are filtered out completely — they would match practically every record.

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.SequencedSet;

SequencedSet<String> kept = NgramUtils.createNgrams(
        "KEPT", NgramUtils.Mode.PREFIX, NgramUtilsConfig.DEFAULT);
// -> [kep, kept, kee, keep]   (raw ngrams first, then lemma ngrams)

SequencedSet<String> ran = NgramUtils.createNgrams(
        "ran", NgramUtils.Mode.PREFIX, NgramUtilsConfig.DEFAULT);
// -> [ran, run]

SequencedSet<String> none = NgramUtils.createNgrams(
        "it was", NgramUtils.Mode.PREFIX, NgramUtilsConfig.DEFAULT);
// -> []   (both words are English stop words)
```

### Pre-tokenized unique words

If the same text is tokenized repeatedly (indexing + searching), tokenize once with `TextUtils.collectUniqueWords(String, boolean)` and reuse the word set — output is identical to the `String` overload.

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;
import guru.nicks.commons.utils.text.TextUtils;

import java.util.Set;
import java.util.SequencedSet;
import java.util.SortedSet;

SortedSet<String> uniqueWords = TextUtils.collectUniqueWords("tests", true);

SequencedSet<String> ngrams = NgramUtils.createNgrams(
        (Set<String>) uniqueWords, NgramUtils.Mode.ALL, NgramUtilsConfig.DEFAULT);
// -> [tes, test, tests, est, sts]
```

### Weighted ngrams (priority tiers)

`createWeightedNgrams(Set, NgramUtilsConfig)` returns the exact same ngram sequence as `Mode.ALL`, but each entry carries its tier: prefix ngrams are high-priority, infix ngrams low-priority (an ngram produced by both phases keeps the high tier). Useful for emitting weighted tsvector data where prefix matches rank above infix ones.

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;
import guru.nicks.commons.utils.text.TextUtils;

import java.util.SequencedSet;
import java.util.SortedSet;

SortedSet<String> uniqueWords = TextUtils.collectUniqueWords("tests", true);

SequencedSet<NgramUtils.WeightedNgram> weighted =
        NgramUtils.createWeightedNgrams(uniqueWords, NgramUtilsConfig.DEFAULT);
// -> [WeightedNgram[ngram=tes, highPriority=true],
//     WeightedNgram[ngram=test, highPriority=true],
//     WeightedNgram[ngram=tests, highPriority=true],
//     WeightedNgram[ngram=est, highPriority=false],
//     WeightedNgram[ngram=sts, highPriority=false]]
// accessors: wn.ngram(), wn.highPriority()
```

### Russian morphology (opt-in)

Enable `tryRussianMorphAnalysis()` to augment Russian words with their singular lemmas (`люди` → `человек`, `словами` → `слово`). Requires the `com.github.demidko:aot` JAR on the classpath (see Notes).

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.SequencedSet;

NgramUtilsConfig russianConfig = new NgramUtilsConfig() {
    @Override
    public boolean tryRussianMorphAnalysis() {
        return true;
    }
};

SequencedSet<String> ngrams = NgramUtils.createNgrams(
        "словАми", NgramUtils.Mode.PREFIX, russianConfig);
// -> [сло, слов, слова, словам, слово]   (last one comes from the lemma 'слово')

SequencedSet<String> elka = NgramUtils.createNgrams(
        "Ёлка", NgramUtils.Mode.PREFIX, russianConfig);
// -> [елк, елка]   ('ё' reduced to 'е' before tokenization)
```

### Custom length/count limits

Override any `NgramUtilsConfig` method to tune the output — all interface methods have defaults, so an anonymous subclass is enough (a lambda won't work, there is no single abstract method).

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.SequencedSet;

NgramUtilsConfig compact = new NgramUtilsConfig() {
    @Override
    public int getMaxNgramCount() {
        return 100;             // memory cap for long texts
    }

    @Override
    public int getMaxPrefixNgramLength() {
        return 4;               // shorter prefixes, smaller index
    }
};

SequencedSet<String> ngrams = NgramUtils.createNgrams(
        "strings", NgramUtils.Mode.PREFIX, compact);
// -> [str, stri, strin]   (max 4 letters per prefix; 'strings' itself is too long to appear)
```

## Notes

- **Words vs ngrams:** the original word is part of the result only if its length fits `[getMinNgramLength(), getMaxPrefixNgramLength()]` — `ox` is too short for trigrams, and a 7+ letter word doesn't contribute itself as a prefix ngram (only its prefixes up to 6 letters).
- **Pre-tokenized input contract:** the `createNgrams(Set, ...)` / `createWeightedNgrams(...)` overloads expect words that are *already lowercase* (and accent-reduced if `isReduceAccents()` is on) — no re-normalization is done. Passing the sorted set from `TextUtils.collectUniqueWords(String, boolean)` yields output identical to the `String` overload.
- **Optional dependency:** Russian morphological analysis needs `com.github.demidko:aot`; without it the feature is silently disabled and ngrams are generated without it. Include the dependency only when needed (the AOT dictionary consumes ~110 MB of RAM).
- **Capping:** generation stops early once `getMaxNgramCount()` (default `Short.MAX_VALUE`) distinct ngrams is reached; prefix ngrams have precedence over infix ones. `ASSUMED_NGRAMS_PER_WORD` (= 7) is only used to pre-size internal sets.
- **Thread-safety:** stateless static methods, safe for concurrent use (lemma lookups are internally cached).
- Empty/blank input or an empty word set yields an empty set — no exception is thrown.

## See Also

- [NgramUtilsConfig](NgramUtilsConfig.md) — all tuning knobs (lengths, caps, morph analysis switches)
- [EnglishUtils](EnglishUtils.md), [RussianUtils](RussianUtils.md) — the lemmatization engines
- [TextUtils](TextUtils.md), [FullTextSearchUtils](FullTextSearchUtils.md) — tokenization & the search pipeline
- [Module README](../../../../../../README.md)
- Cucumber tests: [NgramUtils.feature](../../../../../../src/test/resources/cucumber/text/NgramUtils.feature)
