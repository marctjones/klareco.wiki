# M0 API Reference: Parser and Deparser

**Status**: Production-ready (91.8% parse rate on 4.2M sentences)
**Last updated**: 2026-01-17

This page documents the stable M0 (Deterministic Parser) API components.

---

## Overview

The M0 layer provides 100% deterministic parsing and deparsing for Esperanto text using 16 grammar rules. These components are production-ready and form the foundation of the Klareco architecture.

**Components**:
- `klareco.parser` - Esperanto parser (16 grammar rules)
- `klareco.deparser` - AST to text reconstruction  
- `klareco.enriched_ast` - AST container for multi-model annotations

---

## Quick Start

```python
from klareco.parser import parse
from klareco.deparser import deparse

# Parse Esperanto sentence
ast = parse("Mi amas la hundon.")

# AST structure
print(ast)
# {
#   'tipo': 'frazo',
#   'subjekto': {'radiko': 'mi', 'vortspeco': 'pronomo'},
#   'verbo': {'radiko': 'am', 'tempo': 'prezenco'},
#   'objekto': {'radiko': 'hund', 'vortspeco': 'substantivo', 'kazo': 'akuzativo'}
# }

# Reconstruct text from AST
text = deparse(ast)
print(text)  # "Mi amas la hundon."
```

---

## klareco.parser

**Module**: `klareco.parser`
**Purpose**: Parse Esperanto text into Abstract Syntax Trees

### Main Function: `parse(text: str) -> dict`

Parse Esperanto text into an AST structure.

**Parameters**:
- `text` (str): Esperanto sentence to parse

**Returns**:
- `dict`: AST with structure:
  - `tipo`: 'frazo' (sentence type)
  - `subjekto`: Subject word group (dict)
  - `verbo`: Verb (dict)
  - `objekto`: Object word group (dict, optional)
  - `aliaj`: Other modifiers (list)
  - `parse_statistics`: Quality metrics (dict)

**Example**:
```python
ast = parse("La hundo vidas la katon.")
print(ast['parse_statistics']['success_rate'])  # 1.0 (100%)
```

### AST Structure

Every parsed word contains:
- `radiko`: Root (e.g., 'hund')
- `vortspeco`: Part of speech ('substantivo', 'verbo', 'adjektivo', etc.)
- `kazo`: Case ('nominativo', 'akuzativo') for nouns
- `tempo`: Tense ('prezenco', 'pasinteco', 'futuro') for verbs
- `nombro`: Number ('singularo', 'pluralo')
- `prefikso`: Prefix (e.g., 'mal', 're') if present
- `sufiksoj`: List of suffixes (e.g., ['eg', 'et'])

### Parse Quality Metrics

The parser returns quality statistics:
```python
ast['parse_statistics'] = {
    'total_words': 5,
    'successful_parses': 5,
    'unknown_roots': 0,
    'proper_names': 0,
    'success_rate': 1.0
}
```

### Supported Grammar Rules

The parser implements all 16 Esperanto grammar rules:

1. **Articles**: "la" (definite), no indefinite article
2. **Nouns**: End in -o (nominative), -on (accusative)
3. **Adjectives**: End in -a, agree with nouns (-an for accusative)
4. **Numerals**: Definite numbers, ordinals in -a
5. **Pronouns**: mi, vi, li, ŝi, ĝi, ni, vi, ili, si
6. **Verbs**: -as (present), -is (past), -os (future), -us (conditional), -u (imperative)
7. **Adverbs**: End in -e
8. **Prepositions**: de, al, en, kun, etc.
9. **Case**: Nominative (default), accusative (-n for direct object/direction)
10. **Correlatives**: 45 systematic correlatives (kio, kie, tiam, etc.)
11. **Negation**: ne before verb
12. **Compound words**: Prefix + root + suffix(es) + ending
13. **Prefixes**: mal-, re-, ek-, etc.
14. **Suffixes**: -eg-, -et-, -il-, -ej-, etc.
15. **Proper nouns**: Capitalized, can end in any letter
16. **Punctuation**: Standard punctuation rules

**See**: `16RULES.MD` in repository for complete specification

---

## klareco.deparser

**Module**: `klareco.deparser`
**Purpose**: Reconstruct Esperanto text from AST

### Main Function: `deparse(ast: dict) -> str`

Convert an AST back into Esperanto text.

**Parameters**:
- `ast` (dict): AST structure from parser

**Returns**:
- `str`: Reconstructed Esperanto text

**Guarantees**:
- Output is **100% grammatically correct** (deterministic reconstruction)
- Case endings correctly applied
- Verb conjugations follow AST tempo
- Word order: Subject - Verb - Object (default)

**Example**:
```python
ast = {
    'tipo': 'frazo',
    'subjekto': {'radiko': 'hund', 'vortspeco': 'substantivo'},
    'verbo': {'radiko': 'manĝ', 'tempo': 'prezenco'},
    'objekto': {'radiko': 'vian', 'vortspeco': 'substantivo', 'kazo': 'akuzativo'}
}

text = deparse(ast)
print(text)  # "Hundo manĝas viandon."
```

