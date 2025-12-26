# Root Embedding Training: Lessons Learned

## Overview

This document captures key lessons learned during root embedding training for the Klareco project. It documents the **Function Word Collapse Problem**, the **Function Word Exclusion Principle**, and other training insights.

## The Problem: Embedding Collapse

### Symptoms
When training root embeddings with definition-based similarity, we observed:
- **Training looked successful**: 0.87+ correlation on validation set
- **Evaluation failed badly**: 55% root similarity accuracy (target: 85%)
- **Cluster separation was negative**: -9.1% (should be positive)

### Root Cause Analysis

We discovered **frequency-based embedding collapse**: high-frequency roots collapsed to nearly identical embeddings while rare roots remained diverse.

| Pair Type | Similarity |
|-----------|-----------|
| HIGH-FREQ vs HIGH-FREQ (kaj↔est, por↔per) | ~0.997-0.999 |
| LOW-FREQ vs LOW-FREQ (rare words) | -0.35 to +0.30 |
| HIGH-FREQ vs LOW-FREQ | -0.01 to +0.26 |

The most frequent roots (kaj=6215 occurrences, est=4162, por=3068) had essentially collapsed into nearly identical embeddings.

### Why It Happened

1. **Function words appear in every definition**: Words like "kaj" (and), "est" (is), "por" (for) appear in almost every Esperanto definition text.

2. **Jaccard similarity was polluted**: When computing definition similarity between "hund" (dog) and "kat" (cat), both definitions contain "kaj", "est", "por", etc. - inflating their apparent similarity.

3. **Model found a "safe" solution**: The easiest way to minimize loss for very common roots was to make them all point in roughly the same direction.

4. **Evaluation used Fundamento roots**: All test pairs (patr/tabl, hund/libr) were high-frequency content words that had collapsed together.

## The Solution: Function Word Exclusion Principle

See the dedicated wiki page: [[Function-Word-Exclusion-Principle]]

### Key Insight

Function words (kaj, de, en, la, mi, etc.) are **grammatical**, not **semantic**. In Klareco's architecture:
- Function words are handled by the **deterministic AST layer**
- Only **content words** get learned embeddings
- This prevents embedding collapse AND aligns with the AST-first architecture

### Key Changes

1. **Define FUNCTION_WORDS set** (~100 words):
   - Conjunctions: kaj, aŭ, sed, nek
   - Prepositions: al, de, en, per, por, sur
   - Pronouns/correlatives: mi, vi, li, kiu, kio, kie, tiu, tio
   - Copula/common verbs: est, far, hav, pov
   - Particles: la, ne, tre, nur, ankaŭ

2. **Filter function words from all training phases**:
   - Phase 2: Root embedding training
   - Phase 3: Corpus integration
   - Phase 4: Sentence encoding

3. **Add semantic cluster negatives**: Explicit negative pairs between known semantic categories with high weight.

### Results Comparison

| Metric | Before Fix | After Fix |
|--------|------------|-----------|
| Ekzercaro pairs | 21,797 | 18,413 |
| ReVo definition pairs | 231,118 | 27,280 |
| Total training pairs | 1,012,136 | 183,248 |
| Final correlation | 0.88 | 0.79 |
| neg_sim (should be ~0) | 0.015 | 0.005 |
| Cluster separation | -0.091 (BAD) | +0.033 (GOOD) |
| patr↔tabl similarity | 0.953 (BAD) | 0.045 (GOOD) |
| hund↔libr similarity | 0.969 (BAD) | 0.000 (GOOD) |
| Mean embedding norm | 0.215 (collapsed) | 0.063 (diverse) |

## Additional Lessons Learned

### Numbers Are Content Words (Issue #83)

Numbers (unu, du, tri, kvar, kvin) were initially in FUNCTION_WORDS but shouldn't be:
- Unlike true function words (la, kaj), numbers carry semantic content (quantity)
- "du hundoj" vs "mil hundoj" should have different embeddings
- **Fix**: Removed numbers from FUNCTION_WORDS

### Compound Words Are Emergent (Issue #80)

Compound words are NOT simply the sum of their parts:
- "vaporŝipo" (steamship) ≠ literal "steam" + "ship"
- "sunfloro" (sunflower) is a specific plant, not a "sun flower"
- Like English: "butterfly" ≠ "butter" + "fly"

**Implications for training**:
- Composition provides reasonable initialization for unknown compounds
- Frequent compounds should develop their own specialized embeddings
- Don't assume additive semantics

### Negation Requires Architectural Support (Issue #78)

