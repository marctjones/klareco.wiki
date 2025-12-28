# AST-as-Thoughts: Klareco's Reasoning Architecture

This page explains how Klareco implements reasoning and chat capabilities using **Abstract Syntax Trees (ASTs) as the internal "thoughts"** of the model, maximizing symbolic processing while minimizing learned parameters.

## Core Concept: ASTs Are Thoughts

**Key Insight**: Instead of thinking in tokens (like traditional LLMs), Klareco thinks in **structured semantic representations** - ASTs that capture both grammatical structure and compositional meaning.

```
Traditional LLM Thoughts:        Klareco's Thoughts:
─────────────────────────        ───────────────────

Token: "La"                      AST: {
Token: "hund"                      tipo: "vortgrupo",
Token: "o"                         kerno: {
Token: "vid"                         radiko: "hund",
Token: "as"                          vortspeco: "substantivo",
Token: "..."                         kazo: "nominativo",
                                     numero: "singularo"
[Unstructured]                     },
[Opaque]                           priskriboj: [...]
[Grammar implicit in weights]    }

                                 [Structured]
                                 [Transparent]
                                 [Grammar explicit]
```

## Three Questions Answered

### 1. How Do We Implement Reasoning/Chat in AST-First Approach?

Reasoning and chat capabilities emerge from **transforming ASTs** rather than predicting tokens:

#### Single-Turn Reasoning (M1 Target)

```
┌─────────────────────────────────────────────────────────────┐
│                    SYMBOLIC PIPELINE                         │
├─────────────────────────────────────────────────────────────┤
│ Input Text: "Kiu estas Frodo?"                              │
│      ↓                                                       │
│ Parser (0 params) → AST_query                               │
│      {tipo: "frazo", verbo: "estas", subjekto: "Frodo"}     │
│      ↓                                                       │
│ Compositional Embeddings (640K params) → Enriched AST       │
│      [Add semantic vectors to each node]                    │
│      ↓                                                       │
│ RAG Retrieval (symbolic + 2M params) → Retrieved ASTs       │
│      AST_fact1: {subjekto: "Frodo", verbo: "estas",         │
│                  objekto: "hobito"}                          │
│      AST_fact2: {subjekto: "Frodo", verbo: "loĝas",         │
│                  objekto: "Shire"}                           │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│                 REASONING CORE (20-50M params)               │
├─────────────────────────────────────────────────────────────┤
│ Input: AST_query + [AST_fact1, AST_fact2, ...]              │
│                                                              │
│ Transformer Operating on AST Structures:                    │
│   - Self-attention across query + facts                     │
│   - Learn which facts answer which questions                │
│   - Learn how to compose multi-fact answers                 │
│   - Learn relevance ranking                                 │
│                                                              │
│ Output: AST_answer                                           │
│      {tipo: "frazo",                                         │
│       subjekto: {radiko: "Frodo", ...},                      │
│       verbo: {radiko: "est", tempo: "prezenco"},             │
│       objekto: {radiko: "hobit", ...}}                       │
└─────────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────────┐
│                    SYMBOLIC PIPELINE                         │
├─────────────────────────────────────────────────────────────┤
│ Deparser (0 params) → Text Output                           │
│      "Frodo estas hobito."                                  │
└─────────────────────────────────────────────────────────────┘
```

**What the reasoning core learns**:
- ✅ Question type recognition (from AST structure)
- ✅ Fact selection and ranking
- ✅ Multi-fact composition patterns
- ✅ Answer structure generation

**What it does NOT learn**:
- ❌ Grammar rules (already in AST)
- ❌ Word formation (compositional embeddings)
- ❌ Morphology (parser handles this)
- ❌ Token prediction (deparser is deterministic)

#### Multi-Turn Chat (M2 Target)

For chat, ASTs become **conversation state**:

