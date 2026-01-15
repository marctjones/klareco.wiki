# Data Quality Plan - Corpus Tier Management

# Data Quality Plan - Corpus Tier Management

## Current Tier Status (Analysis of 500K docs)

| Tier | Source | Documents | % | Parse Rate | Avg Length | Quality Status |
|------|--------|-----------|---|------------|------------|----------------|
| **2** | Fundamento Krestomatio | 6,379 | 1.3% | 99.9% | 106 chars | ⚠️ CONTAMINATED |
| **5** | Literature (books) | 187,693 | 37.5% | 99.8% | 79 chars | ✅ CLEAN |
| **6** | Wikipedia | 305,928 | 61.2% | 99.8% | 163 chars | ⚠️ NOISY |

## Tier 2 Problem: Metadata Contamination

**Sample from Tier 2:**
```
--ESPERANTOFOERENING, STOCKHOLM Estas mendeblaj : ĈE LA LIBREJO HACHETTE KAJ K-o...
```

**Issues:**
- Headers: "ESPERANTOFOERENING, STOCKHOLM"
- Publisher info: "HACHETTE", "LIBREJO"
- Table of contents entries
- Mixed language content
- **99.9% parse rate is MISLEADING** - parser accepts garbage

**Root Cause**: These are source files from Fundamenta Krestomatio, not the actual Esperanto content. The metadata headers are being parsed as if they were Esperanto text.

## Tier Quality Assessment

### Tier 2: Fundamento Krestomatio
**Current State**: ❌ BROKEN
- **Content**: Source files with metadata, headers, publisher info
- **Parse rate**: 99.9% (false positive - parser accepts garbage)
- **Vocabulary pollution**: English words, place names, numbers
- **Action needed**: FILTER or RE-EXTRACT clean content only

### Tier 5: Literature (Books)
**Current State**: ✅ GOOD
- **Content**: Clean Esperanto literary text
- **Parse rate**: 99.8%
- **Sample**: "El la Biblio Elektitaj ĉapitroj de la Psalmaro..."
- **Sources**: Religious texts, novels, translated classics
- **Action needed**: Use as primary training source

### Tier 6: Wikipedia
**Current State**: ⚠️ MIXED QUALITY
- **Content**: Encyclopedia articles
- **Parse rate**: 99.8%
- **Issues**:
  - Translation artifacts
  - Technical terminology
  - Inconsistent quality (volunteer translations)
  - Borrowed words: "tujmesaĝilo" (calque of "instant messenger")
- **Action needed**: Use selectively or for specific vocabulary expansion

## Proposed Tier System Redesign

