# Corpus Management

## Overview

Klareco corpus management focuses on building high-quality Esperanto text collections with rich metadata for training and retrieval.

## Corpus Sources

### Wikipedia (Vikipedio)
- **Size**: ~3.8M sentences
- **Quality**: 91-93% parse rate
- **Metadata**: Article title, ID, section, timestamp
- **Usage**: General knowledge, Q&A training

### Books
- **Lord of the Rings**: ~1.1M sentences (88-91% parse rate)
- **The Hobbit**: ~200K sentences (89-92% parse rate)
- **Edgar Allan Poe**: ~50K sentences (87-90% parse rate)
- **Metadata**: Chapter name, sentence position

### Total Corpus
- **~5.1M sentences** with full metadata
- **Average parse rate**: ~91%
- **File size**: 15-20 GB (with ASTs)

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
