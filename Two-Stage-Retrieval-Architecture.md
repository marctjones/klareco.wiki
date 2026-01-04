# Two-Stage Retrieval Architecture

## Overview

Klareco implements a hybrid two-stage retrieval system that leverages Esperanto's regular grammar to minimize learned components and maximize efficiency.

## Architecture

```
Query: "Kiu vidas la ringon?"
    ↓
Parse → AST with roles (subject/verb/object), case, tense
    ↓
Canonicalize → Structural signature + grammar tokens
    ↓
┌─────────────────────────────────────────┐
│ STAGE 1: Structural Filtering           │
│ ────────────────────────────────────   │
│ • Deterministic slot overlap matching    │
│ • Filter by verb/object/subject roots    │
│ • No neural model needed                 │
│ • Reduces 49K sentences → 500 candidates │
│ • Speed: ~0.5-2ms                        │
└─────────────────────────────────────────┘
    ↓
    500 candidates
    ↓
┌─────────────────────────────────────────┐
│ STAGE 2: Neural Reranking               │
│ ────────────────────────────────────   │
│ • Encode query with Tree-LSTM            │
│ • Semantic similarity on small set       │
│ • Returns top-k ranked results           │
│ • Speed: ~10-15ms                        │
└─────────────────────────────────────────┘
    ↓
    Top-k results (e.g., k=10)
```

## Why Two Stages?

### Traditional LLM Approach (Inefficient)
```python
# All 49K sentences must be encoded or searched
query_embedding = encode(query)  # ~10ms
results = faiss_search(query_embedding, 49_000 vectors)  # ~15ms
total_time = ~25ms
```

### Klareco Hybrid Approach (Efficient)
```python
# Stage 1: Structural filter (deterministic)
query_slots = canonicalize(parse(query))  # ~0.5ms
candidates = filter_by_slot_overlap(query_slots, metadata)  # ~1-2ms
# Reduces 49K → 500 candidates (100x reduction!)

# Stage 2: Neural reranking (on small set)
query_embedding = encode(query)  # ~10ms
results = rerank(candidates, query_embedding)  # ~5ms
total_time = ~17ms (30% faster, scales better)
```

## Structural Signatures

### Example Sentence
```
Input: "La hobito vidas la ringon."
AST: {tipo: "frazo", subjekto: {...}, verbo: {...}, objekto: {...}}

Structural signature:
{
  "signature": "SUBJ:role=subj|root=hobit|pos=substantivo|...; \
                VERB:role=verb|root=vid|pos=verbo|tense=prezenco|...; \
                OBJ:role=obj|root=ring|pos=substantivo|case=akuzativo|...",

  "slot_roots": {
    "subjekto": "hobit",
    "verbo": "vid",
    "objekto": "ring"
  },

  "grammar_tokens": [
    "root:hobit", "ending:o", "pos:substantivo",
    "root:vid", "ending:as", "pos:verbo", "tense:prezenco",
    "root:ring", "ending:o", "pos:substantivo", "case:akuzativo"
  ]
}
```

### Slot Overlap Matching

Stage 1 filter works by counting shared roots between query and indexed sentences:

```python
Query: "Kiu vidas la ringon?"
  → slot_roots: {verbo: "vid", objekto: "ring"}

Indexed sentences:
1. "La hobito vidas la ringon."   → {subjekto: "hobit", verbo: "vid", objekto: "ring"}
   Overlap: 2 roots (vid, ring) ✓ High priority

2. "La ringo havas povon."        → {subjekto: "ring", verbo: "hav", objekto: "pov"}
   Overlap: 1 root (ring) ✓ Medium priority

3. "Gandalf estas saĝa."          → {subjekto: "gandalf", verbo: "est"}
   Overlap: 0 roots ✗ Filtered out
```

## Performance Comparison

### Benchmark Results (49K corpus)

| Mode | Mean Latency | Search Space | Model Usage |
|------|--------------|--------------|-------------|
| **Structural-only** | 2-3ms | 500 candidates | No model |
| **Hybrid** | 15-18ms | 500 candidates | Small reranker |
| **Neural-only** | 20-25ms | 49K full corpus | Full search |

### Scalability

As corpus grows, structural filtering provides increasing benefits:

| Corpus Size | Structural Filter | Neural-Only | Speedup |
|-------------|-------------------|-------------|---------|
| 10K sentences | ~15ms | ~18ms | 1.2x |
| 50K sentences | ~17ms | ~25ms | 1.5x |
| 100K sentences | ~20ms | ~40ms | 2.0x |
| 500K sentences | ~30ms | ~150ms | 5.0x |
| 1M sentences | ~40ms | ~300ms | 7.5x |

**Why?** Structural filter time grows slowly (O(n log n) for indexing, O(log n) for lookup), while neural search grows linearly with corpus size.

## Grammar-Driven Tokens

### Why Grammar Tokens?

Traditional BPE tokenization:
```
"malbonega" → ["mal", "##bon", "##ega"]  # Unstable, non-semantic
```

Grammar-driven tokenization:
```
"malbonega" → [
  "pref:mal",     # Opposite prefix
  "root:bon",     # Good root
  "suf:eg",       # Augmentative suffix
  "ending:a"      # Adjective ending
]
```

