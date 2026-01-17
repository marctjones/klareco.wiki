# M0: Deterministic Parser and AST Layer

**Status**: ✅ Production-ready
**Parameters**: 0 (100% deterministic)
**Parse Rate**: 91.8% on 4.2M sentence corpus

---

## Overview

M0 is Klareco's **deterministic foundation layer** - a rule-based parser that converts Esperanto text into structured Abstract Syntax Trees (ASTs) using 16 hand-coded grammar rules. No learned parameters, 100% explainable.

**Key Insight**: Esperanto's perfectly regular grammar means we get parsing "for free" - no need to waste millions of parameters learning what 16 rules can do deterministically.

---

## Architecture

```
INPUT: "La hundo manĝas viandon"
    ↓
┌──────────────────────────────────┐
│   16 Esperanto Grammar Rules     │
│   (Deterministic)                │
└──────────────────────────────────┘
    ↓
AST: {
  tipo: "frazo",
  subjekto: {
    tipo: "vortgrupo",
    kerno: {radiko: "hund", vortspeco: "substantivo", ...},
    priskriboj: [{radiko: "la", ...}]
  },
  verbo: {radiko: "manĝ", tempo: "prezenco", ...},
  objekto: {radiko: "viand", kazo: "akuzativo", ...}
}
    ↓
OUTPUT: Structured AST ready for semantic models
```

---

## Components

### 1. Parser (`klareco/parser.py`)

**16 Hand-Coded Esperanto Grammar Rules**:
1. Subject-verb-object (SVO) word order
2. Accusative case marking (-n)
3. Adjective agreement
4. Correlative system
5. Noun phrases (determiner + adjectives + noun)
6. Verb phrases (tense/mood marking)
7. Prepositional phrases
8. Subordinate clauses (ke, ĉar, se, etc.)
9. Relative clauses (kiu, kiun, etc.)
10. Question formation
11. Negation (ne)
12. Coordination (kaj, aŭ, sed)
13. Adverbial modifiers
14. Compound word handling
15. Proper noun recognition
16. Number and date expressions

**Features**:
- Returns structured AST with explicit grammatical roles
- Handles multiple parse interpretations (ambiguity)
- Tracks parse quality per sentence
- Gracefully handles unknown roots

### 2. AST Structure

Each AST node contains:

**Sentence Level**:
- `tipo`: "frazo" (sentence type)
- `subjekto`: Subject phrase
- `verbo`: Main verb
- `objekto`: Direct object (if present)
- `aliaj`: Other modifiers, adverbs, prepositional phrases
- `parse_statistics`: Success rate, quality metrics

**Word Level**:
- `radiko`: Root (e.g., "hund" from "hundo")
- `prefikso`: Prefix (e.g., "mal", "re", "mis")
- `sufiksoj`: Suffixes (e.g., "ej" = place, "il" = tool)
- `vortspeco`: Part of speech (substantivo, verbo, adjektivo, etc.)
- `kazo`: Case (nominativo, akuzativo)
- `nombro`: Number (singularo, pluralo)
- `tempo`: Tense (for verbs: prezenco, preterito, futuro)
- `modo`: Mood (indikativo, imperativo, kondiĉa)

### 3. Morpheme Decomposition

Esperanto's agglutinative morphology is fully analyzed:

```
"rehundejo" →
  pre: "re" (again)
  radiko: "hund" (dog)
  sufikso: "ej" (place)
  vortspeco: "o" (noun)

Meaning: "dog place again" = "kennel (rebuilt)"
```

This compositionality is key to [[Compositional-Embeddings]].

### 4. Deparser (`klareco/deparser.py`)

**AST → Text Reconstruction**:
- Inverse of parser (deterministic)
- Guarantees grammatically perfect output
- Used for generation tasks
- Preserves all morphological information

**Example**:
```python
ast = parser.parse("La hundo manĝas")
text = deparser.deparse(ast)
# Result: "La hundo manĝas" (grammatically perfect)
```

---

## Performance

### Parse Statistics (4.2M Sentence Corpus)

- **Parse rate**: 91.8% (sentences with quality ≥ 0.7)
- **Perfect parses**: 78.4% (quality = 1.0)
- **Partial parses**: 13.4% (quality 0.7-0.99)
- **Failed parses**: 8.2% (quality < 0.7)

### Common Parse Failures

1. **Unknown roots** (5.1%): Neologisms, proper nouns, typos
2. **Complex nesting** (1.8%): Deep subordinate clause structures
3. **Non-standard grammar** (1.3%): Poetic inversions, colloquialisms

**Mitigation**: Proper noun registry, root vocabulary expansion (Tier 2-5)

---

## Why Deterministic Parsing?

### Traditional LLMs vs Klareco M0

| Aspect | Traditional LLM | Klareco M0 |
|--------|----------------|------------|
| **Grammar encoding** | Learned in weights | 16 explicit rules |
| **Parameters** | ~100M for grammar | 0 |
| **Parse explainability** | Opaque | 100% traceable |
| **Grammar correctness** | ~92% | 100% (by construction) |
| **Esperanto-specific** | No | Yes (optimal) |
| **Updateable** | Retrain needed | Edit rules |

**Key Advantage**: By making grammar deterministic, we can focus ALL learned parameters on semantics, not syntax.

---

## Integration with Semantic Models

M0 provides the **structured foundation** for all downstream models:

```
M0: Parser → AST
    ↓
Stage 1: Root Embeddings (semantic meaning for content words)
    ↓
M1: Selectional Preference (subject-verb-object plausibility)
    ↓
M2: Taxonomic + Discourse (relationships + coherence)
    ↓
M3: Orchestration (multi-model coordination)
```

**See**: [[AST-Enrichment-Pipeline]] for how models build on M0's ASTs

---

## Key Files

**Core Implementation**:
- `klareco/parser.py` - 16-rule parser
- `klareco/deparser.py` - AST → text
- `klareco/morphology.py` - Morpheme decomposition
- `klareco/ast_to_graph.py` - AST → PyG graph (for neural models)

**Data**:
- `data/merged_vocabulary.py` - Parser dictionary (MERGED_ROOTS)
- `data/proper_nouns_dynamic.json` - Dynamic proper noun registry

**Tests**:
- `tests/test_parser.py` - All 16 rules tested
- `tests/test_deparser.py` - Round-trip validation

---

## See Also

- **[[Current-Architecture]]** - Multi-model overview
- **[[Esperanto-Grammar-Reference]]** - Detailed grammar rules
- **[[AST-Enrichment-Pipeline]]** - How ASTs flow through stages
- **[[Compositional-Embeddings]]** - Stage 1 builds on M0's morpheme decomposition
- **[[Deterministic-vs-Learned-Boundaries]]** - Design philosophy
- Repository `CURRENT_PLAN.md` - Current development plan
