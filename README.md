# Alexandr Petrushin

[sh00r3k@gmail.com](mailto:sh00r3k@gmail.com) · [Telegram @sh00r3k](https://t.me/sh00r3k) · [openpromt.com](https://openpromt.com)

Available for remote B2B contracts · Vietnam (UTC+7) · Deel / Payoneer / USDC

Senior Backend & AI Infrastructure Engineer working in C#, Go and Python. I build payment workers that can resume after a crash and offline benchmarks that score a coding agent against the same verifier as a reference repair.

## Selected projects

### Install in one command

| Tool | One-command usage | What you can verify |
| --- | --- | --- |
| [Harbor Foundry Action](https://github.com/sh00r3k/harbor-foundry-cli) | `uses: sh00r3k/harbor-foundry-cli@v0.2.0` | Composite GitHub Action that lints Harbor 0.20+ (`schema 1.3`) RLVR tasks in CI in 3 lines of YAML across 12 static, STCG, anti-cheat and secret gates. |
| [Harbor Foundry CLI](https://github.com/sh00r3k/harbor-foundry-cli) | `uvx harbor-foundry lint ./tasks/my-task` | Python stdlib-only 12-gate linter, air-gapped `--network none` verifier and blind `Pass@k` calibrator. The 10-test suite verifies that editing a certified task blocks packaging. |
| [Git Worktree Agent Queue (MCP)](https://github.com/sh00r3k/git-worktree-agent-queue) | `uvx git-worktree-agent-queue` | Official MCP Registry stdio server (`io.github.sh00r3k/git-worktree-agent-queue`) exposing local SQLite task triage, lease recovery and single-tick dispatch. |
| [Git Worktree Agent Queue (CLI)](https://github.com/sh00r3k/git-worktree-agent-queue) | `uvx --from git-worktree-agent-queue wtq --help` | Local SQLite WAL dispatcher giving every coding-agent run an isolated Git worktree (`430+` dogfooded runs across `160+` tasks; 94 offline tests). |

### Live production & RLVR benchmark dataset

- **[openpromt.com](https://openpromt.com/en/tools/)** — Live zero-signup developer and AI security utilities: 28 browser, REST (`/api/v1/tools`) and MCP (`/api/mcp`) checks including local client-side secret/PII scanners with zero network transmission, backed by a 417-case regression suite (`F1 = 1.00`) and live LLM API / GPU / VPS pricing trackers.
- **[Harbor enterprise RL samples](https://github.com/sh00r3k/harbor-enterprise-rl-samples) & [Hugging Face RLVR datasets](https://huggingface.co/datasets/sh00r3k/python-comparison-repair)** ([hub profile](https://huggingface.co/sh00r3k)) — Four air-gapped Harbor 1.3 environments in C#/.NET 10 and Go (including a 45.6k-LOC `LiteDB` MVCC/WAL read-view bug, ACL inheritance, single-flight token refresh and cache invalidation) paired with reproducible single-GPU GRPO/DAPO repair splits on the Hugging Face Hub.

### More verified checkouts

| Project | What you can verify in the checkout |
| --- | --- |
| [ultraQA](https://github.com/sh00r3k/ultraqa) | A bounded QA sweep compares observations with spec passages. Its 72 test cases run without a model gateway or a live application. |
| [Payments Service](https://github.com/sh00r3k/payments-service) | A transactional outbox and processing leases separate charge settlement from webhook delivery. There are 27 offline tests and a Compose check for dead-letter replay. |
| [AetherBPM](https://github.com/sh00r3k/aether-bpm-dotnet) | Sixteen .NET 10 projects implement tenant-scoped workflows, snapshot transactions and a hash-chained audit ledger. The solution restores with external package sources disabled. |

### Archived / reference monoliths

Earlier multi-package application monoliths kept as architecture references rather than installable tools: [Specker](https://github.com/sh00r3k/specker) (14-package agent orchestration workspace), [Agent Bakery](https://github.com/sh00r3k/agent-bakery) (shared runtime components) and [UltraHelpdesk](https://github.com/sh00r3k/ultrahelpdesk) (support workflow suite), alongside two smaller prototypes: [voice-agent](https://github.com/sh00r3k/voice-agent) and [ai-signal-digest](https://github.com/sh00r3k/ai-signal-digest).

## Selected Upstream Contributions

- Added contract interaction to TonVL. [Merged pull request #1](https://github.com/sch1z0o/TonVL/pull/1)
- Added caching to the TonVL rank endpoint. [Merged pull request #11](https://github.com/sch1z0o/TonVL/pull/11)
