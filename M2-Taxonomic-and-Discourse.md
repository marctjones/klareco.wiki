# M2: Taxonomic and Discourse Models

**Status**: ❌ TODO
**Parameters**: 40-50M total (10M taxonomic + 30-50M discourse)

---

## Overview

M2 consists of **two specialized models** for semantic relationships and passage coherence.

---

## M2.1: Taxonomic Model (10M params)

**Purpose**: Learn IS-A relationships (hypernyms/hyponyms)

**Example**:
- hundo IS-A besto (dog is-a animal)
- rozo IS-A floro (rose is-a flower)

**Training Data**: ReVo hypernyms + Fundamento

**Use Cases**:
- Query expansion ("besto" should retrieve "hundo", "kato")
- Semantic clustering
- Hierarchy-aware retrieval

**Issue**: #443

---

## M2.2: Discourse Coherence Model (30-50M params)

**Purpose**: Score passage coherence for retrieval reranking

**Training**:
- Positive: Adjacent sentences from same document
- Negative: Random sentence pairs

**Use Cases**:
- Retrieval reranking (coherent passages ranked higher)
- Multi-sentence understanding
- Context selection

**Issue**: #444

---

## Current Status

Both models are TODO - priority after fixing Stage 1 (#479) and M1 (#475).

---

## See Also

- **[[Current-Architecture]]** - Where M2 fits
- Issue #443 - Taxonomic Model
- Issue #444 - Discourse Model
