# AST-Aware Retriever Design

This document describes the **ideal design** for Klareco's AST-aware retrieval system. The key principle: **index by structure, not just roots**.

## Current Status

As of January 2026, the retriever achieves:
- **52% recall@10** on the Q&A benchmark
- **90% on grammar questions** (well-structured, explicit answers)
- **30-50% on factual/reasoning questions** (require inference or synonym expansion)

The key insight: **The AST annotations are underutilized if we're just doing root-bag matching. The structure IS the semantics in Esperanto.**

---

## The Core Problem: Scoring vs Indexing

### Current Approach (Root-Bag + Structural Scoring)

```
1. Index by roots:     fond → [doc1, doc2, doc3, ...]
                       esperant → [doc1, doc5, doc7, ...]

2. Intersect:          docs containing both → [doc1, ...]

3. Score by structure: Check role alignment as re-ranking step
```

**Problem**: We compute role alignment on ALL candidate documents. This is O(n) scoring after O(1) lookup.

### Ideal Approach: Index by Structure Directly

```
1. Index by predicate frame:   pred(fond, *, esperant) → [doc1, doc5]
                               pred(fond, zamenhof, *) → [doc1, doc3]

2. Direct lookup:              O(1) retrieval of structurally-matched docs

3. Light scoring:              Synonym weight, grammatical agreement
```

**The insight**: If we index predicate frames, not just roots, we get structural matching for FREE at retrieval time, not as a scoring step.

---

## Full Scoring Function

```
RelevanceScore = Σ(component_score × weight)

Components:
1. Predicate Frame Match × 3.0      - Direct pred(V,S,O) lookup
2. Role-Aligned Root Match × 2.0    - Roots in matching grammatical roles
3. Question Type Satisfaction × 2.0 - Answer in expected structural position
4. Typed Aliaj Match × 1.5          - Temporal/locative/manner sub-typing
5. Answer Type Match × 1.5          - Entity/abstraction/clause typing
6. Grammatical Agreement × 1.0      - Tense/case/number alignment
7. Embedded Clause Bonus × 1.0      - Answer in subordinate clause
8. Synonym Match × (source × chain) - Dictionary-weighted expansion
```

---

## Component 1: Predicate Frame Indexing (weight: 3.0)

### The Key Innovation

Instead of indexing individual roots, index **predicate triples**:

```
PREDICATE(verb, subject, object) → doc_ids
```

With wildcards for partial matching:

```
pred(fond, *, esperant)    → docs where fond has esperant as object
pred(fond, zamenhof, *)    → docs where zamenhof fonds something
pred(*, zamenhof, esperant) → docs where zamenhof does something to esperant
```

### Why This Matters

Query: "Kiu fondis Esperanton?"
Predicate: `pred(fond, ?, esperant)`

**With root-bag indexing:**
- "Zamenhof fondis Esperanton" → matches (fond ∩ esperant)
- "Esperanto fondis Zamenhofon" → ALSO matches! (same roots, wrong roles)
- Must score ALL candidates to distinguish

**With predicate indexing:**
- `pred(fond, *, esperant)` → Only returns docs where esperant is OBJECT
- "Esperanto fondis Zamenhofon" → indexed as `pred(fond, esperant, zamenhof)`
- Query for `pred(fond, *, esperant)` doesn't match it!

### Kuzu Schema for Predicate Index

```cypher
CREATE NODE TABLE Predicate (
    id INT64 PRIMARY KEY,
    verb STRING,
    subj STRING,      -- NULL means wildcard/open slot
    obj STRING,       -- NULL means wildcard/open slot
    doc_id INT64
)

CREATE INDEX pred_verb_obj ON Predicate(verb, obj)
CREATE INDEX pred_verb_subj ON Predicate(verb, subj)
CREATE INDEX pred_full ON Predicate(verb, subj, obj)
```

Query for "Kiu fondis Esperanton?":
```cypher
MATCH (p:Predicate)
WHERE p.verb = 'fond' AND p.obj = 'esperant'
RETURN p.doc_id, p.subj AS answer_candidate
```

---

## Component 2: Role-Aligned Root Match (weight: 2.0)

For documents not matched by predicate index (partial matches), score by role alignment:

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

---

## Component 3: Question Type Satisfaction (weight: 2.0)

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

---

