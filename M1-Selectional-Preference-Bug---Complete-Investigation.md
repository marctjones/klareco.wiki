# M1 Selectional Preference Bug - Complete Investigation

# M1 Selectional Preference Bug - Complete Investigation

## Summary

Investigation of M1 selectional preference model failure revealed **two critical bugs**:

1. **M1 Training Data Bug**: Hard negatives used distributional similarity instead of true selectional violations ✅ FIXED
2. **Stage 1 Vocabulary Bug**: Root embeddings corrupted with English/numbers, missing key Esperanto roots ❌ NEEDS RETRAIN

## Bug 1: M1 Training Data (FIXED)

### Problem
M1 model assigned identical scores regardless of object plausibility:
```
(hund, manĝ, viand) = 0.937  ✓ dog eats meat
(hund, manĝ, ideo) = 0.937   ✗ dog eats idea (should be ~0.1!)
```

### Root Cause
Training data used Stage 1 distributional similarity for hard negatives:
```python
# OLD (broken):
similar = find_similar_words(obj, embeddings, k=20)
corrupted_obj = random.choice(similar)  # "viand" → "ideo" (similar context)
```

Stage 1 learns **distributional similarity** (words in similar contexts), NOT selectional compatibility. Model correctly learned what the data taught it.

### Solution
Created selectional-aware training data using semantic category violations:

**Resources created:**
- `data/vocabularies/semantic_categories.json` - 8 categories, 319 roots
- `data/vocabularies/selectional_constraints.json` - 40 verbs with requirements
- `scripts/prepare_m1_training_data_selectional.py` - New data generator
- `scripts/m1_generate_selectional_data.sh` - Shell wrapper
- `scripts/m1_train_selectional.sh` - Training wrapper
- `scripts/m1_validate_selectional.sh` - Validation script
- `docs/M1_SELECTIONAL_RETRAINING.md` - Complete retraining guide

**Training results:**
- Generated 4,764 examples (2,382 positive, 2,382 negative)
- Hard negative rate: 8.1% (194 hard, 2,188 easy)
- Model trained: 16 epochs, 86.2% test accuracy
- Status: ✅ COMPLETE but validation failed

## Bug 2: Stage 1 Vocabulary Corruption (BLOCKING)

### Problem
M1 validation failed with all scores ~0.0:
```
(hund, manĝ, viand): 0.025  # Should be >0.7
(homo, leg, libro): 0.000   # Should be >0.7
(hund, manĝ, ideo): 0.000   # Should be <0.3
```

### Root Cause
Stage 1 vocabulary corrupted with 18,928 entries of garbage:

**Vocabulary content:**
- First 50: "0", "00", "000", "01", "8th", "9", "abandoned", "abbey"
- Missing: homo, kato, libro, tablo, viand, ideo
- Present: hund, viand, manĝ, leg, pens, aŭd (6/13 test roots)

**Training data contamination:**
Tier 2 (Fundamento source files) contains:
```
Text: --HACHETTE et Cie, PARIS...
Roots: ['HACHETTE', 'par', 'et', 'ci']

Text: JARLIBRO ESPERANTISTA : 1905...
Roots: ['jarlibr', 'esperant', '1905']
```

Tier 5 (books) is clean:
```
Text: Dio estas mia paŝtisto...
Roots: ['di', 'mi', 'est', 'mank', 'paŝt']
```

**Impact chain:**
1. M1Inference uses Stage 1 to encode roots
2. Test roots not in Stage 1 vocabulary
3. M1Inference uses zero vectors for unknown roots
4. Result: All scores collapse to ~0.0

### Solution
**File**: `scripts/train_roots.sh` line 186

```python
# BEFORE (broken):
if tier < 2 or tier > 5:

# AFTER (fixed):
if tier != 5:  # Only Tier 5 (books)
```

**Action required:**
```bash
./scripts/train_roots.sh --fresh --tier 5
```

**Expected outcome:**
- Vocabulary: 10,000-15,000 clean Esperanto roots
- All test roots present
- M1 validation passes

## Investigation Timeline

1. **Initial report**: M1 assigns identical scores (0.937) to different objects
2. **Detailed analysis**: verb_obj_scorer provides no signal (diff only 0.017)
3. **Root cause #1**: Training data uses distributional similarity for hard negatives
4. **Solution #1**: Created selectional-aware training data and retrained
5. **Validation failure**: All scores ~0.0 instead of expected discrimination
6. **Investigation**: Checked class imbalance (data was balanced 50/50)
7. **Root cause #2**: Stage 1 vocabulary missing test roots
8. **Discovery**: Stage 1 vocabulary corrupted with English/numbers
9. **Analysis**: Tier 2 source files contaminate training data
10. **Solution #2**: Use Tier 5 only for Stage 1 retraining

## Related Issues & Tasks

- **Issue #475**: Improve M1 object selectional preference learning (ORIGINAL BUG)
- **Task #479**: Fix Stage 1 vocabulary corruption (BLOCKING FIX)
- **Note #478**: Stage 1 Vocabulary Corruption - Root Cause Analysis

## Documentation

- `docs/M1_SELECTIONAL_RETRAINING.md` - M1 retraining pipeline (Bug #1 fix)
- `docs/STAGE1_RETRAIN_NEEDED.md` - Stage 1 vocabulary issue (Bug #2 fix)

## Key Insights

1. **Distributional similarity ≠ Selectional compatibility**: Stage 1 embeddings learn co-occurrence, not semantic requirements
2. **Data quality matters more than model architecture**: M1 architecture was correct, data was wrong
3. **Tier 2 source files are polluted**: Only Tier 5 (books) should be used for clean training
4. **Vocabulary coverage is critical**: M1 fails silently when roots are missing (zero vectors)
5. **Hard negative rate was misleading**: 8.1% may be sufficient if the 194 hard negatives target the right verbs

## Next Steps

1. ✅ DONE: Create selectional-aware M1 training data
2. ✅ DONE: Train M1 with new data
3. ❌ TODO: Update `train_roots.sh` to use Tier 5 only
4. ❌ TODO: Retrain Stage 1 with clean vocabulary (~30-45 min)
5. ❌ TODO: Verify vocabulary contains all test roots
6. ❌ TODO: Revalidate M1 with selectional discrimination tests
7. ❌ TODO: Close issue #475 when validation passes
