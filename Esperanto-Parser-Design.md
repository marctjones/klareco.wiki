# Esperanto Parser Design

**For**: Klareco Wiki
**Audience**: Developers, ML engineers
**Purpose**: Document the canonical parser architecture for Esperanto morphological analysis

---

## Overview

Esperanto was designed to be completely regular and parseable. The Fundamento's 16 rules define a deterministic grammar. However, there are specific complications that arise from the vocabulary.

This document describes the ideal parser architecture and identifies which components are trivial, moderate, or complex.

---

## Part 1: Straightforward (100% Deterministic)

### 1.1 Grammatical Endings

These are trivial - just pattern matching:

| Ending | Part of Speech | Example |
|--------|---------------|---------|
| `-o` | noun | hundo (dog) |
| `-a` | adjective | bela (beautiful) |
| `-e` | adverb | rapide (quickly) |
| `-i` | verb infinitive | lerni (to learn) |
| `-as` | verb present | lernas (learns) |
| `-is` | verb past | lernis (learned) |
| `-os` | verb future | lernos (will learn) |
| `-us` | verb conditional | lernus (would learn) |
| `-u` | verb imperative | lernu (learn!) |

**Complexity: TRIVIAL** - Strip ending, classify word.

### 1.2 Accusative and Plural

- `-n` marks accusative (direct object)
- `-j` marks plural (adjectives and nouns)
- Order: root + grammatical ending + `-j` + `-n`

Example: `hundojn` = hund + o + j + n = dogs (accusative)

**Complexity: TRIVIAL** - Right-to-left stripping.

### 1.3 Correlatives (45 words)

A fixed 5×9 table:

|  | ki- (which) | ti- (that) | i- (some) | ĉi- (every) | neni- (no) |
|--|-------------|------------|-----------|-------------|------------|
| -o (thing) | kio | tio | io | ĉio | nenio |
| -u (person) | kiu | tiu | iu | ĉiu | neniu |
| -a (kind) | kia | tia | ia | ĉia | nenia |
| -e (place) | kie | tie | ie | ĉie | nenie |
| -am (time) | kiam | tiam | iam | ĉiam | neniam |
| -al (reason) | kial | tial | ial | ĉial | nenial |
| -el (manner) | kiel | tiel | iel | ĉiel | neniel |
| -om (quantity) | kiom | tiom | iom | ĉiom | neniom |
| -es (possessive) | kies | ties | ies | ĉies | nenies |

**Complexity: TRIVIAL** - Lookup table, 45 entries.

### 1.4 Numerals

- 0-10: nul, unu, du, tri, kvar, kvin, ses, sep, ok, naŭ, dek
- 100: cent, 1000: mil
- Combine: dudek (20), tricent (300), mil naŭcent okdek kvar (1984)

**Complexity: EASY** - Compositional, predictable.

---

## Part 2: Moderately Complex

### 2.1 Prefix Extraction

Esperanto has ~12 official prefixes:

| Prefix | Meaning | Example |
|--------|---------|---------|
| mal- | opposite | malbona (bad) |
| re- | again | refari (redo) |
| ek- | begin/sudden | ekvidi (catch sight of) |
| eks- | former | eksprezidanto (ex-president) |
| ge- | both sexes | gepatroj (parents) |
| dis- | apart | dissendi (broadcast) |
| mis- | wrongly | miskompreni (misunderstand) |
| pra- | primal/ancient | praavo (great-grandfather) |
| bo- | in-law | bopatro (father-in-law) |
| fi- | shameful | fivirino (harlot) |
| for- | away | foriri (go away) |
| vic- | vice | vicprezidanto (vice-president) |

**Algorithm**: Check if word starts with prefix, extract if remainder is valid.

**Complexity: MODERATE** - The complication is disambiguation (see Part 3).

### 2.2 Suffix Extraction

Esperanto has ~40 official suffixes:

| Suffix | Meaning | Example |
|--------|---------|---------|
| -ul | person | junulo (young person) |
| -in | feminine | patrino (mother) |
| -et | diminutive | dometo (cottage) |
| -eg | augmentative | domego (mansion) |
| -ej | place | lernejo (school) |
| -ar | collection | arbaro (forest) |
| -an | member | klubano (club member) |
| -ist | professional | dentisto (dentist) |
| -il | tool | tranĉilo (knife) |
| -ad | continuous action | parolado (speech) |
| -aĵ | concrete thing | manĝaĵo (food) |
| -ec | abstract quality | boneco (goodness) |
| -ig | causative | beligi (beautify) |
| -iĝ | become | beliĝi (become beautiful) |
| -ebl | possibility | legebla (readable) |
| -em | tendency | parolema (talkative) |
| -end | must be done | lernenda (must be learned) |
| -ind | worthy of | laŭdinda (praiseworthy) |
| ... | ... | ... |

**Algorithm**: Strip suffixes right-to-left until reaching a valid root.

