# Jimmy

Personal agent builder — context engineering, LLM eval/verification, and agent reliability under real workloads.

## What I build

- **[LifeDB](https://github.com/jimmyallinai/lifedb)** — personal context-engineering infrastructure: multi-platform data ingestion, three-count reconciliation & cleaning gates, local SQLite + FTS5 storage, and a stateless read-only MCP layer that feeds agents accurate, private context.
- **[llm-relay-verifier](https://github.com/jimmyallinai/llm-relay-verifier)** — zero-dependency LLM API relay auditor: multi-dimensional model fingerprinting, randomized anti-memorization quizzes, SSE stream verification, and token-billing reconciliation for OpenAI/Anthropic-compatible endpoints.
- **Open-source reliability fixes** — merged PRs in production agent frameworks, focused on failure modes that only show up under real workloads: stream recovery, run-state consistency, telemetry correctness, sandbox lifecycle.

## Merged upstream contributions

- [assistant-ui #10962](https://github.com/assistant-ui/assistant-ui/pull/10962) — keep in-transit sends through history prepends
- [assistant-ui #11299](https://github.com/assistant-ui/assistant-ui/pull/11299) — reject malformed heartbeat intervals on listed thread runs
- [crewAI #10479](https://github.com/crewAIInc/crewAI/pull/10479) — treat non-UTF-8 token and cache files as unreadable (self-found, self-filed)
- [deer-flow #8171](https://github.com/bytedance/deer-flow/pull/8171) — render current todos when state was edited after write_todos
- [deer-flow #8621](https://github.com/bytedance/deer-flow/pull/8621) — ignore late terminal failure from replaced BoxLite box
- [deer-flow #8723](https://github.com/bytedance/deer-flow/pull/8723) — relax blocking_io TLS context count in tests
- [harness-sdk #6696](https://github.com/strands-agents/harness-sdk/pull/6696) — restrict OpenAI GPT-6 models to supported reasoning efforts
- [opencode #61094](https://github.com/anomalyco/opencode/pull/61094) — surface an error when Ctrl+V can't read the clipboard
- [blurt #21](https://github.com/QuantiusBenignus/blurt/pull/21) — accept absolute and script paths for the wsi location

## Focus

Agent engineering · Eval & verification · Context engineering · Reliability under dirty data

Guangzhou · Biopharmaceuticals background, building toward AI systems work.
