> ⚠️ **HISTORICAL DOCUMENT**
>
> This page documents an earlier architectural exploration (pre-2026-01-17).
>
> **Current architecture**: [[Current-Architecture]] - Multi-model semantic architecture (M0/Stage1/M1/M2/M3)
>
> **Why preserved**: Educational value - shows evolution of thinking about Klareco's development approach.
>
> ---

# Klareco Development Milestones

This page outlines Klareco's phased development roadmap, comparing against reference open-weight LLMs at each stage.

## Overview

Klareco development follows a strategic progression focusing on proving the **symbolic-first hypothesis**: that encoding grammar symbolically allows a much smaller learned reasoning core to match larger traditional LLMs.

### The Three-Milestone Strategy

```
Milestone 1 (6 months)    Milestone 2 (12 months)      Milestone 3 (18 months)
─────────────────────     ────────────────────────     ────────────────────────
Single-Turn QA            Multi-Turn Chat              Complex Reasoning
Match OLMo-1B-Instruct    Match Llama-3.1-8B-Instruct  GPT-4-level (Esperanto)
20-50M params             50-100M params               100-200M params
20× more efficient        75× more efficient           ~150× more efficient
```

## Milestone 1: Single-Turn QA (CURRENT GOAL)

**Target**: 6 months from project start
**Status**: Foundation complete, reasoning core next
**Reference Model**: [[OLMo-1B-Instruct Reference|OLMo 1B Instruct]]

### Capabilities to Achieve

✅ **Must Have**:
- Answer simple factual questions (Wikipedia-based)
- Follow basic instructions
- Perfect Esperanto grammar (100% accuracy)
- Provide source citations (article + section)
- Single-turn interaction only

⚠️ **Nice to Have**:
- Basic summarization
- Simple text completion
- Pattern recognition

❌ **Out of Scope**:
- Multi-turn conversations
- Complex reasoning chains
- Creative writing

### Architecture (Milestone 1)

```
Input (any language)
    ↓
Language Detection [FastText] ←────────────── EXTERNAL
    ↓
Translation → Esperanto [Opus-MT] ←────────── EXTERNAL
    ↓
Parser (16 Rules) ←──────────────────────────  0 params (SYMBOLIC)
    ↓ AST structure
Morpheme Decomposition ←─────────────────────  0 params (SYMBOLIC)
  ├─ radiko, prefikso, sufiksoj, finoj
    ↓
Compositional Embeddings ←───────────────────  640K params (LEARNED)
  ├─ Root: [10K × 64] = 640K
  ├─ Prefix: [61 × 8] = 488
  ├─ Suffix: [38 × 8] = 304
  └─ Endings: [46 × 8] = DETERMINISTIC
    ↓ [128d per word]
AST Encoder (Tree-LSTM) ←────────────────────  2M params (LEARNED)
    ↓ [256d sentence]
RAG Retrieval (FAISS) ←──────────────────────  0 params (SYMBOLIC)
    ↓ Top-K relevant sentences
Reasoning Core ←─────────────────────────────  20-50M params (LEARNED)
  ├─ 12-16 layers
  ├─ 512-768 hidden
  └─ Transformer on AST representations
    ↓ Response AST
Deparser (Inverse 16 Rules) ←────────────────  0 params (SYMBOLIC)
    ↓
Output (Esperanto text)

TOTAL LEARNED: 22-52M parameters
```

### Component Status (Updated December 2024)

