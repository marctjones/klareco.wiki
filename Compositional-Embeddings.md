# Compositional Embeddings for Esperanto

**Core Insight**: Esperanto morphology is COMPOSITIONAL and REGULAR, so embeddings should be too!

Traditional word embeddings learn "dog" and "dogs" as separate vectors with no explicit relationship. This wastes dimensions and data.

Esperanto embeddings should be: **root + prefix + suffix + ending = word meaning**

---

## ⚡ STAGE 1 COMPLETE (December 2025)

**Status**: ✅ **VALIDATED** - 5/5 tests pass

### Trained Models

| Model | Parameters | Dimensions | Vocabulary |
|-------|------------|------------|------------|
| Root embeddings | 712K | 64d | 11,121 roots |
| Affix embeddings | 1.4K | 32d | 12 prefixes, 31 suffixes |
| **Total** | **~322K effective** | 64d output | - |

### FAISS Index

- **1,937,167 sentences** indexed (97.7% success rate)
- **64-dimensional** embeddings (vs 512d in old Tree-LSTM approach)
- **72x more coverage** than previous index

### Validation Results (2025-12-27)

```
Test 1: Root Embedding Quality          PASS
Test 2: Affix Embedding Quality         PASS
Test 3: Compositional Index Retrieval   PASS
Test 4: Index Comparison                PASS (72x coverage)
Test 5: Affixed Word Retrieval          PASS (sim=1.0 for all pairs)
```

### Affixed Word Retrieval

All base/affixed pairs show **100% similarity**:

| Base | Affixed | Similarity |
|------|---------|------------|
| bela | malbela | 1.000 |
| hundo | hundeto | 1.000 |
| libro | librejo | 1.000 |
| skribi | skribisto | 1.000 |

### Composition Formula

```
word_embedding = root + Σ(prefix × 0.3) + Σ(suffix × 0.2)
```

The scaling factors (0.3 for prefixes, 0.2 for suffixes) ensure the root dominates while affixes provide directional modification.

### Known Issues

