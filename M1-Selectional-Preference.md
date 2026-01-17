# M1: Selectional Preference Model

**Status**: 🚧 In progress
**Parameters**: ~10M
**Accuracy**: 80.2% overall, 83% plausible detection

---

## Overview

M1 is a neural model that learns **subject-verb-object compatibility** - which combinations of subjects, verbs, and objects are semantically plausible.

**Example**:
- ✅ "homo manĝas viandon" (person eats meat) = PLAUSIBLE
- ❌ "ideo manĝas viandon" (idea eats meat) = IMPLAUSIBLE

---

## Architecture

```
Input: AST from M0 + Root embeddings from Stage 1
    ↓
Extract (subject, verb, object) triples
    ↓
M1 Neural Network (~10M params):
  - Subject embedding (64D)
  - Verb embedding (64D)
  - Object embedding (64D)
  → MLP → Plausibility score [0,1]
    ↓
Output: Plausibility judgment + explanation
```

---

## Current Issues

### Issue #475: Object Selectional Preference Not Working (HIGH)

**Problem**: Model fails to reject implausible objects.

**Example Failures**:
- "homo manĝas ideo" (person eats idea) = incorrectly accepted
- "hundo legas libro" (dog reads book) = incorrectly accepted

**Blocked by**: Issue #479 (Stage 1 vocabulary corruption)

---

## Training Data

**Location**: `data/training/m1_selectional_hard_only/` (17K examples)

**Format**:
- Positive examples: Real (subject, verb, object) from corpus
- Hard negatives: Selectional violations (generated)

**Generation**: `scripts/prepare_m1_training_data_hard_negatives.py`

---

## Success Metrics

- Overall accuracy: >80% ✅
- Plausible detection: >85% ✅
- Implausible detection: >70% ⚠️
- Object selectional: FAILING ❌

---

## Key Files

- `scripts/train_m1_selectional.py` - Training script
- `scripts/prepare_m1_training_data_hard_negatives.py` - Data generation
- `models/m1_selectional_v2/best_model.pt` - Current model
- `tests/test_m1_model_quality.py` - Quality tests

---

## See Also

- **[[Current-Architecture]]** - Where M1 fits
- Issue #475 - Object selectional bugs (HIGH PRIORITY)
- Issue #479 - Blocks M1 (CRITICAL)
- **[[M1-Selectional-Preference-Bug---Complete-Investigation]]** - Debugging
