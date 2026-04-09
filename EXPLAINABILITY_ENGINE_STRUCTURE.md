# Explainability Engine - Suggested Project Structure

```text
explainability-engine/
├── src/
│   ├── __init__.py
│   ├── main.py
│   ├── core/
│   │   ├── __init__.py
│   │   ├── engine.py
│   │   └── models.py
│   ├── detectors/
│   │   ├── __init__.py
│   │   ├── pattern_detector.py
│   │   ├── fake_news_detector.py
│   │   ├── ai_content_detector.py
│   │   └── fact_checker.py
│   ├── reasoning/
│   │   ├── __init__.py
│   │   └── explanation_generator.py
│   ├── aggregation/
│   │   ├── __init__.py
│   │   └── signal_aggregator.py
│   ├── highlighting/
│   │   ├── __init__.py
│   │   └── issue_highlighter.py
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes.py
│   ├── config/
│   │   ├── __init__.py
│   │   └── settings.py
│   └── utils/
│       ├── __init__.py
│       ├── logging.py
│       └── text.py
├── tests/
│   ├── __init__.py
│   ├── test_api.py
│   ├── test_pattern_detector.py
│   ├── test_fact_checker.py
│   ├── test_aggregator.py
│   └── fixtures/
│       └── sample_inputs.json
├── data/
│   ├── fact_kb.json
│   └── source_reputation.json
├── docs/
│   ├── architecture.md
│   ├── scoring.md
│   └── api.md
├── config/
│   ├── weights.yaml
│   └── prompts.yaml
├── frontend/                      # optional
│   ├── package.json
│   └── src/
│       ├── App.tsx
│       └── components/
│           ├── BreakdownChart.tsx
│           └── HighlightedText.tsx
├── .env.example
├── requirements.txt
└── README.md
```

---

## Directory Responsibilities

- `src/core/`: orchestration and request lifecycle
- `src/detectors/`: independent signal-generating modules
- `src/reasoning/`: LLM prompt templates and explanation synthesis
- `src/aggregation/`: weighted scoring, confidence, classification mapping
- `src/highlighting/`: sentence/token span extraction and issue tagging
- `src/api/`: FastAPI request/response contracts and routing
- `src/config/`: runtime settings and environment loading
- `tests/`: unit + integration tests covering detectors and API behavior

---

## Data Model (Minimal)

### Core entities

1. `AnalysisInput`
   - `content`, `content_type`, `source_url`, `metadata`

2. `DetectorSignal`
   - `score`, `confidence`, `flags`, `issues`, `warnings`

3. `CredibilityBreakdown`
   - `factual_accuracy`, `source_credibility`, `evidence_quality`, `tone_credibility`

4. `AnalysisOutput`
   - final `classification`, `credibility_score`, explanation payload, signals

---

## Initialization Order

1. Load `settings.py` and weights from `config/weights.yaml`
2. Bootstrap detectors (`pattern`, `fact`, `ai`, optional `fake_news`)
3. Create `ExplainabilityEngine` in `src/core/engine.py`
4. Mount FastAPI routes in `src/main.py`
5. Run API and health checks

---

## Suggested Roadmap by File

### MVP

- `src/detectors/pattern_detector.py`
- `src/detectors/fact_checker.py` (heuristic/local KB)
- `src/aggregation/signal_aggregator.py`
- `src/reasoning/explanation_generator.py`
- `src/core/engine.py`
- `src/api/routes.py`

### Later Enhancements

- Replace fake-news placeholder with trained model endpoint
- Add retrieval-augmented fact checking
- Add multilingual segmentation/highlighting
- Add caching and audit persistence