```
Turn 1:
  User AST: "Kio estas via nomo?"
  Bot AST:  "Mia nomo estas Klareco."

Turn 2:
  User AST: "Kiu kreis vin?"
  [Conversation Context = AST History]
  ↓
┌──────────────────────────────────────────────────┐
│ Context Manager (5M params)                      │
│                                                  │
│ Stores: [AST_turn1_user, AST_turn1_bot]         │
│ Embeddings: [emb_t1_user, emb_t1_bot]           │
│                                                  │
│ For Turn 2:                                      │
│   - Retrieve relevant previous ASTs             │
│   - Resolve "vin" → "Klareco" (from context)    │
│   - Provide context to reasoning core           │
└──────────────────────────────────────────────────┘
  ↓
┌──────────────────────────────────────────────────┐
│ Reasoning Core with Cross-Attention (50-100M)   │
│                                                  │
│ Attends to:                                      │
│   1. Current query AST                          │
│   2. Previous conversation ASTs                 │
│   3. Retrieved fact ASTs                        │
│                                                  │
│ Generates: Answer AST (context-aware)           │
└──────────────────────────────────────────────────┘
```

**What multi-turn adds**:
- ✅ AST-based conversation memory
- ✅ Coreference resolution using AST structure
- ✅ Topic tracking across turns
- ✅ Cross-attention to conversation history

### 2. What Needs Deep Learning vs Symbolic?

Here's the complete breakdown:

#### 100% Symbolic (0 Learned Parameters)

**Parser** (klareco/parser.py:913)
```python
def parse(text: str) -> dict:
    """16 Esperanto rules → AST"""
    # Morphological analysis
    # - Decompose: prefikso + radiko + sufiksoj + finoj
    # - Apply case/number/tense rules

    # Syntactic analysis
    # - Find verb (vortspeco="verbo")
    # - Find subject (kazo="nominativo")
    # - Find object (kazo="akuzativo")

    return {
        "tipo": "frazo",
        "subjekto": {...},
        "verbo": {...},
        "objekto": {...},
        "aliaj": [...]
    }
```
- ✅ Grammar rules (16 rules, no exceptions)
- ✅ Morpheme decomposition (prefix/root/suffix/ending)
- ✅ Case/number/tense detection (deterministic from endings)
- ✅ Syntactic role assignment (case markers determine roles)

**Deparser** (AST → Text)
```python
def deparse(ast: dict) -> str:
    """Inverse of parser - reconstruct text from AST"""
    # Assemble words: prefix + root + suffix + ending
    # Order by syntactic structure
    # Apply agreement rules
    return text
```
- ✅ Word assembly from morphemes
- ✅ Text linearization from AST structure
- ✅ Agreement checking (adjective-noun, etc.)

**Grammar Checking**
```python
def check_grammar(ast: dict) -> bool:
    """Verify AST follows Esperanto rules"""
    # Check subject-verb agreement
    # Check case markers
    # Check word formation rules
    return is_valid
```

#### Minimal Learning (713K Parameters) ✅ TRAINED

**Compositional Embeddings** (klareco/embeddings/compositional.py)
```python
class CompositionalEmbedding:
    """Learn semantic meaning of morphemes"""
    root_embeddings: [11,121 × 64] = 712K params  # ✅ Trained
    affix_embeddings: [43 × 32] = 1.4K params     # ✅ Trained (prefix + suffix)
    # Endings are deterministic (grammar features)

    def embed_word(self, word_ast: dict) -> Tensor:
        # Compose: root + Σ(prefix × 0.3) + Σ(suffix × 0.2)
        return word_embedding  # 128d (64d root + 32d affixes + 32d grammar)
```
- ✅ Root meanings trained (synonym: 0.93, antonym: 0.83, hierarchy: 0.99)
- ✅ Affix semantics trained (mal- reverses meaning correctly)
- ✅ Compositional - generalizes to unseen combinations

**AST Encoder** (klareco/models/tree_lstm.py)
```python
class TreeLSTMEncoder:
    """Encode AST tree structure to fixed vector"""
    params: ~2M

    def encode(self, ast: dict) -> Tensor:
        # Process tree bottom-up
        # Combine child nodes according to structure
        return sentence_embedding  # 256d
```
- ✅ Learn to encode AST structure
- ✅ Preserve grammatical relationships
- ⚠️ Structure-aware (not bag-of-words)

#### Reasoning-Focused Learning (20-100M Parameters)

