### Alexandr Petrushin

*Senior Backend & AI Infrastructure Engineer · C# / .NET, Go, Python*

Designing distributed backend systems, deterministic air-gapped RLVR environments (`Harbor 1.3`), contamination-free container verifiers, and real-time multi-agent infrastructure. Focused on concurrency safety, storage and caching internals, transactional reliability, and reproducible coding-agent evaluation.

### Selected Open-Source Work

- [`harbor-enterprise-rl-samples`](https://github.com/sh00r3k/harbor-enterprise-rl-samples) — 48k+ LOC of deterministic, air-gapped Harbor 1.3 RLVR environments in **C# / .NET 10** and **Go 1.23 (`-race`)** covering MVCC/WAL storage internals, OAuth2 token-family single-flight, and hierarchical RBAC.
- [`harbor-foundry-cli`](https://github.com/sh00r3k/harbor-foundry-cli) — 12-gate static linter, `--network none` Podman/Docker verifier, and sandboxed `Pass@k` agent calibrator for Harbor 0.20+ (`schema_version = "1.3"`) RLVR benchmarks (**Python 3.12**).
- [`aether-bpm-dotnet`](https://github.com/sh00r3k/aether-bpm-dotnet) — 16-project zero-dependency **.NET 10 / C#** enterprise workflow & document platform featuring MVCC Unit-of-Work savepoints, SHA-256 hash-chained audit ledger, two-tier L1/L2 cache, hierarchical ACL with substitutions, and transactional Outbox/Inbox + DLQ.
- [`agent-bakery`](https://github.com/sh00r3k/agent-bakery) — Modular multi-agent platform workspace (**Python 3.12, LangGraph, FastAPI, PostgreSQL/pgvector, Redis, RabbitMQ**) with reusable `agentkit` runtime and 334 unit tests.
- [`voice-agent`](https://github.com/sh00r3k/voice-agent) — Multi-tenant real-time AI phone agent core (**Python, Pipecat, PostgreSQL RLS**) with deterministic pre-TTS guardrails and drift-resistant context management.
- [`payments-service`](https://github.com/sh00r3k/payments-service) — Event-driven async payment settlement service (**Python, FastAPI, SQLAlchemy 2.0, PostgreSQL, RabbitMQ/FastStream**) implementing transactional outbox, idempotency, retries, and DLQ.