**Complexity: MODERATE** - Multiple suffixes can stack: bel-ul-in-o.

### 2.3 Compound Words

Esperanto allows free compounding of roots:
- akvo + birdo = akvobirdo (waterbird)
- sun + floro = sunfloro (sunflower)
- vapor + ŝipo = vaporŝipo (steamship)

Optional linking vowel `-o-` between roots.

**Complexity: MODERATE** - Need to find valid split points.

---

## Part 3: COMPLICATED - Fundamento Root Protection

This is where the real complexity lies.

### 3.1 The Problem: Fake Affixes

Many Fundamento roots **happen to contain** sequences that look like affixes but are NOT affixes:

**Prefix look-alikes** (83 roots):

| Prefix | Example Roots That Are NOT Prefixed |
|--------|-------------------------------------|
| `bo-` | bon (good), bord (shore), bot (boot), botel (bottle), bov (cow) |
| `dis-` | disk (disc), disput (dispute), dispon (dispose) |
| `ek-` | ekzamen (exam), ekzekut (execute), ekzempl (example), ekonomi (economy) |
| `eks-` | ekspres (express), eksplod (explode), eksperiment (experiment) |
| `fi-` | fil (son), fier (proud), figur (figure), fidel (faithful), fin (end) |
| `for-` | form (form), fort (strong), forg (forge) |
| `mis-` | mister (mystery) |
| `pra-` | praktik (practice), prav (correct) |
| `re-` | region (region), reg (rule), rest (remain), respond (respond) |
| `vic-` | vid (see), viktim (victim) |

**Suffix look-alikes** (294 roots):

| Suffix | Example Roots That Do NOT Contain Suffix |
|--------|------------------------------------------|
| `-ad` | salad (salad), nomad (nomad) |
| `-ar` | altar (altar), bazaar (bazaar), calendar (calendar) |
| `-eg` | leg (read), neg (snow), seg (saw) |
| `-em` | problem (problem), sistem (system), poem (poem) |
| `-er` | paper (paper), kurier (courier) |
| `-et` | bilet (ticket), diet (diet), poet (poet) |
| `-id` | rapid (fast), fluid (fluid), guid (guide) |
| `-il` | april (April), gentil (gentle), simil (similar), mobil (mobile) |
| `-in` | latin (Latin), basin (basin), marin (marine), machin (machine) |
| `-ul` | formul (formula), insul (island), konsul (consul) |
| `-um` | album (album), forum (forum), museum (museum) |
| `-end` | send (send), tend (tend), legend (legend) |

### 3.2 The Solution: Fundamento Root Lookup

**The Fundamento's Universala Vortaro contains ~2,600 canonical roots.** These are the ONLY authoritative source for what constitutes an atomic root.

**Parser Design Requirement**:
1. Load all 2,600 Fundamento roots
2. Before ANY affix extraction, check if the stem is a Fundamento root
3. If yes → treat as atomic, do NOT decompose
4. If no → proceed with affix extraction

### 3.3 Disambiguation Algorithm

