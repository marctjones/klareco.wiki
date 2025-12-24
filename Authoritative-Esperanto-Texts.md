# Authoritative Esperanto Texts

**For**: Klareco Wiki
**Audience**: Developers, ML engineers
**Purpose**: Catalog all canonical sources available for training, ranked by authority

---

## Overview

Unlike natural languages that evolved organically, Esperanto has a clear hierarchy of authoritative texts. This is a **massive advantage** for semantic training - we have definitional sources rather than just statistical patterns.

---

## Tier 1: Constitutional (Immutable)

### Fundamento de Esperanto (1905)

**Authority**: Absolute - declared "netuŝebla" (untouchable) by Zamenhof
**Location**: `data/raw/fundamento/fundamento_de_esperanto.txt`

| Component | Lines | Content | Training Use |
|-----------|-------|---------|--------------|
| Antaŭparolo | 110-370 | Declaration of immutability | Metadata |
| Gramatiko | 371-2071 | 16 grammar rules | Already in parser |
| Ekzercaro | 2072-5295 | 42 exercises | Gold-standard sentences |
| Universala Vortaro | 5296-11539 | ~2,600 roots (5 languages) | Primary semantic grounding |

**Training Priority**: HIGHEST
- Multi-lingual dictionary provides supervised semantic labels
- Ekzercaro provides authoritative usage examples
- Every corpus sentence should be traceable to Fundamento roots

See: [[Fundamento-de-Esperanto]]

---

## Tier 2: Zamenhof's Own Writings

### Fundamenta Krestomatio (1903)

**Authority**: High - Written/curated by Zamenhof as reading material
**Location**: `data/gutenberg_esperanto/08224_Fundamenta_Krestomatio.txt`

A reading anthology containing:
- Model texts for learners
- Early Esperanto literature
- Demonstrates canonical usage patterns

**Training Use**: High-confidence corpus for:
- Root usage in context
- Sentence structure patterns
- Style and register examples

### Dua Libro de l' Lingvo Internacia (1888)

**Authority**: High - Zamenhof's second book on Esperanto
**Location**: `data/gutenberg_esperanto/20006_Dua_Libro_de_l_Lingvo_Internacia.txt`

Early grammar explanations and vocabulary expansions.

**Training Use**: Historical context, early usage patterns

---

## Tier 3: Official Dictionaries

### Plena Vortaro de Esperanto (1930/1980)

**Authority**: High - Official Academy dictionary
**Location**: `data/grammar/plena_vortaro.txt` (2.3MB, 1980 edition with supplement)

Comprehensive monolingual Esperanto dictionary with:
- ~15,000 entries
- Definitions in Esperanto
- Usage examples

**Training Use**:
- Extended vocabulary beyond Fundamento
- Monolingual definitions (Esperanto → Esperanto)
- Usage examples

### ESPDIC (Modern Community Dictionary)

**Authority**: Medium - Community-maintained
**Location**: `data/corpora/espdic.txt` (~63K entries)
**License**: CC BY 3.0

English-Esperanto dictionary with modern vocabulary.

**Training Use**:
- OOV coverage
- Modern/technical terms
- Cross-lingual pairs

---

## Tier 4: Quality Corpora

### Wikipedia Esperanto

**Authority**: Medium - Community-written, variable quality
**Location**: Integrated in `data/corpus_enhanced_m1.jsonl`
**Size**: ~4M sentences

**Training Use**:
- Contrastive learning (same article = similar meaning)
- Factual content for RAG
- Modern usage patterns

### Project Gutenberg Esperanto

**Authority**: Medium-High - Edited translations and original works
**Location**: `data/gutenberg_esperanto/`

Available texts:
- `26359_Vivo_de_Zamenhof.txt` - Biography of Zamenhof
- `47855_Esperanta_sintakso.txt` - Esperanto syntax
- `57184_Dokumentoj_de_Esperanto.txt` - Historical documents
- Various translated literature

