# Current Architecture (v2.1.0 - 2026-02-13)

**Last updated**: 2026-02-13 (v2.1.0 - Semantic Enrichment Release)
**Status**: ✅ **Working RAG system + Semantic enrichment operational!**

---

## Overview

**Milestone Achieved**: Klareco has a **working question-answering system** with **~5.5M learned parameters** on a 5.3M sentence corpus!

This proves the core thesis: **Small learned models work when built on deterministic linguistic structure.**

**Philosophy**: Deterministic grammar + Compositional embeddings + Semantic enrichment + Neural reranking = Explainable Q&A

**Total learned parameters**: ~5.5M (vs 1B+ for typical LLMs)
- Compositional embeddings: 320K params
- Neural reranker: 180K params
- Entity classifier (Tier 3 semantic enrichment): ~5M params

---

## Working RAG System Architecture (v2.0.0)

```
INPUT: "Kiu fondis Esperanton?"
    ↓
┌─────────────────────────────────────────────┐
│  M0: Deterministic Parser (0 params)        │
│  - 16 Esperanto grammar rules               │
│  - AST generation with explicit roles       │
│  - Morpheme decomposition (91.8% success)   │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  Question Understanding (deterministic)      │
│  - Question type: who/what/when/where/why   │
│  - Entity detection: Esperanton (language)  │
│  - Expected answer type: person             │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  Semantic Enrichment (NEW - hybrid)         │
│  - Tier 1: 100% deterministic (Aristotle)  │
│  - Tier 2: 70% deterministic (correlatives) │
│  - Tier 3: GNN classifier (5M params)       │
│  - 286 fine-grained semantic types          │
│  - Function word exclusion principle        │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  AST-Aware Retrieval (Kuzu Graph)           │
│  - 5.3M sentence corpus indexed             │
│  - Root-based search with synonyms          │
│  - Structural pattern matching              │
│  - Returns top 50 candidates                │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  Entity-Aware Boosting (deterministic)      │
│  - Boost docs with expected entity type     │
│  - Boost docs mentioning query entities     │
│  - Quality filtering (length, complexity)   │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  Neural Reranker (180K params, learned)     │
│  - Frozen CompositionalEmbedding (320K)     │
│  - Trainable MLP scorer (180K)              │
│  - Learned relevance scoring                │
└─────────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────────┐
│  Answer Extraction (AST-based)              │
│  - Multi-document extraction                │
│  - Semantic verb matching                   │
│  - Multi-candidate ranking                  │
└─────────────────────────────────────────────┘
    ↓
OUTPUT: "Ludoviko Lazaro Zamenhof fondis Esperanton"
        + Supporting documents + Confidence scores
```

**Try it**: `./scripts/demo_full_rag.sh "Kiu fondis Esperanton?"`

---

## What's Working (v2.0.0)

### ✅ Operational Components

1. **Full RAG Pipeline**: Query → Retrieval → Reranking → Answer
2. **AST-Aware Retrieval**: Structural pattern matching on 5.3M sentences
3. **Neural Reranker**: 180K param learned relevance scoring
4. **Entity Detection**: Question classification, entity recognition
5. **Answer Extraction**: AST-based extraction from top documents

### ✅ Demonstrated Capabilities

**Question: "Kiu fondis Esperanton?"**
- ✅ Correctly identifies Zamenhof as creator
- ✅ Returns relevant documents about Esperanto's founding
- ✅ Entity-aware boost (2.5x for person entities)

**Question: "Kio estas Esperanto?"**
- ✅ Finds definition and description documents
- ✅ Ranks comprehensive explanations highly

**Question: "Kie naskiĝis Zamenhof?"**
- ✅ Locates birthplace (Białystok, Poland)
- ✅ Returns documents with location information
- ✅ Entity-aware boost (3.75x for place + person)

### 📊 System Metrics

- **Corpus Size**: 5.3M sentences (5.2M Wikipedia + 0.1M books)
- **Index Size**: 3GB Kuzu graph database
- **Learned Parameters**: 500K total (320K embeddings + 180K reranker)
- **Parse Rate**: 91.8% on original 4.2M sentence corpus
- **Retrieval Speed**: ~100-200ms per query
- **Reranking**: 50 candidates → top 5 in ~50ms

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

## Compositional Embeddings (v2.0.0)

