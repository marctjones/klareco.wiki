# Embedding Training Strategies for Esperanto

This page evaluates different machine learning strategies for training semantic embeddings, specifically analyzing their fit for Klareco's Esperanto-first approach.

**Key Insight**: Most modern NLP training strategies assume grammar must be learned from data. Esperanto breaks this assumption - grammar is 100% deterministic. This means many popular strategies actually *hurt* performance for Esperanto because they waste capacity learning known rules.

---

## Quick Reference: Strategy Comparison Table

| Strategy | Fit | Recommendation | Best Use Case | Esperanto-Specific Issues |
|----------|-----|----------------|---------------|---------------------------|
| **Contrastive (sentence pairs)** | EXCELLENT | PRIMARY | Phase 1 roots | Uses document structure perfectly |
| **Knowledge Graph** | GOOD | Phase 2 | Affix semantics | Affix meanings are defined by grammar! |
| **Siamese/Triplet** | GOOD | Phase 2 | Hard negatives | Morphology provides negatives |
| Skip-gram/CBOW | Good | Auxiliary | Word associations | May learn grammar patterns |
| GloVe | Moderate | Future | Global statistics | Memory-intensive |
| Cross-lingual | Moderate | Pre-train only | Bootstrapping | Violates Esperanto-first thesis |
| Multi-Task | Moderate | Combine 2-3 | Regularization | Avoid grammar tasks |
| CPC | Moderate | Alternative | Sequential | Word order is flexible in Esperanto |
| **MLM (BERT)** | POOR | AVOID | General NLU | **We tried - failed (loss increased)** |
| **Causal LM (GPT)** | POOR | AVOID | Generation | Learns grammar unnecessarily |
| **Denoising (BART)** | POOR | AVOID | Seq2seq | Reconstruction is trivial |
| **Distillation** | POOR | AVOID | Compression | **Violates Esperanto-first thesis** |
| **RLHF** | POOR | M3 maybe | Alignment | No preference data available |
| **VAE** | POOR | AVOID | Generation | We want discrimination, not generation |
| **Rotation/Transform** | POOR | AVOID | Structure | Word order is free in Esperanto |
| **Morphological Tokenization** | EXCELLENT | FOUNDATIONAL | Vocabulary | 16x smaller embeddings! |
| **Semantic Role Labeling** | EXCELLENT | FREE | Annotation | Roles from grammar markers |
| **Prototype/Grounding** | GOOD | Phase 3 | Abstractions | Systematic derivation |
| **MDL/Compression** | EXCELLENT | THEORY | Optimization | Esperanto = minimal description |

---

## Recommended Strategies (Use These)

### 1. Contrastive Learning on Sentence Pairs

**Fit: EXCELLENT - Primary approach for Phase 1 (Root Training)**

**The Approach**:
Train embeddings by making sentences from the same context (same article, nearby paragraphs) have high similarity, while sentences from different contexts have low similarity.

**Example**:
```python
# Same article (Aristotelo) → positive pair (target=1.0)
sent_a = "Aristotelo estis greka filozofo"  # Aristotle was Greek philosopher
sent_b = "Li instruis en Ateno"              # He taught in Athens

# Different article (Hundoj) → negative pair (target=0.0)
sent_c = "La hundo kuris en la parko"        # The dog ran in the park
```

**Loss Function**:
```python
class CosineSimilarityLoss(nn.Module):
    def forward(self, emb_a, emb_b, target_similarity):
        emb_a = F.normalize(emb_a, dim=-1)
        emb_b = F.normalize(emb_b, dim=-1)
        pred_sim = torch.sum(emb_a * emb_b, dim=-1)
        loss = F.mse_loss(pred_sim, target_similarity)
        return loss
```

**When It Works Best**:
- When you have structured documents (Wikipedia articles, books with chapters)
- When topic/document coherence is a reliable signal for semantic relatedness
- When you want sentence-level meaning transfer to word-level embeddings

**Why It's Perfect for Esperanto**:
- Uses AST structure to extract roots (grammar-free)
- Wikipedia articles provide clear semantic boundaries
- Learns ONLY semantics, not grammar
- Simple to implement, proven effective
- Aligns perfectly with Klareco thesis