For a word like `malbonege`:
1. Strip grammatical ending `-e`: stem = `malboneg`
2. Is `malboneg` a Fundamento root? NO
3. Check prefixes: starts with `mal-`
4. Remainder: `boneg`
5. Is `boneg` a Fundamento root? NO
6. Check if `boneg` minus suffixes → Fundamento: `boneg - eg = bon` → YES, `bon` is Fundamento
7. STOP prefix extraction (don't extract `bo-` from `boneg`)
8. Extract suffixes: `boneg - eg = bon`
9. Result: `mal-` + `bon` + `-eg` + `-e`

For a word like `bona`:
1. Strip grammatical ending `-a`: stem = `bon`
2. Is `bon` a Fundamento root? YES
3. STOP - do not attempt to extract `bo-` prefix
4. Result: `bon` + `-a`

### 3.4 Order of Operations (Critical!)

```
1. Strip grammatical ending (-o, -a, -e, -i, -as, etc.)
2. Strip -j (plural) and -n (accusative) if present
3. CHECK: Is stem a Fundamento root? If yes → DONE
4. CHECK: Would stem minus suffixes → Fundamento root? If yes → skip prefix extraction
5. Extract prefixes (left to right), but STOP if remainder → Fundamento root
6. Extract suffixes (right to left)
7. Identify final root (must be in vocabulary)
8. Handle compound words (if no single root found)
```

---

## Part 4: Edge Cases Requiring Special Handling

### 4.1 Participles

Verb participles have special suffixes that combine with adjective/noun endings:

| Suffix | Voice | Tense | Example |
|--------|-------|-------|---------|
| `-ant-` | active | present | leganta (reading) |
| `-int-` | active | past | leginta (having read) |
| `-ont-` | active | future | legonta (about to read) |
| `-at-` | passive | present | legata (being read) |
| `-it-` | passive | past | legita (having been read) |
| `-ot-` | passive | future | legota (about to be read) |

**Complexity: MODERATE** - Need to recognize these before regular suffixes.

### 4.2 Prepositions as Prefixes

Prepositions can be used as prefixes with meaning:
- `en` (in) + `iri` (go) = `eniri` (enter)
- `el` (out) + `iri` (go) = `eliri` (exit)
- `tra` (through) + `pasi` (pass) = `trapasi` (pass through)

**Complexity: MODERATE** - Preposition list is closed, ~30 items.

### 4.3 The "la" Article

`la` is the only article, invariable. Easy to handle.

### 4.4 Function Words

These are closed-class, can be listed:
- Pronouns: mi, vi, li, ŝi, ĝi, ni, vi, ili, oni, si
- Conjunctions: kaj, aŭ, sed, ke, ĉu, ĉar, do, tamen
- Prepositions: de, al, en, el, sur, sub, kun, per, por, pri, pro, tra, ĉe, ĉirkaŭ, etc.

**Complexity: TRIVIAL** - Lookup table.

---

## Summary: Parser Complexity Map

| Component | Complexity | Special Handling |
|-----------|------------|------------------|
| Grammatical endings | TRIVIAL | None |
| Accusative/plural | TRIVIAL | None |
| Correlatives | TRIVIAL | Lookup table |
| Numerals | EASY | Compositional rules |
| Function words | TRIVIAL | Lookup table |
| Participles | MODERATE | Recognize before suffixes |
| Prefix extraction | MODERATE | **Fundamento check required** |
| Suffix extraction | MODERATE | **Fundamento check required** |
| Compound words | MODERATE | Split-point search |
| **Root disambiguation** | **HARD** | **Fundamento lookup essential** |

---

## The Key Insight

**Esperanto grammar is 100% regular and deterministic.** The 16 rules are unambiguous.

**The ONLY complication is vocabulary-level ambiguity:** when a root looks like it contains an affix but doesn't. This is solved entirely by having the authoritative Fundamento root list.

**Without the Fundamento root list**, a parser will incorrectly split:
- `bona` → `bo-` + `n` + `-a` (WRONG)
- `regiono` → `re-` + `gion` + `-o` (WRONG)
- `rapida` → `rap` + `-id` + `-a` (WRONG)

**With the Fundamento root list**, these are trivially correct:
- `bona` → `bon` is Fundamento → `bon` + `-a` ✓
- `regiono` → `region` is Fundamento → `region` + `-o` ✓
- `rapida` → `rapid` is Fundamento → `rapid` + `-a` ✓

---

## Recommended Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     INPUT: Esperanto word                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 1: Function Word Check (closed list)                  │
│  → If match: return immediately                             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 2: Correlative Check (45 entries)                     │
│  → If match: decompose into prefix + suffix                 │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 3: Strip Grammatical Ending                           │
│  → -o, -a, -e, -i, -as, -is, -os, -us, -u                   │
│  → Also strip -j (plural) and -n (accusative)               │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 4: FUNDAMENTO ROOT CHECK (CRITICAL)                   │
│  → Is stem in Fundamento? → DONE (atomic root)              │
│  → Would stem - suffixes → Fundamento? → skip prefix phase  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 5: Prefix Extraction (with Fundamento guard)          │
│  → For each prefix, check if remainder → Fundamento         │
│  → If yes, stop and use that as root                        │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 6: Suffix Extraction (with Fundamento guard)          │
│  → Strip right-to-left until Fundamento/known root found    │
│  → Do NOT strip if stem is already Fundamento root          │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  STEP 7: Compound Word Check (if no root found)             │
│  → Try splitting into multiple Fundamento roots             │
│  → Prefer Fundamento + suffixes over Fundamento + non-Fund  │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  OUTPUT: AST with root, prefixes, suffixes, endings         │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Requirements

### Required Data Files

1. **Fundamento Roots** (~2,600 entries)
   - Source: Universala Vortaro from Fundamento de Esperanto
   - Location: `data/vocabularies/fundamento_roots.json`
   - Format: Set of root strings (without grammatical endings)

2. **Official Prefixes** (~12 entries)
   - Source: Fundamento grammar
   - Hardcoded in parser

3. **Official Suffixes** (~40 entries)
   - Source: Fundamento grammar
   - Hardcoded in parser

4. **Function Words** (~100 entries)
   - Pronouns, prepositions, conjunctions, articles
   - Hardcoded in parser

5. **Extended Vocabulary** (optional, for OOV handling)
   - Source: ReVo, ESPDIC, corpus extraction
   - Used only when Fundamento lookup fails

---

## Related Documentation

- [[Fundamento-de-Esperanto]] - The canonical source document
- [[Esperanto-Grammar-Reference]] - The 16 rules in detail
- [[Parser-Test-Cases]] - Test cases for parser validation

---

*Last updated: December 2025*
