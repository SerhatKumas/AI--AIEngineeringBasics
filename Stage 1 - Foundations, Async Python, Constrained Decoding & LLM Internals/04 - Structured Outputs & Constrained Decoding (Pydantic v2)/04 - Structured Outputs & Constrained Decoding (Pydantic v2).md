# Element 1.4 — Structured Outputs & Constrained Decoding (`Pydantic v2`)

> **Core Question:** *Why does "please reply only in JSON" still break in production—and how do Structured Outputs guarantee valid JSON at the inference layer?*

---

## 1. Never Regex-Parse LLM Prose
Asking a model *"Respond only with valid JSON, no markdown fences"* fails eventually (` ```json `, trailing commas, missing required keys, wrong types). In production software, an LLM response must obey a strict **data contract** just like any REST or gRPC service.

---

## 2. Under the Hood: Constrained Decoding (FSMs)
Modern **Structured Outputs** (OpenAI `response_format`, Gemini `response_schema`, vLLM Outlines) are **NOT** just clever prompting:
1. Your **Pydantic** model compiles into a **JSON Schema** → converted into a **Finite State Machine (FSM) / Context-Free Grammar**.
2. At every single decode step, the inference engine checks which tokens are syntactically legal next (e.g., after `{"age": `, only digits are valid!).
3. Every illegal token's probability logit is masked to $-\infty$ (`prob = 0.0`).

Result: **100% syntactically valid JSON matching your schema** (though the *values* inside—semantic accuracy—still depend on prompt/context quality!).

---

## 3. Multimodal Structured Extraction
Frontier models accept **text + images + PDFs** directly into the same schema pipeline:
```python
from typing import Literal
from pydantic import BaseModel, Field

class LineItem(BaseModel):
    description: str
    quantity: int = Field(ge=1)
    unit_price: float

class Invoice(BaseModel):
    vendor: str
    currency: Literal["USD", "EUR", "GBP"]
    items: list[LineItem]
    total: float
```
Combine Pydantic field validators (`@model_validator`) to verify deterministic invariants (e.g., `sum(items) == total`) and trigger a targeted retry if math drifts!

---

## 4. Watch, Read & Do
- **Watch:** YouTube — *"Python FastAPI Tutorial: Pydantic Schemas - Request and Response Validation"* (<15 min).
- **Read:** [Pydantic v2 Docs](https://docs.pydantic.dev/) & OpenAI / Google Gemini *Structured Outputs* + *Vision* guides.
- **Do:** Extract the `Invoice` Pydantic schema above from both a messy forwarded email and a photo/screenshot of a receipt, verifying `sum(items)` in a Pydantic validator.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
