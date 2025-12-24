# Pythia Training Dynamics Reference

**Pythia** is a suite of language models from [EleutherAI](https://www.eleuther.ai/) designed specifically for studying **how language models learn during training**.

## Why Pythia as Reference?

Pythia is unique for understanding **training dynamics**:
- ✅ **154 checkpoints per model** (initialization → final)
- ✅ **8 different model sizes** (70M → 12B parameters)
- ✅ **Identical training data** across all sizes
- ✅ **Reproducible training** with published code
- ✅ **Fully documented dataset** (The Pile)

This makes Pythia perfect for understanding **when and how** capabilities emerge during training.

## The Pythia Suite

### Model Sizes

| Model | Parameters | Layers | Hidden Size | Attention Heads | FFN Size |
|-------|------------|--------|-------------|-----------------|----------|
| **pythia-70m** | 70M | 6 | 512 | 8 | 2,048 |
| **pythia-160m** | 160M | 12 | 768 | 12 | 3,072 |
| **pythia-410m** | 410M | 24 | 1,024 | 16 | 4,096 |
| **pythia-1b** | 1B | 16 | 2,048 | 8 | 8,192 |
| **pythia-1.4b** | 1.4B | 24 | 2,048 | 16 | 8,192 |
| **pythia-2.8b** | 2.8B | 32 | 2,560 | 32 | 10,240 |
| **pythia-6.9b** | 6.9B | 32 | 4,096 | 32 | 16,384 |
| **pythia-12b** | 12B | 36 | 5,120 | 40 | 20,480 |

All models trained on **exactly 300B tokens** in **exactly the same order**.

### Two Variants Per Size

**Standard (`pythia-*`)**: Trained on The Pile
**Deduplicated (`pythia-*-deduped`)**: Trained on globally deduplicated Pile

This enables studying the effect of data duplication on learning!

## Training Checkpoints

### Checkpoint Schedule

Pythia saves checkpoints at these training steps:
```
0, 1, 2, 4, 8, 16, 32, 64, 128, 256, 512,
1000, 2000, 3000, ..., 143000 (every 1000 steps)
```

**Total: 154 checkpoints per model**

### What This Enables

1. **Watch knowledge emerge**: See when model learns facts
2. **Track capability development**: When does reasoning appear?
3. **Study memorization**: Compare standard vs deduplicated
4. **Understand forgetting**: Do models forget early knowledge?
5. **Scaling laws**: How does model size affect learning speed?

### Accessing Checkpoints

Checkpoints are stored as **branches** on Hugging Face:

```python
from transformers import AutoModelForCausalLM

# Load specific checkpoint (step 10000)
model = AutoModelForCausalLM.from_pretrained(
    "EleutherAI/pythia-1b",
    revision="step10000"  # Any step from 0-143000
)
```

Available revisions: `step0`, `step1`, `step2`, ..., `step143000`

## Architecture Details

### Core Architecture (GPT-NeoX)

Pythia uses the **GPT-NeoX** architecture with these key features:

**Parallel Attention and FFN**:
```
┌─────────────┐
│   Input     │
└──────┬──────┘
       ├─────────────┐
       │             │
   ┌───▼───┐    ┌───▼───┐
   │Attn   │    │ FFN   │
   └───┬───┘    └───┬───┘
       │             │
       └─────┬───────┘
             │ (Add both)
        ┌────▼────┐
        │LayerNorm│
        └─────────┘
```

Unlike sequential (Attn → FFN), parallel computes both simultaneously and sums.

**Rotary Position Embeddings (RoPE)**:
- No learned position embeddings
- Position encoded in attention mechanism
- Better extrapolation to longer sequences

**Flash Attention**:
- Memory-efficient attention computation
- Enables longer context lengths
- Faster training

### Example: Pythia-1B Architecture

```
Total Parameters: 1,011,781,632

Input:
  Token Embeddings: [50304, 2048] = 103,022,592 params

16 Transformer Layers (each):
  Attention:
    - Q, K, V projections: 3 × [2048, 2048] = 12,582,912 params
    - Output projection: [2048, 2048] = 4,194,304 params
  FFN:
    - Up projection: [2048, 8192] = 16,777,216 params
    - Down projection: [8192, 2048] = 16,777,216 params
  LayerNorm: 2 × 2048 = 4,096 params

  Total per layer: ~50M params
  Total 16 layers: ~800M params

Output:
  Final LayerNorm: 2,048 params
  LM Head: [2048, 50304] = 103,022,592 params (tied to embeddings)
```

## Training Data: The Pile

### Dataset Composition

The Pile is an **825 GB** diverse text dataset:

| Source | Size | Purpose |
|--------|------|---------|
| **Pile-CC** | 227 GB | Common Crawl web text |
| **PubMed Central** | 90 GB | Biomedical papers |
| **Books3** | 100 GB | Books corpus |
| **OpenWebText2** | 62 GB | Quality web text |
| **ArXiv** | 56 GB | Scientific papers |
| **GitHub** | 95 GB | Source code |
| **Stack Exchange** | 32 GB | Q&A forums |
| **Wikipedia** | 23 GB | Encyclopedia |
| **Others** | 140 GB | 14+ additional sources |

**Total Training**: 300B tokens (sampled from 825 GB corpus)

### Deduplication Study

Pythia includes both **standard** and **deduplicated** versions:

- **Standard**: Natural data with duplicates
- **Deduplicated**: Globally deduplicated (removed all duplicate docs)

This enables studying: *Does data duplication help or hurt learning?*

## Training Configuration

### Hyperparameters

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Optimizer** | AdamW | β₁=0.9, β₂=0.95, ε=10⁻⁸ |
| **Learning Rate** | Model-dependent | Scaled by size |
| **LR Schedule** | Cosine decay | With warmup |
| **Warmup Steps** | 3% of training | Gradual LR increase |
| **Batch Size** | 1024 sequences | 2M tokens/batch |
| **Sequence Length** | 2048 tokens | Max context |
| **Weight Decay** | 0.01 | L2 regularization |
| **Gradient Clipping** | 1.0 | Clip by norm |
| **Precision** | FP16 (1B: BF16) | Mixed precision |

### Training Duration

All models trained for **143,000 steps**:
- **Total tokens**: 299,892,736,000 ≈ **300B tokens**
- **Time** (varies by size):
  - 70M: ~1 day
  - 1B: ~2 weeks
  - 12B: ~2 months

## Key Research Findings

### 1. Memorization vs Learning

Comparing standard vs deduplicated models reveals:
- Early training: Models memorize training data
- Later training: Models learn generalizable patterns
- Deduplication reduces memorization, improves generalization

### 2. Knowledge Emergence

Tracking checkpoint performance shows:
- **Basic syntax**: Emerges early (~1K steps)
- **Factual knowledge**: Emerges mid-training (~50K steps)
- **Reasoning**: Emerges late, requires large models
- **Emergence is gradual**: Not sudden jumps

### 3. Scaling Laws

Larger models learn **faster** and reach **higher performance**:
```
70M model at step 143K ≈ 1B model at step 10K (same capability)
```

This informs: *Should you train 70M for longer or 1B for shorter?*

### 4. Learning Curves

Performance improves following power laws:
```
Loss = A × (tokens_seen)^(-α)
```

Where α depends on model size and data quality.

## Using Pythia for Research

### Example: Track Capability Emergence

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
import matplotlib.pyplot as plt

tokenizer = AutoTokenizer.from_pretrained("EleutherAI/pythia-1b")
test_prompt = "The capital of France is"

# Test at different checkpoints
checkpoints = [0, 1000, 10000, 50000, 100000, 143000]
results = []

for step in checkpoints:
    model = AutoModelForCausalLM.from_pretrained(
        "EleutherAI/pythia-1b",
        revision=f"step{step}"
    )

    inputs = tokenizer(test_prompt, return_tensors="pt")
    outputs = model.generate(**inputs, max_new_tokens=10)
    result = tokenizer.decode(outputs[0])
    results.append(result)
    print(f"Step {step}: {result}")

# Outputs show when model learns "Paris" is the answer
```

### Example: Compare Model Sizes

```python
# Which model learns faster: 70M or 1B?
models = ["pythia-70m", "pythia-1b"]
step = 10000

for model_name in models:
    model = AutoModelForCausalLM.from_pretrained(
        f"EleutherAI/{model_name}",
        revision=f"step{step}"
    )
    # Evaluate on benchmark...
```

## Relevance to Klareco

### Training Dynamics Insights

**What Pythia teaches us**:
1. **Capabilities emerge gradually** during training
2. **Smaller models can work** with right data
3. **Data quality matters** more than quantity
4. **Memorization vs generalization** is crucial

**Applied to Klareco**:
- Don't need 1B params if grammar is symbolic
- Focus training on **reasoning**, not syntax
- Track emergence during training (checkpoints!)
- Small 20-100M reasoning core can work

### Experimental Design

Use Pythia's approach for Klareco development:
1. **Save frequent checkpoints** (every 1K steps)
2. **Track specific capabilities** (parse understanding, reasoning)
3. **Compare different sizes** (20M vs 100M reasoning core)
4. **Test data quality** (high vs low parse rate corpus)

## Resources

### Official Links
- **GitHub**: [EleutherAI/pythia](https://github.com/EleutherAI/pythia)
- **Paper**: [Pythia: A Suite for Analyzing LLMs](https://arxiv.org/abs/2304.01373)
- **Models**: [Hugging Face](https://huggingface.co/EleutherAI)
- **Blog**: [EleutherAI Pythia Announcement](https://www.eleuther.ai/papers-blog/pythia-a-suite-for-analyzing-large-language-modelsacross-training-and-scaling)
- **Dataset**: [The Pile](https://pile.eleuther.ai/)

### All Models

**Standard**:
- `EleutherAI/pythia-70m`
- `EleutherAI/pythia-160m`
- `EleutherAI/pythia-410m`
- `EleutherAI/pythia-1b`
- `EleutherAI/pythia-1.4b`
- `EleutherAI/pythia-2.8b`
- `EleutherAI/pythia-6.9b`
- `EleutherAI/pythia-12b`

**Deduplicated** (add `-deduped` suffix):
- `EleutherAI/pythia-70m-deduped`
- etc.

### Checkpoints

Each model has 154 branches: `step0` through `step143000`

## Sources

- [Pythia GitHub Repository](https://github.com/EleutherAI/pythia)
- [Pythia Paper](https://arxiv.org/pdf/2304.01373)
- [EleutherAI Blog Post](https://www.eleuther.ai/papers-blog/pythia-a-suite-for-analyzing-large-language-modelsacross-training-and-scaling)
- [Pythia Model Cards on Hugging Face](https://huggingface.co/EleutherAI)