**Reasoning Core** (M1: 20-50M, M2: 50-100M)

This is the ONLY component that needs significant learned capacity:

```python
class ReasoningCore:
    """Transformer operating on AST representations"""

    # M1 Configuration (Single-Turn)
    layers: 12-16
    hidden_size: 512-768
    params: 20-50M

    def reason(self,
               query_ast: dict,
               retrieved_asts: List[dict]) -> dict:
        """
        Learn to:
        1. Identify which facts answer the question
        2. Compose multi-fact answers
        3. Handle different question types
        4. Rank answer candidates
        """
        # Encode all ASTs to embeddings
        query_emb = encode(query_ast)
        fact_embs = [encode(ast) for ast in retrieved_asts]

        # Transformer attention
        # - Learn which facts are relevant
        # - Learn how to compose them
        # - Learn answer structure patterns

        # Generate answer AST structure
        answer_ast = decode_to_ast(output_emb)
        return answer_ast
```

**What it learns**:
1. **Question Understanding**: "Kiu" (who) → expect person/entity answer
2. **Fact Selection**: Which retrieved ASTs contain the answer?
3. **Composition**: Combine facts: "Frodo estas hobito" + "Frodo portis Ringon" → complex answer
4. **Answer Structure**: Generate appropriate AST for response type
5. **Reasoning Patterns**: Cause/effect, comparison, negation, temporal reasoning

**What it does NOT learn**:
- ❌ Grammar (AST structure enforces correctness)
- ❌ Word formation (compositional embeddings handle this)
- ❌ Basic morphology (parser extracts this)

#### Optional: Hybrid Symbolic-Neural (Future M3)

**Symbolic Reasoner** (rule-based patterns)
```python
class SymbolicReasoner:
    """Rule-based reasoning patterns"""

    def apply_rule(self, query_ast: dict, facts: List[dict]) -> dict:
        if query_type == "definition":
            # Pattern: "Kio estas X?" → find "X estas Y"
            return find_definition_fact(facts)

        elif query_type == "property":
            # Pattern: "Kia estas X?" → find adjective facts
            return find_property_facts(facts)

        # ... more patterns
```

Could reduce learned parameters further by encoding common reasoning patterns symbolically!

### 3. How Do We Use ASTs as Information Flow?

ASTs are the **universal currency** - every stage produces and consumes them:

#### Complete AST-as-Thoughts Pipeline

