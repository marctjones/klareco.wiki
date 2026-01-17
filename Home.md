# Klareco Wiki

Welcome to the Klareco knowledge base - comprehensive documentation for the Pure Esperanto AI project.

## What is Klareco?

Klareco is a **Pure Esperanto AI** that maximizes deterministic processing and minimizes learned parameters by leveraging Esperanto's perfectly regular grammar.

**Core Thesis**: Traditional LLMs waste 100M+ parameters learning what Esperanto's 16 grammar rules give us for free.

## Quick Start

- **New to Esperanto?** → Start with [[Esperanto Grammar Reference]]
- **New to LLMs?** → Read [[LLM Architecture Fundamentals]]
- **Want to understand the architecture?** → Read **[[Current-Architecture]]** ⭐
- **Why does this matter?** → Read [[Why AST Changes Everything]]
- **Working with code?** → See the [README](https://github.com/marctjones/klareco)

---

## Current Architecture (2026-01-17)

Klareco uses a **multi-model semantic architecture** with specialized models working together:

```
M0: Parser (0 params, deterministic)
  ↓
Stage 1: Root Embeddings (~320K params)
  ↓
M1: Selectional Preference (~10M params)
  ↓
M2: Taxonomic + Discourse (~40-50M params)
  ↓
M3: Orchestration (0 learned params)

Total: 60-70M parameters (vs 1B+ for typical LLMs)
```

**See [[Current-Architecture]] for complete documentation.**

---

## Core Principles

### Essential Concepts
- **[[Function-Word-Exclusion-Principle]]** - Why function words are handled deterministically
- **[[Decomposable-Contributions:-The-Attribution-Principle]]** - How we achieve explainability
- **[[Deterministic-vs-Learned-Boundaries]]** - Design philosophy: what to hardcode vs learn
- **[[Fundamento-Centered-Training]]** - Training approach

### Architecture & Design
- **[[Current-Architecture]]** ⭐ - Multi-model architecture (M0/Stage1/M1/M2/M3)
- **[[Why-AST-Changes-Everything]]** - The paradigm shift
- **[[Neuro-Symbolic-Architecture]]** - Hybrid symbolic + neural approach
- **[[AST-Enrichment-Pipeline]]** - Staged pipeline design
- **[[AST-as-Thoughts-Architecture]]** - ASTs as internal reasoning

---

## Implementation Guides

### Language & Grammar
- **[[Esperanto-Grammar-Reference]]** - Complete guide to Esperanto's 16 rules
- **[[Fundamento-de-Esperanto]]** - Authoritative reference
- **[[Authoritative-Esperanto-Texts]]** - Data sources

### Embeddings & Training
- **[[Compositional-Embeddings]]** - Root + affix embedding theory
- **[[Compositional-Embedding-Training-Strategy]]** - Training methodology
- **[[AST-Native-Training]]** - Training on AST structure
- **[[Root-Embedding-Training-Lessons-Learned]]** - Historical lessons

### Retrieval & RAG
- **[[Two-Stage-Retrieval-Architecture]]** - Hybrid structural + neural retrieval
- **[[RAG-System-Overview]]** - Retrieval-augmented generation
- **[[AST-Aware-Retriever-Design]]** - AST-first retrieval

### Testing
- **[[Testing-Strategy]]** - Four-tier testing approach

---

## Learning Resources

### Semantic Learning (Educational)
- **[[Semantic-Learning-Approaches]]** - Survey of AI semantic learning
- **[[Embedding-Training-Strategies]]** - Comparison of 19 strategies
- **[[LLM-Architecture-Fundamentals]]** - Traditional LLM basics

### Reference Models
- **[[Klareco-vs-Traditional-LLMs]]** - Detailed comparison
- **[[Deep-Learning-Models-Reference]]** - Model architecture survey
- **[[Llama-3.1-8B-Instruct-Reference]]** - Reference architecture
- **[[OLMo-Reference-Architecture]]** - Open model analysis
- **[[Pythia-Training-Dynamics]]** - Training insights

---

## Project Status (2026-01-17)

**Current Phase**: Multi-Model Semantic Architecture

### ✅ Complete
- **M0 Parser**: 16 grammar rules, 91.8% parse rate on 4.2M sentences
- **Stage 1 Root Embeddings**: 320K params (needs retrain due to vocabulary issue #479)
- **Kuzu Graph Database**: 5.2GB AST-first retrieval infrastructure
- **Enhanced Corpus**: 4.2M parsed sentences with ASTs (35GB)

### 🚧 In Progress
- **M1 Selectional Preference**: 10M param model, 80.2% accuracy (Issue #475)
- **Stage 1 Retrain**: Fixing vocabulary corruption (Issue #479 - CRITICAL)

### ❌ TODO
- **M2 Taxonomic Model**: IS-A relationships, 10M params (Issue #443)
- **M2 Discourse Model**: Passage coherence, 30-50M params (Issue #444)
- **M3 Orchestration**: Multi-model coordination (Issue #449)

**Priority**: Fix Stage 1 vocabulary (#479) → Fix M1 object selectional (#475) → Build M2 models

---

## Key Results

- **91.8% parse rate** on 4.2M sentence corpus
- **4.2M sentences** from Wikipedia + 108 Gutenberg books
- **320K parameters** for root embeddings (vs millions for full-word embeddings)
- **Function word exclusion** prevents embedding collapse
- **100% grammatical correctness** (deterministic generation via deparser)
- **5.2GB Kuzu index** for O(1) AST-first retrieval

---

## Project Links

- **[GitHub Repository](https://github.com/marctjones/klareco)** - Code and CURRENT_PLAN.md
- **[Discussions](https://github.com/marctjones/klareco/discussions)** - Research findings
- **[Issues](https://github.com/marctjones/klareco/issues)** - Active tasks and bugs

---

## Wiki Organization

This wiki is organized into:

1. **Core Principles** - Fundamental concepts (function word exclusion, decomposable contributions)
2. **Current Architecture** - M0/Stage1/M1/M2/M3 multi-model design
3. **Implementation** - Practical guides for embeddings, retrieval, training
4. **Learning Resources** - Educational content on semantic learning and LLMs
5. **Reference** - Comparison models and architectural surveys
6. **Historical Archive** - Earlier explorations (marked with ⚠️ HISTORICAL banner)

**Navigation**:
- Start with **[[Current-Architecture]]** for overview
- Use sidebar for full page list
- Each page has "See Also" links
- Historical pages clearly marked

---

## Project History

The current multi-model architecture (M0/Stage1/M1/M2/M3) was solidified in January 2026 after extensive experimentation. Earlier explorations used different naming (M1=Single-Turn QA, M2=Multi-Turn Chat, M3=Complex Reasoning) and are preserved in the Historical Archive section for educational value.

**📚 [[Klareco-Development-History]]** - Complete development history from inception through 5 architectural phases

**See also**: [[Current-Architecture]] for the current approach