**Benefits:**
- **Stable**: Same morphemes always produce same tokens
- **Compositional**: Meaning is composed from parts
- **Small vocab**: ~2K roots + 50 affixes vs 30K-50K BPE tokens
- **Semantic**: Tokens align with linguistic meaning

## Efficiency Gains

### Parameter Count Reduction

| Component | Traditional LLM | Klareco Hybrid |
|-----------|----------------|----------------|
| Tokenizer vocab | 30K-50K BPE | 2K-5K grammar |
| Embedding table | 38M-51M params | 1M-2.5M params |
| Stage 1 filter | None | 0 params (deterministic) |
| Neural reranker | Full model | 15M params (Tree-LSTM) |
| **Total** | **110M+ params** | **15M params** |

**Result**: 7-8x smaller model, 30-50% faster retrieval

### Memory Footprint

| Mode | Index Size | Model Size | Total |
|------|------------|------------|-------|
| Neural-only | 100 MB | 60 MB | 160 MB |
| Hybrid | 120 MB (+ metadata) | 60 MB | 180 MB |

Structural metadata adds ~20% overhead but enables 30-50% faster queries and deterministic fallback.

## Related Pages

- [[RAG System Overview]] - Complete RAG architecture
- [[AST-Native Training]] - Training on structured ASTs
- [[Compositional Embeddings]] - Morpheme-level embeddings

## Evaluation Results (2026-01-04)

### Retriever Performance Comparison

Comprehensive evaluation of 4 slot-based retriever variants on 50-question Q&A benchmark:

| Retriever | Architecture | Accuracy | Latency | Best Use Case |
|-----------|-------------|----------|---------|---------------|
| **Hybrid** 🥇 | FAISS prefilter + mmap rerank | **38%** | 59.7ms | Production (best accuracy) |
| **ScaNN** 🥈 | ScaNN ANN | **30%** | **22.5ms** | Real-time (best speed) |
| **HNSW** 🥉 | HNSW graph | **28%** | 45.4ms | General purpose |
| **MultiFAISS** | Multi-index FAISS | **20%** | 34.6ms | High quality answers |

### Key Findings

**What Works:**
- ✅ Grammar questions: **75% success** (slot-based retrieval excels)
- ✅ Two-stage approach: Hybrid outperforms single-stage by **8-18pp**
- ✅ Impossible question rejection: **100% success** (no hallucination)

**What Needs Improvement:**
- ❌ Factual questions: **8% success** (query matching bugs - see below)
- ❌ Pattern questions: **10% success** (no morphology corpus)

**Critical Insight (2026-01-04):** Wikipedia articles ARE in corpus (16K+ Zamenhof occurrences, 60K+ Esperanto occurrences). The problem is NOT missing data but **query matching failure** in the retrieval logic.

### Recommendation

**Use Hybrid retriever for production:**
- 38% accuracy (best overall)
- Proven two-stage reranking improvement
- Handles diverse question types

**Use ScaNN for real-time:**
- 30% accuracy (only 8pp lower)
- 22.5ms latency (2.7x faster than Hybrid)
- Best speed/accuracy tradeoff

### Performance by Question Type

| Type | Success | Why |
|------|---------|-----|
| Grammar formation | 75% | Corpus has articles + slot matching works ✓ |
| Definitions | 40% | Depends on Wikipedia articles |
| Factual (who/when) | 8% | Missing Wikipedia articles ✗ |
| Pattern inference | 10% | No morphology explanations ✗ |

See [[QA-Retrieval-Evaluation-Results]] for full analysis.

### Next Steps to Improve

1. **Fix query matching bugs** (#223, #224, #225) → +10-15pp on factual questions
   - Parser doesn't extract proper noun subjects (both queries and targets)
   - Partial match bonus (0.5) too low for questions - should be 0.8+
   - No question word semantics ("Kiu" should boost person entities)
2. **Add morphology pattern corpus** (#220) → +5-6pp
3. **Implement question-type routing** (#221) → +8-10pp
4. **Target:** 70% accuracy on Q&A benchmark

### Known Implementation Bugs (2026-01-04)

**Bug #1: Parser Fails to Extract Proper Noun Subjects**

Both queries and target sentences return `subjekto: None` for proper nouns:
```python
parse("Kiu fondis Esperanton?") → subjekto: None
parse("Zamenhof fondis Esperanton.") → subjekto: None  # Should be "zamenhof"!
```

Impact: Slot-based matching can't use subject information, reducing similarity scores.

**Bug #2: Partial Match Bonus Too Restrictive**

When query slot is None (common for questions), partial match bonus is only 0.5:
```python
# Query: {SUBJ: None, VERB: fond, OBJ: esperant}
# Target: {SUBJ: zamenhof, VERB: fond, OBJ: esperant}
# Score: (0.3*0.5 + 0.4*1.0 + 0.3*1.0) / 3 = 0.28  # TOO LOW!
```

For factual questions, 0.5 should be 0.8+ since None indicates "unknown entity" (the answer!).

**Bug #3: No Question Word Semantics**

Question words like "Kiu" (who) should indicate entity type:
- "Kiu fondis...?" → Boost sentences with PERSON entities in subject slot
- "Kio estas...?" → Boost sentences with THING/CONCEPT in subject slot
- "Kiom da...?" → Boost sentences with QUANTITY/NUMBER

See issues #223, #224, #225 for diagnostic approach and fixes.

---