---

### 2. Knowledge Graph Embeddings

**Fit: GOOD - Recommended for Phase 2 (Affix Training)**

**The Approach**:
Use explicit semantic relations to train embeddings that respect known relationships.

**Example**:
```python
# Esperanto semantic relations (from grammar rules!)
relations = [
    ("hund", "mamulo", "is_a"),       # dog is-a mammal
    ("hund", "kat", "similar_to"),     # dog similar-to cat
    ("bon", "malbon", "opposite"),     # good opposite bad (mal- prefix)
    ("grand", "malgranda", "opposite"), # big opposite small
]

# TransE-style loss: embed(hund) + embed(is_a) ≈ embed(mamulo)
```

**When It Works Best**:
- When explicit semantic relations are available
- For learning precise relationships (synonymy, antonymy, hypernymy)
- When you want embeddings to encode logical structure

**Why It's Great for Esperanto Affixes**:
Esperanto affixes have EXPLICIT, DEFINED semantic relations:
- `mal-` is ALWAYS "opposite" (bona→malbona, granda→malgranda)
- `-ej` is ALWAYS "place for" (lerni→lernejo, kuiri→kuirejo)
- `-ul` is ALWAYS "person characterized by" (riĉa→riĉulo)
- `-et` is ALWAYS "diminutive" (domo→dometo)

We can create a **perfect knowledge graph** for affixes since their meanings are defined by grammar rules!

---

### 3. Siamese Networks with Triplet Loss

**Fit: GOOD - Recommended for Phase 2 (Affix Training)**

**The Approach**:
Train two identical networks to embed inputs, using carefully selected hard negatives.

**Example**:
```python
# Anchor: root embedding for "hund" (dog)
anchor = root_embeddings["hund"]

# Positive: composed embedding "hundeto" (puppy)
positive = compose(root_embeddings["hund"], suffix_embeddings["et"])

# Hard negative: composed with different affix
negative = compose(root_embeddings["hund"], suffix_embeddings["eg"])  # huge dog

# Triplet loss: pull positive closer, push negative away
loss = triplet_loss(anchor, positive, negative, margin=0.5)
```

**When It Works Best**:
- When you have labeled pairs or can generate them
- When simple negatives are too easy
- For fine-grained semantic distinctions

**Why It's Great for Esperanto**:
Morphological structure provides natural hard negatives:
- Same root + different affix → hard negative (hundeto vs hundego)
- Different root + same affix → hard negative (hundejo vs katejo)
- Forces model to learn precise affix transformations

---

## Moderate Strategies (Use Selectively)

### 4. Skip-gram / CBOW (Word2Vec Style)

**Fit: Good but not ideal**

**The Approach**:
Predict context words from a target word (Skip-gram) or predict target word from context (CBOW).

```python
# Sentence: "La granda hundo kuris rapide"
# Skip-gram: Given "hundo", predict ["granda", "kuris"]
# CBOW: Given ["granda", "kuris"], predict "hundo"
```

**When It Works Best**:
- Large corpus with natural word co-occurrences
- When local context (5-10 word window) is meaningful
- Fast training, well-understood algorithm

**Esperanto Considerations**:
- **Pro**: Simple, fast, works at root level
- **Con**: Learns from local context, not document-level semantics
- **Con**: May accidentally learn grammatical patterns (roots that co-occur due to grammar rules)
- **Recommendation**: Could use as auxiliary signal, but contrastive is better primary approach

---

### 5. GloVe-Style Co-occurrence Matrix

**Fit: Moderate**

**The Approach**:
Build a global co-occurrence matrix, then factorize it to learn embeddings.

```python
# Build co-occurrence matrix
co_occur[root_i][root_j] = count of times root_i and root_j appear together

# Factorize: find embeddings W such that
# W_i · W_j ≈ log(co_occur[i][j])
```

**When It Works Best**:
- Very large corpora where global statistics are reliable
- When you want explicit control over global vs local tradeoff
- Batch/offline training

**Esperanto Considerations**:
- **Pro**: Global view captures corpus-wide patterns
- **Con**: Memory-intensive (5K roots = 25M matrix entries)
- **Con**: Static - can't easily add new roots
- **Recommendation**: Not for M1. Revisit for M2 with larger corpus.

