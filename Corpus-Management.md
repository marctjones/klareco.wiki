# Corpus Management

## Overview

Klareco corpus management focuses on building high-quality Esperanto text collections with rich metadata for training and retrieval.

## Corpus Sources

### M1 Enhanced Corpus (Current - December 2024)

**Production corpus** for M1 milestone training:
- **Size**: 4,231,363 sentences (4.2M Wikipedia + 26.9K books)
- **File size**: 18.5 GB
- **Parse quality**: 95% of sentences have ≥0.7 parse quality
- **Built**: Issue #28 (completed December 2024)
- **Location**: `data/corpus_enhanced_m1.jsonl`

**Quality distribution**:
- **69.9%** excellent (0.9-1.0 parse quality)
- **25.1%** good (0.7-0.9 parse quality)
- **3.9%** fair (0.5-0.7 parse quality)
- **1.1%** poor (<0.5 parse quality)

**Morpheme statistics** (Issue #41):
- **Total word instances**: 77,972,412
- **Unique roots**: 2,098,172 (includes proper nouns, numbers)
- **Top 5,000 roots**: 81.2% coverage
- **Top 10,000 roots**: 85.3% coverage

### Wikipedia (Vikipedio)
- **Size**: 4,204,488 sentences
- **Quality**: ~95% parse quality ≥0.7
- **Metadata**: Article title, ID, section, timestamp
- **Usage**: General knowledge, Q&A training
- **Extracted**: Issue #28

### Books
- **Total**: 26,875 sentences
- **Sources**: LOTR, The Hobbit, Edgar Allan Poe, others
- **Metadata**: Chapter name, sentence position
- **Usage**: Narrative understanding, literary content
- **Extracted**: Issue #28

### Legacy Corpus (Pre-M1)
- **Tatoeba EN-EO**: 271K parallel sentences
- **Purpose**: Initial semantic similarity training
- **Status**: Being replaced by M1 morpheme-aware embeddings

## Building Enhanced Corpus

### Three-Step Process

**Step 1: Extract Wikipedia** (~2-3 hours)
\`\`\`bash
./scripts/run_wikipedia_extraction.sh
\`\`\`
- Parses MediaWiki XML
- Extracts article titles, sections
- Output: \`data/extracted/wikipedia_sentences.jsonl\`

**Step 2: Extract Books** (~5-10 minutes)
\`\`\`bash
./scripts/run_books_extraction.sh
\`\`\`
- Detects chapter markers
- Tracks sentence positions
- Output: \`data/extracted/books_sentences.jsonl\`

**Step 3: Build Corpus** (~1-2 hours)
\`\`\`bash
./scripts/run_corpus_builder.sh
\`\`\`
- Parses to ASTs
- Filters by quality (≥50% parse rate)
- Output: \`data/enhanced_corpus/corpus_with_metadata.jsonl\`

## Metadata Structure

### Wikipedia Entry
\`\`\`json
{
  "text": "AIM estas tujmesaĝilo...",
  "source": "wikipedia",
  "article_title": "AIM",
  "article_id": 1,
  "section": "Priskribo",
  "ast": {...},
  "parse_rate": 0.92
}
\`\`\`

### Book Entry
\`\`\`json
{
  "text": "La hobito vivis en truo...",
  "source": "la_hobito",
  "chapter": "NEATENDITA FESTO",
  "sentence_in_chapter": 15,
  "ast": {...},
  "parse_rate": 0.89
}
\`\`\`

## Quality Control

### Parse Rate Filtering

Filter threshold controls quality vs quantity:

| Rate | Quality | Included | Use Case |
|------|---------|----------|----------|
| 0.3  | Low     | ~98%     | Maximum data |
| 0.5  | Medium  | ~90%     | **Default** |
| 0.7  | High    | ~75%     | Strict quality |
| 0.9  | Very High | ~50%   | Near-perfect only |

### Parse Rate Calculation
\`\`\`
parse_rate = successfully_parsed_words / total_words
\`\`\`

Example:
- Sentence: "La hobito vidas la ringon" (5 words)
- Parsed: 5/5 words → parse_rate = 1.0 ✓
- Parsed: 4/5 words → parse_rate = 0.8 ✓
- Parsed: 2/5 words → parse_rate = 0.4 ✗ (filtered if threshold = 0.5)

## Indexing for Retrieval

After building corpus, create searchable index:

\`\`\`bash
python scripts/index_corpus.py \\
    --corpus data/enhanced_corpus/corpus_with_metadata.jsonl \\
    --output data/corpus_index \\
    --batch-size 32
\`\`\`

**Output**:
- \`embeddings.npy\`: Sentence embeddings
- \`faiss_index.bin\`: Fast similarity search
- \`metadata.jsonl\`: Full metadata for citations

## Corpus Statistics

### By Source

| Source | Sentences | Parse Rate | Coverage |
|--------|-----------|------------|----------|
| Wikipedia | 3.8M | 91-93% | General knowledge |
| LOTR | 1.1M | 88-91% | Fantasy, narrative |
| Hobbit | 200K | 89-92% | Adventure |
| Poe | 50K | 87-90% | Gothic, mystery |

### By Quality

After filtering (≥50% parse rate):
- **Total**: ~5.1M sentences
- **High quality (≥90%)**: ~4.2M sentences (82%)
- **Medium quality (70-90%)**: ~700K sentences (14%)
- **Lower quality (50-70%)**: ~200K sentences (4%)

## Citation Examples

### Wikipedia Citation
\`\`\`python
citation = f"Wikipedia: '{article_title}', section '{section}'"
# "Wikipedia: 'AIM', section 'Priskribo'"
\`\`\`

### Book Citation
\`\`\`python
citation = f"{source_name}, '{chapter}', sentence {position}"
# "La Hobito, 'NEATENDITA FESTO', sentence 42"
\`\`\`

## Maintenance

### Adding New Sources

1. Add cleaned text to \`data/cleaned/\`
2. Update \`scripts/extract_books_with_metadata.py\` (add to BOOKS list)
3. Run extraction and rebuild:
   \`\`\`bash
   ./scripts/run_books_extraction.sh
   ./scripts/run_corpus_builder.sh
   \`\`\`

### Updating Quality Threshold

\`\`\`bash
# Stricter quality (≥70%)
./scripts/run_corpus_builder.sh --min-parse-rate 0.7

# More permissive (≥30%)
./scripts/run_corpus_builder.sh --min-parse-rate 0.3
\`\`\`

### Reindexing

After corpus changes, rebuild index:
\`\`\`bash
rm -rf data/corpus_index
python scripts/index_corpus.py \\
    --corpus data/enhanced_corpus/corpus_with_metadata.jsonl \\
    --output data/corpus_index
\`\`\`

## Storage Requirements

| Component | Size | Purpose |
|-----------|------|---------|
| Raw extractions | ~2-4 GB | Intermediate data |
| Enhanced corpus | ~15-20 GB | Final corpus with ASTs |
| Index | ~500 MB | Fast retrieval |
| **Total** | **~20-25 GB** | Complete system |

## Related Pages

- [[Two-Stage Retrieval Architecture]] - How retrieval uses the corpus
- [[RAG System Overview]] - Complete RAG pipeline
- See \`docs/CORPUS_BUILDING.md\` in repo for detailed technical guide
