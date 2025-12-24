# Deep Learning Models Reference

This page documents all deep learning models in Klareco, their architecture specifications, training data requirements, and current implementation status.

## Overview: Learned vs Symbolic Components

Klareco uses a **hybrid architecture** where symbolic processing handles grammar and deep learning handles semantic understanding and reasoning:

| Component | Type | Parameters | Purpose | Status |
|-----------|------|------------|---------|--------|
| **Parser** | Symbolic | 0 | Text → AST (16 Esperanto rules) | ✅ Complete |
| **Compositional Embeddings** | DL Model | 640K | Morpheme semantics | ✅ Complete |
| **AST Encoder (Tree-LSTM)** | DL Model | 2M | AST structure encoding | ✅ Complete |
| **Retrieval Reranker** | DL Model | ~1M | Semantic similarity scoring | 🚧 Training |
| **Reasoning Core (M1)** | DL Model | 20-50M | Single-turn Q&A reasoning | ❌ To Build |
| **Context Manager (M2)** | DL Model | 5M | Conversation state tracking | ❌ Future |
| **Coreference Resolver (M2)** | DL Model | 1M | Pronoun resolution | ❌ Future |
| **Enhanced Reasoning (M2)** | DL Model | 50-100M | Multi-turn chat reasoning | ❌ Future |

