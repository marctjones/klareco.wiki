# Deterministic vs Learned Boundaries

This page defines Klareco's design philosophy: what should be hardcoded (deterministic) versus what should be learned from data.

**Core Principle**: Maximize deterministic processing. Learn only what cannot be computed from rules.

---

## Table of Contents

1. [The Design Philosophy](#the-design-philosophy)
2. [The Boundary Decision Framework](#the-boundary-decision-framework)
3. [What is Deterministic](#what-is-deterministic)
4. [What is Learned](#what-is-learned)
5. [The Gray Zone](#the-gray-zone)
6. [Implementation Patterns](#implementation-patterns)
7. [Benefits of This Approach](#benefits-of-this-approach)

---

## The Design Philosophy

### Traditional LLMs: Learn Everything

Traditional LLMs treat language as a black box:

```
Text -> [Learned Model] -> Text
         (100M+ params)
```

They learn:
- Grammar rules (subject-verb agreement)
- Morphology (irregular verb forms)
- Syntax (word order dependencies)
- Semantics (word meanings)
- World knowledge (facts)
- Reasoning patterns

**Problem**: Most of this is unnecessary for regular languages like Esperanto.

### Klareco: Learn Only Semantics

Klareco separates what can be computed from what must be learned:

```
Text -> [Parser] -> AST -> [Learned Model] -> AST -> [Linearizer] -> Text
        (0 params)         (320K-20M params)        (0 params)
```

**Key Insight**: Esperanto's 16 grammar rules give us perfect parsing and generation. We only need to learn semantic meaning.

---

## The Boundary Decision Framework

### Decision Tree

For any linguistic feature, ask:

```
1. Is it 100% regular in Esperanto?
   ├── YES -> DETERMINISTIC (hardcode it)
   └── NO -> Continue...

2. Can it be derived from explicit rules?
   ├── YES -> DETERMINISTIC (hardcode it)
   └── NO -> Continue...

3. Does it require world knowledge?
   ├── YES -> LEARNED (neural network)
   └── NO -> Continue...

4. Does it require semantic similarity?
   ├── YES -> LEARNED (embeddings)
   └── NO -> DETERMINISTIC (probably missed a rule)
```

### Examples

| Feature | Question 1 | Question 2 | Question 3 | Question 4 | Result |
|---------|-----------|-----------|-----------|-----------|--------|
| Noun case | YES (-o/-on) | - | - | - | DETERMINISTIC |
| Verb tense | YES (-as/-is/-os) | - | - | - | DETERMINISTIC |
| Word meaning | NO | NO | YES | YES | LEARNED |
| Subject detection | YES (nominative case) | - | - | - | DETERMINISTIC |
| "Is a dog a mammal?" | - | - | YES | - | LEARNED (KB) |
| Affix semantics | Partial | YES (for grammar) | YES (for meaning) | - | HYBRID |

---

## What is Deterministic

### 100% Deterministic Components (0 parameters)

#### 1. Parser
- **Function**: Text -> AST
- **Rules**: 16 Esperanto grammar rules
- **Guarantee**: Any valid Esperanto is parseable

```python
# Example: Parsing is fully rule-based
def parse(text):
    words = tokenize(text)
    for word in words:
        # Rule 1: Nouns end in -o
        if word.endswith('o'):
            word.pos = 'noun'
        # Rule 2: Adjectives end in -a
        elif word.endswith('a'):
            word.pos = 'adjective'
        # ... 14 more rules
    return build_ast(words)
```

#### 2. Morphology Analyzer
- **Function**: Word -> Root + Affixes + Ending
- **Rules**: Prefix + Root + Suffixes + Ending pattern
- **Guarantee**: Any word can be decomposed

```python
# Example: Morphology is fully compositional
def analyze_morphology(word):
    # Known prefixes
    prefix = extract_prefix(word)  # mal-, re-, ek-, etc.

    # Known suffixes (in order)
    suffixes = extract_suffixes(word)  # -et, -ej, -ul, etc.

    # Ending determines part of speech
    ending = word[-1]  # o, a, e, as, is, os, etc.

    # Root is what remains
    root = extract_root(word, prefix, suffixes, ending)

    return {'root': root, 'prefix': prefix, 'suffixes': suffixes, 'ending': ending}
```

#### 3. Feature Extraction
- **Function**: AST Node -> Binary Feature Vector
- **Features**: Case, number, tense, mood, person
- **Guarantee**: Features are exact (not probabilities)

```python
# Example: Features are one-hot encoded, not learned
def extract_features(word_ast):
    features = []

    # Case (deterministic from ending)
    features.append(1 if word_ast['kazo'] == 'nominativo' else 0)
    features.append(1 if word_ast['kazo'] == 'akuzativo' else 0)

    # Number (deterministic from -j)
    features.append(1 if word_ast['nombro'] == 'singularo' else 0)
    features.append(1 if word_ast['nombro'] == 'pluralo' else 0)

    # ... more features

    return torch.tensor(features)  # No gradients, no learning
```

#### 4. Linearizer (Deparser)
- **Function**: AST -> Text
- **Rules**: Apply agreement, choose word order
- **Guarantee**: Output is always valid Esperanto

```python
# Example: Linearization is fully rule-based
def linearize(ast):
    words = []

    # Apply agreement rules
    if ast['subjekto']:
        noun = ast['subjekto']['kerno']
        for adj in ast['subjekto'].get('priskriboj', []):
            # Rule: Adjectives agree with noun in case and number
            adj['kazo'] = noun['kazo']
            adj['nombro'] = noun['nombro']
            words.append(build_word(adj))
        words.append(build_word(noun))

    # ... continue for verb, object, modifiers

    return ' '.join(words)
```

#### 5. Grammatical Affix Features
- **Function**: Encode grammatical endings as fixed vectors
- **Affixes**: -o, -a, -e, -i, -as, -is, -os, -us, -u, -n, -j
- **Implementation**: `register_buffer()` (frozen, no gradients)

```python
# Example: Grammatical features are frozen buffers
class GrammaticalFeatures(nn.Module):
    def __init__(self):
        super().__init__()

        # FROZEN - never trained
        self.register_buffer('ending_features', torch.tensor([
            [1, 0, 0, 0, 0, 0, 0, 0, 0, 0],  # -o (noun)
            [0, 1, 0, 0, 0, 0, 0, 0, 0, 0],  # -a (adjective)
            [0, 0, 1, 0, 0, 0, 0, 0, 0, 0],  # -e (adverb)
            # ... etc
        ]))
```

---

## What is Learned

### Learned Components (320K - 20M parameters)

#### 1. Root Embeddings (320K params)
- **Function**: Root ID -> Semantic Vector
- **Training**: Contrastive learning on sentence pairs
- **What it learns**: "hund" is similar to "kat" (both animals)

```python
# Example: Root embeddings are trained
class RootEmbeddings(nn.Module):
    def __init__(self, vocab_size=5000, embed_dim=64):
        super().__init__()

        # LEARNED - trained with gradients
        self.embeddings = nn.Embedding(vocab_size, embed_dim)

    def forward(self, root_ids):
        return self.embeddings(root_ids)
```

#### 2. Semantic Affix Embeddings (Future: ~1.5K params)
- **Function**: Affix ID -> Semantic Transformation Vector
- **Training**: Triplet loss on morphological pairs
- **What it learns**: `-et` means "small version of"

```python
# Example: Semantic affixes are learned
class SemanticAffixEmbeddings(nn.Module):
    def __init__(self, num_affixes=23, embed_dim=64):
        super().__init__()

        # LEARNED - semantic transformation
        self.embeddings = nn.Embedding(num_affixes, embed_dim)

        # Affixes: mal-, -et, -eg, -ul, -in, -ej, -il, etc.
```

#### 3. GNN Reasoner (1-20M params)
- **Function**: AST Graph -> Answer Embedding
- **Training**: Task-specific (Q&A, similarity, etc.)
- **What it learns**: Reasoning patterns over structured AST

```python
# Example: GNN layers are learned
class GNNReasoner(nn.Module):
    def __init__(self, node_dim=124, hidden_dim=256, num_layers=4):
        super().__init__()

        # LEARNED - reasoning patterns
        self.layers = nn.ModuleList([
            GATConv(node_dim if i == 0 else hidden_dim, hidden_dim)
            for i in range(num_layers)
        ])
```

#### 4. Retrieval Reranker (Future)
- **Function**: (Query, Document) -> Relevance Score
- **Training**: Contrastive on retrieval pairs
- **What it learns**: Semantic relevance beyond structural match

---

## The Gray Zone

Some components have both deterministic and learned aspects:

### Affix Semantics: Hybrid Approach

**Grammatical affixes** (deterministic):
- -o, -a, -e, -i (parts of speech)
- -as, -is, -os, -us, -u (tense/mood)
- -n (accusative)
- -j (plural)

**Semantic affixes** (learned):
- mal- (opposite)
- -et (diminutive)
- -eg (augmentative)
- -ul (person)
- -ej (place)
- -il (tool)

**Why hybrid?**
- Grammatical affixes have FIXED meanings defined by rules
- Semantic affixes have meanings that interact with context
- "malgranda" (small) vs "malpura" (dirty) - "mal" has different semantic effects

### Knowledge Base: External but Structured

**Deterministic aspects**:
- KB structure (entities, relations)
- Query matching (symbolic)
- Inference rules (if A implies B...)

**Learned aspects**:
- Entity embeddings (for soft matching)
- Relation embeddings (for generalization)
- Relevance scoring

---

## Implementation Patterns

### Pattern 1: Frozen Buffers for Deterministic Features

```python
class CompositionalEmbedding(nn.Module):
    def __init__(self):
        super().__init__()

        # LEARNED: Root semantics
        self.root_embeddings = nn.Embedding(5000, 64)

        # FROZEN: Grammatical features
        self.register_buffer('case_vectors', torch.tensor([
            [1, 0],  # nominative
            [0, 1],  # accusative
        ]))

        self.register_buffer('number_vectors', torch.tensor([
            [1, 0],  # singular
            [0, 1],  # plural
        ]))
```

### Pattern 2: No Gradients for Deterministic Processing

```python
def process_sentence(text):
    # Deterministic: no gradients
    with torch.no_grad():
        ast = parser.parse(text)
        features = extractor.extract(ast)

    # Learned: gradients flow here
    root_ids = get_root_ids(ast)
    embeddings = root_model(root_ids)  # gradient flows

    # Combine
    node_features = torch.cat([embeddings, features], dim=-1)

    return node_features
```

### Pattern 3: Separate Modules for Clear Boundaries

```python
# Symbolic modules (no nn.Parameters)
parser = Parser()           # Rules only
extractor = FeatureExtractor()  # Rules only
linearizer = Linearizer()   # Rules only

# Neural modules (nn.Parameters)
root_model = RootEmbeddings()   # Learned
reasoner = GNNReasoner()         # Learned

# Hybrid module (both)
embedding = CompositionalEmbedding()  # Learned + frozen buffers
```

---

## Benefits of This Approach

### 1. Parameter Efficiency

| Component | Traditional LLM | Klareco | Savings |
|-----------|----------------|---------|---------|
| Grammar | 50M+ params | 0 params | 100% |
| Morphology | 10M+ params | 0 params | 100% |
| Syntax | 30M+ params | 0 params | 100% |
| Semantics | 10M params | 320K params | 97% |
| **Total** | **100M+** | **320K-20M** | **80-99%** |

### 2. Perfect Grammatical Correctness

- Parser guarantees valid AST
- Linearizer guarantees valid Esperanto
- No grammatical hallucinations possible

### 3. Full Interpretability

Every decision can be traced:
1. **Parsing**: Which rules applied?
2. **Features**: What case/number/tense?
3. **Embeddings**: What roots are similar?
4. **Reasoning**: What attention patterns?
5. **Output**: Which rules generated text?

### 4. Data Efficiency

- Don't need to see "hundo kuras" 1000 times to learn agreement
- Don't need every irregular form (Esperanto has none!)
- Focus training data on semantic relationships

### 5. Robustness

- Deterministic components never fail unpredictably
- Errors are localized to learned components
- Easy to debug (check AST, check features, check embeddings)

---

## Summary Table

| Component | Type | Parameters | What It Does |
|-----------|------|------------|--------------|
| Parser | DETERMINISTIC | 0 | Text -> AST |
| Morphology Analyzer | DETERMINISTIC | 0 | Word -> Root + Affixes |
| Feature Extractor | DETERMINISTIC | 0 | AST -> Binary Features |
| Grammatical Affixes | DETERMINISTIC | 0 | Fixed one-hot features |
| Linearizer | DETERMINISTIC | 0 | AST -> Text |
| Root Embeddings | LEARNED | 320K | Semantic similarity |
| Semantic Affixes | LEARNED | ~1.5K | Meaning transformations |
| GNN Reasoner | LEARNED | 1-20M | Reasoning patterns |
| Retrieval Reranker | LEARNED | ~500K | Relevance scoring |

---

## Related Documentation

- [[Neuro-Symbolic-Architecture]] - How components integrate
- [[Compositional-Embeddings]] - Embedding architecture
- [[LLM-Architecture-Fundamentals]] - Traditional LLM comparison
- [[Semantic-Learning-Approaches]] - Broader AI context
- [[Embedding-Training-Strategies]] - Training approaches

---

*Last updated: December 2024*