**Status**: ✅ **Working in production** (frozen for reranking)
**Parameters**: ~320K

### Architecture

- **Root embeddings**: 64D per root (learned)
- **Affix embeddings**: 8D per prefix/suffix (learned)
- **Ending features**: 8D grammatical features (deterministic)
- **Function words excluded**: Handled deterministically by M0
- **Compositional**: Generalizes to unseen word combinations (e.g., "re-hund-ej-o")
- **Total output**: 128D per word

### Status in v2.0.0

- ✅ **Frozen for reranker**: Embeddings are frozen (not updated during reranker training)
- ✅ **Working**: Successfully used in production RAG system
- ✅ **Generalizes**: Handles unseen word compositions correctly
- 🔮 **Future**: Could be retrained on larger vocabulary if needed

### Key Files

- `klareco/embeddings/compositional.py` - Compositional embedding model
- `models/root_embeddings_tier0/best_model.pt` - Production model
- `scripts/train_roots.sh` - Training script (for future retraining)

**See**: [[Stage-1-Root-Embeddings]] and [[Compositional-Embeddings]] for details

---

## Neural Reranker (v2.0.0)

**Status**: ✅ **Working in production**
**Parameters**: 180K (trainable) + 320K (frozen embeddings)

### Architecture

- **Frozen CompositionalEmbedding**: 320K params (not updated)
- **Trainable MLP Scorer**: 180K params (learned relevance)
- **Input**: Query + Document ASTs → Embeddings
- **Output**: Relevance score (0-1)

### Training

- **Dataset**: Generated from retrieval results with hard negatives
- **Loss**: Binary cross-entropy (relevant vs irrelevant)
- **Optimization**: Adam optimizer, early stopping
- **Validation**: Hold-out set with query diversity

### Performance

- ✅ Reranks top 50 candidates in ~50ms
- ✅ Improves relevance ranking vs structural retrieval alone
- ✅ Generalizes to unseen queries
- 🎯 Next: Quantitative evaluation on test set

### Key Files

- `klareco/models/reranker.py` - ASTReranker model
- `models/reranker/best_model.pt` - Production model
- `scripts/train_reranker.py` - Training script
- `scripts/generate_reranker_training_data_streaming.py` - Data generation

**See**: [[Reranker-Model]] for detailed documentation

---

## RAG Retrieval System (v2.0.0)

**Status**: ✅ **Fully operational**
**Parameters**: 0 learned (deterministic logic + Kuzu graph)

### Components

- **Kuzu Graph Database**: 3GB index with 5.3M sentences
- **AST-Aware Retriever**: Structural pattern matching
- **Entity Detection**: Question classification, entity recognition
- **Entity Boosting**: Type-aware relevance multipliers (2.5x-3.75x)
- **Quality Filtering**: Document length, complexity, punctuation checks

### Query Pipeline

1. **Parse query** → AST with grammatical structure
2. **Classify question** → who/what/when/where/why/how
3. **Detect entities** → Named entities and their types
4. **Retrieve candidates** → 50 documents from Kuzu graph
5. **Entity boost** → Multiply scores for relevant entity types
6. **Quality filter** → Penalize low-quality documents
7. **Rerank** → Neural reranker sorts by learned relevance
8. **Extract answer** → AST-based extraction from top docs

### Key Files

- `klareco/rag/ast_aware_retriever.py` - Main retrieval logic
- `klareco/rag/kuzu_inverted_index.py` - Kuzu graph interface
- `klareco/rag/answer_extractor.py` - Answer extraction
- `klareco/utils/ast_utils.py` - AST utilities
- `data/indexes/kuzu_index/` - Graph database (3GB)

**See**: [[RAG-System-Overview]] and [[AST-Aware-Retriever-Design]] for details

---

## Future Enhancements (Post-v2.0.0)

### 🔮 Query Expansion (M1 Selectional)

**Status**: Optional future enhancement
**Parameters**: ~10M (if implemented)

- Semantic query expansion using selectional preferences
- Could filter nonsense from synonym expansion
- Currently **not needed** - retrieval quality is good
- May investigate if precision issues arise

### 🔮 Multi-hop Reasoning

**Status**: Research phase

- Complex questions requiring multiple retrieval steps
- Example: "Kie loĝis la kreinto de Esperanto?" (chain: creator → Zamenhof → birthplace)
- Requires: Query decomposition, intermediate reasoning
- Estimated: 20-30M additional params if neural approach

