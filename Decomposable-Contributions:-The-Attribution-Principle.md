# Decomposable Contributions: The Attribution Principle

# Decomposable Contributions: The Attribution Principle

## Core Insight

**Explainability doesn't require zero learned parameters—it requires decomposable contributions.**

You can show exactly how much came from rules vs learned adjustments.

## Why This Matters

Traditional approaches force a false dichotomy:
- **Pure rule-based**: 100% explainable but brittle, misses nuance
- **Pure learned**: Powerful but opaque, can't explain decisions

Klareco takes a third path: **layered hybrid with attribution**.

## Architecture Pattern

Every learned component is paired with a deterministic baseline:

```python
# Pattern for any hybrid component
def hybrid_prediction(input):
    # 1. Deterministic baseline (always computed)
    det_result = deterministic_rules(input)
    
    # 2. Learned refinement (trained with L1 penalty to minimize)
    learned_adjustment = learned_model(input)
    
    # 3. Combine with attribution
    final_result = det_result + learned_adjustment
    
    # 4. Decompose for explanation
    det_contribution = measure_contribution(det_result, final_result)
    learned_contribution = measure_contribution(learned_adjustment, final_result)
    
    return final_result, {
        'deterministic': det_contribution,
        'learned': learned_contribution,
        'rule_applied': explain_rule(det_result),
        'learned_reason': explain_learned(learned_adjustment, input)
    }
```

## Example: Affix Embedding

**Question**: How do you compute the embedding for "malbona" (bad)?

**Answer with attribution**:
```json
{
  "word": "malbona",
  "embedding": [0.3, -0.8, 0.1, ...],
  "attribution": {
    "root": {
      "root": "bon",
      "contribution": 0.65,
      "source": "learned (Stage 1 root embeddings)"
    },
    "prefix": {
      "prefix": "mal-",
      "deterministic_rule": "mal- means opposite (Fundamento §44)",
      "deterministic_contribution": 0.27,
      "learned_adjustment": "context: moral judgment (-0.3 on ethics dimension)",
      "learned_contribution": 0.08
    },
    "ending": {
      "ending": "-a",
      "rule": "adjective ending (Fundamento §8)",
      "contribution": 0.00,
      "source": "deterministic"
    }
  },
  "total_deterministic": 0.27,
  "total_learned": 0.73
}
```

User can see: "27% came from Fundamento rules, 73% from learned models."

## Benefits

### 1. Gradual Learning Curve
Start with pure deterministic (0% learned), add learning incrementally:
- Stage 0: Parser (0% learned)
- Stage 1A: Root embeddings (100% learned for roots, 0% for grammar)
- Stage 1B: Add learned affix transforms (hybrid: 70% det, 30% learned)
- Stage 2: M1 selectional preference (100% learned, but uses attributed Stage 1)

### 2. Empirical Thesis Validation
Measure: "How much does learning actually help?"
- If learned contributes <5%: deterministic sufficient
- If learned contributes 10-15%: hybrid sweet spot
- If learned contributes >20%: need more learned capacity

This is **testable** rather than assumed.

### 3. Debugging Visibility
When predictions fail, attribution shows where:
- High deterministic, low learned → rule might be wrong
- Low deterministic, high learned → model needs more training
- Both low → input may be out of distribution

### 4. User Trust
Users can inspect:
- "Show me what came from rules" → see Fundamento citations
- "Show me what was learned" → see training data influence
- "Why did you predict X?" → see decomposition with percentages

### 5. Graceful Degradation
If learned layer fails or is unavailable:
- System falls back to deterministic baseline
- Quality degrades gracefully (loses nuance but keeps correctness)
- Never produces garbage output

## Implementation Guidelines

### Every Learned Component Should Have:

1. **Deterministic baseline**: What would pure rules predict?
2. **Learned refinement**: Trainable adjustment layer
3. **L1 regularization**: Penalty encouraging minimal adjustment
4. **Attribution tracking**: Measure both contributions
5. **Ablation mode**: Can disable learned layer for comparison

### AST Annotation Format:

```python
{
  "tipo": "vorto",
  "radiko": "bon",
  "prefikso": "mal",
  "embedding": [...],
  "attribution": {
    "deterministic": 0.27,
    "learned": 0.73,
    "sources": [
      {"type": "rule", "ref": "Fundamento §44", "contribution": 0.27},
      {"type": "learned", "model": "Stage1B_affix_transforms", "contribution": 0.08},
      {"type": "learned", "model": "Stage1A_root_embeddings", "contribution": 0.65}
    ]
  }
}
```

### Training Objective:

```python
loss = task_loss + λ * L1_norm(learned_adjustment)
# λ controls bias toward deterministic
# Higher λ = more deterministic preferred
# Learned layer only activates when improvement > cost
```

## Validation Metrics

For each component, measure:
- **Deterministic-only accuracy**: Baseline without learning
- **Full accuracy**: With learned refinement
- **Improvement**: Full - Deterministic (should be >0)
- **Attribution distribution**: Histogram of learned contributions
- **Sparsity**: % of predictions where learned contributes <5%

Target: Most predictions rely heavily on deterministic (70%+), with learned refinement only where necessary.

## Related Work

- Hybrid symbolic-neural systems (but without attribution)
- Residual networks (learned adjustment on top of identity)
- Interpretable ML (but usually post-hoc, not built-in)

Klareco's contribution: **Attribution is part of the forward pass**, not post-hoc analysis.

## Future Extensions

- **Multi-layer attribution**: Track contribution through entire pipeline
- **User-adjustable λ**: Let users tune deterministic vs learned bias
- **Attribution-based active learning**: Train on examples where learned contributes most
- **Confidence from attribution**: Low learned contribution = high confidence (rule-based)

## Key Insight Repeated

> Explainability doesn't require zero learned parameters.
> It requires decomposable contributions.
> You can show exactly how much came from rules vs learned adjustments.

This principle allows Klareco to be both powerful (using learning) and explainable (with attribution).