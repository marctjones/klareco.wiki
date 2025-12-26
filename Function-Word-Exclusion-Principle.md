# Function Word Exclusion Principle

**Status**: Core Architectural Decision
**Related**: [[Compositional-Embeddings]], [[Fundamento-Centered-Training]], [[Deterministic-vs-Learned-Boundaries]]

## Summary

Function words are excluded from learned embeddings in Klareco. Their meaning is structural/grammatical, not semantic, and is fully captured by the deterministic AST layer.

## What Are Function Words?

**Function words** (closed-class words) serve grammatical purposes rather than carrying semantic content:

| Category | Esperanto Examples | Purpose |
|----------|-------------------|---------|
| Conjunctions | kaj, aŭ, sed, ĉar, ke, se | Connect clauses |
| Prepositions | de, en, al, kun, per, por, pri | Show relationships |
| Pronouns | mi, vi, li, ŝi, ni, ili, oni | Reference entities |
| Correlatives | kiu, tiu, ĉiu, kio, tie, kiel | Question/point/quantify |
| Articles | la | Definiteness |
| Particles | ne, tre, nur, ankaŭ, eĉ, ja | Modify meaning |
| Copula/auxiliaries | est, far, hav, pov, dev, vol | Grammatical functions |

**Content words** (open-class words) carry semantic meaning: nouns (hundo, tablo), verbs (manĝi, legi), adjectives (bela, granda).

## Why Exclude Function Words?

### The Embedding Collapse Problem

When training embeddings on co-occurrence patterns, function words cause all content words to collapse toward the same point in embedding space.

**The mechanism**:
1. Function words appear in almost every sentence regardless of topic
2. Co-occurrence training says "words in same context are similar"
3. Result: Every content word becomes similar to every function word
4. Transitively: All content words become similar to each other

**Example**:
```
"La hundo manĝas"     → hundo ↔ la (similar)
"La tablo estas granda" → tablo ↔ la (similar)
"La libro estas bela"   → libro ↔ la (similar)

∴ hundo ≈ tablo ≈ libro (all similar via "la"!)
```

### Empirical Evidence

Analysis of the Klareco corpus (5,000 sentences):
- **38.2%** of extracted roots are function words
- **63.3%** of co-occurrence pairs involve at least one function word
- Top 16 most frequent roots are ALL function words

Without filtering:
- `patr ↔ tabl` similarity: +0.972 (should be ~0.0)
- Cluster separation: -0.103 (negative = collapsed)

With filtering:
- `patr ↔ tabl` similarity: +0.045 (correct!)
- Cluster separation: +0.033 (positive = differentiated)

## The Architectural Fit

This isn't a workaround—it's a core feature of Klareco's design.

### Why It Makes Sense for Klareco

1. **AST captures function word meaning**: The parser already encodes prepositions, pronouns, and conjunctions structurally in the AST

2. **Esperanto's regularity**: Function words are purely structural, unlike English where "the" vs "a" carries subtle semantic nuance

3. **Compositional embeddings**: The system decomposes words into `radiko + prefikso + sufiksoj + endings`. Function word "roots" like `kaj`, `de`, `la` don't compose—they're atomic grammatical particles

4. **Deterministic vs Learned boundary**: Function words belong in the deterministic layer, content words in the learned layer

### The Deterministic-Learned Split

```
DETERMINISTIC (AST layer):
├── Grammar rules (16 Esperanto rules)
├── Morphology analysis
├── Function word handling  ← NEW: explicitly part of this layer
└── Syntactic structure

LEARNED (Embedding layer):
├── Content word root embeddings (320K params)
├── Semantic similarity
└── Reasoning patterns
```

## Implementation

### The FUNCTION_WORDS Set

Defined in both `train_root_embeddings.py` and `integrate_corpus.py`:

```python
FUNCTION_WORDS = {
    # Conjunctions
    'kaj', 'aŭ', 'sed', 'nek', 'do', 'tamen', 'ĉar', 'ke', 'se',
    # Prepositions
    'al', 'de', 'en', 'el', 'kun', 'per', 'por', 'pri', 'sen', 'sur', 'sub', 'ĉe', 'tra', 'ĉirkaŭ',
    # Pronouns/correlatives
    'mi', 'vi', 'li', 'ŝi', 'ĝi', 'ni', 'ili', 'si', 'oni',
    'kiu', 'kio', 'kia', 'kie', 'kiel', 'kiam', 'kiom', 'kial',
    'tiu', 'tio', 'tia', 'tie', 'tiel', 'tiam', 'tiom', 'tial',
    'ĉiu', 'ĉio', 'ĉia', 'ĉie', 'ĉiel', 'ĉiam', 'ĉiom', 'ĉial',
    'neniu', 'nenio', 'nenia', 'nenie', 'neniel', 'neniam', 'neniom', 'nenial',
    'iu', 'io', 'ia', 'ie', 'iel', 'iam', 'iom', 'ial',
    # Common verbs/copula
    'est', 'far', 'hav', 'pov', 'dev', 'vol', 'deb',
    # Articles/particles
    'la', 'ne', 'tre', 'nur', 'ankaŭ', 'eĉ', 'ja', 'jen', 'jes', 'plej', 'pli', 'tro',
    # Other high-frequency
    'tut', 'mult', 'sam', 'ali', 'unu', 'du', 'tri', 'kvar', 'kvin',
}
```

### Where Filtering Happens

1. **Positive pair creation**: Function words filtered from co-occurrence pairs
2. **Negative sampling**: Only content words sampled as negatives
3. **AST root extraction**: Function words excluded when extracting roots

## Semantic Cluster Negatives

To further prevent collapse, training includes explicit "push-apart" signals between unrelated semantic categories:

```python
SEMANTIC_CLUSTERS = {
    'family': ['patr', 'matr', 'fil', 'frat', ...],
    'animals': ['hund', 'kat', 'bird', 'fiŝ', ...],
    'body': ['kap', 'man', 'brak', 'okul', ...],
    'time': ['tag', 'nokt', 'hor', 'jar', ...],
    'places': ['dom', 'urb', 'land', 'lok', ...],
    'food': ['pan', 'lakt', 'viand', 'frukt', ...],
    'nature': ['arb', 'flor', 'herb', 'sun', ...],
}
```

Cross-cluster pairs (e.g., `patr ↔ hund`, `dom ↔ fiŝ`) are added as negatives with high weight (3.0-5.0x) to ensure categories remain separated.

## Alternative Approaches Considered

### Option B: Separate Embedding Spaces
Train function word embeddings in a separate space with different objectives (e.g., predict syntactic role).

**Rejected**: Added complexity with unclear benefit for Klareco's use cases.

### Option C: Train with Low Weight
Include function words but with very low similarity targets (e.g., 0.1).

**Rejected**: Still risks polluting the semantic space; cleaner to exclude entirely.

## Verification

After implementing function word exclusion, verify with:

```bash
python scripts/training/evaluate_embeddings.py
```

Success criteria:
- `patr ↔ tabl` similarity: < 0.2 (unrelated concepts)
- `patr ↔ fil` similarity: > 0.4 (related concepts)
- Cluster separation: > 0.0 (positive = differentiated)

## References

- GitHub Discussion #74: "Root Embedding Training Lessons Learned"
- `CLAUDE.md`: Function Word Exclusion Principle section
- `scripts/training/train_root_embeddings.py`: FUNCTION_WORDS definition
- `scripts/training/integrate_corpus.py`: FUNCTION_WORDS and SEMANTIC_CLUSTERS