### 🔮 Conversational Context

**Status**: Future work

- Multi-turn Q&A with conversation history
- Context management and pronoun resolution
- Follow-up question understanding
- Estimated: 10-20M params for context encoder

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

## Development Status (v2.0.0 - 2026-01-28)

### ✅ Accomplished (v2.0.0)

1. **Working RAG System**: Full Q&A pipeline operational
2. **Neural Reranking**: 180K param learned relevance working
3. **Entity-Aware Retrieval**: Question classification + entity detection working
4. **500K Total Parameters**: Proves small models work with deterministic foundation
5. **Thesis Validated**: Deterministic grammar enables efficient learned models

### 🎯 Current Priorities

1. **Improve Answer Extraction**: Multi-document reasoning, better extraction quality
2. **Quantitative Evaluation**: Benchmark on test set, measure accuracy
3. **Query Expansion**: Investigate if needed for complex queries
4. **Multi-hop Reasoning**: Chain retrieval steps for complex questions
5. **Conversational Context**: Multi-turn Q&A with history

### 📊 Success Metrics (v2.0.0)

**RAG System**:
- ✅ Working Q&A on 5.3M sentence corpus
- ✅ Correct answers for test questions (Zamenhof, Esperanto, Białystok)
- ✅ Entity-aware boosting operational (2.5x-3.75x)
- ✅ Neural reranking improves over structural retrieval
- 🎯 Next: Quantitative evaluation on test set

**Compositional Embeddings**:
- ✅ 320K params covers vocabulary adequately
- ✅ Frozen for reranking (stable)
- ✅ Generalizes to unseen word combinations
- ✅ No embedding collapse

**Neural Reranker**:
- ✅ 180K params learns relevance effectively
- ✅ Fast inference (~50ms for 50 candidates)
- ✅ Generalizes to unseen queries
- 🎯 Next: Measure precision/recall improvements

---

## Data Assets

### Core Corpus (35 GB)

- **5.3M indexed sentences** (5.2M Wikipedia + 0.1M books)
- **4.2M parsed sentences** with full ASTs
- Wikipedia: 95% parse quality ≥0.7
- Books: 108 Gutenberg Esperanto texts
- Enhanced with metadata, parse statistics
- Location: `data/enhanced_corpus/corpus_with_metadata.jsonl`

### Kuzu Graph Database (3 GB)

- **5.3M sentences** indexed for AST-first retrieval
- O(1) root lookups, graph traversal for synonyms
- Sentence adjacency for context retrieval
- Location: `data/indexes/kuzu_index/`
- Status: ✅ **Active, production retrieval system**

### Trained Models

- **Compositional Embeddings**: `models/root_embeddings_tier0/best_model.pt` (8.3MB)
- **Neural Reranker**: `models/reranker/best_model.pt` (655KB)
- **M1 Selectional** (optional): `models/m1_semantic_tier_priority/best_model.pt` (9.7MB)

**See**: Repository `DATA_ORGANIZATION.md` for complete data documentation

---

## Architecture Decisions

**Why 500K Parameters is Enough** (v2.0.0 proves this!):
- **Deterministic grammar**: Parser handles all linguistic structure (0 learned params)
- **Compositional embeddings**: 320K params covers full vocabulary via composition
- **Neural reranking**: 180K params learns relevance patterns effectively
- **Result**: Working Q&A system with 500K total learned parameters

**What Didn't Work**:
- ❌ **Function words in embeddings**: Causes embedding collapse (learned this early)
- ❌ **End-to-end neural models**: Too much capacity wasted on grammar (original motivation)
- ❌ **Large monolithic models**: Hard to debug, explain, and update
- ⚠️ **M1 for query expansion**: Not needed yet - structural retrieval works well

**Why Kuzu Graph Database?**
- ✅ O(1) root lookups (hash-based)
- ✅ Native graph traversal for synonyms
- ✅ Memory-efficient (vs loading 5.3M sentences)
- ✅ Fast: 100-200ms query times

**Why AST-First Works**:
- ✅ Grammar is free (deterministic)
- ✅ Learned models focus on semantics only
- ✅ Explainable intermediate representation
- ✅ Compositionality built in
- ✅ **Proven in production** (v2.0.0)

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
