# Corpus Building: Task #25 - Wikipedia Integration

**Status**: P0-CRITICAL Blocker (Blocks all M1/M2 work)

## Overview

Task #25 addresses a critical data pipeline issue: Wikipedia sentences (4.2M) exist in the extraction stage but are NOT included in the unified corpus or indexes. This blocks all retrieval testing and Q&A functionality.

## The Problem

**Root Cause**: Wrong corpus builder was used initially
- Used: `parse_corpus.py` (old script, books-only)
- Should use: `build_enhanced_corpus.py` (supports Wikipedia + books)

**Impact**:
- Wikipedia data missing from corpus → no Wikipedia answers in Q&A
- All 32 M1/M2 retrieval tasks are blocked
- Cannot test or benchmark retrievers properly

**Evidence**:
```bash
# Wikipedia extraction exists
$ wc -l data/extracted/wikipedia_sentences.jsonl
4,204,488 data/extracted/wikipedia_sentences.jsonl

# But corpus has only books
$ python -c "import json; print(sum(1 for _ in open('data/corpus/unified_corpus.jsonl')))"
8,234  # Only Gutenberg books!
```

## The Solution

### Quick Start

**Run this command in a separate terminal:**

```bash
cd /home/marc/Projects/klareco
./scripts/build_corpus_with_wikipedia.sh
```

**Estimated time**: 1-2 hours for full corpus (~4.5M sentences)

**Output**: `data/corpus/unified_corpus.jsonl` (~20-25 GB)

### What the Script Does

1. **Validates prerequisites**: Python, venv, input files
2. **Backs up existing corpus**: Creates timestamped backup
3. **Builds books corpus**: Processes Gutenberg extraction (tier 5)
4. **Builds Wikipedia corpus**: Processes Wikipedia extraction (tier 6)
5. **Merges corpora**: Combines books + Wikipedia
6. **Validates Wikipedia inclusion**: Confirms key articles present
7. **Shows statistics**: Source breakdown, tier distribution

### Features

- **Live Progress Tracking**: Shows sentences/sec, percentage complete
- **Auto-Checkpointing**: Saves state every 30 seconds
- **Resume Capability**: Recovers from interruptions
- **Verbose Mode**: Detailed logging for debugging
- **Color-Coded Output**: Easy status recognition
- **Wikipedia Validation**: Confirms key articles included
- **Comprehensive Logging**: Full log saved to `logs/`

## Usage Options

### Normal Mode (Recommended)
```bash
./scripts/build_corpus_with_wikipedia.sh
```

### Verbose Mode (Detailed Progress)
```bash
./scripts/build_corpus_with_wikipedia.sh --verbose
```

### Fresh Start (Ignore Checkpoints)
```bash
./scripts/build_corpus_with_wikipedia.sh --fresh
```

### Resume After Interruption
```bash
# Just run normally - automatically resumes from checkpoint
./scripts/build_corpus_with_wikipedia.sh
```

### Help
```bash
./scripts/build_corpus_with_wikipedia.sh --help
```

## Expected Output

### Progress Updates
```
[INFO] Processing books_sentences.jsonl: 8,234 sentences
Progress: 1,000/8,234 (12.1%) - 120 sent/sec
Progress: 2,000/8,234 (24.3%) - 125 sent/sec
...

[INFO] Processing wikipedia_sentences.jsonl: 4,204,488 sentences
Progress: 100,000/4,204,488 (2.4%) - 450 sent/sec
Progress: 200,000/4,204,488 (4.8%) - 460 sent/sec
...
```

### Final Summary
```
=== Summary ===

✓ Task #25 Complete!

Output:
  File: data/corpus/unified_corpus.jsonl
  Size: 21.3GB
  Lines: 4,512,722

Wikipedia sentences found: 4,204,488

Key articles found:
  ✓ L. L. Zamenhof: 127 sentences
  ✓ Esperanto: 386 sentences
  ✓ La Espero: 24 sentences

Next Steps:
  1. Rebuild index:
     ./scripts/index_slot.sh --fresh

  2. Test Q&A queries:
     python scripts/demo_slot_retrieval.py --query "Kiu kreis Esperanton?"

  3. Run benchmarks:
     ./scripts/benchmark_slot_retrievers.py
```

## Monitoring Progress

### Check Log File
```bash
# In another terminal
tail -f logs/corpus_build_$(date +%Y%m%d)*.log
```

### Count Output Lines
```bash
wc -l data/corpus/unified_corpus.jsonl
```

### Check for Wikipedia
```bash
python3 -c "
import json
wiki = 0
with open('data/corpus/unified_corpus.jsonl') as f:
    for line in f:
        if json.loads(line).get('source', {}).get('tier') == 6:
            wiki += 1
            if wiki >= 10: break
print(f'Found Wikipedia sentences: {wiki}+')
"
```

## Troubleshooting

### If Script Fails

1. **Check log file**:
   ```bash
   cat logs/corpus_build_*.log | tail -50
   ```

2. **Resume from checkpoint**:
   ```bash
   ./scripts/build_corpus_with_wikipedia.sh  # Automatically resumes
   ```

