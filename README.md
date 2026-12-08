<div align="center">

# Hi, I'm Sahil

**AI engineer building memory, guardrails and voice for AI agents.**

</div>

I build the parts of an agent stack that are easy to claim and hard to prove: whether the memory recalls the right thing, whether the guardrail holds when the agent argues with it, and what the latency really is. I measure before I claim, and I publish the corrections.

## What I build

- **Memory for agents**: how a system remembers a person across sessions without stuffing the context window.
- **Governance for agents**: what an autonomous system is allowed to do and to claim, enforced outside the model.
- **Voice AI**: real-time speech in and speech out on a small consumer GPU.

## Featured projects

| Project | What it does | Stack |
|---|---|---|
| **[mimir](https://github.com/hasil7677/mimir)** | Local-first agent memory where the agent's brain is an Obsidian vault you can open and edit. Speaks MCP, runs with no server and no API key. Scored 51.3% on the Agent Memory Benchmark (`personamem/32k`) using 219 context tokens per query. | Python, MCP, Markdown, DuckDB, Qdrant, BM25 + vector hybrid search |
| **[engram](https://github.com/hasil7677/engram)** | Multi-tenant memory middleware so chatbots and agents remember users across sessions. Semantic, working and graph memory behind one `memory_id`. | FastAPI, Qdrant, Redis, Neo4j, Celery, Docker |
| **[orpheus](https://github.com/hasil7677/orpheus)** | Real-time voice-to-voice AI. Voice detection, speech-to-text and speech synthesis run locally on a 4 GB GPU; the LLM runs in the cloud. About 2 s from end of speech to first audio. | Python, Silero VAD, Moonshine ONNX, Kokoro ONNX, Groq |
| **[warrant](https://github.com/hasil7677/warrant)** | An agent proposes an action, a declarative policy authorizes it, and the gate holds the credentials so the model never does. | Python, YAML policy, broker, FastAPI console |
| **[finLM](https://github.com/hasil7677/finLM)** | A governance layer for agents on financial systems. It decides what the agent may do and may claim, wired to a live broker order path that has never run on a funded account. | Python, MCP, risk gate, red-team tests |
| **[second-brain-rag](https://github.com/hasil7677/second-brain-rag)** | Hybrid RAG over an Obsidian-style knowledge graph for insurance underwriting, where wikilinks pull connected concepts into context. | Python, BM25, BGE-M3, RRF, wikilink graph |

## Tech stack

**Languages:** Python, TypeScript  
**Agents & protocols:** MCP, tool-calling agents, policy gates  
**Retrieval & memory:** BM25, BGE-M3, Qdrant, DuckDB, Redis, Neo4j, reciprocal rank fusion  
**Voice:** Silero VAD, Moonshine, Kokoro (ONNX)  
**Backend & infra:** FastAPI, Postgres, Docker, GitHub Actions

## Currently

- Closing the gap on the Agent Memory Benchmark: mimir is at 51.3% on the real leaderboard harness, and the top published entries are well ahead.
- Finishing orpheus.
- Open to AI engineer roles in agent memory, MCP tooling and voice AI.

## Contact

- X: [@tamang62182](https://x.com/tamang62182)
- GitHub: [hasil7677](https://github.com/hasil7677)