### Tier 1: Fundamento Core ✅
**Source**: Fundamento + Ekzercaro (Zamenhof's original texts)
- **Size**: ~500 sentences
- **Quality**: Highest - grammatically perfect, authoritative
- **Use for**: Grammar rules, core vocabulary baseline
- **Status**: Need to extract clean content from current Tier 2

### Tier 2: Fundamento Krestomatio (CLEANED) 🔄
**Source**: Krestomatio examples (without metadata)
- **Size**: ~5,000 sentences (after cleaning)
- **Quality**: High - curated examples
- **Use for**: Extended core vocabulary, grammatical patterns
- **Action**: **FILTER metadata**, extract only clean Esperanto text

### Tier 3: ReVo Dictionary ✅
**Source**: Reta Vortaro definitions and examples
- **Size**: ~10,000 entries
- **Quality**: High - authoritative definitions
- **Use for**: Semantic similarity, definitions
- **Status**: Already used in Stage 1 training

### Tier 4: Textaro Corpus 📋
**Source**: Textaro collection (if available)
- **Quality**: Medium-high - verified Esperanto literature
- **Use for**: Extended vocabulary, diverse literary styles
- **Status**: TODO - check if we have this data

### Tier 5: Literature (Books) ✅
**Source**: Project Gutenberg, translated books
- **Size**: 187K+ sentences
- **Quality**: High - professional translations, literary quality
- **Use for**: PRIMARY training source, broad vocabulary
- **Status**: CURRENTLY USING for Stage 1

### Tier 6: Wikipedia ⚠️
**Source**: Esperanto Wikipedia
- **Size**: 305K+ sentences
- **Quality**: Medium - variable quality
- **Use for**: Technical vocabulary, modern terminology
- **Filters needed**:
  - Article quality score
  - Translation detection (flag non-native content)
  - Terminology validation

### Tier 7: Web Corpus ❌
**Source**: Web scraping, social media, etc.
- **Quality**: Low - unverified, grammatical errors
- **Use for**: Maybe modern colloquial usage (future)
- **Status**: NOT RECOMMENDED for current training

## Data Quality Issues to Fix

### Issue 1: Tier 2 Metadata Contamination ❌ CRITICAL
**Problem**: Source files contain headers, publisher info, English text
**Impact**: Pollutes Stage 1 vocabulary with garbage
**Solution**:
1. Re-parse Tier 2 source files with metadata filtering
2. Extract only paragraphs of Esperanto text
3. Reject lines with:
   - All caps headers
   - Publisher names (HACHETTE, etc.)
   - City names in all caps
   - Lines shorter than 20 chars (likely headers)
   - Lines with >30% non-Esperanto words

**Script needed**: `scripts/clean_tier2_metadata.py`

### Issue 2: No Quality Scoring ⚠️
**Problem**: All tiers treated equally in training
**Impact**: Low-quality sentences dilute training signal
**Solution**:
1. Add `quality_score` to each document
2. Factors:
   - Parse success rate
   - Vocabulary coverage (% Fundamento roots)
   - Sentence length (too short/long = lower quality)
   - Source tier weight
3. Use quality_score in data sampling

**Script needed**: `scripts/score_document_quality.py`

### Issue 3: No Duplicate Detection 📋
**Problem**: Same content may appear in multiple tiers
**Impact**: Training bias toward duplicated content
**Solution**:
1. Hash each sentence
2. Mark duplicates across tiers
3. Keep only highest-tier version
4. Log duplicate statistics

**Script needed**: `scripts/deduplicate_corpus.py`

### Issue 4: No Parse Error Analysis 📋
**Problem**: 99.8% parse rate might hide systematic issues
**Impact**: Might accept malformed Esperanto
**Solution**:
1. Analyze the 0.2% parse failures
2. Categorize failure types
3. Identify if parser needs improvement or data needs filtering

**Script needed**: `scripts/analyze_parse_failures.py`

## Recommended Training Data Strategy

### For Stage 1 Root Embeddings
**Use**: Tier 5 ONLY (current fix)
- Rationale: Clean literary Esperanto, broad vocabulary
- Expected vocab: ~10-15K roots
- Quality: High

### For M1 Selectional Preferences  
**Use**: Tier 5 with filters (`--prefer-high-tier --min-parse-rate 0.95`)
- Rationale: Need high-quality subject-verb-object triples
- Current: ✅ Already implemented

### For M2 Grammatical Relations
**Use**: Tier 1-2 (cleaned) + Tier 5
- Rationale: Need grammatically perfect examples for case/tense/mood
- Tier 1-2: Perfect grammar (small but authoritative)
- Tier 5: Varied grammatical constructions (large, diverse)

### For M3 Discourse Understanding
**Use**: Tier 5 (multi-sentence sequences)
- Rationale: Need coherent multi-sentence text
- Books provide natural discourse structure
- Wikipedia may be too fragmented

### For AST Reasoning Core
**Use**: All tiers with quality weighting
- Rationale: Need diverse reasoning examples
- Weight: Tier 1=5.0, Tier 2=4.0, Tier 3=3.0, Tier 5=2.0, Tier 6=1.0

## Action Items

### Immediate (Blocks M1 validation)
- [x] Fix Stage 1 to use Tier 5 only
- [ ] Verify Stage 1 vocabulary is clean
- [ ] Validate M1 works with clean embeddings

### Short Term (1-2 weeks)
- [ ] Create `scripts/clean_tier2_metadata.py` - Filter Fundamento source files
- [ ] Re-extract Tier 2 as clean Fundamento content
- [ ] Add quality scoring to corpus documents
- [ ] Deduplicate corpus across tiers

### Medium Term (1 month)
- [ ] Analyze parse failures (0.2%)
- [ ] Implement tier-based sampling for training
- [ ] Add Wikipedia quality filtering
- [ ] Document tier selection guidelines for each model

### Long Term (Future)
- [ ] Acquire Textaro corpus (if available)
- [ ] Build tier quality dashboard
- [ ] Implement active learning (sample hard examples)

## Quality Metrics to Track

### Per-Tier Metrics
- Parse success rate
- Average sentence length
- Vocabulary diversity (unique roots / total roots)
- Fundamento coverage (% sentences with ≥1 Fundamento root)
- Duplicate ratio

### Cross-Tier Metrics
- Vocabulary overlap between tiers
- Duplicate sentence count
- Quality score distribution
- Training sample distribution

## Success Criteria

**Tier 2 Cleaned**:
- [ ] 0 metadata lines (no "HACHETTE", city names, etc.)
- [ ] 100% Esperanto text
- [ ] Parse rate ≥95%
- [ ] Vocabulary: only Esperanto roots

**Stage 1 Vocabulary**:
- [ ] No English words in top 1000 roots
- [ ] No numbers in top 1000 roots
- [ ] All Fundamento roots present
- [ ] All M1 test roots present

**M1 Validation**:
- [ ] Plausible triples: score ≥0.7
- [ ] Implausible triples: score ≤0.3
- [ ] Score separation: ≥0.4

## References

- **Issue #479**: Fix Stage 1 vocabulary corruption
- **Task #479**: Retrain Stage 1 with Tier 5 only
- **Doc**: `docs/STAGE1_RETRAIN_NEEDED.md`