3. **Start fresh**:
   ```bash
   ./scripts/build_corpus_with_wikipedia.sh --fresh
   ```

### If No Wikipedia Found

This should NOT happen if script completes successfully, but if it does:

```bash
# Verify Wikipedia extraction exists
ls -lh data/extracted/wikipedia_sentences.jsonl

# Count sentences
wc -l data/extracted/wikipedia_sentences.jsonl

# Check a sample
head -1 data/extracted/wikipedia_sentences.jsonl | python3 -m json.tool
```

### If Out of Disk Space

Corpus will be ~20-25GB. Ensure you have at least 30GB free:

```bash
df -h .
```

## What Gets Created

```
data/corpus/
├── unified_corpus.jsonl           # FINAL OUTPUT
├── unified_corpus.jsonl.backup_*  # Backup of previous corpus
└── build_YYYYMMDD_HHMMSS/         # Build artifacts
    ├── books_corpus.jsonl         # Books only
    └── wikipedia_corpus.jsonl     # Wikipedia only

logs/
├── corpus_build_YYYYMMDD_HHMMSS.log  # Full log
└── corpus_build_checkpoint.json      # Resume state (deleted on success)
```

## After Completion

### Verify Wikipedia Inclusion

```bash
python3 << 'EOF'
import json
from collections import Counter

wiki_count = 0
key_articles = Counter()

with open('data/corpus/unified_corpus.jsonl') as f:
    for line in f:
        doc = json.loads(line)
        source = doc.get('source', {})

        if source.get('tier') == 6:
            wiki_count += 1
            article = source.get('article_title', '')
            if article in ['L. L. Zamenhof', 'Esperanto', 'La Espero']:
                key_articles[article] += 1

print(f"✓ Wikipedia sentences: {wiki_count:,}")
print(f"\nKey articles:")
for article, count in key_articles.items():
    print(f"  {article}: {count} sentences")
EOF
```

### Next: Rebuild Index

```bash
./scripts/index_slot.sh --fresh
```

This will create a new index including the Wikipedia data.

## Performance Notes

**Typical Speeds** (on modern laptop):
- Books: ~120-150 sentences/sec
- Wikipedia: ~400-500 sentences/sec

**Bottlenecks**:
- AST parsing (CPU-bound)
- Disk I/O for checkpoint writes

**Optimization**:
- Uses latest parser with Bug #1 fix
- Atomic checkpoint saves
- Batched progress updates

## Technical Details

### Corpus Schema

Each document in `unified_corpus.jsonl`:

```json
{
  "text": "La kato sidas sur la tablo.",
  "ast": {
    "tipo": "frazo",
    "subjekto": {...},
    "verbo": {...},
    "objekto": null,
    "aliaj": [...]
  },
  "features": {
    "negita": false,
    "tempo": "prezenco",
    "fraztipo": "deklaro",
    "modo": "indikativo"
  },
  "source": {
    "type": "wikipedia",
    "tier": 6,
    "article_title": "Kato",
    "url": "https://eo.wikipedia.org/wiki/Kato"
  },
  "word_count": 6,
  "parse_rate": 1.0
}
```

### Tier System

| Tier | Source | Weight | Count |
|------|--------|--------|-------|
| 1 | Fundamento | 1.0 | ~1K |
| 2 | Fundamenta Krestomatio | 0.9 | ~3K |
| 5 | Literature (Gutenberg) | 0.5 | ~8K |
| 6 | Wikipedia | 0.4 | ~4.2M |

Higher tiers = more authoritative sources = higher ranking in retrieval.

### Quality Filtering

Documents are filtered by parse rate (default: >50%):
- Parse rate = successful words / total words
- AST must be valid
- At least one content word required

### Script Architecture

**Shell Script**: `scripts/build_corpus_with_wikipedia.sh`
- Prerequisite checking
- Virtual environment activation
- Backup management
- Progress monitoring
- Validation
- User-friendly interface

**Python Implementation**: `scripts/build_enhanced_corpus.py`
- Line-by-line processing
- AST parsing
- Quality filtering
- Tier assignment
- Checkpoint management
- Wikipedia metadata preservation

## Dependencies

### Required Files

- `data/extracted/books_sentences.jsonl` - Gutenberg extraction
- `data/extracted/wikipedia_sentences.jsonl` - Wikipedia extraction

If missing, run extraction first:

```bash
./scripts/extract_gutenberg.sh
./scripts/extract_wikipedia.sh
```

### Python Requirements

- Python 3.8+
- Klareco parser (`klareco.parser`)
- Virtual environment (.venv or venv)

## Related Documentation

- **TASK_25_QUICK_START.md** - Quick reference guide
- **PROJECT_ORGANIZATION.md** - Full project organization
- **Data-Pipeline-and-Training.md** - Overall pipeline overview
- **Corpus-Management.md** - Corpus structure and usage

## See Also

- **GitHub Issue**: [#25 - Build corpus using build_enhanced_corpus.py](https://github.com/marctjones/klareco/issues/25)
- **Priority**: P0-CRITICAL
- **Labels**: data-quality, blocker
- **Blocks**: Tasks #3, #9-34 (all M1/M2 retrieval work)