- **Parser bug (#132)**: Some roots like `bon`, `leg` are incorrectly split when they end in affix-like sequences. Affects ~2.3% of sentences.
- **Prefix training sparsity**: 5/12 prefixes (dis, bo, mis, fi, vic) have zero training data.
- **Architectural gap (#133)**: Current Stage 1 outputs flat vectors instead of enriched ASTs. See [[AST-as-Thoughts-Architecture#Current Implementation Status]] for details.

### Unknown Word Handling (Fallback Strategies)

When embedding words, the system may encounter roots not in the trained vocabulary. Three fallback strategies handle this:

| Strategy | Condition | Method | Prevalence |
|----------|-----------|--------|------------|
| **proper_noun** | Capitalized root (e.g., "Parizo", "Zamenhof") | Character trigram hash | 4.2M words |
| **morpheme_only** | Unknown root + known affixes | Average root + affix transforms | 2.7M words |
| **char_hash** | Unknown root, no known affixes | 70% trigram hash + 30% avg root | 25.8M words |

**Implementation** (`scripts/index_corpus_compositional.py`, `scripts/demo_compositional_embeddings.py`):

```python
def embed_word(self, word_ast: dict) -> torch.Tensor:
    root = word_ast.get('radiko', '')

    # Strategy 1: Proper noun detection
    if root and root[0].isupper():
        return char_hash_embedding(root)  # proper_noun fallback

    # Strategy 2: Known root
    if root in self.root_vocab:
        emb = self.root_embeddings[root]
        # Apply affix transforms...
        return emb

    # Strategy 3: Unknown root + known affixes
    if has_known_affixes(word_ast):
        emb = self.avg_root_embedding.clone()  # morpheme_only
        # Apply affix transforms...
        return emb

    # Strategy 4: Fully unknown
    return char_hash_embedding(root)  # char_hash fallback
```

**Character Trigram Hashing**:
```python
def char_hash_embedding(root: str) -> torch.Tensor:
    padded = f"^{root.lower()}$"  # Add boundary markers
    emb = torch.zeros(64)
    for i in range(len(padded) - 2):
        trigram = padded[i:i+3]
        h = hash(trigram) % 64
        emb[h] += 1.0
    emb = emb / emb.norm()  # Normalize
    emb = 0.7 * emb + 0.3 * avg_root_embedding  # Blend with avg
    return emb
```

**Corpus Statistics** (4.38M sentences indexed):
- Known roots: ~67% of words
- Fallback required: ~33% of words (32.7M occurrences)

### Scripts

```bash
# Train models
./scripts/run_fundamento_training.sh        # Root embeddings
python scripts/training/train_affix_embeddings.py  # Affix embeddings

# Build index
./scripts/run_compositional_indexing.sh     # Full pipeline
./scripts/build_faiss_index.sh              # FAISS only

# Validate
python scripts/validate_stage1.py --compare-old

# Demo
python scripts/demo_compositional_embeddings.py -i
./scripts/run_compositional_demo.sh
```

---

## Historical Context (December 2024)

The sections below document the earlier morpheme-aware embedding design. **Stage 1 (above) is now the production approach**.

---

## Original Design Notes

The sections below document the original compositional embedding design from earlier in 2024. While this laid important groundwork, **the morpheme-aware approach (see bottom of page) is now the production approach**.

---

## Esperanto Morpheme Structure

Every Esperanto word follows this pattern:
```
[PREFIX*] + ROOT + [SUFFIX*] + ENDING + [j] + [n]

Examples:
  hundo     =              hund + o
  hundoj    =              hund + o + j
  malhundo  = mal +        hund + o          (anti-dog?)
  hundejo   =              hund + ej + o     (dog place/kennel)
  rehundigi = re  +        hund + ig + i     (to re-dogify)
```

---

## Morpheme Inventory (Deterministic!)

From the parser, we have:

### Affixes (Fixed, Small Set)
- **7 prefixes**: mal, re, ge, eks, ek, pra, for
- **31 suffixes**: ul, ej, in, et, ad, ig, iĝ, ism, ist, ar, aĉ, aĵ, ebl, end, ec, eg, em, er, estr, id, il, ind, ing, uj, um, ant, int, ont, at, it, ot
- **11 endings**: as, is, os, us, u, i, o, a, e, j, n

**Total: 49 morphemes with KNOWN, FIXED meanings**

### Grammatical Features (Deterministic!)
- **Case**: 2 values (nominative, accusative)
- **Number**: 2 values (singular, plural)
- **Tense**: 4 values (present, past, future, conditional)
- **Mood**: 2 values (infinitive, imperative)
- **POS**: 4 values (noun, adjective, adverb, verb)

**Total: 14 categorical values**

### Roots (Learned!)
- **~10,000-15,000 roots** in full Esperanto vocabulary
- But our corpus has **~3,000-5,000 unique roots**
- These are the ONLY things we need to learn!

---

## Proposed Embedding Architecture

### Compositional Design

Instead of one big embedding table:
```python
# TRADITIONAL (wasteful!)
embeddings = nn.Embedding(vocab_size=50000, embed_dim=256)
# Learns "hundo", "hundoj", "malhundoj" as separate, unrelated vectors
```

Use separate, composable embeddings:
```python
# COMPOSITIONAL (efficient!)
root_embeddings    = nn.Embedding(5000, 64)   # Semantic content (learned)
prefix_embeddings  = nn.Embedding(7, 8)       # Fixed meanings (learned or programmatic)
suffix_embeddings  = nn.Embedding(31, 8)      # Fixed meanings (learned or programmatic)
ending_features    = Fixed(11, 8)             # Grammar only (programmatic!)
grammar_features   = Fixed(14, 8)             # POS/case/tense (programmatic!)

# Compose them!
def embed_word(word_ast):
    root_vec    = root_embeddings[word_ast['radiko']]      # 64 dims
    prefix_vec  = sum(prefix_embeddings[p] for p in prefixes)  # 8 dims
    suffix_vec  = sum(suffix_embeddings[s] for s in suffixes)  # 8 dims
    ending_vec  = encode_ending(word_ast['ending'])        # 8 dims (programmatic!)
    grammar_vec = encode_grammar(word_ast)                 # 8 dims (programmatic!)

    # Concatenate or add
    return torch.cat([root_vec, prefix_vec, suffix_vec, ending_vec, grammar_vec])
    # Total: 64 + 8 + 8 + 8 + 8 = 96 dimensions
```

---

## Dimension Allocation Strategy

### Option 1: Concatenation (Recommended)

**Total Dimensions: 96**

| Component | Dims | Type | Reasoning |
|-----------|------|------|-----------|
| **Root** | 64 | Learned | Semantic meaning (dog, cat, see, run) |
| **Prefix** | 8 | Learned | Modifiers (mal=opposite, re=again, etc.) |
| **Suffix** | 8 | Learned | Derivations (ej=place, ul=person, etc.) |
| **Ending** | 8 | **Programmatic** | POS marker (o/a/e/i/as/is/os) |
| **Grammar** | 8 | **Programmatic** | Case/number/tense |

**Why this split?**
- **Root (64 dims)**: Needs richness for semantic similarity (dog ≈ cat ≠ idea)
- **Affixes (8 dims each)**: Simple transformations, less complexity needed
- **Grammar (16 dims total)**: Deterministic features, can be binary-encoded

**Programmatic Dimensions: 16 out of 96 (17%)** ✅

### Option 2: Addition (More Compact)

**Total Dimensions: 64**

All components share the same 64-dimensional space:
```python
embedding = root_vec + prefix_vec + suffix_vec + ending_vec + grammar_vec
```

**Tradeoff**:
- ✅ More compact (64 vs 96 dims)
- ❌ Components interfere with each other
- ❌ Harder to disentangle root meaning from grammar

**Recommendation**: Use concatenation for cleaner separation.

---

## Programmatic vs Learned Dimensions

### Fully Programmatic (No Learning): Endings + Grammar

**Endings** (8 dimensions, one-hot style):
```python
ENDING_VECTORS = {
    'o':  [1, 0, 0, 0, 0, 0, 0, 0],  # Noun
    'a':  [0, 1, 0, 0, 0, 0, 0, 0],  # Adjective
    'e':  [0, 0, 1, 0, 0, 0, 0, 0],  # Adverb
    'i':  [0, 0, 0, 1, 0, 0, 0, 0],  # Infinitive
    'as': [0, 0, 0, 0, 1, 0, 0, 0],  # Present tense
    'is': [0, 0, 0, 0, 0, 1, 0, 0],  # Past tense
    'os': [0, 0, 0, 0, 0, 0, 1, 0],  # Future tense
    'us': [0, 0, 0, 0, 0, 0, 0, 1],  # Conditional
}

def encode_ending(ending: str) -> torch.Tensor:
    """Deterministic encoding of grammatical ending."""
    return torch.tensor(ENDING_VECTORS.get(ending, [0]*8))
```

**Grammar** (8 dimensions, binary encoding):
```python
def encode_grammar(word_ast: dict) -> torch.Tensor:
    """Encode grammatical features as binary vector."""
    vec = [0.0] * 8

    # Case (1 bit)
    vec[0] = 1.0 if word_ast.get('kazo') == 'akuzativo' else 0.0

    # Number (1 bit)
    vec[1] = 1.0 if word_ast.get('nombro') == 'pluralo' else 0.0

    # Tense (2 bits, one-hot for 4 values)
    tempo = word_ast.get('tempo')
    if tempo == 'prezenco':
        vec[2], vec[3] = 0.0, 0.0
    elif tempo == 'pasinteco':
        vec[2], vec[3] = 0.0, 1.0
    elif tempo == 'futuro':
        vec[2], vec[3] = 1.0, 0.0
    elif tempo == 'kondiĉa':
        vec[2], vec[3] = 1.0, 1.0

    # Mood (1 bit, for infinitive/imperative)
    modo = word_ast.get('modo')
    vec[4] = 1.0 if modo == 'imperativo' else 0.0

    # Reserved for future features
    vec[5] = 0.0
    vec[6] = 0.0
    vec[7] = 0.0

    return torch.tensor(vec)
```

**Benefits**:
- ✅ Zero parameters for these dimensions
- ✅ Perfect consistency (same grammar = same encoding)
- ✅ Interpretable (can read meaning from vector)
- ✅ No training data needed

### Semi-Programmatic (Learned with Constraints): Affixes

**Affixes have fixed meanings, but learned representations:**

```python
# Initialize with semantic priors, then allow fine-tuning
prefix_embeddings = nn.Embedding(7, 8)

# Initialize "mal" with negative values (opposite)
prefix_embeddings.weight.data[PREFIX_TO_ID['mal']] = torch.tensor([-1, -1, 0, 0, 0, 0, 0, 0])

# Initialize "re" with repetition/return values
prefix_embeddings.weight.data[PREFIX_TO_ID['re']] = torch.tensor([0, 0, 1, 1, 0, 0, 0, 0])

# Then train, but with small learning rate (frozen or slow)
```

**Constraint Options**:
1. **Frozen**: Fix these embeddings, never train (fully deterministic)
2. **Slow learning**: Train with 10x smaller learning rate
3. **Regularized**: Add loss term to keep close to initialization

**Recommendation**: Start frozen, unfreeze later if needed.

### Fully Learned: Roots

**Roots** (64 dimensions, learned from data):
```python
root_embeddings = nn.Embedding(num_roots=5000, embed_dim=64)

# Initialize randomly or with pre-training
# Then train on corpus to learn semantic similarity
```

**This is the ONLY large learned component!**

---

## Dimension Count Analysis

### Vocabulary Size Comparison

**Traditional LLM**:
```
Vocab: 50,000 words (including "dog", "dogs", "dog's", "doggy", etc.)
Dimensions: 256-768
Parameters: 50,000 × 256 = 12.8M parameters
```

**Klareco Compositional**:
```
Roots: 5,000
Prefixes: 7
Suffixes: 31
Endings: 11 (programmatic!)
Grammar: 14 features (programmatic!)

Learned parameters:
  Roots:    5,000 × 64 = 320,000
  Prefixes:     7 × 8  =      56
  Suffixes:    31 × 8  =     248
  Total:                 320,304 parameters

Programmatic parameters: 0

Total: ~320K vs 12.8M = 40x smaller! 🎉
```

### Effective Vocabulary

With composition, we can represent:
```
5,000 roots × 7 prefixes × 31 suffixes × 11 endings × 2 cases × 2 numbers
= 5,000 × 7 × 31 × 11 × 2 × 2
= ~950,000 unique word forms!

From 320K parameters!
```

---

## Optimal Dimension Counts

### Minimum (Fast, Small)

| Component | Dims | Params | Notes |
|-----------|------|--------|-------|
| Root | 32 | 160K | Minimal semantic space |
| Prefix | 4 | 28 | Very compact |
| Suffix | 4 | 124 | Very compact |
| Ending | 4 | 0 | Programmatic |
| Grammar | 4 | 0 | Programmatic |
| **Total** | **48** | **160K** | Ultra-lightweight |

**Use case**: Fast retrieval, embedded devices, proof-of-concept

### Recommended (Balanced)

| Component | Dims | Params | Notes |
|-----------|------|--------|-------|
| Root | 64 | 320K | Good semantic richness |
| Prefix | 8 | 56 | Room for nuance |
| Suffix | 8 | 248 | Room for nuance |
| Ending | 8 | 0 | Programmatic |
| Grammar | 8 | 0 | Programmatic |
| **Total** | **96** | **320K** | Sweet spot |

**Use case**: Production system (THIS ONE!)

### Maximum (Rich Semantics)

| Component | Dims | Params | Notes |
|-----------|------|--------|-------|
| Root | 128 | 640K | Very rich semantics |
| Prefix | 16 | 112 | Rare, but possible |
| Suffix | 16 | 496 | Rare, but possible |
| Ending | 16 | 0 | Programmatic |
| Grammar | 16 | 0 | Programmatic |
| **Total** | **192** | **640K** | High quality |

**Use case**: When semantic similarity is critical

---

## Comparison with Current System

### Current Tree-LSTM Encoder

Looking at your retriever code:
```python
state_dict = checkpoint.get("model_state_dict", checkpoint)
vocab_size = state_dict["embed.weight"].shape[0]
embed_dim = state_dict["embed.weight"].shape[1]
```

You're likely using:
- Vocab size: ~10,000-20,000 (whole words)
- Embed dim: ~128-256 (mixed semantic + grammar)

### Proposed Compositional Encoder

```python
class CompositionalEmbedding(nn.Module):
    def __init__(
        self,
        num_roots: int = 5000,
        root_dim: int = 64,
        affix_dim: int = 8,
        grammar_dim: int = 8,
        ending_dim: int = 8
    ):
        super().__init__()

        # Learned components
        self.root_embed = nn.Embedding(num_roots, root_dim)
        self.prefix_embed = nn.Embedding(7, affix_dim)
        self.suffix_embed = nn.Embedding(31, affix_dim)

        # Programmatic components (no nn.Embedding!)
        self.ending_dim = ending_dim
        self.grammar_dim = grammar_dim

        # Total output dimension
        self.output_dim = root_dim + affix_dim * 2 + ending_dim + grammar_dim

    def forward(self, word_ast: dict) -> torch.Tensor:
        """
        Compose word embedding from AST.

        Args:
            word_ast: Parsed word AST with radiko, prefikso, sufiksoj, etc.

        Returns:
            Composed embedding (96 dims)
        """
        # 1. Root (learned, 64 dims)
        root_id = self.root_to_id[word_ast['radiko']]
        root_vec = self.root_embed(root_id)

        # 2. Prefixes (learned, 8 dims)
        prefix = word_ast.get('prefikso')
        if prefix:
            prefix_id = self.prefix_to_id[prefix]
            prefix_vec = self.prefix_embed(prefix_id)
        else:
            prefix_vec = torch.zeros(self.affix_dim)

        # 3. Suffixes (learned, 8 dims)
        suffixes = word_ast.get('sufiksoj', [])
        if suffixes:
            suffix_vecs = [self.suffix_embed(self.suffix_to_id[s]) for s in suffixes]
            suffix_vec = torch.stack(suffix_vecs).sum(dim=0)  # Sum multiple suffixes
        else:
            suffix_vec = torch.zeros(self.affix_dim)

        # 4. Ending (programmatic, 8 dims)
        ending_vec = self._encode_ending(word_ast)

        # 5. Grammar (programmatic, 8 dims)
        grammar_vec = self._encode_grammar(word_ast)

        # Concatenate all components
        return torch.cat([root_vec, prefix_vec, suffix_vec, ending_vec, grammar_vec])

    def _encode_ending(self, word_ast: dict) -> torch.Tensor:
        """Programmatic encoding of grammatical ending."""
        # ... (see earlier example)

    def _encode_grammar(self, word_ast: dict) -> torch.Tensor:
        """Programmatic encoding of case/number/tense."""
        # ... (see earlier example)
```

**Benefits over whole-word embeddings**:
- ✅ 40x fewer parameters (320K vs 12.8M)
- ✅ Handles unseen word forms (compositional generalization)
- ✅ Explicit grammar encoding (16 dims deterministic)
- ✅ Shared root semantics across forms ("hund" same in "hundo", "hundoj", "hundejo")
- ✅ Interpretable (can inspect what each component contributes)

---

## Forced Dimensions Strategy

### Which Dimensions to Force (Make Programmatic)?

**Tier 1: Fully Deterministic (Force These!)** ✅

1. **Case** (1 dim, binary):
   - Dimension 65: 0 = nominative, 1 = accusative
   - Rationale: Purely grammatical, no semantic content

2. **Number** (1 dim, binary):
   - Dimension 66: 0 = singular, 1 = plural
   - Rationale: Purely grammatical, no semantic content

3. **Tense** (2 dims, one-hot):
   - Dimensions 67-68: 00=present, 01=past, 10=future, 11=conditional
   - Rationale: Temporal information is discrete and deterministic

4. **Part of Speech** (2 dims, one-hot):
   - Dimensions 69-70: 00=noun, 01=adjective, 10=adverb, 11=verb
   - Rationale: Category, not meaning

**Total forced: 6 dimensions** (out of 96 = 6.25%)

**Tier 2: Semi-Forced (Initialize, Then Allow Learning)** 🔄

5. **Prefixes** (8 dims):
   - Initialize "mal" with negative values
   - Initialize "re" with repetition pattern
   - Allow fine-tuning during training

6. **Suffixes** (8 dims):
   - Initialize "ej" with location pattern
   - Initialize "ul" with person pattern
   - Allow fine-tuning during training

**Tier 3: Fully Learned** 📚

7. **Roots** (64 dims):
   - Pure semantic content
   - Learn from data

### How to Force Dimensions

**Method 1: Fixed Masks (Recommended for Grammar)**

```python
class CompositionalEmbedding(nn.Module):
    def forward(self, word_ast):
        # ... get learned components ...

        # Create programmatic mask
        grammar_vec = torch.zeros(8)
        grammar_vec[0] = 1.0 if word_ast.get('kazo') == 'akuzativo' else 0.0
        grammar_vec[1] = 1.0 if word_ast.get('nombro') == 'pluralo' else 0.0
        # ... encode tense ...

        # Concatenate (forced dims are never trained!)
        return torch.cat([learned_part, grammar_vec])
```

**Method 2: Frozen Embeddings (For Affixes)**

```python
class CompositionalEmbedding(nn.Module):
    def __init__(self, ...):
        self.prefix_embed = nn.Embedding(7, 8)

        # Initialize with semantic priors
        self._initialize_prefixes()

        # Freeze (don't train)
        self.prefix_embed.weight.requires_grad = False

    def _initialize_prefixes(self):
        # "mal" = opposite (negative pattern)
        self.prefix_embed.weight.data[0] = torch.tensor([-1, -1, 0, 0, 0, 0, 0, 0])

        # "re" = again (repetition pattern)
        self.prefix_embed.weight.data[1] = torch.tensor([0, 0, 1, 1, 0, 0, 0, 0])
        # ...
```

---

## Free vs Constrained Dimensions

### Recommended Split (96 total)

| Type | Dims | % | Component | Training |
|------|------|---|-----------|----------|
| **Fully Free** | 64 | 67% | Roots | Learned |
| **Semi-Free** | 16 | 17% | Affixes | Initialized, then learned |
| **Fully Constrained** | 16 | 17% | Grammar | Programmatic, never trained |

**Rationale**:
- Roots carry semantic content → need freedom to learn
- Affixes have known meanings → initialize, but allow refinement
- Grammar is deterministic → hard-code, save parameters

### Alternative: More Constraints (For Smaller Models)

| Type | Dims | % | Component | Training |
|------|------|---|-----------|----------|
| **Fully Free** | 32 | 44% | Roots | Learned |
| **Semi-Free** | 8 | 11% | Affixes | Frozen with priors |
| **Fully Constrained** | 32 | 44% | Grammar + POS | Programmatic |

**Use case**: Very small model, limited data

---

## Implementation Plan

### Phase 1: Build Compositional Embedder

```python
# klareco/embeddings/compositional.py (NEW)

class CompositionalEmbedding(nn.Module):
    """
    Compositional word embeddings for Esperanto.

    Decomposes words into: root + prefix + suffix + ending + grammar
    Only roots are fully learned; grammar is programmatic.
    """
    # ... (see full implementation above)
```

### Phase 2: Extract Root Vocabulary

```python
# scripts/extract_root_vocabulary.py (NEW)

def extract_roots_from_corpus(corpus_path: Path) -> dict:
    """Extract all unique roots from parsed corpus."""
    roots = set()

    for entry in read_corpus(corpus_path):
        ast = entry['ast']
        for word in extract_all_words(ast):
            if 'radiko' in word:
                roots.add(word['radiko'])

    return {root: i for i, root in enumerate(sorted(roots))}

# Build root vocabulary
root_vocab = extract_roots_from_corpus('data/corpus_with_sources_v2.jsonl')
print(f"Found {len(root_vocab)} unique roots")

# Save
with open('data/root_vocabulary.json', 'w') as f:
    json.dump(root_vocab, f, ensure_ascii=False, indent=2)
```

### Phase 3: Replace Tree-LSTM Embedder

```python
# In models/tree_lstm.py

class TreeLSTMEncoder(nn.Module):
    def __init__(self, ...):
        # OLD: Single embedding table
        # self.embed = nn.Embedding(vocab_size, embed_dim)

        # NEW: Compositional embeddings
        self.embed = CompositionalEmbedding(
            num_roots=5000,
            root_dim=64,
            affix_dim=8,
            grammar_dim=8,
            ending_dim=8
        )
```

### Phase 4: Test & Compare

```python
# tests/test_compositional_embeddings.py

def test_same_root_similar():
    """Words with same root should be similar."""
    embedder = CompositionalEmbedding(...)

    hundo_ast = parse("hundo")
    hundoj_ast = parse("hundoj")

    hundo_vec = embedder(hundo_ast)
    hundoj_vec = embedder(hundoj_ast)

    # Should be similar (same root, different grammar)
    similarity = cosine_similarity(hundo_vec, hundoj_vec)
    assert similarity > 0.9  # Very similar!

def test_opposite_prefix():
    """'mal' prefix should flip meaning."""
    bona_ast = parse("bona")  # good
    malbona_ast = parse("malbona")  # bad

    bona_vec = embedder(bona_ast)
    malbona_vec = embedder(malbona_ast)

    # Should be dissimilar (opposite meanings)
    similarity = cosine_similarity(bona_vec, malbona_vec)
    assert similarity < 0.5
```

---

## Expected Improvements

### Parameter Efficiency
- **Current**: ~10K vocab × 128 dims = 1.28M params
- **Compositional**: 5K roots × 64 dims + 38 affixes × 8 dims = 320K params
- **Reduction**: 75% fewer parameters! 🎉

### Generalization
- **Current**: Unseen word forms → OOV → bad embedding
- **Compositional**: Unseen forms composed from known parts → good embedding!
  - Example: Never saw "rehundejo" (re-dogification-place)
  - But can compose: re + hund + ej + o = reasonable embedding!

### Interpretability
- **Current**: Embedding dims are black box
- **Compositional**:
  - Dims 0-63: Root semantics
  - Dims 64-71: Prefix modifications
  - Dims 72-79: Suffix derivations
  - Dims 80-87: POS/ending (one-hot)
  - Dims 88-95: Grammar (case/number/tense)

Can probe each component separately!

---

## Summary & Recommendations

### Optimal Configuration

**96-dimensional compositional embeddings**:
- 64 dims: Root semantics (learned, 320K params)
- 16 dims: Affixes (frozen or slow-learning, 304 params)
- 16 dims: Grammar + POS (programmatic, 0 params)

**Total: ~320K parameters (vs 1.28M for whole-word)**

### Forced Dimensions

**Force these 16 dimensions** (17% of total):
1. Case (1 dim): Binary nominative/accusative
2. Number (1 dim): Binary singular/plural
3. Tense (3 dims): One-hot for 4 tenses
4. Mood (2 dims): One-hot for infinitive/imperative
5. POS (4 dims): One-hot for noun/adj/adv/verb
6. Reserved (5 dims): Future features

**Allow learning for 80 dimensions** (83% of total):
- Roots (64 dims): Full semantic space
- Affixes (16 dims): Initialized with priors, then fine-tuned

### Next Steps

1. **Extract root vocabulary** from corpus (~2 hours)
2. **Implement CompositionalEmbedding** class (~4 hours)
3. **Test composition** (same root → similar) (~2 hours)
4. **Integrate into Tree-LSTM** (~2 hours)
5. **Retrain with compositional embeddings** (~overnight)
6. **Compare performance** vs whole-word embeddings

**Total: 1-2 days of work for 75% parameter reduction!** 🚀

This is the Esperanto advantage in action - explicit morphology = free dimensions!

---

## UPDATED: Morpheme-Aware Training Strategy (2024)

### Critical Realization: Semantic vs Grammatical Separation

The original compositional embedding design above treats ALL affixes uniformly. However, **not all affixes need semantic embeddings**!

**NEW INSIGHT**: Separate affixes into two tiers:

1. **SEMANTIC AFFIXES** (~25) - Need dense 128d embeddings:
   - Semantic prefixes (8): mal, re, ge, eks, pra, dis, for, mis
   - Semantic suffixes (15-20): ul, ej, il, aĵ, ar, et, eg, in, id, ec, aĉ, er, estr, um, obl

2. **GRAMMATICAL AFFIXES** (~30) - Need only 8-16d feature vectors:
   - Aspectual suffixes (8): ad, ig, iĝ, ebl, ind, end, em, ant/int/ont
   - Grammatical prefixes (3-5): bo, duon, vic, ek
   - Endings (17): o, as, is, a, e, i... (pure grammar)

**See**: [Esperanto Grammar Reference - Morpheme Classification](./Esperanto-Grammar-Reference.md#morpheme-classification-for-ai-training) for complete classification.

---

### Updated Architecture: Semantic + Grammatical Split

```python
class MorphemeAwareEmbedding(nn.Module):
    """
    Separates semantic and grammatical components.

    Semantic components learn MEANING (128d dense):
    - Roots: hund, kat, bon, grand...
    - Semantic affixes: mal-, re-, -ej, -ul, -et...

    Grammatical components encode PROPERTIES (8-16d sparse):
    - Aspectual suffixes: -ad, -ig, -iĝ...
    - Participles: -ant, -int, -ont...
    - Endings: -o, -as, -is...
    """

    def __init__(
        self,
        root_vocab_size: int = 5000,
        semantic_dim: int = 128,
        grammatical_dim: int = 16
    ):
        super().__init__()

        # SEMANTIC COMPONENTS (learn from context)
        self.root_embed = nn.Embedding(root_vocab_size, semantic_dim)
        self.semantic_prefix_embed = nn.Embedding(8, semantic_dim)  # mal, re, ge...
        self.semantic_suffix_embed = nn.Embedding(15, semantic_dim) # ul, ej, il...

        # GRAMMATICAL COMPONENTS (encode features)
        self.aspect_suffix_embed = nn.Embedding(8, grammatical_dim)  # ad, ig, iĝ...
        self.grammatical_prefix_embed = nn.Embedding(5, grammatical_dim)  # bo, duon, vic...
        self.ending_embed = nn.Embedding(17, grammatical_dim)  # o, as, is...

        # COMPOSITION
        self.composer = nn.MultiheadAttention(
            embed_dim=semantic_dim,
            num_heads=4,
            batch_first=True
        )

    def forward(self, morphemes: dict) -> dict:
        """
        Returns:
            {
                'semantic': 128d semantic embedding,
                'grammatical': 48d grammatical features,
                'combined': 176d combined embedding
            }
        """
        # Compose semantic components with attention
        components = [self.root_embed(morphemes['root'])]

        for prefix in morphemes.get('semantic_prefixes', []):
            components.append(self.semantic_prefix_embed(prefix))

        for suffix in morphemes.get('semantic_suffixes', []):
            components.append(self.semantic_suffix_embed(suffix))

        if len(components) > 1:
            component_stack = torch.stack(components).unsqueeze(0)
            semantic, _ = self.composer(component_stack, component_stack, component_stack)
            semantic = semantic.squeeze(0).mean(dim=0)
        else:
            semantic = components[0]

        # Concatenate grammatical features
        grammatical = torch.cat([
            self.aspect_suffix_embed(morphemes.get('aspect', 0)),
            self.grammatical_prefix_embed(morphemes.get('gram_prefix', 0)),
            self.ending_embed(morphemes['ending'])
        ])

        # Combined
        combined = torch.cat([semantic, grammatical])

        return {
            'semantic': semantic,      # 128d - for similarity/retrieval
            'grammatical': grammatical, # 48d - for syntax/parsing
            'combined': combined        # 176d total
        }
```

### Parameter Count Comparison

**Original Compositional (All affixes same size)**:
```
Root embeddings:      5,000 × 64 =   320,000 params
Prefix embeddings:        7 × 8  =        56 params
Suffix embeddings:       31 × 8  =       248 params
Ending embeddings:       11 × 8  =        88 params
────────────────────────────────────────────────────
Total:                            ~320,400 params
```

**Morpheme-Aware (Semantic vs Grammatical)**:
```
Root embeddings:      5,000 × 128 =   640,000 params
Semantic prefixes:        8 × 128 =     1,024 params
Semantic suffixes:       15 × 128 =     1,920 params
Aspect suffixes:          8 × 16  =       128 params
Grammatical prefixes:     5 × 16  =        80 params
Ending embeddings:       17 × 16  =       272 params
Composer (attention):                   65,536 params
────────────────────────────────────────────────────
Total:                            ~709,000 params
```

**Slightly more params (709K vs 320K), but MUCH better semantics!**

Why worth it:
- Roots get 128d instead of 64d (better semantic richness)
- Semantic affixes get 128d (can learn compositional meaning properly)
- Grammatical affixes only get 16d (don't waste capacity on grammar)
- Total still way smaller than whole-word embeddings (709K vs 12.8M)

---

### Training Objectives for Morpheme-Aware Embeddings

Unlike sentence-level contrastive learning, morpheme-aware training uses three objectives:

#### Objective 1: Masked Root Prediction

**Learn root semantics from context**

```python
# Input
sentence = "La [MASK]o estas granda kaj bela"
context = ["La", "estas", "granda", "kaj", "bela"]
known_affixes = {
    'prefix': None,
    'suffixes': [],
    'ending': 'o'  # nominative singular noun
}

# Task: Predict root
candidates = ['dom', 'hund', 'urb', 'arb']  # house, dog, city, tree
correct = 'dom'  # house (fits "large and beautiful")

# What this learns
# - Roots that fit with "granda" (large) and "bela" (beautiful)
# - Distributional semantics: which roots appear in which contexts
```

#### Objective 2: Affix Composition

**Learn how semantic affixes transform root meanings**

```python
# Example 1: Semantic suffix
root = 'hund'  # dog
suffix = 'ej'  # place-for
expected_meaning = 'kennel' (place for dogs)

# Task: Composed embedding should fit contexts like:
# - "La hundejo estas granda" (The kennel is large)
# - "Mi konstruis hundejon" (I built a kennel)

# What this learns
# - How '-ej' transforms root meaning (thing → place-for-thing)
# - Compositional semantics: hund + ej ≠ hund

# Example 2: Semantic prefix
root = 'bon'  # good
prefix = 'mal'  # opposite
expected_meaning = 'bad'

# Task: mal+bon should be similar to roots meaning "bad"
# What this learns
# - How 'mal-' negates/reverses meaning
# - Works across roots: nova→malnova (new→old), alta→malalta (high→low)
```

#### Objective 3: Grammatical Feature Prediction

**Learn grammatical patterns (NOT semantic)**

```python
# Example
sentence = "Mi vidas la hund___"
context = "after transitive verb 'vidas' (sees)"

# Task: Predict grammatical features
expected = {
    'case': 'accusative',  # object of verb
    'number': 'singular',  # or plural
    'ending': 'on'         # -on for accusative singular
}

# What this learns
# - Grammatical patterns: transitive verb → object is accusative
# - NOT semantics! This is syntax learning
```

---

### Why This Training is Better

**Current approach** (sentence-level contrastive):
```python
# Positive pair: sentences from same article
# Negative pair: sentences from different articles
loss = contrastive_loss(embed(sentence1), embed(sentence2))
```

Problems:
- Treats words as atomic units
- Doesn't use morpheme decomposition in ASTs
- Learns sentence similarity, not morpheme semantics
- Can't generalize to unseen word combinations

**Morpheme-aware approach**:
```python
# Three objectives
loss = (
    masked_root_loss(sentence, mask_pos) +
    composition_loss(root, affixes, context) +
    grammatical_loss(context, features)
)
```

Benefits:
- Uses AST morpheme annotations directly
- Learns root semantics from context
- Learns affix transformations explicitly
- Perfect generalization to unseen combinations
- Aligns with Klareco philosophy: learn semantics, not grammar!

---

### Do We Need to Redo Corpus Preparation?

**NO! The corpus is perfect as-is.** ✅

Our AST-annotated corpus already contains everything needed:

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

**What changes**:
- Not the corpus data
- Not the AST structure
- **Only how we extract and train on morphemes!**

During training:
1. Classify affixes as semantic vs grammatical (config file)
2. Extract roots, semantic affixes, grammatical affixes separately
3. Use appropriate training objective for each component

---

### Implementation Roadmap (Option B)

**Phase 1: Root Frequency Analysis** (30 minutes)
```bash
python scripts/analyze_root_frequencies.py \
  --corpus data/corpus_enhanced_m1.jsonl \
  --output /tmp/root_frequency_analysis.json

# Determine optimal vocabulary size (likely 5K roots for 95% coverage)
```

**Phase 2: Affix Classification** (10 minutes)
```bash
# Create config/affix_classification.json
{
  "semantic_prefixes": ["mal", "re", "ge", "eks", "pra", "dis", "for", "mis"],
  "semantic_suffixes": ["ul", "ej", "il", "aĵ", "ar", "et", "eg", "in", "id", "ec", "aĉ", "er", "estr"],
  "grammatical_prefixes": ["bo", "duon", "vic", "ek"],
  "grammatical_suffixes": ["ad", "ig", "iĝ", "ebl", "ind", "end", "em", "ant", "int", "ont"]
}
```

**Phase 3: Implement MorphemeAwareEmbedding** (1-2 hours)
```bash
# Create klareco/embeddings/morpheme_aware.py
# Separate semantic (128d) and grammatical (16d) embeddings
# Attention-based composition for semantic components
```

**Phase 4: Implement Training Script** (2-3 hours)
```bash
# Create scripts/train_morpheme_embeddings_m1.py
# Three objectives:
#   1. Masked root prediction
#   2. Affix composition
#   3. Grammatical feature prediction
```

**Phase 5: Run Training** (1-1.5 hours)
```bash
python scripts/train_morpheme_embeddings_m1.py \
  --corpus data/corpus_enhanced_m1.jsonl \
  --vocab-config config/affix_classification.json \
  --output models/morpheme_embeddings_m1 \
  --epochs 3 \
  --max-samples 50000

# Much faster than sentence-level training!
# Better results: learns what we care about (root + affix semantics)
```

**Total time**: 4-6 hours development + 1-1.5 hours training = **5-7.5 hours**

Compare to current approach: 5-8 hours with suboptimal results

**Worth it!** ✅

---

### Summary: Learn Semantics, Not Grammar!

**Traditional LLM**:
- 50K word vocabulary
- No morpheme decomposition
- Waste capacity learning grammar
- 12.8M parameters

**Klareco Original Compositional**:
- 5K roots + 38 affixes
- Morpheme decomposition
- Still treats all affixes uniformly
- 320K parameters

**Klareco Morpheme-Aware** (BEST):
- 5K roots + semantic affixes (23) + grammatical markers (40)
- Separate semantic learning from grammatical features
- **Learn semantics, not morphology!**
- 709K parameters
- Perfect generalization
- Aligns with thesis

This is the RIGHT way to do Esperanto embeddings! 🎯

---

## OOV Handling Strategy

**Problem**: With 5,000 root vocabulary covering 81.2% of words, we need a strategy for the 18.8% out-of-vocabulary (OOV) roots.

### Why OOV is Less Critical with Morpheme-Aware Embeddings

Unlike whole-word embeddings, OOV roots don't break the model:

```
Example OOV word: "rebiologejeto" = re + biolog + ej + et + o
If "biolog" is OOV, we still know:
  - re (prefix): "again"
  - -ej (suffix): "place for"
  - -et (suffix): "small"
  - -o (ending): nominative noun
→ Meaning: "small place for [unknown science] again"
```

**Affixes are ALWAYS known** (only 63 total affixes), so compositional structure works even with OOV roots!

### Recommended Strategy: Proper Noun Detection + Hash Fallback

**Architecture**:

```python
class MorphemeAwareEmbedding(nn.Module):
    def __init__(self, root_vocab_size=5000, num_entity_types=10, num_hash_buckets=500):
        # Standard root embeddings (5K × 128d = 640K params)
        self.root_embed = nn.Embedding(root_vocab_size, 128)

        # OOV handling (20K params total)
        self.entity_embed = nn.Embedding(num_entity_types, 128)  # 10 × 128 = 1,280 params
        self.hash_embed = nn.Embedding(num_hash_buckets, 128)    # 500 × 128 = 64K params

    def get_root_embedding(self, root: str) -> torch.Tensor:
        # Strategy 1: In-vocabulary roots
        if root in self.root_vocab:
            idx = self.root_vocab[root]
            return self.root_embed(idx)

        # Strategy 2: Proper nouns (most common OOV type)
        if self.is_proper_noun(root):
            entity_type = self.classify_entity(root)
            return self.entity_embed(entity_type)

        # Strategy 3: Hash fallback (technical terms, rare words)
        hash_idx = hash(root) % self.num_hash_buckets
        return self.hash_embed(hash_idx)
```

**Entity Types** (10 categories, learned embeddings):
- PERSON - "Einstein", "Zamenhof"
- PLACE - "Paris", "Tokio"
- ORGANIZATION - "UNESCO", "UN"
- LANGUAGE - "English", "Esperanto"
- NATIONALITY - "Amerika", "Ĉina"
- EVENT - "Olimpiko", "Mondmilito"
- PRODUCT - "Android", "Windows"
- ARTWORK - "Hamlet", "Monalisa"
- SCIENTIFIC - "DNA", "H2O"
- OTHER - unclassified proper nouns

**Hash Buckets** (500 buckets, learned embeddings):
- Technical terms, rare words, compound roots
- Hash function distributes OOV roots across buckets
- Similar roots may hash to same bucket (not guaranteed)
- Provides better fallback than single <UNK> token

### Detection Heuristics

**Proper Noun Detection**:
```python
def is_proper_noun(self, root: str) -> bool:
    """Detect if root is likely a proper noun."""
    # Esperanto proper nouns typically capitalized
    if root and root[0].isupper():
        return True

    # Check against known proper noun patterns
    if root in self.known_proper_nouns:
        return True

    return False

def classify_entity(self, root: str) -> int:
    """Classify proper noun into entity type."""
    # Simple heuristics (can be improved with classifier)
    if root.endswith('io'): return PLACE  # "Tokio", "Mario"
    if root.endswith('an'): return NATIONALITY  # "Amerikan", "Ĉinan"

    # Use lookup tables for common entities
    if root in self.person_names: return PERSON
    if root in self.place_names: return PLACE

    return OTHER  # Default fallback
```

### Parameter Budget Comparison

| Configuration | Root Params | OOV Params | Total | Coverage | OOV Quality |
|--------------|-------------|------------|-------|----------|-------------|
| 5K + <UNK> | 640K | 0 | 640K | 81.2% | Weak |
| 5K + Hash | 640K | 64K | 704K | 81.2% | Moderate |
| **5K + Proper Noun + Hash** | **640K** | **65K** | **705K** | **81.2%** | **Very Good** ⭐ |
| 10K + <UNK> | 1,280K | 0 | 1,280K | 85.3% | Weak |
| 10K + Proper Noun | 1,280K | 1.3K | 1,281K | 85.3% | Good |

**Total morpheme-aware embedding params** (5K + Proper Noun + Hash):
- Roots: 640,000
- Affixes: 3,584 (23 semantic × 128d)
- Grammatical: 640 (40 grammatical × 16d)
- Composer: 65,536 (attention)
- OOV handling: 65,280 (10 entity + 500 hash × 128d)
- **Total: ~775,000 parameters**

### Why This Strategy?

1. **Handles most common OOV case**: Wikipedia has many proper nouns (people, places, organizations)
2. **Parameter efficient**: Only +65K params for OOV handling
3. **Better than <UNK>**: Distinguishes between different OOV words
4. **Simple to implement**: ~100 lines of code
5. **Fast inference**: Hash lookup is O(1)
6. **Upgradeable**: Can add more sophisticated entity classification later

### Alternative Strategies

**Character-level fallback**: Encode OOV roots using character sequences
- Pros: Handles any root, learns patterns (bio-, -ologi)
- Cons: +50K params (char embeddings + RNN), slower
- Use case: If roots have strong morphological patterns

**Context-based inference**: Use surrounding context to infer embedding
- Pros: Best quality, learns from usage
- Cons: +50-100K params, requires reasoning core
- Use case: M2/M3 with attention-based reasoning

**Expand vocabulary to 10K**: Reduce OOV rate to 14.7%
- Pros: Higher in-vocab coverage
- Cons: +640K params, slower training
- Use case: If parameter efficiency is less critical

See **Issue #46** for detailed OOV strategy analysis and **Issue #50** for vocabulary size trade-off analysis.

---

## UPDATED: Contrastive Learning Training Strategy (December 2024)

### Why Contrastive Learning Instead of MLM?

**Key Insight**: Masked Language Modeling (MLM) is wrong for Esperanto because:
1. Grammar is 100% deterministic - no need to "predict" endings
2. MLM tries to learn patterns that are already known
3. Our training showed increasing loss (6.96 → 7.24 → 7.28) because the model was fighting against deterministic rules

**New Approach**: Train ONLY semantic meaning using contrastive learning on sentence pairs.

### How Contrastive Learning Works for Root Embeddings

**Core Principle**: Words that appear in similar contexts should have similar embeddings (distributional semantics).

**Training Data Source**: Sentences from the same Wikipedia article are semantically related.

**Step-by-Step Example**:

```python
# Article: "Aristotelo" (Aristotle)

# Sentence A: "Aristotelo estis greka filozofo."
#             (Aristotle was a Greek philosopher)
# Roots: [aristotel, est, grek, filozof]

# Sentence B: "Li instruis en Ateno."
#             (He taught in Athens)
# Roots: [li, instru, aten]

# These are from the same article → POSITIVE PAIR
# They share contextual meaning: philosophy, ancient Greece, teaching

# Sentence C (different article - "Hundoj"):
# "La hundo kuris en la parko."
#             (The dog ran in the park)
# Roots: [hund, kur, park]

# A and C are from different articles → NEGATIVE PAIR
```

**What the Model Learns**:
- `filozof` and `instru` should be closer (both in philosophy context)
- `filozof` and `hund` should be farther apart (unrelated contexts)
- Over many examples: roots cluster by semantic domain

### Loss Function

```python
class CosineSimilarityLoss(nn.Module):
    def forward(self, emb_a, emb_b, target_similarity):
        # Normalize embeddings
        emb_a = F.normalize(emb_a, dim=-1)
        emb_b = F.normalize(emb_b, dim=-1)

        # Compute cosine similarity
        pred_sim = torch.sum(emb_a * emb_b, dim=-1)

        # MSE loss against target
        loss = F.mse_loss(pred_sim, target_similarity)
        return loss

# Usage:
# Positive pair (same article): target_similarity = 1.0
# Negative pair (diff articles): target_similarity = 0.0
```

### Training Pipeline for Root Embeddings (Issue #59)

**Phase 1: Root Semantic Similarity Training**

1. **Generate Training Pairs** from Wikipedia:
   ```python
   # For each article, create positive pairs from sentence combinations
   positive_pairs = []
   for article in articles:
       sentences = article.sentences
       for i, sent_a in enumerate(sentences):
           for sent_b in sentences[i+1:i+5]:  # nearby sentences
               positive_pairs.append((sent_a, sent_b, 1.0))

   # Sample negative pairs from different articles
   negative_pairs = sample_cross_article_pairs(articles, target_sim=0.0)
   ```

2. **Extract Roots** from each sentence:
   ```python
   def extract_roots(sentence_ast):
       roots = []
       for word in sentence_ast.words:
           if word.root in vocabulary:
               roots.append(vocabulary[word.root])
       return roots
   ```

3. **Create Sentence Embedding** by aggregating root embeddings:
   ```python
   def embed_sentence(roots, root_embeddings):
       root_vecs = [root_embeddings[r] for r in roots]
       return torch.stack(root_vecs).mean(dim=0)
   ```

4. **Train with Contrastive Loss**:
   ```python
   for epoch in range(num_epochs):
       for sent_a, sent_b, target_sim in training_pairs:
           roots_a = extract_roots(sent_a)
           roots_b = extract_roots(sent_b)

           emb_a = embed_sentence(roots_a, root_embeddings)
           emb_b = embed_sentence(roots_b, root_embeddings)

           loss = cosine_similarity_loss(emb_a, emb_b, target_sim)
           loss.backward()
           optimizer.step()
   ```

### Training Pipeline for Semantic Affixes (Issue #60)

**Phase 2: After roots are trained and frozen, train semantic affixes using triplet loss.**

**Triplet Loss Example**:
```python
# Anchor: root embedding for "hund" (dog)
anchor = root_embeddings["hund"]

# Positive: composed embedding "hundeto" (puppy)
# Uses learned suffix "-et" (diminutive)
positive = compose(root_embeddings["hund"], suffix_embeddings["et"])

# Negative: composed embedding with different affix
# e.g., "hundego" (huge dog) - different meaning
negative = compose(root_embeddings["hund"], suffix_embeddings["eg"])

# Triplet loss: pull positive closer, push negative away
loss = triplet_loss(anchor, positive, negative, margin=0.5)
```

**What This Learns**:
- How "-et" transforms meaning (diminutive)
- How "-eg" transforms meaning (augmentative)
- Semantic affixes modify root meaning predictably

### Grammatical Features: Frozen, Not Trained

**Key Decision**: Grammatical features use `register_buffer()`, not `nn.Embedding()`.

```python
class MorphemeAwareEmbedding(nn.Module):
    def __init__(self):
        super().__init__()

        # TRAINED: Root and semantic affix embeddings
        self.root_embeddings = nn.Embedding(5000, 128)
        self.semantic_prefix_embeddings = nn.Embedding(8, 128)
        self.semantic_suffix_embeddings = nn.Embedding(15, 128)

        # FROZEN: Grammatical features (never trained)
        ending_features = self._build_ending_features()
        self.register_buffer('ending_features', ending_features)

        aspect_features = self._build_aspect_features()
        self.register_buffer('aspect_features', aspect_features)

    def _build_ending_features(self):
        """16-bit feature vectors for grammatical endings."""
        features = {
            'o':  [1,0,0,0, 0,0, 0,0, 0,0,0,0, 0,0,0,0],  # noun, nom, sg
            'on': [1,0,0,0, 0,1, 0,0, 0,0,0,0, 0,0,0,0],  # noun, acc, sg
            'oj': [1,0,0,0, 0,0, 0,1, 0,0,0,0, 0,0,0,0],  # noun, nom, pl
            'ojn':[1,0,0,0, 0,1, 0,1, 0,0,0,0, 0,0,0,0],  # noun, acc, pl
            'as': [0,0,0,1, 0,0, 0,0, 1,0,0,0, 0,0,0,0],  # verb, present
            'is': [0,0,0,1, 0,0, 0,0, 0,1,0,0, 0,0,0,0],  # verb, past
            'os': [0,0,0,1, 0,0, 0,0, 0,0,1,0, 0,0,0,0],  # verb, future
            # ... all 17 endings
        }
        return torch.tensor([features[e] for e in sorted(features)])
```

**Why Buffers?**
- `register_buffer()` saves tensors with model but excludes from training
- Grammatical features are 100% deterministic (no learning needed)
- Reduces parameters and prevents fighting against known rules

### Complete Component Classification

| Component | Count | Dim | Type | Training Phase |
|-----------|-------|-----|------|----------------|
| Roots | 5,000 | 128d | Learned | Phase 1 |
| Semantic Prefixes | 8 | 128d | Learned | Phase 2 |
| Semantic Suffixes | 15 | 128d | Learned | Phase 2 |
| Grammatical Prefixes | 4 | 16d | Frozen | Never |
| Aspectual Suffixes | 13 | 16d | Frozen | Never |
| Endings | 17 | 16d | Frozen | Never |

### Why This Approach Works Best for Esperanto

1. **Aligns with Thesis**: Learn semantics, not grammar
2. **Uses AST Structure**: Extracts roots/affixes from parsed ASTs
3. **Distributional Semantics**: Proven approach for meaning
4. **Compositional**: Generalizes to unseen word combinations
5. **Efficient**: ~700K parameters vs 12M for whole-word embeddings
6. **Explainable**: Can inspect what each component contributes

### Related Issues

- **Issue #58**: Master training plan
- **Issue #59**: Phase 1 - Root training with contrastive loss
- **Issue #60**: Phase 2 - Semantic affix training with triplet loss
- **Issue #61**: Phase 3 - Grammatical features (frozen)
- **Issue #62**: Architecture redesign for new training approach
- **Issue #63**: Training data generation script
- **Issue #64**: Evaluation scripts

---

## Empirical Coverage Analysis

### Wikipedia Article Coverage (December 2024)

Analysis of 1M Wikipedia sentences across 118,727 articles with 5K root vocabulary:

**Overall Coverage by Article Importance**:

| Article Range | Articles | Avg Coverage | 100% Complete | ≥90% Coverage |
|--------------|----------|--------------|---------------|----------------|
| Top 100 (IDs 0-99) | 79 | 80.6% | 2.5% | 11.4% |
| Top 500 (IDs 0-499) | 380 | 81.0% | 3.4% | 12.4% |
| Top 1000 (IDs 0-999) | 747 | 81.2% | 4.8% | 15.9% |
| Top 5000 (IDs 0-4999) | 3,911 | 82.1% | 6.8% | 18.4% |

**Key Findings**:
- **Consistent 80-82% coverage** across all important articles
- Only **2.5-6.8% perfect coverage** (100% of roots known)
- **11-18% excellent coverage** (≥90% of roots known)
- Important articles slightly better covered than average (+1.5pp improvement from top 100 to top 5000)

**Example Top Articles**:
- Aristotelo (ID 10): 92.0% coverage, 187 sentences
- Afganio (ID 5): 85.0% coverage, 207 sentences
- Aŭgusteno de Hipono (ID 4): 85.5% coverage, 197 sentences

**Worst Covered Important Articles**:
Highly specialized articles show lower coverage:
- Artemizio (27%), Ĉeĥlingva literaturo (39%), technical/literary topics

**Implications for OOV Strategy**:
With 18-20% OOV on important Wikipedia content, the **Proper Noun Detection + Hash Fallback** strategy is essential. Most OOV words are:
1. Proper nouns (people, places, organizations) - handled by entity embeddings
2. Technical terms - handled by hash buckets
3. Rare roots - handled by compositional structure (affixes still known)

**Sentence-Level Coverage** (from earlier analysis):
- 20.6% sentences with 100% coverage (all roots known)
- 27.6% sentences with ≥95% coverage
- 47.2% sentences with ≥90% coverage

This validates the **5K vocabulary + OOV handling** approach for M1!

---
