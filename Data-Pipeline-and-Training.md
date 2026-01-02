# Data Pipeline and Training

Complete guide to building, indexing, and training the Klareco system.

## Overview

The Klareco data pipeline transforms raw Esperanto texts into a searchable, AST-enriched corpus for training and retrieval:

```
Raw Texts → Cleaned Texts → Extracted Sentences → Parsed Corpus → FAISS Index → Training
```

## Pipeline Stages

### Stage 0: Raw Data Collection

**Sources:**
- **Gutenberg**: Public domain books in Esperanto (111 books, ~194K sentences)
- **Wikipedia**: Esperanto Wikipedia dump (~4.2M sentences)
- **Fundamento**: Zamenhof's authoritative foundation (1905)

**Location:**
- `data/raw/eo/` - Gutenberg texts
- `data/raw/fundamento/` - Fundamento texts
- `data/revo/` - ReVo dictionary

### Stage 1: Text Cleaning

Removes Gutenberg headers/footers and boilerplate.

**Scripts:**
- `scripts/clean_gutenberg.py` - Clean individual Gutenberg files
- `scripts/extract_wikipedia_with_metadata.py` - Extract Wikipedia sentences

**Output:**
- `data/cleaned/eo/*.txt` - Cleaned Gutenberg texts (111 files, 24 MB)
- `data/extracted/wikipedia_sentences.jsonl` - Wikipedia with metadata (1.4 GB)

**Quality Tests:**
- `tests/test_cleaned_data.py` - Validates no Gutenberg boilerplate remains

### Stage 2: Sentence Extraction

Extracts sentences with metadata (chapter, source, position).

**Scripts:**
- `scripts/extract_gutenberg.py` - Extract sentences from cleaned books
  - **Dynamic discovery**: Automatically finds all `.txt` files in `data/cleaned/eo/`
  - **Chapter detection**: Recognizes ALL CAPS headers, numbered chapters, Roman numerals
  - **Metadata tracking**: Chapter, paragraph, sentence position
  - **Skips**: wikipedia.txt (separate extraction), copyrighted works

- `scripts/extract_gutenberg.sh` - Shell wrapper with progress indicators

**Usage:**
```bash
# List discovered books
python scripts/extract_gutenberg.py --list-only

# Extract all books
./scripts/extract_gutenberg.sh
```

**Output:**
- `data/extracted/books_sentences.jsonl` - All books (194K sentences, 53 MB)
  - 111 sources from Fundamenta Krestomatio to modern translations
  - Each entry includes: text, source, chapter, paragraph, line number

**Format:**
```json
{
  "text": "La kato sidas sur la tablo.",
  "source": "fundamenta_krestomatio",
  "source_name": "Fundamenta Krestomatio",
  "chapter": "FABELOJ KAJ LEGENDOJ",
  "chapter_number": null,
  "sentence_in_chapter": 42,
  "paragraph": 5,
  "line_number": 128
}
```

### Stage 3: AST Parsing and Corpus Building

Parses sentences to Abstract Syntax Trees (ASTs) using the 16-rule Esperanto parser.

**Scripts:**
- `scripts/build_enhanced_corpus.py` - Parse extracted JSONL to AST corpus
  - **Stages**: `books`, `wiki`, `merge`, or `all`
  - **Filtering**: Min parse rate (default 0.5)
  - **Checkpointing**: Resumable processing
  - **Speed**: ~2,000-3,000 sentences/sec

**Usage:**
```bash
# Process books only (~1 minute)
python scripts/build_enhanced_corpus.py --stage books

# Process Wikipedia (~35 minutes)
python scripts/build_enhanced_corpus.py --stage wiki

# Merge into final corpus
python scripts/build_enhanced_corpus.py --stage merge

# All stages at once
python scripts/build_enhanced_corpus.py --stage all
```

**Shell Wrapper:**
```bash
# Convenience wrapper (runs all stages)
./scripts/parse_corpus.sh
```

**Output:**
- `data/enhanced_corpus/books_corpus.jsonl` - Books with ASTs (194K, 613 MB)
- `data/enhanced_corpus/wikipedia_corpus.jsonl` - Wikipedia with ASTs (4.2M, ~13 GB)
- `data/enhanced_corpus/corpus_with_metadata.jsonl` - Merged final corpus (4.4M)
- `data/enhanced_corpus/corpus_metadata.json` - Statistics and tier counts

