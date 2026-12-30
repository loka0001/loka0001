# Hi, I'm Malek 👋

I build and test AI systems: LLM agents, retrieval (RAG) and the evaluations that tell you whether they work. A lot of my work is in Arabic and English. I also write Go and Python backends and data pipelines.

Most of what I do is in other people's code: **65 merged pull requests in 31 open-source projects** (December 2026), from Hugging Face and Tencent to databases and ERP tools. I find a real bug, reproduce it, fix it with a test, and get it merged.

## What I work on

- **LLM evaluation:** judges, golden suites, release gates, answer-quality scoring
- **Agents and RAG:** tool calling, multi-agent workflows, hybrid retrieval, token budgets
- **Arabic NLP:** Arabic and Arabizi text, Eastern Arabic numerals, encoding bugs
- **Backend and data:** FastAPI, Go concurrency, idempotent ETL, data contracts

## Featured projects

**Live demos:** [3D depth studio](https://loka0001.github.io/depth-anything-v2-3d-studio/) · [post-op triage](https://medical-agentic-rag.vercel.app) · [when should search stay quiet?](https://loka0001.github.io/when-to-abstain/)

| Project | What it is |
|---|---|
| [agent-eval-gate](https://github.com/loka0001/agent-eval-gate) | Release gate for tool-calling agents in Arabic and English business workflows: 126 bilingual scenarios and a SHIP/BLOCK verdict |
| [mobile-use-context-audit](https://github.com/loka0001/mobile-use-context-audit) | Two context bugs in an Android agent, and a 64% smaller UI hierarchy measured on 608 real screens |
| [githits-version-facts](https://github.com/loka0001/githits-version-facts) | Answer-quality suite for coding agents: 70 version-pinned facts checked against real releases |
| [helixdb-text-index-backfill](https://github.com/loka0001/helixdb-text-index-backfill) | Per-stage cost of a full-text index backfill in HelixDB, with bit-exact parity checks |
| [zatca-csr-arabic-text](https://github.com/loka0001/zatca-csr-arabic-text) | Arabic text breaks inside Saudi e-invoicing certificate requests while the signature stays valid: reproduction and fix |
| [Medical-Agentic-RAG](https://github.com/loka0001/Medical-Agentic-RAG) | Multi-agent post-operative triage support that keeps a doctor in the loop ([demo](https://medical-agentic-rag.vercel.app)) |
| [depth-anything-v2-3d-studio](https://github.com/loka0001/depth-anything-v2-3d-studio) | Photo to interactive 3D depth scene, computed entirely in the browser ([demo](https://loka0001.github.io/depth-anything-v2-3d-studio/)) |
| [career-agent-v1](https://github.com/loka0001/career-agent-v1) | Commerce workspace for chat-first stores: shared inbox, catalog, orders and AI drafts, in Arabic and English |
| [dataflow-guard](https://github.com/loka0001/dataflow-guard) | Idempotent ETL with data-quality contracts and dead-letter quarantine |
| [Simple_Rag](https://github.com/loka0001/Simple_Rag) | Arabic and English RAG with local models: hybrid search, reranking and a reasoning trace |

## Selected open-source contributions (merged)

- **[huggingface/Repo2RLEnv](https://github.com/huggingface/Repo2RLEnv/pull/394):** keep unittest results of tests that print output
- **[Tencent/AngelSlim](https://github.com/Tencent/AngelSlim/pull/445):** stop adding a second BOS token to chat-templated text
- **[comet-ml/opik](https://github.com/comet-ml/opik/pull/10101):** keep LangChain root trace metadata
- **[ArcadeData/arcadedb](https://github.com/ArcadeData/arcadedb/pull/16234):** range index seeks and ORDER BY elision on edge indexes in OpenCypher
- **[trustgraph-ai/trustgraph](https://github.com/trustgraph-ai/trustgraph/pulls?q=is%3Apr+author%3Aloka0001+is%3Amerged):** 21 merged PRs, including configurable timeouts, SPARQL row limits, upload accounting
- **[dentalpin/dentalpin](https://github.com/dentalpin/dentalpin/pulls?q=is%3Apr+author%3Aloka0001+is%3Amerged):** 6 merged PRs: transactional rollback, email delivery state, file import
- **[frappe/frappe-ui](https://github.com/frappe/frappe-ui/pull/1415):** match nav items on route and params
- **[obss/sahi](https://github.com/obss/sahi/pull/1616):** handle empty box batches in `shift_bboxes`
- **[zjunlp/EasyEdit](https://github.com/zjunlp/EasyEdit/pull/729):** judge replies such as "A: CORRECT" were counted as incorrect
- **[MigoXLab/dingo](https://github.com/MigoXLab/dingo/pull/583):** recognize Arabic and full-width punctuation
- **[nebius/soperator](https://github.com/nebius/soperator/pull/3408), [uriyyo/fastapi-pagination](https://github.com/uriyyo/fastapi-pagination/pull/2182), [alvarobartt/hf-mem](https://github.com/alvarobartt/hf-mem/pull/136), [open-compass/AgentCompass](https://github.com/open-compass/AgentCompass/pull/560)** and more

[All my merged pull requests →](https://github.com/pulls?q=is%3Apr+author%3Aloka0001+is%3Amerged+-user%3Aloka0001)

## Tools

`Python` · `Go` · `TypeScript` · `C` · `FastAPI` · `Pydantic` · `LangChain` · `Transformers` · `Ollama` · `PostgreSQL` · `SQLite` · `Docker` · `GitHub Actions`
