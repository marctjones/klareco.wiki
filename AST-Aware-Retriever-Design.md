# AST-Aware Retriever Design

This document describes the **ideal design** for Klareco's AST-aware retrieval system. It focuses on how to score document relevance using the full power of AST annotations, not just root-bag matching.

## Current Status

As of January 2026, the retriever achieves:
- **52% recall@10** on the Q&A benchmark
- **90% on grammar questions** (well-structured, explicit answers)
- **30-50% on factual/reasoning questions** (require inference or synonym expansion)

The key insight: **The AST annotations are underutilized if we're just doing root-bag matching. The structure IS the semantics in Esperanto.**

## Core Principle: Structure-Aware Scoring

Traditional retrieval treats documents as bags of terms. AST-aware retrieval should leverage:

1. **Grammatical roles** (subjekto, verbo, objekto, aliaj)
2. **Question type** (Kiu, Kio, Kiam, Kie, Kiel)
3. **Predicate frames** (verb + argument slots)
4. **Grammatical features** (tempo, kazo, nombro)

## Ideal Scoring Function

```
RelevanceScore = Σ(component_score × weight)

Components:
1. Predicate Match × 3.0         - Verb frame alignment
2. Role-Aligned Root Match × 2.0 - Roots in matching grammatical roles
3. Question Type Satisfaction × 2.0 - Answer structure matches expected
4. Grammatical Agreement × 1.0   - Tense/case/number alignment
5. Synonym Match × (source_confidence × chain_discount) - See synonym section
```

### 1. Predicate Match (weight: 3.0)

The verb is the semantic anchor. Match verb frames, not just roots:

```
Query:  fond(?, esperant)    # "Kiu fondis Esperanton?"
        ↑verb ↑subj ↑obj

Doc:    fond(zamenhof, esperant)  # "Zamenhof fondis Esperanton"
        ✓ verb matches
        ✓ object matches
        ? subject is the ANSWER (what we're looking for)
```

**Scoring logic:**
- Matching verb root: +1.0
- Each matching argument: +0.5
- Open slot (?) filled in doc: +0.5 (potential answer)

### 2. Role-Aligned Root Match (weight: 2.0)

Roots should match in corresponding grammatical roles:

```
Query AST:                    Document AST:
├─ subjekto: ?               ├─ subjekto: "zamenhof"    ← potential answer
├─ verbo: "fond"             ├─ verbo: "fond"           ✓ match
└─ objekto: "esperant"       └─ objekto: "esperant"     ✓ match
```

**Scoring matrix:**
| Query Role | Doc Role | Score |
|------------|----------|-------|
| SUBJ       | SUBJ     | 1.0   |
| VERB       | VERB     | 1.0   |
| OBJ        | OBJ      | 1.0   |
| SUBJ       | OBJ      | 0.3   | (role mismatch, still relevant)
| SUBJ       | ALIAJ    | 0.1   | (weak match)

### 3. Question Type Satisfaction (weight: 2.0)

Question type predicts expected answer structure:

| Question | Esperanto | Expected Answer Location |
|----------|-----------|--------------------------|
| WHO      | Kiu       | Entity in subjekto       |
| WHAT     | Kio       | Entity in subjekto/objekto|
| WHEN     | Kiam      | Temporal in aliaj        |
| WHERE    | Kie       | Locative in aliaj        |
| HOW      | Kiel      | Manner adverb in aliaj   |
| WHY      | Kial      | Causal clause            |

**Scoring:**
- Answer in expected position: +1.0
- Answer in non-expected position: +0.3

### 4. Grammatical Agreement (weight: 1.0)

Esperanto's explicit grammar provides agreement signals:

```
Query:  "Kiu fondIS Esperanton?"  (past tense)
        ↑ -is = pasinteco

Doc:    "Zamenhof fondIS..."      ✓ tempo match
vs:     "Ni fondOS asocion..."    ✗ futuro (wrong tense)
```

**Features to match:**
- **tempo**: pasinteco, prezenco, estonteco
- **kazo**: nominativo, akuzativo
- **nombro**: singularo, pluralo

### 5. Synonym-Expanded Match

**Key insight**: A dictionary-confirmed synonym IS the same meaning. The discount should come from uncertainty about the synonym relationship, not from the match itself.

See next section for full details.

---

## Handling Synonyms and Antonyms

The messy reality: documents may use different words for the same concepts.

### The Challenge

Query: "Kiu **fondis** Esperanton?"
Relevant doc might say: "Zamenhof **kreis** Esperanton" (used "kre" not "fond")

Both mean "created/founded" - semantically equivalent but lexically different. If a dictionary confirms they are synonyms, **this document is just as relevant as one using "fond"**.

### Synonym Graph Structure

Klareco uses a Kuzu graph database with explicit synonym relationships:

```
(fond) ─[:SYNONYM]→ (kre)
(fond) ─[:SYNONYM]→ (establ)
(kre)  ─[:SYNONYM]→ (far)  # transitive: fond→kre→far
```

### The Two-Factor Synonym Weight Model

Synonym match weight is determined by TWO independent factors:

```
weight = source_confidence × chain_discount
```

#### Factor 1: Source Confidence

How much do we trust that these words are truly synonymous?