```
┌─────────────────────────────────────────────────────────────┐
│ Stage 1: PERCEPTION (Text → Structured Thought)             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Input: "La kato vidis la hundon."                           │
│         ↓                                                    │
│ Parser: Deterministic transformation                        │
│         ↓                                                    │
│ AST_input = {                                                │
│   tipo: "frazo",                                             │
│   subjekto: {                                                │
│     tipo: "vortgrupo",                                       │
│     kerno: {radiko: "kat", vortspeco: "substantivo",         │
│             kazo: "nominativo", numero: "singularo"},        │
│     priskriboj: [{radiko: "la", vortspeco: "artikolo"}]      │
│   },                                                         │
│   verbo: {radiko: "vid", tempo: "pasinteco"},                │
│   objekto: {                                                 │
│     kerno: {radiko: "hund", kazo: "akuzativo"},              │
│     priskriboj: [...]                                        │
│   }                                                          │
│ }                                                            │
│                                                              │
│ → This AST is the first "thought"                           │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Stage 2: SEMANTIC ENRICHMENT (Add Meaning)                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Compositional Embeddings: Annotate AST with vectors        │
│                                                              │
│ AST_semantic = AST_input + {                                 │
│   subjekto.kerno.embedding: [0.23, -0.15, ...],  # 128d     │
│   verbo.embedding: [0.12, 0.45, ...],                        │
│   objekto.kerno.embedding: [-0.08, 0.31, ...]                │
│ }                                                            │
│                                                              │
│ → Thought now has both structure AND meaning                │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Stage 3: MEMORY RETRIEVAL (Find Relevant Thoughts)          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ RAG System: Find similar ASTs from corpus                   │
│                                                              │
│ Retrieved_ASTs = [                                           │
│   {tipo: "frazo",  # "Katoj estas mamuloj"                  │
│    subjekto: {radiko: "kat", numero: "pluralo"},             │
│    verbo: {radiko: "est"},                                   │
│    objekto: {radiko: "mamul"}},                              │
│                                                              │
│   {tipo: "frazo",  # "Hundoj estas amikoj de homoj"         │
│    subjekto: {radiko: "hund", ...},                          │
│    ...},                                                     │
│                                                              │
│   ... top-K most relevant ASTs                              │
│ ]                                                            │
│                                                              │
│ → Retrieved "memories" are also structured thoughts         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Stage 4: REASONING (Transform Thoughts → New Thought)       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Reasoning Core: Operate on query + retrieved ASTs           │
│                                                              │
│ Input Thoughts:                                              │
│   - AST_query (what user asked)                             │
│   - Retrieved_ASTs (relevant facts)                         │
│                                                              │
│ Attention Mechanism:                                         │
│   - Attend across all AST nodes                             │
│   - Learn which facts matter                                │
│   - Learn how to compose them                               │
│                                                              │
│ Output Thought:                                              │
│ AST_answer = {                                               │
│   tipo: "frazo",                                             │
│   subjekto: {radiko: "kat"},                                 │
│   verbo: {radiko: "est"},                                    │
│   objekto: {radiko: "mamul",                                 │
│             priskriboj: [{radiko: "malfrand", ...}]}         │
│ }                                                            │
│                                                              │
│ → Reasoning produces a NEW structured thought               │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Stage 5: EXPRESSION (Thought → Text)                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Deparser: Deterministic transformation                      │
│                                                              │
│ AST_answer → "Kato estas malfrapida mamulo."                │
│                                                              │
│ Grammar guaranteed correct (structure enforces it)          │
│                                                              │
│ → Final thought expressed as grammatical text               │
└─────────────────────────────────────────────────────────────┘
```

#### AST Annotation Strategy

Each AST node can carry multiple layers of information:

```python
word_ast = {
    # Layer 1: STRUCTURAL (from parser, 0 params)
    "radiko": "hund",
    "prefikso": None,
    "sufiksoj": [],
    "vortspeco": "substantivo",
    "kazo": "nominativo",
    "numero": "singularo",

    # Layer 2: SEMANTIC (from embeddings, ~500K params)
    "root_embedding": [...],      # 64d
    "composed_embedding": [...],  # 128d

    # Layer 3: CONTEXTUAL (from encoder, ~2M params)
    "sentence_context": [...],    # 256d (from TreeLSTM)

    # Layer 4: REASONING (from reasoning core, 20-100M params)
    "attention_weights": [...],   # Which facts this node attended to
    "selected_for_answer": True,  # Did reasoning choose this?

    # Layer 5: METADATA (for explainability, 0 params)
    "source": "Wikipedia:Hundoj",
    "confidence": 0.94,
    "reasoning_trace": [...]
}
```

**Key Advantage**: AST structure is preserved through ALL stages!

## Implementation Strategy

### M1: Single-Turn Reasoning (Minimal Learning)

**Learned Components**:
1. **Root Embeddings** (712K params) - ✅ Trained (Dec 2025), validated 5/5 tests
2. **Affix Embeddings** (1.4K params) - ✅ Trained (Dec 2025), mal- reversal works
3. **AST Encoder** (2M params) - ⚠️ Needs refactor to use enriched ASTs
4. **Reasoning Core** (20-50M params) - **TO BUILD**

