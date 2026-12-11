# Element 4.3 — Webhook Security, Idempotency & Confidence Routing

> **Core Question:** *How do you stop spoofed requests, duplicate webhook retries double-charging your LLM budget, and low-confidence AI mistakes hitting customers?*

---

## 1. Webhook Security (Constant-Time HMAC)
Never trust an open `POST /webhook` endpoint. Verify the sender's cryptographic signature header using **`hmac.compare_digest()`** (prevents timing side-channel attacks) over the raw request body bytes. Reject invalid signatures with `401 Unauthorized` before touching Redis or any LLM.

---

## 2. Idempotency (`SET key NX EX`)
External services deliver webhooks *at-least-once*—meaning retries happen on transient network blips.
```python
is_new = await redis.set(f"idem:{event_id}", "1", nx=True, ex=86400)
if not is_new:
    return {"status": "duplicate_ignored"}
```
This single atomic Redis command guarantees duplicate deliveries never trigger duplicate LLM calls, Slack messages, or CRM writes.

---

## 3. Confidence-Based Routing & HITL
Have your Pydantic extraction return a calibrated `confidence: float` + `risk_level`:
- **High confidence (>0.90) & low risk:** Auto-execute and log audit trail.
- **Low confidence or high risk (refunds, external emails):** Pause in `AWAITING_HUMAN` and send Approve / Edit / Reject buttons to Slack or Telegram.

---

## 4. Watch, Read & Do
- **Watch:** YouTube — Search *"Webhook security HMAC signature idempotency explained"* (8–12 min).
- **Read:** Stripe/GitHub webhook signature verification guides & Redis `SET NX` idempotency docs.
- **Do:** Write a FastAPI dependency `verify_hmac_and_idempotency` that rejects tampered signatures (`401`) and returns cached `200` on duplicate `X-Event-ID` headers without invoking the LLM twice.

---

## About This Learning Series & Author

> **Note:** *This document is part of an **AI-crafted learning series for learning AI subjects**, designed as a structured, first-principles curriculum for transitioning from Software Engineering to AI Engineering.*

- **Author:** Serhat Kumas *(Software Engineer → AI Engineer)*
- **Website:** [https://serhatkumas.github.io/](https://serhatkumas.github.io/)
- **GitHub:** [https://github.com/SerhatKumas](https://github.com/SerhatKumas)
- **LinkedIn:** [https://www.linkedin.com/in/serhatkumas](https://www.linkedin.com/in/serhatkumas)
