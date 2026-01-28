# Model Development Best Practices

**Purpose**: Consolidated best practices for building, training, and validating AI models in Klareco. This page synthesizes lessons learned across all development phases into actionable guidelines.

**Audience**: Anyone building or training models in this project.

---

## Table of Contents

1. [Data Pipeline Best Practices](#data-pipeline-best-practices)
2. [Training Data Validation](#training-data-validation)
3. [Model Training Workflow](#model-training-workflow)
4. [Testing Strategy](#testing-strategy)
5. [Common Pitfalls](#common-pitfalls)
6. [Validation Checklist](#validation-checklist)

---

## Data Pipeline Best Practices

### Corpus Building

**Always validate at each stage:**

```bash
# 1. After corpus build - validate quality
python scripts/validate_corpus.py --quick  # Fast sample
python scripts/validate_corpus.py          # Full validation

# 2. Check for duplicates (10%+ duplicate rate is problematic)
# If duplicates found:
python scripts/validate_corpus.py --fix --output corpus_deduplicated.jsonl
```

**Lessons learned:**
- ✅ **Deduplicate early**: 10%+ duplicates biases training toward repeated patterns
- ✅ **Use `--fresh` flag**: Resume modes can append instead of replace, creating duplicates
- ✅ **Validate before indexing**: Rebuilding indexes from bad corpus wastes time
- ✅ **Track parse rates**: 95%+ parse rate indicates high-quality corpus
- ❌ **Don't skip validation**: "It looks fine" is not enough - run the validators

### Index Building

**Validate indexes after building:**

```bash
# Validate Kùzu index integrity
python scripts/validate_kuzu_index.py
```

**Check for:**
- ✅ Expected node counts (roots, sentences, documents)
- ✅ Edge relationships present (HAS_ROOT, IS_SYNONYM, etc.)
- ✅ Sample queries work
- ❌ Don't train with broken indexes - retrieval will fail silently

### Training Data Freshness

**Critical rule**: Training data must be newer than corpus.

```bash
# Check timestamps
ls -lt data/enhanced_corpus/corpus_with_metadata.jsonl \
       data/training/m1_semantic_full/train.jsonl \
       data/training/ekzercaro_sentences.jsonl

# If training data is older than corpus:
./scripts/regenerate_training_data.sh
```

**Why this matters:**
- Stale training data = trained on old corpus with duplicates/errors
- Models learn from corpus quality issues
- Wastes hours of GPU time on bad data

---

## Training Data Validation

### Before Training: Validate Quality

```bash
# Validate root embeddings training data
python scripts/validate_training_data.py data/training/ekzercaro_sentences.jsonl

# Validate M1 training data
python scripts/validate_training_data.py data/training/m1_semantic_tier_priority
```

**What to check:**
1. **Label distribution**: Aim for 40-60% positive examples (balanced)
2. **Vocabulary coverage**: Adequate root coverage for the task
3. **No empty/malformed entries**: All required fields present
4. **Split sizes**: Train >> Val > Test (typical: 80/10/10)
5. **No data leakage**: Test examples not in train/val

### Function Word Exclusion (Critical!)

**Always exclude function words from embedding training.**

See [[Function-Word-Exclusion-Principle]] for full details.

**Function words** (kaj, de, en, la, mi, etc.) are grammatical, not semantic:
- ❌ Including them causes **embedding collapse** (all words become similar)
- ✅ Handle them deterministically in the AST layer
- ✅ Only train embeddings on **content words**

**Defined FUNCTION_WORDS set** (~100 words):
- Conjunctions: kaj, aŭ, sed, nek
- Prepositions: al, de, en, per, por, sur
- Pronouns/correlatives: mi, vi, li, kiu, kio, kie
- Copula: est, far, hav, pov
- Particles: la, ne, tre, nur, ankaŭ

**Impact of the fix**:
| Metric | Before | After |
|--------|--------|-------|
| Cluster separation | -0.091 (collapsed) | +0.033 (good) |
| patr↔tabl similarity | 0.953 (BAD) | 0.045 (GOOD) |
| Mean embedding norm | 0.215 (collapsed) | 0.063 (diverse) |

---

## Model Training Workflow

### Pre-Training Validation

**Never start training without validating:**

```bash
# Run full pre-training validation
./scripts/validate_before_training.sh
```

This checks:
1. ✅ Corpus quality (no duplicates, good parse rate)
2. ✅ Index integrity (all relationships present)
3. ✅ Training data freshness (matches current corpus)
4. ✅ Training data quality (balanced, complete)

### Training Execution

**Run long scripts in separate terminals** (never block main session):

```bash
# In separate terminal:
./scripts/train_roots.sh --fresh
./scripts/train_m1_semantic_tier_priority.sh
```

**Monitor progress:**
```bash
tail -f logs/training/root_training_*.log
tail -f logs/training/train_m1_tier_priority_*.log
```

### Checkpoint Management

**All training scripts have:**
- ✅ Checkpoint resume (default) - continue from last save
- ✅ `--fresh` flag - start over, ignore checkpoints
- ✅ Atomic saves - write to .tmp then rename (no corruption)
- ✅ Checkpoint rotation - keeps last 2 versions

**When to use `--fresh`:**
- Corpus changed (new data, deduplication)
- Training data regenerated
- Model architecture changed
- Previous training clearly failed

**When to resume:**
- Training interrupted (crash, power loss)
- Want to train longer (more epochs)
- Adjusting hyperparameters mid-training

---

## Testing Strategy

### Four-Category Testing

See [[Testing-Strategy]] for comprehensive details.

| Category | Purpose | When | Command |
|----------|---------|------|---------|
| **Code Tests** | Verify correctness | Every commit | `pytest tests/` |
| **Data Quality** | Validate training data | Before training | `validate_training_data.py` |
| **Model Quality** | Verify thresholds | After training | `validate_m1_extensive.py` |
| **Regression** | Prevent degradation | Every commit | `pytest tests/` |

### TDD Workflow (Test-Driven Development)

**Write tests BEFORE implementation:**

```python
# 1. Write failing test
def test_por_recognized():
    ast = parse_word("por")
    assert ast["vortspeco"] == "prepozicio"

# 2. Run test (fails) → implement → run test (passes)
```

### Coverage Targets

| Module | Target Coverage |
|--------|----------------|
| Parser | 90%+ |
| Deparser | 90%+ |
| Embeddings | 90%+ |
| RAG/Retriever | 80%+ |

**Check coverage:**
```bash
pytest --cov=klareco --cov-report=html
```

---

## Common Pitfalls

### 1. Training on Stale Data

**Symptom**: Model accuracy doesn't improve despite corpus improvements.

**Cause**: Training data generated from old corpus (before deduplication, fixes).

**Fix**:
```bash
# Check timestamps
ls -lt data/enhanced_corpus/*.jsonl data/training/*/train.jsonl

# Regenerate if stale
./scripts/regenerate_training_data.sh
```

### 2. Embedding Collapse

**Symptom**: All embeddings become too similar (high mean similarity).

**Cause**: Function words dominate training signal.

**Fix**: Apply [[Function-Word-Exclusion-Principle]]

```python
FUNCTION_WORDS = {'kaj', 'de', 'en', 'la', 'mi', ...}

# Filter in training data generation
if root not in FUNCTION_WORDS:
    training_pairs.append((root1, root2))
```

### 3. Imbalanced Training Data

**Symptom**: Model always predicts majority class.

**Cause**: Training data skewed (90% positive or 90% negative).

**Fix**: Aim for 40-60% positive examples

```python
# Check distribution before training
python scripts/validate_training_data.py data/training/m1_semantic_full

# Should show: "50.3% positive, 49.7% negative"
```

### 4. Duplicate Corpus Entries

**Symptom**: Corpus file larger than expected, model overfits to repeated patterns.

**Cause**: Using `--resume` flag appended to existing file instead of replacing.

**Fix**:
```bash
# Always validate after corpus build
python scripts/validate_corpus.py

# If duplicates found (10%+):
python scripts/validate_corpus.py --fix --output corpus_deduplicated.jsonl
mv corpus_deduplicated.jsonl corpus_with_metadata.jsonl
```

### 5. Missing Index Rebuild

**Symptom**: Retrieval returns wrong results or crashes.

**Cause**: Index built from old corpus (with duplicates or errors).

**Fix**:
```bash
# After corpus rebuild, always rebuild index
rm -rf data/indexes/kuzu_index/
./scripts/index_kuzu.sh
```

### 6. Skipping Validation

**Symptom**: Training fails hours in, or model performs poorly.

**Cause**: Didn't validate data quality before starting expensive training.

**Fix**: Always run validation workflow
```bash
./scripts/validate_before_training.sh
```

---

## Validation Checklist

### Before Any Training Run

- [ ] Corpus validated (no duplicates, good parse rate)
- [ ] Index rebuilt from current corpus
- [ ] Training data regenerated (newer than corpus)
- [ ] Training data validated (balanced, complete)
- [ ] Function words excluded from embedding training
- [ ] Checkpoints cleared if starting fresh (`--fresh` flag)

### After Training Completes

- [ ] Training logs show convergence (loss decreasing)
- [ ] Validation metrics meet thresholds (see below)
- [ ] Model saves exist (best_model.pt)
- [ ] Run extensive validation script
- [ ] Compare to previous baseline

### Validation Thresholds

**Root Embeddings (Stage 1):**
- ✅ Root similarity accuracy: >85%
- ✅ Cluster separation: >0.03
- ✅ Mean similarity (negatives): <0.5
- ❌ Embedding collapse: mean_sim >0.9 (BAD)

**M1 Selectional Preference:**
- ✅ Test accuracy: >85%
- ✅ Positive examples correct: >80%
- ✅ Negative examples correct: >80%
- ✅ Tier 0 included in training: Yes

---

## Quick Reference Commands

### Validation Workflow
```bash
# 1. Validate corpus
python scripts/validate_corpus.py --quick

# 2. Validate index
python scripts/validate_kuzu_index.py

# 3. Check training data freshness + validate quality
./scripts/validate_before_training.sh
```

### Regeneration Workflow
```bash
# 1. Rebuild corpus (if needed)
./scripts/rebuild_corpus.sh --fresh

# 2. Deduplicate (if validation shows >5% duplicates)
python scripts/validate_corpus.py --fix --output corpus_clean.jsonl
mv corpus_clean.jsonl data/enhanced_corpus/corpus_with_metadata.jsonl

# 3. Rebuild index
rm -rf data/indexes/kuzu_index/
./scripts/index_kuzu.sh

# 4. Regenerate training data
./scripts/regenerate_training_data.sh

# 5. Validate before training
./scripts/validate_before_training.sh
```

### Training Workflow
```bash
# Run in separate terminals (don't block main session)

# Terminal 1: Root embeddings (~30-45 min)
./scripts/train_roots.sh --fresh
tail -f logs/training/root_training_*.log

# Terminal 2: M1 model (~45-60 min)
./scripts/train_m1_semantic_tier_priority.sh --skip-data
tail -f logs/training/train_m1_tier_priority_*.log
```

---

## Related Pages

- [[Root-Embedding-Training-Lessons-Learned]] - Detailed embedding training lessons
- [[Function-Word-Exclusion-Principle]] - Why and how to exclude function words
- [[Testing-Strategy]] - Comprehensive testing approach
- [[Data-Pipeline-and-Training]] - Pipeline architecture
- [[Fundamento-Centered-Training]] - Training philosophy

---

## Key Takeaways

1. **Validate early and often** - Don't wait until training to find data issues
2. **Function words collapse embeddings** - Always exclude them
3. **Freshness matters** - Training data must match current corpus
4. **Deduplication is critical** - 10%+ duplicates biases training
5. **Use validation scripts** - Don't trust "it looks fine"
6. **Run long scripts separately** - Keep main session responsive
7. **Test before implementation** - TDD prevents rework
8. **Monitor diversity metrics** - Not just training loss
9. **Rebuild indexes after corpus changes** - Stale indexes cause silent failures
10. **Balance your training data** - 40-60% positive examples

---

**Last Updated**: 2026-01-19
**Contributors**: Based on lessons from corpus rebuild, deduplication, and root embedding training sessions
