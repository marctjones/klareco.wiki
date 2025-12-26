# Grammatical Features: Semantic Audit

**Purpose**: Audit all grammatical features identified by the parser to determine which have semantic meaning that should be learned, versus purely structural features that can remain frozen.

**Key Insight**: We've been conflating "can be detected by rules" with "has no semantic content." Many features are **detected deterministically** but have **semantic effects that should be learned**.

---

## Audit Summary

| Feature | In AST? | Detection | Has Semantics? | Current Approach | Recommended |
|---------|---------|-----------|----------------|------------------|-------------|
| **Negation** | ✅ `negita` | Deterministic | ✅ Yes (scope, effect varies) | Deterministic flip | Learn transformation |
| **Tense** | ✅ `tempo` | Deterministic | ✅ Yes (temporal reference) | Frozen feature | Learn effect |
| **Mood** | ⚠️ Partial (`modo`/`tempo`) | Deterministic | ✅ Yes (modality) | Frozen/inconsistent | Learn effect |
| **Sentence Type** | ❌ Missing | Deterministic | ✅ Yes (illocutionary force) | Not captured | Add to AST, learn effect |
| **Case** | ✅ `kazo` | Deterministic | ⚠️ Partial (direction) | Frozen feature | Learn with prepositions |
| **Number** | ✅ `nombro` | Deterministic | ⚠️ Minor | Frozen feature | Keep frozen |
| **Part of Speech** | ✅ `vortspeco` | Deterministic | ❌ No | Frozen feature | Keep frozen |
| **Correlative prefix** | ❌ Missing | Deterministic | ✅ Yes (quantification) | Whole word excluded | Decompose, learn prefixes |
| **Correlative suffix** | ❌ Missing | Deterministic | ⚠️ Minor | Whole word excluded | Decompose |
| **Participle tense** | ⚠️ In suffixes | Deterministic | ✅ Yes (temporal) | Suffix list | Extract explicitly |
| **Participle voice** | ⚠️ In suffixes | Deterministic | ⚠️ Minor | Suffix list | Extract explicitly |
| **Affixes** | ✅ `prefikso`, `sufiksoj` | Deterministic | ✅ Yes | Learn embeddings | Already learned |
| **Semantic role** | ✅ Implicit via case | Deterministic | ⚠️ Derived | AST structure | Already captured |

---

## Detailed Analysis

### 1. Negation (`negita`)

**Currently in AST**: Yes (lines 964-965, 1039-1047)
```python
ast["negita"] = True  # On verb
sentence_ast["negita"] = has_ne or has_negative_correlative  # On sentence
```

