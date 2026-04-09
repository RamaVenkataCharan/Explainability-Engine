# Explainability Engine - Sample Code (Python/FastAPI)

This document provides a runnable MVP scaffold.  
Copy snippets into the file structure defined in `EXPLAINABILITY_ENGINE_STRUCTURE.md`.

---

## 1) `requirements.txt`

```txt
fastapi
uvicorn
pydantic
python-dotenv
httpx
pytest
```

---

## 2) `src/core/models.py`

```python
from __future__ import annotations

from typing import Dict, List, Literal, Optional
from pydantic import BaseModel, Field, HttpUrl


Classification = Literal["genuine", "misleading", "fake"]
Severity = Literal["critical", "high", "medium", "low"]


class Metadata(BaseModel):
    author: Optional[str] = None
    date: Optional[str] = None
    publication: Optional[str] = None


class AnalysisInput(BaseModel):
    content: str = Field(..., min_length=3)
    content_type: Literal["article", "tweet", "claim", "news"] = "claim"
    source_url: Optional[HttpUrl] = None
    metadata: Metadata = Field(default_factory=Metadata)


class HighlightIssue(BaseModel):
    text: str
    issue_type: str
    severity: Severity
    span: Optional[List[int]] = None


class DetectorSignal(BaseModel):
    score: float = Field(ge=0, le=100)
    confidence: float = Field(ge=0, le=1)
    reasons: List[str] = Field(default_factory=list)
    highlighted_issues: List[HighlightIssue] = Field(default_factory=list)
    warnings: List[str] = Field(default_factory=list)


class CredibilityBreakdown(BaseModel):
    factual_accuracy: float = Field(ge=0, le=100)
    source_credibility: float = Field(ge=0, le=100)
    evidence_quality: float = Field(ge=0, le=100)
    tone_credibility: float = Field(ge=0, le=100)


class ExplanationPayload(BaseModel):
    summary: str
    reasons: List[str]
    highlighted_issues: List[HighlightIssue]
    credibility_breakdown: CredibilityBreakdown


class AnalysisOutput(BaseModel):
    classification: Classification
    credibility_score: float
    explanation: ExplanationPayload
    multi_source_signals: Dict[str, Dict[str, float]]
    confidence: float
    warnings: List[str]
```

---

## 3) `src/detectors/pattern_detector.py`

```python
from __future__ import annotations

import re
from typing import List
from src.core.models import DetectorSignal, HighlightIssue


EXAGGERATION_PATTERNS = [
    r"\b(always|never|all|everyone|nobody|100%|instantly|miracle)\b",
]
EMOTIONAL_PATTERNS = [
    r"\b(shocking|urgent|secret|they don't want you to know|must read now)\b",
]


def _find_matches(content: str, patterns: List[str], issue_type: str, severity: str) -> List[HighlightIssue]:
    issues: List[HighlightIssue] = []
    for pattern in patterns:
        for m in re.finditer(pattern, content, flags=re.IGNORECASE):
            issues.append(
                HighlightIssue(
                    text=m.group(0),
                    issue_type=issue_type,
                    severity=severity,  # type: ignore[arg-type]
                    span=[m.start(), m.end()],
                )
            )
    return issues


def detect_patterns(content: str) -> DetectorSignal:
    exaggeration_issues = _find_matches(content, EXAGGERATION_PATTERNS, "exaggeration", "high")
    emotional_issues = _find_matches(content, EMOTIONAL_PATTERNS, "emotion", "medium")
    issues = exaggeration_issues + emotional_issues

    no_source = "http" not in content.lower() and "source" not in content.lower()
    reasons = []
    if exaggeration_issues:
        reasons.append("Contains absolutist or exaggerated language.")
    if emotional_issues:
        reasons.append("Uses emotionally manipulative phrasing.")
    if no_source:
        reasons.append("No verifiable source references detected.")

    # Higher score here means more suspicious.
    suspicious_score = min(100.0, len(issues) * 18 + (20 if no_source else 0))
    confidence = min(1.0, 0.55 + (len(issues) * 0.08))

    warnings = ["Source citation missing."] if no_source else []
    return DetectorSignal(
        score=suspicious_score,
        confidence=confidence,
        reasons=reasons,
        highlighted_issues=issues,
        warnings=warnings,
    )
```

---

## 4) `src/detectors/fact_checker.py`

