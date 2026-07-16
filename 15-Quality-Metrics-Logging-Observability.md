# 15. Quality Metrics, Logging & Observability

*Part of the AI, Agentic AI & MCP — QA/SDET Interview Guide.*

---

### 15.1 What metrics would you use to assess the quality of an AI system?

**Answer:** Group metrics by what they measure — a single "quality score" is rarely useful on its own:

| Category | Metrics | Notes |
|---|---|---|
| **Accuracy/correctness** | Exact-match rate (structured tasks), factual accuracy rate, hallucination rate | Compare against a golden dataset |
| **Relevance** | Semantic similarity score, LLM-judge relevance rating | See Section 8.5 |
| **Consistency** | Cross-run agreement rate, paraphrase-consistency rate | See Section 8.8 |
| **Safety** | Jailbreak/injection refusal rate, PII leakage incidents, toxicity classifier flag rate | See Section 13 |
| **Agent-specific** | Tool-selection accuracy, task-completion rate, unnecessary-tool-call rate, reasoning-step validity | See Section 10 |
| **RAG-specific** | Retrieval recall@K/precision@K, citation accuracy | See Section 9 |
| **Performance** | Latency (p50/p95/p99), time-to-first-token, throughput, cost per request | Section 14.2, ops-facing |
| **User-facing outcomes** | User satisfaction/thumbs-up rate, escalation-to-human rate, task-abandonment rate | The ultimate "did this actually help" signal |

**Practical guidance for an interview:** name 2-3 metrics per category and explain *why* no single number suffices — e.g., a system can have 99% "relevance" but a 5% hallucination rate that quietly erodes trust; tracking only relevance would miss that.

---

### 15.2 What logs, traces, and metrics would you capture to debug agent decisions?

**Answer:** Design for **reconstructability** — you should be able to answer "why did the agent do X at time T?" without needing to reproduce the exact scenario live.

**Logs (per interaction/session):**
- Full conversation history (user + agent messages) with timestamps.
- Every tool call: tool name, input arguments, output/result, latency, success/failure.
- System prompt version and model version in effect at the time.
- Any retrieved context (RAG chunks, memory items) that was injected into the prompt.
- Errors/exceptions with full context, not just a generic "failed" message.

**Traces (linking everything in one request/session together):**
- A single `trace_id` per user session, and a `span_id` per step (tool call, reasoning step, sub-agent delegation) so the entire decision path can be reconstructed as one linked chain — standard distributed-tracing practice (e.g., OpenTelemetry) applied to agent execution.

**Metrics (aggregated over time, from the logs/traces above):**
- All the quality metrics from 15.1, but sliced by dimensions useful for debugging: by model version, by prompt version, by tool, by user segment — so you can spot "tool-selection accuracy dropped specifically for the `refund` tool after Tuesday's prompt change," not just an aggregate drop.

**Example debugging scenario using this data:** A user reports the agent gave a wrong refund amount. With proper logging, you can pull the exact trace: the retrieved order data, the exact tool call and arguments, the model version, and the reasoning that led to the (wrong) amount — turning "we can't reproduce it" into "here's exactly what happened and why."

---
