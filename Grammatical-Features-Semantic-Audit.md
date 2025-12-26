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

| Feature | Why Important | Detection Method | Semantic Content |
|---------|---------------|------------------|------------------|
| **Sentence type** | Q&A needs to know what's a question | Punctuation, `ĉu`, verb mood | HIGH - illocutionary force |
| **Correlative decomposition** | Quantification semantics | Split ki-/ti-/ĉi-/neni-/i- + suffix | HIGH - quantification |
| **Accusative direction** | Motion vs location | Accusative + preposition | HIGH - spatial semantics |
| **Relative clause** | Reference tracking | kiu, kio in clause | MEDIUM - scope |
| **Subordinate clause** | Complex sentence structure | ke, ĉu, se | MEDIUM - proposition embedding |
| **Comparison** | Degree semantics | pli, plej, ol | HIGH - scalar semantics |
| **Voice (participles)** | Agency, focus | -ant/-int/-ont vs -at/-it/-ot | MEDIUM - perspective |
| **Possessive** | Ownership relation | -a ending on pronouns (mia, via) | MEDIUM - relation |
| **Reflexive** | Self-reference | si, sin | MEDIUM - coreference |
| **Aspect** | Temporal contour | ek- (inchoative), -ad- (continuous) | HIGH - event structure |
| **Evidentiality** | Source of knowledge | laŭdire, verŝajne, certe | MEDIUM - epistemic |
| **Focus particles** | Information structure | nur, eĉ, ankaŭ, ja | HIGH - emphasis/exclusion |

---

## Additional Semantic Features to Consider

### 1. Comparison (pli/plej/ol)

**Currently in AST**: ❌ NOT CAPTURED

```python
# "pli granda ol hundo" (bigger than a dog)
# "plej bela" (most beautiful)
```

**Semantic content**: HIGH
- Comparative: establishes ordering relation
- Superlative: establishes extremum in set
- "ol" (than): establishes comparison standard

**Detection**: Deterministic (particles pli, plej, ol)
**Training**: Learn scalar semantics for adjectives

**Issue**: NEW - #108 Comparison semantics

---

### 2. Aspect Markers (ek-, -ad-)

**Currently in AST**: ⚠️ Treated as regular affixes

```python
KNOWN_PREFIXES = {"ek", ...}  # Sudden action, beginning
KNOWN_SUFFIXES = {"ad", ...}  # Continuous action
```

**Semantic content**: HIGH
- ek-: Inchoative (beginning of action) - "eklabori" = start working
- -ad-: Continuative (ongoing action) - "laboradi" = keep working
- Affects temporal structure of events

**Detection**: Deterministic (affixes)
**Training**: Learn aspect as event structure, not just affix meaning

**Issue**: NEW - #109 Aspect semantics (ek-, -ad-)

---

### 3. Focus Particles (nur, eĉ, ankaŭ, ja)

**Currently in AST**: ❌ Just listed as KNOWN_PARTICLES, no semantic marking

**Semantic content**: HIGH
- nur (only): Exclusive focus - "nur li venis" = only he came
- eĉ (even): Scalar implicature - "eĉ li venis" = even he came (surprising)
- ankaŭ (also): Additive - "ankaŭ li venis" = he also came
- ja (indeed): Emphasis/contrast - "li ja venis" = he did come

**These affect truth conditions and implicatures!**

**Detection**: Deterministic (particles)
**Training**: Learn how particles modify sentence meaning

**Issue**: NEW - #110 Focus particle semantics

---

### 4. Voice in Participles

**Currently in AST**: ⚠️ Suffix is captured, but not decomposed into tense+voice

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

**Semantic content**: MEDIUM-HIGH
- Active: Agent perspective - "vidanta" = seeing
- Passive: Patient perspective - "vidata" = being seen
- Combined with tense: 6-way distinction

**Detection**: Deterministic (parse suffix into voice + tense)
**Training**: Learn perspective shift for passive

**Issue**: #84 already exists, needs voice emphasis

---

### 5. Evidentiality Markers

**Currently in AST**: ❌ NOT CAPTURED

**Common markers**:
- laŭdire (reportedly)
- verŝajne (probably)
- certe (certainly)
- eble (possibly)
- ŝajne (apparently)

**Semantic content**: MEDIUM-HIGH
- Epistemic modality - speaker's certainty
- Source of information - hearsay vs direct

**Detection**: Deterministic (adverbs)
**Training**: Learn epistemic effects on sentence embedding

**Issue**: NEW - #111 Evidentiality markers

---

### 6. Reflexive Semantics (si/sin)

**Currently in AST**: si is in KNOWN_PRONOUNS but not marked as reflexive

