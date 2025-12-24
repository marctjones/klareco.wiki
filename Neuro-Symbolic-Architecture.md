# Neuro-Symbolic Architecture

This page details Klareco's hybrid neuro-symbolic approach, where deterministic symbolic processing handles linguistic structure while neural components focus purely on semantic learning.

**Core Principle**: Esperanto's perfect regularity enables a clean separation between symbolic (grammar, morphology) and neural (semantics, reasoning) components.

---

## Table of Contents

1. [What is Neuro-Symbolic AI?](#what-is-neuro-symbolic-ai)
2. [The Klareco Approach](#the-klareco-approach)
3. [Symbolic Components](#symbolic-components)
4. [Neural Components](#neural-components)
5. [The AST Bridge](#the-ast-bridge)
6. [Information Flow](#information-flow)
7. [Comparison with Pure Approaches](#comparison-with-pure-approaches)
8. [Implementation Details](#implementation-details)

---

## What is Neuro-Symbolic AI?

Neuro-symbolic AI combines:
- **Symbolic AI**: Explicit rules, logic, structured representations
- **Neural AI**: Learned representations, pattern recognition, generalization

### Why Combine Them?

| Aspect | Symbolic AI | Neural AI | Neuro-Symbolic |
|--------|-------------|-----------|----------------|
| **Interpretability** | HIGH | LOW | HIGH |
| **Generalization** | LOW | HIGH | HIGH |
| **Data Efficiency** | HIGH | LOW | MEDIUM-HIGH |
| **Handling Exceptions** | POOR | GOOD | GOOD |
| **Logical Reasoning** | EXCELLENT | POOR | EXCELLENT |
| **Semantic Similarity** | POOR | EXCELLENT | EXCELLENT |

### The Key Insight for Klareco

Most languages require learning both structure AND meaning. Esperanto gives us structure for free, making it the ideal language for neuro-symbolic AI:

```
English: Must learn "go/went/gone" are related (irregular)
Esperanto: "ir" root + "-as/-is/-os" = present/past/future (deterministic)

English: "bank" = riverside OR financial institution (ambiguous)
Esperanto: "bordo" = riverside, "banko" = financial bank (unambiguous)
```

---

## The Klareco Approach

### Architecture Overview

```
                    SYMBOLIC LAYER                    NEURAL LAYER
                   (0 parameters)                   (320K-20M params)

Input Text ──────────────────────────────────────────────────────────────>
     │
     ▼
┌─────────────────┐
│  Parser         │  16 Esperanto rules
│  (Deterministic)│  Perfect morphology
└────────┬────────┘
         │
         ▼
       [AST] ◄───────── THE BRIDGE ──────────►
         │                                    │
         ▼                                    ▼
┌─────────────────┐                   ┌─────────────────┐
│  Feature        │                   │  Root           │
│  Extraction     │                   │  Embeddings     │
│  (Deterministic)│                   │  (Learned)      │
└────────┬────────┘                   └────────┬────────┘
         │                                     │
         │         ┌───────────────────────────┘
         │         │
         ▼         ▼
┌─────────────────────────────────────┐
│      Combined Node Features         │
│  [root_embed(64d) + features(60d)]  │
└────────────────┬────────────────────┘
                 │
                 ▼
         ┌───────────────┐
         │  GNN Reasoner │  Learned reasoning
         │  (Neural)     │  on AST structure
         └───────┬───────┘
                 │
                 ▼
            Answer AST
                 │
                 ▼
┌─────────────────┐
│  Linearizer     │  Grammar rules
│  (Deterministic)│  Perfect output
└────────┬────────┘
         │
         ▼
Output Text ─────────────────────────────────────────────────────────────>
```

---

## Symbolic Components

### 1. Parser (0 parameters)

**Function**: Convert Esperanto text to Abstract Syntax Tree

**Implementation**: `klareco/parser.py`

**Rules Applied**:
- 16 Esperanto grammar rules
- Morpheme decomposition (prefix + root + suffix + ending)
- Role assignment (subject, verb, object, modifiers)
- Case detection (-o nominative, -on accusative)
- Tense detection (-as present, -is past, -os future)

**Example**:
```python
Input: "La granda hundo rapide kuras en la parko"

Output AST:
{
    'tipo': 'frazo',
    'subjekto': {
        'tipo': 'vortgrupo',
        'kerno': {'radiko': 'hund', 'vortspeco': 'substantivo', 'kazo': 'nominativo'},
        'priskriboj': [{'radiko': 'grand', 'vortspeco': 'adjektivo'}]
    },
    'verbo': {'radiko': 'kur', 'vortspeco': 'verbo', 'tempo': 'prezenco'},
    'aliaj': [
        {'radiko': 'rapid', 'vortspeco': 'adverbo'},
        {'tipo': 'loka', 'radiko': 'park', 'prepozicio': 'en'}
    ]
}
```

**Key Properties**:
- **Deterministic**: Same input always produces same output
- **100% Coverage**: All valid Esperanto is parseable
- **Composable**: Unknown roots still get correct morphology

---

### 2. Feature Extraction (0 parameters)

**Function**: Extract binary features from AST nodes

**Features Extracted**:

| Feature Type | Dimensions | Values |
|--------------|------------|--------|
| Prefix | 7 | mal-, re-, ek-, dis-, ge-, mis-, eks- |
| Suffix | 31 | -et, -eg, -ul, -in, -ej, -il, etc. |
| Ending | 10 | -o, -a, -e, -i, -as, -is, -os, -us, -u, -n |
| Case | 2 | nominative, accusative |
| Number | 2 | singular, plural |
| Tense | 4 | present, past, future, conditional |
| Mood | 3 | indicative, imperative, infinitive |

**Total**: ~60 binary features per word

**Implementation**:
```python
def extract_features(word_ast):
    features = torch.zeros(60)

    # Prefix features (indices 0-6)
    if word_ast.get('prefikso'):
        prefix_idx = PREFIX_TO_IDX[word_ast['prefikso']]
        features[prefix_idx] = 1.0

    # Suffix features (indices 7-37)
    for suffix in word_ast.get('sufiksoj', []):
        suffix_idx = 7 + SUFFIX_TO_IDX[suffix]
        features[suffix_idx] = 1.0

    # Ending features (indices 38-47)
    ending_idx = 38 + ENDING_TO_IDX[word_ast['vortspeco']]
    features[ending_idx] = 1.0

    # ... case, number, tense, mood

    return features  # 60-dim binary vector
```

---

### 3. Linearizer (0 parameters)

**Function**: Convert AST back to valid Esperanto text

**Implementation**: `klareco/deparser.py`

**Guarantees**:
- **Grammatical correctness**: Output is always valid Esperanto
- **Case agreement**: Adjectives match noun case/number
- **Verb conjugation**: Correct tense/mood endings
- **Word order flexibility**: Can generate SVO, SOV, OVS as needed

**Example**:
```python
Input AST: {
    'subjekto': {'radiko': 'hund', 'priskriboj': [{'radiko': 'grand'}]},
    'verbo': {'radiko': 'kur', 'tempo': 'prezenco'},
    'objekto': None
}

Output: "La granda hundo kuras"  # SVO order
     or "Kuras la granda hundo"  # VSO order (equally valid)
```

---

## Neural Components

### 1. Root Embeddings (320K parameters)

**Function**: Learn semantic representations for Esperanto roots

**Architecture**:
- 5,000 roots x 64 dimensions = 320,000 parameters
- Trained with contrastive learning on sentence pairs
- Captures semantic similarity (hundo ~ kato, bona ~ bela)

**Training Approach**: See [[Embedding-Training-Strategies]]

**Key Property**: Learns ONLY semantics, not grammar
- Grammar features are separate (deterministic)
- Root embedding for "hund" is same regardless of case/number/tense
- Morphological variations handled by feature vectors

---

### 2. Affix Embeddings (Future: 3K parameters)

**Function**: Learn semantic transformations for affixes

**Architecture** (planned):
- 23 semantic affixes x 64 dimensions = 1,472 parameters
- Trained with triplet loss on morphological transformations
- Plus ~30 grammatical affixes as frozen features

**Semantic Affixes** (learned):
| Affix | Meaning | Example |
|-------|---------|---------|
| mal- | opposite | bona (good) -> malbona (bad) |
| -et | diminutive | domo (house) -> dometo (cottage) |
| -eg | augmentative | domo -> domego (mansion) |
| -ul | person | rica (rich) -> ricxulo (rich person) |
| -ej | place | lerni (learn) -> lernejo (school) |
| -il | tool | kombi (comb) -> kombilo (comb tool) |

**Grammatical Affixes** (frozen):
- -o, -a, -e, -i (parts of speech)
- -as, -is, -os, -us, -u (tense/mood)
- -n (accusative case)
- -j (plural)

---

### 3. GNN Reasoner (1-20M parameters)

**Function**: Learn reasoning patterns over AST structure

**Architecture**:
- Input: AST as PyG graph with node features
- Layers: 4-6 Graph Attention layers
- Hidden dim: 128-512
- Output: Answer embedding or transformed AST

**What It Learns**:
- Subject-verb-object relationships (from structure, not attention!)
- Semantic similarity between AST nodes
- Multi-hop reasoning (A relates to B, B relates to C -> A relates to C)
- Question-answer matching

**What It Does NOT Learn**:
- Grammar rules (deterministic)
- Morphological decomposition (parser does this)
- Case/tense/number agreement (feature vectors)

**Implementation**: `klareco/models/gnn_reasoner.py` (planned)

---

## The AST Bridge

The AST is the key interface between symbolic and neural components:

### Properties of the AST

1. **Structured**: Tree/graph structure preserves relationships
2. **Normalized**: Same meaning = same structure (modulo word order)
3. **Decomposed**: Each word broken into root + affixes + features
4. **Typed**: Nodes have explicit types (vorto, vortgrupo, frazo)

### Why AST is the Bridge

```
SYMBOLIC WORLD              AST                 NEURAL WORLD
(rules, logic)              ▲▼                 (embeddings, gradients)
                            │
Parser ──────────────────► │ ◄──────────── Root Embeddings
Feature Extraction ───────► │ ◄──────────── GNN Reasoner
Linearizer ◄───────────────│ ◄──────────── Answer Generator
```

**Symbolic -> AST**: Parser converts text to structure
**AST -> Neural**: Graph with node embeddings for GNN
**Neural -> AST**: Output is structured (AST), not text
**AST -> Symbolic**: Linearizer converts structure to text

---

## Information Flow

### Example: Question Answering

**Input**: "Kio estas la cxefurbo de Francio?"
(What is the capital of France?)

**Step 1: Parse (Symbolic)**
```
AST = {
    'tipo': 'demando',
    'demandvorto': 'kio',
    'verbo': 'est',
    'objekto': {
        'kerno': 'cxefurbo',
        'de': 'Francio'
    }
}
```

**Step 2: Feature Extraction (Symbolic)**
```
features = {
    'demandvorto': [1, 0, 0, ...],  # "kio" = what
    'verbo': [...],
    'objekto_kerno': [...],
    'objekto_de': [...]
}
```

**Step 3: Embed Roots (Neural)**
```
embeddings = {
    'kio': root_embed['kio'],       # 64d
    'est': root_embed['est'],       # 64d
    'cxefurbo': root_embed['cxefurbo'],
    'francio': root_embed['francio']
}
```

**Step 4: Combine Features**
```
node_features = {
    'kio': concat(embeddings['kio'], features['demandvorto']),  # 124d
    ...
}
```

**Step 5: GNN Reasoning (Neural)**
```
graph = build_graph(AST, node_features)
answer_embedding = gnn_reasoner(graph)
```

**Step 6: Retrieve (Hybrid)**
```
candidates = retriever.search(answer_embedding)
# Returns ASTs of relevant sentences
```

**Step 7: Generate Answer AST (Neural)**
```
answer_ast = {
    'tipo': 'respondo',
    'subjekto': 'Parizo',
    'verbo': 'est',
    'predikato': 'la cxefurbo de Francio'
}
```

**Step 8: Linearize (Symbolic)**
```
output = "Parizo estas la cxefurbo de Francio"
```

---

## Comparison with Pure Approaches

### Pure Symbolic (Traditional AI)

```
Pros:
+ 100% interpretable
+ Perfect grammar
+ No training needed

Cons:
- Can't handle unknown words
- No semantic similarity
- Brittle to variations
```

### Pure Neural (Modern LLMs)

```
Pros:
+ Handles any input
+ Semantic understanding
+ Generalizes well

Cons:
- Opaque decisions
- Grammatical errors possible
- Huge parameter count
- Learns grammar unnecessarily
```

### Klareco (Neuro-Symbolic)

```
Pros:
+ 100% interpretable structure
+ Perfect grammar (guaranteed)
+ Semantic understanding
+ Small parameter count
+ Generalizes to new roots

Cons:
- Esperanto only (by design)
- Requires structured corpus
- More complex pipeline
```

---

## Implementation Details

### Module Boundaries

```python
# SYMBOLIC MODULES (no nn.Parameters)
class Parser:
    def parse(text: str) -> AST: ...

class FeatureExtractor:
    def extract(ast: AST) -> torch.Tensor: ...

class Linearizer:
    def linearize(ast: AST) -> str: ...

# NEURAL MODULES (nn.Module with parameters)
class RootEmbeddings(nn.Module):
    def __init__(self, vocab_size=5000, embed_dim=64): ...
    def forward(self, root_ids: Tensor) -> Tensor: ...

class GNNReasoner(nn.Module):
    def __init__(self, node_dim=124, hidden_dim=256): ...
    def forward(self, graph: Data) -> Tensor: ...
```

### Training Loop

```python
def train_step(batch):
    # 1. Parse (no gradients)
    with torch.no_grad():
        asts = [parser.parse(text) for text in batch['text']]
        features = [extractor.extract(ast) for ast in asts]

    # 2. Embed (gradients flow here)
    root_ids = get_root_ids(asts)
    embeddings = root_model(root_ids)

    # 3. Combine
    node_features = combine(embeddings, features)

    # 4. Reason (gradients flow here)
    graphs = [build_graph(ast, feat) for ast, feat in zip(asts, node_features)]
    outputs = gnn_reasoner(batch_graphs(graphs))

    # 5. Loss on outputs
    loss = contrastive_loss(outputs, batch['targets'])

    return loss
```

### Frozen vs Learned Buffers

```python
class CompositionalEmbedding(nn.Module):
    def __init__(self):
        super().__init__()

        # LEARNED: Root semantics
        self.root_embeddings = nn.Embedding(5000, 64)

        # FROZEN: Grammatical features
        self.register_buffer('ending_features',
            torch.eye(10))  # 10 possible endings
        self.register_buffer('case_features',
            torch.tensor([[1, 0], [0, 1]]))  # nominative, accusative

    def forward(self, word_data):
        # Get learned root embedding
        root_embed = self.root_embeddings(word_data['root_id'])

        # Get frozen grammatical features
        ending_feat = self.ending_features[word_data['ending_id']]
        case_feat = self.case_features[word_data['case_id']]

        # Combine
        return torch.cat([root_embed, ending_feat, case_feat], dim=-1)
```

---

## Related Documentation

- [[Semantic-Learning-Approaches]] - Survey of AI approaches to meaning
- [[Deterministic-vs-Learned-Boundaries]] - What to learn vs hardcode
- [[Compositional-Embeddings]] - Embedding architecture details
- [[AST-Structure-and-Theory]] - AST fundamentals
- [[Embedding-Training-Strategies]] - Training approach comparison
- [[LLM-Architecture-Fundamentals]] - Traditional LLM comparison

---

*Last updated: December 2024*