---

### 6. Cross-Lingual Transfer

**Fit: Moderate (philosophical concerns)**

**The Approach**:
Use parallel EN-EO translations to transfer semantic knowledge from English embeddings.

```python
# Parallel sentences
en = "The dog runs in the park"
eo = "La hundo kuras en la parko"

# Align: dog → hund, run → kur, park → park
# Use English embedding for "dog" to guide "hund" embedding
```

**When It Works Best**:
- When you have parallel corpus (we do: Tatoeba 270K pairs)
- When target language has less training data
- To bootstrap embeddings quickly

**Esperanto Considerations**:
- **Pro**: Could accelerate training significantly
- **Con**: **Violates Esperanto-first thesis** - imports English semantic biases
- **Con**: Defeats purpose of learning Esperanto natively
- **Recommendation**: Only as pre-training step if needed, then fine-tune purely on Esperanto

---

### 7. Contrastive Predictive Coding (CPC)

**Fit: Moderate**

**The Approach**:
Predict future representations from past context.

```python
# Given: embeddings for words 1-5
# Task: Predict embedding for word 6
# Negative: random word embedding
```

**When It Works Best**:
- Sequential data (audio, video, text)
- When temporal structure matters

**Esperanto Considerations**:
- **Con**: Esperanto word order is relatively flexible
- **Con**: "Future" is less meaningful than in English
- **Recommendation**: Sentence-pair contrastive is simpler and sufficient

---

### 8. Multi-Task Learning

**Fit: Moderate**

**The Approach**:
Train on multiple objectives simultaneously.

```python
# Task 1: Sentence similarity (contrastive)
# Task 2: Root clustering
# Task 3: Affix transformation prediction
# Task 4: POS tagging (DON'T DO THIS - it's deterministic!)
```

**When It Works Best**:
- When tasks share useful representations
- When you have diverse training signals
- To prevent overfitting to single objective

**Esperanto Considerations**:
- **Pro**: Could combine contrastive + triplet loss
- **Con**: Must avoid adding grammar tasks (already known!)
- **Con**: Risk of conflicting gradients
- **Recommendation**: Keep simple - combine only semantic tasks

---

## Strategies to AVOID

### 9. Masked Language Modeling (MLM / BERT-style)

**Fit: POOR - We tried this and it FAILED**

**The Approach**:
Mask random tokens and predict them from context.

```python
# Input: "La [MASK] kuras en la parko"
# Task: Predict "hundo"
```

**Why It Fails for Esperanto**:
- **We actually tried this** - loss INCREASED each epoch (6.96 → 7.24 → 7.28)
- Esperanto grammar is deterministic - MLM wastes capacity "learning" what's already known
- Predicting endings (-as, -on, -oj) is trivial given grammar rules
- Model fights against deterministic morphology, causing training instability

**Evidence**: See Issue #52 for training logs showing increasing loss.

---

### 10. Causal Language Modeling (GPT-style)

**Fit: POOR**

**The Approach**:
Predict the next token given previous tokens (autoregressive).

```python
# Input: "La granda hundo"
# Task: Predict next token "kuras"
```

**Why It Fails for Esperanto**:
- Same fundamental problem as MLM - learns grammar unnecessarily
- Requires huge models to work well (GPT-3: 175B params)
- Doesn't align with Klareco thesis (minimal learned params)
- Generates text, but we want embeddings for retrieval/reasoning

---

### 11. Denoising Autoencoder (BART/T5-style)

**Fit: POOR**

**The Approach**:
Corrupt input (delete, shuffle, mask spans) and reconstruct original.

```python
# Input: "La ___ hundo kuras ___ parko"
# Output: "La granda hundo kuras en la parko"
```

**Why It Fails for Esperanto**:
- Reconstructing Esperanto is trivial (deterministic grammar)
- Wastes capacity on morphology reconstruction
- Designed for generation, not retrieval embeddings

---

### 12. Distillation from Large Model

**Fit: POOR - Violates core thesis**

**The Approach**:
Train small model to mimic large pre-trained model.

