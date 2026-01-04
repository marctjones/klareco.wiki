# Q&A Retrieval Evaluation Results

**Date:** 2026-01-04
**Benchmark:** 50-question Esperanto Q&A benchmark
**Retrievers Tested:** HNSW, ScaNN, MultiFAISS, Hybrid (FAISS+mmap)
**Total Evaluations:** 200 (50 questions × 4 retrievers)

## Executive Summary

**Winner:** **Hybrid retriever** achieves **38% accuracy** (19/50 questions answered correctly).

The evaluation reveals that:
1. **Slot-based retrieval works excellently for grammar questions** (75% success)
2. **Corpus is missing key Wikipedia articles** causing factual questions to fail (8% success)
3. **Morphological pattern explanations are needed** for analogy questions (10% success)
4. **Hybrid reranking provides significant improvement** over single-stage retrieval (+8-18pp)

## Overall Results

| Retriever | Perfect | Good | Partial | None | Top-10 Accuracy | Avg Latency |
|-----------|---------|------|---------|------|-----------------|-------------|
| **Hybrid** 🥇 | 6 (12%) | 0 | 13 (26%) | 31 (62%) | **38%** | 59.7ms |
| **ScaNN** 🥈 | 5 (10%) | 0 | 10 (20%) | 35 (70%) | **30%** | **22.5ms** ⚡ |
| **HNSW** 🥉 | 6 (12%) | 0 | 8 (16%) | 36 (72%) | **28%** | 45.4ms |
| **MultiFAISS** | 5 (10%) | 1 (2%) | 4 (8%) | 40 (80%) | **20%** | 34.6ms |

### Quality Definitions

- **Perfect**: Top-3 answer fully answers the question
- **Good**: Top-5 answer provides correct information
- **Partial**: Rank 6-10 contains partial/related information
- **None**: No relevant information in top-10

## Performance by Question Type

| Question Type | Count | Success Rate | Best Retriever | Notes |
|--------------|-------|--------------|----------------|-------|
| **Grammar formation** | 8 | **75%** (6/8) | All equal | Slot-based retrieval excels ✓ |
| **Definitions** | 10 | **40%** (4/10) | MultiFAISS | Depends on Wikipedia articles |
| **Factual (who/when/where)** | 12 | **8%** (1/12) | All fail | Missing Wikipedia articles ✗ |
| **Pattern inference** | 10 | **10%** (1/10) | All fail | No morphology corpus ✗ |
| **Trick/Impossible** | 10 | **100%** rejection | All | Correctly returns no answer ✓ |

## Key Findings

### ✅ What's Working Well

1. **Grammar Formation Questions** (75% success)
   - "Kiel oni formas la estontecon?" (How to form future tense?) → **Found** "-os" ending
   - "Kio estas la kondiĉa modo?" (What is conditional mood?) → **Found** "-us" explanation
   - "Kio estas la finaĵo de substantivo?" (What is noun ending?) → **Found** "-o"
   - **Why it works:** Corpus contains grammar articles, slot-based matching finds verb tenses/endings

2. **Definition Questions** (40% success when article exists)
   - "Kio estas adverbo?" (What is an adverb?) → **Perfect answer** (MultiFAISS)
   - **Why it works:** Wikipedia articles retrieved directly

3. **Rejecting Impossible Questions** (100% success)
   - "Kio estas la ĉefurbo de Marso?" (Capital of Mars?) → **Correctly** returns no answer
   - "Kiu gajnis la Esperanto-mondĉampionaton en 2075?" (Future event) → **Correctly** rejects
   - **Why it works:** Retrievers don't hallucinate, appropriately return nothing

### ❌ What's Failing Systematically

1. **Factual Questions** (92% failure - 1/12 answered)
   - "Kiu fondis Esperanton?" (Who founded Esperanto?) → **FAILED** - No Zamenhof article
   - "Kiom da reguloj havas Esperanto?" (How many rules?) → **FAILED** - No "16 rules" statement
   - "Kiu verkis la poemon La Espero?" (Who wrote La Espero?) → **FAILED** - No La Espero article

   **Root cause:** Corpus missing fundamental Wikipedia articles:
   - "Ludoviko Zamenhof" (person)
   - "Esperanto" (language overview)
   - "La Espero" (anthem)

2. **Pattern/Analogy Questions** (90% failure - 1/10 answered)
   - "Se instruisto estas iu kiu instruas, kio estas kuracisto?" (If teacher is one who teaches, what is doctor?) → **FAILED**
   - "Kio signifas la prefikso mal-?" (What does prefix mal- mean?) → **FAILED**
   - "Kio estas pli granda: domo aŭ domego?" (Which is bigger: house or mansion?) → **FAILED**

   **Root cause:** No morphology pattern corpus explaining:
   - Suffix -ist- means "profession/person who does X"
   - Prefix mal- means "opposite"
   - Suffix -eg- means "augmentative/big"

## Retriever Analysis

### Hybrid (FAISS + mmap reranking) - WINNER 🥇

**Accuracy:** 38% (19/50)
**Latency:** 59.7ms
**Strategy:** Two-stage retrieval with FAISS prefiltering + mmap slot reranking