## Component 4: Typed Aliaj Matching (weight: 1.5)

### The Problem with Flat `aliaj`

The `aliaj` bucket contains ALL modifiers:
- Temporal: "en 1905", "hieraŭ", "dum la milito"
- Locative: "en Varsovio", "sur la tablo"
- Manner: "rapide", "zorge", "per martelo"
- Causal: "pro tio", "ĉar li volis"

Currently we treat them all the same. But "Kiam?" questions need temporal, not locative!

### Sub-typing the Aliaj

The parser already provides signals:
- **Temporal**: prepositions `en`, `dum`, `post`, `antaŭ` + time expressions; adverbs with temporal roots
- **Locative**: prepositions `en`, `sur`, `ĉe`, `apud` + place expressions
- **Manner**: adverbs ending in `-e` with manner roots
- **Causal**: `ĉar`, `pro`, `tial`

### Typed Aliaj Index

```cypher
CREATE NODE TABLE TypedAliaj (
    id INT64 PRIMARY KEY,
    doc_id INT64,
    aliaj_type STRING,     -- 'temporal', 'locative', 'manner', 'causal'
    root STRING,           -- the content root
    full_phrase STRING     -- original text
)

CREATE INDEX aliaj_type_root ON TypedAliaj(aliaj_type, root)
```

Query for "Kiam fondiĝis Esperanto?":
```cypher
MATCH (p:Predicate), (a:TypedAliaj)
WHERE p.verb = 'fond' AND p.doc_id = a.doc_id
  AND a.aliaj_type = 'temporal'
RETURN p.doc_id, a.full_phrase AS when_answer
```

---

## Component 5: Answer Type Match (weight: 1.5)

### Question Words Are Typed

The question word tells us the SEMANTIC TYPE of expected answer:

| Question Word | Expected Type | Examples |
|---------------|---------------|----------|
| Kiu           | Entity (person/thing) | Zamenhof, la libro |
| Kio           | Thing/abstraction | lingvo, ideo |
| Kiam          | Time expression | 1887, hieraŭ |
| Kie           | Place expression | Varsovio, en la domo |
| Kiel          | Manner/method | rapide, per tradukado |
| Kiom          | Quantity | tri, multe |
| Kial          | Reason/cause | pro bezono, ĉar... |

### Type Detection in AST

The parser can identify:
- **Entities**: proper names (uppercase), nouns with articles
- **Abstractions**: nouns with `-ec-`, `-aĵ-` suffixes
- **Quantities**: numerals, `mult-`, `kelk-`
- **Clauses**: subordinate sentences with `ke`, `ĉar`

### Scoring by Type Match

```python
def answer_type_score(question_type, candidate_ast):
    expected = QUESTION_TO_TYPE[question_type]
    actual = classify_phrase_type(candidate_ast)

    if actual == expected:
        return 1.0
    elif is_compatible(actual, expected):
        return 0.5  # e.g., entity when expecting thing
    else:
        return 0.0
```

---

## Component 6: Grammatical Agreement (weight: 1.0)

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

---

## Component 7: Embedded Clause Handling (weight: 1.0)

### The Nested Clause Problem

```
"Li diris, ke Zamenhof fondis Esperanton."
      ↑ matrix       ↑ embedded clause
```

The answer to "Kiu fondis Esperanton?" is in the EMBEDDED clause, not the matrix.

### Clause-Level Predicate Indexing

Index predicates at ALL clause levels:

```
Doc: "Li diris, ke Zamenhof fondis Esperanton."

Indexed predicates:
  1. pred(dir, li, [ke-clause])           -- matrix
  2. pred(fond, zamenhof, esperant)       -- embedded
```

Both are indexed separately. Query for `pred(fond, *, esperant)` finds #2.

### Scoring Embedded Matches

When answer is in embedded clause:
- Direct match: +1.0 (embedded predicate matches query)
- Matrix verb provides context: +0.3 bonus if reporting verb (dir-, sciu-, kred-)

---

## Component 8: Synonym Handling

### The Two-Factor Model

```
weight = source_confidence × chain_discount
```

#### Factor 1: Source Confidence

| Source | Confidence | Rationale |
|--------|------------|-----------|
| ReVo dictionary | 1.0 | Human lexicographers confirmed equivalence |
| PIV | 1.0 | Authoritative Esperanto dictionary |
| Fundamento | 1.0 | Zamenhof's official definitions |
| Corpus co-occurrence | 0.6 | Statistical pattern - might be topical |
| Embedding similarity | 0.4 | Neural guess - often wrong |