```python
# Teacher: mBERT or multilingual model
# Student: Our small morpheme-aware model
# Loss: match teacher's embeddings
```

**Why It's Wrong for Klareco**:
- **Fundamentally violates Esperanto-first thesis**
- Would import biases from English-centric models
- Defeats purpose of learning Esperanto natively
- mBERT's Esperanto knowledge is limited anyway

---

### 13. Reinforcement Learning from Human Feedback (RLHF)

**Fit: POOR for M1**

**The Approach**:
Fine-tune with human preference signals.

**Why Not Now**:
- No human preference data available for Esperanto embeddings
- Expensive to collect
- Overkill for embedding learning
- Maybe useful for M3 reasoning core

---

### 14. Variational Autoencoder (VAE)

**Fit: POOR**

**The Approach**:
Learn latent space that can generate sentences.

**Why It Fails for Esperanto**:
- We want discriminative embeddings, not generative
- Reconstruction is trivial (grammar is deterministic)
- KL divergence term can hurt representation quality

---

### 15. Rotation/Transformation Prediction

**Fit: POOR**

**The Approach**:
Predict what transformation was applied to input.

```python
# Input: Shuffled sentence "parko la en kuras hundo"
# Task: Predict "shuffled" vs "original"
```

**Why It Fails for Esperanto**:
- Esperanto word order is relatively FREE (SOV, SVO, OVS all valid)
- Shuffling is not as disruptive as in English
- Doesn't directly learn semantics

---

## Why Many Strategies Fail for Esperanto

**The Core Problem**: Most modern NLP strategies assume:
1. Grammar must be learned from data
2. Morphology is irregular and must be memorized
3. Large models are needed to capture linguistic patterns

**Esperanto breaks all three assumptions**:
1. Grammar is 100% regular (16 rules)
2. Morphology is perfectly compositional (prefix + root + suffix + ending)
3. Only semantic content needs learning

**Strategies that try to learn grammar will fail** because:
- The model fights against deterministic rules
- Gradients push in conflicting directions
- Loss may increase (as we observed with MLM)
- Capacity is wasted on known patterns

---

## Advanced Strategies (Esperanto-Specific)

These strategies are particularly powerful for Esperanto because they leverage its regular grammar and compositional structure.

### 16. Morphologically-Informed Tokenization

**Fit: EXCELLENT - Foundational for Klareco**

**The Problem with BPE**:
Standard BPE learns subword units from character frequencies with no linguistic knowledge:
- "unexpectedly" might become "unex" + "pected" + "ly" (wrong morphemes!)
- Vocabulary: 50K-100K arbitrary subword units

**The Esperanto Advantage**:
Every word is deterministically parseable into true morphemes:
```
"malbonegeco" →
  mal- (opposite prefix)
  bon- (good root)
  -eg- (augmentative suffix)
  -ec- (abstractness suffix)
  -o (noun ending)
```

**Vocabulary Comparison**:
- **BPE**: 50K subwords × 512d = 25M embedding params
- **Morphological**: ~3K roots + ~100 affixes × 512d = 1.5M params
- **Savings**: 16x smaller embedding layer!

**AST advantage**: Morphological tokenization directly creates AST word structure.

---

### 17. Automatic Semantic Role Labeling

**Fit: EXCELLENT - Free from grammar**

**The Problem in English**:
Semantic role labeling (who did what to whom) requires expensive manual annotation.

**Esperanto Gives You This Free**:
The accusative `-n` marker IS explicit semantic role annotation:
```
"Ŝi donis la libron al mi per poŝto"
(She gave the book-ACC to me by mail)

Automatically extracted roles:
- Agent: ŝi (subject, no marker)
- Theme: la libron (accusative = thing transferred)
- Recipient: al mi (prepositional = destination)
- Instrument: per poŝto (prepositional = means)
```

**Training implication**: Zero-annotation semantic role extraction - just parse the AST.

---

### 18. Prototype Learning and Conceptual Grounding

**Fit: GOOD - Systematic derivation enables this**

**The Approach**:
Ground concrete concepts in perceptual features, derive abstractions compositionally.

