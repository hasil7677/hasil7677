## Sahil Tamang

AI engineer in Hyderabad. I build retrieval and agent systems, and I care about the parts
that are easy to claim and hard to prove — whether the memory actually recalls the right
thing, whether the guardrail actually holds when the agent argues with it, what the latency
really is.

Most of my work lands in one of two places: **memory for agents** (how a system remembers a
person across sessions without dragging 20k tokens of context along) and **governance for
agents** (what an autonomous system is permitted to do, and to claim).

---

**[mimir](https://github.com/hasil7677/mimir)** — Local-first agent memory where the brain
is an Obsidian vault you can open and edit. Scores **59.6% on the Agent Memory Benchmark**
(personamem/32k, 351/589) using **~178 context tokens per query**, against 11,800–24,200 for
comparable systems. Markdown as source of truth, DuckDB + embedded Qdrant underneath, BM25 +
vector hybrid search fused with RRF, and a four-signal score that includes graph proximity
through the vault's own wikilinks. Speaks MCP, runs with no server and no API key.

**[finLM](https://github.com/hasil7677/finLM)** — A governance layer for agents operating on
financial systems. It decides what the agent may do and what it may claim, and the agent
doesn't get a vote. Risk gate red-teamed with 4 bypasses found and fixed, 119 tests, a
backtester over ~7M rows of survivorship-corrected NSE data, and 15 tools exposed over MCP.
Zero orders ever placed, by design.

**[orpheus](https://github.com/hasil7677/orpheus)** — Real-time voice AI with VAD, speech
recognition and synthesis all running locally on a 4GB GPU (Silero + Moonshine ONNX + Kokoro
ONNX), with only the LLM in the cloud. Sub-second turnaround; the console prints per-stage
STT / LLM-TTFT / TTS-TTFA timings so the claim is checkable.

**[second-brain-rag](https://github.com/hasil7677/second-brain-rag)** — Hybrid RAG over an
Obsidian-style knowledge graph, applied to insurance underwriting. BM25 + BGE-M3 fused with
RRF, then enriched by walking wikilinks up to two hops before the model answers. Built on
Google's Open Knowledge Format. This is where the retrieval approach behind mimir started.

**[engram](https://github.com/hasil7677/engram)** — Multi-tenant memory middleware over
Qdrant, Redis and Neo4j. A learning project, public for the design decisions: two-level
tenant isolation, updates that supersede rather than overwrite, GDPR erasure that follows
its own S3 archive pointers, and deliberately no `tenant_id` label on any Prometheus metric.

---

Currently: pushing mimir from 59.6% toward 80% — the bottlenecks are diagnosed and written
down, which is the interesting half.
