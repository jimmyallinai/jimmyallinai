# Jimmy — Agent Engineer for Hire

### Top contributor @ [assistant-ui](https://github.com/assistant-ui/assistant-ui) (13.7k★) · Available for custom AI chat UI, agent integration & production bug fixes

I ship reliability fixes into production agent frameworks — malformed-state hardening, stream recovery, dependency-resolution semantics — each with red-green regression tests. If your product runs on assistant-ui or a similar agent stack and you need it customized, integrated, or debugged at source level, I can deliver directly.

**Hire me:** [hongpengxiao2@gmail.com](mailto:hongpengxiao2@gmail.com) · [Upwork — hire me via Direct Contract](https://www.upwork.com/freelancers/~01fce134d239104852) · Guangzhou, remote worldwide

## Live demos

- **[AI-Native B2B CRM](https://jimmyallinai.github.io/ai-native-b2b-crm-demo/)** — interactive demo: one source of truth for client facts, approval-gated client-facing actions, follow-up automation. ([repo](https://github.com/jimmyallinai/ai-native-b2b-crm-demo))
- **[Cloud Browser Agent Hub](https://jimmyallinai.github.io/cloud-browser-agent-hub-demo/)** — interactive demo: autonomous cloud-browser agents with multi-agent operations and human approval gates. ([repo](https://github.com/jimmyallinai/cloud-browser-agent-hub-demo))

## What I can build for you

- Custom AI chat interfaces on assistant-ui: components, tool-call rendering, state handling under dirty data
- Agent backend integration: ACP / LangGraph / LangChain runtimes wired into your product
- Production bug fixes in open-source agent stacks, delivered as upstream-quality patches with tests
- Eval & verification tooling for LLM endpoints (see llm-relay-verifier below)

## Projects

- **[LifeDB](https://github.com/jimmyallinai/lifedb)** — personal context-engineering infrastructure: multi-platform data ingestion, three-count reconciliation & cleaning gates, local SQLite + FTS5 storage, and a stateless read-only MCP layer that feeds agents accurate, private context.
- **[llm-relay-verifier](https://github.com/jimmyallinai/llm-relay-verifier)** — zero-dependency LLM API relay auditor: multi-dimensional model fingerprinting, randomized anti-memorization quizzes, SSE stream verification, and token-billing reconciliation for OpenAI/Anthropic-compatible endpoints.

## Upstream contributions

Merged reliability fixes in production agent frameworks and developer tools — failure modes that only show up under real workloads.

- **assistant-ui** (AI chat UI) — [cmdfold command-role classification](https://github.com/assistant-ui/assistant-ui/pull/11517) · [ACP malformed-state hardening](https://github.com/assistant-ui/assistant-ui/pull/11546) · [markdown math-closer tokenization](https://github.com/assistant-ui/assistant-ui/pull/11510)
- **pipenv** (PyPA) — [disjoint platform pins in requirements markers](https://github.com/pypa/pipenv/pull/6952) · [protect packages selectable by combined dependency groups](https://github.com/pypa/pipenv/pull/6933)
- **deer-flow** (ByteDance SuperAgent) — [ignore late terminal failure from replaced sandbox box](https://github.com/bytedance/deer-flow/pull/8621) · [render current todos after state edits](https://github.com/bytedance/deer-flow/pull/8171)
- **haystack** (LLM orchestration) — [clear error on DocumentJoiner weight mismatch](https://github.com/deepset-ai/haystack/pull/14376)
- **omlx** (Apple Silicon LLM inference) — [Mistral reasoning inside grammar-constrained output](https://github.com/jundot/omlx/pull/6785)
- **harness-sdk** (AWS Strands) — [restrict GPT-6 models to supported reasoning efforts](https://github.com/strands-agents/harness-sdk/pull/6696)
- **crewAI** — [treat non-UTF-8 token/cache files as unreadable](https://github.com/crewAIInc/crewAI/pull/10479)
- **opencode** — [surface clipboard read errors on Ctrl+V](https://github.com/anomalyco/opencode/pull/61094)
