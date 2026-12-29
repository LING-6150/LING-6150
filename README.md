# Ling Duan — Agent Systems & Backend Engineer

**M.S. Information Systems · Northeastern University · Graduating Dec 2026**

I build reliable AI agent systems and backend infrastructure — from multi-agent runtimes, tool execution, and context engineering to evaluation, observability, state management, and production delivery.

> Open to **Agent Infrastructure / AI Backend / LLM Platform / Software Engineering** roles · Available full-time **January 2027**

---

## What I Work On

* **Agent runtimes & orchestration** — multi-agent workflows, tool-result loops, bounded execution, HITL, cancellation, replay, and failure semantics
* **Evaluation & observability** — frozen-input benchmarks, replay, LangSmith, RAGAS, OpenTelemetry, pass@k, fault injection, and cost/latency analysis
* **Stateful AI backends** — PostgreSQL, Redis/Lua, Kafka, async workflows, concurrency control, SSE/WebSocket, and cross-session memory
* **Production delivery** — Docker, Kubernetes/ACK, Helm, GitHub Actions, AWS EC2, rollout validation, and regression testing

---

## Open Source & Production Agent Systems

### [OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) — Internship

Open-source AI education platform where I work on agent runtime, tool execution, grounding, evaluation, and reliability.

* Evolved the in-class agent runtime from a **Pi-based POC** into a bounded native execution layer, separating Director-led orchestration, child reasoning loops, and host execution with explicit budgets, cancellation/timeouts, terminal-state handling, and late-event isolation.
* Architected a closed-loop **Tool Harness** across **13 native tools and 4 execution paths**, standardizing idempotency, replay, cancellation, exception propagation, and authoritative tool-result continuation.
* Designed authoritative state coordination around **RuntimeStore + CAS optimistic concurrency + idempotent replay**, with browser E2E coverage for duplicate delivery, delayed results, cancellation, and races.
* Built a **100-case frozen-input benchmark and replay harness** informed by **141,102 production calls**, compared 10+ model/provider configurations, and validated a selected route at **106-way concurrency for 10 minutes with 755/755 usable outputs**.

Also contributed rendering/reliability work upstream to [HyperFrames](https://github.com/heygen-com/hyperframes/pull/3868), including an opt-in static-frame reuse path and regression coverage for input identity.

---

## Selected Engineering Results

| Area                      | Result                                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------------------------- |
| Agent runtime             | **13 native tools · 4 execution paths** with replay, cancellation, and explicit failure semantics       |
| Model/provider evaluation | **100 frozen cases · 141,102 production calls analyzed · 106-way concurrency · 755/755 usable outputs** |
| Agent reliability         | Flaky-tool success **69.7% → 91.2%** across **12 × 500** fault-injection simulations                    |
| Code generation eval      | Preserved **90% structural pass@3** while reducing CodeGen-stage input tokens by **~18%**               |
| Data pipelines            | Recurring ETL **8h → 1.2h (~85%)** across 350+ journals and 500K+ records/month                         |

---

## Technical Stack

**Languages**
Python · TypeScript/JavaScript · Java 21 · Go · SQL

**Agent & LLM Systems**
Pi Core · LangGraph/LangGraph4j · LangChain4j · ReAct · Planner–Executor · MCP · Tool Harnesses · HITL · Context Engineering · RAG · LangSmith

**Backend & Data**
FastAPI · Node.js · Spring Boot · Reactor · PostgreSQL/pgvector · Redis/Lua · Kafka · MongoDB · MySQL · Elasticsearch · Pinecone · SSE/WebSocket

**Frontend**
React/Next.js · Vue 3 · TypeScript

**Cloud, Reliability & Evaluation**
Docker · Kubernetes/ACK · Helm · GitHub Actions · AWS EC2 · Linux · OpenTelemetry · Prometheus/Grafana · RAGAS · Playwright · Replay · Fault Injection

---

## 🚀 Featured Projects

### [WhiteScroll](https://github.com/LING-6150/whitescroll) — Formal Verification & LLM Reliability · [Live Demo](https://ling-6150.github.io/whitescroll/board.html#friction)

* Integrated a second LLM pass that reads the original question without seeing the proposed answer. **Lean 4 rules** check word positions, diagram connections, and calculation inputs before the whiteboard renders them.
* Measured system-level **Pass@1** on [30 bilingual STEM Chat tasks](https://github.com/LING-6150/whitescroll/blob/32ebbc3/docs/issue-audit.md#ordinary-calculation-acceptance) under an **8K output-token cap per call**. DeepSeek Flash with native Lean scored **73.3%** and GPT-6.2 Sol with generated rules scored **70.0%**.
* Bound MCP edits to selected objects and board revisions. [Two-model browser tests](https://github.com/LING-6150/whitescroll/pull/62) accepted **18/18 valid edits** and rejected **18/18 stale writes** across nine commands.

`Lean 4` `Python` `JavaScript` `MCP` `Web Locks`

---

### [InnerFlow](https://github.com/LING-6150/Ling-innerflow) — Agent Memory & Stateful Infrastructure

* Traced a **Redis lost-update race** to asynchronous LLM memory compaction. Designed an atomic Lua operation that replaces only the compacted prefix and tested concurrent writes against Redis.
* Introduced **SUCCESS / PARTIAL / FAILURE** tool outcomes and a bounded retry policy, raising success on flaky tools from **69.7% to 91.2%** across 12 × 500 simulations.
* Built cross-session memory that tracks sources, superseded facts, and context-specific exceptions. Benchmarked it against full-history, retrieval, last-write-wins, and extract-only baselines.

`Java 21` `Redis/Lua` `Kafka` `Python` `LangGraph4j`

---

### [AI Web Generation Engine](https://github.com/LING-6150/ling-ai-generation-engine) — Code Generation & Evaluation · [Evaluation Framework](https://github.com/LING-6150/llm-codegen-eval)

* Coordinated **six agent roles** through typed requirements, task graphs, and review reports, with limits on refinement rounds and support for rollback.
* Streamed model output over **Reactor SSE on Java 21 virtual threads**, isolating concurrent requests and propagating cancellations and errors.
* Built a Python evaluation harness with Playwright smoke tests, token accounting, and offline replay. A 10-case × 3-run A/B test preserved **90% structural pass@3** while cutting code generation input tokens by **~18%**.

`Java 21` `Reactor` `TypeScript` `Python` `Playwright`

---

### [LLM Evaluation Platform](https://github.com/LING-6150/llm-eval-platform) — Distributed Evaluation Infrastructure

* Moved **2–37 second inference jobs** off the API request path with Kafka, retries, and dead-letter queues.
* Implemented atomic caching with **Redis Lua** and indexed prompts in Elasticsearch for search.
* Sustained **4,800+ requests/sec** at **328 ms p99 latency** and monitored the platform with Prometheus and Grafana.

`Apache Kafka` `Redis` `CockroachDB` `Prometheus` `Grafana`

---

## Other Projects

| Project | Engineering focus |
| --- | --- |
| [AI Knowledge Agent](https://github.com/LING-6150/ling-ai-agent) | Hybrid retrieval with pgvector and BM25, cross-encoder reranking, ReAct agents, and MCP tool integration |
| [API Gateway](https://github.com/LING-6150/API-Integrity-Platform) | Redis rate limiting, circuit breaking, request signing, and Dubbo RPC across **20+ backend services** |

---

## Contact

* LinkedIn: [duan-ling-9970ba350](https://www.linkedin.com/in/duan-ling-9970ba350/)
* Email: [duan.lin@northeastern.edu](mailto:duan.lin@northeastern.edu)

