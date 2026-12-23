# Jimmy

Agent engineer — I build personal-agent infrastructure and fix reliability bugs in production agent frameworks.

**Focus:** agent engineering · eval & verification · context engineering · reliability under dirty data

## Live demos

- **[AI-Native B2B CRM](https://jimmyallinai.github.io/ai-native-b2b-crm-demo/)** — interactive demo: one source of truth for client facts, approval-gated client-facing actions, follow-up automation. ([repo](https://github.com/jimmyallinai/ai-native-b2b-crm-demo))
- **[Cloud Browser Agent Hub](https://jimmyallinai.github.io/cloud-browser-agent-hub-demo/)** — interactive demo: autonomous cloud-browser agents with multi-agent operations and human approval gates. ([repo](https://github.com/jimmyallinai/cloud-browser-agent-hub-demo))

## Projects

- **[LifeDB](https://github.com/jimmyallinai/lifedb)** — personal context-engineering infrastructure: multi-platform data ingestion, three-count reconciliation & cleaning gates, local SQLite + FTS5 storage, and a stateless read-only MCP layer that feeds agents accurate, private context.
- **[llm-relay-verifier](https://github.com/jimmyallinai/llm-relay-verifier)** — zero-dependency LLM API relay auditor: multi-dimensional model fingerprinting, randomized anti-memorization quizzes, SSE stream verification, and token-billing reconciliation for OpenAI/Anthropic-compatible endpoints.

## Upstream contributions

Merged reliability fixes in production agent frameworks and developer tools — failure modes that only show up under real workloads: malformed-state hardening, stream recovery, run-state consistency, dependency-resolution semantics, sandbox lifecycle. Every fix ships with red-green regression tests.

- **assistant-ui** (AI chat UI) — [cmdfold command-role classification](https://github.com/assistant-ui/assistant-ui/pull/11517) · [ACP malformed-state hardening](https://github.com/assistant-ui/assistant-ui/pull/11546) · [markdown math-closer tokenization](https://github.com/assistant-ui/assistant-ui/pull/11510)
- **pipenv** (PyPA) — [disjoint platform pins in requirements markers](https://github.com/pypa/pipenv/pull/6952) · [protect packages selectable by combined dependency groups](https://github.com/pypa/pipenv/pull/6933)
- **deer-flow** (ByteDance SuperAgent) — [ignore late terminal failure from replaced sandbox box](https://github.com/bytedance/deer-flow/pull/8621) · [render current todos after state edits](https://github.com/bytedance/deer-flow/pull/8171)
- **haystack** (LLM orchestration) — [clear error on DocumentJoiner weight mismatch](https://github.com/deepset-ai/haystack/pull/14376)
- **omlx** (Apple Silicon LLM inference) — [Mistral reasoning inside grammar-constrained output](https://github.com/jundot/omlx/pull/6785)
- **harness-sdk** (AWS Strands) — [restrict GPT-6 models to supported reasoning efforts](https://github.com/strands-agents/harness-sdk/pull/6696)
- **crewAI** — [treat non-UTF-8 token/cache files as unreadable](https://github.com/crewAIInc/crewAI/pull/10479)
- **opencode** — [surface clipboard read errors on Ctrl+V](https://github.com/anomalyco/opencode/pull/61094)

Guangzhou · Biopharmaceuticals background, building toward AI systems work.