**Total Learned Parameters**:
- **M1**: 22-52M params (vs OLMo 1B's 1.18B)
- **M2**: 58-108M params (vs Llama 3.1 8B's 8.03B)

---

## Model 1: Compositional Embeddings

**Status**: ✅ Implemented and trained (klareco/embeddings/compositional.py)

### Architecture

Composes word embeddings from morpheme components using learned embeddings for semantic roots and affixes.

```python
class CompositionalEmbedding(nn.Module):
    """
    Embedding Dimensions:
    - Root: 64d (semantic meaning)
    - Prefix: 8d (modifier meaning)
    - Suffix: 8d (derivational meaning)
    - Ending: 8d (grammatical features, deterministic)

    Output: 128d word embedding
    """

    # Embedding tables
    root_embed: Embedding[10K × 64]     = 640,000 params
    prefix_embed: Embedding[61 × 8]     = 488 params
    suffix_embed: Embedding[38 × 8]     = 304 params
    ending_embed: Embedding[46 × 8]     = 368 params (deterministic features)

    # Composition layer (optional, for gated composition)
    gating_network: Linear[128 → 128]   = 16,512 params (if used)

    Total: ~640K-657K parameters
```

### Input/Output

**Input**: Word AST from parser
```python
word_ast = {
    "radiko": "hund",      # root
    "prefikso": "mal",     # prefix (optional)
    "sufiksoj": ["eg"],    # suffixes (list)
    "fino": "ojn",         # ending
    "vortspeco": "substantivo",
    "kazo": "akuzativo",
    "numero": "pluralo"
}
```

**Output**: Composed embedding vector
```python
word_embedding = compose(
    root_emb["hund"],      # 64d: dog semantics
    prefix_emb["mal"],     # 8d: opposite modifier
    suffix_emb["eg"],      # 8d: augmentative
    ending_features        # 8d: plural accusative (deterministic)
)
# → 128d vector for "malhundegojn" (huge anti-dogs, accusative plural)
```

### Training Data

**Source**: Parsed Esperanto corpus (5M sentences)

**Training Task**: Semantic similarity prediction using parallel EN-EO corpus
```python
training_example = {
    "eo_ast1": parse("La hundo kuras."),
    "eo_ast2": parse("Hundo rapide moviĝas."),
    "en_sentence1": "The dog runs.",
    "en_sentence2": "A dog moves quickly.",
    "similarity_label": 0.85  # High similarity (paraphrases)
}
```

**Data Volume**:
- Training pairs: ~200K pairs from Tatoeba
- Validation: ~30K pairs
- Test: ~40K pairs

**Training Objective**: Contrastive learning
```python
# Learn embeddings such that:
# similarity(emb1, emb2) ≈ similarity_oracle(en1, en2)

loss = mse_loss(
    cosine_similarity(embed(ast1), embed(ast2)),
    english_similarity(en1, en2)
)
```

### Current Performance

- ✅ Trained on 271K Tatoeba pairs
- ✅ Pearson correlation: ~0.65 (good semantic alignment)
- ✅ Generalizes to unseen morpheme combinations
- ✅ Vocabulary: 10K roots (covers 95%+ of corpus)

### Files

- **Code**: `klareco/embeddings/compositional.py`
- **Training**: `scripts/train_semantic_similarity.py`
- **Evaluation**: `scripts/evaluate_semantic_model.py`
- **Vocab**: `data/vocabularies/{root,prefix,suffix}_vocab.json`

---

## Model 2: AST Encoder (Tree-LSTM)

**Status**: ✅ Implemented and trained (klareco/models/tree_lstm.py)

### Architecture

Child-Sum Tree-LSTM that encodes entire AST structure into fixed-dimensional sentence embeddings.

```python
class TreeLSTMEncoder(nn.Module):
    """
    Encodes tree-structured ASTs bottom-up using Tree-LSTM.

    Dimensions:
    - Input: 128d (from compositional embeddings)
    - Hidden: 256d (LSTM hidden state)
    - Output: 256d (sentence embedding)
    """

    # Tree-LSTM Cell parameters
    W_i: Linear[128 → 256]      # Input gate: 32,768 params
    U_i: Linear[256 → 256]      # Input gate recurrent: 65,536 params

    W_f: Linear[128 → 256]      # Forget gate: 32,768 params
    U_f: Linear[256 → 256]      # Forget gate recurrent: 65,536 params

    W_o: Linear[128 → 256]      # Output gate: 32,768 params
    U_o: Linear[256 → 256]      # Output gate recurrent: 65,536 params

    W_u: Linear[128 → 256]      # Cell update: 32,768 params
    U_u: Linear[256 → 256]      # Cell update recurrent: 65,536 params

    Total: ~1.8M parameters
```

### Input/Output

**Input**: AST with compositional embeddings attached
```python
ast_with_embeddings = {
    "tipo": "frazo",
    "subjekto": {
        "tipo": "vorto",
        "radiko": "hund",
        "embedding": tensor([...])  # 128d from CompositionalEmbedding
    },
    "verbo": {
        "radiko": "kur",
        "embedding": tensor([...])
    },
    ...
}
```

**Output**: Fixed sentence embedding
```python
sentence_embedding = tree_lstm.encode(ast)
# → 256d vector capturing both structure and semantics
```

### Training Data

**Source**: Same 5M sentence corpus

**Training Task**: Semantic similarity (same as compositional embeddings)
```python
# Tree-LSTM trained jointly with compositional embeddings

# Encode full sentences
emb1 = tree_lstm(embed_all_words(ast1))  # 256d
emb2 = tree_lstm(embed_all_words(ast2))  # 256d

# Learn sentence-level similarity
loss = mse_loss(
    cosine_similarity(emb1, emb2),
    english_similarity(en1, en2)
)
```

**Data Volume**: Same 271K pairs as compositional embeddings

**Why Tree-LSTM?**
- Preserves AST structure (unlike bag-of-words)
- Captures grammatical relationships (subject-verb-object)
- Hierarchical composition matches Esperanto's structure

### Current Performance

- ✅ Trained jointly with compositional embeddings
- ✅ Accuracy: 98.7% on structure preservation
- ✅ Captures sentence-level semantics effectively
- ✅ Used in retrieval pipeline for semantic search

### Files

- **Code**: `klareco/models/tree_lstm.py`
- **Training**: Integrated in `scripts/train_semantic_similarity.py`
- **Usage**: `klareco/rag/retriever.py` (for semantic retrieval)

---

## Model 3: Retrieval Reranker

**Status**: 🚧 In training (semantic similarity model)

### Architecture

Lightweight model that scores how well a retrieved AST answers a query AST.

```python
class RetrievalReranker(nn.Module):
    """
    Scores (query_ast, candidate_ast) pairs for relevance.

    Architecture:
    - Encode query and candidate with Tree-LSTM (256d each)
    - Compute interaction features
    - Score with small MLP
    """

    # Tree-LSTM encoder (shared with AST Encoder)
    encoder: TreeLSTMEncoder  # 1.8M params (shared)

    # Interaction features
    interaction_mlp: Sequential(
        Linear[512 → 128],     # 65,536 params
        ReLU(),
        Dropout(0.1),
        Linear[128 → 1]        # 128 params
    )

    Total: ~1.9M parameters (mostly shared)
```

### Input/Output

**Input**: Query AST + Candidate AST
```python
query_ast = parse("Kiu estas Frodo?")
candidate_ast = parse("Frodo estas hobito.")
```

**Output**: Relevance score
```python
score = reranker.score(query_ast, candidate_ast)
# → scalar in [0, 1]: how well candidate answers query
```

### Training Data

**Source**: Question-Answer pairs from corpus

**Generation Strategy**:
1. **Explicit Q&A pairs**: From Tatoeba, if available
2. **Synthetic generation**:
   - Extract fact: "Frodo estas hobito"
   - Generate question: "Kiu estas Frodo?" (template)
   - Positive: (question, fact)
   - Negative: (question, random_fact)

```python
training_example = {
    "query_ast": parse("Kiu estas Frodo?"),
    "positive_ast": parse("Frodo estas hobito."),
    "negative_asts": [
        parse("Gandalf estas sorĉisto."),
        parse("La ĉielo estas blua."),
        ...
    ],
    "positive_score": 1.0,
    "negative_score": 0.0
}
```

**Data Volume** (Target):
- Training pairs: 50K-100K (query, positive, negatives)
- Validation: 10K pairs
- Test: 10K pairs

**Training Objective**: Contrastive ranking loss
```python
# Positive pairs should score higher than negatives
loss = max(0, margin + score(q, neg) - score(q, pos))
```

### Current Status

- 🚧 Using semantic similarity model as proxy
- ❌ Dedicated reranker not yet trained
- 🎯 Next: Generate Q&A pairs for fine-tuning

### Files

- **Code**: To be created in `klareco/models/reranker.py`
- **Training**: To be created in `scripts/train_reranker.py`

---

## Model 4: Reasoning Core (M1 - Single-Turn)

**Status**: ❌ To be implemented (CRITICAL PATH TO M1)

### Architecture

Small transformer that operates on AST-encoded representations to generate answer ASTs.

```python
class ReasoningCore(nn.Module):
    """
    Transformer-based reasoning over AST representations.

    Input: Query AST + Retrieved Fact ASTs
    Output: Answer AST

    M1 Configuration:
    - Layers: 12-16
    - Hidden size: 512-768
    - Attention heads: 8-12
    - FFN intermediate: 2048-3072
    """

    # Input encoding
    ast_encoder: TreeLSTMEncoder  # 1.8M params (shared)

    # Positional encoding (for fact sequence)
    positional_encoding: PositionalEncoding  # 0 params (sinusoidal)

    # Transformer layers (12 layers × 512 hidden)
    transformer: TransformerEncoder(
        layer_count=12,
        d_model=512,
        nhead=8,
        dim_feedforward=2048,
        dropout=0.1
    )
    # Per layer:
    #   - Self-attention: 4 × [512 × 512] = 1.05M params
    #   - FFN: [512 × 2048] + [2048 × 512] = 2.1M params
    #   - LayerNorm: ~1K params
    # Total per layer: ~3.15M params
    # 12 layers: 37.8M params

    # Output projection to AST structure
    ast_decoder: Sequential(
        Linear[512 → 256],     # 131,072 params
        ReLU(),
        Linear[256 → 512]      # 131,072 params
    )

    Total: ~40M parameters (20-50M range depending on config)
```

### Input/Output

**Input**: Query + Retrieved Context
```python
input_data = {
    "query_ast": parse("Kiu estas Frodo?"),
    "retrieved_asts": [
        parse("Frodo estas hobito."),           # Relevant fact
        parse("Frodo loĝas en la Shire."),      # Relevant fact
        parse("Hobito estas malgranda homo."),  # Context
        ...  # Top-K retrieved facts
    ]
}
```

**Output**: Answer AST
```python
answer_ast = reasoning_core(input_data)
# → {
#     "tipo": "frazo",
#     "subjekto": {"radiko": "Frodo"},
#     "verbo": {"radiko": "est", "tempo": "prezenco"},
#     "objekto": {"radiko": "hobit"}
# }
```

### Training Data Requirements

**Critical**: This is the key training data challenge for M1!

#### Option A: Synthetic Q&A Generation (Easiest)

Generate question-answer pairs from corpus using templates:

```python
# From fact: "Frodo estas hobito."
synthetic_examples = [
    {
        "fact_ast": parse("Frodo estas hobito."),
        "question_templates": [
            "Kiu estas {subject}?",      # Who is X?
            "Kio estas {subject}?",      # What is X?
            "Ĉu {subject} estas {object}?"  # Is X a Y?
        ],
        "generated_pairs": [
            {
                "query_ast": parse("Kiu estas Frodo?"),
                "answer_ast": parse("Frodo estas hobito."),
                "retrieved_context": [similar facts...]
            },
            ...
        ]
    }
]
```

**Question Templates** (Start with ~20-30 patterns):
- `Kiu estas X?` → Who is X?
- `Kio estas X?` → What is X?
- `Kie estas X?` → Where is X?
- `Kiam X-is?` → When did X happen?
- `Kial X?` → Why X?
- `Kiel X?` → How X?
- `Ĉu X estas Y?` → Is X a Y?
- `Kiom da X?` → How many X?

**Data Volume** (Target):
- Training: 100K-500K Q&A pairs (generated from corpus)
- Validation: 10K pairs
- Test: 10K pairs (human-curated if possible)

#### Option B: Parallel EN-EO Questions (Higher Quality)

Use existing English Q&A datasets, translate to Esperanto:

```python
# Start with SQuAD, Natural Questions, etc.
english_qa = {
    "context": "Frodo Baggins is a hobbit...",
    "question": "What is Frodo?",
    "answer": "A hobbit"
}

# Translate to Esperanto using Opus-MT
esperanto_qa = {
    "context_ast": parse("Frodo Baggins estas hobito..."),
    "query_ast": parse("Kio estas Frodo?"),
    "answer_ast": parse("Hobito")
}
```

**Sources**:
- SQuAD (translated): ~100K questions
- Natural Questions (filtered): ~50K
- TriviaQA (filtered): ~50K

**Challenge**: Translation quality, need verification

#### Option C: Human-Curated (Gold Standard)

Small high-quality dataset for evaluation:

```python
curated_examples = [
    {
        "query_ast": parse("Kiu portis la Ringon?"),
        "gold_answer_ast": parse("Frodo portis la Ringon."),
        "acceptable_variations": [...],
        "explanation": "Direct factual answer from corpus"
    },
    ...
]
```

**Data Volume**: 1K-5K human-verified examples for test set

### Training Objective

**Primary**: AST Reconstruction Loss

```python
def train_reasoning_core(model, data):
    for batch in data:
        # Encode query and retrieved facts
        query_repr = encode(batch.query_ast)
        fact_reprs = [encode(ast) for ast in batch.retrieved_asts]

        # Reasoning core generates answer representation
        pred_repr = model(query_repr, fact_reprs)

        # Decode to AST structure
        pred_ast = decode_to_ast(pred_repr)
        target_ast = batch.answer_ast

        # Loss: How well does predicted AST match target?
        loss = ast_structure_loss(pred_ast, target_ast)
        #   + semantic_similarity_loss(pred_repr, target_repr)

        loss.backward()
        optimizer.step()
```

**AST Structure Loss**:
- Match grammatical structure (subject, verb, object)
- Match morpheme composition (roots, affixes)
- Semantic similarity of embeddings

### Training Strategy

1. **Phase 1**: Pre-train on synthetic Q&A (100K pairs)
   - Learn basic question-answering patterns
   - Fast iteration, cheap to generate

2. **Phase 2**: Fine-tune on human-curated examples (5K pairs)
   - Improve quality on real questions
   - Fix edge cases

3. **Phase 3**: Instruction tuning
   - Follow specific instructions
   - Handle different answer formats

### Expected Performance

**Target** (to match OLMo-1B-Instruct):
- Simple factual Q&A: 75-80% accuracy
- Esperanto grammar: 100% (enforced by AST structure!)
- Citation accuracy: 95% (track source ASTs)

### Files (To Create)

- **Code**: `klareco/models/reasoning_core.py`
- **Training**: `scripts/train_reasoning_core.py`
- **Data Generation**: `scripts/generate_qa_pairs.py`
- **Evaluation**: `scripts/evaluate_reasoning.py`

---

## Model 5: Context Manager (M2 - Multi-Turn)

**Status**: ❌ Future (after M1)

### Architecture

Maintains conversation history as sequence of AST embeddings with attention-based context selection.

```python
class ConversationContextManager(nn.Module):
    """
    Tracks multi-turn conversation state using ASTs.

    M2 Configuration:
    - Context window: 10-50 turns
    - Hidden size: 512d
    - Parameters: ~5M
    """

    # AST encoder (shared)
    encoder: TreeLSTMEncoder  # 1.8M params (shared)

    # Context aggregation
    context_attention: MultiHeadAttention(
        embed_dim=512,
        num_heads=8
    )  # ~2M params

    # Turn-level transformer
    turn_encoder: TransformerEncoder(
        num_layers=4,
        d_model=512,
        nhead=8
    )  # ~2M params

    # Context summary
    summary_mlp: Sequential(
        Linear[512 → 256],
        ReLU(),
        Linear[256 → 512]
    )  # ~0.4M params

    Total: ~5M parameters
```

### Input/Output

**Input**: Conversation history + current query
```python
conversation = {
    "turns": [
        {
            "user_ast": parse("Kiu estas Frodo?"),
            "bot_ast": parse("Frodo estas hobito.")
        },
        {
            "user_ast": parse("Kie li loĝas?"),  # "li" = Frodo
            "bot_ast": None  # Current turn
        }
    ]
}
```

**Output**: Context representation for reasoning
```python
context = context_manager(conversation)
# → {
#     "context_embedding": tensor([...]),  # 512d
#     "relevant_turns": [0],  # Which turns are relevant?
#     "entities": {"Frodo": {...}},  # Tracked entities
#     "topic": "Frodo's properties"
# }
```

### Training Data Requirements

**Source**: Multi-turn Esperanto conversations

**Collection Strategy**:

1. **Synthetic Generation** (Easiest):
```python
# Generate multi-turn from single facts
facts = [
    "Frodo estas hobito.",
    "Frodo loĝas en la Shire.",
    "Frodo portis la Ringon."
]

synthetic_conversation = [
    ("Kiu estas Frodo?", "Frodo estas hobito."),
    ("Kie li loĝas?", "Li loĝas en la Shire."),
    ("Kion li portis?", "Li portis la Ringon.")
]
```

2. **Public Esperanto Forums**:
- Reddit r/Esperanto threads
- Telegram Esperanto groups (public)
- Lernu.net forums
- Discord Esperanto servers (with permission)

3. **GPT-4 Generation**:
```python
prompt = """
Generate a natural Esperanto conversation between two people discussing {topic}.
Use pronouns, maintain context, and create 5-10 turns.
Format: User: ... / Assistant: ...
"""
```

**Data Volume** (Target):
- Training: 10K-50K multi-turn conversations (5-10 turns each)
- Validation: 2K conversations
- Test: 2K conversations

**Quality Criteria**:
- Natural pronoun usage (li, ŝi, ĝi, tio)
- Topic consistency across turns
- Coreference chains (entity mentioned in turn 1, referred to in turn 5)

### Files (To Create)

- **Code**: `klareco/models/context_manager.py`
- **Training**: `scripts/train_context_manager.py`
- **Data Collection**: `scripts/collect_conversations.py`

---

## Model 6: Coreference Resolver (M2)

**Status**: ❌ Future (after M1)

### Architecture

Resolves pronouns to AST entities from conversation context.

```python
class CoreferenceResolver(nn.Module):
    """
    Maps pronouns (li, ŝi, ĝi, tio) to entities from context ASTs.

    M2 Configuration:
    - Parameters: ~1M
    """

    # Entity representation
    entity_encoder: Sequential(
        Linear[256 → 128],
        ReLU(),
        Linear[128 → 128]
    )  # ~0.5M params

    # Pronoun representation
    pronoun_encoder: Embedding[20 × 128]  # ~2.5K params

    # Matching network
    match_scorer: Bilinear(128, 128, 1)  # ~16K params

    # Context attention
    context_attention: MultiHeadAttention(
        embed_dim=256,
        num_heads=4
    )  # ~0.5M params

    Total: ~1M parameters
```

### Input/Output

**Input**: Pronoun AST + Context entities
```python
input_data = {
    "pronoun_ast": {
        "radiko": "li",  # He
        "vortspeco": "pronomo"
    },
    "context_entities": [
        {"radiko": "Frodo", "turn": 1, "role": "subjekto"},
        {"radiko": "Gandalf", "turn": 1, "role": "objekto"},
        ...
    ]
}
```

**Output**: Resolved entity
```python
resolved = coreference_resolver(input_data)
# → {
#     "entity": "Frodo",
#     "confidence": 0.94,
#     "reasoning": "Gender match (li=masculine), recency, salience"
# }
```

### Training Data Requirements

**Source**: Annotated conversations with coreference chains

**Format**:
```python
annotated_example = {
    "turns": [
        {
            "text": "Frodo estas hobito.",
            "ast": {...},
            "entities": {"Frodo": {"id": "e1", "gender": "masculine"}}
        },
        {
            "text": "Li loĝas en la Shire.",
            "ast": {...},
            "pronouns": {"li": {"refers_to": "e1"}},  # Annotation!
            "entities": {"Shire": {"id": "e2"}}
        }
    ]
}
```

**Data Volume** (Target):
- Training: 5K-10K annotated conversations
- Validation: 1K conversations
- Test: 1K conversations

**Annotation Strategy**:
- Semi-automatic: Detect pronouns, suggest resolutions, human verify
- Or use GPT-4 to generate pre-annotated synthetic data

### Files (To Create)

- **Code**: `klareco/models/coreference.py`
- **Training**: `scripts/train_coreference.py`
- **Annotation Tool**: `scripts/annotate_coreferences.py`

---

## Model 7: Enhanced Reasoning Core (M2)

**Status**: ❌ Future (after M1)

### Architecture

Extended version of M1 reasoning core with cross-attention to conversation context.

```python
class EnhancedReasoningCore(nn.Module):
    """
    M2 reasoning core with conversation awareness.

    M2 Configuration:
    - Layers: 16-20
    - Hidden size: 768-1024
    - Parameters: 50-100M
    """

    # Base reasoning (from M1)
    base_reasoning: ReasoningCore  # 20-50M params

    # Cross-attention to conversation context
    context_cross_attention: MultiHeadAttention(
        embed_dim=768,
        num_heads=12
    )  # ~7M params per layer × 4 layers = 28M params

    # Dialog-specific layers
    dialog_encoder: TransformerEncoder(
        num_layers=4,
        d_model=768,
        nhead=12
    )  # ~12M params

    Total: 50-100M parameters
```

### Training Data Requirements

Same as Context Manager (multi-turn conversations), but training objective focuses on generating contextually appropriate responses.

---

## Summary: Model Training Pipeline

### Phase 1: Foundation Models (✅ Complete)
1. ✅ Compositional Embeddings (640K params)
2. ✅ Tree-LSTM Encoder (2M params)
3. 🚧 Retrieval Reranker (1M params) - in progress

### Phase 2: M1 Single-Turn (🎯 Current Goal)
4. ❌ Reasoning Core (20-50M params) - **CRITICAL PATH**
   - Generate 100K-500K synthetic Q&A pairs
   - Train on factual question answering
   - Evaluate against OLMo-1B-Instruct

### Phase 3: M2 Multi-Turn (Future)
5. ❌ Context Manager (5M params)
6. ❌ Coreference Resolver (1M params)
7. ❌ Enhanced Reasoning Core (50-100M params)
   - Collect 10K-50K multi-turn conversations
   - Train on conversation data
   - Evaluate against Llama-3.1-8B-Instruct

---

## Training Data Summary

| Model | Training Data | Volume | Source | Status |
|-------|---------------|--------|--------|--------|
| **Compositional Embeddings** | EN-EO parallel pairs | 271K | Tatoeba | ✅ Complete |
| **Tree-LSTM Encoder** | Same as above | 271K | Tatoeba | ✅ Complete |
| **Retrieval Reranker** | Q&A pairs | 50K-100K | Generated | 🚧 In progress |
| **Reasoning Core (M1)** | Synthetic Q&A | 100K-500K | Templates | ❌ To create |
| **Context Manager (M2)** | Multi-turn conversations | 10K-50K | Forums/Synthetic | ❌ Future |
| **Coreference (M2)** | Annotated coreferences | 5K-10K | Annotated | ❌ Future |
| **Enhanced Reasoning (M2)** | Same as Context Manager | 10K-50K | Forums/Synthetic | ❌ Future |

---

## See Also

- [[AST-as-Thoughts-Architecture]] - How models work together
- [[Klareco Development Milestones]] - M1 and M2 roadmap
- [[Training Data Generation]] - How to create training data
- [[Model Training Guide]] - Training procedures and best practices

## Related Discussions

- [Discussion #19: M1 Reasoning Core Architecture Design](https://github.com/marctjones/klareco/discussions/19)
- [Discussion #18: M1 Training Data Strategy](https://github.com/marctjones/klareco/discussions/18)

---

**Last Updated**: December 2024
**Status**: Actively developing M1 Reasoning Core
