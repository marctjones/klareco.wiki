# Stage 1: Root Embeddings

**Status**: ✅ Trained, needs retrain (Issue #479)
**Parameters**: ~320K (current: 10,819 roots × 64D)
**Target**: 18,928 roots (Tier 2-5 vocabulary)

---

## Overview

Stage 1 provides **semantic embeddings for content words** (roots only, not function words) using a compositional approach. This is the first learned layer after M0's deterministic parsing.

**Key Principle**: [[Function-Word-Exclusion-Principle]] - function words are handled by M0's AST, only content words get learned embeddings.

---

## Architecture

```
Input: AST from M0 (with morpheme decomposition)
    ↓
For each content word:
  root_embedding[radiko] → 64D vector
    ↓
Output: Semantic embeddings for content words
Total: 10,819 roots × 64D = ~320K parameters (current)
Target: 18,928 roots × 64D = ~1.2M parameters
```

**Compositional Design**: See [[Compositional-Embeddings]] for full theory.

---

## Current Issues (CRITICAL)

### Issue #479: Vocabulary Corruption

**Problem**: Current vocabulary contaminated with function words and malformed roots.

**Impact**: Blocks M1 selectional preference model training.

**Solution**: Retrain with clean Tier 2-5 vocabulary (18,928 roots).

**Status**: CRITICAL priority, blocks all downstream work.

---

## Training Approach

**Data Source**: 4.2M parsed sentences from enhanced corpus

**Training Objective**:
- Semantic similarity: Similar roots should have similar embeddings
- ReVo thesaurus alignment: Synonym/antonym relationships
- Fundamento coverage: 100% of foundational vocabulary

**Function Word Exclusion**: Enforced during training - no embeddings for kaj, de, en, la, mi, etc.

---

## Success Metrics

- Vocabulary coverage: 18,928 roots (Tier 2-5) ✅
- Fundamento coverage: 100% ✅
- No embedding collapse: mean_sim < 0.5 ✅
- ReVo correlation: >0.75 ✅
- **Status**: Needs retrain (#479) ⚠️

---

## Key Files

- `klareco/embeddings/compositional.py` - Compositional embedding model
- `models/root_embeddings/best_model.pt` - Trained model (needs retrain)
- `scripts/train_roots.sh` - Training script
- `data/vocabularies/clean_roots_tier2-5.json` - Target vocabulary

---

## See Also

- **[[Compositional-Embeddings]]** - Embedding theory
- **[[Function-Word-Exclusion-Principle]]** - Core principle
- **[[Current-Architecture]]** - Where Stage 1 fits
- Issue #479 - Vocabulary corruption (CRITICAL)
