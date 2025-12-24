# Klareco Wiki

Welcome to the Klareco knowledge base - comprehensive documentation for the Pure Esperanto AI project.

## What is Klareco?

Klareco is a **Pure Esperanto AI** that maximizes deterministic processing and minimizes learned parameters by leveraging Esperanto's perfectly regular grammar.

**Core Thesis**: Traditional LLMs waste 100M+ parameters learning what Esperanto's 16 grammar rules give us for free.

## Quick Start

- **New to Esperanto?** → Start with [[Esperanto Grammar Reference]]
- **New to LLMs?** → Read [[LLM Architecture Fundamentals]]
- **Want to understand the architecture?** → Read [[Deterministic vs Learned Boundaries]]
- **Working with code?** → See the [README](https://github.com/marctjones/klareco)

## Core Concepts

### Language & Grammar
- **[[Esperanto Grammar Reference]]** - Complete guide to Esperanto's 16 rules and morphology
- **[[Compositional Embeddings]]** - How root + prefix + suffix embeddings work

### Architecture & Design
- **[[LLM Architecture Fundamentals]]** - Traditional LLMs vs Klareco (5-50x parameter savings)
- **[[AST Structure and Theory]]** - Abstract Syntax Trees for deterministic parsing
- **[[AST-Native Training]]** - How to train neural models on AST structure (not tokens)
- **[[Deterministic vs Learned Boundaries]]** - Design philosophy: what to hardcode vs learn

### Implementation
- **[[Retrieval Strategies]]** - Two-stage hybrid retrieval (structural + neural)

## Project Links

- **[GitHub Repository](https://github.com/marctjones/klareco)** - Code and issues
- **[Discussions](https://github.com/marctjones/klareco/discussions)** - Research findings and ideas  
- **[Issues](https://github.com/marctjones/klareco/issues)** - Epics and tasks

## Key Results

- **91.8% parse rate** on 26,725 sentence corpus
- **0.84 correlation** on semantic similarity (Tatoeba test set)
- **2.5-20M parameters** (vs 110M+ for BERT)
- **100% grammatical correctness** (deterministic generation)

## Implementation Status

**Current Phase**: Proof of Concept (Month 1-6)
- ✅ Phase 0: Foundation (Parser, corpus, embeddings complete)
- 🎯 Phase 1: Deterministic Baseline (Month 1-2)
- 🎯 Phase 2: Neural Reasoning Core (Month 3-4)
- 📅 Phase 3: Scaled System (Month 5-6)

See [Milestones](https://github.com/marctjones/klareco/milestones) for detailed roadmap.
