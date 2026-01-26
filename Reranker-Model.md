# Reranker Model

**Status**: ✅ Trained and Benchmarked
**Parameters**: ~166K (RelevanceScorer only, uses frozen 320K CompositionalEmbedding)
**Improvement Ratio**: 65.7%
**Performance Overhead**: 8.5%

---

## Overview

The Reranker is a **neural relevance scoring model** that improves retrieval quality in the RAG pipeline. It takes candidates from structural retrieval and reorders them based on learned query-document relevance patterns.

**Purpose**: Bridge the gap between deterministic structural matching (exact root overlap) and semantic relevance (meaning-based ranking).

---

## Architecture

```
Input: Query AST + Document AST (from retriever candidates)
    ↓
CompositionalEmbedding (frozen, 320K params):
  - Encode query roots → 128D vectors
  - Encode document roots → 128D vectors
    ↓
Structural Features (deterministic):
  - Shared verb (bool)
  - Shared subject (bool)
  - Root overlap count
  - Question type (7-way one-hot)
  - Definition pattern (bool)
    ↓
RelevanceScorer MLP (166,657 params):
  - Input: Concat(query_emb, doc_emb, structural_features)
  - Hidden layers: [256, 128, 64]
  - Output: Relevance score [0,1]
    ↓
Output: Combined score = 0.3 × structural + 0.7 × neural
```

**Key Design Choice**: Freeze CompositionalEmbedding to prevent overfitting. Only train the MLP scorer.

---

## Training

**Training Script**: `scripts/train_reranker.sh`

**Data Generation**: `scripts/generate_reranker_training_data_streaming.py`
- Positive pairs: Query + relevant document (from corpus)
- Hard negatives: Query + irrelevant document (same roots, different meaning)
- Total: 26,048 pairs

**Training Results** (January 26, 2026):
- **Best validation loss**: 0.3148
- **Epochs**: 8 (early stopping, patience=3)
- **Batch size**: 32
- **Optimizer**: AdamW (lr=0.001)
- **Model checkpoint**: `models/reranker/best_model.pt`

**Training Log**: `logs/training/reranker_20260126_082453.log`

---

## Benchmark Results

**Benchmark Script**: `scripts/benchmark_reranker.sh`

**Test Queries**: 8 diverse questions (what, where, who, why, when, how, boolean)

**Quality Metrics**:
- **Improvement ratio**: 65.7% (improvements vs degradations)
- **Avg improvements per query**: 2.9 results improved
- **Avg degradations per query**: 1.5 results degraded
- **Top-1 change rate**: 50% (reranker changes top result half the time)

**Performance Metrics**:
- **Retrieval time**: 11.0 seconds (structural Kuzu search)
- **Reranking time**: 1.0 seconds (neural scoring)
- **Total time**: 12.0 seconds per query
- **Overhead**: 8.5% (very efficient!)
- **Candidates reranked**: 50 per query

**Key Finding**: Reranker provides significant quality improvements with minimal performance cost.

**Benchmark Results**: `logs/benchmark_reranker_20260126.json`

---

## Usage

### Demo Script (Interactive)

```bash
./scripts/demo_reranked_rag.sh
./scripts/demo_reranked_rag.sh --query "Kio estas hundo?"
./scripts/demo_reranked_rag.sh --top-k 10
```

Shows before/after comparison with and without reranking.

### Benchmark Script

```bash
./scripts/benchmark_reranker.sh                      # Default test queries
./scripts/benchmark_reranker.sh --show-examples      # With detailed examples
./scripts/benchmark_reranker.sh --queries test.txt   # Custom queries
./scripts/benchmark_reranker.sh --output results.json # Save results
```

### Python API

```python
from klareco.models.reranker import ASTReranker
from klareco.embeddings.compositional import CompositionalEmbedding
from klareco.parser import parse

# Load models
comp_emb = CompositionalEmbedding.load('models/root_embeddings/best_model.pt')
reranker = ASTReranker.load('models/reranker/best_model.pt', comp_emb)

# Score a query-document pair
query_ast = parse("Kio estas hundo?")
doc_ast = parse("Hundo estas dombesto.")

score = reranker(query_ast, doc_ast).item()  # Returns float in [0,1]
```

---

## Integration into RAG Pipeline

**Current Status**: Standalone (not integrated into ASTAwareRetriever yet)

**Future Work** (Task #7):
- Integrate reranking into `ASTAwareRetriever.search()` as optional parameter
- Make reranking the default for production queries
- Add caching for repeated queries

**Wrapper Class**: `scripts/demo_reranked_rag.py::RerankedRetriever` provides reference implementation.

---

## Key Files

- **Model**: `klareco/models/reranker.py` - ASTReranker class
- **Training**: `scripts/train_reranker.sh` - Training wrapper
- **Training Script**: `scripts/train_reranker.py` - Python training script
- **Data Gen**: `scripts/generate_reranker_training_data_streaming.py`
- **Benchmark**: `scripts/benchmark_reranker.sh` - Evaluation wrapper
- **Demo**: `scripts/demo_reranked_rag.sh` - Interactive demo
- **Checkpoint**: `models/reranker/best_model.pt` - Trained model (Jan 26, 2026)

---

## Success Metrics

- ✅ Training converged: validation loss 0.3148
- ✅ Improves retrieval: 65.7% improvement ratio
- ✅ Low overhead: 8.5% performance cost
- ✅ Top-1 changes: 50% (actively improving rankings)
- ⚠️ Not integrated into production yet (Task #7)

---

## Technical Details

### Structural Features Extraction

The reranker extracts 12 structural features from the AST:

1. **Shared verb** (bool): Query and document have same verb root
2. **Shared subject** (bool): Query and document have same subject root
3. **Root overlap count** (int): Number of common roots
4. **Question type** (7-way one-hot): what, where, who, when, why, how, boolean
5. **Definition pattern** (bool): Document uses "estas" pattern

These features are concatenated with neural embeddings before scoring.

### Score Combination

```python
combined_score = 0.3 * structural_score + 0.7 * neural_score
```

**Rationale**: Structural score provides baseline (exact matching), neural score adds semantic understanding. Weights are tunable hyperparameters.

---

## Known Limitations

1. **Corpus coverage**: Reranker can only improve ranking within retrieved candidates. If the answer isn't in the corpus, reranking can't help.

2. **Score calibration**: Scores are relative within a candidate set, not absolute relevance measures.

3. **Question type bias**: Trained on diverse questions, but may perform better on "what" questions (most common in training data).

4. **Cold start**: No embeddings for out-of-vocabulary roots (falls back to structural features only).

---

## See Also

- **[[AST-Aware-Retriever-Design]]** - Base retrieval system
- **[[Two-Stage-Retrieval-Architecture]]** - Structural + neural pipeline
- **[[Stage-1-Root-Embeddings]]** - Frozen embedding model used by reranker
- **[[Current-Architecture]]** - Where reranker fits in overall system
- Task #7 - Integration into production (next step)
