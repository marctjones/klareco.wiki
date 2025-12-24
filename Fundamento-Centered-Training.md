# Fundamento-Centered Training Plan

**For**: Klareco Wiki
**Audience**: Developers implementing the training pipeline
**Purpose**: Define a training strategy that leverages Esperanto's authoritative texts

---

## Executive Summary

Traditional embedding training uses **statistical patterns** (co-occurrence, next-token prediction). Klareco can do better by using **definitional semantics** from authoritative sources.

**Key Insight**: The Fundamento de Esperanto provides supervised semantic labels for ~2,600 roots in 5 languages. This is not just training data - it's **ground truth**.

---

## Why This Approach is Different

### Traditional Approach (Corpus-Only)
```
Corpus sentences → Co-occurrence statistics → Embeddings
                   (unsupervised)
```

**Problems**:
- Learns from noise and errors in corpus
- No way to distinguish authoritative from informal usage
- Grammar patterns get learned (wasteful for Esperanto)

### Fundamento-Centered Approach
```
Fundamento → Supervised semantic anchors → Initial embeddings
                                                   ↓
Corpus → Contrastive refinement → Final embeddings
         (weighted by source authority)
```

**Advantages**:
- Start with verified meanings, not random initialization
- Weight training by source authority
- Use corpus for refinement, not discovery

---

## Training Phases

### Phase 0: Fundamento Bootstrap (Priority: HIGHEST)

**Goal**: Extract structured data from Fundamento and initialize embeddings with semantic anchors.

#### 0.1 Parse Universala Vortaro

Extract ~2,600 roots with 5-language translations:

```python
# Input: data/raw/fundamento/fundamento_de_esperanto.txt
# Output: data/vocabularies/fundamento_roots.json

{
    "am": {
        "translations": {
            "fr": "aimer",
            "en": "love",
            "de": "lieben",
            "ru": "любить",
            "pl": "kochać"
        },
        "line_number": 5336,
        "category": "verb_root"
    },
    "bon": {
        "translations": {
            "fr": "bon",
            "en": "good",
            "de": "gut",
            "ru": "хороший",
            "pl": "dobry"
        },
        "line_number": 5420,
        "category": "adjective_root"
    }
    // ... ~2,600 entries
}
```

#### 0.2 Parse Ekzercaro

Extract Zamenhof's example sentences:

```python
# Input: Lines 2072-5295 of Fundamento
# Output: data/training/ekzercaro_sentences.jsonl

{
    "text": "La patro kaj la filo.",
    "exercise_number": 1,
    "roots": ["patr", "fil"],
    "ast": {...},
    "confidence": "authoritative"
}
```

#### 0.3 Initialize Root Embeddings

Use cross-lingual alignment to initialize:

```python
# Strategy: Use pre-trained English embeddings as semantic anchors

for root, data in fundamento_roots.items():
    english_translation = data["translations"]["en"]
    initial_vector = english_embeddings[english_translation]
    root_embeddings[root] = project_to_esperanto_space(initial_vector)
```

**Why this works**: English embeddings (e.g., from word2vec, GloVe) encode semantic relationships. By initializing Esperanto roots with their English translations' vectors, we inherit semantic structure.

**Issue**: #65 - Implement Fundamento vocabulary extraction

---

### Phase 1: Affix Semantic Learning

**Goal**: Learn how affixes transform root meanings.

#### 1.1 Affix Transformation Training

Esperanto affixes have **consistent semantic effects**:

| Affix | Effect | Example |
|-------|--------|---------|
| mal- | opposite | bona → malbona (good → bad) |
| -et- | diminutive | domo → dometo (house → cottage) |
| -eg- | augmentative | domo → domego (house → mansion) |
| -ej- | place | lerni → lernejo (learn → school) |
| -ul- | person | riĉa → riĉulo (rich → rich person) |
| -il- | tool | kombi → kombilo (comb → comb [tool]) |

**Training Objective**: Learn transformation vectors for each affix.

```python
# Triplet loss: (anchor, positive, negative)
# anchor: "bona" embedding
# positive: "malbona" embedding (should be opposite direction)
# negative: "rapida" embedding (unrelated)

loss = max(0, margin - sim(anchor, positive) + sim(anchor, negative))
```

**Issue**: #66 - Implement affix transformation training

---

### Phase 2: Contrastive Corpus Refinement

**Goal**: Refine embeddings using corpus while respecting authority hierarchy.

#### 2.1 Source-Weighted Contrastive Learning

Not all training examples are equal:

```python
source_weights = {
    "fundamento_ekzercaro": 10.0,  # Zamenhof's own examples
    "fundamenta_krestomatio": 5.0,  # Zamenhof-curated anthology
    "plena_vortaro": 2.0,           # Official dictionary
    "wikipedia": 1.0,               # Community content
    "gutenberg": 1.5,               # Edited translations
}

def weighted_contrastive_loss(anchor, positive, negatives, source):
    weight = source_weights[source]
    base_loss = contrastive_loss(anchor, positive, negatives)
    return weight * base_loss
```

#### 2.2 Document-Level Similarity

For Wikipedia, use article boundaries as semantic grouping:

```python
# Positive pairs: sentences from same article
# Negative pairs: sentences from different articles

# This captures topical coherence without explicit labels
```

