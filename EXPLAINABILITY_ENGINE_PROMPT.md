# Explainability Engine - Build Prompt

## 1) Project Goal

Build an Explainability Engine that turns AI/content-analysis predictions into clear, human-readable justifications.  
The system should:

- Explain why content is `genuine`, `misleading`, or `fake`
- Identify problematic segments at sentence/token level
- Break down how credibility score is computed
- Combine multiple module outputs into one unified explanation

---

## 2) API Contract

### Input JSON

```json
{
  "content": "Text to analyze",
  "content_type": "article|tweet|claim|news",
  "source_url": "optional_url",
  "metadata": {
    "author": "optional",
    "date": "optional",
    "publication": "optional"
  }
}
```

### Output JSON

```json
{
  "classification": "genuine|misleading|fake",
  "credibility_score": 0,
  "explanation": {
    "summary": "Main reason in 1 sentence",
    "reasons": ["reason1", "reason2", "reason3"],
    "highlighted_issues": [
      {
        "text": "problematic text",
        "issue_type": "exaggeration|emotion|no_source|unsubstantiated_claim|temporal_inconsistency",
        "severity": "critical|high|medium|low"
      }
    ],
    "credibility_breakdown": {
      "factual_accuracy": 0,
      "source_credibility": 0,
      "evidence_quality": 0,
      "tone_credibility": 0
    }
  },
  "multi_source_signals": {
    "pattern_detector": { "score": 0, "confidence": 0.0 },
    "fake_news_detector": { "score": 0, "confidence": 0.0 },
    "ai_content_detector": { "score": 0, "confidence": 0.0 },
    "fact_checker": { "score": 0, "confidence": 0.0 }
  },
  "confidence": 0.0,
  "warnings": ["List of additional concerns"]
}
```

---

## 3) Core Components

### A. LLM Reasoning Module

- Natural language explanation generation
- Intent/context interpretation
- Audience-adaptive explanation style
- Nuanced handling of misinformation and uncertainty

### B. Rule-Based Pattern Detector

- Exaggeration terms (`100%`, `always`, `never`, `all`, `miracle`, `instant`)
- Emotional manipulation (fear, urgency, exclusivity)
- Source/citation presence and quality checks
- Medical/scientific claim alerting
- Temporal inconsistency cues

### C. Fact Checker

- Claim extraction and decomposition
- Cross-reference against known facts/knowledge sources
- Evidence requirement checks
- Source credibility heuristics

### D. AI Content Detector

- Stylometric and linguistic regularity signals
- Repetition/perplexity-like heuristics
- Statistical anomaly indicators

### E. Aggregation and Scoring Engine

- Merge module signals into one verdict
- Weighted credibility score computation
- Conflict resolution between modules
- Confidence estimation and uncertainty warnings

### F. Highlighting and Segmentation

- Sentence splitting and issue mapping
- Span-level annotations
- Severity ranking (`critical`, `high`, `medium`, `low`)

---

## 4) High-Level Architecture

```text
User Input
    ↓
[Input Validator & Preprocessor]
    ↓
    ├─→ [Rule-Based Pattern Detector] ─→ Pattern Signals
    ├─→ [Fake News Classifier] ─→ Classification Signal
    ├─→ [AI Content Detector] ─→ AI Detection Signal
    ├─→ [Fact Checker] ─→ Factual Signal
    └─→ [LLM Reasoning Engine] ─→ Explanation Text
    ↓
[Aggregation Layer]
    ↓
[Scoring & Explanation Generator]
    ↓
[Highlight Mapper]
    ↓
Final Output JSON
    ↓
[API Response / UI Renderer]
```

---

## 5) Scoring Model

### Weighted Formula

```text
Final Score = (F * factual_accuracy + S * source_credibility + E * evidence_quality + T * tone_credibility) / (F + S + E + T)
```

Default weights (configurable):

- `F=0.35`
- `S=0.25`
- `E=0.25`
- `T=0.15`

Each component is normalized to `0-100`. Final score is clamped to `0-100`.

### Classification Thresholds

- `80-100` → `genuine`
- `40-79` → `misleading`
- `0-39` → `fake`

---

## 6) Feature Requirements

### Feature 1: Reason Generation

Input:

```text
This miracle drink cures all diseases instantly!
```

Expected reasons:

1. Exaggerated claim language (`all`, `instantly`, `miracle`)
2. No evidence/citation for medical assertion
3. Persuasive/emotional framing over factual detail

### Feature 2: Misleading Content Detection

- Red-flag phrase matching
- Tone credibility analysis
- Source and citation validation
- Claim specificity checks (vague vs verifiable)

### Feature 3: Sentence-Level Highlighting

```json
{
  "sentence": "This miracle drink cures all diseases instantly!",
  "issues": [
    {
      "text": "miracle drink",
      "span": [5, 17],
      "type": "exaggeration",
      "severity": "high"
    },
    {
      "text": "cures all diseases instantly",
      "span": [18, 45],
      "type": "unsubstantiated_claim",
      "severity": "critical"
    }
  ]
}
```

### Feature 4: Credibility Breakdown

Score buckets:

- Factual Accuracy (`0-30` relative contribution)
- Source Credibility (`0-25`)
- Evidence Quality (`0-25`)
- Tone & Language (`0-20`)

### Feature 5: Multi-Source Reasoning

- Integrate 3+ detector outputs
- Resolve contradictory signals
- Emit per-signal confidence
- Produce a coherent, non-contradictory final explanation

---

## 7) Recommended Tech Stack

### Backend

- Python `3.10+`
- FastAPI + Pydantic
- AsyncIO for parallel detector execution
- Regex + rule engine for deterministic checks
- Optional NLP: spaCy/transformers
- LLM providers: OpenAI/Anthropic or local models

### Data and Infra

- PostgreSQL for persistent records/audit events
- Redis for caching duplicate analyses
- Optional vector DB (Pinecone/Weaviate) for fact retrieval

### Frontend (Optional)

- React/Vue
- Text highlighting UI for issue spans
- Chart.js/D3 for credibility breakdown visualization

---

## 8) Non-Functional Requirements

- Average response time target: `< 2s` for cached/simple requests
- Full traceability: log model/rule versions
- Robust rate limiting and retries
- Privacy-safe storage defaults (avoid storing raw content unless required)
- Bias and language coverage testing

---

## 9) Testing and Validation

Minimum test groups:

1. Genuine content should score `>= 80`
2. Misleading content should score `40-79`
3. Fake content should score `< 40`
4. AI-generated text detection behavior
5. Edge cases: satire, humor, opinion, ambiguous claims

Metrics:

- Precision / Recall / F1
- User agreement with explanations
- Explanation clarity ratings

---

## 10) Delivery Phases

### Phase 1 (MVP, 2-3 weeks)

- Rule-based detector
- Basic fact-check heuristics
- LLM explanation generator
- API endpoint + scoring

### Phase 2 (Enhancement, 2-3 weeks)

- External fact-check integrations
- Better AI-content signal extraction
- Improved aggregation/conflict logic

### Phase 3 (Scaling, 2-3 weeks)

- Multilingual support
- UI implementation
- Caching and throughput optimization

### Phase 4 (Production, 1-2 weeks)

- Monitoring and audit tooling
- Security hardening
- Load/performance tuning

---

## 11) Definition of Done

- Explanation accuracy `> 85%` (task benchmark)
- User trust score `> 80/100` (product KPI)
- Clear explanations with minimal jargon
- Transparent confidence and warning fields
- Deterministic, reproducible score calculation