**Format:**
```json
{
  "text": "La kato sidas sur la tablo.",
  "source": {
    "tier": 2,
    "name": "fundamenta_krestomatio",
    "source_name": "Fundamenta Krestomatio",
    "chapter": "FABELOJ KAJ LEGENDOJ",
    "weight": 5.0
  },
  "ast": {
    "tipo": "frazo",
    "subjekto": { "tipo": "vortgrupo", "kerno": {...} },
    "verbo": { "tipo": "vorto", "radiko": "sid", ... },
    "objekto": null,
    "aliaj": [...]
  },
  "parse_rate": 0.92,
  "word_count": 6
}
```

**Tier System:**
- **Tier 1**: Fundamento (weight 10.0)
- **Tier 2**: Fundamenta Krestomatio (weight 5.0)
- **Tier 3**: Authoritative classics (weight 3.0)
- **Tier 5**: General literature (weight 0.8-1.0)
- **Tier 6**: Wikipedia (weight 0.5)

### Stage 4: Index Building

Creates FAISS vector index for semantic search.

**Scripts:**
- `scripts/index_merged.py` - Build tiered FAISS index
  - **Compositional embeddings**: Root (64d) + affix (8d) + grammar (8d) = 128d
  - **Tier-based weighting**: Boost authoritative sources
  - **Function word exclusion**: Only content words get embeddings

**Usage:**
```bash
# Build full index
python scripts/index_merged.py --fresh

# Authoritative sources only (faster)
python scripts/index_merged.py --authoritative-only

# Custom corpus
python scripts/index_merged.py \
  --corpus data/enhanced_corpus/corpus_with_metadata.jsonl \
  --output data/indexes/my_index \
  --fresh
```

**Output:**
- `data/indexes/merged/embeddings.npy` - Sentence embeddings (128d)
- `data/indexes/merged/faiss.index` - FAISS index
- `data/indexes/merged/metadata.jsonl` - Source metadata per sentence
- `data/indexes/merged/index_metadata.json` - Index statistics

### Stage 5: Model Training

Train compositional embeddings for semantic similarity.

**Phase 1: Root Embeddings (Stage 1)**

Train embeddings for content word roots only.

**Scripts:**
- `scripts/train_root_embeddings.py` - Train root embeddings
- `scripts/run_fundamento_training.sh` - Train on Fundamento corpus

**Model:**
- **Input**: Root vocabulary (~15K roots)
- **Architecture**: Embedding layer (64d per root)
- **Training**: Contrastive learning on parsed sentences
- **Output**: `models/root_embeddings/best_model.pt`

**Usage:**
```bash
# Train on Fundamento
./scripts/run_fundamento_training.sh

# Train on full corpus
python scripts/train_root_embeddings.py \
  --corpus data/enhanced_corpus/corpus_with_metadata.jsonl \
  --output models/root_embeddings \
  --epochs 10
```

**Phase 2: Affix Composition**

Affix embeddings are learned as transformations of root embeddings.

**Model:**
- **Prefixes**: 8d embeddings (mal-, re-, ek-, etc.)
- **Suffixes**: 8d embeddings (-ejo, -ilo, -isto, etc.)
- **Composition**: `embedding = root + prefix + suffix + ending + grammar`

**Phase 3: Semantic Similarity**

Train similarity scoring between sentences.

**Scripts:**
- `scripts/train_semantic_similarity.py`

**Model:**
- **Encoder**: TreeLSTM or compositional pooling
- **Output**: 128d sentence embeddings
- **Loss**: Contrastive loss (same document = similar, different = dissimilar)

## File Locations

### Data Files (Not in Git)

