# Sagnik Chakraborty

Agentic AI Engineer. I build production LLM agent systems: orchestration harnesses, tool calling, failure recovery, agent memory, evals and multilingual voice for Indic languages. I have shipped production LLM systems since 2025, after 7+ years of backend engineering at Amazon, Dremio, BeepKart and Walmart Global Tech.

**Open to** Agentic AI and AI Engineer roles · available now · based in Bengaluru, India, and open to relocation with visa sponsorship

## Production work

**Reliance Intelligence (Jio) · JioBharatIQ, a multilingual AI assistant · Mar–Nov 2026 (contract)**, on the agentic orchestration team. Closed source.

- **Deterministic fast path in the orchestrator:** app-action taps run their bound tool with no LLM call, in about 1–2 s instead of 20–90 s, behind a circuit-breaker fallback and a feature flag.
- **Agent reliability:** a forced fallback answer where 61% of tool-failure turns had been silent; a maps tool's payload cut about 100×, from ~271K to ~3K tokens; a safety net so voice mode never goes silent.
- **Multilingual voice output:** one streamed model call split into a spoken and an on-screen answer, across Indic languages and code-mixed English.
- **Agent evals and model selection:** a ~1,000-case multilingual golden set scored with LLM-as-a-judge plus skill-routing and tool-calling accuracy, intent classification for query-complexity routing, per-language model evals, and latency and quality benchmarks that informed the production model migration.
- **LLMOps:** per-query cost attribution on every LLM gateway call, which fixed a ~2.2× token under-count on tool turns; orchestrator observability with distributed tracing and AI monitoring.

## Featured project: IntelliDocs

<a href="https://github.com/sagnik31/IntelliDocs"><img src="https://github.com/sagnik31/IntelliDocs/raw/main/docs/images/intellidocs-demo.gif" width="600" alt="IntelliDocs reading a synthetic lab report, checking it, and highlighting the cited line of a value"></a>

Document AI where models read and code decides. A LangGraph workflow reads medical and finance documents with a 4B vision-language model and checks every value in code. A tool-calling agent answers questions, and code checks every number against the line it cites before showing it. It runs small local models on purpose: if the guardrails make a 4B model safe, they hold for a stronger one.

- **Durable agent runs:** a LangGraph graph with Postgres checkpoints, a leased job queue, model fallback with a circuit breaker, and every step stored and replayable.
- **Deterministic guardrails:** structured outputs, derived values, flags and every page built by code, and human-in-the-loop review when a value can't be traced.
- **Citation grounding and MCP:** the tool-calling chat shows no answer until code finds each number on the line it cites; an MCP server gives outside clients the same read-only tools through the API, so permissions and the audit log cover every call.
- **Evals:** fault-injection evals gated in CI, a record-and-replay harness, and live evals with Wilson intervals, LLM-as-a-judge and prompt-injection tests.

