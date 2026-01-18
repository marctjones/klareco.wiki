# Authoritative Esperanto Texts

**For**: Klareco Wiki
**Audience**: Developers, ML engineers
**Purpose**: Catalog all canonical sources available for training, ranked by authority

---

## Overview

Unlike natural languages that evolved organically, Esperanto has a clear hierarchy of authoritative texts. This is a **massive advantage** for semantic training - we have definitional sources rather than just statistical patterns.

---

## Tier 0: Gold Standard Corpus (Acquired January 2026)

**Status**: ✅ **COMPLETE - 27,076 sentences extracted and validated**

### Acquisition Summary

- **Sources**: 6 authoritative files (4 literary, 2 grammar)
- **Total**: 3.95M characters cleaned and validated
- **Extracted**: 27,076 sentences with rich metadata
- **Parse Rate**: 94.7% average (excellent quality)
- **Quality**: All files verified with 12/12 Esperanto diacritics

### Sources Acquired

#### 1. PMEG v15.5 (2024) - Modern Authoritative Grammar

**Authority**: Highest (modern) - Bertilo Wennergren's complete grammar reference
**Location**: `data/cleaned/eo/tier0/pmeg.txt` (1.77M chars)
**Extracted**: `data/extracted/eo/tier0/grammar/pmeg_sentences.jsonl` (14,451 sentences)
**Parse Quality**: 100% parse rate
**Content Breakdown**: 17.7% examples, 82.3% explanations

**Training Use**:
- Gold-standard grammatical patterns
- Modern usage examples
- Edge case disambiguation
- Authoritative example/explanation pairs

#### 2. Lingvaj Respondoj (1889-1913) - Zamenhof's Grammar Q&A

**Authority**: Absolute - Zamenhof's definitive answers to usage questions
**Location**: `data/cleaned/eo/tier0/lingvaj_respondoj.txt` (1.08M chars)
**Extracted**: `data/extracted/eo/tier0/grammar/lingvaj_respondoj_sentences.jsonl` (5,276 sentences)
**Parse Quality**: 100% parse rate
**Content Breakdown**: 20.0% examples, 80.0% explanations

**Training Use**:
- Authoritative disambiguation of edge cases
- Historical linguistic authority
- Canonical interpretations of grammar rules
- Question-answer pairs for reasoning

#### 3. Ekzercaro (1894) - Zamenhof's Exercises

**Authority**: Constitutional - Part of Fundamento
**Location**: `data/cleaned/eo/tier0/ekzercaro.txt` (154K chars)
**Extracted**: `data/extracted/eo/tier0/literary/ekzercaro_sentences.jsonl` (673 sentences)
**Parse Quality**: 75% overall (90%+ after historical metadata section)

**Training Use**:
- Pedagogical examples demonstrating grammar rules
- Progressive difficulty levels
- Canonical sentence structures

#### 4. Fundamenta Krestomatio (1903) - Zamenhof's Literary Anthology

**Authority**: Constitutional - Zamenhof's curated model texts
**Location**: `data/cleaned/eo/tier0/krestomatio.txt` (734K chars)
**Source**: Project Gutenberg #8224
**Extracted**: `data/extracted/eo/tier0/literary/krestomatio_sentences.jsonl` (5,190 sentences)
**Parse Quality**: 96% parse rate
**Format Note**: Converted from x-notation to Unicode

**Training Use**:
- High-quality literary Esperanto
- Canonical usage patterns
- Poetry and prose examples
- Sophisticated language structures

#### 5. Alice in Wonderland (1910) - Early Literary Translation

**Authority**: High - E.L. Kearney's quality translation
**Location**: `data/cleaned/eo/tier0/alice.txt` (152K chars)
**Source**: Project Gutenberg #17482
**Extracted**: `data/extracted/eo/tier0/literary/alice_sentences.jsonl` (1,128 sentences)
**Parse Quality**: 100% parse rate

**Training Use**:
- Narrative structure
- Dialogue patterns
- Descriptive prose
- Character interactions

#### 6. Andersen Tales (1907) - Early Literary Translation

**Authority**: High - Quality translation of Andersen's fairy tales
**Location**: `data/cleaned/eo/tier0/andersen.txt` (50K chars)
**Source**: Project Gutenberg #27915
**Extracted**: `data/extracted/eo/tier0/literary/andersen_sentences.jsonl` (358 sentences)
**Parse Quality**: 97% parse rate

