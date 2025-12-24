# Klareco Wiki

Welcome to the Klareco knowledge base - comprehensive documentation for the Pure Esperanto AI project.

## What is Klareco?

Klareco is a **Pure Esperanto AI** that maximizes deterministic processing and minimizes learned parameters by leveraging Esperanto's perfectly regular grammar.

**Core Thesis**: Traditional LLMs waste 100M+ parameters learning what Esperanto's 16 grammar rules give us for free.

## Quick Start

- **New to Esperanto?** → Start with [[Esperanto Grammar Reference]]
- **New to LLMs?** → Read [[LLM Architecture Fundamentals]]
- **Want to understand the architecture?** → Read [[Neuro-Symbolic Architecture]]
- **Why does this matter?** → Read [[Why AST Changes Everything]]
- **Working with code?** → See the [README](https://github.com/marctjones/klareco)

---

## Core Concepts

### Language & Grammar
- **[[Esperanto Grammar Reference]]** - Complete guide to Esperanto's 16 rules and morphology
- **[[Compositional Embeddings]]** - How root + prefix + suffix embeddings work

### Semantic Learning
- **[[Semantic Learning Approaches]]** - Survey of how AI learns meaning (symbolic, neural, neuro-symbolic)
- **[[Embedding Training Strategies]]** - Evaluation of 19 training strategies for Esperanto
- **[[AST-Native Training]]** - How to train neural models on AST structure (not tokens)

### Architecture & Design
- **[[Why AST Changes Everything]]** - The paradigm shift: why regular grammar + AST enables 10-50x smaller models
- **[[Neuro-Symbolic Architecture]]** - Klareco's hybrid approach: symbolic parsing + neural reasoning
- **[[Deterministic vs Learned Boundaries]]** - Design philosophy: what to hardcode vs learn
- **[[LLM Architecture Fundamentals]]** - Traditional LLMs vs Klareco (5-50x parameter savings)
- **[[AST Structure and Theory]]** - Abstract Syntax Trees for deterministic parsing

### Implementation
- **[[Two-Stage Retrieval Architecture]]** - Hybrid retrieval (structural + neural)
- **[[RAG System Overview]]** - Retrieval-augmented generation for Q&A

### Reference Models
- **[[Klareco vs Traditional LLMs]]** - Detailed comparison with GPT, BERT, etc.
- **[[Deep Learning Models Reference]]** - Survey of relevant model architectures
- **[[Llama 3.1 8B Instruct Reference]]** - Reference architecture study
- **[[OLMo Reference Architecture]]** - Open model analysis
- **[[Pythia Training Dynamics]]** - Training insights from Pythia

---

## Project Links

- **[GitHub Repository](https://github.com/marctjones/klareco)** - Code and issues
- **[Discussions](https://github.com/marctjones/klareco/discussions)** - Research findings and ideas
- **[Issues](https://github.com/marctjones/klareco/issues)** - Epics and tasks

---

## Key Results

- **95% parse quality** on 4.2M sentence M1 corpus (≥0.7 parse rate)
- **4.2M sentences** from Wikipedia + books with rich metadata
- **709K parameters** for morpheme-aware embeddings (81% reduction from 3.9M baseline)
- **5,000 root vocabulary** covering 81.2% of 78M word instances
- **100% grammatical correctness** (deterministic generation)

---

## Implementation Status (December 2024)

**Current Phase**: M1 - Single-Turn QA (Month 1-6)
- Foundation Complete: Parser (95% quality), M1 Enhanced Corpus (4.2M sentences), Morpheme-Aware Embeddings (709K params)
- In Progress: Morpheme-aware training script and model training
- Next: Reasoning core architecture and training

**Milestone Progress**:
- **M1 Enhanced Corpus**: Complete (4.2M sentences, 18.5GB, Issues #28, #41)
- **Morpheme-Aware Embeddings**: Architecture complete (Issues #42, #43)
- **Training**: Implementation in progress (Issues #44, #45)

See [[M1-Implementation-Plan]] and [[Klareco-Development-Milestones]] for detailed roadmap.

---

## Wiki Organization

This wiki follows a conceptual hierarchy:

```
Semantic Learning (broad AI context)
    └── Neuro-Symbolic Architecture (Klareco's approach)
            ├── Deterministic Components
            │       ├── Esperanto Grammar Reference
            │       └── AST Structure and Theory
            └── Learned Components
                    ├── Compositional Embeddings
                    ├── Embedding Training Strategies
                    └── AST-Native Training
```

**Navigation Tips**:
- Each page has "Related Documentation" links at the bottom
- Use browser search (Ctrl+F) within pages
- Check the sidebar for the full page list
