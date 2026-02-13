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

## Current Status (v2.1.0 - 2026-02-13)

**🎉 Working RAG System + Semantic Enrichment!**

Klareco now has a **fully functional question-answering system** with **~5.5M learned parameters** and semantic enrichment:

```
Query → M0 Parser → Semantic Enrichment (3-tier taxonomy)
     → Entity Detection → AST-Aware Retrieval (5.3M docs)
     → Entity Boost → Quality Filter → Neural Reranker (180K params)
     → Answer Extraction → Response

Working demos:
- "Kiu fondis Esperanton?" → Correctly identifies Zamenhof
- "Kio estas Esperanto?" → Finds definition documents
- "Kie naskiĝis Zamenhof?" → Locates birthplace (Białystok)
```

**Learned parameters**: 320K compositional embeddings + 180K reranker + 5M entity classifier = **~5.5M total**

**New**: [[Semantic-Enrichment-Module]] - 286-category taxonomy with 70% deterministic coverage!

**See [[RAG-System-Overview]] and [[Current-Architecture]] for complete documentation.**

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
- **[[Semantic-Enrichment-Module]]** ⭐ **NEW** - Three-tier entity taxonomy (286 types)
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

## Project Status (v2.1.0 - 2026-02-13)

**Current Phase**: Working RAG System + Semantic Enrichment → Enhancing Capabilities

### ✅ Working (v2.1.0)
- **RAG System**: Full Q&A pipeline operational on 5.3M sentence corpus
- **Semantic Enrichment**: Three-tier entity taxonomy (286 types, 70% deterministic)
- **M0 Parser**: 16 grammar rules, 91.8% parse rate on 4.2M sentences
- **Compositional Embeddings**: 320K params, frozen for reranking
- **Neural Reranker**: 180K params, learned relevance scoring
- **Entity Classifier**: ~5M params GNN for Tier 3 fine-grained types
- **Kuzu Graph Database**: 3GB AST-first retrieval infrastructure
- **Entity Detection**: Question classification, entity recognition, relevance boosting

### 🎯 Improving
- **Answer Extraction**: Multi-document reasoning and extraction quality
- **Query Expansion**: Semantic understanding for better retrieval
- **Context Management**: Conversational Q&A with history

### 🔮 Future Explorations
- **M1 Selectional Preference**: Query expansion and semantic filtering (optional enhancement)
- **Multi-hop Reasoning**: Complex questions requiring multiple retrieval steps
- **Conversational Context**: Multi-turn Q&A with state management

**Priority**: Improve answer extraction → Add query expansion → Enable multi-turn dialogue

---

## Key Results (v2.1.0)

**✅ Thesis Proven**: Small learned models work when built on deterministic structure!

- **~5.5M total learned parameters** answering real questions on 5.3M sentence corpus
- **Working Q&A system**: Correctly answers questions about Esperanto and Zamenhof
- **Three-tier semantic enrichment**: 286 types, 70% deterministic, 85%+ accuracy on Tier 3
- **91.8% parse rate** on 4.2M sentence corpus (deterministic AST foundation)
- **5.3M sentence corpus** from Wikipedia + 108 Gutenberg books
- **Entity-aware retrieval**: Question type detection, entity boosting (2.5x-3.75x)
- **Neural reranking**: 180K params for learned relevance scoring
- **Function word exclusion**: Prevents embedding collapse (architectural principle)
- **100% grammatical correctness**: Deterministic generation via deparser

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
