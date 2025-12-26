# AST Enrichment Pipeline

**Purpose**: Define the staged model architecture where AST serves as "thought" accumulating semantic meaning.

**Issue**: #106

---

## Core Concept

The AST Enrichment Pipeline treats the Abstract Syntax Tree as a **thought** that passes between models, with each model reading existing annotations and writing new semantic slots.

### Key Insight

Instead of a single monolithic model that processes everything at once, we use a **staged pipeline** where:
1. Each stage is a small, focused model
2. Each stage is trained independently, then frozen
3. AST accumulates semantic annotations at each stage
4. Interpretation is possible at every step (#107)

---

## Pipeline Stages

```
┌─────────────────────────────────────────────────────────────┐
│                    STAGE 0: PARSER (Deterministic)           │
│                                                              │
│  Input: Raw text                                             │
│  Output: AST with structural annotations                     │
│                                                              │
│  Writes to AST:                                              │
│  ├── tipo, subjekto, verbo, objekto, aliaj                  │
│  ├── negita (negation flag)                                 │
│  ├── tempo (tense), modo (mood)                             │
│  ├── fraztipo (sentence type)                               │
│  ├── radiko, prefikso, sufiksoj (morphology)                │
│  └── kazo, nombro (case, number)                            │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                STAGE 1: SEMANTIC MODEL (~333K params)        │
│                                                              │
│  Reads: Structural AST                                       │
│  Learns: Content word meanings                               │
│                                                              │
│  Components:                                                 │
│  ├── Root embeddings: 5K roots × 64d = 320K                 │
│  ├── Affix embeddings: 50 affixes × 64d = 3.2K              │
│  ├── Correlative prefixes: 5 × 8d = 40                      │
│  └── Sentence pooling: ~10K                                  │
│                                                              │
│  Writes to AST 'semantic' slot:                             │
│  ├── word_embeddings: [64d per content word]                │
│  └── sentence_embedding: [64d pooled]                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ FREEZE Stage 1
┌─────────────────────────────────────────────────────────────┐
│              STAGE 2: GRAMMATICAL MODEL (~52K params)        │
│                                                              │
│  Reads: AST structural flags + 'semantic' slot              │
│  Learns: How grammatical features transform meaning          │
│                                                              │
│  Components (dedicated transforms):                          │
│  ├── Negation: 64×64 = 4K params                            │
│  ├── Tense (2 transforms): 2×64×64 = 8K params              │
│  ├── Mood (2 transforms): 2×64×64 = 8K params               │
│  ├── Sentence type (2): 2×64×64 = 8K params                 │
│  └── Direction: 64×64 = 4K params                           │
│                                                              │
│  Writes to AST 'grammatical' slot:                          │
│  ├── transformed_embedding: [64d after transforms]          │
│  ├── negation_effect: "reversal" | "scope_limit" | ...      │
│  ├── tense_effect: "past_reference" | "future_intent" | ... │
│  └── mood_effect: "factual" | "hypothetical" | "directive"  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ FREEZE Stage 2
┌─────────────────────────────────────────────────────────────┐
│              STAGE 3: DISCOURSE MODEL (~100K params)         │
│                                                              │
│  Reads: AST 'semantic' + 'grammatical' slots                │
│  Learns: Multi-sentence understanding                        │
│                                                              │
│  Components:                                                 │
│  ├── Coreference chain scorer                               │
│  ├── Discourse relation classifier                          │
│  └── Context aggregator                                      │
│                                                              │
│  Writes to AST 'discourse' slot:                            │
│  ├── context_embedding: [64d with discourse context]        │
│  ├── coref_chain_id: int (which entity chain)               │
│  ├── discourse_role: "claim" | "evidence" | "contrast"      │
│  └── paragraph_position: "topic" | "support" | "conclusion" │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ FREEZE Stage 3
┌─────────────────────────────────────────────────────────────┐
│              STAGE 4: REASONING CORE (20-100M params)        │
│                                                              │
│  Reads: All AST slots                                        │
│  Learns: AST-to-AST reasoning transformations                │
│                                                              │
│  Components:                                                 │
│  ├── Query understanding                                     │
│  ├── Evidence retrieval                                      │
│  ├── Reasoning chain construction                            │
│  └── Answer synthesis                                        │
│                                                              │
│  Writes to AST 'reasoning' slot:                            │
│  ├── answer_confidence: float                               │
│  ├── reasoning_chain: [step ASTs]                           │
│  ├── retrieved_evidence: [supporting ASTs]                  │
│  └── answer_ast: synthesized answer                          │
└─────────────────────────────────────────────────────────────┘
```

---

## AST Slot Structure

Each model reads from and writes to designated AST slots:

```python
{
    # ═══════════════════════════════════════════════════════════
    # STAGE 0: Deterministic (Parser)
    # ═══════════════════════════════════════════════════════════
    'tipo': 'frazo',
    'subjekto': {
        'tipo': 'vortgrupo',
        'kerno': {'radiko': 'hund', 'vortspeco': 'substantivo'},
    },
    'verbo': {
        'radiko': 'vid',
        'tempo': 'pasinteco',
        'modo': 'indikativo',
    },
    'objekto': {...},
    'negita': True,
    'fraztipo': 'aserto',

    # ═══════════════════════════════════════════════════════════
    # STAGE 1: Semantic Model output
    # ═══════════════════════════════════════════════════════════
    'semantic': {
        'word_embeddings': {
            'hund': [0.12, -0.34, ...],  # 64d
            'vid': [0.56, 0.23, ...],
        },
        'sentence_embedding': [0.08, -0.15, ...],  # 64d pooled
    },

    # ═══════════════════════════════════════════════════════════
    # STAGE 2: Grammatical Model output
    # ═══════════════════════════════════════════════════════════
    'grammatical': {
        'transformed_embedding': [-0.23, 0.45, ...],  # After negation + tense
        'applied_transforms': ['negation', 'past_tense'],
        'negation_effect': 'reversal',
        'tense_effect': 'past_reference',
    },

    # ═══════════════════════════════════════════════════════════
    # STAGE 3: Discourse Model output
    # ═══════════════════════════════════════════════════════════
    'discourse': {
        'context_embedding': [0.34, -0.12, ...],  # With paragraph context
        'coref_chain_id': 3,
        'coref_antecedent': 'Zamenhof',  # Resolved reference
        'discourse_role': 'evidence',
    },

    # ═══════════════════════════════════════════════════════════
    # STAGE 4: Reasoning Core output
    # ═══════════════════════════════════════════════════════════
    'reasoning': {
        'answer_confidence': 0.85,
        'reasoning_chain': [
            {'step': 'retrieve', 'evidence': [...]},
            {'step': 'combine', 'result': ...},
        ],
        'answer_text': 'Zamenhof naskiĝis en 1859.',
    },
}
```

---

## Training Strategy

### Staged Training (NOT Joint)

Each stage is trained independently:

1. **Train Stage 1**: Semantic model on definition similarity, co-occurrence
2. **Freeze Stage 1**: Lock weights, output word/sentence embeddings
3. **Train Stage 2**: Grammatical model on minimal pairs (same content, different grammar)
4. **Freeze Stage 2**: Lock weights, output transformed embeddings
5. **Train Stage 3**: Discourse model on document coherence, coreference
6. **Freeze Stage 3**: Lock weights, output discourse-contextualized embeddings
7. **Train Stage 4**: Reasoning core on Q&A data

### Why NOT Joint Training?

1. **Catastrophic forgetting**: Training Stage 3 could degrade Stage 1
2. **Clear objectives**: Each stage has focused success criteria
3. **Interpretability**: Can inspect intermediate representations
4. **Debugging**: Easy to identify which stage fails
5. **Modularity**: Improve one stage without affecting others

---

## Parameter Budget

| Stage | Components | Params | Cumulative |
|-------|------------|--------|------------|
| 0 | Parser | 0 | 0 |
| 1 | Semantic Model | ~333K | 333K |
| 2 | Grammatical Model | ~52K | 385K |
| 3 | Discourse Model | ~100K | 485K |
| **Total Pre-Reasoning** | | | **~485K** |
| 4 | Reasoning Core | 20-100M | 20-100M |

### Stage 2 Breakdown (Grammatical Model)

| Transform | Params | Issue |
|-----------|--------|-------|
| Negation | 4K | #78 |
| Tense (2 transforms) | 8K | #102 |
| Mood (2 transforms) | 8K | #103 |
| Sentence type (2) | 8K | #104 |
| Direction | 4K | #105 |
| Comparison | 4K | #108 |
| Aspect | 4K | #109 |
| Focus particles (4) | 8K | #110 |
| Evidentiality | 4K | #111 |
| Possessive | 4K | #112 |
| **Total** | **~52K** | |

Compare to BERT: 110M parameters (all learned, including grammar)

---

## Interpretability (#107)

The AST Thought Visualizer demo shows AST state after each stage:

```
$ klareco thought "La hundo ne vidis la katon."

═══════════════════════════════════════════════════════════════
STAGE 0: PARSER (deterministic)
═══════════════════════════════════════════════════════════════
  tipo: frazo
  subjekto: la hundo (substantivo)
  verbo: vidis (pasinteco, negita)
  objekto: la katon (substantivo, akuzativo)
  fraztipo: aserto

═══════════════════════════════════════════════════════════════
STAGE 1: SEMANTIC MODEL
═══════════════════════════════════════════════════════════════
  Semantic slot added:
    word_embeddings:
      hund: [animal cluster, domestic region]
      vid: [perception cluster, visual region]
      kat: [animal cluster, domestic region]
    sentence_embedding: [domestic-animal-visual-event region]

═══════════════════════════════════════════════════════════════
STAGE 2: GRAMMATICAL MODEL
═══════════════════════════════════════════════════════════════
  Grammatical slot added:
    Applied transforms:
      ✓ negation_transform (reversal effect)
      ✓ past_tense_transform (completed event)
    transformed_embedding: [negated-past-domestic-visual-event]
    Interpretation: "Past event of NOT seeing (negation reverses)"

═══════════════════════════════════════════════════════════════
STAGE 3: DISCOURSE MODEL (not yet trained)
═══════════════════════════════════════════════════════════════
  [Awaiting Stage 3 model]
```

---

## Success Criteria

### Stage 1 (Semantic)
- Root similarity accuracy > 85%
- Cluster separation > 0.03
- No embedding collapse

### Stage 2 (Grammatical)
- Negation discrimination: graded appropriately
- Tense ordering preserved
- Mood discrimination > 80%
- Sentence type classification > 95%

### Stage 3 (Discourse)
- Coreference chain coherence > 0.7
- Cross-document discrimination < 0.3

### Stage 4 (Reasoning)
- Q&A accuracy on benchmark TBD

---

## Related Documentation

- [[Training Plan v3|TRAINING_PLAN_V3.md]] - Implementation details
- [[Grammatical-Features-Semantic-Audit]] - What grammar has semantics
- [[Deterministic-vs-Learned-Boundaries]] - Architecture philosophy
- Issue #107 - Thought Visualizer Demo

---

*Created: December 2024*
