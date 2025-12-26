# Fundamento-Centered Training Plan

**For**: Klareco Wiki
**Audience**: Developers implementing the training pipeline
**Purpose**: Define a training strategy that leverages Esperanto's authoritative texts

> **Note**: This page describes the core training philosophy. For the comprehensive implementation plan incorporating lessons learned, see **`TRAINING_PLAN_V3.md`** in the repository and Issue #100.

---

## Executive Summary

Traditional embedding training uses **statistical patterns** (co-occurrence, next-token prediction). Klareco uses **definitional semantics** from authoritative sources, trained purely in Esperanto.

**Key Insight**: We train root embeddings using a strict authority hierarchy:
1. **Fundamento's Universala Vortaro** (highest) - Definitional ground truth for ~2,600 roots
2. **Plena Vortaro definitions** (next) - Rich Esperanto→Esperanto semantic relationships (~15K entries)
3. **Corpus co-occurrence** (lowest) - Refinement from usage patterns

**Why Pure Esperanto**: Cross-lingual embedding borrowing (e.g., initializing from English word2vec) would contaminate our embeddings with foreign grammar patterns. Since Klareco handles grammar deterministically, we want embeddings that encode *only semantic meaning*.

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

### Phase 0: Fundamento Semantic Grounding (Priority: HIGHEST)

**Goal**: Use Universala Vortaro as **definitional semantic labels** for root embeddings.

The Fundamento's Universala Vortaro contains ~2,600 roots with 5-language translations. This is **supervised semantic information** - we know what each root means by definition.

#### 0.1 Parse Universala Vortaro

Extract structured vocabulary:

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
    }
    // ... ~2,600 entries
}
```

**Training Use**: The 5-language translations serve as **semantic labels** (not for embedding borrowing). When 4/5 translations agree on a concept, that's the definitional meaning.

#### 0.2 Parse Ekzercaro

Extract Zamenhof's curated example sentences:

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

**Training Use**: Co-occurrence signal with highest weight. Zamenhof intentionally grouped roots in teaching contexts.

**Issue**: #65 - Implement Fundamento vocabulary extraction

---

### Phase 1: Plena Vortaro Definition Training (Priority: HIGH)

**Goal**: Build semantic relationships from Esperanto→Esperanto definitions.

The Plena Vortaro contains ~15,000 entries with definitions *in Esperanto*. This provides rich semantic signal without any foreign language contamination.

#### 1.1 Parse PV Definitions

Extract definition roots for each entry:

```python
# Input: data/grammar/plena_vortaro.txt
# Output: data/vocabularies/pv_definitions.json

{
    "hundo": {
        "definition": "dommastrumata karnomanĝanto",
        "definition_roots": ["dom", "mastr", "um", "karn", "manĝ"],
        "related_entries": ["kato", "besto", "mamulo"]
    },
    "kato": {
        "definition": "dommastrumata karnomanĝanto",
        "definition_roots": ["dom", "mastr", "um", "karn", "manĝ"],
        "related_entries": ["hundo", "besto", "mamulo"]
    }
}
```

#### 1.2 Definition-Based Similarity

Roots with shared definition words should have similar embeddings:

```python
# "hundo" and "kato" both have definition roots:
#   ["dom", "mastr", "um", "karn", "manĝ"]
# → They should be close in embedding space

def pv_similarity_loss(root_embeddings, pv_data):
    for root, data in pv_data.items():
        # Find other roots with overlapping definition words
        definition_set = set(data["definition_roots"])
        for other_root, other_data in pv_data.items():
            if root != other_root:
                other_def_set = set(other_data["definition_roots"])
                overlap = len(definition_set & other_def_set)
                if overlap > 0:
                    # Higher overlap = should be more similar
                    target_sim = overlap / max(len(definition_set), len(other_def_set))
                    loss += similarity_loss(
                        root_embeddings[root],
                        root_embeddings[other_root],
                        target_sim
                    )
