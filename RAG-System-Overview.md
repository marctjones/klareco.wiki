# RAG System Overview

## Architecture

The Klareco RAG (Retrieval-Augmented Generation) system exploits Esperanto's regular grammar to build an efficient, explainable question-answering system.

```
Query (Esperanto or English)
    ↓
Parser → AST with grammatical roles
    ↓
Two-Stage Retrieval → Relevant sentences
    ↓
Extractive Answer Generation
```

## Key Components

### 1. KlarecoRetriever
- **Location**: `klareco/rag/retriever.py`
- **Purpose**: Hybrid two-stage retrieval
- **Features**:
  - Stage 1: Structural filtering (0 params, deterministic)
  - Stage 2: Neural reranking (15M params)
  - Returns top-k semantically similar sentences

### 2. RAGExpert
- **Location**: `klareco/experts/rag_expert.py`
- **Purpose**: Question routing and answer formatting
- **Handles**: who/what/when/where/why/how questions
- **Output**: Natural language answers with source citations

### 3. Corpus Indexer
- **Location**: `scripts/index_corpus.py`
- **Purpose**: Build searchable corpus index
- **Process**: Text → Parse → AST → Embeddings → FAISS index

## Usage

### Basic Retrieval

\`\`\`python
from klareco.rag.retriever import create_retriever

# Initialize
retriever = create_retriever(
    index_dir="data/corpus_index",
    model_path="models/tree_lstm/best_model.pt"
)

# Query
results = retriever.retrieve("Kio estas Esperanto?", k=5)

for result in results:
    print(f"[{result['score']:.3f}] {result['text']}")
    print(f"  Source: {result['source_name']}")
\`\`\`

### Using RAG Expert

\`\`\`python
from klareco.experts.rag_expert import create_rag_expert
from klareco.parser import parse

expert = create_rag_expert()
ast = parse("Kiu estas Gandalf?")
response = expert.execute(ast)

print(f"Answer: {response['answer']}")
print(f"Confidence: {response['confidence']:.2f}")
\`\`\`

## Performance

Based on benchmarking with 49K sentence corpus:

| Metric | Value |
|--------|-------|
| Mean latency | 15-18ms |
| Throughput | 60-80 queries/sec |
| Memory | ~200 MB (index + model) |
| Scalability | O(log n) with structural filter |

## Features

### 1. Structure-Aware Embeddings

Tree-LSTM encodes AST structure, capturing:
- Grammatical relationships (subject-verb-object)
- Morphological composition (prefix-root-suffix)
- Syntactic dependencies

### 2. Semantic Understanding

Retrieves by meaning, not keywords:
- Query: "Kiu estas la plej saĝa?" (Who is the wisest?)
- Matches sentences about wisdom, intelligence, knowledge
- Even without exact word "saĝa" (wise)

### 3. Confidence Scoring

Similarity scores indicate match quality:
- **1.5+**: Very strong match
- **1.0-1.5**: Good match
- **0.5-1.0**: Moderate match
- **<0.5**: Weak match

### 4. Source Citations

Every result includes:
- Source document name
- Chapter/section (if available)
- Article title (for Wikipedia)
- Sentence position

## Corpus Management

### Building an Index

\`\`\`bash
python scripts/index_corpus.py \\
    --corpus data/enhanced_corpus/corpus_with_metadata.jsonl \\
    --output data/corpus_index \\
    --batch-size 32 \\
    --resume
\`\`\`

### Index Structure

\`\`\`
data/corpus_index/
├── embeddings.npy          # Sentence embeddings
├── faiss_index.bin         # FAISS similarity index
├── metadata.jsonl          # Sentence metadata + sources
└── indexing.log           # Build log
\`\`\`

## Answer Generation

### AST-Based Extraction (New - 2026-01)

**Deterministic extraction using grammatical structure** (Phase A + B improvements):

#### Phase A: Simple Deterministic Fixes
- **Prefer substantives over adjectives** for WHAT questions
- **Skip ordinals** (unua, dua, tria) when extracting predicates
- **Validate answer types** (WHO ≠ pronoun, HOW_MANY has digits)

\`\`\`
Query: "Kio estas Esperanto?"
Document: "Esperanto estas unua internacia planlingvo."
Extracted: "planlingvo" (skips ordinal "unua", prefers substantive)
\`\`\`

#### Phase B: Subclause-Level Extraction

**For complex sentences** (96% of corpus, avg 191 words, 29 clauses):
- **Decompose into subclauses** using AST clause boundaries (participles, conjunctions, relative pronouns)
- **Score each subclause** against query (same as sentence retrieval with synonym expansion)
- **Extract from best-matching subclause**

\`\`\`
Query: "Kiam estis fondita UEA?"
Document: "Zamenhof kreis Esperanton en 1887, kaj en 1908 estis fondita UEA."

Subclauses:
  1. Main: "Zamenhof kreis Esperanton en 1887" (score: 2.0)
  2. Coordinated: "en 1908 estis fondita UEA" (score: 7.0) ← Selected

Extracted: "1908" (from subclause #2)
Method: subclause_match
\`\`\`

#### Test Results

**Quick extraction test**: 7/7 correct (100%)
- ✓ WHAT with ordinal → Extracts substantive
- ✓ WHO with pronoun → Rejects invalid
- ✓ Complex multi-event → Correct subclause selected
- ✓ All question types (WHO/WHAT/WHERE/WHEN/HOW_MANY)

**Run test**: `python scripts/test_extraction_quick.py`

#### What It Handles

✅ Multi-event sentences (30% of complex cases)
✅ Definitions with elaborations (20% of WHAT questions)
✅ Coordinated/subordinated clauses (15%)

#### What Requires Learned Models

❌ World knowledge (40%): "la kreinto" = "Zamenhof"
❌ Coreference resolution (25%): "Li" = "Zamenhof"
❌ Complex anaphora (10%): "tiu kiu" constructions

**Expected accuracy**: 25-35% (deterministic ceiling)
**All improvements**: 100% deterministic (AST annotations only, no learned models)

### Extractive Answers (Legacy)

Returns relevant sentence as-is:

\`\`\`
Query: "Kio estas Esperanto?"
Retrieved: "Esperanto estas planlingvo kreita de D-ro Zamenhof."
Answer: "Esperanto estas planlingvo kreita de D-ro Zamenhof."
\`\`\`

## Integration

### With Expert System

\`\`\`python
from klareco.gating_network import GatingNetwork

gating = GatingNetwork()
result = gating.route_query("Kio estas Esperanto?")
# Automatically routes to RAGExpert
\`\`\`

### With CLI

\`\`\`bash
klareco query "Kio estas Esperanto?"
\`\`\`

## Related Pages

- [[Two-Stage Retrieval Architecture]] - Detailed retrieval explanation
- [[AST-Native Training]] - Training on structured data
- [[Compositional Embeddings]] - Morpheme-level embeddings
