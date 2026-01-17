# Current Architecture (2026-01-17)

**Last updated**: 2026-01-17
**Status**: M0/Stage 1 complete, M1 in progress, M2/M3 TODO

---

## Overview

Klareco builds **small, specialized semantic models** (5-50M params each) that work together on top of a deterministic AST foundation. This approach maximizes explainability and efficiency by keeping grammar 100% deterministic and focusing learned parameters on semantic understanding.

**Philosophy**: Use AST structure + specialized models + RAG, NOT a monolithic LLM.

**Total learned parameters**: ~60-70M (vs 1B+ for typical LLMs)

---

## Architecture Diagram

```
INPUT: "Kiu manĝas viandon?"
    ↓
┌─────────────────────────────────────────────┐
│  M0: Deterministic Layer (0 params)         │
│  - Parser (16 Esperanto grammar rules)      │
│  - AST generation                           │
│  - Morpheme decomposition                   │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  Stage 1: Root Embeddings (~320K params)    │
│  - 64D embeddings for content words only    │
│  - Function words excluded (deterministic)  │
│  - Trained on 4.2M sentence corpus          │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  M1: Selectional Preference (10M params)    │
│  - Subject-verb-object compatibility        │
│  - Rejects implausible triples              │
│  - Example: "ideo manĝas viandon" = invalid │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  M2: Taxonomic + Discourse (40-50M params)  │
│  - Taxonomic: IS-A relationships (10M)      │
│  - Discourse: Passage coherence (30-50M)    │
│  - Used for retrieval reranking             │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  M3: Orchestration & Integration            │
│  - Multi-model coordination                 │
│  - RAG with Kuzu graph database             │
│  - AST-first retrieval                      │
└─────────────────────────────────────────────┘
    ↓
OUTPUT: "Homo manĝas viandon" + explanation
```

---

## M0: Deterministic Parser Layer

**Status**: ✅ Production-ready
**Parameters**: 0 (100% deterministic)

### Components

- **Parser**: 16 hand-coded Esperanto grammar rules
- **AST structure**: Explicit roles (subjekto, verbo, objekto, aliaj)
- **Morpheme decomposition**: radiko, prefikso, sufiksoj, vortspeco
- **Parse rate**: 91.8% on 4.2M sentence corpus
- **Deparser**: AST → text reconstruction (deterministic)

### Key Files

- `klareco/parser.py` - Core parser implementation
- `klareco/deparser.py` - AST to text
- `klareco/ast_to_graph.py` - AST to PyG graph conversion

**See**: [[M0-Parser-and-AST]] for detailed documentation

---

## Stage 1: Root Embeddings

