# Stage 5: Voice AI, Live Phone Call Agent & Project "Jarvis"

> **Goal:** Master real-time, low-latency (<800ms) voice & audio systems—shipping a live AI phone agent connected to your personal phone number and your personal multimodal Jarvis.

---

## Lesson Index

1. [01 - Telephony & Connecting Your Own Phone Number (Twilio & Telnyx)](./01%20-%20Telephony%20%26%20Connecting%20Your%20Own%20Phone%20Number%20%28Twilio%20%26%20Telnyx%29/01%20-%20Telephony%20%26%20Connecting%20Your%20Own%20Phone%20Number%20%28Twilio%20%26%20Telnyx%29.md) — Programmable voice, SIP trunking, WebSockets, and forwarding from your phone
2. [02 - Voice Orchestration (LiveKit Agents vs Pipecat)](./02%20-%20Voice%20Orchestration%20%28LiveKit%20Agents%20vs%20Pipecat%29/02%20-%20Voice%20Orchestration%20%28LiveKit%20Agents%20vs%20Pipecat%29.md) — WebRTC/SIP rooms vs. composable audio frame pipelines
3. [03 - PSTN Audio Math, Jitter Buffers, VAD & Barge-In](./03%20-%20PSTN%20Audio%20Math%2C%20Jitter%20Buffers%2C%20VAD%20%26%20Barge-In/03%20-%20PSTN%20Audio%20Math%2C%20Jitter%20Buffers%2C%20VAD%20%26%20Barge-In.md) — 8kHz μ-law (160B/20ms) ↔ 16kHz PCM, Silero VAD, AEC, and <800ms latency budget
4. [04 - Speculative Sentence Streaming vs Native Speech-to-Speech](./04%20-%20Speculative%20Sentence%20Streaming%20vs%20Native%20Speech-to-Speech/04%20-%20Speculative%20Sentence%20Streaming%20vs%20Native%20Speech-to-Speech.md) — Clause-level TTS pipelining (`Deepgram + Cartesia`) vs. Gemini Live / OpenAI Realtime
5. [05 - Call Edge Cases, Compliance & Live SIP Transfers](./05%20-%20Call%20Edge%20Cases%2C%20Compliance%20%26%20Live%20SIP%20Transfers/05%20-%20Call%20Edge%20Cases%2C%20Compliance%20%26%20Live%20SIP%20Transfers.md) — Voicemail (AMD), DTMF keypad fallback, PII redaction, and live `<Dial>` transfer
6. [06 - Project Jarvis - Multimodal, Mobile Access, MCP & Memory](./06%20-%20Project%20Jarvis%20-%20Multimodal%2C%20Mobile%20Access%2C%20MCP%20%26%20Memory/06%20-%20Project%20Jarvis%20-%20Multimodal%2C%20Mobile%20Access%2C%20MCP%20%26%20Memory.md) — WebRTC + Vision + MCP + `Mem0` conflict resolution + local `Ollama` privacy routing

---

## Stage 5 Hands-On Projects

- [ ] **Project 5.1 — Personal Phone Number AI Receptionist (Inbound):** Connect a **Twilio/Telnyx** number (with conditional forwarding from/to your personal phone) to **LiveKit/Pipecat**. Answers missed/inbound calls (<800ms), handles barge-in, qualifies intent, books calendar callbacks, texts you a summary, or live-transfers urgent calls to your personal phone.
- [ ] **Project 5.2 — Outbound Appointment & Follow-Up Call Agent:** Outbound voice workflow (FastAPI/n8n) dialing phone numbers, handling rescheduling, detecting voicemail (AMD) & DTMF keypad inputs, and writing structured call outcomes to Postgres.
- [ ] **Project 5.3 — Project "Jarvis" v1 (Voice + Vision + MCP + Memory):** Personal assistant with real-time WebRTC voice + screen/image vision (desktop + mobile/Telegram access), connected to Calendar, Email, and GitHub via **MCP**, backed by conflict-resolved long-term memory (`Mem0`/`pgvector` with UI viewer), local `Ollama` privacy routing, and a proactive daily briefing job.
