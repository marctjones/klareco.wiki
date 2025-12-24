# Llama 3.1 8B Instruct Reference Architecture

**Llama 3.1 8B Instruct** is Meta's open-weight instruction-tuned chat model, serving as the **Milestone 2 reference target** for Klareco's multi-turn conversation capabilities.

## Why Llama 3.1 8B as Milestone 2 Reference?

This model is the ideal target for Klareco's multi-turn chat development:

- ✅ **Excellent multi-turn chat** - Best-in-class conversation memory
- ✅ **Fully open weights** - Llama 3.1 license (very permissive)
- ✅ **Well-documented** - Training methodology and data disclosed
- ✅ **Reasonable size** - 8B params (runs on single GPU)
- ✅ **128K context** - Can remember long conversations
- ✅ **Strong community** - Extensive research and benchmarks

**Klareco's Goal**: Match Llama 3.1 8B's multi-turn chat quality while being **75× more parameter-efficient** for Esperanto!

## Complete Architecture Specifications

### Core Dimensions

| Component | Value | Purpose |
|-----------|-------|---------|
| **Total Parameters** | 8.03B | Total trainable parameters |
| **Layers** | 32 | Transformer decoder blocks |
| **Hidden Size (d_model)** | 4,096 | Core representation dimension |
| **Attention Heads** | 32 | Multi-head attention |
| **KV Heads** | 8 | Grouped-Query Attention (GQA) |
| **Head Dimension** | 128 | Per-head size (4096/32) |
| **FFN Intermediate** | 14,336 | Feedforward hidden layer |
| **Vocabulary Size** | 128,256 | BPE tokens |
| **Context Length** | 131,072 (128K) | Maximum sequence length |
| **RoPE Theta** | 500,000 | Long-context RoPE scaling |

### Architecture Innovations

**1. Grouped-Query Attention (GQA)**
```
Traditional Multi-Head Attention:
  - 32 query heads
  - 32 key-value heads
  - Memory: Large KV cache

Llama 3.1 GQA:
  - 32 query heads
  - 8 key-value heads (4:1 ratio)
  - Memory: 4× smaller KV cache

Benefits:
  ✅ Faster inference (fewer KV computations)
  ✅ Lower memory usage
  ✅ Better for long conversations
  ✅ Minimal accuracy loss
```

**2. Extended Context (128K tokens)**
```
Llama 2: 4,096 tokens
Llama 3: 8,192 tokens
Llama 3.1: 131,072 tokens (128K!)

Benefits:
  ✅ Remember entire multi-turn conversations
  ✅ Handle long documents in context
  ✅ No need for conversation summarization
```

**3. RoPE with Long-Context Scaling**
```
rope_theta = 500,000 (vs 10,000 in standard models)

Benefits:
  ✅ Better position encoding for long sequences
  ✅ Stable attention across 128K context
  ✅ Extrapolates beyond training length
```

## Layer-by-Layer Tensor Breakdown

### 1. Token Embeddings
```
Tensor: token_embeddings
Shape: [128256, 4096]
Parameters: 525,533,184
Purpose: Map each token ID to a 4096-dimensional vector
```

### 2. Each Transformer Layer (×32)

**Self-Attention Block (Grouped-Query Attention)**:
```
Query Projection (Wq):
  Shape: [4096, 4096]
  Parameters: 16,777,216
  Purpose: Project to 32 query heads

Key Projection (Wk):
  Shape: [4096, 1024]  ← 8 heads × 128 dim
  Parameters: 4,194,304
  Purpose: Project to 8 key heads (GQA!)

Value Projection (Wv):
  Shape: [4096, 1024]  ← 8 heads × 128 dim
  Parameters: 4,194,304
  Purpose: Project to 8 value heads (GQA!)

Output Projection (Wo):
  Shape: [4096, 4096]
  Parameters: 16,777,216
  Purpose: Project attention output back to hidden size

Total Attention Parameters per Layer: 41,943,040
```

**Feedforward Network (SwiGLU)**:
```
Gate Projection (W_gate):
  Shape: [4096, 14336]
  Parameters: 58,720,256
  Purpose: Gated activation (SwiGLU)

Up Projection (W_up):
  Shape: [4096, 14336]
  Parameters: 58,720,256
  Purpose: Feedforward expansion

Down Projection (W_down):
  Shape: [14336, 4096]
  Parameters: 58,720,256
  Purpose: Project back to hidden size

Total FFN Parameters per Layer: 176,160,768
```

**RMS Normalization**:
```
Input LayerNorm: 4,096 params
Post-Attention LayerNorm: 4,096 params
Total: 8,192 params per layer
```

**Total per Transformer Layer: 218,111,232 params**
**Total 32 layers: 6,979,559,424 params (~7B)**

### 3. Output Head
```
Final RMSNorm: 4,096 params
LM Head (tied to embeddings): 525,533,184 params (shared)

Total Output: 4,096 params
```

