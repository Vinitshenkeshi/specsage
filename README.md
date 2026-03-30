# specsage

**Agentic RAG over the IETF RFC archive - with grounded citations and an evaluation harness that actually measures them.**

Ask questions about HTTP, TLS, QUIC, DNS, OAuth, email, TCP/IP and more. Answers stream in with inline [n] citations that resolve to exact RFC sections - and every quality claim in this README is produced by a committed, re-runnable eval (specsage eval), not vibes.

> Most portfolio RAG projects ship a retriever, an LLM call, and zero measurement. The point of this one is the measurement: per-stage retrieval metrics, citation-validity checking, deterministic groundedness scoring, and refusal accuracy on out-of-scope questions.

![specsage answering a QUIC connection-migration question with streamed tokens and section-level citations](docs/img/demo.gif)

*Live demo: the agent rewrites the question into targeted queries, streams the answer, and every [n] chip resolves to a scored, linked RFC section.*

## What it does

- **Hybrid retrieval** over 188 RFCs (15,196 section-anchored chunks): dense vectors (BGE-small via ONNX) in Qdrant + BM25 keyword search, merged with reciprocal-rank fusion, then reordered by a local cross-encoder reranker.
- **Agentic query handling**: an LLM rewrites/decomposes your question into up to 3 targeted search queries (comparison questions retrieve both sides).
- **Grounded generation with a citation contract**: the LLM must cite context blocks inline as [n]. Markers are verified post-generation - a fabricated citation is stripped and counted, never shown as real.
- **Out-of-scope guardrail**: if the best reranked retrieval score is below threshold, specsage refuses instead of free-associating.
- **Streaming UI**: a minimal RFC-memo-styled chat with live tokens, citation chips, and a per-answer sources panel.
- **Runs 100% local with no API key**: Ollama (llama3.1:8b) is the default provider. Set two env vars to switch to Claude for better answers - the pipeline is provider-agnostic.

## Evaluation results

Run with "make eval". Numbers below are from "evals/results/results.json" produced on this machine (Apple Silicon, all-local models; see the Configuration table in the report for exact settings).

<!-- EVAL-RESULTS:BEGIN (filled from evals/results by this script - do not edit) -->

*Run of 2026-07-09T04:02:34+00:00 - ollama:llama3.1:8b, 50 in-scope / 10 out-of-scope questions.*

| retrieval stage | precision@5 | recall@5 | MRR |
|---|---|---|---|
| vector | 0.308 | 0.783 | 0.619 |
| bm25 | 0.236 | 0.637 | 0.472 |
| fused | 0.292 | 0.753 | 0.573 |
| reranked | 0.332 | 0.823 | 0.644 |

| end-to-end metric | value |
|---|---|
| in-scope answered (not wrongly refused) | 1.000 |
| out-of-scope refused | 1.000 |
| citation validity (markers resolving to real sources) | 1.000 |
| groundedness (supported claim segments, n=203) | 0.966 |

<!-- EVAL-RESULTS:END -->

The eval set (evals/dataset/qa.jsonl) is 50 in-scope questions with hand-labeled relevant RFC sections (labels are programmatically validated against the corpus at eval time) plus 10 out-of-scope questions that must be refused.

**How groundedness is measured (and why it's deterministic):** answers are split into claim segments at citation boundaries; each segment is scored against the chunks it cites by content-word overlap and embedding cosine similarity, with documented thresholds (src/specsage/evals/groundedness.py). With a local 8B model as the only available judge, an LLM-as-judge would be less trustworthy than these transparent signals - so the deterministic checks are primary. That trade-off is deliberate and honest.

## Architecture

```
question --> FastAPI /ask (SSE)
              |
              v
        agent pipeline
        1. rewrite    LLM -> 1-3 search queries
        2. retrieve   Qdrant (BGE-small) || BM25 -> reciprocal-rank fusion
        3. rerank     ONNX cross-encoder -> top 8 context blocks
        4. guard      best score < threshold -> refuse (out of scope)
        5. generate   LLM with [n] citation contract (streamed)
        6. verify     markers resolved to sources; fabricated ones stripped
              |
              v
   tokens + sources + verified citations --> chat UI
```

Module map: ingest/ (fetcher + section-aware chunker) - retrieval/ (embeddings, Qdrant, BM25, fusion, reranker) - agent/ (pipeline + citation contract) - llm/ (Ollama/Anthropic clients) - api/ (FastAPI + SSE) - evals/ (dataset, metrics, groundedness, report) - ui/ (vanilla JS chat).

## Quickstart

Prereqs: [uv](https://docs.astral.sh/uv/), Docker, [Ollama](https://ollama.com) with "ollama pull llama3.1:8b".

```bash
git clone https://github.com/vinitshenkeshi/specsage && cd specsage
make setup            # install Python deps
docker compose up -d qdrant
make index            # fetch 188 RFCs + embed 15k chunks locally (one-time)
make serve            # API + UI on http://localhost:8000
```

Or fully containerized (Ollama stays on the host):

```bash
make up               # qdrant + api via docker compose
```

Try it:

```bash
uv run specsage ask "Why must WebSocket clients mask frames sent to the server?"
uv run specsage search "TLS 1.3 0-RTT replay"    # inspect all four retrieval stages
make eval-retrieval   # retrieval metrics, no LLM needed
make eval             # full eval incl. generation (slow on 8B local model)
```

Use Claude instead of the local model:

```bash
export SPECSAGE_LLM_PROVIDER=anthropic SPECSAGE_ANTHROPIC_API_KEY=sk-ant-...
```

## Tests & CI

```bash
make test   # chunker, fusion math, citation contract, pipeline, API, eval metrics
make lint   # ruff + mypy
```

CI (GitHub Actions) runs lint, type-check, tests, and a Docker build on every push. Pipeline/API tests use an in-memory retriever and a scripted fake LLM - no network, no models needed.

## Honest limitations

- The corpus is plain-text RFCs only; ASCII diagrams and tables chunk imperfectly.
- llama3.1:8b sometimes writes fluent but shallow answers; the citation verifier catches fabricated markers, and the groundedness score catches unsupported claims, but a stronger model (one env var away) gives visibly better prose.
- Single-turn only - no conversation memory in v1.
- The scope guardrail is a threshold on reranker scores; adversarially phrased off-topic questions that share protocol vocabulary can slip through.

## What I'd build next

- Multi-turn conversations with retrieval-aware history compression.
- An LLM-judge layer on the eval (behind a flag, for when a strong judge model is configured) to complement the deterministic groundedness signals.
- Incremental indexing so a manifest change doesn't re-embed the whole corpus.
- Retrieval-stage caching + prefetching to cut p95 latency.

## Maintainer

Vinit Shenkeshi is an AI/ML Engineer with 4+ years of experience in building end-to-end machine learning and AI solutions. He specializes in NLP, RAG, and LLM orchestration, focusing on creating scalable, production-ready systems that deliver measurable impact.

- GitHub: https://github.com/vinitshenkeshi
- LinkedIn: https://www.linkedin.com/in/vinitshenkeshi/
- Email: vinitshenkeshi1@gmail.com