```
data/
├── raw/                           # Stage 0: Raw source texts
│   ├── eo/                       # Gutenberg books (111 files)
│   └── fundamento/               # Fundamento texts
├── cleaned/                       # Stage 1: Cleaned texts
│   └── eo/*.txt                  # 111 cleaned books (24 MB)
├── extracted/                     # Stage 2: Extracted sentences
│   ├── books_sentences.jsonl     # 194K sentences, 53 MB
│   └── wikipedia_sentences.jsonl # 4.2M sentences, 1.4 GB
├── enhanced_corpus/               # Stage 3: Parsed corpus
│   ├── books_corpus.jsonl        # 194K with ASTs, 613 MB
│   ├── wikipedia_corpus.jsonl    # 4.2M with ASTs, ~13 GB
│   ├── corpus_with_metadata.jsonl # Merged final (4.4M)
│   └── corpus_metadata.json      # Statistics
└── indexes/                       # Stage 4: FAISS indexes
    └── merged/
        ├── embeddings.npy        # 128d embeddings
        ├── faiss.index          # FAISS index
        └── metadata.jsonl       # Metadata per sentence

models/
└── root_embeddings/              # Stage 5: Trained models
    ├── best_model.pt            # Best checkpoint
    └── training.log             # Training history
```

### Vocabulary Files

```
data/vocabularies/
├── fundamento_roots.json        # Tier 1 vocabulary
├── clean_roots.json            # Extracted from corpus
├── prefix_vocab.json           # Esperanto prefixes
└── suffix_vocab.json           # Esperanto suffixes
```

## Complete Pipeline Example

```bash
# 1. Clean raw texts (if needed)
python scripts/clean_gutenberg.py data/raw/eo/12345_Book.txt

# 2. Extract sentences with metadata
./scripts/extract_gutenberg.sh

# 3. Build corpus with ASTs (35-40 min for full corpus)
python scripts/build_enhanced_corpus.py --stage all

# 4. Build FAISS index
python scripts/index_merged.py --fresh

# 5. Train root embeddings
./scripts/run_fundamento_training.sh

# 6. Train semantic similarity (optional)
python scripts/train_semantic_similarity.py \
  --corpus data/enhanced_corpus/corpus_with_metadata.jsonl
```

## Performance Benchmarks

| Stage | Input Size | Output Size | Time | Speed |
|-------|-----------|-------------|------|-------|
| Extraction (books) | 111 files, 24 MB | 194K sentences, 53 MB | ~1 min | 35K sent/sec |
| Extraction (wiki) | 4.2M sentences | 1.4 GB JSONL | ~10 min | N/A |
| AST Parsing (books) | 194K sentences | 613 MB | ~1 min | 3K sent/sec |
| AST Parsing (wiki) | 4.2M sentences | ~13 GB | ~35 min | 2K sent/sec |
| Index Building | 4.4M sentences | FAISS index | ~20 min | N/A |
| Root Training | 18K Fundamento | 320K params | ~10 min | N/A |

## Data Quality Tests

```bash
# Run all quality tests
./scripts/test_all.sh

# Test specific stage
python -m pytest tests/test_cleaned_data.py -v      # Stage 1
python -m pytest tests/test_extracted_data.py -v    # Stage 2
python -m pytest tests/test_corpus_integrity.py -v  # Stage 3
python -m pytest tests/test_index_integrity.py -v   # Stage 4
```

## Troubleshooting

### "ModuleNotFoundError: No module named 'data.merged_vocabulary'"

**Solution:**
```bash
# Ensure data module is set up
touch data/__init__.py
cp data/_cache/merged_vocabulary.py data/merged_vocabulary.py
```

### Extraction script fails to find books

**Solution:**
The extraction script uses dynamic discovery. Check:
```bash
# List discovered books
python scripts/extract_gutenberg.py \
  --cleaned-dir data/cleaned \
  --list-only
```

### Corpus building runs out of memory

**Solution:**
Process stages separately:
```bash
# Process books first (small)
python scripts/build_enhanced_corpus.py --stage books

# Then Wikipedia
python scripts/build_enhanced_corpus.py --stage wiki

# Finally merge
python scripts/build_enhanced_corpus.py --stage merge
```

### Checkpointing and Resume

All long-running scripts support checkpointing:
```bash
# Resume from checkpoint (default)
python scripts/build_enhanced_corpus.py --stage wiki

# Start fresh
python scripts/build_enhanced_corpus.py --stage wiki --fresh
```

## See Also

- [AST-Enrichment-Pipeline](AST-Enrichment-Pipeline.md) - Detailed AST structure
- [Compositional-Embeddings](Compositional-Embeddings.md) - Embedding architecture
- [Corpus-Management](Corpus-Management.md) - Corpus organization
- [Esperanto-Grammar-Reference](Esperanto-Grammar-Reference.md) - Grammar rules