| Component | Status | Parameters | Notes |
|-----------|--------|------------|-------|
| **Parser** | ✅ Done | 0 | 95% quality on 4.2M sentences |
| **Deparser** | ✅ Done | 0 | Reconstructs from AST |
| **Morpheme Analysis** | ✅ Done | 0 | Root/affix decomposition |
| **M1 Enhanced Corpus** | ✅ Done | - | 4.2M sentences, 18.5GB (Issue #28) |
| **Root Frequency Analysis** | ✅ Done | - | 5K vocab covers 81.2% (Issue #41) |
| **Affix Classification** | ✅ Done | - | 23 semantic + 40 grammatical (Issue #42) |
| **Morpheme-Aware Embeddings** | ✅ Done | 709K | Architecture complete (Issue #43) |
| **AST Encoder (Tree-LSTM)** | ✅ Done | 2M | Legacy whole-word model |
| **RAG System** | ✅ Done | 0 | Two-stage retrieval |
| **Morpheme Training Script** | 🚧 In Progress | - | Issue #44 (2-3 hours) |
| **Model Training** | 🚧 In Progress | - | Issue #45 (1-1.5 hours) |
| **Reasoning Core** | ❌ TODO | 20-50M | Main milestone task! |
| **Instruction Tuning** | ❌ TODO | - | After reasoning core |
| **Evaluation Suite** | ❌ TODO | - | Benchmark against OLMo |

### Training Data Requirements

**Corpus** (for pre-training):
- ✅ Wikipedia: 4,204,488 sentences (95% parse quality ≥0.7)
- ✅ Books: 26,875 sentences (LOTR, Hobbit, Poe)
- ✅ Total: **4,231,363 sentences** with metadata (Issue #28)
- ✅ Morpheme analysis: 77.9M word instances, 2.1M unique roots (Issue #41)

**Instruction Data** (for fine-tuning):
- ❌ Need: ~10K instruction-response pairs
- Sources: Synthetic (GPT-4), Tatoeba, community

**Quality Metrics**:
- Parse quality ≥ 0.7 (95% of M1 corpus meets this)
- Rich metadata (article titles, sections, chapter names)
- Morpheme annotations in ASTs

### Success Criteria vs OLMo-1B-Instruct

| Metric | OLMo-1B | Klareco Target | Advantage |
|--------|---------|----------------|-----------|
| **Simple factual QA** | 75% | 75-80% | Equal or better |
| **Esperanto grammar** | ~92% | 100% | ✅ **Major win!** |
| **Instruction following** | 70% | 70%+ | Equal |
| **Citation accuracy** | N/A | 95%+ | ✅ **Unique feature!** |
| **Parameters** | 1.18B | 0.02-0.05B | ✅ **20-40× smaller!** |
| **Training tokens** | 3T | ~5M sentences | Uses symbolic structure |
| **Inference speed** | Baseline | 5-10× faster | ✅ **Smaller model** |
| **Explainability** | Opaque | Full AST trace | ✅ **Unique feature!** |

### Milestone 1 Tasks

**Phase 1: Corpus Building** ✅ Complete (December 2024)
- [x] Extract Wikipedia with sections (Issue #28)
- [x] Extract books with chapters (Issue #28)
- [x] Build enhanced corpus with ASTs (4.2M sentences)
- [x] Analyze root frequencies (Issue #41 - 5K vocab)
- [x] Classify affixes semantic vs grammatical (Issue #42)
- [x] Design morpheme-aware embeddings (Issue #43 - 709K params)
- [ ] Create FAISS index for retrieval

**Phase 1.5: Morpheme-Aware Training** 🚧 In Progress (December 2024)
- [x] Root frequency analysis complete (Issue #41)
- [x] Affix classification complete (Issue #42)
- [x] MorphemeAwareEmbedding architecture (Issue #43)
- [ ] Implement training script (Issue #44 - 2-3 hours)
- [ ] Train on M1 corpus (Issue #45 - 1-1.5 hours)

**Phase 2: Reasoning Core Training** ❌ Next Up
- [ ] Design reasoning core architecture (12-16 layers)
- [ ] Implement AST-based pre-training
- [ ] Train on 5M sentence corpus
- [ ] Evaluate on held-out test set

**Phase 3: Instruction Tuning**
- [ ] Create/collect 10K instruction pairs
- [ ] Fine-tune reasoning core for QA
- [ ] Implement citation generation
- [ ] Integrate RAG pipeline

**Phase 4: Evaluation**
- [ ] Create Esperanto QA benchmark
- [ ] Compare to OLMo-1B-Instruct
- [ ] Measure grammar accuracy
- [ ] Benchmark inference speed

## Milestone 2: Multi-Turn Chat

**Target**: 12 months from project start (6 months after M1)
**Status**: Planning phase
**Reference Model**: [[Llama-3.1-8B-Instruct Reference|Llama 3.1 8B Instruct]]

### Capabilities to Achieve

✅ **Must Have**:
- All Milestone 1 capabilities
- Multi-turn conversation memory (10+ turns)
- Coherent dialog flow
- Pronoun/coreference resolution
- System prompt following
- Context-aware responses

⚠️ **Nice to Have**:
- Long conversation support (50+ turns)
- Topic tracking across turns
- Clarification questions

❌ **Out of Scope**:
- Complex multi-step reasoning (M3)
- Creative writing (M3)
- Code generation

### Architecture Additions (M1 → M2)

**New Components**:

**1. Conversation Context Manager** (~5M params)
```python
class ConversationContext:
    """Maintains AST-based conversation history"""
    - Stores last N turns as AST + embeddings
    - Aggregates context for current turn
    - Manages sliding window (memory)
```

**2. Dialog State Tracker** (~2M params)
```python
class DialogStateTracker:
    """Track entities, topics, coreferences"""
    - Entities mentioned (names, places, concepts)
    - Current topic
    - Pronoun → entity mapping
```

**3. Coreference Resolver** (~1M params)
```python
class CoreferenceResolver:
    """Resolve pronouns to entities from context"""
    - "it" → previous entity
    - "he/she" → person from context
    - Uses AST structure for resolution
```

**4. Enhanced Reasoning Core** (50-100M params)
```
Previous: 12-16 layers × 512-768 hidden
New:      16-20 layers × 768-1024 hidden
          + Cross-attention to conversation context
```

**Total Parameters (M2)**: 58-108M (**75× smaller than Llama 3.1 8B!**)

### Training Data Requirements

**Conversation Data**:
- ❌ Need: 10K+ multi-turn Esperanto conversations
- Sources:
  - Telegram Esperanto groups (public)
  - Reddit r/Esperanto threads
  - Synthetic (GPT-4 generated)
  - Esperanto forums (public conversations)

**Format**:
```
<|system|>Vi estas helpema asistanto.<|end|>
<|user|>Kio estas la ĉefurbo de Francio?<|end|>
<|assistant|>La ĉefurbo de Francio estas Parizo.<|end|>
<|user|>Kion oni povas viziti tie?<|end|>
<|assistant|>En Parizo, vi povas viziti la Eiffel-Turon...<|end|>
```

### Success Criteria vs Llama-3.1-8B-Instruct

| Metric | Llama-3.1 8B | Klareco Target | Advantage |
|--------|--------------|----------------|-----------|
| **Single-turn QA** | 95% | 95% | Equal |
| **Multi-turn coherence** | 90% | 85-90% | Close |
| **Context memory (10 turns)** | 95% | 90%+ | Close |
| **Pronoun resolution** | 90% | 85-90% | Close |
| **Topic consistency** | 95% | 90%+ | Close |
| **Esperanto grammar** | ~95% | 100% | ✅ **Win!** |
| **Parameters** | 8.03B | 0.06-0.11B | ✅ **75× smaller!** |
| **Context length** | 128K tokens | 2-4K tokens | ⚠️ Smaller (acceptable) |
| **Inference speed** | Baseline | 10-20× faster | ✅ **Much faster!** |
| **Explainability** | Opaque | Full AST trace | ✅ **Unique!** |

### Milestone 2 Tasks

**Phase 1: Architecture Extension**
- [ ] Implement conversation context manager
- [ ] Implement dialog state tracker
- [ ] Implement coreference resolver
- [ ] Extend reasoning core with cross-attention

**Phase 2: Data Collection**
- [ ] Collect public Esperanto conversations
- [ ] Generate synthetic multi-turn dialogs
- [ ] Format in chat template
- [ ] Create train/val/test splits

**Phase 3: Training**
- [ ] Pre-train on conversation data
- [ ] Fine-tune with preference optimization (DPO)
- [ ] Ablation studies (context importance)
- [ ] Checkpoint saving and evaluation

**Phase 4: Evaluation**
- [ ] Multi-turn conversation benchmark
- [ ] Compare to Llama-3.1-8B-Instruct
- [ ] Measure memory/coherence
- [ ] User studies (if possible)

## Milestone 3: Complex Reasoning

**Target**: 18 months from project start (6 months after M2)
**Status**: Future planning
**Reference Model**: GPT-4-level performance on Esperanto tasks

### Capabilities to Achieve

✅ **Must Have**:
- All Milestone 2 capabilities
- Multi-step reasoning chains
- Mathematical problem solving
- Logical inference
- Creative writing
- Code generation (simple)

⚠️ **Nice to Have**:
- Self-critique and refinement
- Uncertainty quantification
- Chain-of-thought explanations

### Architecture Additions (M2 → M3)

**New Components**:
- Reasoning Chain Generator
- Symbolic Logic Verifier
- Multi-hop Retrieval
- Self-Reflection Module

**Total Parameters (M3)**: 100-200M (**still 10-85× smaller than GPT-4!**)

### Success Criteria

Target GPT-4-level performance on Esperanto-specific tasks while remaining:
- 10-85× more parameter-efficient
- Fully explainable (AST traces)
- Perfect grammar (100%)

## Timeline Summary

```
Month 0-6:   Milestone 1 - Single-Turn QA
             ├─ Corpus building (done)
             ├─ Reasoning core training
             └─ Instruction tuning

Month 6-12:  Milestone 2 - Multi-Turn Chat
             ├─ Conversation components
             ├─ Dialog data collection
             └─ Multi-turn training

Month 12-18: Milestone 3 - Complex Reasoning
             ├─ Reasoning extensions
             ├─ Advanced capabilities
             └─ GPT-4 comparison

Month 18+:   Production & Research
             ├─ Deployment
             ├─ User feedback
             └─ Research publications
```

## Why This Progression?

### 1. **Validate Hypothesis Early**
Milestone 1 proves the core thesis: symbolic grammar + small reasoning core can match 1B param models.

### 2. **Build on Success**
Each milestone adds capabilities without rebuilding foundation.

### 3. **Increasing Difficulty**
```
M1: Single QA     → Baseline capability
M2: Multi-turn    → Memory + coherence
M3: Reasoning     → Complex thinking
```

### 4. **Clear Comparison Targets**
Each milestone has well-documented reference model to compare against.

### 5. **Community Impact**
- M1: Proves concept, attracts interest
- M2: Shows practical chat utility
- M3: Demonstrates research value

## Key Success Metrics Across Milestones

| Milestone | Reference Model | Parameters | Efficiency | Key Capability |
|-----------|----------------|------------|------------|----------------|
| **M1** | OLMo-1B | 1.18B | 20-40× | Single QA |
| **M2** | Llama-3.1-8B | 8.03B | 75× | Multi-turn chat |
| **M3** | GPT-4 (est) | ~1.7T | 10-85× | Complex reasoning |

**The Efficiency Trend**: As reference models get larger, Klareco's advantage grows!

## Current Status: Milestone 1 Progress (December 2025)

### ✅ Stage 1 COMPLETE (Semantic Model)

**Foundation Complete** (~733K params):
- **Parser** (16 rules, 91.8% parse rate on 4.38M sentences)
- **Deparser** (AST → text reconstruction)
- **Root Embeddings** (11,121 roots × 64d = 712K params)
  - Pearson correlation: 0.8871
  - Synonym accuracy: 93.1%
  - Antonym accuracy: 82.7%
- **Affix Transforms V2** (41 affixes, low-rank = ~21K params)
  - Anti-collapse verified: mal_mean_sim = -0.03
  - 7 prefixes + 29 suffixes trained
- **FAISS Index** (4.38M sentences with compositional embeddings)
- **Retriever** (Semantic search working)
- **Stage 2 REMOVED** - Grammar handled by AST labels (negita, tempo, fraztipo, modo)

**Key Components**:
- `klareco.EnrichedAST` - Container for parser AST + learned enrichments
- `klareco.SemanticPipeline` - Chains models through stages
- `klareco.Retriever` - FAISS-based semantic search
- `klareco.ThoughtDecoder` - Explainable AI output

### 🚧 M1 Next Steps (Q&A Pipeline)

See [[M1-Roadmap]] for detailed checkpoints.

| Checkpoint | Description | Issue |
|------------|-------------|-------|
| **CP1** | Create Q&A Benchmark (50 questions) | #159 |
| **CP2** | Baseline RAG Evaluation | #159 |
| **CP3** | OLMo 1B Baseline | #160 |
| **CP4** | Deterministic Reranker | TODO |
| **CP5** | Answer Extractor | TODO |
| **CP7** | Full Pipeline Integration | TODO |
| **CP8** | M1 Comparison Report | TODO |

**Current Focus**: CP1 (Q&A Benchmark) + CP3 (OLMo Baseline) can run in parallel

## See Also

- **[[M1-Roadmap]]** - Detailed M1 checkpoints and success criteria
- [[OLMo Reference Architecture]] - M1 reference target
- [[Llama-3.1-8B-Instruct Reference]] - M2 reference target
- [[Klareco vs Traditional LLMs]] - Architecture comparison
- [[Pythia Training Dynamics]] - Training methodology reference
- [[RAG System Overview]] - Retrieval pipeline
- [[AST-Native Training]] - Training approach

## Related GitHub Resources

**GitHub Milestones**:
- [Milestone #5: M1 - Single-Turn QA](https://github.com/marctjones/klareco/milestone/5)
- [Milestone #6: M2 - Multi-Turn Chat](https://github.com/marctjones/klareco/milestone/6)

**Epic Issues**:
- [Issue #16: Epic - Milestone 1 (Single-Turn QA)](https://github.com/marctjones/klareco/issues/16)
- [Issue #17: Epic - Milestone 2 (Multi-Turn Chat)](https://github.com/marctjones/klareco/issues/17)

**Discussions (Open Questions)**:

*Milestone 1*:
- [Discussion #18: M1 Training Data Strategy](https://github.com/marctjones/klareco/discussions/18) - Quality vs quantity, parse thresholds
- [Discussion #19: M1 Reasoning Core Architecture Design](https://github.com/marctjones/klareco/discussions/19) - Layer count, hidden size, attention patterns
- [Discussion #20: M1 Evaluation Methodology](https://github.com/marctjones/klareco/discussions/20) - Benchmarks, metrics, comparison methods

*Milestone 2*:
- [Discussion #21: M2 Conversation Data Collection](https://github.com/marctjones/klareco/discussions/21) - Data sources, privacy, quality criteria
- [Discussion #22: M2 Multi-Turn Training Approach](https://github.com/marctjones/klareco/discussions/22) - Context window, architecture extensions, training strategy
