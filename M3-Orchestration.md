# M3: Orchestration and Integration

**Status**: ❌ Research phase
**Parameters**: 0 learned (orchestration logic only)

---

## Overview

M3 is the **integration layer** that coordinates all models (M0, Stage 1, M1, M2) for end-to-end tasks.

**Key Components**:
- Multi-model coordination
- Kuzu graph database integration (5.2GB)
- AST-first retrieval pipeline
- Hybrid deterministic + semantic retrieval

---

## Current Infrastructure

### ✅ Kuzu Graph Database

**Status**: ACTIVE (5.2GB index)

**Features**:
- O(1) root lookups (hash-based)
- Native graph traversal for synonyms/hypernyms
- Sentence adjacency for context retrieval
- AST-aware pattern matching

**Files**:
- `klareco/rag/kuzu_inverted_index.py` - Kuzu-backed retrieval
- `klareco/rag/ast_aware_retriever.py` - AST-first retrieval
- `data/indexes/kuzu_index/` - Graph database

### ❌ Multi-Model Orchestrator (TODO)

**Needed**:
- Coordinate M0 → Stage 1 → M1 → M2 pipeline
- Combine deterministic + learned signals
- Explainable decision trails

**Issue**: #449

---

## Epic

**Issue #453**: Multi-Model Semantic Architecture

Tracks overall M3 integration work.

---

## See Also

- **[[Current-Architecture]]** - Where M3 fits
- **[[Two-Stage-Retrieval-Architecture]]** - Current retrieval
- **[[RAG-System-Overview]]** - Retrieval-augmented generation
- Issue #449 - Multi-model orchestration
- Issue #453 - Epic