**Semantic content**: HIGH
- Scope ambiguity: "Mi ne vidis ĉiujn" (didn't see all vs saw none)
- Not always "opposite": "ne blua" = some other color
- Litotes: "ne malbone" ≠ "bone"
- Presupposition preservation

**Current approach**: Deterministic embedding flip (wrong)
**Recommended**: Detect deterministically, learn transformation

**Issue**: #78 (needs update)

---

### 2. Tense (`tempo`)

**Currently in AST**: Yes (lines 67-70)
```python
"as": {"vortspeco": "verbo", "tempo": "prezenco"},
"is": {"vortspeco": "verbo", "tempo": "pasinteco"},
"os": {"vortspeco": "verbo", "tempo": "futuro"},
"us": {"vortspeco": "verbo", "tempo": "kondiĉa"},  # Actually mood!
```

**Semantic content**: HIGH
- Past: Completed, historical
- Present: Ongoing, habitual, current
- Future: Prediction, intention, uncertainty

**Current approach**: Frozen one-hot feature
**Recommended**: Detect deterministically, learn effect on sentence embedding

**Issue**: NEW - needs creation

---

### 3. Mood (`modo` / conflated with `tempo`)

**Currently in AST**: INCONSISTENT
```python
"us": {"vortspeco": "verbo", "tempo": "kondiĉa"},  # Uses 'tempo' but it's mood!
"u": {"vortspeco": "verbo", "modo": "imperativo"},
"i": {"vortspeco": "verbo", "modo": "infinitivo"},
```

**Semantic content**: HIGH
- Indicative: Asserts reality
- Conditional (-us): Hypothetical, counterfactual
- Imperative (-u): Directive, wish
- Infinitive (-i): Non-finite, potential

**Current approach**: Inconsistent (sometimes `tempo`, sometimes `modo`)
**Recommended**:
1. Fix AST structure (separate `tempo` and `modo`)
2. Learn effect on sentence embedding

**Issue**: #91 (structural), NEW (semantic)

---

### 4. Sentence Type

**Currently in AST**: ❌ MISSING

**How to detect**:
- Question: `?` punctuation, `ĉu` particle, ki- correlatives
- Command: `!` punctuation, imperative mood (-u)
- Statement: Default

**Semantic content**: HIGH
- Questions seek information (uncertainty)
- Commands express desire for action
- Statements assert truth claims

**Current approach**: Not captured at all
**Recommended**: Add `fraztipo` to sentence AST, learn effect

**Issue**: #87 (detection), NEW (semantic)

---

### 5. Case (`kazo`)

**Currently in AST**: Yes (lines 604-606)
```python
if remaining_word.endswith('n'):
    ast["kazo"] = "akuzativo"
```

**Semantic content**: PARTIAL
- Grammatically: Subject vs object (low semantic value)
- With prepositions: Direction vs location (HIGH semantic value)
  - "en la domon" (into the house) vs "en la domo" (in the house)

**Current approach**: Frozen feature
**Recommended**: Learn interaction with prepositions for motion/location

**Issue**: NEW - accusative+preposition semantics

---

### 6. Number (`nombro`)

**Currently in AST**: Yes (lines 610-612)
```python
if remaining_word.endswith('j'):
    ast["nombro"] = "pluralo"
```

**Semantic content**: LOW
- Grammatical agreement mostly
- Some semantic: "la kato" vs "la katoj" = different referents

**Current approach**: Frozen feature
**Recommended**: Keep frozen - minimal semantic content

**Issue**: None needed

---

### 7. Part of Speech (`vortspeco`)

**Currently in AST**: Yes (throughout)

**Semantic content**: LOW
- Grammatical classification
- Meaning comes from root, not POS

**Current approach**: Frozen feature
**Recommended**: Keep frozen

**Issue**: None needed

---

### 8. Correlative Structure

**Currently in AST**: ❌ NOT DECOMPOSED
```python
if lower_word in KNOWN_CORRELATIVES:
    ast['vortspeco'] = 'korelativo'
    ast['radiko'] = lower_word  # Whole word as root!
```

**Semantic content**: HIGH
- Prefix: ki- (question), ti- (demonstrative), ĉi- (universal), neni- (negative), i- (indefinite)
- Suffix: -o (thing), -u (person), -a (quality), -e (place), -am (time), -el (manner), -om (quantity), -al (reason)

**Current approach**: Excluded entirely (FUNCTION_WORDS) or treated as opaque root
**Recommended**: Decompose into prefix + suffix, learn embeddings for each

**Issue**: #76 (needs update)

---

### 9. Participle Structure

**Currently in AST**: ⚠️ PARTIAL (in suffix list)
```python
KNOWN_SUFFIXES = {
    "ant",  # present active participle
    "int",  # past active participle
    "ont",  # future active participle
    "at",   # present passive participle
    "it",   # past passive participle
    "ot",   # future passive participle
}
```

**Semantic content**: HIGH
- Tense: Past/present/future (temporal reference)
- Voice: Active/passive (agency, focus)

**Current approach**: Treated as regular suffixes
**Recommended**: Extract as explicit features, learn semantic effect

**Issue**: #84 (needs update)

---

### 10. Affixes (`prefikso`, `sufiksoj`)

**Currently in AST**: Yes (lines 646-713)

**Semantic content**: HIGH
- Already recognized as needing learning
- mal- (opposite), -et- (diminutive), -eg- (augmentative), etc.

**Current approach**: Learn affix embeddings
**Recommended**: Current approach is correct

**Issue**: #79 (affix semantics grouping)

---

## Features Completely Missing from AST

| Feature | Why Important | Detection Method |
|---------|---------------|------------------|
| **Sentence type** | Q&A needs to know what's a question | Punctuation, `ĉu`, verb mood |
| **Correlative decomposition** | Quantification semantics | Split ki-/ti-/ĉi-/neni-/i- + suffix |
| **Accusative direction** | Motion vs location | Accusative + preposition |
| **Relative clause** | Reference tracking | kiu, kio in clause |
| **Subordinate clause** | Complex sentence structure | ke, ĉu, se |

---

## Recommended Architecture Update

```
┌─────────────────────────────────────────────────────────────┐
│              DETERMINISTIC DETECTION LAYER                   │
│                                                              │
│  Detects (marks in AST, no learning):                       │
│  ├── Negation presence (negita: true/false)                 │
│  ├── Negation scope (which words affected)                  │
│  ├── Tense (tempo: pasinteco/prezenco/futuro)              │
│  ├── Mood (modo: indikativo/kondicionalo/imperativo/...)    │
│  ├── Sentence type (fraztipo: aserto/demando/ordono)       │
│  ├── Correlative structure (prefix: ki/ti/ĉi/neni/i)       │
│  ├── Participle features (tempo + voĉo)                     │
│  ├── Case + preposition (direkto: true/false)              │
│  └── All other morphology                                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│              LEARNED SEMANTIC EFFECT LAYER                   │
│                                                              │
│  Learns (how features transform meaning):                   │
│  ├── Negation transformation (not just flip)               │
│  ├── Tense effect on sentence embedding                    │
│  ├── Mood effect (hypothetical vs real)                    │
│  ├── Sentence type effect (question vs statement)          │
│  ├── Correlative prefix embeddings (quantification)        │
│  ├── Participle temporal semantics                         │
│  ├── Accusative+preposition direction semantics            │
│  └── Content word root embeddings                          │
└─────────────────────────────────────────────────────────────┘
```

---

## Training Implications

### New Training Pairs Needed

1. **Negation pairs**: "S" vs "ne S" with graded similarity
2. **Tense pairs**: Same content, different tense, temporal similarity
3. **Mood pairs**: Indicative vs conditional, factual vs hypothetical
4. **Sentence type pairs**: Statement vs question about same content
5. **Correlative pairs**: "kiu" vs "ĉiu" vs "neniu" - quantification contrast
6. **Direction pairs**: "en la domo" vs "en la domon" - location vs motion

### Evaluation Metrics Needed

| Feature | Metric | Target |
|---------|--------|--------|
| Negation | cos(S, neg(S)) | < 0 (opposite) or context-dependent |
| Tense | Temporal ordering preserved | Past < Present < Future similarity |
| Mood | Factual vs hypothetical discrimination | > 0.7 accuracy |
| Sentence type | Classification accuracy | > 95% |
| Correlatives | Quantification reasoning | Logical consistency |

---

## Issues to Create/Update

### NEW Issues

1. **Tense Semantics** - Learn temporal effects
2. **Mood Semantics** - Learn modality effects
3. **Sentence Type Semantics** - Learn illocutionary force
4. **Accusative Direction Semantics** - Learn motion vs location
5. **Meta: Grammatical Feature Semantics** - Parent issue

### UPDATE Issues

1. **#78 Negation** - Add learned transformation
2. **#76 Correlatives** - Add semantic prefix learning
3. **#84 Participles** - Add temporal/voice semantics
4. **#87 Sentence Type** - Add semantic learning
5. **#91 Mood Structure** - Add semantic learning

---

## Related Documentation

- [[Function-Word-Exclusion-Principle]] - Why exclude function words
- [[Root-Embedding-Training-Lessons-Learned]] - Lessons from v2
- [[Training Plan v3|TRAINING_PLAN_V3.md]] - Comprehensive plan
- [[Deterministic-vs-Learned-Boundaries]] - Architecture philosophy

---

*Created: December 2024*
