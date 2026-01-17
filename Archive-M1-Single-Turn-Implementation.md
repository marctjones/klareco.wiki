> ⚠️ **HISTORICAL DOCUMENT**
>
> This page documents an earlier architectural exploration (pre-2026-01-17).
>
> **Current architecture**: [[Current-Architecture]] - Multi-model semantic architecture (M0/Stage1/M1/M2/M3)
>
> **Why preserved**: Educational value - shows evolution of thinking about Klareco's development approach.
>
> ---

# M1 Implementation Plan: Single-Turn QA

This page provides a detailed, step-by-step implementation plan for achieving **Milestone 1**: matching OLMo-1B-Instruct performance on single-turn Esperanto question answering.

## Goal Summary

**Objective**: Build a 20-50M parameter reasoning core that can answer simple factual questions in Esperanto with performance comparable to OLMo-1B-Instruct (1.18B params).

**Success Criteria**:
- ✅ Simple factual QA: 75-80% accuracy (match OLMo)
- ✅ Esperanto grammar: 100% correctness (beat OLMo's ~92%)
- ✅ Citation accuracy: 95%+ (unique to Klareco)
- ✅ Parameter efficiency: 20-40× smaller than OLMo

**Timeline**: 3-4 months (assuming foundation complete)

---

## Current Status (December 2024)

### ✅ Completed Foundation
- Parser (16 rules, ~95% parse rate on M1 corpus)
- Deparser (AST → text reconstruction)
- **M1 Enhanced Corpus** (4.2M sentences, 18.5GB, 95% parse quality ≥0.7) ✅ Issue #28
- **Morpheme-Aware Embeddings** (709K params) ✅ Issues #41-43
  - Separates semantic (128d) vs grammatical (16d) components
  - 81% parameter reduction vs baseline
  - Uses AST morpheme decomposition
- RAG System (two-stage retrieval)

### 🚧 In Progress (Issue #34)
- **Morpheme-Aware Training Script** (Issue #44) - 2-3 hours remaining
- **Training on M1 Corpus** (Issue #45) - 1-1.5 hours
- FAISS indexing for retrieval (Issue #35)

### ❌ Critical Path to M1
1. **Morpheme Embedding Training** (THIS WEEK - Issues #44-45)
2. **RAG Baseline** (1-2 weeks - Issue #35)
3. **Training Data Generation** (2-3 weeks - Issue #24)
4. **Reasoning Core Training** (4-6 weeks - Issue #25)
5. **Instruction Tuning** (2-3 weeks - Issue #26)
6. **Evaluation & Comparison** (1-2 weeks - Issue #27)

### 🎯 Key Decision: Morpheme-Aware Training (Dec 2024)

**Discovery**: Our AST-annotated corpus has perfect morpheme decomposition, but we weren't using it for training!

**New approach** (Issues #34, #41-45):
- Train at **morpheme level** (roots + affixes), not sentence level
- Separate **semantic learning** (roots, semantic affixes) from **grammatical features**
- Use **5,000 root vocabulary** (81.2% coverage of 78M words)
- Three training objectives:
  1. Masked root prediction (learn root semantics)
  2. Affix composition (learn affix transformations)
  3. Grammatical feature prediction (learn syntax)

**Impact**:
- 81% fewer parameters (709K vs 3.9M)
- 5x faster training (1.5h vs 8h)
- Perfect generalization to unseen word combinations
- **Aligns with thesis: Learn semantics, not grammar!**

See: [Discussion #39](https://github.com/marctjones/klareco/discussions/39)

---

## Phase 1: Reasoning Core Architecture Design

**Duration**: 2-3 weeks
**Status**: ❌ Not started

### Tasks

#### 1.1 Design Transformer Architecture
- [ ] Decide on layer count (12 vs 16)
- [ ] Decide on hidden size (512 vs 768)
- [ ] Choose attention pattern (standard vs grouped-query)
- [ ] Design AST representation for transformer input

**Options to Explore**:

**Option A: Linearized AST Input**
```python
# Convert AST to sequence
ast = {
    "tipo": "frazo",
    "subjekto": {"radiko": "Frodo"},
    "verbo": {"radiko": "est"},
    "objekto": {"radiko": "hobit"}
}

# Linearize to tokens
linearized = [
    "<frazo>", "<subj>", "Frodo", "</subj>",
    "<verb>", "est", "prezenco", "</verb>",
    "<obj>", "hobit", "</obj>", "</frazo>"
]

# Input to transformer
input_ids = tokenize(linearized)  # Much smaller vocab than words!
```

**Pros**:
- Standard transformer architecture (well-understood)
- Easy to implement
- Can use existing transformer libraries

**Cons**:
- Loses some structural information
- Requires learning to parse linear structure

**Option B: Graph Transformer**
```python
# AST as graph
nodes = [
    {"id": 0, "type": "frazo"},
    {"id": 1, "type": "subjekto", "radiko": "Frodo"},
    {"id": 2, "type": "verbo", "radiko": "est"},
    {"id": 3, "type": "objekto", "radiko": "hobit"}
]

edges = [
    (0, 1, "has_subject"),
    (0, 2, "has_verb"),
    (0, 3, "has_object")
]

# Graph transformer processes structure directly
```

**Pros**:
- Preserves AST structure explicitly
- Attention can follow grammatical edges
- More aligned with AST-first philosophy

**Cons**:
- More complex implementation
- Requires graph neural network libraries
- Less well-established for generation tasks

**Recommendation**: Start with **Option A** (linearized) for faster iteration, keep Option B for future experiments.

#### 1.2 Implement Reasoning Core Model

**File**: `klareco/models/reasoning_core.py`

```python
import torch
import torch.nn as nn
from typing import List, Dict

class ReasoningCore(nn.Module):
    """
    Transformer-based reasoning over AST representations.

    M1 Configuration (recommended starting point):
    - Layers: 12
    - Hidden size: 512
    - Attention heads: 8
    - FFN intermediate: 2048
    - Total params: ~40M
    """

    def __init__(
        self,
        num_layers: int = 12,
        d_model: int = 512,
        nhead: int = 8,
        dim_feedforward: int = 2048,
        dropout: float = 0.1,
        ast_encoder = None  # TreeLSTMEncoder instance
    ):
        super().__init__()

        self.ast_encoder = ast_encoder
        self.d_model = d_model

        # Positional encoding for retrieved facts sequence
        self.pos_encoder = PositionalEncoding(d_model, dropout)

        # Transformer encoder
        encoder_layer = nn.TransformerEncoderLayer(
            d_model=d_model,
            nhead=nhead,
            dim_feedforward=dim_feedforward,
            dropout=dropout,
            batch_first=True
        )
        self.transformer = nn.TransformerEncoder(
            encoder_layer,
            num_layers=num_layers
        )

        # Output projection to AST structure
        self.output_projection = nn.Sequential(
            nn.Linear(d_model, d_model // 2),
            nn.ReLU(),
            nn.Dropout(dropout),
            nn.Linear(d_model // 2, d_model)
        )

    def forward(
        self,
        query_ast: Dict,
        retrieved_asts: List[Dict]
    ) -> torch.Tensor:
        """
        Reason over query and retrieved facts to generate answer.

        Args:
            query_ast: Query AST with embeddings
            retrieved_asts: List of retrieved fact ASTs with embeddings

        Returns:
            answer_representation: Embedding for answer AST
        """
        # Encode query
        query_repr = self.ast_encoder(query_ast)  # (1, d_model)

        # Encode retrieved facts
        fact_reprs = torch.stack([
            self.ast_encoder(ast) for ast in retrieved_asts
        ])  # (num_facts, d_model)

        # Concatenate: [query, fact1, fact2, ...]
        input_seq = torch.cat([query_repr.unsqueeze(0), fact_reprs], dim=0)
        input_seq = input_seq.unsqueeze(0)  # (1, seq_len, d_model)

        # Add positional encoding
        input_seq = self.pos_encoder(input_seq)

        # Transformer reasoning
        output = self.transformer(input_seq)  # (1, seq_len, d_model)

        # Project first token (query position) as answer
        answer_repr = self.output_projection(output[:, 0, :])  # (1, d_model)

        return answer_repr
```

**Implementation Checklist**:
- [ ] Create `klareco/models/reasoning_core.py`
- [ ] Implement `ReasoningCore` class
- [ ] Add AST linearization utility
- [ ] Add AST decoding from embedding
- [ ] Write unit tests
- [ ] Test on small examples

#### 1.3 Design AST Decoding

**Challenge**: Convert reasoning core output (embedding) back to AST structure.

**Approach 1: Template-Based (Simpler)**
```python
def decode_ast_template(answer_repr: torch.Tensor, query_ast: Dict) -> Dict:
    """
    Use query structure as template, fill in content from reasoning.
    """
    # For "Kiu estas X?" → answer is "X estas Y"
    # Copy query structure, predict object slot
    answer_ast = {
        "tipo": "frazo",
        "subjekto": query_ast["objekto"],  # X
        "verbo": {"radiko": "est", "tempo": "prezenco"},
        "objekto": predict_morphemes(answer_repr)  # Predict Y
    }
    return answer_ast
```

**Approach 2: Auto-Regressive Generation (More Flexible)**
```python
def decode_ast_autoregressive(answer_repr: torch.Tensor) -> Dict:
    """
    Generate AST nodes sequentially.
    """
    # Start with root node
    ast = {"tipo": "frazo"}

    # Predict each component
    ast["subjekto"] = predict_node(answer_repr, context=ast)
    ast["verbo"] = predict_node(answer_repr, context=ast)
    ast["objekto"] = predict_node(answer_repr, context=ast)

    return ast
```

**Recommendation**: Start with **Approach 1** (template-based) for common question types, implement Approach 2 later if needed.

---

## Phase 2: Training Data Generation

**Duration**: 2-3 weeks
**Status**: ❌ Not started

### Tasks

#### 2.1 Design Question Templates

Create templates for each question type in Esperanto:

```python
QUESTION_TEMPLATES = {
    # Identity questions (Kiu = Who)
    "identity": {
        "templates": [
            "Kiu estas {entity}?",
            "Kiu {verb} {object}?",
        ],
        "answer_pattern": "{entity} estas {description}."
    },

    # Definition questions (Kio = What)
    "definition": {
        "templates": [
            "Kio estas {concept}?",
            "Kion signifas {word}?",
        ],
        "answer_pattern": "{concept} estas {definition}."
    },

    # Location questions (Kie = Where)
    "location": {
        "templates": [
            "Kie estas {entity}?",
            "Kie {entity} {verb}?",
        ],
        "answer_pattern": "{entity} estas en {location}."
    },

    # Time questions (Kiam = When)
    "time": {
        "templates": [
            "Kiam {event} okazis?",
            "Kiam {entity} {verb}?",
        ],
        "answer_pattern": "{event} okazis en {time}."
    },

    # Reason questions (Kial = Why)
    "reason": {
        "templates": [
            "Kial {event}?",
            "Kial {entity} {verb}?",
        ],
        "answer_pattern": "Ĉar {reason}."
    },

    # Method questions (Kiel = How)
    "method": {
        "templates": [
            "Kiel {action}?",
            "Kiel {entity} {verb}?",
        ],
        "answer_pattern": "{entity} {verb} per {method}."
    },

    # Yes/no questions (Ĉu)
    "yes_no": {
        "templates": [
            "Ĉu {entity} estas {property}?",
            "Ĉu {entity} {verb} {object}?",
        ],
        "answer_pattern": "Jes, {entity} {verb}." or "Ne, {entity} ne {verb}."
    },

    # Quantity questions (Kiom = How many)
    "quantity": {
        "templates": [
            "Kiom da {entity} estas?",
            "Kiom {entity} {verb}?",
        ],
        "answer_pattern": "Estas {number} {entity}."
    },
}
```

**Implementation Checklist**:
- [ ] Define 20-30 question templates
- [ ] Cover all main question words (kiu, kio, kie, kiam, kial, kiel, ĉu, kiom)
- [ ] Create template → answer pattern mappings
- [ ] Test templates on sample sentences

#### 2.2 Implement Q&A Pair Generator

**File**: `scripts/generate_qa_pairs.py`

```python
import json
from klareco.parser import parse
from typing import List, Dict, Tuple

class QAPairGenerator:
    """
    Generate question-answer pairs from corpus sentences.
    """

    def __init__(self, templates: Dict, corpus_path: str):
        self.templates = templates
        self.corpus = self.load_corpus(corpus_path)

    def generate_from_sentence(self, sentence_ast: Dict) -> List[Tuple[Dict, Dict]]:
        """
        Generate Q&A pairs from a single sentence.

        Args:
            sentence_ast: Parsed AST of a factual sentence

        Returns:
            List of (query_ast, answer_ast) pairs
        """
        pairs = []

        # Extract entities and properties
        entities = self.extract_entities(sentence_ast)
        properties = self.extract_properties(sentence_ast)

        # Generate questions for each template type
        for question_type, template_info in self.templates.items():
            for template in template_info["templates"]:
                # Check if sentence matches template requirements
                if self.can_apply_template(template, sentence_ast):
                    # Generate question
                    query_text = self.fill_template(template, sentence_ast)
                    query_ast = parse(query_text)

                    # Answer is the original sentence (or simplified)
                    answer_ast = sentence_ast

                    pairs.append((query_ast, answer_ast))

        return pairs

    def generate_dataset(self, num_examples: int = 100000) -> List[Dict]:
        """
        Generate full training dataset.
        """
        dataset = []

        for sentence in self.corpus:
            # Parse if not already parsed
            if "ast" not in sentence:
                sentence["ast"] = parse(sentence["text"])

            # Generate Q&A pairs
            pairs = self.generate_from_sentence(sentence["ast"])

            for query_ast, answer_ast in pairs:
                dataset.append({
                    "query_ast": query_ast,
                    "answer_ast": answer_ast,
                    "source": sentence["source"],
                    "retrieved_context": []  # Will be filled during training
                })

                if len(dataset) >= num_examples:
                    return dataset

        return dataset

# Usage
generator = QAPairGenerator(QUESTION_TEMPLATES, "data/corpus_with_sources_v2.jsonl")
training_data = generator.generate_dataset(num_examples=100000)

# Save
with open("data/training/qa_pairs_train.jsonl", "w") as f:
    for example in training_data:
        f.write(json.dumps(example) + "\n")
```

**Implementation Checklist**:
- [ ] Create `scripts/generate_qa_pairs.py`
- [ ] Implement template matching logic
- [ ] Add entity/property extraction from ASTs
- [ ] Generate training set (100K pairs)
- [ ] Generate validation set (10K pairs)
- [ ] Generate test set (10K pairs)
- [ ] Verify quality on random sample (100 examples)

#### 2.3 Create Retrieval Simulation

For each Q&A pair, simulate RAG retrieval:

```python
def add_retrieval_context(qa_pair: Dict, corpus_index, k: int = 5):
    """
    Add retrieved context to Q&A pair.
    """
    query_ast = qa_pair["query_ast"]

    # Encode query
    query_embedding = encode(query_ast)

    # Retrieve top-k similar sentences
    retrieved_asts = corpus_index.search(query_embedding, k=k)

    qa_pair["retrieved_context"] = retrieved_asts
    return qa_pair
```

**Implementation Checklist**:
- [ ] Build FAISS index from corpus
- [ ] For each Q&A pair, retrieve top-5 relevant facts
- [ ] Verify answer is usually in retrieved context
- [ ] Augment training data with retrieval simulation

---

## Phase 3: Reasoning Core Training

**Duration**: 4-6 weeks
**Status**: ❌ Not started

### Tasks

#### 3.1 Implement Training Loop

**File**: `scripts/train_reasoning_core.py`

```python
import torch
import torch.nn as nn
from torch.utils.data import DataLoader
from klareco.models.reasoning_core import ReasoningCore
from klareco.embeddings.compositional import CompositionalEmbedding
from klareco.models.tree_lstm import TreeLSTMEncoder

class ReasoningTrainer:
    """
    Train reasoning core on Q&A dataset.
    """

    def __init__(
        self,
        model: ReasoningCore,
        train_loader: DataLoader,
        val_loader: DataLoader,
        learning_rate: float = 3e-4,
        device: str = "cuda"
    ):
        self.model = model.to(device)
        self.train_loader = train_loader
        self.val_loader = val_loader
        self.device = device

        # Optimizer
        self.optimizer = torch.optim.AdamW(
            model.parameters(),
            lr=learning_rate,
            weight_decay=0.01
        )

        # Learning rate scheduler
        self.scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(
            self.optimizer,
            T_max=len(train_loader) * 50  # 50 epochs
        )

        # Loss function
        self.criterion = nn.MSELoss()  # For embedding similarity

    def train_epoch(self, epoch: int):
        """Train for one epoch."""
        self.model.train()
        total_loss = 0

        for batch_idx, batch in enumerate(self.train_loader):
            # Move to device
            query_ast = batch["query_ast"]
            retrieved_asts = batch["retrieved_context"]
            answer_ast = batch["answer_ast"]

            # Forward pass
            pred_repr = self.model(query_ast, retrieved_asts)

            # Target: answer AST embedding
            target_repr = self.model.ast_encoder(answer_ast)

            # Loss: embedding similarity
            loss = self.criterion(pred_repr, target_repr)

            # Backward pass
            self.optimizer.zero_grad()
            loss.backward()
            torch.nn.utils.clip_grad_norm_(self.model.parameters(), 1.0)
            self.optimizer.step()
            self.scheduler.step()

            total_loss += loss.item()

            # Logging
            if batch_idx % 100 == 0:
                print(f"Epoch {epoch}, Batch {batch_idx}, Loss: {loss.item():.4f}")

        return total_loss / len(self.train_loader)

    def validate(self):
        """Validate model."""
        self.model.eval()
        total_loss = 0

        with torch.no_grad():
            for batch in self.val_loader:
                query_ast = batch["query_ast"]
                retrieved_asts = batch["retrieved_context"]
                answer_ast = batch["answer_ast"]

                pred_repr = self.model(query_ast, retrieved_asts)
                target_repr = self.model.ast_encoder(answer_ast)

                loss = self.criterion(pred_repr, target_repr)
                total_loss += loss.item()

        return total_loss / len(self.val_loader)

    def train(self, num_epochs: int = 50):
        """Full training loop."""
        best_val_loss = float('inf')

        for epoch in range(num_epochs):
            train_loss = self.train_epoch(epoch)
            val_loss = self.validate()

            print(f"Epoch {epoch}: Train Loss = {train_loss:.4f}, Val Loss = {val_loss:.4f}")

            # Save best model
            if val_loss < best_val_loss:
                best_val_loss = val_loss
                self.save_checkpoint(f"models/reasoning_core/best_model.pt")

    def save_checkpoint(self, path: str):
        """Save model checkpoint."""
        torch.save({
            "model_state_dict": self.model.state_dict(),
            "optimizer_state_dict": self.optimizer.state_dict(),
            "scheduler_state_dict": self.scheduler.state_dict(),
        }, path)

# Usage
model = ReasoningCore(num_layers=12, d_model=512, nhead=8)
trainer = ReasoningTrainer(model, train_loader, val_loader)
trainer.train(num_epochs=50)
```

**Implementation Checklist**:
- [ ] Create `scripts/train_reasoning_core.py`
- [ ] Implement data loading pipeline
- [ ] Implement training loop with checkpointing
- [ ] Add logging (TensorBoard or Weights & Biases)
- [ ] Add early stopping
- [ ] Train on full dataset (100K examples)

#### 3.2 Training Configuration

**Recommended Hyperparameters**:
```python
CONFIG = {
    # Model architecture
    "num_layers": 12,
    "d_model": 512,
    "nhead": 8,
    "dim_feedforward": 2048,
    "dropout": 0.1,

    # Training
    "batch_size": 32,
    "learning_rate": 3e-4,
    "weight_decay": 0.01,
    "num_epochs": 50,
    "warmup_steps": 5000,
    "gradient_clip": 1.0,

    # Data
    "train_size": 100000,
    "val_size": 10000,
    "test_size": 10000,
    "num_retrieved_facts": 5,

    # Checkpointing
    "save_every": 1000,  # steps
    "validate_every": 500,
    "early_stopping_patience": 5,  # epochs
}
```

#### 3.3 Monitor Training

**Metrics to Track**:
- Training loss (embedding MSE)
- Validation loss
- Exact match accuracy (how often predicted AST matches target)
- Partial match accuracy (subject/verb/object individually)
- Perplexity (if using likelihood-based loss)

**Expected Training Time**:
- GPU: RTX 3090 or better
- Time: ~2-4 weeks (depending on hyperparameter tuning)
- Cost: ~$200-500 if using cloud GPUs

---

## Phase 4: Instruction Tuning

**Duration**: 2-3 weeks
**Status**: ❌ Not started (after Phase 3)

### Tasks

#### 4.1 Create Instruction Dataset

Format: System prompt + user query + expected response

```python
instruction_example = {
    "system": "Vi estas helpema asistanto kiu respondas demandojn Esperante.",
    "user_query": "Kiu estas Frodo?",
    "expected_response": "Frodo estas hobito kiu portis la Unu Ringon.",
    "source": "Wikipedia:La Sinjoro de l' Ringoj"
}
```

**Data Volume**: 5K-10K high-quality instruction examples

#### 4.2 Fine-tune Reasoning Core

Use pre-trained reasoning core from Phase 3, fine-tune on instruction data:

```python
# Lower learning rate for fine-tuning
fine_tune_config = {
    "learning_rate": 1e-4,  # 10× smaller
    "num_epochs": 10,
    "batch_size": 16,
}
```

---

## Phase 5: Evaluation & Comparison

**Duration**: 1-2 weeks
**Status**: ❌ Not started (after Phase 4)

### Tasks

#### 5.1 Create Evaluation Benchmark

**File**: `scripts/evaluate_reasoning.py`

**Benchmark Components**:
1. **Factual QA** (100 questions)
   - Simple identity: "Kiu estas X?"
   - Definitions: "Kio estas Y?"
   - Properties: "Kia estas Z?"

2. **Grammar Test** (100 examples)
   - Verify 100% grammatical correctness
   - Check case agreement, verb conjugation, etc.

3. **Citation Accuracy** (100 questions)
   - Verify answers cite correct source

4. **Edge Cases** (50 examples)
   - Unknown entities
   - Ambiguous questions
   - Multi-hop reasoning (if supported)

#### 5.2 Compare to OLMo-1B-Instruct

**Metrics**:
| Metric | OLMo-1B Target | Klareco Target | Comparison |
|--------|----------------|----------------|------------|
| Factual QA Accuracy | 75% | 75-80% | ≥ OLMo |
| Grammar Correctness | ~92% | 100% | **Better** |
| Citation Accuracy | N/A | 95%+ | **Unique** |
| Parameters | 1.18B | 20-50M | **40× smaller** |
| Inference Speed | Baseline | 5-10× faster | **Faster** |

#### 5.3 Write Evaluation Report

**File**: Create wiki page or GitHub discussion with results

---

## Implementation Timeline (Gantt Chart)

```
Month 1:
├─ Week 1-2: Phase 1 - Reasoning Core Architecture
│  ├─ Design architecture
│  ├─ Implement model
│  └─ Unit tests
├─ Week 3-4: Phase 2 - Training Data Generation
│  ├─ Design templates
│  ├─ Implement generator
│  └─ Generate 100K pairs

Month 2:
├─ Week 5-8: Phase 3 - Reasoning Core Training
│  ├─ Setup training pipeline
│  ├─ Train model (2-4 weeks)
│  └─ Hyperparameter tuning

Month 3:
├─ Week 9-10: Phase 4 - Instruction Tuning
│  ├─ Create instruction dataset
│  └─ Fine-tune model
├─ Week 11-12: Phase 5 - Evaluation
│  ├─ Create benchmark
│  ├─ Run evaluations
│  └─ Compare to OLMo
│  └─ Write report

Total: 3 months
```

---

## Risk Mitigation

### Risk 1: Training Data Quality
**Risk**: Synthetic Q&A pairs may be too simple/repetitive
**Mitigation**:
- Start with template-based generation (fast)
- Augment with human-curated examples (quality)
- Use GPT-4 to generate more diverse examples if needed

### Risk 2: Model Capacity
**Risk**: 20-50M params may not be enough
**Mitigation**:
- Start with 40M param model (middle of range)
- Scale up to 80M if performance insufficient
- Ablation studies to find minimum viable size

### Risk 3: AST Decoding Challenges
**Risk**: Generating valid ASTs from embeddings is hard
**Mitigation**:
- Start with template-based decoding (constrained)
- Gradually add flexibility
- Fallback: retrieve most similar corpus sentence

### Risk 4: Evaluation Bias
**Risk**: Self-generated test set may not be representative
**Mitigation**:
- Include human-curated test examples
- Compare to independent Esperanto Q&A datasets if available
- Qualitative evaluation with Esperanto speakers

---

## Success Criteria Checklist

### Technical Success
- [ ] Reasoning core trains without errors
- [ ] Validation loss converges
- [ ] Model generates grammatical Esperanto (100%)
- [ ] Factual accuracy ≥ 75% on test set
- [ ] Citation tracking works correctly

### Comparison Success
- [ ] Match or exceed OLMo-1B on Esperanto QA
- [ ] Beat OLMo on grammar correctness
- [ ] Demonstrate parameter efficiency (20-40×)
- [ ] Demonstrate explainability (AST traces)

### Research Success
- [ ] Prove symbolic-first thesis for M1
- [ ] Publish results (wiki, paper, blog post)
- [ ] Attract community interest
- [ ] Foundation ready for M2

---

## Resource Requirements

### Compute
- **GPU**: RTX 3090 or A100 (for training)
- **RAM**: 64GB+ (for data processing)
- **Storage**: 500GB (corpus + models + checkpoints)
- **Training time**: 2-4 weeks continuous
- **Cost**: $200-500 (if using cloud GPUs)

### Data
- **Corpus**: 5M sentences (already have)
- **Training pairs**: 100K (to generate)
- **Validation pairs**: 10K (to generate)
- **Test pairs**: 10K (to generate)

### Personnel
- **Developers**: 1-2 (for implementation)
- **Evaluators**: 2-3 Esperanto speakers (for quality checks)
- **Time commitment**: 3 months full-time equivalent

---

## Next Steps

### Immediate (This Week)
1. Create GitHub issue for M1 implementation
2. Set up project board for tracking
3. Begin architecture design (Phase 1)

### Short-term (This Month)
1. Finalize reasoning core architecture
2. Implement Q&A generator
3. Generate training dataset

### Medium-term (Next 2 Months)
1. Train reasoning core
2. Evaluate performance
3. Compare to OLMo-1B-Instruct

---

## See Also

- [[Deep-Learning-Models-Reference]] - Technical specs for all models
- [[AST-as-Thoughts-Architecture]] - How reasoning works
- [[Klareco Development Milestones]] - M1 success criteria
- [[OLMo Reference Architecture]] - Comparison target

## Related Issues

- Issue #16: Epic for M1 implementation
- Issue #14: Wikipedia extraction bug (blocking corpus)

## Related Discussions

- [Discussion #19: M1 Reasoning Core Architecture Design](https://github.com/marctjones/klareco/discussions/19)
- [Discussion #18: M1 Training Data Strategy](https://github.com/marctjones/klareco/discussions/18)
- [Discussion #20: M1 Evaluation Methodology](https://github.com/marctjones/klareco/discussions/20)

---

**Created**: December 2024
**Status**: Ready to begin Phase 1
**Owner**: To be assigned