**Results** on synthetic data ([all results](https://github.com/sagnik31/IntelliDocs/blob/main/docs/eval-results.md)): the checks catch 98% of 1,503 injected faults, and the chat has never shown a wrong value in a live run (152 of 152 questions in the latest runs).

## Focus areas

- Agent orchestration and custom harness design, tool/function calling, MCP
- Multimodal and multilingual voice agents (Indic languages and code-mixed English)
- RAG and embeddings: RAG over vector databases (Qdrant, Pinecone) in production; embedding-based routing and ranking in these repos
- Agent evaluation: golden datasets, LLM-as-a-judge, model benchmarking
- LLMOps: LLM gateways, cost attribution, latency, observability

**In these repos:** Python, Go, FastAPI, LangGraph, Ollama, MCP, PostgreSQL, OpenTelemetry, React, TypeScript · **In production work:** Google ADK, LangChain, Langfuse, Qdrant, Pinecone, Java, GCP, AWS, Kubernetes

**How I build:** with AI coding agents (Claude Code), held to architecture decision records, tests and eval gates that I design.

## Other projects

- **[Word Hunt](https://github.com/sagnik31/word-hunt)**: a daily word game where each guess is ranked by GloVe embedding similarity across 31,000 words ([play it](https://sagnik31.github.io/word-hunt/); the free-tier server can take a minute to wake). Its clues come from a generator–verifier loop of small local models (Qwen and Gemma on Ollama) grounded in WordNet: a second model fact-checks each set and plays the game from the clues alone, and a set that fails goes back to the writer with what failed. 187 of 200 clue sets passed every check. Built with FastAPI and vanilla JS, with tests guarding the scoring and word-list rules.
- **[Focus Lock](https://github.com/sagnik31/focus-lock)**: systems and security engineering in Go. A Windows app and website blocker that keeps a focus session in force even if you close the window, kill the process or change the clock. An elevated enforcer restarts itself every minute, the config is HMAC-signed, and one pure policy function lets a running session get stricter but never weaker. Built with Go and React (TypeScript) on Wails, with weekly signed releases.

## Open-source contributions

**Apache Arrow, Gandiva (C++)**: 14 commits merged upstream, 2020–2021 ([view all](https://github.com/apache/arrow/commits?author=sgnkc)). While at Dremio, I implemented and fixed SQL functions in Gandiva, Arrow's LLVM-based expression compiler: string functions, `round()` across numeric types, bitwise operations, dates and casts, and a nightly-build fix. These were contributed from my former work account, [@sgnkc](https://github.com/sgnkc), which I no longer have access to.

<details>
<summary>Each change, with its commit</summary>

- **String functions:** `trim`, `ltrim`, `rtrim`, `btrim`, and `concat()` for up to 10 arguments ([ARROW-9099](https://github.com/apache/arrow/commit/4b8cbee11735d7a97a6150938fbee8fba95d8d9e), [ARROW-9328](https://github.com/apache/arrow/commit/baf20948d0057b1390366e6e08f4c05fe8aaafc2), [ARROW-10050](https://github.com/apache/arrow/commit/3fae71b10c420f7a12b73d71fe29968c4b9ce8e5))
- **Math:** `round()` for integers, longs, floats, doubles and decimals, including a single-argument form ([ARROW-9640](https://github.com/apache/arrow/commit/c5fa23ea0e15abe47b35524fa6a79c7b8c160fa0), [ARROW-9641](https://github.com/apache/arrow/commit/3f3b60412fc53598c84280b3fd16317546b9f22f), [ARROW-10234](https://github.com/apache/arrow/commit/8bbfdc42f529bcef80b31cbe2373f0132249f610), [ARROW-10310](https://github.com/apache/arrow/commit/6ad24c2ae89a9b57ffca74d5f8ccfb1ee6c3d20c), [ARROW-11614](https://github.com/apache/arrow/commit/3a0eafa979f3cba9daa1bc477ee923b75766da3a))
- **Bitwise operations:** `bitwise_and()`, `bitwise_or()` and `bitwise_not()` ([ARROW-9607](https://github.com/apache/arrow/commit/52cb9cb19da4f0b52801f84757d37c8281165e85))
- **Dates, times and casts:** `castTIMESTAMP(int64)`, a bool-to-varchar cast, and a month-end fix for `timestampdiff()` ([ARROW-9795](https://github.com/apache/arrow/commit/52e2c75329470ad0c77dea5e39f486927b0d1ba4), [ARROW-10895](https://github.com/apache/arrow/commit/9d86440946b8b07e03abb94fad2da278affae08f), [ARROW-9501](https://github.com/apache/arrow/commit/423d5e71cfbe3159349b2852650ffa51a507a78c))
- **Build:** fixed a `signbit` compilation failure in the Ubuntu nightly build ([ARROW-11639](https://github.com/apache/arrow/commit/aeb6c04ebf12e441b31e860d70e083ed61adea49))

</details>

## Contact

sagnik31@gmail.com · [LinkedIn](https://www.linkedin.com/in/chakraborty-sagnik)
