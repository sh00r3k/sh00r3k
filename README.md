# Alexandr Petrushin

[sh00r3k@gmail.com](mailto:sh00r3k@gmail.com) · [Telegram @sh00r3k](https://t.me/sh00r3k) · [openpromt.com](https://openpromt.com)

Available for remote B2B contracts · Vietnam (UTC+7) · Deel / Payoneer / USDC

Senior Backend & AI Infrastructure Engineer working in C#, Go and Python. I build payment workers that can resume after a crash and offline benchmarks that score a coding agent against the same verifier as a reference repair.

### RLVR Environments & Agent Evaluation

- [`harbor-enterprise-rl-samples`](https://github.com/sh00r3k/harbor-enterprise-rl-samples) — 48k+ LOC of deterministic, air-gapped Harbor 1.3 RLVR environments in **C# / .NET 10** and **Go 1.23 (`-race`)** covering MVCC/WAL storage internals, OAuth2 token-family single-flight, and hierarchical RBAC.
- [`harbor-foundry-cli`](https://github.com/sh00r3k/harbor-foundry-cli) — 12-gate static linter, `--network none` Podman/Docker verifier, and sandboxed `Pass@k` agent calibrator for Harbor 0.20+ (`schema_version = "1.3"`) RLVR benchmarks (**Python 3.12**).
- [`ultraqa`](https://github.com/sh00r3k/ultraqa) — Fail-closed ReAct E2E QA and specification-oracle agent driving an MCP browser, HTTP API, and specification index behind an egress-allowlist proxy (**Python 3.12**, 72 tests).

### Agent Orchestration & Production AI Systems

- [`git-worktree-agent-queue`](https://github.com/sh00r3k/git-worktree-agent-queue) — Zero-dependency SQLite task queue and dispatcher running coding agents inside isolated `git worktree` sandboxes with policy gates, human approvals, live SSE dashboard, and stdlib MCP server (**Python 3.12**, 94 tests).
- [`specker`](https://github.com/sh00r3k/specker) — Deterministic 14-package monorepo orchestrating staged multi-agent workflows over self-hosted vLLM with Drizzle/pgvector memory, BullMQ pipelines, CLI, REST API, and MCP server (**TypeScript 5 strict**, 651 tests).
- [`ultrahelpdesk`](https://github.com/sh00r3k/ultrahelpdesk) — Embeddable multi-tenant support-intelligence supervisor built on LangGraph, FastAPI, and per-tenant pgvector RAG with prompt-injection guardrails, cost budgets, and offline golden-set evals (**Python 3.12 & React**, 394 tests).
- [`agent-bakery`](https://github.com/sh00r3k/agent-bakery) — Modular multi-agent platform workspace (**Python 3.12, LangGraph, FastAPI, PostgreSQL/pgvector, Redis, RabbitMQ**) with reusable `agentkit` runtime and 334 unit tests.
- [`voice-agent`](https://github.com/sh00r3k/voice-agent) — Multi-tenant real-time AI phone agent core (**Python, Pipecat, PostgreSQL RLS**) with deterministic pre-TTS guardrails and drift-resistant context management (1,237 tests).
- [`ai-signal-digest`](https://github.com/sh00r3k/ai-signal-digest) — Deterministic multi-source AI/LLM engineering feed collector (RSS, GitHub, HN, HuggingFace Papers, alphaXiv) with structured JSON-schema rubric ranking (**Python 3.12**).

### Distributed Backend & Storage Internals

- [`aether-bpm-dotnet`](https://github.com/sh00r3k/aether-bpm-dotnet) — 16-project zero-dependency **.NET 10 / C#** enterprise workflow and document platform featuring MVCC Unit-of-Work savepoints, SHA-256 hash-chained audit ledger, two-tier L1/L2 cache, hierarchical ACL with substitutions, and transactional Outbox/Inbox + DLQ.
- [`payments-service`](https://github.com/sh00r3k/payments-service) — Event-driven async payment settlement service (**Python, FastAPI, SQLAlchemy 2.0, PostgreSQL, RabbitMQ/FastStream**) implementing transactional outbox, idempotency, retries, and DLQ.