**Status**: ✅ Trained, needs retrain (Issue #479)
**Parameters**: ~320K

### Architecture

- Root embeddings: 64D (10,819 roots currently, 18,928 target)
- Function words excluded (handled deterministically by M0)
- Compositional: Generalizes to unseen word combinations

### Current Issues

- **#479**: Vocabulary corruption - retrain with Tier 5 only (CRITICAL)
- Need clean vocabulary (18,928 roots from Tier 2-5)

### Key Files

- `klareco/embeddings/compositional.py` - Compositional embedding model
- `models/root_embeddings/best_model.pt` - Trained model (needs retrain)
- `scripts/train_roots.sh` - Training script
- `data/vocabularies/clean_roots_tier2-5.json` - Expanded vocabulary

**See**: [[Stage-1-Root-Embeddings]] and [[Compositional-Embeddings]] for details

---

## M1: Selectional Preference Model

**Status**: 🚧 In progress
**Parameters**: ~10M

### Architecture

- Subject-verb-object compatibility scoring
- Trained on hard negatives (selectional violations)
- Accuracy: 80.2% overall, 83% plausible detection

### Current Issues

- **#475**: Object selectional preference not working (ACTIVE)
- **#479**: Blocked by Stage 1 vocabulary corruption
- Need selectional-aware hard negative generation

### Key Files

- `scripts/train_m1_selectional.py` - Training script
- `scripts/prepare_m1_training_data_hard_negatives.py` - Data generation
- `data/training/m1_selectional_hard_only/` - Training data (17K examples)
- `tests/test_m1_model_quality.py` - Quality tests

**See**: [[M1-Selectional-Preference]] for detailed documentation

**Related Issues**: #442, #475, #476, #477, #478

---

## M2: Taxonomic + Discourse Models

**Status**: ❌ TODO
**Parameters**: 40-50M total

### M2.1: Taxonomic Model (10M params) - Issue #443

- Pure IS-A relationships (hundo IS-A besto)
- Training: ReVo hypernyms + Fundamento
- Remove co-occurrence data (use pure taxonomy)
- Used for: Query expansion, semantic clustering

### M2.2: Discourse Coherence Model (30-50M params) - Issue #444

- Sentence-level coherence scoring for passage ranking
- Training: Adjacent sentences = coherent, random = incoherent
- Critical for retrieval reranking
- Status: Needs document structure verification

**See**: [[M2-Taxonomic-and-Discourse]] for design (TODO)

---

## M3: Orchestration & Integration

**Status**: ❌ Research phase
**Parameters**: 0 learned (orchestration logic only)

### Components

- Multi-model coordination (Issue #449)
- Kuzu graph database for retrieval (ACTIVE - 5.2GB index)
- AST-first retrieval pipeline
- Hybrid retrieval (deterministic + semantic)

### Current Infrastructure

- ✅ Kuzu inverted index (`klareco/rag/kuzu_inverted_index.py`)
- ✅ AST-aware retriever (`klareco/rag/ast_aware_retriever.py`)
- ❌ Multi-model orchestrator (TODO)
- ❌ Integrated pipeline (TODO)

### Key Files

- `klareco/rag/kuzu_inverted_index.py` - Kuzu-backed retrieval
- `klareco/rag/ast_aware_retriever.py` - AST-first retrieval
- `data/indexes/kuzu_index/` - Graph database (5.2 GB)

**See**: [[M3-Orchestration]] for design (TODO)

**Related Issues**: #449, #453 (Epic)

---

## Core Principles

### 1. Decomposable Contributions

**Explainability doesn't require zero learned parameters—it requires decomposable contributions.**

Every prediction can be traced to its sources:
- What came from deterministic rules? (grammar, morphology)
- What came from learned models? (semantic similarity, selectional preference)
- What evidence was retrieved? (citation trails)

A prediction might be "77% deterministic rule (mal- means opposite), 23% learned adjustment (context: moral judgment)."

**See**: [[Decomposable-Contributions:-The-Attribution-Principle]]

### 2. Function Word Exclusion

**Function words** (kaj, de, en, la, mi) are grammatical, not semantic:
- Handled by deterministic AST layer (M0), NOT learned embeddings
- Including them causes embedding collapse (all words become similar)
- Only **content words** (hundo, tablo, legi, bela) get learned embeddings

This is a core architectural decision, not a workaround.

**See**: [[Function-Word-Exclusion-Principle]]

### 3. AST-First Pipeline

Everything operates on structured Abstract Syntax Trees, not raw text:

```
Text → Parser (rules) → AST → Semantic Models → AST → Deparser → Text
       └─ deterministic     └─ learned          └─ deterministic
```

**See**: [[AST-Enrichment-Pipeline]] and [[AST-as-Thoughts-Architecture]]

---

## Development Status (2026-01-17)

### Priority Order

1. **CRITICAL**: Fix Stage 1 vocabulary (#479) - Blocks M1
2. **HIGH**: Fix M1 selectional preference (#475) - Core model
3. **NEXT**: Build M2 models (#443, #444) - Complete semantic portfolio
4. **THEN**: M3 orchestration (#449) - Bring it all together

### Success Metrics

**Stage 1 (Root Embeddings)**:
- ✅ Vocabulary coverage: 18,928 roots (Tier 2-5)
- ✅ Fundamento coverage: 100%
- ✅ No embedding collapse: mean_sim < 0.5
- ✅ ReVo correlation: >0.75
- ⚠️ Status: NEEDS RETRAIN (#479)

**M1 (Selectional Preference)**:
- ✅ Overall accuracy: >80%
- ✅ Plausible detection: >85%
- ✅ Implausible detection: >70%
- ⚠️ Object selectional: FAILING (#475)

**M2 (Taxonomic + Discourse)**:
- ❌ Taxonomic: >90% coherent clusters (TODO)
- ❌ Discourse: >70% adjacent vs random distinction (TODO)

**M3 (Integration)**:
- ❌ End-to-end Q&A: >50% partial match (TODO)
- ❌ Multi-model coordination working (TODO)

---

## Data Assets

### Core Corpus (35 GB)

- **4.2M parsed sentences** with ASTs
- Wikipedia: 4.2M sentences (95% parse quality ≥0.7)
- Books: 108 Gutenberg texts
- Enhanced with metadata, parse statistics
- Location: `data/enhanced_corpus/corpus_with_metadata.jsonl`

### Kuzu Graph Database (5.2 GB)

- AST-first retrieval infrastructure
- O(1) root lookups, graph traversal for synonyms
- Sentence adjacency for context retrieval
- Location: `data/indexes/kuzu_index/`
- Status: Active, core retrieval system

**See**: Repository `DATA_ORGANIZATION.md` for complete data documentation

---

## Architecture Decisions

**Why Multi-Model vs Monolithic?**
- **Modularity**: Each model is independent, trainable, testable
- **Explainability**: Know which model contributed to decision
- **Efficiency**: 60-70M params total vs 1B+ for LLMs
- **Updatable**: Replace/upgrade individual models
- **Esperanto-optimized**: Leverage explicit grammar

**Why Kuzu Database?**
- O(1) root lookups (hash-based)
- Native graph traversal for semantic relations
- Memory-efficient (vs loading full corpus)
- Speed: Fast structural pattern matching

**Why AST-First?**
- Grammar is free (deterministic)
- Learned models focus on semantics only
- Explainable intermediate representation
- Compositionality built in

---

## See Also

### Core Documentation
- **[[Neuro-Symbolic-Architecture]]** - Overall architectural approach
- **[[Why-AST-Changes-Everything]]** - Paradigm explanation
- **[[Decomposable-Contributions:-The-Attribution-Principle]]** - Core thesis
- **[[Function-Word-Exclusion-Principle]]** - Key principle

### Component Details
- **[[M0-Parser-and-AST]]** - M0 layer (TODO)
- **[[Stage-1-Root-Embeddings]]** - Stage 1 embeddings (TODO)
- **[[M1-Selectional-Preference]]** - M1 model (TODO)
- **[[M2-Taxonomic-and-Discourse]]** - M2 models (TODO)
- **[[M3-Orchestration]]** - M3 integration (TODO)

### Implementation
- **[[AST-Enrichment-Pipeline]]** - Pipeline stages
- **[[AST-as-Thoughts-Architecture]]** - Reasoning approach
- **[[Compositional-Embeddings]]** - Embedding theory
- **[[AST-Native-Training]]** - Training methodology

### Reference
- **[[Testing-Strategy]]** - Four-tier testing
- **[[Klareco-vs-Traditional-LLMs]]** - Comparison
- Repository `CURRENT_PLAN.md` - Detailed current plan
- Repository `VISION.md` - Long-term vision

---

## Historical Notes

This architecture evolved from earlier explorations documented in the wiki's Historical Archive section. The current multi-model approach (M0/Stage1/M1/M2/M3) was solidified in January 2026 after extensive experimentation with various training strategies and architectural patterns.

**See**: Historical Archive section for evolution of thinking.