**Architecture Refactor Needed** (Issue #133):
- Current Stage 1 outputs flat 128d vectors
- Need to output enriched ASTs with embeddings attached to nodes
- This enables later stages to use both structure AND semantics

**Training Approach**:
```python
# Training data: AST triples
training_data = [
    {
        "query_ast": parse("Kio estas hobito?"),
        "retrieved_asts": [
            parse("Hobito estas malgranda homo."),
            parse("Frodo estas hobito."),
            ...
        ],
        "answer_ast": parse("Hobito estas malgranda homo.")
    },
    ...
]

# Train reasoning core
for batch in training_data:
    # Encode all ASTs
    query_emb = encode(batch.query_ast)
    fact_embs = [encode(ast) for ast in batch.retrieved_asts]
    target_emb = encode(batch.answer_ast)

    # Reasoning core learns to select + compose
    pred_emb = reasoning_core(query_emb, fact_embs)

    # Loss: match target AST structure
    loss = ast_reconstruction_loss(pred_emb, target_emb)
```

**Key Insight**: Model learns **reasoning patterns** (which facts answer which questions), not grammar!

### M2: Multi-Turn Chat (Add Conversation State)

**Additional Learned Components**:
1. **Context Manager** (5M params) - Store/retrieve conversation ASTs
2. **Coreference Resolver** (1M params) - Map pronouns to AST nodes
3. **Dialog State Tracker** (2M params) - Track entities/topics
4. **Enhanced Reasoning Core** (50-100M params) - Cross-attention to history

**Training Approach**:
```python
# Training data: Multi-turn AST conversations
training_data = [
    {
        "turns": [
            {
                "user_ast": parse("Kiu estas Frodo?"),
                "bot_ast": parse("Frodo estas hobito.")
            },
            {
                "user_ast": parse("Kion li portis?"),  # "li" = Frodo
                "context_asts": [previous turns...],
                "resolved_ast": parse("Kion Frodo portis?"),  # resolved
                "bot_ast": parse("Frodo portis la Ringon.")
            }
        ]
    }
]

# Train with conversation context
for conversation in training_data:
    context = []
    for turn in conversation.turns:
        # Resolve coreferences using context ASTs
        resolved = coreference_resolver(turn.user_ast, context)

        # Reason with context
        answer = reasoning_core(
            resolved,
            retrieved_facts,
            conversation_context=context
        )

        # Update context
        context.append(turn.user_ast)
        context.append(answer)
```

## Advantages of AST-as-Thoughts

### 1. Explainability
Every transformation is visible:
```python
ast_trail = {
    "input": AST_query,
    "parsed_structure": {...},
    "semantic_enrichment": {...},
    "retrieved_memories": [...],
    "attention_weights": [...],
    "selected_facts": [...],
    "composed_answer": AST_answer,
    "linearized_text": "..."
}
```

### 2. Guaranteed Grammar
Cannot generate ungrammatical output:
- Parser enforces 16 rules on input
- Reasoning core operates on valid ASTs
- Deparser produces grammatical text from valid ASTs
- **Grammar errors are structurally impossible**

### 3. Compositional Generalization
ASTs enable zero-shot combinations:
```python
# Training: never saw "rehundejo"
ast_novel = {
    radiko: "hund",
    prefikso: "re",
    sufiksoj: ["ej"],
    vortspeco: "substantivo"
}

# Embedding: compose from known parts
embedding = (
    prefix_emb["re"] +      # "again"
    root_emb["hund"] +      # "dog"
    suffix_emb["ej"]        # "place for"
)
# → Correctly understands "dog place again" = "dog shelter again"
```

### 4. Efficient Learning
Focus ALL learned capacity on reasoning:
- Grammar: 0 params (symbolic)
- Morphology: 640K params (compositional)
- Syntax: 2M params (structure encoder)
- **Reasoning: 20-100M params (focused!)

Traditional LLM: 1B+ params for everything (grammar + reasoning)
Klareco: 22-102M params (97% on reasoning!)

### 5. Structured Attention
Reasoning core can attend to AST structure:
```python
# Attention can be grammatically informed
attention_weights = {
    "subjekto": 0.8,  # Who? → Focus on subject
    "objekto": 0.1,   # Not about object
    "verbo": 0.1      # Action less relevant
}
```

## Comparison: Token-Thoughts vs AST-Thoughts

| Aspect | Traditional LLM | Klareco |
|--------|----------------|---------|
| **Internal Representation** | Token embeddings | Annotated ASTs |
| **"Thinking" Process** | Token → Token → Token | AST → AST → AST |
| **Grammar** | Implicit (learned) | Explicit (structural) |
| **Explainability** | Opaque activations | Visible transformations |
| **Reasoning Focus** | ~20% of capacity | ~97% of capacity |
| **Compositionality** | Limited | Perfect (morpheme-level) |
| **Error Type** | Grammar + reasoning | Reasoning only |
| **Generalization** | Memorization-heavy | Structure-enabled |

## Open Questions for Discussion

1. **AST Representation for Neural Models**
   - Should reasoning core see linearized ASTs (S-expressions)?
   - Or graph structure directly (GNN)?
   - Or hybrid (tree-transformer)?

2. **Training Data Generation**
   - How to create AST-to-AST reasoning pairs at scale?
   - Synthetic generation from templates?
   - Parallel corpus with AST annotations?

3. **Reasoning Core Architecture**
   - Standard transformer on flattened ASTs?
   - Graph transformer on tree structure?
   - Custom architecture exploiting Esperanto regularity?

4. **Creativity vs Retrieval**
   - Can reasoning core learn to generate NOVEL AST structures?
   - Or always compose from retrieved components?
   - What's the boundary?

## See Also

- [[Klareco Development Milestones]] - M1 and M2 targets
- [[Klareco vs Traditional LLMs]] - Parameter efficiency comparison
- [[OLMo Reference Architecture]] - What traditional models learn
- [[Compositional Embeddings Theory]] - How morphemes compose

## Related Discussions

- [Discussion #19: M1 Reasoning Core Architecture Design](https://github.com/marctjones/klareco/discussions/19)
- [Discussion #18: M1 Training Data Strategy](https://github.com/marctjones/klareco/discussions/18)

---

## Current Implementation Status (December 2025)

### Stage 1 Complete: Compositional Embeddings

**Trained Models**:
| Model | Parameters | Status |
|-------|------------|--------|
| Root Embeddings | 11,121 × 64d = 712K | ✅ PASS |
| Affix Embeddings | 43 × 32d = 1.4K | ✅ PASS |
| **Total Stage 1** | **713K params** | ✅ COMPLETE |

**Validation Results** (5/5 PASS):
- Synonym similarity: 0.931 (target >0.6)
- Antonym discrimination: 0.827 (target >0.5)
- Hierarchy separation: 0.986 (target >0.8)
- Affix consistency: mal- reversed expected
- Retrieval: returns semantically related results

**FAISS Index Built**:
- 1,937,167 sentences indexed
- 128-dimensional compositional embeddings
- Location: `data/corpus_index_compositional/`

### Architectural Gap Identified

**Current State**: Stage 1 outputs **flat vectors**, not enriched ASTs.

```
Current Implementation (FLAT VECTORS):
Text → Parser → AST → CompositionalEmbedding.embed() → 128d vector
                                                          ↓
                                                    FAISS index
                                                    (just vectors)
```

**Target Architecture (ENRICHED ASTs)**:
```
Text → Parser → AST → Stage1Enricher → Enriched AST with embeddings
                                              ↓
                         AST node "hund" now has:
                         - root_embedding: [64d]
                         - composed_embedding: [128d]
                         - affix_features: {...}
```

**Why This Matters**:
1. **Transparency**: Enriched ASTs show what each stage computed
2. **Composability**: Later stages can use embeddings + structure
3. **Debugging**: Can inspect exactly what semantic info was added
4. **Universal decoder**: AST structure preserved for final linearization

### Issue Tracking

See GitHub issues:
- [#133: Refactor Stage 1 to output enriched ASTs](https://github.com/marctjones/klareco/issues/133)
- [#106: AST Enrichment Pipeline](https://github.com/marctjones/klareco/issues/106)
- [#132: Parser root splitting bugs](https://github.com/marctjones/klareco/issues/132)

### Next Steps

1. **Refactor Stage 1** (#133): Wrap embedding computation in `Stage1Enricher` class that returns annotated ASTs
2. **Define AST annotation schema**: Standard format for embedding annotations
3. **Update indexing**: Store enriched ASTs, not just vectors
4. **Build Stage 2**: Grammatical transforms operating on enriched ASTs

---

**Status**: Stage 1 complete, architectural refactor needed
**Last Updated**: December 2025