**Issue**: #67 - Implement weighted contrastive training

---

### Phase 3: Sentence Encoding

**Goal**: Build sentence embeddings from root embeddings.

#### 3.1 Compositional Sentence Embedding

```python
def embed_sentence(ast, root_embeddings, affix_embeddings):
    word_embeddings = []
    for word in ast.words:
        # Compose word from root + affixes
        root_vec = root_embeddings[word.root]
        for affix in word.affixes:
            root_vec = apply_affix(root_vec, affix_embeddings[affix])
        word_embeddings.append(root_vec)

    # Pool word embeddings (weighted by position/role)
    return pool_with_attention(word_embeddings, ast.structure)
```

#### 3.2 AST-Aware Pooling

Use AST structure for informed pooling:
- Subject/Object get higher weight than modifiers
- Verbs carry core semantic content
- Adjectives modify adjacent nouns

**Issue**: #68 - Implement AST-aware sentence encoding

---

### Phase 4: Evaluation

**Goal**: Verify embeddings capture Esperanto semantics correctly.

#### 4.1 Root Similarity Accuracy

Test on known semantic relationships:

```python
test_pairs = [
    # Synonyms should be similar
    ("hundo", "hundido", "high"),  # dog, puppy
    ("granda", "vasta", "high"),   # big, vast

    # Antonyms should be opposite
    ("bona", "malbona", "opposite"),
    ("varma", "malvarma", "opposite"),

    # Unrelated should be low similarity
    ("tablo", "rapida", "low"),    # table, fast
]

for root1, root2, expected in test_pairs:
    sim = cosine_similarity(embeddings[root1], embeddings[root2])
    assert matches_expectation(sim, expected)
```

#### 4.2 Affix Transformation Consistency

Verify affixes work uniformly:

```python
# mal- should consistently give opposite direction
mal_vectors = []
for root in ["bona", "granda", "varma", "facila"]:
    diff = embeddings[f"mal{root}"] - embeddings[root]
    mal_vectors.append(normalize(diff))

# All mal- vectors should be similar
assert pairwise_similarity(mal_vectors) > 0.8
```

#### 4.3 Retrieval Quality

Test on Q&A pairs:

```python
# Query: "Kiu estis Zamenhof?" (Who was Zamenhof?)
# Expected: Retrieve sentences about Zamenhof

query_embedding = embed_sentence(parse("Kiu estis Zamenhof?"))
retrieved = faiss_index.search(query_embedding, k=10)
assert "Zamenhof" in [r.text for r in retrieved[:3]]
```

**Issue**: #69 - Implement embedding evaluation suite

---

## Parameter Budget

| Component | Parameters | Notes |
|-----------|------------|-------|
| Fundamento root embeddings | 166K | 2,600 roots × 64d |
| Extended root embeddings | 320K | 5,000 roots × 64d (includes OOV) |
| Affix embeddings | 6.4K | 100 affixes × 64d |
| Grammatical features | 0 | Frozen deterministic |
| Sentence encoder | 500K-2M | GNN or Transformer |
| **Total** | **~2.5M** | vs. 110M for BERT |

---

## Success Criteria

| Metric | Target | Measurement |
|--------|--------|-------------|
| Root similarity accuracy | >85% | Manual test set |
| Affix transformation consistency | >80% | Vector similarity |
| Retrieval MRR@10 | >0.6 | Held-out Q&A pairs |
| Ekzercaro parsing | 100% | All sentences parseable |
| Grammar-free embeddings | Pass | No grammatical clustering |

---

## Implementation Order

```
Week 1-2: Phase 0 (Fundamento Bootstrap)
├── Issue #65: Extract Fundamento vocabulary
├── Issue #70: Parse Ekzercaro sentences
└── Issue #71: Initialize embeddings from translations

Week 3-4: Phase 1 (Affix Learning)
├── Issue #66: Affix transformation training
└── Issue #72: Evaluate affix consistency

Week 5-6: Phase 2 (Corpus Refinement)
├── Issue #67: Weighted contrastive training
└── Issue #73: Document-level similarity

Week 7-8: Phase 3-4 (Sentence Encoding + Eval)
├── Issue #68: AST-aware sentence encoding
└── Issue #69: Evaluation suite
```

---

## Comparison to Previous Approach

| Aspect | Previous (MLM/Contrastive) | Fundamento-Centered |
|--------|---------------------------|---------------------|
| Initialization | Random | Cross-lingual from translations |
| Primary signal | Corpus statistics | Definitional semantics |
| Grammar handling | Learned (wasteful) | Deterministic (0 params) |
| Authority weighting | None | Source-tiered |
| Affix learning | Implicit | Explicit transformation |
| Evaluation | Corpus metrics | Semantic correctness |

---

## Related Documentation

- [[Fundamento-de-Esperanto]] - The canonical source document
- [[Authoritative-Esperanto-Texts]] - All training sources ranked
- [[Embedding-Training-Strategies]] - Comparison of approaches
- [[Compositional-Embeddings]] - Architecture details

---

## GitHub Issues

This plan supersedes the previous training approach. See:
- Epic: Fundamento-Centered Training (#TBD)
- Closes: #57, #58, #59, #60, #61, #62, #63, #64

---

*Last updated: December 2024*