| Source | Confidence | Rationale |
|--------|------------|-----------|
| ReVo dictionary | 1.0 | Human lexicographers confirmed equivalence |
| PIV | 1.0 | Authoritative Esperanto dictionary |
| Fundamento | 1.0 | Zamenhof's official definitions |
| Corpus co-occurrence | 0.6 | Statistical pattern - might be topical, not semantic |
| Embedding similarity | 0.4 | Neural guess - often wrong |

#### Factor 2: Chain Discount (Transitive Only)

How far did we traverse to infer the relationship?

| Relationship | Discount | Rationale |
|--------------|----------|-----------|
| Direct (in dictionary) | × 1.0 | Lexicographer said so |
| 1-hop transitive | × 0.7 | Inferred: A=B, B=C ∴ A≈C |
| 2-hop transitive | × 0.5 | More inference, more drift |
| 3+ hop transitive | × 0.3 | Getting noisy |

#### Combined Examples

| Synonym Relationship | Calculation | Final Weight |
|---------------------|-------------|--------------|
| fond→kre (ReVo direct) | 1.0 × 1.0 | **1.0** (full match!) |
| fond→kre (embedding) | 0.4 × 1.0 | 0.4 |
| fond→kre→far (ReVo chain) | 1.0 × 0.7 | 0.7 |
| fond→kre→far (embedding chain) | 0.4 × 0.7 | 0.28 |

**The key point**: A ReVo-confirmed direct synonym scores **the same as an exact match**. The human lexicographers already did the work of confirming semantic equivalence.

### Antonym Handling

Antonyms are structurally related but semantically opposite:

```
(bon) ─[:ANTONYM]→ (mal·bon)
(grand) ─[:ANTONYM]→ (mal·grand)
```

**Use cases for antonyms:**

1. **Negation queries**: "Kio NE estas bona?" → search for documents about "malbona"
2. **Contrast detection**: Document comparing X and NOT-X
3. **Definition questions**: "Kio estas malbona?" might be answered by "La malo de bona"

**Antonym scoring:**
- Direct antonym match (normal context): +0.3 (related but opposite)
- Direct antonym match (negated context): +0.8 (actually what we want)

Detection: Look for "ne" in the query AST modifying the relevant root.

---

## The Ideal Retrieval Pipeline

### Stage 1: Query Analysis

```python
query_ast = parse(query)
question_type = classify_question(query_ast)
predicate_frame = extract_predicate(query_ast)
open_slots = find_question_slots(query_ast)  # What we're looking for
```

### Stage 2: Candidate Retrieval

1. **Root index lookup**: O(1) lookup for each content root
2. **Synonym expansion**: Expand query roots via graph traversal
3. **Intersection**: Documents containing query roots (or synonyms)

### Stage 3: Structural Scoring

For each candidate document:

```python
def score_document(query_ast, doc_ast, question_type):
    score = 0.0

    # 1. Predicate match
    score += 3.0 * predicate_similarity(query_ast.verbo, doc_ast.verbo)

    # 2. Role-aligned matches
    for role in ['subjekto', 'objekto', 'aliaj']:
        score += 2.0 * role_match_score(query_ast[role], doc_ast[role])

    # 3. Question type satisfaction
    expected_position = question_type_to_position(question_type)
    if doc_has_content_in_position(doc_ast, expected_position):
        score += 2.0

    # 4. Grammatical agreement
    score += 1.0 * grammatical_agreement(query_ast, doc_ast)

    # 5. Synonym-expanded matches (already factored into role matches)

    return score
```

### Stage 4: Answer Extraction

For the top-ranked documents:

1. Identify the **filled slot** corresponding to the question's open slot
2. Extract the entity/phrase from that position
3. Return with provenance (doc_id, role, confidence)

---

## Why This Matters

### Current Approach (Root-Bag)
```
Query roots: {fond, esperant}
Doc roots:   {fond, esperant, zamenhof, lingv, ...}
Score = |intersection| / |query_roots| = 2/2 = 1.0
```
Problem: Ignores structure. "Esperanto fondis Zamenhofon" would score the same!

### Ideal Approach (Structure-Aware)
```
Query frame:  fond(?, esperant)
Doc frame:    fond(zamenhof, esperant)
Score = predicate_match + role_alignment + answer_position = high

vs.
Doc frame:    fond(esperant, zamenhof)  # Wrong! Esperanto didn't found Z.
Score = low (role mismatch)
```

---

## Implementation Roadmap

1. **Phase 1**: Extract predicate frames from ASTs (parser extension)
2. **Phase 2**: Build role-indexed retrieval (Kuzu schema update)
3. **Phase 3**: Implement structural scoring function
4. **Phase 4**: Integrate synonym graph with role-aware matching
5. **Phase 5**: Question type → expected position mapping

See Issue #249 for current progress.

---

## Open Questions

1. **How to weight partial predicate matches?** (verb matches but objects differ)
2. **Should we index by predicate frame directly?** (fond:esperant → doc_ids)
3. **How to handle complex sentences with multiple predicates?**
4. **Optimal synonym hop depth?** (2 hops seems right, 3+ gets noisy)

---

## References

- [Kuzu Inverted Index Implementation](../klareco/rag/kuzu_inverted_index.py)
- [Question Classifier](../klareco/rag/question_classifier.py)
- [Entity Recognizer](../klareco/rag/entity_recognizer.py)
- Issue #249: Improve retrieval recall
