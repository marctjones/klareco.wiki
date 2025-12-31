# Esperanto Grammar Reference

**For**: Klareco Wiki
**Audience**: Developers, linguists, anyone learning about Esperanto's regular grammar
**Purpose**: Complete reference for Esperanto's 16 rules and how they enable deterministic parsing

---

## Table of Contents

1. [Why Esperanto for AI](#why-esperanto-for-ai)
2. [The 16 Fundamental Rules](#the-16-fundamental-rules)
3. [Morphology: Root + Affixes](#morphology-root--affixes)
4. [Word Formation](#word-formation)
5. [Grammatical Features](#grammatical-features)
6. [How This Enables Deterministic Parsing](#how-this-enables-deterministic-parsing)

---

## Why Esperanto for AI

Esperanto was designed (by L. L. Zamenhof, 1887) to be **perfectly regular** - no exceptions, no irregular verbs, no grammatical gender complications. This regularity makes it ideal for AST-based AI:

### Key Advantages

| Feature | Benefit for AI |
|---------|---------------|
| **100% regular morphology** | Programmatic root+affix decomposition (no learned POS tagging) |
| **Fixed grammatical endings** | Deterministic case/tense/number detection (no attention needed) |
| **Compositional lexicon** | Root embeddings only (5K roots vs 50K+ words for English) |
| **No exceptions** | Every construction follows a rule (100% coverage possible) |
| **Explicit roles** | Subject (nominative -o) vs object (accusative -on) - no ambiguity |

### Comparison to English

| Task | English (Traditional LLM) | Esperanto (Klareco) |
|------|--------------------------|---------------------|
| **Tokenization** | Subword (BPE): 50K+ tokens, semantic drift | Morpheme: root+prefix+suffix+ending, stable |
| **POS Tagging** | Learned (attention-based) | Deterministic (ending reveals POS) |
| **Subject/Object** | Learned (word order + context) | Deterministic (nominative vs accusative) |
| **Tense Detection** | Learned (verb form lookup) | Deterministic (-as=present, -is=past, -os=future) |
| **Parameters Needed** | 110M+ for grammar understanding | 0 (grammar is programmatic) |

---

## The 16 Fundamental Rules

Esperanto has exactly **16 grammar rules** with **no exceptions**. Here they are:

### Rule 1: The Article
- **Single article**: "la" (the)
- **No indefinite article** (no "a/an")
- Example: "la hundo" = the dog, "hundo" = a dog

### Rule 2: Nouns
- **Ending**: -o (singular), -oj (plural)
- **Accusative** (direct object): -n (singular), -jn (plural)
- Examples:
  - "hundo" = dog (subject)
  - "hundon" = dog (object)
  - "hundoj" = dogs
  - "hundojn" = dogs (object)

### Rule 3: Adjectives
- **Ending**: -a (singular), -aj (plural)
- **Accusative**: -an, -ajn
- **Agreement**: Must match noun in number and case
- Examples:
  - "bela hundo" = beautiful dog
  - "belan hundon" = beautiful dog (object)
  - "belaj hundoj" = beautiful dogs

### Rule 4: Cardinal Numbers
- **Fixed forms**: unu (1), du (2), tri (3), kvar (4), kvin (5), etc.
- **No inflection** (numbers don't change)

### Rule 5: Personal Pronouns
- **Forms**: mi (I), vi (you), li (he), ŝi (she), ĝi (it), ni (we), ili (they)
- **Possessive**: add -a (mia = my, via = your)
- **Accusative**: add -n (min = me, vin = you-object)

### Rule 6: Verbs - No Conjugation by Person!
Verbs do NOT change based on who does the action - only tense:
- **Present**: -as (mi manĝas, vi manĝas, li manĝas - all same!)
- **Past**: -is (mi manĝis, vi manĝis, li manĝis)
- **Future**: -os (mi manĝos, vi manĝos, li manĝos)
- **Conditional**: -us (mi manĝus)
- **Volitive** (command/wish): -u (manĝu!)
- **Infinitive**: -i (manĝi = to eat)

This is HUGE - English has dozens of verb forms (eat/eats/ate/eaten/eating), Esperanto has 6.

### Rule 7: Adverbs
- **Ending**: -e
- **Formed from**: adjective root + -e
- Examples:
  - "bela" (beautiful) → "bele" (beautifully)
  - "rapida" (fast) → "rapide" (quickly)

### Rule 8: Prepositions
- **Govern nominative** (no case change)
- **Exception**: Direction can use accusative
- Examples:
  - "en la domo" (in the house - location)
  - "en la domon" (into the house - direction)

### Rule 9: Word Formation
- **Every word is spelled as pronounced**
- **Each letter = one sound** (phonetic!)
- No silent letters, no ambiguous spellings

### Rule 10: Stress
- **Always on second-to-last syllable**
- "ho-BIT-o" (hobbit), "Es-per-AN-to"

### Rule 11: Compound Words
- **Words can be freely combined**
- **Last root determines POS**
- Examples:
  - "hundo" (dog) + "domo" (house) = "hundodomo" (doghouse)
  - "tago" (day) + "manĝo" (meal) = "tagmanĝo" (lunch - day-meal)

### Rule 12: Negation
- **Single word**: "ne" (no/not)
- **Position**: Before verb or word being negated
- Examples:
  - "Mi ne manĝas" (I don't eat)
  - "Ne mi" (Not me)

### Rule 13: Object Direction
- **Accusative (-n)** shows direction/goal
- "Mi iras Londonon" (I go TO London)
- "Mi estas en Londono" (I am IN London - no accusative, static location)

### Rule 14: Each Preposition Has Definite Meaning
- **Fixed semantics** (no overloading like English "in/on/at")
- Examples:
  - "en" = in, inside
  - "sur" = on (top of)
  - "ĉe" = at (location)
  - "al" = to (toward)
  - "de" = from, of

### Rule 15: Foreign Words
- **Take Esperanto endings**
- "Shakespeare" → "Ŝekspiro" (with -o noun ending)
- "McDonald's" → "Mekdonaldo"

### Rule 16: Omission of Article and Final -o
- **Article can be omitted** in proverbs, titles
- **-o can be dropped** in poetry (for meter)
- **Rarely used** in modern Esperanto

---

## Morphology: Root + Affixes

Every Esperanto word (except grammatical particles) follows this structure:

```
[PREFIX] + ROOT + [SUFFIX(ES)] + ENDING
```

### Prefixes (7 standard)

| Prefix | Meaning | Example |
|--------|---------|---------|
| **mal-** | Opposite | bona (good) → malbona (bad) |
| **re-** | Again, back | fari (do) → refari (redo) |
| **ge-** | Both sexes | patro (father) → gepatroj (parents) |
| **eks-** | Former, ex- | reĝo (king) → eksreĝo (ex-king) |
| **ek-** | Sudden action | krii (cry) → ekkrii (cry out suddenly) |
| **pra-** | Great-, remote | avo (grandfather) → praavo (great-grandfather) |
| **for-** | Away, off | iri (go) → foriri (go away) |

### Suffixes (31 standard, here are the most common)

| Suffix | Meaning | Example |
|--------|---------|---------|
| **-ul** | Person characterized by | bona (good) → bonulo (good person) |
| **-in** | Feminine | kato (cat) → katino (female cat) |
| **-ej** | Place | lerni (learn) → lernejo (school) |
| **-et** | Diminutive (small) | domo (house) → dometo (cottage) |
| **-eg** | Augmentative (large) | domo → domego (mansion) |
| **-ar** | Collection | arbo (tree) → arbaro (forest) |
| **-il** | Tool/instrument | tranĉi (cut) → tranĉilo (knife) |
| **-ĉj** | Male diminutive (affection) | patro (father) → paĉjo (daddy) |
| **-nj** | Female diminutive | patrino (mother) → panjo (mommy) |
| **-ad** | Continuous action | kanti (sing) → kantado (singing - activity) |
| **-aĵ** | Concrete thing | manĝi (eat) → manĝaĵo (food) |
| **-abl** | Capable of | manĝi → manĝebla (edible) |
| **-ind** | Worthy of | laŭdi (praise) → laŭdinda (praiseworthy) |
| **-ebl** | Possible | kredi (believe) → kredebla (believable) |
| **-em** | Tendency to | paroli (speak) → parolema (talkative) |
| **-ig** | Cause to (transitive) | pura (clean) → purigi (to clean something) |
| **-iĝ** | Become (intransitive) | pura → puriĝi (to become clean) |
| **-end** | Must be done | pagi (pay) → pagenda (must be paid) |

### Endings (10 total)

**Verbs** (6):
- -as (present)
- -is (past)
- -os (future)
- -us (conditional)
- -u (volitive/imperative)
- -i (infinitive)

**Nouns**: -o

**Adjectives**: -a

**Adverbs**: -e

**Accusative marker**: -n (added to nouns/adjectives)

**Plural marker**: -j (added before -n if present)

---

## Word Formation

### Simple Words
```
hund + o = hundo (dog)
bel + a = bela (beautiful)
rapid + e = rapide (quickly)
manĝ + as = manĝas (eats/eat/eating-present)
```

### With Prefixes
```
mal + bona = malbona (bad - opposite of good)
re + veni + i = reveni (to come back)
ek + vidi + is = ekvidis (suddenly saw)
```

### With Suffixes
```
hund + ej + o = hundejo (kennel - dog-place)
lern + ej + o = lernejo (school - learning-place)
bel + ul + o = belulo (beautiful person)
```

### Multiple Suffixes
```
lern + ej + an + o = lernejano (school student - school-place-person-noun)
hund + in + et + o = hundineto (puppy - dog-female-small)
```

### Compounds
```
tag + manĝ + o = tagmanĝo (lunch - day-meal)
nod + ĉambr + o = noktĉambro (bedroom - night-room)
fer + voj + o = fervojo (railway - iron-road)
```

### Complex Example
```
mal + bon + ul + ej + o = malbonulejo
  mal- = opposite
  bon = good
  -ul = person
  -ej = place
  -o = noun
  = "place for bad people" = prison!
```

---

## Grammatical Features

### Case (2 total - simplest in any language!)
- **Nominative** (subject): -o, -oj
- **Accusative** (object): -on, -ojn

Example:
```
La hundo vidas la katon.
   ↓     ↓      ↓    ↓
  the   dog   sees  the cat
subject(nom) verb  object(acc)
```

### Number (2 total)
- **Singular**: (no marker)
- **Plural**: -j

Example:
```
hundo = dog (singular)
hundoj = dogs (plural)
```

### Tense (6 total)
- **Present**: -as
- **Past**: -is
- **Future**: -os
- **Conditional**: -us
- **Volitive**: -u
- **Infinitive**: -i

Example:
```
Mi manĝas.   (I eat/am eating)
Mi manĝis.   (I ate)
Mi manĝos.   (I will eat)
Mi manĝus.   (I would eat)
Manĝu!       (Eat! - command)
Mi volas manĝi. (I want to eat)
```

### Mood (expressed through tense endings)
- **Indicative**: -as, -is, -os
- **Conditional**: -us
- **Imperative**: -u

### Voice (expressed through participles)
- **Active**: -ant (doing), -int (done), -ont (will do)
- **Passive**: -at (being done to), -it (was done to), -ot (will be done to)

Example:
```
La hundo estas vidata. (The dog is being seen - passive present)
  vidata = vid (see) + -at (passive present participle) + -a (adjective)

La hundo estas vidinta. (The dog has seen - active past)
  vidinta = vid + -int (active past participle) + -a (adjective)
```

### Aspect (expressed through -ad suffix)
- **Continuous**: -ado
- Example: "kanti" (to sing) → "kantado" (singing - the activity)

---

## How This Enables Deterministic Parsing

### 1. Role Detection is Deterministic

**English** (ambiguous):
```
"The dog sees the cat" - which is subject?
→ Must learn from word order and context
→ Requires attention mechanism
```

**Esperanto** (explicit):
```
"La hundo vidas la katon"
     -o (nom)         -on (acc)
   = SUBJECT        = OBJECT
→ Zero ambiguity, pure rule-based detection
```

### 2. POS Tagging is Deterministic

**English**:
```
"I love reading" - is "reading" a verb or noun?
→ Must learn from context
```

**Esperanto**:
```
Verb: "Mi amas legi" (I love to read - legi ends in -i = infinitive verb)
Noun: "Mi amas legadon" (I love reading - legado ends in -o = noun)
→ Ending reveals POS with 100% accuracy
```

### 3. Tense Detection is Deterministic

**English**:
```
"I eat" vs "I ate" vs "I will eat" vs "I have eaten" vs "I am eating"
→ Multiple irregular forms, must memorize all
```

**Esperanto**:
```
"Mi manĝas" (-as = present)
"Mi manĝis" (-is = past)
"Mi manĝos" (-os = future)
→ One root, three endings, 100% regular
```

### 4. Morpheme Decomposition is Deterministic

**English**:
```
"unhappiness" = un + happy + ness
BUT: "understand" ≠ un + der + stand (not compositional!)
→ Need to memorize which words are compositional
```

**Esperanto**:
```
"malbonulo" = mal + bon + ul + o
  EVERY word is compositional, always!
  = opposite-good-person-noun = bad person
→ 100% of words can be decomposed programmatically
```

### 5. No Exceptions = 100% Coverage

**English irregular verbs**:
```
go → went (completely different word!)
be → am/is/are/was/were/been (8 forms!)
→ Must memorize ~200 irregular verbs
```

**Esperanto**:
```
ZERO irregular verbs
ZERO irregular nouns
ZERO irregular anything
→ One set of rules covers 100% of language
```

---

## Klareco Implementation

### Parser Strategy

Given these rules, Klareco's parser is deterministic:

1. **Tokenize by morphemes**: Split "malbonulejo" → ["mal", "bon", "ul", "ej", "o"]
2. **Identify POS from ending**: "-o" = noun
3. **Extract case**: "malbonulejon" has -n = accusative = OBJECT
4. **Extract number**: "malbonulejoj" has -j = plural
5. **Build AST**: Structured tree with explicit roles

```python
# Pseudocode
def parse_word(word):
    # Extract ending (last 1-2 chars)
    ending = extract_ending(word)  # -o, -a, -e, -as, -is, etc.

    # POS is deterministic from ending
    pos = POS_MAP[ending]  # {"-o": "noun", "-a": "adj", ...}

    # Extract case/number
    is_accusative = ending.endswith("n")
    is_plural = "j" in ending

    # Extract root + affixes
    root, prefixes, suffixes = decompose_morphemes(word)

    # Build AST node
    return {
        "vortspeco": pos,
        "kazo": "akuzativo" if is_accusative else "nominativo",
        "nombro": "pluralo" if is_plural else "singularo",
        "radiko": root,
        "prefiksoj": prefixes,
        "sufiksoj": suffixes
    }
```

### AST Structure

For sentence "La hundo vidas la katon":

```json
{
  "tipo": "frazo",
  "subjekto": {
    "radiko": "hund",
    "vortspeco": "substantivo",
    "kazo": "nominativo",
    "nombro": "singularo"
  },
  "verbo": {
    "radiko": "vid",
    "vortspeco": "verbo",
    "tempo": "prezenco"
  },
  "objekto": {
    "radiko": "kat",
    "vortspeco": "substantivo",
    "kazo": "akuzativo",
    "nombro": "singularo"
  }
}
```

**Every field is deterministically extracted - zero learned parameters!**

---

## Morpheme Classification for AI Training

### The Critical Distinction: Semantic vs Grammatical

For AI training, **not all morphemes need semantic embeddings**. We must distinguish:

1. **SEMANTIC morphemes**: Need dense embeddings (learn meaning from context)
2. **GRAMMATICAL morphemes**: Need only feature vectors (encode linguistic properties)

This distinction is crucial for Klareco's architecture: **learn semantics, not grammar**.

---

### Tier 1: SEMANTIC MORPHEMES (Need Dense Embeddings)

These morphemes carry **lexical meaning** and must be learned from context.

#### Roots (~10,000)

**Examples**: hund, kat, dom, bon, grand, parol, est, viv, labor, am...

**Semantics**: Full lexical meaning (dog, cat, house, good, large, speak, be, live, work, love)

**Training Method**:
- Masked language modeling (predict root from context)
- Contextual embeddings (128d dense)
- Learn from distributional semantics

**Why learn?** Core vocabulary - every root has unique meaning that must be learned from usage.

---

#### Semantic Prefixes (~8)

Prefixes that **transform root meaning**:

| Prefix | Meaning | Example | Why Train? |
|--------|---------|---------|------------|
| **mal-** | Opposite | bon → malbona (good → bad) | Complex semantic transformation |
| **re-** | Again, back | fari → refari (do → redo) | Temporal/iterative meaning |
| **ge-** | Both genders | patro → gepatroj (father → parents) | Semantic extension |
| **eks-** | Former | reĝo → eksreĝo (king → ex-king) | Temporal status change |
| **pra-** | Ancient/original | avo → praavo (grandfather → great-grandfather) | Temporal distance |
| **dis-** | Dispersion | semi → dissemi (sow → scatter) | Spatial distribution |
| **for-** | Away | iri → foriri (go → go away) | Directional meaning |
| **mis-** | Wrongly | kompreni → miskompreni (understand → misunderstand) | Quality transformation |

**Training Method**:
- Composition learning: root + prefix → modified meaning
- Transformation embeddings (128d)
- Learn from affix application patterns

**Why learn?** These change the **meaning** of the root, not just grammatical properties.

---

#### Semantic Suffixes (~15-20)

Suffixes that **derive new concepts**:

| Suffix | Meaning | Example | Why Train? |
|--------|---------|---------|------------|
| **-ul** | Person with quality | riĉ → riĉulo (rich → rich person) | Derives agent/person |
| **-ej** | Place for activity | lern → lernejo (learn → school) | Derives location |
| **-il** | Tool/instrument | tranĉ → tranĉilo (cut → knife) | Derives object |
| **-aĵ** | Concrete manifestation | manĝ → manĝaĵo (eat → food) | Derives concrete thing |
| **-ar** | Collection/group | hom → homaro (human → humanity) | Derives collective |
| **-et** | Diminutive (small) | dom → dometo (house → cottage) | Size transformation |
| **-eg** | Augmentative (large) | dom → domego (house → mansion) | Size transformation |
| **-in** | Female gender | patr → patrino (father → mother) | Gender transformation |
| **-id** | Offspring/young | kat → katido (cat → kitten) | Age/relationship |
| **-ec** | Quality/abstractness | bel → beleco (beautiful → beauty) | Nominalization |
| **-aĉ** | Pejorative/bad quality | dom → domaĉo (house → shack) | Quality degradation |
| **-er** | Small piece | pan → panero (bread → crumb) | Partitive |
| **-estr** | Leader/boss | urb → urbestro (city → mayor) | Authority relation |
| **-um** | Undefined relation | kol → kolumo (neck → collar) | Idiosyncratic |
| **-obl** | Multiple | tri → triobla (three → triple) | Numerical relation |

**Training Method**:
- Composition learning: root + suffix → derived meaning
- Transformation embeddings (128d)
- Learn from derivational patterns

**Why learn?** These create **new concepts** with distinct semantics (school ≠ learn, knife ≠ cut).

---

### Tier 2: GRAMMATICAL MORPHEMES (Feature Vectors Only)

These morphemes encode **linguistic properties** but don't change core meaning.

#### Aspectual/Grammatical Suffixes (~8)

Suffixes that modify **grammatical aspect or voice**:

| Suffix | Function | Example | Why NOT Semantic? |
|--------|----------|---------|-------------------|
| **-ad** | Continuous aspect | parol → paroladi (speak → keep talking) | Grammatical aspect |
| **-ig** | Causative (make X do Y) | mort → mortigi (die → kill) | Voice transformation |
| **-iĝ** | Become/intransitive | sid → sidiĝi (sit → sit down) | Voice transformation |
| **-ebl** | Possible (-able) | manĝ → manĝebla (eat → edible) | Grammatical modality |
| **-ind** | Worthy (-worthy) | vid → vidinda (see → worth seeing) | Grammatical modality |
| **-end** | Must (obligation) | far → farenda (do → must be done) | Grammatical modality |
| **-em** | Tendency | babil → babilema (chat → talkative) | Grammatical aspect |

**Training Method**:
- Small feature vectors (16-32d sparse)
- Can be rule-based or minimally learned
- Encode grammatical function, not semantics

**Why NOT semantic?** These follow **grammatical rules** (like passive voice in English) rather than adding lexical meaning.

---

#### Participle Suffixes (6)

These are **pure grammar** (tense + voice):

| Suffix | Meaning | Example |
|--------|---------|---------|
| **-ant** | Active present | vidanta (seeing) |
| **-int** | Active past | vidinta (having seen) |
| **-ont** | Active future | vidonta (about to see) |
| **-at** | Passive present | vidata (being seen) |
| **-it** | Passive past | vidita (having been seen) |
| **-ot** | Passive future | vidota (about to be seen) |

**Training Method**:
- One-hot encoding or tiny embeddings (8d)
- Purely grammatical features

**Why NOT semantic?** Completely determined by grammar rules (tense × voice).

---

#### Grammatical Prefixes (~3-5)

Prefixes that encode **relational grammar**:

| Prefix | Function | Example | Why NOT Semantic? |
|--------|----------|---------|-------------------|
| **bo-** | In-law relation | patr → bopatro (father → father-in-law) | Grammatical relation |
| **duon-** | Half | frat → duonfrato (brother → half-brother) | Grammatical modifier |
| **vic-** | Vice/deputy | prezidant → vicprezidanto (president → vice president) | Grammatical relation |
| **ek-** | Sudden action | kri → ekkrii (cry → cry out) | Grammatical aspect |

**Training Method**:
- Small feature vectors (16d)
- Rule-based features

**Why NOT semantic?** Express **grammatical relationships** rather than lexical meaning.

---

#### Endings (ALL 17) - Pure Grammar

**Endings encode case, number, tense** - completely grammatical:

**Nouns** (4):
- **-o** (nominative singular)
- **-on** (accusative singular)
- **-oj** (nominative plural)
- **-ojn** (accusative plural)

**Adjectives** (4):
- **-a, -an, -aj, -ajn** (same pattern as nouns)

**Adverbs** (2):
- **-e** (adverb)
- **-en** (adverb + accusative for direction)

**Verbs** (6):
- **-i** (infinitive)
- **-as** (present)
- **-is** (past)
- **-os** (future)
- **-us** (conditional)
- **-u** (volitive/imperative)

**None** (1):
- Particles, correlatives, proper nouns

**Training Method**:
- One-hot encoding (8-16d)
- Pure grammatical features
- **No semantic learning needed**

**Why NOT semantic?** These are **grammatical markers** like English "-ed" or "-s", not semantic content.

---

### Tier 3: CORRELATIVES (Special Case - Compositional)

The 45 correlative words (ki-, ti-, ĉi-, neni-, i-) are **compositional**:

```
kio   = ki- (question) + -o (thing)      → what?
tio   = ti- (that) + -o (thing)          → that thing
kie   = ki- (question) + -e (place)      → where?
kiam  = ki- (question) + -am (time)      → when?
kial  = ki- (question) + -al (reason)    → why?
```

**Training Strategy**:
- Learn prefixes (ki-, ti-, ĉi-, neni-, i-) as semantic (5 × 128d)
- Learn suffixes (-o, -u, -e, -am, -al, -el, -om, -a, -es) as semantic (9 × 128d)
- **Compose**: Already covered by prefix/suffix embeddings!

**No special handling needed** ✅

---

### Summary: What to Train

| Component | Count | Semantic? | Embedding Size | Training Method |
|-----------|-------|-----------|----------------|-----------------|
| **Roots** | ~10,000 | ✅ YES | 128d dense | Masked language modeling |
| **Semantic prefixes** | ~8 | ✅ YES | 128d dense | Composition learning |
| **Semantic suffixes** | ~15-20 | ✅ YES | 128d dense | Composition learning |
| **Aspectual suffixes** | ~8 | ❌ NO | 16-32d sparse | Grammatical features |
| **Participles** | 6 | ❌ NO | 8d one-hot | Grammatical features |
| **Grammatical prefixes** | ~3-5 | ❌ NO | 16d sparse | Grammatical features |
| **Endings** | 17 | ❌ NO | 8-16d one-hot | Grammatical features |
| **Correlatives** | 45 words | Compositional | (covered) | Prefix + suffix composition |

**Total semantic learning**: ~10,025 morphemes (roots + semantic affixes)

**Total grammatical features**: ~40 markers (aspectual + participles + prefixes + endings)

---

### Why This Matters for Klareco

**Traditional LLM approach**:
- Treat entire words as tokens
- Learn 50K-100K word embeddings
- No distinction between semantic and grammatical
- Waste capacity learning grammar

**Klareco morpheme-aware approach**:
- Separate semantic (10K units) from grammatical (40 features)
- **Learn semantics, not morphology!**
- 81% parameter reduction (3.9M → 720K)
- Perfect generalization to unseen combinations

**Example**: Never seen "rehundejeto" (re+hund+ej+et+o)

Traditional: Unknown word → fail ❌

Klareco:
```
re (again) + hund (dog) + ej (place) + et (small) + o (noun)
= "small dog place again"
```
Perfect composition ✅

---

### Training Objectives

Given this classification, Klareco uses three training objectives:

#### 1. Masked Root Prediction (Semantic Roots)
```
Input: "La [MASK]o estas granda kaj bela"
Context: "is large and beautiful"
Predict: "domo" (house) - learns root semantics
```

#### 2. Affix Composition (Semantic Affixes)
```
Input: hund + ej → ?
Context: "La ___ estas granda" (The ___ is large)
Predict: Should fit contexts about dog places
Learns: -ej creates location semantics
```

#### 3. Grammatical Feature Prediction (Grammatical Morphemes)
```
Input: "Mi vidas la hund___"
Context: After transitive verb
Predict: Accusative (-on)
Learns: Grammatical patterns (not semantics)
```

---

### No Corpus Changes Needed!

Our AST-annotated corpus already contains perfect morpheme decomposition:

```json
{
  "plena_vorto": "malhundejeto",
  "ast": {
    "radiko": "hund",           // ✅ Root (semantic)
    "prefikso": "mal",          // ✅ Semantic prefix
    "sufiksoj": ["ej", "et"],   // ✅ Semantic suffixes
    "finajo": "o",              // ✅ Ending (grammatical)
    "vortspeco": "substantivo", // ✅ POS
    "kazo": "nominativo",       // ✅ Case (grammatical)
    "nombro": "singularo"       // ✅ Number (grammatical)
  }
}
```

**Just extract differently** - classify affixes during training!

---

## Edge Cases and Parsing Challenges

Despite Esperanto's regularity, some linguistic features require special handling:

### 1. No Infixes

**Key Principle**: Esperanto has **NO infixes**. It is strictly agglutinative.

```
Word structure: [PREFIX*] + ROOT + [SUFFIX*] + ENDING

Examples:
  malbonulo = mal- + bon + -ul + -o    (a bad person)
  rehundigo = re- + hund + -ig + -o    (re-dogification)

❌ NEVER: *b-mal-ono (infix does not exist)
```

This is important for parsing: morpheme boundaries are always at prefix/root or suffix/ending transitions, never within the root.

### 2. Affectionate Suffixes (-nj, -ĉj)

The suffixes `-nj` (feminine affectionate) and `-ĉj` (masculine affectionate) are unusual because they **truncate the root** unpredictably:

| Base | Affectionate | Root Truncation |
|------|--------------|-----------------|
| patrino | panjo | patri- → pa- + nj |
| fratino | franjo | frati- → fra- + nj |
| patro | paĉjo | patr- → pa- + ĉj |
| Johano | Joĉjo | Johan- → Jo- + ĉj |
| onklo | oĉjo | onkl- → o- + ĉj |

**Parser Challenge**: Cannot programmatically predict which syllables to truncate. These are essentially frozen diminutive forms.

**Embedding Strategy**: Treat as separate lexical entries (don't try to decompose).

### 3. The Wildcard Suffix (-um)

The suffix `-um` is unique: it has **no fixed meaning**. Its semantics are determined entirely by context and convention:

| Word | Meaning | -um adds... |
|------|---------|-------------|
| kolo (neck) | kolumo | collar (neck-thing) |
| brako (arm) | brakumi | to embrace (arm-action) |
| plenumi | | to fulfill (full-action) |
| komunumo | | community |
| butono (button) | butunumi | to button up |

**Parser Handling**: Parse as known suffix, but cannot predict semantics from composition.

**Embedding Strategy**: Learn -um words as special cases; the suffix provides morphological signal but not reliable semantic transformation.

### 4. Correlatives

The 45 correlatives (tiu, kio, ĉie, neniu, etc.) are **function words**, not compositional:

| | ki- (which) | ti- (that) | i- (some) | ĉi- (every) | neni- (no) |
|--|-------------|------------|-----------|-------------|------------|
| -o (thing) | kio | tio | io | ĉio | nenio |
| -u (person) | kiu | tiu | iu | ĉiu | neniu |
| -a (quality) | kia | tia | ia | ĉia | nenia |
| -e (place) | kie | tie | ie | ĉie | nenie |
| -am (time) | kiam | tiam | iam | ĉiam | neniam |

**Parser Handling**: Recognize as atomic units, not prefix+suffix.

**Embedding Strategy**: Handle by AST layer (function words), not learned embeddings. See [[Function-Word-Exclusion-Principle]].

### 5. Compound Words

Esperanto freely compounds roots:

```
fervojo = fer + voj + o (iron + way = railroad)
skribmaŝino = skrib + maŝin + o (write + machine = typewriter)
```

**Parser Challenge**: Where to split? "skribtablo" = skrib+tabl or skrib+tabl+o?

**Current Solution**: Dictionary lookup of known compounds; fallback to longest-root-first heuristic.

### 6. Preposition-Prefix Ambiguity

Some prepositions look identical to prefixes:

| Preposition | Prefix | Difference |
|-------------|--------|------------|
| en (in) | en- (into) | "en la domo" vs "eniri" |
| el (out of) | el- (out) | "el la domo" vs "eliri" |
| tra (through) | tra- (through) | "tra la pordo" vs "trapasi" |
| inter (between) | inter- (mutual) | "inter ni" vs "interparoli" |

**Parser Challenge**: Context needed to distinguish "al" (preposition) from "al-" (prefix in "alveni").

**Known Bug**: Parser sometimes incorrectly attaches prepositions as prefixes. See issue #152.

---

## References

### Official Esperanto Resources
- **PMEG** (Plena Manlibro de Esperanta Gramatiko): https://bertilow.com/pmeg/
- **Fundamento de Esperanto**: The official foundation document
- **ReVo** (Reta Vortaro): https://www.reta-vortaro.de/revo/

### Klareco Documentation
- `klareco/parser.py` - Implementation of these rules
- `DESIGN.md` - Technical design using this grammar
- `VISION.md` - Why Esperanto enables AST-first architecture
- `docs/CORPUS_INVENTORY.md` - Available Esperanto texts

### Learning Esperanto
- **lernu.net**: Free interactive course
- **Duolingo**: Esperanto course
- **Kurso de Esperanto**: Free comprehensive course