#### Factor 2: Chain Discount

| Relationship | Discount | Rationale |
|--------------|----------|-----------|
| Direct (in dictionary) | × 1.0 | Lexicographer said so |
| 1-hop transitive | × 0.7 | Inferred: A=B, B=C ∴ A≈C |
| 2-hop transitive | × 0.5 | More inference, more drift |
| 3+ hop transitive | × 0.3 | Getting noisy |

#### Key Point

A ReVo-confirmed direct synonym scores **the same as an exact match** (1.0 × 1.0 = 1.0). The discount only applies to uncertain sources or transitive chains.

### Antonym Handling

```
(bon) ─[:ANTONYM]→ (mal·bon)
```

**Scoring:**
- Normal context: +0.3 (related but opposite)
- Negated context ("Kio NE estas bona?"): +0.8

---

## The Complete Retrieval Pipeline

### Stage 1: Query Analysis

```python
query_ast = parse(query)
question_type = classify_question(query_ast)
question_word_type = get_question_word_type(query_ast)  # NEW
predicate_frame = extract_predicate(query_ast)
open_slots = find_question_slots(query_ast)
expected_aliaj_type = question_type_to_aliaj(question_type)  # NEW
```

### Stage 2: Predicate-First Retrieval (NEW)

```python
# Direct predicate lookup - O(1)
candidates = predicate_index.query(
    verb=predicate_frame.verb,
    subj=predicate_frame.subj or WILDCARD,
    obj=predicate_frame.obj or WILDCARD,
)

# Expand with synonyms for verb
for syn in get_synonyms(predicate_frame.verb):
    candidates += predicate_index.query(verb=syn, ...)

# If predicate index returns enough, skip root intersection
if len(candidates) >= min_candidates:
    return candidates

# Fallback to root intersection for remaining
```

### Stage 3: Typed Aliaj Filtering (NEW)

```python
if question_type in [WHEN, WHERE, HOW]:
    expected_type = question_type_to_aliaj(question_type)
    candidates = filter_by_aliaj_type(candidates, expected_type)
```

### Stage 4: Structural Scoring

```python
def score_document(query_ast, doc_ast, question_type, question_word_type):
    score = 0.0

    # 1. Predicate frame match (already filtered, but score strength)
    score += 3.0 * predicate_match_strength(query_ast, doc_ast)

    # 2. Role-aligned matches
    score += 2.0 * role_alignment_score(query_ast, doc_ast)

    # 3. Question type satisfaction
    score += 2.0 * answer_position_score(question_type, doc_ast)

    # 4. Typed aliaj match (NEW)
    score += 1.5 * typed_aliaj_score(question_type, doc_ast)

    # 5. Answer type match (NEW)
    score += 1.5 * answer_type_score(question_word_type, doc_ast)

    # 6. Grammatical agreement
    score += 1.0 * grammatical_agreement(query_ast, doc_ast)

    # 7. Embedded clause bonus (NEW)
    score += 1.0 * embedded_clause_bonus(query_ast, doc_ast)

    return score
```

### Stage 5: Answer Extraction

```python
for doc in top_k_docs:
    # Find the slot that corresponds to the question's open slot
    answer_slot = find_filled_slot(doc.ast, query.open_slot)

    # Verify type matches question word type
    if type_matches(answer_slot, question_word_type):
        yield Answer(
            text=extract_text(answer_slot),
            doc_id=doc.id,
            role=answer_slot.role,
            clause_depth=answer_slot.clause_depth,  # NEW
            confidence=doc.score / max_score
        )
```

---

## Implementation Roadmap

### Phase 1: Predicate Frame Indexing
- [ ] Extract predicate triples from parsed corpus
- [ ] Create Kuzu schema for Predicate table
- [ ] Build indexes on (verb,obj), (verb,subj), (verb,subj,obj)
- [ ] Implement wildcard query support

### Phase 2: Typed Aliaj Indexing
- [ ] Classify aliaj by type in parser output
- [ ] Create TypedAliaj table in Kuzu
- [ ] Build indexes on (type, root)
- [ ] Integrate into retrieval pipeline