### Parameter Count Summary
```
Token Embeddings:        525,533,184 (6.5%)
32 Transformer Layers: 6,979,559,424 (86.9%)
Output RMSNorm:              4,096   (<0.01%)
LM Head (tied):         525,533,184 (6.5%, shared)

Total Parameters: ~8.03B
```

## Training Data & Methodology

### Pre-training (Base Model)

**Dataset**: ~15 Trillion tokens
- Web data (Common Crawl, filtered)
- Code repositories
- Books corpus
- Wikipedia (multilingual)
- Scientific papers

**Data Mix** (approximate):
| Source | Percentage | Purpose |
|--------|------------|---------|
| **Web Text** | 50% | General knowledge, language patterns |
| **Code** | 25% | Structured reasoning, logic |
| **Conversational Data** | 15% | Dialog patterns, multi-turn |
| **Books & Papers** | 10% | Long-form reasoning, depth |

**Training Compute**:
- **GPU Hours**: 1.46 million on H100-80GB
- **Training Duration**: ~2-3 months (estimated)
- **Hardware**: H100 GPUs (700W each)
- **CO2 Emissions**: 420 tons

**Knowledge Cutoff**: December 2023

### Instruction Fine-Tuning (→ Instruct Variant)

**Stage 1: Supervised Fine-Tuning (SFT)**
```
Data: Publicly available instruction datasets + 25M synthetic examples
Size: ~100K high-quality instruction-response pairs
Format: Multi-turn conversations with system prompts

Example:
<|begin_of_text|><|start_header_id|>system<|end_header_id|>
You are a helpful AI assistant<|eot_id|>
<|start_header_id|>user<|end_header_id|>
What is the capital of France?<|eot_id|>
<|start_header_id|>assistant<|end_header_id|>
The capital of France is Paris.<|eot_id|>
```

**Stage 2: Reinforcement Learning with Human Feedback (RLHF)**
```
Approach: Direct Preference Optimization (DPO)
Data: Human preference pairs (chosen vs rejected responses)
Objective: Align model with human preferences for helpfulness/safety

Result: Better instruction following, safer responses
```

**Stage 3: Safety & Alignment**
```
Additional tuning for:
- Refusing harmful requests
- Reducing biases
- Improving factual accuracy
- Maintaining coherent multi-turn dialog
```

## Multi-Turn Chat Capabilities

### 1. Conversation Memory (128K Context)
```python
Turn 1:
User: "My name is Alice and I love hiking."
Llama: "Nice to meet you, Alice! Hiking is wonderful."

Turn 10 (much later):
User: "What outdoor activities do I enjoy?"
Llama: "You mentioned you love hiking!"

Turn 50 (even later):
User: "What's my name?"
Llama: "Your name is Alice."
```
✅ **Remembers information across 100+ turns**

### 2. Coherent Dialog Flow
```python
User: "Tell me about the Eiffel Tower."
Llama: "The Eiffel Tower is a wrought-iron lattice tower in Paris,
        France. It was built in 1889..."

User: "How tall is it?"
Llama: "The Eiffel Tower is 330 meters (1,083 feet) tall."
        [Understands "it" refers to Eiffel Tower]

User: "When was it built again?"
Llama: "It was completed in 1889 for the World's Fair."
        [Maintains context from turn 1]
```
✅ **Resolves pronouns, maintains topic**

### 3. System Prompt Following
```python
<|system|>You are an expert in Esperanto grammar.<|end|>
<|user|>What is the accusative case?<|end|>
<|assistant|>In Esperanto, the accusative case is marked by
adding -n to nouns and adjectives. It indicates the direct
object of a sentence...<|end|>
```
✅ **Respects role and expertise instructions**

### 4. Multi-Step Reasoning Across Turns
```python
User: "I need to plan a trip. I have $2000 and 7 days."
Llama: "Great! With $2000 for 7 days, that's about $285/day.
        Where would you like to go?"

User: "Europe."
Llama: "For Europe with your budget, I'd suggest Eastern Europe
        (Poland, Czech Republic) where $285/day gives you comfort.
        Western Europe would be tighter."

User: "Tell me more about Poland."
Llama: [Provides Poland-specific advice, remembering budget context]
```
✅ **Maintains reasoning thread across conversation**

## Chat Template Format

Llama 3.1 uses structured chat templates:

```python
<|begin_of_text|>
<|start_header_id|>system<|end_header_id|>
{{ system_prompt }}<|eot_id|>

<|start_header_id|>user<|end_header_id|>
{{ user_message }}<|eot_id|>

<|start_header_id|>assistant<|end_header_id|>
{{ assistant_response }}<|eot_id|>

<|start_header_id|>user<|end_header_id|>
{{ next_user_message }}<|eot_id|>

<|start_header_id|>assistant<|end_header_id|>
```

**Special Tokens**:
- `<|begin_of_text|>`: Start of conversation
- `<|start_header_id|>`: Role header (system/user/assistant)
- `<|end_header_id|>`: End of role header
- `<|eot_id|>`: End of turn
- `<|end_of_text|>`: End of conversation (optional)

