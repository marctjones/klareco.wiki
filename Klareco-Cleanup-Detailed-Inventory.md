# Klareco Cleanup Detailed Inventory

# Klareco Cleanup Detailed Inventory

This document contains the complete inventory from the initial cleanup analysis.

## Scripts Inventory (72 Python + 33 Shell = 105 total)

### KEEP - Active Scripts (23 scripts)

**Stage 1 / Root Embeddings (8 scripts):**
- `scripts/train_roots.sh` - Stage 1 training wrapper
- `scripts/train_root_embeddings.py` - Stage 1 model training
- `scripts/validate_root_embeddings.py` - Stage 1 validation
- `scripts/query_root_similarity.py` - Stage 1 demo
- `scripts/build_vocabulary_tier2-5.py` - Vocabulary building
- `scripts/extract_roots.py` - Root extraction
- `scripts/parse_asts.py` - AST parsing
- `scripts/parse_asts.sh` - Shell wrapper

**M1 Selectional Preference (9 scripts):**
- `scripts/prepare_m1_training_data.py` - M1 data prep
- `scripts/prepare_m1_training_data_hard_negatives.py` - Hard negative generation
- `scripts/prepare_m1_training_data_selectional.py` - Selectional data
- `scripts/filter_m1_hard_negatives_only.py` - Data filtering
- `scripts/train_m1_selectional.py` - M1 model training
- `scripts/demo_m1_selectional.py` - M1 demo
- `scripts/demo_m1_practical_use_cases.py` - M1 use cases
- `scripts/analyze_m1_errors.py` - M1 error analysis
- `scripts/validate_m1_extensive.py` - M1 validation

**Utilities (6 scripts):**
- `scripts/translate_eo_inline.py` - Translation helper
- `scripts/demo_query_expansion.py` - Query expansion
- `scripts/score_semantic_coherence.py` - Semantic scoring
- `scripts/demo_semantic_retrieval.py` - Semantic retrieval
- `scripts/build_semantic_categories.py` - Semantic categorization
- `scripts/m1_*.sh` - M1 shell wrappers (3 files)

### DELETE - Legacy Scripts (52+ scripts)

**Old Embedding Approaches:**
- `scripts/train_affix_embeddings.py`
- `scripts/evaluate_affix_embeddings.py`
- `scripts/demo_affix_embeddings.py`
- `scripts/train_semantic_embeddings.py`
- `scripts/train_semantic_embeddings.sh`
- `scripts/evaluate_embeddings.py`
- `scripts/demo_embeddings.py`
- `scripts/evaluate_embeddings_revo.py`
- `scripts/evaluate_embeddings_revo.sh`
- `scripts/train_affix_transforms.py`
- `scripts/train_sentence_encoder.py`
- `scripts/train_corpus_integration.py`

**Old Topical/Pairing:**
- `scripts/extract_topical_pairs.py`
- `scripts/extract_topical_pairs_smart.py`
- `scripts/extract_topical_pairs_generate.py`
- `scripts/extract_negatives.py`
- `scripts/extract_semantic_training_data.py`

**Old Retrieval/RAG:**
- `scripts/demo_ast_retriever.py`
- `scripts/evaluate_retrieval.py`
- `scripts/evaluate_retrieval.sh`
- `scripts/demo_pipeline.py`

**Old Predicate/Kuzu:**
- `scripts/extract_predicates.py`
- `scripts/extract_predicates.sh`
- `scripts/index_predicates_kuzu.py`
- `scripts/import_predicates_kuzu.sh`

**Old Benchmarks:**
- `scripts/evaluate_qa.py`
- `scripts/evaluate_benchmark_analysis.py`
- `scripts/benchmark_*.sh` (4 files)

**Old Corpus:**
- `scripts/parse_enhanced_corpus.py`
- `scripts/parse_corpus.sh`
- `scripts/validate_corpus_wikipedia.sh`
- `scripts/clean_gutenberg.py`
- `scripts/clean_wikipedia_namespaces.py`
- `scripts/filter_wikipedia_namespaces.sh`
- `scripts/clean_revo.py`
- `scripts/clean_kuzu_documents.py`

**Old Pipeline:**
- `scripts/pipeline.sh`
- `scripts/train_full.sh`
- `scripts/clean_all.sh`
- `scripts/extract_all.sh`
- `scripts/test_all.sh`
- `scripts/validate_all.sh`

**Obsolete Utilities:**
- `scripts/util_review_unknown_roots.py`
- `scripts/util_expand_vocabulary.py`
- `scripts/util_tune_parameters.py`
- `scripts/util_regenerate_ground_truth.py`
- `scripts/extract_vocab.py`
- `scripts/extract_proper_nouns.py`
- `scripts/validate_dataset.py`
- `scripts/validate_vocabulary.py`

### REVIEW - Potentially Useful (20 scripts)

**Data Acquisition:**
- `scripts/acquire_gutenberg.py`
- `scripts/extract_gutenberg.py`
- `scripts/extract_wikipedia.py`
- `scripts/extract_revo.py`
- `scripts/extract_ekzercaro.py`
- `scripts/extract_sentences.py`

**Analysis:**
- `scripts/analyze_root_frequencies.py`
- `scripts/analyze_wikipedia_parsing.py`
- `scripts/demo_root_embeddings.py`
- `scripts/extract_fundamento_uv.py`

---

## Documentation Inventory (13 files)

### KEEP (4 files)
- `docs/TESTING_REFERENCE.md`
- `docs/MODEL_TRAINING_REFERENCE.md`
- `docs/VOCABULARY_EXPANSION_SUMMARY.md`
- `docs/M1_HARD_NEGATIVES_IMPROVEMENT.md`

