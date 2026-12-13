# Sagnik Chakraborty

Agentic AI Engineer based in Bengaluru, India. I build production LLM agent systems: orchestration harnesses, tool calling, failure recovery, agent memory, evals and multilingual voice for Indic languages. Previously at Reliance Jio (BharatIQ), Walmart Global Tech, Dremio and Amazon.

My main open-source project is **[IntelliDocs](https://github.com/sagnik31/IntelliDocs)**, an agentic document pipeline on small local models.

## Featured project: IntelliDocs

<a href="https://github.com/sagnik31/IntelliDocs"><img src="https://github.com/sagnik31/IntelliDocs/raw/main/docs/images/intellidocs-demo.gif" width="600" alt="IntelliDocs reading a synthetic lab report, checking it, and highlighting the cited line of a value"></a>

An agentic document pipeline on small local models (LangGraph, Ollama). It reads medical and finance documents with a 4B vision-language model, checks every value in code, files each one under the patient or vendor printed on it, and answers questions with every number cited to its line.

- **Durable agent runs:** a LangGraph graph with Postgres checkpoints, a leased job queue, model fallback with a circuit breaker, and every step stored and replayable.
- **Models read; code decides:** derived values, flags, routing to review and every page are built by code, never written by a model.
- **Tool-calling chat and an MCP server:** before an answer is shown, code checks that each number is on the line it cites.
- **Evals:** fault-injection evals gated in CI, and live evals with Wilson intervals, an LLM judge and prompt-injection tests.

**Results** on synthetic data ([all results](https://github.com/sagnik31/IntelliDocs/blob/main/docs/eval-results.md)): the checks catch 1471 of 1503 injected faults in the medical pack (97.9%, 95% CI 97.0%–98.5%; 2026-12-12), and the latest live run of the patient chat answered 67 of 67 questions with no wrong value shown (95% CI 94.6%–100%; 2026-12-13).

## Focus areas

- Agent orchestration and custom harness design, tool/function calling, MCP
- Multimodal and multilingual voice agents (Hindi, English, Hinglish)
- RAG, embeddings and vector databases (Qdrant, Pinecone)
- Agent evaluation: golden datasets, LLM-as-a-judge, model benchmarking
- LLMOps: LLM gateways, cost attribution, latency, observability

**Stack:** Python, FastAPI, LangGraph, LangChain, Google ADK, Java, Go, GCP, AWS, Kubernetes

## Other projects

- **[Word-Hunt](https://github.com/sagnik31/word-hunt)**: a daily word game where each guess is ranked by GloVe embedding similarity across 31,000 words ([play it](https://sagnik31.github.io/word-hunt/)). Its clues come from small local models (Qwen and Gemma on Ollama) grounded in WordNet: a second model fact-checks each set and plays the game from the clues alone, and a set that fails goes back to the writer with what failed. 187 of 200 clue sets passed every check. Built with FastAPI and vanilla JS, with tests guarding the scoring and word-list rules.
- **[Focus-Lock](https://github.com/sagnik31/focus-lock)**: a Windows app and website blocker that keeps a focus session in force even if you close the window, kill the process or change the clock. An elevated enforcer restarts itself every minute, the config is HMAC-signed, and one pure policy function lets a running session get stricter but never weaker. Built with Go and React (TypeScript) on Wails, with weekly signed releases.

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