```

**Why this is powerful**: Words like "hundo" and "kato" may never co-occur in sentences, but their PV definitions share roots → they get similar embeddings.

**Issue**: #66 - Implement PV definition parsing and training

---

### Phase 2: Affix Semantic Learning

**Goal**: Learn how affixes transform root meanings.

#### 2.1 Affix Transformation Training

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

**Issue**: #67 - Implement affix transformation training

---

### Phase 3: Corpus Co-occurrence Refinement (Priority: LOW)

**Goal**: Refine embeddings using corpus while respecting authority hierarchy.

**Note**: This phase has lowest weight. Fundamento and PV provide the primary semantic signal; corpus adds usage-based refinement.

#### 3.1 Source-Weighted Contrastive Learning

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

#### 3.2 Document-Level Similarity

For Wikipedia, use article boundaries as semantic grouping:

```python
# Positive pairs: sentences from same article
# Negative pairs: sentences from different articles

# This captures topical coherence without explicit labels
```

**Issue**: #68 - Implement weighted contrastive training

---

### Phase 4: Sentence Encoding

**Goal**: Build sentence embeddings from root embeddings.

#### 4.1 Compositional Sentence Embedding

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

#### 4.2 AST-Aware Pooling

Use AST structure for informed pooling:
- Subject/Object get higher weight than modifiers
- Verbs carry core semantic content
- Adjectives modify adjacent nouns

**Issue**: #69 - Implement AST-aware sentence encoding

---

### Phase 5: Evaluation

**Goal**: Verify embeddings capture Esperanto semantics correctly.

#### 5.1 Root Similarity Accuracy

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

#### 5.2 Affix Transformation Consistency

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

#### 5.3 Retrieval Quality

Test on Q&A pairs:

```python
# Query: "Kiu estis Zamenhof?" (Who was Zamenhof?)
# Expected: Retrieve sentences about Zamenhof

query_embedding = embed_sentence(parse("Kiu estis Zamenhof?"))
retrieved = faiss_index.search(query_embedding, k=10)
assert "Zamenhof" in [r.text for r in retrieved[:3]]
```

**Issue**: #70 - Implement embedding evaluation suite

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
Phase 0: Fundamento Semantic Grounding (HIGHEST PRIORITY)
├── Issue #65: Extract Fundamento vocabulary (UV + Ekzercaro)
└── Parse 5-language translations as semantic labels

Phase 1: Plena Vortaro Definitions (HIGH PRIORITY)
├── Issue #66: Parse PV definitions
└── Build definition-based similarity graph

Phase 2: Affix Learning
└── Issue #67: Affix transformation training

Phase 3: Corpus Refinement (LOW PRIORITY)
└── Issue #68: Weighted contrastive training on corpus

Phase 4: Sentence Encoding
└── Issue #69: AST-aware sentence encoding

Phase 5: Evaluation
└── Issue #70: Evaluation suite
```

**Key Insight**: The first two phases (Fundamento + PV) provide the primary semantic signal. Corpus training (Phase 3) is refinement only.

---

## Comparison to Previous Approach

| Aspect | Previous (MLM/Contrastive) | Fundamento-Centered |
|--------|---------------------------|---------------------|
| Initialization | Random | PV definition relationships |
| Primary signal | Corpus statistics | Definitional semantics |
| Grammar handling | Learned (wasteful) | Deterministic (0 params) |
| Authority weighting | None | Fundamento → PV → corpus |
| Affix learning | Implicit | Explicit transformation |
| Evaluation | Corpus metrics | Semantic correctness |
| Foreign language | Cross-lingual borrowing | Pure Esperanto only |

---

## Related Documentation

- [[Fundamento-de-Esperanto]] - The canonical source document
- [[Authoritative-Esperanto-Texts]] - All training sources ranked
- [[Embedding-Training-Strategies]] - Comparison of approaches
- [[Compositional-Embeddings]] - Architecture details
- [[Grammatical-Features-Semantic-Audit]] - Which grammar has semantics
- [[Root-Embedding-Training-Lessons-Learned]] - Training lessons from v2
- Issue #106 - AST Enrichment Pipeline (staged model training)
- Issue #107 - AST Thought Visualizer (interpretability demo)

---

## GitHub Issues

This plan supersedes the previous training approach.

**Epic**: #65 - Fundamento-Centered Training

**Phase Issues**:
- Phase 0: #66 (UV parsing), #67 (Ekzercaro parsing)
- Phase 1: #73 (PV definitions)
- Phase 2: #69 (Affix training)
- Phase 3: #70 (Corpus refinement)
- Phase 4: #71 (Sentence encoding)
- Phase 5: #72 (Evaluation)

**Closed**: #68 (Cross-lingual initialization - rejected)

**Supersedes**: #57, #58, #59, #60, #61, #62, #63, #64

---

*Last updated: December 2024*