### DELETE (6 files)
- `docs/CORPUS_BUILDING.md`
- `docs/CORPUS_INVENTORY.md`
- `docs/RETRIEVER_PARAMETER_TUNING.md`
- `docs/PARAMETER_TUNING_QUICKSTART.md`
- `docs/TIERED_RETRIEVAL_BENCHMARK.md`
- `docs/M1_COMPARISON_REPORT.md`

### REVIEW (3 files)
- `docs/HARD_NEGATIVE_MINING.md`
- `docs/M1_SELECTIONAL_RETRAINING.md`
- `docs/STAGE1_RETRAIN_NEEDED.md`

---

## Wiki Pages Inventory (47 pages)

### KEEP - Current (12 pages)
- `Home.md`
- `Esperanto-Parser-Design.md`
- `Fundamento-de-Esperanto.md`
- `Function-Word-Exclusion-Principle.md`
- `Decomposable-Contributions:-The-Attribution-Principle.md`
- `M1-Selectional-Preference-Bug---Complete-Investigation.md`
- `Data-Quality-Plan---Corpus-Tier-Management.md`
- `Testing-Strategy.md`
- `Authoritative-Esperanto-Texts.md`
- `Esperanto-Grammar-Reference.md`
- `Corpus-Management.md`
- `Design.md`

### DELETE - Legacy (20+ pages)

**Old Retrieval:**
- `Slot-Based-Retrieval-Architecture.md`
- `Two-Stage-Retrieval-Architecture.md`
- `RAG-System-Overview.md`
- `Retriever-Comparison-Guide.md`
- `Retriever-Evaluation-Plan*.md` (3 versions)
- `QA-Retrieval-Evaluation-Results.md`
- `AST-Aware-Retriever-Design.md`

**Old Training:**
- `Compositional-Embedding-Training-Strategy.md`
- `Embedding-Training-Strategies.md`
- `Semantic-Learning-Approaches.md`
- `AST-Native-Training.md`
- `Data-Pipeline-and-Training.md`
- `Fundamento-Centered-Training.md`

**Old Architecture:**
- `Dual-Parallel-Embeddings---Implementation-Design.md`
- `Compositional-Embeddings.md`
- `AST-Enrichment-Pipeline.md`
- `AST-as-Thoughts-Architecture.md`
- `Neuro-Symbolic-Architecture.md`
- `Why-AST-Changes-Everything.md`
- `Klareco-vs-Traditional-LLMs.md`
- `Deterministic-vs-Learned-Boundaries.md`

### REVIEW - Unclear (15 pages)

**Reference Models:**
- `Deep-Learning-Models-Reference.md`
- `LLM-Architecture-Fundamentals.md`
- `Llama-3.1-8B-Instruct-Reference.md`
- `OLMo-Reference-Architecture.md`
- `Pythia-Training-Dynamics.md`

**Conflicting Milestones:**
- `Klareco-Development-Milestones.md` (old M1/M2/M3)
- `M1-Roadmap.md` (CP1-CP7)
- `M1-Implementation-Plan.md` (old M1)

---

## Data Directories

### KEEP
- `data/raw/` - NEVER delete raw sources
- `data/training/m1_selectional_hard_only/` - Current M1 data
- `data/vocabularies/clean_roots_tier2-5.json` - Expanded vocabulary
- `models/root_embeddings/best_model.pt` - Stage 1 model
- `data/corpus/` - Enhanced corpus (4.2M sentences)
- `data/enhanced_corpus/` - Corpus with metadata

### DELETE
- `data/training/topical/` - Abandoned topical approach
- `data/training/m1_selectional/` - Superseded
- `data/training/m1_selectional_hard/` - Superseded
- `data/indexes/kuzu_index/` - Kuzu migration abandoned
- `data/gazetteers/` - Not used
- `data/semantic_relations/` - Old approach
- `data/vocabularies/core/*.json` - Corrupted per issue #478

### REVIEW
- `data/benchmarks/`
- `data/extracted/`
- `data/cleaned/`
- `data/_cache/`

---

## Issues to Close (60+ issues)

**Session Notes (all to close):**
- #473, #474, #476, #477, #478 - Recent session notes
- #428, #427, #441 - Session summaries
- #388, #387, #386, #385, #384, #383... - Historical notes
- All issues #354-#388 (session tracking)

**Obsolete Tasks:**
- CP1-CP7 checkpoint issues
- Old retrieval issues (#431-435, #399, #400)
- Old corpus issues (#397, #413)
- Pipeline validation if Epic #412 abandoned
- Old data quality issues (#419, #416, #418)

**Low Priority Research:**
- #414, #437, #436, #440, #450 - P3 research

---

## Issues to KEEP (10-15 issues)

**Active Tasks:**
- #479: Fix Stage 1 vocabulary corruption
- #475: Improve M1 selectional preference
- #470: Complete test suite
- #453: Epic - Multi-Model Architecture
- #442: Build Selectional Preference Model
- #443: Retrain Taxonomic Model
- #444: Build Discourse Coherence Model
- #468: Stage 1B - Hybrid affix transforms
- #454-457: Demo issues (M1-M4)

---

## Summary Statistics

**Estimated cleanup:**
- Scripts: 52/105 to delete (50%)
- Docs: 6/13 to delete (46%)
- Wiki: 20+/47 to archive (43%)
- Issues: 60+/100+ to close (60%)
- Data dirs: 5+ to delete

**Result: 60-70% reduction in repository noise**