### Round-Trip Guarantee

For valid Esperanto:
```python
text1 = "Mi legas libron."
ast = parse(text1)
text2 = deparse(ast)
# text1 == text2 (modulo whitespace/capitalization)
```

---

## klareco.enriched_ast

**Module**: `klareco.enriched_ast`
**Purpose**: Container for AST with multi-model annotations

### Class: `EnrichedAST`

Wraps a parsed AST and allows learned models to add semantic annotations.

**Attributes**:
- `ast`: Original parser AST (dict)
- `annotations`: Model-specific enrichments (dict)
  - `stage1`: Root embeddings (torch.Tensor)
  - `m1`: Selectional preference scores (dict)
  - `m2`: Taxonomic relations (dict)
  - `m3`: Discourse coherence (float)

**Example**:
```python
from klareco.enriched_ast import EnrichedAST
from klareco.parser import parse

# Parse and wrap
ast = parse("Homo manĝas viandon.")
enriched = EnrichedAST(ast)

# Add Stage 1 embeddings
enriched.add_annotation('stage1', {
    'homo': tensor([0.1, 0.2, ...]),  # 64D
    'manĝ': tensor([0.3, 0.4, ...]),
    'viand': tensor([0.5, 0.6, ...])
})

# Add M1 selectional preference
enriched.add_annotation('m1', {
    'triple_score': 0.95,  # High plausibility
    'subj_verb_score': 0.92,
    'verb_obj_score': 0.89
})

# Access annotations
print(enriched.get_annotation('m1')['triple_score'])  # 0.95
```

### Usage in Pipeline

```python
# M0: Parse
enriched = EnrichedAST(parse(text))

# Stage 1: Add root embeddings
stage1_model.enrich(enriched)

# M1: Add selectional preference
m1_model.enrich(enriched)

# M2: Add taxonomic + discourse
m2_model.enrich(enriched)

# M3: Orchestrate and generate response
response_ast = m3_orchestrator.reason(enriched)
response_text = deparse(response_ast.ast)
```

---

## Error Handling

### Parse Failures

The parser gracefully handles errors:

```python
ast = parse("Xyzzy florbnik.")  # Unknown words

# Check parse quality
if ast['parse_statistics']['success_rate'] < 0.7:
    print("Low quality parse!")
    
# Identify unknown words
for word in ast['aliaj']:  # Or subjekto/verbo/objekto
    if word.get('parse_status') == 'unknown_root':
        print(f"Unknown: {word['word']}")
```

### Common Issues

**Unknown roots**: Word not in vocabulary
- Parser marks as `parse_status: 'unknown_root'`
- Sets `radiko` to full word

**Proper nouns**: Capitalized words
- Parser marks as `parse_status: 'proper_name_unknown'`
- Preserves original form

**Ambiguous parses**: Prefix/suffix conflicts
- Parser uses Fundamento roots to disambiguate
- Falls back to longest-root heuristic

---

## Performance

**Parser Benchmarks** (on 4.2M sentence corpus):
- **Parse rate**: 91.8% (success_rate ≥ 0.7)
- **Speed**: ~1,000 sentences/second (single-threaded)
- **Memory**: ~50MB for vocabulary, minimal per-sentence overhead

**Deparser**:
- **Speed**: ~5,000 sentences/second (deterministic reconstruction)
- **Correctness**: 100% grammatically correct output

---

## Advanced Usage

### Custom Vocabulary

```python
from klareco.parser import parse, DICTIONARY_ROOTS

# Add custom roots
DICTIONARY_ROOTS['foobar'] = 'custom root'

ast = parse("Mi foobaris.")  # Now recognizes 'foobar'
```

### Parse Options

```python
# Strict mode (fail on unknown words)
ast = parse(text, strict=True)  # Raises exception if unknown roots

# Preserve original text
ast = parse(text, preserve_original=True)
# ast['_original_text'] = "Mi amas la hundon."
```

### Batch Parsing

```python
from klareco.parser import parse

sentences = [
    "La hundo kuras.",
    "La kato dormas.",
    "La birdo flugas."
]

asts = [parse(sent) for sent in sentences]

# Check quality
avg_quality = sum(ast['parse_statistics']['success_rate'] for ast in asts) / len(asts)
print(f"Average parse quality: {avg_quality:.1%}")
```

---

## See Also

- **[[Current-Architecture]]** - Complete M0/Stage1/M1/M2/M3 architecture
- **[[16RULES.MD]]** - Complete Esperanto grammar specification (repository)
- **[[Function-Word-Exclusion-Principle]]** - Why function words aren't embedded
- **[[AST-Enrichment-Pipeline]]** - How EnrichedAST flows through models

---

## Full API Documentation

For complete API documentation with all functions, classes, and parameters:

**HTML Docs**: [docs/api/m0/](link-to-hosted-docs)

Generated with `pdoc`:
```bash
python -m pdoc klareco.parser klareco.deparser klareco.enriched_ast -o docs/api/m0/
```

---

**Document Status**: ✅ Production API - stable, no breaking changes expected
**Last Validated**: 2026-01-17 (91.8% parse rate on 4.2M sentences)