**Semantic content**: MEDIUM
- Self-reference - "Li lavas sin" (He washes himself)
- Crucial for coreference: "sin" = same entity as subject

**Detection**: Deterministic (si, sin)
**Training**: Learn coreference binding

**Issue**: Covered by #92 Coreference

---

### 7. Possessive Pronouns

**Currently in AST**: ❌ mia, via, lia etc. not decomposed

**Formation**: pronoun + -a = possessive adjective
- mi + a = mia (my)
- vi + a = via (your)
- ili + a = ilia (their)

**Semantic content**: MEDIUM
- Ownership/association relation
- Agrees with possessed noun in case/number

**Detection**: Deterministic (pronoun root + -a)
**Training**: Learn possession relation

**Issue**: NEW - #112 Possessive semantics

---

## Recommended Architecture: Staged Pipeline (#106)

The grammatical feature semantics are handled in **Stage 2: Grammatical Model** of the AST Enrichment Pipeline. Each model reads from and writes to designated AST slots, treating AST as accumulating "thoughts."

```
┌─────────────────────────────────────────────────────────────┐
│              DETERMINISTIC DETECTION LAYER (Stage 0)         │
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
│              STAGE 1: SEMANTIC MODEL (~333K params)          │
│                                                              │
│  Learns content word semantics:                             │
│  ├── Root embeddings (5K×64d)                               │
│  ├── Affix embeddings (50×64d)                              │
│  ├── Correlative prefix embeddings (5×8d)                   │
│  └── Writes to AST 'semantic' slot                          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ (freeze Stage 1)
┌─────────────────────────────────────────────────────────────┐
│              STAGE 2: GRAMMATICAL MODEL (~52K params)        │
│                                                              │
│  Learns (how features transform meaning):                   │
│  ├── Negation: 4K, Tense: 8K, Mood: 8K, Sentence type: 8K  │
│  ├── Direction: 4K, Comparison: 4K, Aspect: 4K             │
│  ├── Focus particles: 8K, Evidentiality: 4K, Possessive: 4K│
│  └── Writes to AST 'grammatical' slot                       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼ (freeze Stage 2)
┌─────────────────────────────────────────────────────────────┐
│              STAGE 3: DISCOURSE MODEL (~100K params)         │
│                                                              │
│  Learns multi-sentence understanding:                       │
│  ├── Coreference chain scoring                              │
│  ├── Discourse relation effects                             │
│  └── Writes to AST 'discourse' slot                         │
└─────────────────────────────────────────────────────────────┘
```

### Why Staged Pipeline?

1. **Independent Training**: Each stage trained separately with clear objectives
2. **Interpretability**: AST Thought Visualizer (#107) shows what each stage adds
3. **Tiny Models**: Stage 2 is only ~52K params because AST handles structure
4. **No Catastrophic Forgetting**: Frozen stages don't degrade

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

### NEW Issues - Already Created

1. **#102 Tense Semantics** - Learn temporal effects
2. **#103 Mood Semantics** - Learn modality effects
3. **#104 Sentence Type Semantics** - Learn illocutionary force
4. **#105 Accusative Direction Semantics** - Learn motion vs location
5. **#101 Meta: Grammatical Feature Semantics** - Parent issue
6. **#106 AST Enrichment Pipeline** - Staged model architecture
7. **#107 Thought Visualizer Demo** - Interpretability

### NEW Issues - To Be Created

8. **#108 Comparison Semantics (pli/plej/ol)** - Scalar ordering
9. **#109 Aspect Semantics (ek-, -ad-)** - Event structure
10. **#110 Focus Particle Semantics (nur, eĉ, ankaŭ, ja)** - Information structure
11. **#111 Evidentiality Markers** - Epistemic modality
12. **#112 Possessive Semantics** - Ownership relation

### UPDATE Issues

1. **#78 Negation** - Add learned transformation
2. **#76 Correlatives** - Add semantic prefix learning
3. **#84 Participles** - Add temporal/voice semantics
4. **#87 Sentence Type** - Add semantic learning
5. **#91 Mood Structure** - Add semantic learning
6. **#79 Affix Semantics** - Include aspect markers (ek-, -ad-)

---

## Related Documentation

- [[Function-Word-Exclusion-Principle]] - Why exclude function words
- [[Root-Embedding-Training-Lessons-Learned]] - Lessons from v2
- [[Training Plan v3|TRAINING_PLAN_V3.md]] - Comprehensive plan with staged pipeline
- [[Deterministic-vs-Learned-Boundaries]] - Architecture philosophy
- Issue #106 - AST Enrichment Pipeline architecture
- Issue #107 - AST Thought Visualizer demo

---

*Created: December 2024*