**Strengths:**
- Best overall coverage (26% partial answers)
- Reranking improves results significantly
- Handles diverse question types well

**Weaknesses:**
- Slower than ScaNN (59ms vs 22ms)
- Still limited by corpus content

**Recommendation:** **Best choice for production** when accuracy matters most.

### ScaNN - SPEED CHAMPION 🥈⚡

**Accuracy:** 30% (15/50)
**Latency:** **22.5ms** (FASTEST)
**Strategy:** ScaNN approximate nearest neighbor

**Strengths:**
- **Fastest retriever** by far (2.7x faster than Hybrid)
- Best speed/accuracy tradeoff (score: 1.33)
- Highest partial answer rate (20%)
- Excellent for real-time applications

**Weaknesses:**
- 8pp lower accuracy than Hybrid
- Still corpus-limited

**Recommendation:** **Best for real-time applications** needing <30ms response time.

### HNSW - SOLID BASELINE 🥉

**Accuracy:** 28% (14/50)
**Latency:** 45.4ms
**Strategy:** HNSW graph-based ANN

**Strengths:**
- Solid baseline performance
- Memory efficient
- Faster than naive search

**Weaknesses:**
- No standout advantages
- Slower than ScaNN, less accurate than Hybrid

**Recommendation:** Good general-purpose choice when neither speed nor accuracy is critical.

### MultiFAISS - QUALITY SPECIALIST

**Accuracy:** 20% (10/50)
**Latency:** 34.6ms
**Strategy:** Multi-index FAISS

**Strengths:**
- **Highest quality answers** when it succeeds
- Found perfect definition others missed
- Only retriever with "good" quality answers (1)

**Weaknesses:**
- Lowest coverage (20%)
- Many failures (80% no answer)

**Recommendation:** Use when quality > quantity, or ensemble with other retrievers.

## Critical Insight: Corpus Content Matters More Than Algorithm

**Evidence:**
| Question Type | Corpus Has Articles? | Success Rate |
|--------------|---------------------|--------------|
| Grammar | ✓ Yes | **75%** |
| Factual | ✗ No | **8%** |

**Conclusion:** The retrievers are working correctly. The problem is **missing source data**, not the retrieval algorithm.

## Estimated Impact of Fixes

| Improvement | Factual | Grammar | Definitions | Patterns | Overall |
|------------|---------|---------|-------------|----------|---------|
| **Baseline (current)** | 8% | 75% | 40% | 10% | **25-38%** |
| + Wikipedia articles | 50% | 75% | 60% | 10% | **48-55%** |
| + Morphology patterns | 50% | 75% | 60% | 60% | **60-65%** |
| + Question routing | 60% | 75% | 70% | 70% | **68-73%** |
| + Entity linking | 80% | 75% | 70% | 70% | **73-78%** |

## Critical Discovery (2026-01-04)

**Wikipedia articles ARE in corpus!** Investigation revealed:
- L. L. Zamenhof: 16,332 occurrences in corpus, 15,622 in index
- Esperanto: 60,349 occurrences in corpus
- Total: 2,747 Esperanto-related Wikipedia articles indexed

**Root cause**: NOT missing data, but **query matching failure**.

Issue #219 closed (incorrect diagnosis). Real problem is retrieval logic.

## Next Steps

### Immediate (High Impact)

1. **Fix query matching for factual questions** (#223, #224, #225)
   - Diagnose why "Kiu fondis Esperanton?" doesn't match Zamenhof sentences
   - Improve question word handling (Kiu→PERSON, Kiom→QUANTITY)
   - Add entity recognition and boosting
   - Estimated impact: +10-15pp accuracy (8% → 50%+ on factual questions)

2. **Create morphology pattern corpus** (#220)
   - Explicit explanations of suffixes (-ist-, -ej-, -eg-) and prefixes (mal-)
   - Estimated impact: +5-6pp accuracy

3. **Use Hybrid retriever in production**
   - Best current performance (38%)
   - Switch from single-stage to Hybrid

### Short-term (Architecture)

4. **Implement question-type routing** (#221)
   - Route factual → entity retrieval
   - Route grammar → slot-based (current strength)
   - Route definitions → Wikipedia lookup
   - Route patterns → morphology corpus
   - Estimated impact: +8-10pp accuracy

5. **Build entity index**
   - Extract people, places, numbers
   - Enable entity-aware retrieval

### Long-term (Advanced)

6. **Entity linking** (Zamenhof → founded Esperanto)
7. **Multi-hop reasoning** for complex questions
8. **Learned question classifier** (beyond simple rules)

## Related Pages

- [[RAG-System-Overview]] - Overall RAG architecture
- [[Two-Stage-Retrieval-Architecture]] - How slot-based retrieval works
- [[Corpus-Management]] - Corpus building and quality

## References

- GitHub Issue #222 - Full evaluation report
- GitHub Issue #219 - Add Wikipedia articles
- GitHub Issue #220 - Morphology pattern corpus
- GitHub Issue #221 - Question-type routing
- Evaluation files: `/tmp/qa_eval/` on development machine