## Performance Benchmarks

### Multi-Turn Chat Quality

| Benchmark | Llama 3.1 8B | GPT-3.5 | Notes |
|-----------|--------------|---------|-------|
| **MMLU** | 68.4% | 70% | General knowledge |
| **HumanEval** | 72.6% | 48% | Code generation |
| **GSM8K** | 84.5% | 57% | Math reasoning |
| **Multi-turn coherence** | 90%+ | 95% | Conversation flow |
| **Context recall (10 turns)** | 95% | 98% | Memory accuracy |

### Inference Performance

| Metric | Value | Hardware |
|--------|-------|----------|
| **Throughput** | ~30 tokens/sec | RTX 4090 |
| **Latency (first token)** | ~50ms | RTX 4090 |
| **Memory (FP16)** | 16 GB | Inference only |
| **Memory (BF16)** | 16 GB | Inference only |
| **Memory (8-bit)** | 8 GB | Quantized |

## Using Llama 3.1 8B Instruct

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

# Load model
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.1-8B-Instruct",
    torch_dtype="auto",
    device_map="auto"
)
tokenizer = AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B-Instruct")

# Multi-turn conversation
messages = [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "What is the capital of France?"},
]

# Format with chat template
input_ids = tokenizer.apply_chat_template(
    messages,
    add_generation_prompt=True,
    return_tensors="pt"
).to(model.device)

# Generate
outputs = model.generate(
    input_ids,
    max_new_tokens=256,
    temperature=0.7,
    top_p=0.9,
    do_sample=True
)

# Decode
response = tokenizer.decode(outputs[0][input_ids.shape[-1]:], skip_special_tokens=True)
print(response)

# Add to conversation
messages.append({"role": "assistant", "content": response})
messages.append({"role": "user", "content": "What about Germany?"})
# Continue conversation...
```

## Klareco Milestone 2 Target

**Goal**: Match Llama 3.1 8B's multi-turn chat capabilities for Esperanto

### Success Criteria

| Metric | Llama 3.1 8B | Klareco Target | Advantage |
|--------|--------------|----------------|-----------|
| **Single-turn QA** | 95% | 95% | Equal |
| **Multi-turn coherence** | 90% | 85-90% | Close |
| **Context memory (10 turns)** | 95% | 90%+ | Close |
| **Pronoun resolution** | 90% | 85-90% | Close |
| **Esperanto grammar** | ~95% | 100% | **Klareco wins!** |
| **Parameters** | 8.03B | 0.05-0.11B | **75× smaller!** |
| **Inference speed** | Baseline | 10-20× faster | **Klareco wins!** |
| **Explainability** | Opaque | Full AST trace | **Klareco wins!** |

### What Klareco Must Add for Milestone 2

1. **Conversation Context Manager** (~5M params)
2. **Dialog State Tracker** (~2M params)
3. **Coreference Resolution** (~1M params)
4. **Enhanced Reasoning Core** (50-100M params)

**Total**: 58-108M parameters (**75× smaller than Llama 3.1!**)

## Alternative Reference Models

If Llama 3.1 8B is too large for initial comparison:

### **Qwen 2.5 3B Instruct**
- 3B parameters (smaller)
- Excellent multi-turn chat
- Fully open
- Good intermediate target

### **Phi-3.5 Mini Instruct**
- 3.8B parameters
- Microsoft's small chat model
- Very good quality for size
- Good documentation

## Resources

### Official Links
- **Model**: [Llama-3.1-8B-Instruct on Hugging Face](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct)
- **Blog**: [Llama 3.1 Release](https://huggingface.co/blog/llama31)
- **Paper**: Meta AI Research (technical report)
- **GitHub**: [meta-llama/llama](https://github.com/meta-llama/llama)
- **License**: Llama 3.1 Community License (very permissive)

### Model Variants
- **Llama-3.1-8B**: Base pretrained model
- **Llama-3.1-8B-Instruct**: Instruction-tuned (this page)
- **Llama-3.1-70B-Instruct**: Larger variant (better quality)
- **Llama-3.1-405B-Instruct**: Largest variant (SOTA)

## See Also

- [[Klareco Development Milestones]] - Full roadmap including this target
- [[Klareco vs Traditional LLMs]] - Architecture comparison
- [[OLMo Reference Architecture]] - Milestone 1 target
- [[Pythia Training Dynamics]] - Understanding training

## Sources

- [Llama 3.1 8B Instruct Model Card](https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct)
- [Llama 3.1 Release Blog](https://huggingface.co/blog/llama31)
- [Llama 3.1 Architecture Deep Dive](https://medium.com/@yuxiaojian/understand-how-llama3-1-works-a-deep-dive-into-the-model-flow-b149aba04bed)
- [Llama Model Documentation (Wikipedia)](https://en.wikipedia.org/wiki/Llama_(language_model))
