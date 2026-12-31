# Jimmy — AI Agent & Full-Stack Engineer

### Top contributor @ [assistant-ui](https://github.com/assistant-ui/assistant-ui) (13.7k★) · Production Agent Infrastructure, Reliability & Full-Stack Delivery

I build deterministic execution layers around LLMs and ship reliability fixes into production agent frameworks — malformed-state hardening, durable recovery, policy gates, and red-green regression tests.

**Contact:** [hongpengxiao2@gmail.com](mailto:hongpengxiao2@gmail.com) · Guangzhou, China (remote worldwide)

## Featured Production Projects

- **[MutaGate](https://github.com/jimmyallinai/mutagate)** (`TypeScript · Compiler AST · Mutation Testing · MCP`) — Anti-Reward-Hacking Gate for AI coding agents: catches deleted/weakened assertions, empty `catch {}`, `test.skip`, `as any`, self-module mocks, and happy-path-only tests via diff-scoped mutation testing (6/6 AI cheats caught vs. 0/6 in normal CI). Ships as CLI, GitHub Action, and stdio MCP Server.
- **[RevPilot AI](https://github.com/jimmyallinai/revpilot-ai)** (`TypeScript · Fastify · React · SQLite WAL`) — Production AI Lead Follow-Up Engine for B2B agencies: `BEGIN IMMEDIATE` 12-concurrent zero-duplicate ingestion, Durable Outbox with asymmetric recovery (Resend `Idempotency-Key` vs. SMTP `UNCERTAIN` human-verification lock), HITL approval gate, instant inbound-reply sequence `CANCEL` circuit-breaker, SHA-256 hash-chained audit log, and built-in adversarial Eval suite.
- **[OrbitOps](https://github.com/jimmyallinai/orbitops)** (`TypeScript · Playwright · SQLite WAL`) — Durable Browser Execution Runtime & Call-Intent Firewall: step-level crash-safe checkpoints (verified zero replay), DOM indirect prompt-injection quarantine firewall, SHA-256 Call-Intent parameter tamper blocking (`INTENT_HASH_MISMATCH`), and `UNCERTAIN` timeout locking.
- **[LifeDB](https://github.com/jimmyallinai/lifedb)** (`Python · SQLite FTS5 · MCP`) — Local-first personal context-engineering infrastructure: multi-platform data ingestion, three-count reconciliation & cleaning gates (`exit 1` on drift), four-table physical separation, and a strict read-only (`?mode=ro`) MCP server.
- **[llm-relay-verifier](https://github.com/jimmyallinai/llm-relay-verifier)** (`Python · Zero Dependencies`) — 10-dimension statistical LLM API relay auditor: detects silent model substitution, billing inflation, fake SSE streaming, and 5–15% mixed routing using JSD, RBF-MMD, sequential e-values ($\alpha \le 0.01$), and Holm-Bonferroni FWER control.

## Upstream Open-Source Contributions

Merged reliability fixes in production agent frameworks and developer tools — failure modes that only show up under real workloads:

- **assistant-ui** (AI chat UI) — [cmdfold command-role classification](https://github.com/assistant-ui/assistant-ui/pull/11517) · [ACP malformed-state hardening](https://github.com/assistant-ui/assistant-ui/pull/11546) · [markdown math-closer tokenization](https://github.com/assistant-ui/assistant-ui/pull/11510)
- **pipenv** (PyPA) — [disjoint platform pins in requirements markers](https://github.com/pypa/pipenv/pull/6952) · [protect packages selectable by combined dependency groups](https://github.com/pypa/pipenv/pull/6933)
- **deer-flow** (ByteDance SuperAgent) — [ignore late terminal failure from replaced sandbox box](https://github.com/bytedance/deer-flow/pull/8621) · [render current todos after state edits](https://github.com/bytedance/deer-flow/pull/8171)
- **haystack** (LLM orchestration) — [clear error on DocumentJoiner weight mismatch](https://github.com/deepset-ai/haystack/pull/14376)
- **omlx** (Apple Silicon LLM inference) — [Mistral reasoning inside grammar-constrained output](https://github.com/jundot/omlx/pull/6785)
- **harness-sdk** (AWS Strands) — [restrict GPT-6 models to supported reasoning efforts](https://github.com/strands-agents/harness-sdk/pull/6696)
- **crewAI** — [treat non-UTF-8 token/cache files as unreadable](https://github.com/crewAIInc/crewAI/pull/10479)
- **opencode** — [surface clipboard read errors on Ctrl+V](https://github.com/anomalyco/opencode/pull/61094)