### Phase 3: Answer Type Classification
- [ ] Implement phrase type classifier (entity/abstraction/quantity/clause)
- [ ] Map question words to expected types
- [ ] Add type matching to scoring

### Phase 4: Embedded Clause Handling
- [ ] Index predicates at all clause levels
- [ ] Track clause depth in predicate index
- [ ] Add embedded clause scoring

### Phase 5: Context-Enhanced AST
- [ ] Implement coreference resolver (pronoun → antecedent)
- [ ] Add discourse relation detection (tamen, do, ĉar, etc.)
- [ ] Build topic chain tracker
- [ ] Index coreference and discourse relations in Kuzu
- [ ] Enrich retrieval with resolved references

### Phase 6: Integration & Tuning
- [ ] Combine all components
- [ ] Tune weights on validation set
- [ ] Benchmark against current system

---

## Why This Maximizes AST Value

| AST Feature | Current Usage | Enhanced Usage |
|-------------|---------------|----------------|
| Grammatical roles | Scoring only | **Indexing + Scoring** |
| Predicate structure | Not indexed | **Direct predicate index** |
| Aliaj content | Flat bag | **Typed sub-roles** |
| Question word | Type classification | **Answer type matching** |
| Clause nesting | Ignored | **Multi-level indexing** |
| Tempo/kazo/nombro | Scoring | Scoring (no change) |

**The key shift**: Move structural information from scoring-time to index-time. This gives us O(1) structural matching instead of O(n) re-ranking.

---

## Context-Enhanced AST Annotation

### The Opportunity

Currently, each sentence is parsed in isolation. But neighboring sentences provide context that could enrich the AST with additional deterministic information.

### What Context Can Capture (Deterministically)

#### 1. Coreference Resolution

```
Sentence 1: "Zamenhof kreis Esperanton."
Sentence 2: "Li publikigis ĝin en 1887."

Current AST for S2:
  subjekto: {pronomo: "li"}          ← WHO is "li"?
  objekto: {pronomo: "ĝin"}          ← WHAT is "ĝin"?

Context-Enhanced AST:
  subjekto: {pronomo: "li", referent: "zamenhof", source: "S1.subjekto"}
  objekto: {pronomo: "ĝin", referent: "esperant", source: "S1.objekto"}
```

**Why this is tractable**: Esperanto pronouns are explicit about gender/number:
- `li` = masculine singular → find nearest masculine noun
- `ŝi` = feminine singular → find nearest feminine noun
- `ĝi` = neuter singular → find nearest neuter noun (or thing)
- `ili` = plural → find nearest plural noun phrase

The accusative `-n` on `ĝin` tells us it's an object, further constraining resolution.

#### 2. Implicit Argument Recovery

```
"Esperanto estas facila. Lerni [??] ne postulas jarojn."

Context-Enhanced AST:
  verbo: "lern"
  objekto: {implicit: true, inferred: "esperant", source: "previous_subject"}
```

Esperanto's explicit accusative marking tells us when an object is "missing."

#### 3. Discourse Relation Annotation

Esperanto has explicit discourse markers that signal relationships:

| Marker | Relation | Example |
|--------|----------|---------|
| `tamen` | contrast | "Li estas riĉa. Tamen li ne estas feliĉa." |
| `do` | consequence | "Pluvis. Do ni restis hejme." |
| `ĉar` | cause | "Ni restis hejme, ĉar pluvis." |
| `tial` | result | "Pluvis; tial la tero estas malseka." |
| `sekve` | sequence | "Unue li vekiĝis. Sekve li matenmanĝis." |
| `cetere` | addition | "Li parolas Esperanton. Cetere, li konas la francan." |

```
Context-Enhanced AST:
  discourse_relation: "contrast"
  contrast_with: {sentence_id: previous, topic: "riĉa"}
```

#### 4. Topic Chain Tracking

Track what the discourse is "about" across sentences:

```
Document:
  S1: "Zamenhof naskiĝis en Bjalistoko."
  S2: "Li studis medicinon."
  S3: "Lia lingvo nomiĝas Esperanto."
  S4: "Esperanto havas 16 regulojn."

Topic chains:
  S1: topic_chain: ["zamenhof"]
  S2: topic_chain: ["zamenhof"]           ← "li" continues topic
  S3: topic_chain: ["zamenhof", "esperant"]  ← topic shift begins
  S4: topic_chain: ["esperant"]           ← new topic established
```