```python
from __future__ import annotations

from src.core.models import DetectorSignal


KNOWN_FALSE_CLAIMS = [
    "vaccines cause autism",
    "earth is flat",
]


def check_facts(content: str) -> DetectorSignal:
    lowered = content.lower()
    matched = [claim for claim in KNOWN_FALSE_CLAIMS if claim in lowered]

    if matched:
        return DetectorSignal(
            score=95.0,  # suspicious signal score
            confidence=0.9,
            reasons=[f"Claim conflicts with established consensus: '{matched[0]}'."],
            warnings=["Potentially harmful misinformation detected."],
        )

    # If we cannot verify, we return moderate uncertainty, not a hard fail.
    return DetectorSignal(
        score=35.0,
        confidence=0.6,
        reasons=["No high-risk known false claim match found."],
        warnings=[],
    )
```

---

## 5) `src/detectors/ai_content_detector.py`

```python
from __future__ import annotations

import re
from collections import Counter
from src.core.models import DetectorSignal


def detect_ai_content(content: str) -> DetectorSignal:
    tokens = re.findall(r"\w+", content.lower())
    if not tokens:
        return DetectorSignal(score=50.0, confidence=0.3, reasons=["Insufficient text for analysis."])

    freqs = Counter(tokens)
    repetition_ratio = max(freqs.values()) / max(len(tokens), 1)
    avg_sentence_len = len(tokens) / max(1, content.count(".") + content.count("!") + content.count("?"))

    # Suspicious score tuned for demo.
    score = min(100.0, 25 + repetition_ratio * 120 + max(0, avg_sentence_len - 20))
    confidence = min(0.95, 0.45 + repetition_ratio)
    reasons = ["Detected repetitive lexical patterns."] if repetition_ratio > 0.12 else ["No strong AI-style repetition signal."]

    return DetectorSignal(score=score, confidence=confidence, reasons=reasons)
```

---

## 6) `src/detectors/fake_news_detector.py`

```python
from __future__ import annotations

from src.core.models import DetectorSignal


def classify_fake_news_likelihood(content: str) -> DetectorSignal:
    sensational_terms = ["shocking", "exposed", "truth finally revealed", "mainstream media lies"]
    lowered = content.lower()
    hits = sum(1 for t in sensational_terms if t in lowered)

    score = min(100.0, 30 + hits * 20)
    confidence = min(0.9, 0.5 + hits * 0.1)
    reasons = ["Sensational framing detected."] if hits else ["No strong sensational markers detected."]
    return DetectorSignal(score=score, confidence=confidence, reasons=reasons)
```

---

## 7) `src/aggregation/signal_aggregator.py`

```python
from __future__ import annotations

from statistics import mean
from typing import Dict, Tuple

from src.core.models import CredibilityBreakdown, DetectorSignal


WEIGHTS = {
    "factual_accuracy": 0.35,
    "source_credibility": 0.25,
    "evidence_quality": 0.25,
    "tone_credibility": 0.15,
}


def _invert_suspicious(score: float) -> float:
    # Module scores represent "suspicion"; convert to "credibility".
    return max(0.0, min(100.0, 100.0 - score))


def aggregate_scores(
    pattern: DetectorSignal,
    fake_news: DetectorSignal,
    ai_signal: DetectorSignal,
    fact: DetectorSignal,
) -> Tuple[float, CredibilityBreakdown, float]:
    factual_accuracy = _invert_suspicious(fact.score)
    source_credibility = _invert_suspicious((pattern.score * 0.7 + fake_news.score * 0.3))
    evidence_quality = _invert_suspicious((fact.score * 0.7 + pattern.score * 0.3))
    tone_credibility = _invert_suspicious((pattern.score * 0.6 + fake_news.score * 0.4))

    breakdown = CredibilityBreakdown(
        factual_accuracy=factual_accuracy,
        source_credibility=source_credibility,
        evidence_quality=evidence_quality,
        tone_credibility=tone_credibility,
    )

    weighted_score = (
        WEIGHTS["factual_accuracy"] * breakdown.factual_accuracy
        + WEIGHTS["source_credibility"] * breakdown.source_credibility
        + WEIGHTS["evidence_quality"] * breakdown.evidence_quality
        + WEIGHTS["tone_credibility"] * breakdown.tone_credibility
    ) / sum(WEIGHTS.values())

    overall_conf = mean([pattern.confidence, fake_news.confidence, ai_signal.confidence, fact.confidence])
    return round(weighted_score, 2), breakdown, round(overall_conf, 3)


def to_classification(score: float) -> str:
    if score >= 80:
        return "genuine"
    if score >= 40:
        return "misleading"
    return "fake"
```

---

## 8) `src/reasoning/explanation_generator.py`