**Training Use**:
- Literary prose
- Fairy tale narrative style
- Story structure

### Metadata Structure

Each Tier 0 sentence includes comprehensive metadata:

```json
{
  "sentence": "Oni atentu, ke la nova uzmani ero de GE estas tute nebezon ata...",
  "source": "pmeg",
  "source_title": "Plena Manlibro de Esperanta Gramatiko",
  "author": "Bertilo Wennergren",
  "year": 2024,
  "tier": 0,
  "quality": "authoritative",
  "source_type": "grammar_reference",
  "sentence_type": "explanation",
  "sentence_id": 8742,
  "version": "15.5"
}
```

### Training Weights

Tier 0 sentences should receive higher weights in training:

- **Standard corpus**: weight = 1.0
- **Tier 0 corpus**: weight = 10.0
- **Fundamento Universala Vortaro**: weight = 100.0 (definitional)

### Usage Guidelines

**Parser Validation:**
- Tier 0 parse failures indicate parser bugs, not data quality issues
- Target: 100% parse rate on all Tier 0 sources
- Any failure on Tier 0 should trigger parser investigation

**Model Training:**
- High-weight samples for root embeddings
- Gold-standard semantic patterns for M1 selectional preferences
- Authoritative examples for disambiguation in M2/M3

**Test Suites:**
- All regression tests should use Tier 0 examples when available
- Tier 0 sentences serve as invariants (should always parse correctly)

### Pending Tier 0 Sources

#### Proverbaro Esperanta (1910)
**Status**: Acquisition script ready, not yet executed
**Expected**: 2,630 proverbs by Zamenhof
**Issue**: #520

#### PAG - Plena Analiza Gramatiko (1985)
**Status**: Acquired but needs OCR (0/12 diacritics due to special font encoding)
**Expected**: 1.4M chars when OCR complete
**Issue**: #523

#### Austrian National Library Collection
**Status**: Not yet explored (28,000+ digitized Esperanto items)
**Issue**: #522

### Related Issues

- #518 - Main Tier 0 tracking issue
- #517, #519, #524, #521 - Individual acquisition issues (all closed ✅)
- #520 - Proverbaro acquisition (pending)
- #523 - PAG OCR (pending)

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

**Status**: ✅ **ACQUIRED and EXTRACTED** (see Tier 0 section above)

**Authority**: High - Written/curated by Zamenhof as reading material
**Location**: `data/cleaned/eo/tier0/krestomatio.txt` (734K chars)
**Extracted**: 5,190 sentences in JSONL format
**Parse Quality**: 96% parse rate

A reading anthology containing:
- Model texts for learners
- Early Esperanto literature
- Poetry and prose
- Demonstrates canonical usage patterns

**Training Use**: High-confidence corpus for:
- Root usage in context
- Sentence structure patterns
- Literary style and register
- Sophisticated language constructions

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

| Source | Entries/Sentences | Format | Status | Tier |
|--------|-------------------|--------|--------|------|
| **Tier 0 Corpus** | **27,076 sentences** | **JSONL** | **✅ Extracted** | **0** |
| ├─ PMEG v15.5 | 14,451 sentences | JSONL | ✅ Extracted | 0 |
| ├─ Lingvaj Respondoj | 5,276 sentences | JSONL | ✅ Extracted | 0 |
| ├─ Ekzercaro | 673 sentences | JSONL | ✅ Extracted | 0 |
| ├─ Fundamenta Krestomatio | 5,190 sentences | JSONL | ✅ Extracted | 0 |
| ├─ Alice in Wonderland | 1,128 sentences | JSONL | ✅ Extracted | 1 |
| └─ Andersen Tales | 358 sentences | JSONL | ✅ Extracted | 1 |
| Fundamento UV | ~2,600 roots | 5-lang parallel | Yes | 1 |
| Plena Vortaro | ~15,000 entries | Eo definitions | Yes | 3 |
| ESPDIC | ~63,000 entries | EN-EO pairs | Yes | 3 |
| Wikipedia | ~4M sentences | Esperanto | Yes | 4 |
| Gutenberg (other) | ~50K sentences | Esperanto | Yes | 4 |
| Tatoeba | ~270K pairs | EN-EO parallel | Yes | 4 |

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

*Last updated: January 2026 - Tier 0 corpus acquisition complete (27,076 sentences)*
