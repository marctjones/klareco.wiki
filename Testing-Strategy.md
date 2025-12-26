# Testing Strategy

**Purpose**: Define the comprehensive testing approach for Klareco, covering code correctness, data quality, and model performance.

**Key Principle**: Every stage of development must have corresponding tests BEFORE implementation (TDD).

---

## Test Categories

Klareco requires **four categories** of tests:

| Category | Purpose | When Run | Failure Action |
|----------|---------|----------|----------------|
| **Code Tests** | Verify code correctness | Every commit | Block merge |
| **Data Quality Tests** | Validate training data | Before training | Block training |
| **Model Quality Tests** | Verify model thresholds | After training | Block deployment |
| **Regression Tests** | Prevent degradation | Every commit | Block merge |

---

## 1. Code Tests (Unit & Integration)

### Purpose
Verify that code behaves correctly according to specifications.

### Structure

```
tests/
├── test_parser.py           # Parser unit tests
├── test_deparser.py         # Deparser unit tests
├── test_embeddings.py       # Embedding code tests
├── test_ast_to_graph.py     # Graph conversion tests
├── test_pipeline.py         # Integration tests
└── conftest.py              # Shared fixtures
```

### Coverage Targets

| Module | Target | Current |
|--------|--------|---------|
| `klareco/parser.py` | 90%+ | 61% |
| `klareco/deparser.py` | 90%+ | ? |
| `klareco/embeddings/` | 90%+ | ? |
| `klareco/rag/` | 80%+ | ? |

### TDD Workflow

```
1. Write failing test
2. Run test (should fail)
3. Implement code
4. Run test (should pass)
5. Check coverage increased
```

### Example

```python
class TestParserPrepositions:
    def test_por_recognized(self):
        """Issue #89: 'por' should be recognized."""
        ast = parse_word("por")
        assert ast["vortspeco"] == "prepozicio"
```

### Commands

```bash
# Run all code tests
python -m pytest tests/ -v

# Run with coverage
python -m pytest tests/ --cov=klareco --cov-report=html

# Run specific module
python -m pytest tests/test_parser.py -v
```

---

## 2. Data Quality Tests

### Purpose
Validate training data meets quality standards BEFORE training begins.

### Structure

```
tests/
├── test_corpus_quality.py      # Corpus validation
├── test_training_pairs.py      # Training pair validation
├── test_vocabulary.py          # Vocabulary coverage
└── test_fundamento.py          # Fundamento data validation
```

### Test Categories

#### Corpus Quality

```python
class TestCorpusQuality:
    def test_parse_success_rate(self):
        """Corpus must have >90% parse success."""
        corpus = load_corpus()
        rates = [s["parse_statistics"]["success_rate"] for s in corpus]
        assert np.mean(rates) > 0.90

    def test_no_duplicates(self):
        """No duplicate sentences allowed."""
        texts = [s["text"] for s in load_corpus()]
        assert len(texts) == len(set(texts))

    def test_source_distribution(self):
        """Sources should be reasonably balanced."""
        sources = Counter(s["source"] for s in load_corpus())
        # No single source > 50%
        total = sum(sources.values())
        for source, count in sources.items():
            assert count / total < 0.5
```

#### Training Pair Quality

```python
class TestTrainingPairs:
    def test_no_function_words(self):
        """Function words must be excluded."""
        pairs = load_training_pairs()
        for pair in pairs:
            for root in pair["roots"]:
                assert root not in FUNCTION_WORDS

    def test_similarity_distribution(self):
        """Similarities should span full range."""
        sims = [p["similarity"] for p in load_training_pairs()]
        assert min(sims) < 0.2  # Has negatives
        assert max(sims) > 0.8  # Has positives

    def test_balanced_pairs(self):
        """Positive/negative pairs balanced."""
        pairs = load_training_pairs()
        pos = sum(1 for p in pairs if p["similarity"] > 0.5)
        neg = len(pairs) - pos
        ratio = pos / neg
        assert 0.5 < ratio < 2.0
```

#### Vocabulary Coverage