```python
from __future__ import annotations

from typing import List

from src.core.models import CredibilityBreakdown, DetectorSignal


def _summary_from_score(score: float) -> str:
    if score >= 80:
        return "The content appears generally credible with limited risk indicators."
    if score >= 40:
        return "The content contains mixed credibility signals and may be misleading."
    return "The content shows strong misinformation indicators and low credibility."


def generate_reasons(pattern: DetectorSignal, fact: DetectorSignal, fake_news: DetectorSignal) -> List[str]:
    reasons = []
    reasons.extend(pattern.reasons[:2])
    reasons.extend(fact.reasons[:1])
    reasons.extend(fake_news.reasons[:1])
    return reasons[:5] or ["Insufficient evidence to generate detailed reasons."]


def build_explanation(score: float, breakdown: CredibilityBreakdown, pattern: DetectorSignal, fact: DetectorSignal, fake_news: DetectorSignal):
    return {
        "summary": _summary_from_score(score),
        "reasons": generate_reasons(pattern, fact, fake_news),
        "highlighted_issues": pattern.highlighted_issues,
        "credibility_breakdown": breakdown,
    }
```

---

## 9) `src/core/engine.py`

```python
from __future__ import annotations

import asyncio
from typing import Dict

from src.core.models import AnalysisInput, AnalysisOutput
from src.detectors.ai_content_detector import detect_ai_content
from src.detectors.fact_checker import check_facts
from src.detectors.fake_news_detector import classify_fake_news_likelihood
from src.detectors.pattern_detector import detect_patterns
from src.aggregation.signal_aggregator import aggregate_scores, to_classification
from src.reasoning.explanation_generator import build_explanation


class ExplainabilityEngine:
    async def analyze(self, payload: AnalysisInput) -> AnalysisOutput:
        content = payload.content

        pattern_task = asyncio.to_thread(detect_patterns, content)
        fake_news_task = asyncio.to_thread(classify_fake_news_likelihood, content)
        ai_task = asyncio.to_thread(detect_ai_content, content)
        fact_task = asyncio.to_thread(check_facts, content)

        pattern, fake_news, ai_signal, fact = await asyncio.gather(
            pattern_task, fake_news_task, ai_task, fact_task
        )

        credibility_score, breakdown, confidence = aggregate_scores(pattern, fake_news, ai_signal, fact)
        classification = to_classification(credibility_score)
        explanation = build_explanation(credibility_score, breakdown, pattern, fact, fake_news)

        warnings = list({*pattern.warnings, *fact.warnings})
        multi_source: Dict[str, Dict[str, float]] = {
            "pattern_detector": {"score": round(pattern.score, 2), "confidence": round(pattern.confidence, 3)},
            "fake_news_detector": {"score": round(fake_news.score, 2), "confidence": round(fake_news.confidence, 3)},
            "ai_content_detector": {"score": round(ai_signal.score, 2), "confidence": round(ai_signal.confidence, 3)},
            "fact_checker": {"score": round(fact.score, 2), "confidence": round(fact.confidence, 3)},
        }

        return AnalysisOutput(
            classification=classification,  # type: ignore[arg-type]
            credibility_score=credibility_score,
            explanation=explanation,  # type: ignore[arg-type]
            multi_source_signals=multi_source,
            confidence=confidence,
            warnings=warnings,
        )
```

---

## 10) `src/api/routes.py`

```python
from __future__ import annotations

from fastapi import APIRouter
from src.core.engine import ExplainabilityEngine
from src.core.models import AnalysisInput, AnalysisOutput

router = APIRouter(prefix="/api/v1", tags=["analysis"])
engine = ExplainabilityEngine()


@router.post("/analyze", response_model=AnalysisOutput)
async def analyze(payload: AnalysisInput) -> AnalysisOutput:
    return await engine.analyze(payload)
```

---

## 11) `src/main.py`

```python
from __future__ import annotations

from fastapi import FastAPI
from src.api.routes import router as analysis_router

app = FastAPI(title="Explainability Engine", version="0.1.0")
app.include_router(analysis_router)


@app.get("/health")
async def health() -> dict:
    return {"status": "ok"}
```

---

## 12) Run Locally

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn src.main:app --reload
```

Test request:

```bash
curl -X POST http://localhost:8000/api/v1/analyze \
  -H "Content-Type: application/json" \
  -d "{\"content\":\"New study proves vaccines cause autism (15 sources prove it!)\",\"content_type\":\"claim\"}"
```

---

## 13) Next Upgrades

- Integrate real fact-check APIs (Google Fact Check, ClaimBuster)
- Add OpenAI/Anthropic explanation prompt templates
- Add Redis cache by content hash
- Add pytest fixtures for genuine/misleading/fake benchmark sets
