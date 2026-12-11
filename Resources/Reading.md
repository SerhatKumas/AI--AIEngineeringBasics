# Reading Material

The **Read** entries from the stage lessons, in course order.

## Stage 0: First Principles — What Is AI & How Does This Machine Actually Work?

### [Element 0.1 — Traditional Software vs. AI (The Big Paradigm Shift)](../Stage%200%20-%20First%20Principles%20-%20What%20Is%20AI%20%26%20How%20the%20Machine%20Works/01%20-%20Traditional%20Software%20vs%20AI/01%20-%20Traditional%20Software%20vs%20AI.md)

- [Google Machine Learning Crash Course — Introduction](https://developers.google.com/machine-learning/crash-course).

### [Element 0.2 — Inside the Machine: Weights, Parameters & Neural Networks](../Stage%200%20-%20First%20Principles%20-%20What%20Is%20AI%20%26%20How%20the%20Machine%20Works/02%20-%20Inside%20the%20Machine%20-%20Weights%2C%20Parameters%20%26%20Neural%20Networks/02%20-%20Inside%20the%20Machine%20-%20Weights%2C%20Parameters%20%26%20Neural%20Networks.md)

- Open [TensorFlow Playground](https://playground.tensorflow.org) and hover over the network UI (features, weights represented by blue/orange line thickness, hidden layers, activation dropdown).

### [Element 0.3 — How the Machine Learns (Loss & Gradient Descent)](../Stage%200%20-%20First%20Principles%20-%20What%20Is%20AI%20%26%20How%20the%20Machine%20Works/03%20-%20How%20the%20Machine%20Learns%20-%20Loss%20%26%20Gradient%20Descent/03%20-%20How%20the%20Machine%20Learns%20-%20Loss%20%26%20Gradient%20Descent.md)

- [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) — *Loss & Gradient Descent* section.

### [Element 0.4 — How Modern LLMs Are Constructed (Pre-Training → SFT → RLHF)](../Stage%200%20-%20First%20Principles%20-%20What%20Is%20AI%20%26%20How%20the%20Machine%20Works/04%20-%20How%20Modern%20LLMs%20Are%20Constructed%20-%20Pre-Training%2C%20SFT%20%26%20RLHF/04%20-%20How%20Modern%20LLMs%20Are%20Constructed%20-%20Pre-Training%2C%20SFT%20%26%20RLHF.md)

- Stephen Wolfram — [*"What Is ChatGPT Doing… and Why Does It Work?"*](https://writings.stephenwolfram.com/2023/02/what-is-chatgpt-doing-and-why-does-it-work/) (read the first half explaining next-word probabilities and how neural nets capture language patterns).

### [Element 0.5 — Under the Hood: Attention (`Q, K, V`), GPUs & Precision Math](../Stage%200%20-%20First%20Principles%20-%20What%20Is%20AI%20%26%20How%20the%20Machine%20Works/05%20-%20Attention%2C%20GPUs%20%26%20Precision%20Math/05%20-%20Attention%2C%20GPUs%20%26%20Precision%20Math.md)

- Search & read NVIDIA's short overview *"What Is AI Inference?"*.

## Stage 1: Foundations, Async Python, Constrained Decoding & LLM Internals

### [Element 1.1 — How LLMs Work: Tokens, Context, Sampling, SSE & Latency](../Stage%201%20-%20Foundations%2C%20Async%20Python%2C%20Constrained%20Decoding%20%26%20LLM%20Internals/01%20-%20How%20LLMs%20Work%20-%20Tokens%2C%20Context%2C%20Sampling%2C%20SSE%20%26%20Latency/01%20-%20How%20LLMs%20Work%20-%20Tokens%2C%20Context%2C%20Sampling%2C%20SSE%20%26%20Latency.md)

- [OpenAI Tokenizer](https://platform.openai.com/tokenizer).
- [Anthropic Prompting Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview).

### [Element 1.2 — Modern Python, Raw HTTP, `asyncio` Pooling & Docker](../Stage%201%20-%20Foundations%2C%20Async%20Python%2C%20Constrained%20Decoding%20%26%20LLM%20Internals/02%20-%20Modern%20Python%2C%20Raw%20HTTP%2C%20Asyncio%20Pooling%20%26%20Docker/02%20-%20Modern%20Python%2C%20Raw%20HTTP%2C%20Asyncio%20Pooling%20%26%20Docker.md)

- [FastAPI Async Docs](https://fastapi.tiangolo.com/async/) & `httpx` Async/Connection Pooling docs.

### [Element 1.3 — Token Budgeting, Local Models (`Ollama`) & LLM Gateways](../Stage%201%20-%20Foundations%2C%20Async%20Python%2C%20Constrained%20Decoding%20%26%20LLM%20Internals/03%20-%20Token%20Budgeting%2C%20Local%20Models%20%28Ollama%29%20%26%20LLM%20Gateways/03%20-%20Token%20Budgeting%2C%20Local%20Models%20%28Ollama%29%20%26%20LLM%20Gateways.md)

- [Ollama Docs](https://ollama.com/) & [LiteLLM Docs](https://docs.litellm.ai/).

### [Element 1.4 — Structured Outputs & Constrained Decoding (`Pydantic v2`)](../Stage%201%20-%20Foundations%2C%20Async%20Python%2C%20Constrained%20Decoding%20%26%20LLM%20Internals/04%20-%20Structured%20Outputs%20%26%20Constrained%20Decoding%20%28Pydantic%20v2%29/04%20-%20Structured%20Outputs%20%26%20Constrained%20Decoding%20%28Pydantic%20v2%29.md)

- [Pydantic v2 Docs](https://docs.pydantic.dev/) & OpenAI / Google Gemini *Structured Outputs* + *Vision* guides.

### [Element 1.5 — Prompt Engineering & Testing Non-Deterministic Systems](../Stage%201%20-%20Foundations%2C%20Async%20Python%2C%20Constrained%20Decoding%20%26%20LLM%20Internals/05%20-%20Prompt%20Engineering%20%26%20Testing%20Non-Deterministic%20Systems/05%20-%20Prompt%20Engineering%20%26%20Testing%20Non-Deterministic%20Systems.md)

- [Anthropic Prompting Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) & [Pytest Docs (`AsyncMock` / `monkeypatch`)](https://docs.pytest.org/).

## Stage 2: Data Pipelines, Vector Internals & Production RAG

### [Element 2.1 — Document Ingestion & Multimodal Parsing](../Stage%202%20-%20Data%20Pipelines%2C%20Vector%20Internals%20%26%20Production%20RAG/01%20-%20Document%20Ingestion%20%26%20Multimodal%20Parsing/01%20-%20Document%20Ingestion%20%26%20Multimodal%20Parsing.md)

- [Docling Official Docs](https://docling-project.github.io/docling/).

### [Element 2.2 — Chunking & Incremental Sync Lifecycle](../Stage%202%20-%20Data%20Pipelines%2C%20Vector%20Internals%20%26%20Production%20RAG/02%20-%20Chunking%20%26%20Incremental%20Sync%20Lifecycle/02%20-%20Chunking%20%26%20Incremental%20Sync%20Lifecycle.md)

- Anthropic Engineering Blog (*Contextual Retrieval*).

### [Element 2.3 — Embeddings, Vector Math, HNSW & Multi-Tenant RBAC](../Stage%202%20-%20Data%20Pipelines%2C%20Vector%20Internals%20%26%20Production%20RAG/03%20-%20Embeddings%2C%20Vector%20Math%2C%20HNSW%20%26%20Multi-Tenant%20RBAC/03%20-%20Embeddings%2C%20Vector%20Math%2C%20HNSW%20%26%20Multi-Tenant%20RBAC.md)

- [Qdrant Docs](https://qdrant.tech/documentation/) (*HNSW & Payload Filtering*) & [pgvector README](https://github.com/pgvector/pgvector).

### [Element 2.4 — BM25, RRF & Bi-Encoders vs. Cross-Encoders](../Stage%202%20-%20Data%20Pipelines%2C%20Vector%20Internals%20%26%20Production%20RAG/04%20-%20BM25%2C%20RRF%20%26%20Bi-Encoders%20vs%20Cross-Encoders/04%20-%20BM25%2C%20RRF%20%26%20Bi-Encoders%20vs%20Cross-Encoders.md)

- [Qdrant Hybrid Search & RRF Docs](https://qdrant.tech/documentation/) & `sentence-transformers` *CrossEncoder* docs.

### [Element 2.5 — Query Transformation, Agentic & GraphRAG, Recall@K & Prompt Caching](../Stage%202%20-%20Data%20Pipelines%2C%20Vector%20Internals%20%26%20Production%20RAG/05%20-%20Query%20Transformation%2C%20Agentic%20%26%20GraphRAG%2C%20Recall%40K%20%26%20Prompt%20Caching/05%20-%20Query%20Transformation%2C%20Agentic%20%26%20GraphRAG%2C%20Recall%40K%20%26%20Prompt%20Caching.md)

- Anthropic / OpenAI *Prompt Caching* docs & Microsoft *GraphRAG* overview.

## Stage 3: AI Agents, Tool Use, Context Engineering & MCP

### [Element 3.1 — Workflows vs. Agents & Core Agent Patterns](../Stage%203%20-%20AI%20Agents%2C%20Tool%20Use%2C%20Context%20Engineering%20%26%20MCP/01%20-%20Workflows%20vs%20Agents%20%26%20Core%20Agent%20Patterns/01%20-%20Workflows%20vs%20Agents%20%26%20Core%20Agent%20Patterns.md)

- [Anthropic: Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) *(Mandatory read)*.

### [Element 3.2 — Tool Calling, Contracts & Sandboxing](../Stage%203%20-%20AI%20Agents%2C%20Tool%20Use%2C%20Context%20Engineering%20%26%20MCP/02%20-%20Tool%20Calling%2C%20Contracts%20%26%20Sandboxing/02%20-%20Tool%20Calling%2C%20Contracts%20%26%20Sandboxing.md)

- [Anthropic: Writing Effective Tools for Agents](https://www.anthropic.com/engineering/writing-tools-for-agents).

### [Element 3.3 — Context Engineering, Context Rot & KV-Cache Stability](../Stage%203%20-%20AI%20Agents%2C%20Tool%20Use%2C%20Context%20Engineering%20%26%20MCP/03%20-%20Context%20Engineering%2C%20Context%20Rot%20%26%20KV-Cache%20Stability/03%20-%20Context%20Engineering%2C%20Context%20Rot%20%26%20KV-Cache%20Stability.md)

- [Anthropic: Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).

### [Element 3.4 — Model Context Protocol (MCP) & `JSON-RPC 2.0`](../Stage%203%20-%20AI%20Agents%2C%20Tool%20Use%2C%20Context%20Engineering%20%26%20MCP/04%20-%20Model%20Context%20Protocol%20%28MCP%29%20%26%20JSON-RPC%202.0/04%20-%20Model%20Context%20Protocol%20%28MCP%29%20%26%20JSON-RPC%202.0.md)

- [MCP Official Docs](https://modelcontextprotocol.io/) & [LangChain MCP Integration Guide](https://python.langchain.com/docs/integrations/platforms/mcp/).

### [Element 3.5 — Stateful Orchestration (`LangGraph`), Memory & Streaming UX](../Stage%203%20-%20AI%20Agents%2C%20Tool%20Use%2C%20Context%20Engineering%20%26%20MCP/05%20-%20Stateful%20Orchestration%20%28LangGraph%29%2C%20Memory%20%26%20Streaming%20UX/05%20-%20Stateful%20Orchestration%20%28LangGraph%29%2C%20Memory%20%26%20Streaming%20UX.md)

- [LangGraph Official Docs](https://docs.langchain.com/docs/concepts/langgraph) & Google ADK / A2A docs.

## Stage 4: AI Automations & Event-Driven Workflows

### [Element 4.1 — Hybrid Automation Architecture (`n8n` + `FastAPI`)](../Stage%204%20-%20AI%20Automations%20%26%20Event-Driven%20Workflows/01%20-%20Hybrid%20Automation%20Architecture%20%28n8n%20%2B%20FastAPI%29/01%20-%20Hybrid%20Automation%20Architecture%20%28n8n%20%2B%20FastAPI%29.md)

- [n8n Official Docs](https://docs.n8n.io/) (*Webhook Node, HTTP Request Node, Wait / HITL*).

### [Element 4.2 — Distributed Queues, Crash Recovery & Spend Circuit Breakers](../Stage%204%20-%20AI%20Automations%20%26%20Event-Driven%20Workflows/02%20-%20Distributed%20Queues%2C%20Crash%20Recovery%20%26%20Spend%20Circuit%20Breakers/02%20-%20Distributed%20Queues%2C%20Crash%20Recovery%20%26%20Spend%20Circuit%20Breakers.md)

- [Celery Docs](https://docs.celeryq.dev/) (*`acks_late`, Exponential Backoff, Retries*).

### [Element 4.3 — Webhook Security, Idempotency & Confidence Routing](../Stage%204%20-%20AI%20Automations%20%26%20Event-Driven%20Workflows/03%20-%20Webhook%20Security%2C%20Idempotency%20%26%20Confidence%20Routing/03%20-%20Webhook%20Security%2C%20Idempotency%20%26%20Confidence%20Routing.md)

- Stripe/GitHub webhook signature verification guides & Redis `SET NX` idempotency docs.

### [Element 4.4 — Browser & Computer Use Automation (`Playwright`)](../Stage%204%20-%20AI%20Automations%20%26%20Event-Driven%20Workflows/04%20-%20Browser%20%26%20Computer%20Use%20Automation%20%28Playwright%29/04%20-%20Browser%20%26%20Computer%20Use%20Automation%20%28Playwright%29.md)

- [Playwright Python Docs](https://playwright.dev/python/) (*Aria Snapshots, Locators, Auth Storage State*).

## Stage 5: Voice AI, Live Phone Call Agent & Project "Jarvis"

### [Element 5.1 — Telephony & Connecting Your Own Phone Number (`Twilio` & `Telnyx`)](../Stage%205%20-%20Voice%20AI%2C%20Live%20Phone%20Call%20Agent%20%26%20Project%20Jarvis/01%20-%20Telephony%20%26%20Connecting%20Your%20Own%20Phone%20Number%20%28Twilio%20%26%20Telnyx%29/01%20-%20Telephony%20%26%20Connecting%20Your%20Own%20Phone%20Number%20%28Twilio%20%26%20Telnyx%29.md)

- [Twilio Media Streams Docs](https://www.twilio.com/docs/voice/media-streams) & [twilio-samples/speech-assistant-openai-realtime-api-python](https://github.com/twilio-samples/speech-assistant-openai-realtime-api-python).

### [Element 5.2 — Voice Orchestration (`LiveKit Agents` vs. `Pipecat`)](../Stage%205%20-%20Voice%20AI%2C%20Live%20Phone%20Call%20Agent%20%26%20Project%20Jarvis/02%20-%20Voice%20Orchestration%20%28LiveKit%20Agents%20vs%20Pipecat%29/02%20-%20Voice%20Orchestration%20%28LiveKit%20Agents%20vs%20Pipecat%29.md)

- [LiveKit Agents Docs](https://docs.livekit.io/agents) & [Pipecat Docs](https://docs.pipecat.ai).

### [Element 5.3 — PSTN Audio Math, Jitter Buffers, VAD & Barge-In (<800ms)](../Stage%205%20-%20Voice%20AI%2C%20Live%20Phone%20Call%20Agent%20%26%20Project%20Jarvis/03%20-%20PSTN%20Audio%20Math%2C%20Jitter%20Buffers%2C%20VAD%20%26%20Barge-In/03%20-%20PSTN%20Audio%20Math%2C%20Jitter%20Buffers%2C%20VAD%20%26%20Barge-In.md)

- LiveKit / Pipecat docs on *Silero VAD (`min_silence_duration`, `min_volume`), Krisp Noise Cancellation & Telephony Audio Codecs*.

### [Element 5.4 — Speculative Sentence Streaming vs. Native Speech-to-Speech](../Stage%205%20-%20Voice%20AI%2C%20Live%20Phone%20Call%20Agent%20%26%20Project%20Jarvis/04%20-%20Speculative%20Sentence%20Streaming%20vs%20Native%20Speech-to-Speech/04%20-%20Speculative%20Sentence%20Streaming%20vs%20Native%20Speech-to-Speech.md)

- Deepgram Streaming Docs, [Cartesia Sonic Docs](https://docs.cartesia.ai/) & Gemini Live / OpenAI Realtime API docs.

### [Element 5.5 — Call Edge Cases, Compliance & Live SIP Transfers](../Stage%205%20-%20Voice%20AI%2C%20Live%20Phone%20Call%20Agent%20%26%20Project%20Jarvis/05%20-%20Call%20Edge%20Cases%2C%20Compliance%20%26%20Live%20SIP%20Transfers/05%20-%20Call%20Edge%20Cases%2C%20Compliance%20%26%20Live%20SIP%20Transfers.md)

- Twilio Docs (*AMD, DTMF Gather, Warm/Cold Call Transfer*).

### [Element 5.6 — Project "Jarvis": Multimodal, Mobile Access, MCP & Memory](../Stage%205%20-%20Voice%20AI%2C%20Live%20Phone%20Call%20Agent%20%26%20Project%20Jarvis/06%20-%20Project%20Jarvis%20-%20Multimodal%2C%20Mobile%20Access%2C%20MCP%20%26%20Memory/06%20-%20Project%20Jarvis%20-%20Multimodal%2C%20Mobile%20Access%2C%20MCP%20%26%20Memory.md)

- [Mem0 Docs](https://docs.mem0.ai) (*Memory Extraction & Conflict Resolution*) & LiveKit Vision Agent docs.

## Stage 6: Evals, Statistical Rigor, Guardrails, Deployment & AI System Design

### [Element 6.1 — Tracing & Observability (`Langfuse`)](../Stage%206%20-%20Evals%2C%20Statistical%20Rigor%2C%20Guardrails%2C%20Deployment%20%26%20System%20Design/01%20-%20Tracing%20%26%20Observability%20%28Langfuse%29/01%20-%20Tracing%20%26%20Observability%20%28Langfuse%29.md)

- [Langfuse Docs](https://langfuse.com/docs) (*Python `@observe`, OpenTelemetry spans, Prompt Management*).

### [Element 6.2 — Automated Evals, Variance & Judge Calibration](../Stage%206%20-%20Evals%2C%20Statistical%20Rigor%2C%20Guardrails%2C%20Deployment%20%26%20System%20Design/02%20-%20Automated%20Evals%2C%20Variance%20%26%20Judge%20Calibration/02%20-%20Automated%20Evals%2C%20Variance%20%26%20Judge%20Calibration.md)

- [RAGAS Docs](https://docs.ragas.io) & [DeepEval Docs](https://docs.confident-ai.com) (*Pytest, `GEval`, CI/CD*).

### [Element 6.3 — Prompt Injection & Architectural Security](../Stage%206%20-%20Evals%2C%20Statistical%20Rigor%2C%20Guardrails%2C%20Deployment%20%26%20System%20Design/03%20-%20Prompt%20Injection%20%26%20Architectural%20Security/03%20-%20Prompt%20Injection%20%26%20Architectural%20Security.md)

- [Simon Willison's Prompt Injection Archive](https://simonwillison.net/) (*"Dual LLM Pattern"* & *"Agents Rule of Two"*) + OWASP Top 10 for LLM Apps.

### [Element 6.4 — Cost, Semantic Caching (`RedisVL`), Shadow Rollouts & Runbooks](../Stage%206%20-%20Evals%2C%20Statistical%20Rigor%2C%20Guardrails%2C%20Deployment%20%26%20System%20Design/04%20-%20Cost%2C%20Semantic%20Caching%20%28RedisVL%29%2C%20Shadow%20Rollouts%20%26%20Runbooks/04%20-%20Cost%2C%20Semantic%20Caching%20%28RedisVL%29%2C%20Shadow%20Rollouts%20%26%20Runbooks.md)

- [RedisVL Semantic Caching Docs](https://docs.redisvl.com) & Langfuse *Experiments* docs.

### [Element 6.5 — Cloud Deployment & AI System Design Interviews](../Stage%206%20-%20Evals%2C%20Statistical%20Rigor%2C%20Guardrails%2C%20Deployment%20%26%20System%20Design/05%20-%20Cloud%20Deployment%20%26%20AI%20System%20Design%20Interviews/05%20-%20Cloud%20Deployment%20%26%20AI%20System%20Design%20Interviews.md)

- Cloud Run / Fly.io Python Docker quickstarts & Eugene Yan's *"Patterns for Building LLM-based Systems & Products"* (`eugeneyan.com`).