```python
class TestVocabulary:
    def test_fundamento_coverage(self):
        """Must cover 95%+ of Fundamento roots."""
        corpus_roots = extract_roots_from_corpus()
        fundamento_roots = load_fundamento_roots()
        coverage = len(corpus_roots & fundamento_roots) / len(fundamento_roots)
        assert coverage > 0.95

    def test_affix_coverage(self):
        """Must cover all standard affixes."""
        corpus_affixes = extract_affixes_from_corpus()
        for affix in KNOWN_PREFIXES | KNOWN_SUFFIXES:
            assert affix in corpus_affixes
```

### When to Run

- **Before corpus reparse** (#86)
- **Before any training stage**
- **After data pipeline changes**

---

## 3. Model Quality Tests

### Purpose
Verify trained models meet performance thresholds.

### Structure

```
tests/
├── test_stage1_semantic.py     # Stage 1 model tests
├── test_stage2_grammatical.py  # Stage 2 model tests
├── test_stage3_discourse.py    # Stage 3 model tests
└── test_retrieval_quality.py   # End-to-end retrieval
```

### Stage 1: Semantic Model Tests

```python
class TestSemanticModel:
    """Tests for Stage 1 Semantic Model (~333K params)."""

    @pytest.fixture
    def model(self):
        return load_semantic_model()

    def test_root_similarity_accuracy(self, model):
        """Root similarity must be >85% accurate."""
        test_cases = [
            ("patr", "matr", "high"),      # family
            ("hund", "kat", "high"),        # animals
            ("patr", "tabl", "low"),        # unrelated
            ("bon", "malbon", "negative"),  # antonyms
        ]
        accuracy = evaluate_similarity(model, test_cases)
        assert accuracy > 0.85

    def test_no_embedding_collapse(self, model):
        """Embeddings must not collapse."""
        roots = ["hund", "kat", "tabl", "libr", "patr"]
        embeddings = [model.embed_root(r) for r in roots]

        # Check diversity
        pairwise_sims = compute_pairwise_similarity(embeddings)
        mean_sim = np.mean(pairwise_sims)
        assert mean_sim < 0.5, f"Collapse: mean similarity = {mean_sim}"

        # Check norms
        norms = [np.linalg.norm(e) for e in embeddings]
        assert 0.05 < np.mean(norms) < 0.20

    def test_cluster_separation(self, model):
        """Semantic clusters must be separated."""
        clusters = {
            "family": ["patr", "matr", "fil", "frat"],
            "animals": ["hund", "kat", "bird", "fiŝ"],
            "places": ["dom", "urb", "land", "lok"],
        }
        separation = compute_cluster_separation(model, clusters)
        assert separation > 0.03

    def test_affix_transformation(self, model):
        """Affixes must transform consistently."""
        # mal- should be consistent
        mal_diffs = []
        for root in ["bon", "grand", "bel"]:
            diff = model.embed_root(f"mal{root}") - model.embed_root(root)
            mal_diffs.append(diff / np.linalg.norm(diff))

        # All mal- diffs should point similar direction
        pairwise_cos = compute_pairwise_cosine(mal_diffs)
        assert np.mean(pairwise_cos) > 0.7
```

### Stage 2: Grammatical Model Tests

```python
class TestGrammaticalModel:
    """Tests for Stage 2 Grammatical Model (~52K params)."""

    @pytest.fixture
    def model(self):
        return load_grammatical_model()

    def test_negation_effect(self, model):
        """Negation must reduce/reverse similarity."""
        pairs = [
            ("Mi amas vin", "Mi ne amas vin", "<", 0.3),
            ("Li venas", "Li ne venas", "<", 0.3),
        ]
        for pos, neg, op, threshold in pairs:
            sim = model.sentence_similarity(pos, neg)
            if op == "<":
                assert sim < threshold, f"{pos} ~ {neg} = {sim}"

    def test_tense_ordering(self, model):
        """Tense should preserve temporal ordering."""
        base = "Li laboras"
        past = "Li laboris"
        future = "Li laboros"

        # Past-present closer than past-future
        past_pres = model.sentence_similarity(past, base)
        past_fut = model.sentence_similarity(past, future)
        assert past_pres > past_fut

    def test_mood_discrimination(self, model):
        """Indicative vs conditional must differ."""
        indicative = "Li venas"
        conditional = "Li venus"
        sim = model.sentence_similarity(indicative, conditional)
        assert sim < 0.5, f"Mood not discriminated: {sim}"

    def test_sentence_type_effect(self, model):
        """Question vs statement must differ."""
        statement = "Li venas"
        question = "Ĉu li venas?"
        sim = model.sentence_similarity(statement, question)
        assert sim < 0.7  # Related but different

    def test_comparison_semantics(self, model):
        """Comparison structures must work."""
        # "A bigger than B" similar to "B smaller than A"
        s1 = "La hundo estas pli granda ol la kato"
        s2 = "La kato estas pli malgranda ol la hundo"
        sim = model.sentence_similarity(s1, s2)
        assert sim > 0.8
```

### Stage 3: Discourse Model Tests

```python
class TestDiscourseModel:
    """Tests for Stage 3 Discourse Model (~100K params)."""

    def test_coreference_coherence(self, model):
        """Coreference chains must be coherent."""
        # Same entity should have high similarity
        s1 = "Zamenhof kreis Esperanton."
        s2 = "Li naskiĝis en 1859."  # li = Zamenhof
        sim = model.sentence_similarity_with_context(s1, s2)
        assert sim > 0.6

    def test_discourse_connective_effect(self, model):
        """Discourse connectives must affect meaning."""
        # Contrast should reduce similarity
        s1 = "Li estas riĉa."
        s2_contrast = "Tamen li estas malfeliĉa."
        s2_addition = "Kaj li estas feliĉa."

        sim_contrast = model.sentence_similarity(s1, s2_contrast)
        sim_addition = model.sentence_similarity(s1, s2_addition)
        assert sim_addition > sim_contrast
```

### Retrieval Quality Tests

```python
class TestRetrievalQuality:
    """End-to-end retrieval quality tests."""

    def test_mrr_at_10(self, retriever):
        """MRR@10 must be >0.6."""
        test_queries = load_test_queries()
        mrr = compute_mrr(retriever, test_queries, k=10)
        assert mrr > 0.6

    def test_precision_at_5(self, retriever):
        """Precision@5 must be >0.7."""
        test_queries = load_test_queries()
        precision = compute_precision(retriever, test_queries, k=5)
        assert precision > 0.7
```

---

## 4. Regression Tests

### Purpose
Prevent degradation of existing functionality.

### Structure

```python
# tests/test_regression.py

class TestParserRegression:
    """Ensure parser doesn't regress on known-good cases."""

    KNOWN_GOOD_PARSES = [
        ("La hundo vidas la katon", {
            "subjekto": "hundo",
            "objekto": "kato",
            "verbo": "vid"
        }),
        ("Mi amas vin", {
            "subjekto": "mi",
            "objekto": "vi",
            "verbo": "am"
        }),
    ]

    @pytest.mark.parametrize("text,expected", KNOWN_GOOD_PARSES)
    def test_known_good_parse(self, text, expected):
        ast = parse(text)
        assert ast["subjekto"]["kerno"]["radiko"] == expected["subjekto"]
        assert ast["objekto"]["kerno"]["radiko"] == expected["objekto"]
        assert ast["verbo"]["radiko"] == expected["verbo"]


class TestModelRegression:
    """Ensure model metrics don't degrade."""

    def test_metrics_not_degraded(self):
        """Current metrics must be within 5% of baseline."""
        baseline = load_baseline_metrics()  # Stored from last release
        current = evaluate_current_model()

        for metric, baseline_val in baseline.items():
            current_val = current[metric]
            min_allowed = baseline_val * 0.95
            assert current_val >= min_allowed, \
                f"{metric} degraded: {baseline_val:.3f} → {current_val:.3f}"
```

### Baseline Storage

```
data/
└── baselines/
    ├── parser_baselines.json      # Known-good parse cases
    ├── model_metrics_v1.json      # Stage 1 metrics
    ├── model_metrics_v2.json      # Stage 2 metrics
    └── retrieval_baselines.json   # Retrieval metrics
```

---

## Test Mapping by Stage

### Stage 0: Parser Completion

| Issue | Test File | Test Class |
|-------|-----------|------------|
| #89 por preposition | `test_parser.py` | `TestParserPrepositions` |
| #90 adverb roots | `test_parser.py` | `TestParserAdverbs` |
| #91 mood/tense | `test_parser.py` | `TestParserMoodVsTense` |
| #87 sentence type | `test_parser.py` | `TestParserSentenceType` |
| #76 correlatives | `test_parser.py` | `TestParserCorrelativeDecomposition` |
| #80 compounds | `test_parser.py` | `TestParserCompounds` |
| #84 participles | `test_parser.py` | `TestParserParticiples` |
| #85 artifacts | `test_parser.py` | `TestParserArtifacts` |
| #88 elision | `test_parser.py` | `TestParserElision` |
| #86 reparse | `test_corpus_quality.py` | `TestCorpusQuality` |

### Stage 1: Semantic Model

| Component | Test File | Test Class |
|-----------|-----------|------------|
| Root embeddings | `test_stage1_semantic.py` | `TestRootEmbeddings` |
| Affix embeddings | `test_stage1_semantic.py` | `TestAffixEmbeddings` |
| Sentence encoding | `test_stage1_semantic.py` | `TestSentenceEncoding` |
| Collapse prevention | `test_stage1_semantic.py` | `TestNoCollapse` |

### Stage 2: Grammatical Model

| Feature | Test File | Test Class |
|---------|-----------|------------|
| Negation (#78) | `test_stage2_grammatical.py` | `TestNegation` |
| Tense (#102) | `test_stage2_grammatical.py` | `TestTense` |
| Mood (#103) | `test_stage2_grammatical.py` | `TestMood` |
| Sentence type (#104) | `test_stage2_grammatical.py` | `TestSentenceType` |
| Direction (#105) | `test_stage2_grammatical.py` | `TestDirection` |
| Comparison (#108) | `test_stage2_grammatical.py` | `TestComparison` |
| Aspect (#109) | `test_stage2_grammatical.py` | `TestAspect` |
| Focus particles (#110) | `test_stage2_grammatical.py` | `TestFocusParticles` |
| Evidentiality (#111) | `test_stage2_grammatical.py` | `TestEvidentiality` |
| Possessive (#112) | `test_stage2_grammatical.py` | `TestPossessive` |

### Stage 3: Discourse Model

| Component | Test File | Test Class |
|-----------|-----------|------------|
| Coreference | `test_stage3_discourse.py` | `TestCoreference` |
| Discourse relations | `test_stage3_discourse.py` | `TestDiscourseRelations` |
| Context integration | `test_stage3_discourse.py` | `TestContextIntegration` |

---

## CI/CD Integration

### GitHub Actions Workflow

```yaml
# .github/workflows/tests.yml
name: Tests

on: [push, pull_request]

jobs:
  code-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: pip install -r requirements.txt
      - name: Run code tests
        run: |
          python -m pytest tests/test_parser.py tests/test_deparser.py \
            --cov=klareco --cov-report=xml -v
      - name: Check coverage
        run: |
          coverage report --fail-under=80

  data-tests:
    runs-on: ubuntu-latest
    needs: code-tests
    steps:
      - name: Run data quality tests
        run: python -m pytest tests/test_corpus_quality.py -v

  model-tests:
    runs-on: ubuntu-latest
    needs: data-tests
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Run model quality tests
        run: python -m pytest tests/test_model_quality.py -v
```

### Pre-commit Hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: local
    hooks:
      - id: pytest-check
        name: pytest-check
        entry: python -m pytest tests/test_parser.py -x -q
        language: system
        pass_filenames: false
        always_run: true
```

---

## Success Metrics

| Metric | Current | Target |
|--------|---------|--------|
| Parser coverage | 61% | 90%+ |
| Overall code coverage | ? | 80%+ |
| Data quality tests | 0 | 15+ |
| Model quality tests | 0 | 25+ |
| Regression tests | 0 | 10+ |
| CI pipeline | ❌ | ✅ |

---

## Related Issues

### Test Infrastructure
- #113 - Code test coverage
- #114 - Complete testing infrastructure
- #72 - Evaluation suite

### Stage-Specific Test Issues
- #115 - **Stage 0: Parser Tests** (TDD for parser issues)
- #116 - **Stage 0: Data Quality Tests** (corpus validation)
- #117 - **Stage 1: Semantic Model Tests** (root/affix embeddings)
- #118 - **Stage 2: Grammatical Model Tests** (transforms)
- #119 - **Stage 3: Discourse Model Tests** (coreference)

---

## Related Documentation

- [[TRAINING_PLAN_V3.md]] - Training pipeline
- [[AST-Enrichment-Pipeline]] - Model architecture
- CLAUDE.md - Testing commands

---

*Created: December 2024*