**Training Use**:
- Literary style
- Extended vocabulary
- Quality prose

### Literary Translations

**Authority**: Medium - Translator quality varies
**Location**: `data/corpora/`

- `la_hobito.txt` - The Hobbit
- `la_mastro_de_l_ringoj.txt` - Lord of the Rings
- Various other translations

**Training Use**:
- Extended vocabulary (fantasy terms, etc.)
- Long-form narrative
- Character dialogue

---

## Authority Hierarchy for Training

```
┌─────────────────────────────────────────────────────────────┐
│                    TIER 1: FUNDAMENTO                        │
│  Universala Vortaro (~2,600 roots) + Ekzercaro              │
│  Training weight: 10x (definitional, authoritative)          │
├─────────────────────────────────────────────────────────────┤
│                  TIER 2: ZAMENHOF WRITINGS                   │
│  Fundamenta Krestomatio, Dua Libro                          │
│  Training weight: 5x (author-curated, canonical)            │
├─────────────────────────────────────────────────────────────┤
│                 TIER 3: OFFICIAL DICTIONARIES                │
│  Plena Vortaro, ESPDIC                                      │
│  Training weight: 2x (official, reviewed)                   │
├─────────────────────────────────────────────────────────────┤
│                    TIER 4: QUALITY CORPORA                   │
│  Wikipedia, Gutenberg, Literary translations                 │
│  Training weight: 1x (community, variable quality)          │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Availability Summary

| Source | Entries/Sentences | Format | In Klareco |
|--------|-------------------|--------|------------|
| Fundamento UV | ~2,600 roots | 5-lang parallel | Yes |
| Fundamento Ekzercaro | ~500 sentences | Esperanto | Yes |
| Fundamenta Krestomatio | ~2,000 sentences | Esperanto | Yes |
| Plena Vortaro | ~15,000 entries | Eo definitions | Yes |
| ESPDIC | ~63,000 entries | EN-EO pairs | Yes |
| Wikipedia | ~4M sentences | Esperanto | Yes |
| Gutenberg | ~50K sentences | Esperanto | Yes |
| Tatoeba | ~270K pairs | EN-EO parallel | Yes |

---

## Training Data Pipeline

```
Phase 0: Fundamento Bootstrap
├── Extract Universala Vortaro → fundamento_roots.json
├── Parse Ekzercaro → ekzercaro_sentences.jsonl
└── Initialize embeddings with 5-lang semantic anchors

Phase 1: Dictionary Expansion
├── Parse Plena Vortaro → extended_roots.json
├── Parse ESPDIC → english_translations.json
└── Build OOV handling strategy

Phase 2: Corpus Training
├── Contrastive learning on Wikipedia (same article = similar)
├── Sentence embeddings from Gutenberg/Literary
└── Cross-lingual alignment with Tatoeba

Phase 3: Evaluation
├── Test on held-out Ekzercaro sentences
├── Root similarity accuracy
├── Affix transformation consistency
```

---

## Quality Signals

For each training example, track:

| Field | Values | Use |
|-------|--------|-----|
| `source_tier` | 1-4 | Weight in training |
| `author` | zamenhof/official/community | Confidence level |
| `has_fundamento_roots` | true/false | Groundable |
| `parse_rate` | 0.0-1.0 | Grammatical quality |

---

## Missing Resources (Future Work)

| Resource | Description | Availability |
|----------|-------------|--------------|
| PIV (Plena Ilustrita Vortaro) | Most comprehensive dictionary | Copyright restricted |
| ReVo (Reta Vortaro) | Online dictionary, XML format | Available, needs parser |
| Tekstaro | Large text corpus | Available online |

---

## Related Documentation

- [[Fundamento-de-Esperanto]] - Deep dive on the Fundamento
- [[Fundamento-Centered-Training]] - Training plan using these sources
- [[Corpus-Management]] - How we process and store corpora
- [[Embedding-Training-Strategies]] - Training approaches comparison

---

*Last updated: December 2024*
