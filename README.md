# Hi, I'm Isaac Oresanya

I'm an applied AI engineer based in Nigeria (UTC+1). I build AI applications and agents in Python with code-level guardrails, quote verification and evaluation suites. Before this I spent three years in remote data reporting and operations for a US education company, which is where I got careful about checking outputs before anything goes out.

## What I've built

- **[Support and order-ops agent](https://github.com/TheDataIsaac/support-ops-agent)** handles support webhooks with a hand-written Python tool-calling loop, plain-Python policy guardrails, SQLite-locked human approval gates, webhook idempotency and JSON Lines traces. Passed 15 of 15 action-level evals with 0 unauthorized writes. ([Write-up](https://explainthedata.substack.com/p/just-do-the-refund-already) · [Case page](https://isaacjoresanya.com/work/support-ops-agent/))
- **[Privacy policy checker](https://github.com/TheDataIsaac/privacy-policy-checker)** reads company privacy policies and checks eight GDPR Article 13 disclosures with word-for-word Python quote checks, a URL allowlist against prompt injection and an MCP server. Matched 73 of 80 reference labels (91% vs 75% baseline) and blocked all exfiltration attempts. ([Write-up](https://explainthedata.substack.com/p/good-luck-finding-the-privacy-policy) · [Case page](https://isaacjoresanya.com/work/privacy-policy-checker/))
- **[What Would Isaac Say?](https://github.com/TheDataIsaac/what-would-isaac-say)** answers questions from 60 of my newsletter posts and reviews a reader's dashboard or report. Plain code checks every quote against the original text, and the assistant refuses rather than guesses. Built with LangGraph, FastAPI, Chroma and Langfuse tracing, live at [ask.isaacjoresanya.com](https://ask.isaacjoresanya.com).
- **[Job extraction pipeline](https://github.com/TheDataIsaac/job-extraction-pipeline)** turns messy job postings and careers pages into typed Pydantic records with quote verification and Batch API support. Scored 47 of 50 on remote type and 46 of 48 on location eligibility in a 50-posting evaluation.
- **[Hybrid search](https://github.com/TheDataIsaac/hybrid-search)** combines BM25 keyword search and local embeddings with reciprocal rank fusion over 144 freeCodeCamp lessons, returning cited RAG answers.

These are independent projects, not production systems with paying users.

## Open source

- **[UK AISI Inspect AI (PR #7393)](https://github.com/UKGovernmentBEIS/inspect_ai/pull/7393)** fixed `krippendorff_alpha()` so `NaN` ratings and custom `to_float` abstentions are omitted as missing values instead of silently corrupting nominal, ordinal and interval agreement scores, with 17 regression tests merged into `main`.

## What I use

- Python, FastAPI, Pydantic, SQLite
- OpenAI and Anthropic APIs, hand-written tool loops, LangGraph, MCP
- Evals, guardrails, Langfuse tracing, Batch API
- Embeddings, BM25, Chroma, RAG
- Docker, SQL, Git, Cloudflare Workers

## Earlier data work

From January 2024 to November 2026 I did paid reporting, data operations and data quality work. That background is on the [portfolio's data page](https://isaacjoresanya.com/data-work/), and older scraping and analysis projects stay in my repositories.

## Writing

I write [Explain the Data](https://explainthedata.substack.com/), a newsletter about data work and the AI projects I build.

## Find me

- [Portfolio](https://isaacjoresanya.com/)
- [LinkedIn](https://www.linkedin.com/in/isaac-oresanya)
- [Medium](https://medium.com/@thedataisaac)
- isaacjoresanya@gmail.com

I'm available for remote AI work.