`ne` (not) is excluded as a function word, but negation is semantically critical:
- "Mi amas vin" vs "Mi ne amas vin" have opposite meanings
- Current embeddings cannot distinguish them
- **Solution needed**: Parser/AST must mark negation, sentence encoder must use it

### Weak Training Signals (Issue #81)

"Same source = similar" is a weak training signal for sentence embeddings:
- Documents contain semantically diverse sentences
- Topical relatedness ≠ semantic similarity
- Need better paraphrase detection or graded similarity

### Affix Semantics (Issue #79)

Affix training based on "shared roots" captures productivity, not semantics:
- `mal-` (opposite) and `re-` (again) share many roots but have different meanings
- Better: group affixes by semantic function (degree modifiers, valency changes, etc.)

### Accusative Case (Issue #77)

Word order with accusative marking changes meaning:
- "La hundo vidas la katon" (dog sees cat)
- "La hundon vidas la kato" (cat sees dog)

Same roots, opposite meanings. AST roles should capture this, but training signal may not teach it.

### Correlatives Have Structure (Issue #76)

The 45 correlatives have compositional structure:
- ki- (question) + -o (thing) = kio (what)
- ti- (that) + -e (place) = tie (there)

Currently excluded entirely. Could be handled compositionally like affixes.

## Implementation Across Training Phases

### Phase 2: Root Embeddings
- FUNCTION_WORDS filter applied to Ekzercaro and ReVo pairs
- Semantic cluster negatives added
- Graded similarity targets (not binary)

### Phase 3: Corpus Integration
- FUNCTION_WORDS filter in `extract_roots_from_ast()`
- Graded targets based on co-occurrence frequency
- Semantic cluster negatives with weight=3.0

### Phase 4: Sentence Encoding
- FUNCTION_WORDS filter in `extract_words_from_ast()`
- Only content words contribute to sentence embeddings
- AST role attention weights pool by syntactic role

## Open Issues for Future Work

### High Priority (Parser/AST Changes Required)

These issues require parser changes and must be addressed before reparsing the corpus (#86):

| Issue | Description | Status |
|-------|-------------|--------|
| #76 | Correlative structure - decompose ki-/ti-/ĉi-/neni-/i- prefixes | Parser enhancement needed |
| #78 | Negation handling - mark `negita` flag on verbs/sentences | **Implemented** in parser.py |
| #80 | Compound word decomposition (vaporŝipo → vapor+ŝip) | Parser enhancement needed |
| #84 | Participle tense/voice structure | Parser enhancement needed |
| #85 | Parser artifacts in root extraction | Bug fixes needed |
| #87 | Sentence type detection (question/command/statement) | Parser enhancement needed |
| #88 | Elision handling (l', hund') for poetry | Parser enhancement needed |
| #89 | Preposition 'por' not recognized | **Bug** - high priority |
| #90 | Adverb root extraction incorrect (rapid→rap+id) | Bug fix needed |
| #91 | Conditional mood shown as 'tempo' not 'modo' | Structural fix needed |

### Medium Priority (Training Improvements)

| Issue | Priority | Status |
|-------|----------|--------|
| #77 Accusative case | Medium-High | Needs role-aware training |
| #79 Affix semantics | Medium | Needs semantic grouping |
| #81 Weak training signal | Medium | Needs paraphrase data |
| #82 Antonym relationships | Medium | Needs mal- handling |

### Blocked

| Issue | Blocked By |
|-------|------------|
| #86 Reparse corpus | All high-priority parser issues above |

## Key Takeaways

1. **Always filter function words** in any co-occurrence or similarity training
2. **Function words belong in the AST layer**, not the embedding layer
3. **Monitor embedding diversity**, not just training correlation
4. **Include explicit negative pairs** for semantic separation
5. **Numbers are content words**, not function words
6. **Compound semantics are emergent**, not additive
7. **Negation requires architectural support**, not just training changes
8. **Grammatical features have semantic content** - detect deterministically, learn effect (#101)
9. **Staged pipeline training** - freeze each stage before training next (#106)
10. **AST as "thought"** - models read/write to designated AST slots for interpretability

## Related Pages

- [[Function-Word-Exclusion-Principle]]
- [[Fundamento-Centered-Training]]
- [[Compositional-Embeddings]]
- [[Deterministic-vs-Learned-Boundaries]]
- [[Grammatical-Features-Semantic-Audit]] - Which grammar has semantics
- Issue #106 - AST Enrichment Pipeline
- Issue #107 - AST Thought Visualizer
