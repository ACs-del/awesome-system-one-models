# Awesome System One & Typed AI Decision Models [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of **System One decision models**, **typed classification/routing APIs**, **open-weight alternatives**, **benchmarks**, **MCP servers**, and **workflow templates**.

Unlike autoregressive chat LLMs that emit free-form prose token-by-token, System One decision models evaluate shared `state` (text, JSON, or images) against typed questions (`choice`, `score`, `noul` / predicates, and `box`) in a single forward pass with calibrated probabilities and **$0 output-token billing**.

---

## Contents

- [Hosted System One & Decision APIs](#hosted-system-one--decision-apis)
- [Open-Weight System One Models](#open-weight-system-one-models)
- [API Gateways & Playgrounds](#api-gateways--playgrounds)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [MCP Servers, SDKs & Agent Guardrails](#mcp-servers-sdks--agent-guardrails)
- [Workflow Templates (Dify, n8n, LangChain)](#workflow-templates-dify-n8n-langchain)
- [Comparisons & Guides](#comparisons--guides)

---

## Hosted System One & Decision APIs

- **[TypeSafe Jev (`jev-1.13` / `jev-1.14`)](https://typesafe.ai)** — Pioneer hosted System One model (`POST /v1/systemone`). Supports `choice` (up to 255 labels), `score` (ordinal rubric), `noul` (calibrated yes/no probability), plus experimental `box` UI bounding-box grounding and 262k context in `jev-1.14` (`jev-preview`). Listed at `$0.042 / 1M` input tokens with free output.
- **[OpenAI Decisions API (`gpt-6-luna`)](https://openai.com/index/devday-2026-recap/)** — OpenAI's Public Beta decision endpoint (`POST /v1/decisions`), evaluating up to 400 `predicates`, `choices`, or `rubrics` per request over text, JSON, conversation history, and hosted images at `$0.10 / 1M` input tokens and `$0` output. ([Jev vs OpenAI Decisions breakdown](https://jevmodel.org/openai-decisions-api/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one))

## Open-Weight System One Models

- **[Laya](https://github.com/NandhaKishorM/laya)** — Apache-2.0 open-weight System One model from Convai Innovations implementing the `choice` / `score` / `noul` interface for local inference. ([Jev vs Laya](https://jevmodel.org/jev-vs-laya/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one))
- **[Imajev-4B](https://github.com/mohit67890/imajev)** — Apache-2.0 Qwen3.5-4B decision model supporting text and image inputs. ([Jev vs Imajev-4B](https://jevmodel.org/jev-vs-imajev/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one))
- **[Decider-4B](https://github.com/Mapika/decider)** — Apache-2.0 Qwen3.5-4B rebuild trained for typed decision heads.
- **[Quyet-1.0-Large](https://huggingface.co/chinhnc/Quyet-1.0-Large)** — Apache-2.0 Gemma-4-31B open-weight model ranked near the top on JevBench v1.6.1 Capability.
- **[Cloudflare Clef & Clef-Flash](https://huggingface.co/Cloudflare/clef)** — Open decision models from Cloudflare (27B Clef and lightweight Clef-Flash).
- **[Perplexity Decider v1.1](https://huggingface.co/perplexity-ai/pplx-decider-v1-27b)** — Qwen3.8-27B open-weights decision model for high-accuracy routing.
- **[SemIf](https://github.com/TheoLeeCJ/SemIf)** — MIT-licensed logit reader for structured classification and LLM-as-a-judge tasks.
- **[Winnow](https://github.com/EldanRing/winnow-inference)** — Local 12B GGUF runtime supporting typed decisions alongside chat and vision.
- **[LiquidAI d1-3B](https://huggingface.co/LiquidAI/d1-3B)** — Compact 3B open decision model evaluated on Decision Index.
- **[JevK5](https://github.com/allebee/jevk5)** & **[Cygnet](https://github.com/blockbrain-ai/cygnet-recipe)** — Distilled 4B and frozen Gemma 4 12B single-token decision recipes.

## API Gateways & Playgrounds

- **[JevModel.org](https://jevmodel.org/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)** — Interactive [Jev Playground](https://jevmodel.org/playground/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one), [Batch CSV/JSONL evaluator](https://jevmodel.org/batch/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one), drop-in `POST /v1/systemone` endpoint, and remote MCP server (`https://jevmodel.org/mcp`). Grants 100k free tokens on sign-in + 3 free Jev 1.14 vision runs; supports permanent credit packs from `$9.90` (and `¥49` WeChat Pay for China developers).
- **[OpenRouter Decisions API](https://openrouter.ai/docs/api/api-reference/alphadecisions/submit-a-decisions-questions-and-answers-request)** — Routes `typesafe/jev-1.13` via `POST /api/alpha/decisions` or `/api/v1/systemone`.
- **[Vercel AI Gateway](https://jevmodel.org/jev-vercel-ai-gateway/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)** — Call `typesafe-ai/jev` using `experimental_evaluate` in the Vercel AI SDK.

## Benchmarks & Evaluation

- **[JevBench Methodology & Reproducible Harness](https://jevmodel.org/benchmarks/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)** — Explanation of JevBench v1.6.1 (Capability & Calibration metrics), Python evaluation harness, and comparisons against DeepSeek, Qwen fine-tunes, and o3-mini.
- **[JevBench Leaderboard Explained](https://jevmodel.org/jevbench/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)** — Breakdown of 95+ evaluated decision systems across 842 labeled decisions.

## MCP Servers, SDKs & Agent Guardrails

- **[jev-mcp-starter](https://github.com/ACs-del/jev-mcp-starter)** — Zero-dependency Python & TypeScript clients, one-command Remote HTTP MCP server config for Claude Code / Cursor / Cline (`https://jevmodel.org/mcp`), and runnable 80/20 hybrid router + destructive-command guardrail examples.
- **[TypeSafe Official GitHub & SDKs](https://jevmodel.org/jev-github/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)** — Overview of `github.com/typesafe-ai` official SDKs and skills.
- **[Jev Agent Tools & SKILL.md](https://jevmodel.org/agent-tools/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)** — Remote MCP tools (`jev_decide`, `jev_noul`, `jev_choice`, `jev_score`) plus downloadable `SKILL.md` for coding agents.

## Workflow Templates (Dify, n8n, LangChain)

- **[Dify Smart Router DSL & n8n Support Triage JSON](https://github.com/ACs-del/jev-mcp-starter/tree/main/workflows)** — Drop-in HTTP Request + `Idempotency-Key` templates for automated ticket routing and prompt-injection filtering.
- **[Jev with LangChain](https://jevmodel.org/jev-langchain/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)** — Pair `.with_structured_output()` and `.bind_tools()` with `/v1/systemone` routing and `/mcp` guardrails.
- **[中文低代码指南：Dify / Coze / n8n 接入 Jev](https://jevmodel.org/zh/jev-dify-coze-n8n/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)** — Chinese walkthrough for Dify, Coze (扣子), and n8n conditional routing.

## Comparisons & Guides

- [OpenAI Decisions API (`gpt-6-luna`) vs TypeSafe Jev](https://jevmodel.org/openai-decisions-api/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one) ([中文对比版](https://jevmodel.org/zh/openai-decisions-api/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one))
- [Jev Pricing & Cost Calculator ($0.042/1M vs OpenAI & LLMs)](https://jevmodel.org/jev-pricing/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)
- [All Jev Alternatives Ranked](https://jevmodel.org/jev-alternatives/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)
- [Jev vs DeepSeek 80/20 Hybrid Routing (中文)](https://jevmodel.org/zh/jev-vs-deepseek/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)
- [Jev Full Chinese Guide Hub (中文教程汇总)](https://jevmodel.org/zh/guides/?utm_source=github&utm_medium=repo&utm_campaign=awesome_system_one)

## Contributing

Contributions are welcome! Please open a PR with new open-weight System One models, reproducible decision benchmarks, or workflow integrations.

## License

MIT
