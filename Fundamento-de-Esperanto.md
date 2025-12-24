# Fundamento de Esperanto

**For**: Klareco Wiki
**Audience**: Developers, ML engineers, Esperanto learners
**Purpose**: Document the Fundamento's unique role as the canonical source for Esperanto semantics

---

## Overview

The **Fundamento de Esperanto** (1905) is the untouchable constitutional document of the Esperanto language, authored by L. L. Zamenhof. It defines the complete grammatical and lexical foundation that all valid Esperanto must conform to.

**Location in Klareco**: `data/raw/fundamento/fundamento_de_esperanto.txt`

**Why It Matters for Klareco**: The Fundamento provides **authoritative semantic grounding** that corpus statistics alone cannot. Every root in the Universala Vortaro has a verified, multi-lingual definition - this is supervised semantic information that we can use to bootstrap root embeddings before contrastive training.

---

## Structure (11,539 lines)

### 1. Antaŭparolo (Foreword) - Lines 110-370

Zamenhof's declaration of the Fundamento's immutability:

> "La fundamento de Esperanto devas plej severe resti absolute senŝanĝa"
> (The foundation of Esperanto must most strictly remain absolutely unchanged)

This establishes that:
- These ~2,600 roots are **canonical semantic primitives**
- Their meanings are **definitionally fixed**, not subject to drift
- Any valid Esperanto word either uses these roots directly or derives from them

### 2. Fundamenta Gramatiko (16 Rules) - Lines 371-2071

The complete grammar of Esperanto in 16 rules. This is already implemented deterministically in Klareco's parser (`klareco/parser.py`).

Key rules relevant to training:
- Rule 2: Nouns end in `-o`, adjectives in `-a`, adverbs in `-e`
- Rule 6: Verbs: `-as` (present), `-is` (past), `-os` (future), `-us` (conditional), `-u` (imperative)
- Rule 12: Accusative marked with `-n`

**Training Implication**: These rules are 100% deterministic - we should NEVER try to learn them. They're implemented in the parser.

### 3. Ekzercaro (Exercises) - Lines 2072-5295

42 graduated exercises demonstrating canonical usage of roots and grammar. Written by Zamenhof himself, these are the **gold standard** for how roots should be used in context.

**Example** (Exercise 1):
```
La patro kaj la filo. La infano kaj la pomo. La bona patro. La alta tablo.
```

**Training Implication**: Parse these sentences to create high-confidence semantic training examples. Every sentence demonstrates Zamenhof's intended usage of roots.

### 4. Universala Vortaro (Dictionary) - Lines 5296-11539

~2,600 roots with translations in **five languages**:
- French (FR)
- English (EN)
- German (DE)
- Russian (RU)
- Polish (PL)

**Format** (OCR from Internet Archive):
```
aks' axe | axle | Achse | ось | oś
akv' eau | water | Wasser | вода | woda
am' aimer | love | lieben | любить | kochać
```

**Training Implication**: This is a **5-way parallel dictionary** providing cross-lingual semantic anchors. When 4/5 translations agree on a meaning, that's the meaning.

---

## Unique Value for Semantic Training

### 1. Definitional Authority (Not Statistical)

Traditional embeddings learn meaning from co-occurrence:
```
"dog" often appears near "bark", "pet", "walk" → semantic vector
```

The Fundamento provides **definitional meaning**:
```
hund' = chien | dog | Hund | собака | pies
```

This is not "what words appear nearby" but "what this root MEANS according to the language creator."

### 2. Multi-lingual Grounding

Each root has 5 translations providing **semantic triangulation**:

| Root | FR | EN | DE | RU | PL |
|------|----|----|----|----|----|
| bon' | bon | good | gut | хороший | dobry |
| bel' | beau | beautiful | schön | красивый | piękny |

If 4/5 translations converge on a meaning, we have high confidence.

### 3. Compositional Foundation

Zamenhof designed ~900 essential roots to cover the entire language through derivation. The Universala Vortaro expanded this to ~2,600 but maintains the compositional principle:

```
mal-bon-a = opposite + good + adj = bad
re-ven-i = again + come + verb = return
lern-ej-o = learn + place + noun = school
```

Every derived word's meaning is **predictable** from its components.

---

## Relationship to Other Authoritative Texts

| Text | Year | Content | Roots | Training Use |
|------|------|---------|-------|--------------|
| **Fundamento** | 1905 | Grammar + Dictionary | ~2,600 | Primary semantic grounding |
| Fundamenta Krestomatio | 1903 | Reading anthology | Uses Fundamento roots | Canonical usage examples |
| Plena Vortaro | 1930/1980 | Expanded dictionary | ~15,000 | Extended vocabulary |
| ESPDIC | Modern | Community dictionary | ~63,000 | OOV coverage |

---

## Data Extraction Strategy

### Phase 0: Parse Universala Vortaro

```python
# Extract structured vocabulary from Fundamento
{
    "aks": {
        "translations": {
            "fr": "axe",
            "en": "axle",
            "de": "Achse",
            "ru": "ось",
            "pl": "oś"
        },
        "line": 5302,
        "is_essential_900": true
    }
}
```

### Phase 1: Parse Ekzercaro

Extract all sentences as high-confidence training examples:
```python
{
    "text": "La bona patro amas la infanon.",
    "roots_used": ["bon", "patr", "am", "infan"],
    "source": "ekzercaro",
    "exercise": 3,
    "confidence": "authoritative"
}
```

### Phase 2: Cross-Reference with Corpus

For each Fundamento root, find corpus sentences using it:
```python
{
    "root": "am",
    "fundamento_meaning": {"fr": "aimer", "en": "love", ...},
    "corpus_sentences": [
        "Mi amas vin.",
        "La amo estas forta.",
        ...
    ]
}
```

---

## Implementation Files

| File | Purpose |
|------|---------|
| `data/raw/fundamento/fundamento_de_esperanto.txt` | Raw OCR text |
| `scripts/extract_fundamento_vocabulary.py` | Parse Universala Vortaro (TODO) |
| `scripts/parse_ekzercaro.py` | Extract exercise sentences (TODO) |
| `data/vocabularies/fundamento_roots.json` | Structured vocabulary (TODO) |

---

## Related Documentation

- [[Authoritative-Esperanto-Texts]] - Overview of all canonical sources
- [[Fundamento-Centered-Training]] - Training plan using these resources
- [[Esperanto-Grammar-Reference]] - The 16 rules in detail
- [[Compositional-Embeddings]] - How root embeddings work

---

*Last updated: December 2024*