**Zamenhof's Design**:
- ~900 essential roots (core concepts)
- ~50 affixes (modifications)
- Everything else is derived compositionally

**Grounding Strategy**:
```
Level 1: Ground concrete roots (~500 concepts)
  "varm-" = warm (sensory: temperature above neutral)

Level 2: Systematic derivation
  "varmeco" = warmth (abstract)
    = varm- (grounded) + ec- (quality) + o (noun)

Level 3: Complex abstractions via composition
  "malvarmeco" = coldness
    = mal- (opposite) + varm- (grounded) + ec- + o
```

**Why this works**: Ground ~500 roots, derive ~10,000+ words systematically.

---

### 19. Minimum Description Length (MDL) / Compression-Based

**Fit: EXCELLENT - Esperanto was designed for compression**

**The Principle**:
The best model is the one that most compresses the data (Kolmogorov complexity).

**Esperanto's Optimal Compression**:
```
English irregular verbs (must store each form):
  go → went → gone (3 unique forms)

Esperanto (one rule covers ALL verbs):
  ir- + -as/-is/-os/-us/-u = 5 predictable forms

Compression: 1 root + 1 rule > 100% coverage
```

**Information-theoretic advantage**:
- Natural languages: High entropy (irregular = unpredictable)
- Esperanto: Low entropy (regular = highly predictable)

**Model size impact**:
- Traditional (stores irregulars): 1GB model
- Compositional (learns rules): 100MB model (10x smaller!)

**Theoretical optimum**: The smallest model that compresses Esperanto perfectly should encode ~900 roots + ~50 affixes + 16 rules.

---

## Recommended Training Pipeline

Based on this analysis, Klareco should use:

### Phase 1: Root Semantic Training
- **Strategy**: Contrastive Learning on Sentence Pairs
- **Data**: Wikipedia article boundaries as semantic grouping
- **Loss**: Cosine similarity loss
- **Output**: Trained root embeddings (5K × 128d)

### Phase 2: Affix Semantic Training
- **Strategy**: Contrastive Learning with Separation Loss (V2)
- **Data**: Morphologically-derived training pairs from corpus
- **Loss**: Transformation loss + Separation loss (avoids collapse)
- **Output**: Low-rank affix transforms (rank=4, ~21K params)

#### Avoiding Embedding Collapse in Affix Training

**The Problem**: A naive approach to affix training can cause "embedding collapse" - all words with the same affix cluster together regardless of their roots. For example, if all `mal-` words (malbona, malgranda, maljuna) are trained to be similar to each other, the model loses the ability to distinguish them.

**Why This Happens**: Using a context similarity loss like `F.mse_loss(ctx_sim, 0.3)` forces all affixed embeddings toward a target similarity, pulling them into the same region of embedding space.

**The Fix - Separation Loss**: Add a loss term that explicitly keeps different roots with the same affix apart:

```python
# For words with same affix but different roots
# Push their embeddings apart, not together!
separation_loss = F.relu(mean_similarity - margin)
```

**Anti-Collapse Metrics to Monitor**:
- `mal_mean_sim < 0.5`: Words with `mal-` shouldn't all cluster
- `embedding_diversity > 1.0`: Healthy spread in embedding space
- Negative `mal_mean_sim`: Indicates antonyms are anti-correlated (ideal for mal-)

**Architecture: Low-Rank Transforms**
Instead of additive affix embeddings, use transformation matrices:
```
affixed_embedding = root_embedding + up(down(root_embedding))
```
Where `down` projects to rank=4 and `up` projects back. This captures that affixes are *transformations* of meaning, not independent semantic contributions.

See Issue #125 for implementation details.

### Phase 3: Grammatical Features
- **Strategy**: None (frozen deterministic)
- **Implementation**: `register_buffer()` with linguistic feature vectors
- **Output**: Fixed grammatical features (34 × 16d)

---

## Related Documentation

- [[Compositional-Embeddings]] - Architecture details
- [[AST-Native-Training]] - Training on AST structures
- Issue #58 - Master training plan
- Issue #59 - Phase 1 implementation
- Issue #60 - Phase 2 implementation
- Issue #61 - Phase 3 implementation

---

*Last updated: December 2025*
