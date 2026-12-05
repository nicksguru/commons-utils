# NgramUtilsConfig

`guru.nicks.commons.utils.text.NgramUtilsConfig` — module `commons-utils`.

Configuration interface for [NgramUtils](NgramUtils.md): controls ngram lengths and counts, accent reduction, and morphological analysis (English/Russian), plus the weighted `tsvector` output format. Reach for it whenever you call any `NgramUtils` or `FullTextSearchUtils` method and the defaults don't fit your index size / relevancy trade-off.

## Overview

- Interface where **every method has a default** — `NgramUtilsConfig.DEFAULT` is the ready-made instance; override only the knobs you need.
- No builder: since there is no single abstract method, customize via an anonymous subclass (a lambda won't compile).
- Tuning knobs: `getMinNgramLength()` (3), `getMaxPrefixNgramLength()` (6), `getMaxInfixNgramLength()` (3), `getMaxNgramCount()` (`Short.MAX_VALUE`).
- Feature switches: `isReduceAccents()` (`true`), `tryEnglishMorphAnalysis()` (`true`), `tryRussianMorphAnalysis()` (`false`, needs the optional `com.github.demidko:aot` JAR + ~110 MB RAM), `isWeightedTsvector()` (`false`).
- Instances are effectively immutable value objects — safe to hold in a `static final` constant, an entity field, or a Spring bean.

## Quick Start

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.SequencedSet;

SequencedSet<String> ngrams = NgramUtils.createNgrams(
        "tests", NgramUtils.Mode.PREFIX, NgramUtilsConfig.DEFAULT);
// -> [tes, test, tests]   (min length 3, max prefix length 6)
```

## Examples

### Override selected knobs (anonymous subclass)

Each config method is a default method, so an anonymous class overriding just what you need is the idiomatic "builder". Here: shorter prefixes and a lower ngram cap for a compact index.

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
        return 4;               // shorter prefixes, smaller DB index
    }
};

SequencedSet<String> ngrams = NgramUtils.createNgrams(
        "strings", NgramUtils.Mode.PREFIX, compact);
// -> [str, stri, strin]   ('strings' itself is too long to appear as a prefix ngram)
```

### Reusable named configuration

For clarity, declare named constants or a dedicated implementation class instead of repeating anonymous subclasses.

```java
import guru.nicks.commons.utils.text.NgramUtilsConfig;

public final class SearchConfigs {

    /** No English/stop-word processing, raw ngrams only. */
    public static final NgramUtilsConfig RAW = new NgramUtilsConfig() {
        @Override
        public boolean tryEnglishMorphAnalysis() {
            return false;
        }
    };

    private SearchConfigs() {
    }
}
```

### Russian morphological analysis (opt-in)

Turn on `tryRussianMorphAnalysis()` to augment Russian words with their lemma ngrams (`люди` → ngrams of `человек`). Requires the optional `com.github.demidko:aot` JAR on the classpath — without it the feature is silently disabled. Mind the ~110 MB dictionary read into RAM.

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
```

### Weighted tsvector format (PostgreSQL)

With `isWeightedTsvector()` on, `FullTextSearchUtils.buildFtsData(...)` emits `'chunk':positionWeight` annotations: weight `A` for short words / prefix ngrams, `B` for infix ones, so prefix matches rank above infix ones in `ts_rank`.

```java
import guru.nicks.commons.utils.text.FullTextSearchUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

NgramUtilsConfig postgresConfig = new NgramUtilsConfig() {
    @Override
    public boolean isWeightedTsvector() {
        return true;
    }
};

String ftsData = FullTextSearchUtils.buildFtsData(
        new StringBuilder("tests"), postgresConfig, 4096);
// -> "'tes':1A 'test':2A 'tests':3A 'est':4B 'sts':5B"
```

### Accent-insensitive search

`isReduceAccents()` (on by default) folds accented characters to their base ones before tokenization (`ä → a`, `ё → е`) — useful when the target DB index does not support collation-aware matching (Mongo).

```java
import guru.nicks.commons.utils.text.NgramUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.SequencedSet;

SequencedSet<String> ngrams = NgramUtils.createNgrams(
        "TêSt", NgramUtils.Mode.PREFIX, NgramUtilsConfig.DEFAULT);
// -> [tes, test]   ('ê' reduced to 'e')
```

## Notes

- **Why an interface, not a builder:** all methods are `default`, so `NgramUtilsConfig.DEFAULT` covers the common case and anonymous subclasses override individual knobs; a lambda cannot be used because there is no single abstract method.
- **English morph analysis trade-off:** when `tryEnglishMorphAnalysis()` is on, common English stop words ('the', 'a', 'was', ...) are removed *completely* — they produce no ngrams at all. It is fast and lightweight, hence on by default.
- **Russian morph analysis cost:** the AOT dictionary read into RAM is ~110 MB and the dependency (`com.github.demidko:aot`) is optional — include it only if you need Russian lemmatization.
- **`getMinNgramLength()` = 1 or 2** yields too many irrelevant hits and bloats the DB index; 3 is the sensible minimum.
- **`isWeightedTsvector()` cost:** annotated chunks are roughly twice as long as plain ones, so the same DB column cap holds fewer chunks.
- **`getMaxNgramCount()`** limits memory when parsing long texts (default `Short.MAX_VALUE`); prefix ngrams take precedence when the cap truncates.
- **Thread-safety:** implementations are expected to be immutable value objects; sharing one instance across threads (and entities) is safe.

## See Also

- [NgramUtils](NgramUtils.md) — the consumer of this config: ngram generation modes and examples
- [FullTextSearchUtils](FullTextSearchUtils.md) — the FTS pipeline (`buildFtsData`, weighted tsvector emission)
- [EnglishUtils](EnglishUtils.md), [RussianUtils](RussianUtils.md) — the morphology engines behind the switches
- [TextUtils](TextUtils.md) — tokenization
- [Module README](../../../../../../README.md)