**Retrieval benefit**: For a query about Esperanto, S3 and S4 have higher topic relevance than S1-S2, even though S3 mentions Zamenhof.

### Kuzu Schema for Context-Enhanced AST

```cypher
-- Coreference annotations
CREATE NODE TABLE Coreference (
    id INT64 PRIMARY KEY,
    pronoun_doc_id INT64,      -- sentence containing the pronoun
    pronoun_role STRING,        -- 'subjekto', 'objekto', etc.
    referent_doc_id INT64,      -- sentence containing the antecedent
    referent_root STRING,       -- the resolved root
    confidence FLOAT            -- resolution confidence
)

-- Discourse relations
CREATE NODE TABLE DiscourseRelation (
    id INT64 PRIMARY KEY,
    source_doc_id INT64,
    target_doc_id INT64,
    relation_type STRING,       -- 'contrast', 'cause', 'sequence', etc.
    marker STRING               -- the discourse marker that signaled this
)

-- Topic chains
CREATE NODE TABLE TopicChain (
    id INT64 PRIMARY KEY,
    doc_id INT64,
    topic_roots STRING[],       -- ordered list of current topics
    topic_continuity FLOAT      -- how strongly this continues prev topic
)
```

### What Still Requires Deep Learning

Even with context-enhanced AST, some capabilities require learned models:

| Capability | Context-Enhanced AST | Still Need DL? |
|------------|---------------------|----------------|
| Coreference resolution | **Deterministic** (pronouns explicit) | No |
| Implicit arguments | **Mostly deterministic** | Minimal |
| Discourse relations | **Deterministic** (explicit markers) | No |
| Topic chain tracking | **Deterministic** | No |
| **World knowledge** | Cannot capture | **Yes** |
| **Semantic entailment** | Cannot capture | **Yes** |
| **Pragmatic relevance** | Cannot capture | **Yes** |
| **Connotation/register** | Cannot capture | **Yes** |

### Examples of DL-Only Capabilities

#### World Knowledge

```
Query: "Kiu inventis Esperanton?"
Doc: "Zamenhof publikigis la Unuan Libron en 1887."
```

The AST knows "publikigis" and "inventis" are different verbs. Only world knowledge connects "publikigi unuan libron" with "inventi lingvon."

#### Semantic Entailment

```
Query: "Ĉu Esperanto estas facila?"
Doc: "Infanoj lernas Esperanton en monatoj, ne jaroj."
```

The doc doesn't SAY Esperanto is easy—it provides evidence. Recognizing this requires inference beyond parsing.

#### Pragmatic Relevance

```
Query: "Kial Esperanto malsukcesis?"
Doc: "Esperanto havas milionojn da parolantoj tutmonde."
```

This document is *highly relevant* because it contradicts the query's presupposition. But structural matching sees no overlap.

### Implications for DL Component Design

With context-enhanced AST handling coreference, discourse, and topic chains, the DL component can focus on:

1. **Semantic Similarity Model** (~20M params)
   - Root/phrase similarity beyond morphology
   - "publikigi unuan libron" ≈ "inventi" in context of languages

2. **Entailment Classifier** (~10M params)
   - Does doc SUPPORT, CONTRADICT, or NEUTRAL to query?
   - Critical for factual/reasoning questions

3. **World Knowledge Probe** (optional, ~50M params)
   - Factual associations not in corpus
   - Could be distilled from larger model

**Key principle**: DL for reasoning, not for grammar or discourse structure.

---

## Open Questions

1. **Predicate index size**: How many triples? (~3x doc count?)
2. **Synonym expansion in predicates**: Expand verb, subj, obj, or all?
3. **Multi-predicate sentences**: Index all predicates or just main?
4. **Weight tuning**: How to optimize 8 component weights?
5. **Context window for coreference**: How many previous sentences to consider? (2-3 likely sufficient)
6. **Coreference confidence**: When is resolution ambiguous? (Multiple valid antecedents)

---

## References

- [Kuzu Inverted Index Implementation](../klareco/rag/kuzu_inverted_index.py)
- [Question Classifier](../klareco/rag/question_classifier.py)
- [Entity Recognizer](../klareco/rag/entity_recognizer.py)
- Issue #249: Improve retrieval recall
