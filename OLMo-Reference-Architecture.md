# OLMo Reference Architecture

**OLMo (Open Language Model)** is a fully open-source language model from [Allen Institute for AI (Ai2)](https://allenai.org/olmo) that serves as an excellent reference for understanding traditional LLM architecture.

## Why OLMo as Reference?

OLMo is unique in the LLM landscape for complete transparency:
- ✅ **Open weights** (Apache 2.0 license)
- ✅ **Open training code** ([GitHub](https://github.com/allenai/OLMo))
- ✅ **Open training data** (Dolma dataset)
- ✅ **Open evaluation framework**
- ✅ **Training logs and all checkpoints**

This makes it ideal for understanding how traditional learned-everything models compare to Klareco's symbolic-heavy approach.

## OLMo 1B Architecture

OLMo 1B is a **1.18 billion parameter** transformer model. Here's the complete architecture breakdown:

### Core Specifications

| Component | Value | Purpose |
|-----------|-------|---------|
| **Total Parameters** | 1.18B | Total trainable parameters |
| **Layers** | 16 | Transformer decoder blocks |
| **Hidden Size (d_model)** | 2,048 | Core representation dimension |
| **Attention Heads** | 16 | Multi-head attention (128d per head) |
| **Vocabulary Size** | 50,280 | Tokens in vocabulary |
| **Embedding Size** | 50,304 | Actual embedding matrix size |
| **MLP Ratio** | 8 | FFN intermediate = hidden × 8 |
| **FFN Intermediate** | 16,384 | Feedforward network hidden layer |
| **Context Length** | 2,048 | Maximum sequence length |

### Layer-by-Layer Tensor Breakdown

#### 1. Token Embeddings
```
Tensor: token_embeddings
Shape: [50304, 2048]
Parameters: 103,022,592
Purpose: Map each token ID to a 2048-dimensional vector
```

#### 2. Each Transformer Layer (×16)

**Self-Attention Block:**
```
Query Projection (Wq):
  Shape: [2048, 2048]
  Parameters: 4,194,304
  Purpose: Project hidden state to query vectors

Key Projection (Wk):
  Shape: [2048, 2048]
  Parameters: 4,194,304
  Purpose: Project hidden state to key vectors

Value Projection (Wv):
  Shape: [2048, 2048]
  Parameters: 4,194,304
  Purpose: Project hidden state to value vectors

Output Projection (Wo):
  Shape: [2048, 2048]
  Parameters: 4,194,304
  Purpose: Project attention output back to hidden size

Total Attention Parameters per Layer: 16,777,216
```

**Feedforward Network (SwiGLU):**
```
Gate Projection (W_gate):
  Shape: [2048, 16384]
  Parameters: 33,554,432
  Purpose: First part of gated activation

Up Projection (W_up):
  Shape: [2048, 16384]
  Parameters: 33,554,432
  Purpose: Second part of gated activation

Down Projection (W_down):
  Shape: [16384, 2048]
  Parameters: 33,554,432
  Purpose: Project back to hidden size

Total FFN Parameters per Layer: 100,663,296
```

**Layer Normalization:**
```
RMSNorm (×2 per layer)
Parameters: 2 × 2048 = 4,096
Purpose: Normalize activations (pre-attention, pre-FFN)
```

**Total per Transformer Layer: 117,444,608 parameters**

#### 3. Output Head
```
Final RMSNorm:
  Parameters: 2,048
  Purpose: Normalize before output projection

LM Head (tied to embeddings):
  Shape: [2048, 50304]
  Parameters: 103,022,592 (shared with input embeddings)
  Purpose: Project hidden state to vocabulary logits
```

### Architecture Innovations

**Rotary Position Embeddings (RoPE)**:
- No learned positional embeddings
- Position information encoded in attention mechanism
- Relative position encoding
- Better extrapolation beyond training length

**SwiGLU Activation**:
- Gated Linear Unit with Swish activation
- Formula: `SwiGLU(x) = Swish(W_gate(x)) ⊙ W_up(x)`
- Better than ReLU/GELU for language modeling

**No Biases**:
- All linear layers use `bias=False`
- Improves training stability
- Reduces parameter count

**RMSNorm**:
- Simpler than LayerNorm
- No learnable scale/shift (just normalization)
- Faster computation

## Training Configuration

### Data

**Dolma Dataset:**
- 3 Trillion tokens total
- Mix of web text, books, code, Wikipedia, scientific papers
- Fully documented sources and preprocessing
- Dataset repo: [allenai/dolma](https://github.com/allenai/dolma)

**Data Composition:**
| Source | Percentage | Purpose |
|--------|------------|---------|
| Common Crawl | 67% | Web text diversity |
| The Stack | 15% | Code understanding |
| C4 | 10% | High-quality web text |
| Wikipedia | 4% | Factual knowledge |
| Books | 2% | Long-form reasoning |
| Scientific Papers | 2% | Technical knowledge |

### Hyperparameters

| Parameter | Value | Notes |
|-----------|-------|-------|
| **Optimizer** | AdamW | β₁=0.9, β₂=0.95 |
| **Learning Rate** | 4.0×10⁻⁴ | Peak LR with cosine decay |
| **Warmup Steps** | 5,000 | Linear warmup |
| **Batch Size** | 2,160 instances | ~4M tokens per batch |
| **Weight Decay** | 0.1 | L2 regularization |
| **Gradient Clipping** | 1.0 | Clip by global norm |
| **Precision** | BF16 | Mixed precision training |
| **Training Tokens** | 3T | Total tokens seen |

## Memory and Compute Requirements

### Inference (1B model)

| Precision | Model Size | Memory (inference) |
|-----------|------------|-------------------|
| FP32 | 4.7 GB | ~6 GB RAM |
| FP16/BF16 | 2.4 GB | ~4 GB RAM |
| INT8 | 1.2 GB | ~2 GB RAM |

### Training

| Setup | Memory Required | Hardware |
|-------|----------------|----------|
| Full Training | ~80 GB | A100 80GB |
| LoRA Fine-tuning | ~12 GB | RTX 3090 |
| Inference (BF16) | ~4 GB | CPU capable |

## Resources

### Official Links
- **Models**: [Hugging Face](https://huggingface.co/allenai/OLMo-1B-hf)
- **Code**: [GitHub](https://github.com/allenai/OLMo)
- **Data**: [Dolma Dataset](https://github.com/allenai/dolma)
- **Paper**: [OLMo: Open Language Model](https://allenai.org/blog/olmo-open-language-model-87ccfc95f580)
- **Blog**: [OLMo Announcement](https://allenai.org/olmo)

### Model Variants
- **OLMo-1B**: Base pretrained model
- **OLMo-1B-Instruct**: Instruction-tuned for chat
- **OLMo-1B-0724**: Latest version (July 2024) with improved training
- **OLMo-2-1B**: Next generation with better performance

## Comparison to Klareco

See [[Klareco vs Traditional LLMs]] for detailed architectural comparison.

**Key Difference**: OLMo learns language structure from scratch (requires 1B+ parameters). Klareco encodes Esperanto grammar symbolically (only needs 20-100M parameters for reasoning).

## Using OLMo

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

# Load model
model = AutoModelForCausalLM.from_pretrained("allenai/OLMo-1B-Instruct")
tokenizer = AutoTokenizer.from_pretrained("allenai/OLMo-1B-Instruct")

# Generate
inputs = tokenizer("What is the capital of France?", return_tensors="pt")
outputs = model.generate(**inputs, max_new_tokens=50)
print(tokenizer.decode(outputs[0]))
```

## Sources

- [OLMo Documentation](https://huggingface.co/docs/transformers/en/model_doc/olmo)
- [OLMo 1B Model Card](https://huggingface.co/allenai/OLMo-1B-hf)
- [OLMo Configuration](https://github.com/huggingface/transformers/blob/main/src/transformers/models/olmo/configuration_olmo.py)
- [Ai2 OLMo Project Page](https://allenai.org/olmo)
