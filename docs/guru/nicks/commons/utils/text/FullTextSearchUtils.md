# FullTextSearchUtils

`guru.nicks.commons.utils.text.FullTextSearchUtils` — module `commons-utils`.

Computational core for full-text search (FTS): joins several text fields in a single pass with a streaming SHA-256 checksum, and builds length-capped ngram search data from that text (plain or Postgres-weighted `tsvector` format). Reach for it when implementing a change-detecting FTS index: compare checksums to skip rebuilds, and store the capped chunk string as the searchable data.

## Overview

- `collectFtsDataSource(Collection<Supplier<String>>)` joins non-blank supplier values with single spaces while feeding an SHA-256 digest with the exact same bytes — one pass, no intermediate joined string.
- `buildFtsData(StringBuilder, NgramUtilsConfig, int)` turns the joined text into unique chunks: short words + all ngrams (via [NgramUtils](NgramUtils.md)), capped at `maxLength`, stopping at the first chunk that would not fit.
- `createFtsChunks(String, NgramUtilsConfig)` returns the same chunk material as a `SequencedSet<String>` instead of a capped string.
- `estimateFtsDataLength(NgramUtilsConfig, int, Collection<String>)` pre-estimates the output size (used to size builders / DB columns).
- With `NgramUtilsConfig.isWeightedTsvector()` on, chunks are emitted as `'chunk':positionWeight` (Postgres `tsvector` input syntax): weight `A` for short words and prefix ngrams, `B` for infix ones.
- Tokenization strips punctuation, so chunks are safe to embed in DB queries (no SQL injection surface).

## Quick Start

```java
import guru.nicks.commons.utils.text.FullTextSearchUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.List;

var source = FullTextSearchUtils.collectFtsDataSource(
        List.of(() -> product.getName(), () -> product.getDescription()));

// only rebuild the search data when the content actually changed
if (!source.checksum().equals(storedChecksum)) {
    String ftsData = FullTextSearchUtils.buildFtsData(
            source.builder(), NgramUtilsConfig.DEFAULT, 4096);
    // -> "tes test tests est sts"  for the text "tests"
    save(source.checksum(), ftsData);
}
```

## Examples

### Collect search text with a change-detection checksum

`null` suppliers and blank values are skipped; kept values are joined with a single space. The checksum is byte-identical to `ChecksumUtils.computeJsonChecksum(joinedText)`, so it stays compatible with existing DB rows. An empty supplier collection yields the digest of zero bytes.

```java
import guru.nicks.commons.utils.text.FullTextSearchUtils;

import java.util.List;

var source = FullTextSearchUtils.collectFtsDataSource(List.of(
        () -> "Widget",
        null,                       // skipped
        () -> "  ",                 // blank - skipped
        () -> "blue widget"));

source.builder().toString();  // -> "Widget blue widget"
source.checksum();            // -> Base64 SHA-256 of those exact bytes
```

### Build plain (unweighted) FTS data

Text is tokenized once into unique words; words shorter than `getMinNgramLength()` are appended first (English stop words removed when morph analysis is on), then all ngrams in creation order. Appending stops at the first chunk that would exceed `maxLength`.

```java
import guru.nicks.commons.utils.text.FullTextSearchUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

String ftsData = FullTextSearchUtils.buildFtsData(
        new StringBuilder("tests"), NgramUtilsConfig.DEFAULT, 4096);
// -> "tes test tests est sts"
```

### Weighted tsvector format (PostgreSQL)

With `isWeightedTsvector()` on, every chunk is annotated as `'chunk':positionWeight` — `A` for short words and prefix ngrams, `B` for infix ones — so `ts_rank` scores prefix matches 2.5x higher than infix ones. Chunk ordering, dedup and caps are identical to the plain format; positions wrap at 16383 (the Postgres `tsvector` maximum).

```java
import guru.nicks.commons.utils.text.FullTextSearchUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

NgramUtilsConfig weightedConfig = new NgramUtilsConfig() {
    @Override
    public boolean isWeightedTsvector() {
        return true;
    }
};

String ftsData = FullTextSearchUtils.buildFtsData(
        new StringBuilder("tests"), weightedConfig, 4096);
// -> "'tes':1A 'test':2A 'tests':3A 'est':4B 'sts':5B"
```

### Chunks as a set (no length cap)

`createFtsChunks(String, NgramUtilsConfig)` returns short words plus all ngrams as an ordered set — useful when the storage layer wants the pieces rather than a joined string.

```java
import guru.nicks.commons.utils.text.FullTextSearchUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.SequencedSet;

SequencedSet<String> chunks = FullTextSearchUtils.createFtsChunks(
        "TêSt it ox", NgramUtilsConfig.DEFAULT);
// -> [ox, tes, test, tests, est, sts]
//    'ox' - short word (kept), 'it' - English stop word (removed),
//    accents reduced ('ê' -> 'e') before tokenization
```

### Estimate the FTS data length up front

`estimateFtsDataLength(NgramUtilsConfig, int, Collection<String>)` gives a rough upper bound for sizing DB columns or builders — pass `config.getMinNgramLength()` as the second argument.

```java
import guru.nicks.commons.utils.text.FullTextSearchUtils;
import guru.nicks.commons.utils.text.NgramUtilsConfig;

import java.util.List;

int estimated = FullTextSearchUtils.estimateFtsDataLength(
        NgramUtilsConfig.DEFAULT, NgramUtilsConfig.DEFAULT.getMinNgramLength(), List.of("tests"));
// -> 40   (rough: 1 word + 7 assumed ngrams per word, ~5 chars per chunk)
```

## Notes

- **Checksum compatibility:** `FtsDataSource.checksum()` equals `ChecksumUtils.computeJsonChecksum(...)` of the joined text — the digest is streamed instead of rebuilding the text, so the common unchanged-content path never materializes a full copy.
- **Length cap semantics:** both formats stop at the *first* chunk that would exceed `maxLength` (break, not skip); chunks after it are dropped entirely.
- **Weighted cost:** annotated chunks are roughly twice as long as plain ones, so the same `maxLength` holds fewer chunks — hoist `maxLength` per rebuild (callers pass it in, not the config, because it may be computed in a config subclass).
- **Empty input:** an empty/null supplier collection produces an empty builder and the digest of zero bytes; blank text yields an empty FTS data string — no exceptions.
- **The `IllegalArgumentException` documented on `buildFtsData`** (SQL injection suspicion) is effectively unreachable — tokenization already strips punctuation.
- **Thread-safety:** stateless static methods; a fresh SHA-256 digest is created per `collectFtsDataSource` call — safe for concurrent use.

## See Also

- [NgramUtils](NgramUtils.md), [NgramUtilsConfig](NgramUtilsConfig.md) — ngram generation and its tuning knobs
- [EnglishUtils](EnglishUtils.md) — stop word / lemma filtering inside the chunk phases
- [TextUtils](TextUtils.md) — tokenization (`collectUniqueWords`)
- [ChecksumUtils](../crypto/ChecksumUtils.md) — the checksum format `FtsDataSource.checksum()` matches
- [Module README](../../../../../../README.md)
