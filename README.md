# Second Brain AI Assistant

> An agentic RAG system that lets you chat with your personal knowledge base — built on top of Notion, MongoDB, and open-source LLMs.

---

## What It Does

I built this to stop manually digging through my Notion notes every time I want to recall something I've already researched. Instead, I can just ask my AI assistant — and it searches my Second Brain for me, retrieves the most relevant documents, and returns a grounded, summarized answer.

Ask it things like:
- *"What are the best PDF parsing tools I've looked into?"*
- *"Summarize what I know about fine-tuning LLMs for summarization"*
- *"What agent frameworks have I researched?"*

It answers from your own notes and research — not from the open internet.

## Architecture

<p align="center">
  <img src="static/system_architecture.png" alt="System Architecture" width="700">
</p>

The system is split into two parts:

| App | Purpose |
|-----|---------|
| [`apps/second-brain-offline`](apps/second-brain-offline) | Batch ML pipelines — data ingestion, quality scoring, RAG vector index construction, fine-tuning dataset generation |
| [`apps/second-brain-online`](apps/second-brain-online) | Live AI assistant — agentic RAG inference with a Gradio UI and Opik observability |

### Offline Pipelines

<p align="center">
  <img src="static/rag_feature_pipeline_architecture.png" alt="RAG Feature Pipeline" width="600">
</p>

**Five ZenML-orchestrated pipelines:**

1. **Notion data collection** — pulls pages from Notion API (or loads a pre-built snapshot)
2. **ETL** — crawls all linked URLs via crawl4ai, quality-scores every document, ingests into MongoDB
3. **Dataset generation** — distills a summarization instruction dataset and pushes to Hugging Face Hub
4. **RAG vector index** — chunks documents, computes embeddings, stores in MongoDB Atlas as a vector index
5. **ETL precomputed** — fast path that skips crawling and loads from S3 directly

### Online Agent

<p align="center">
  <img src="static/agentic_rag_architecture.png" alt="Agentic RAG Architecture" width="600">
</p>

Built on **smolagents** `ToolCallingAgent` (OpenAI `gpt-4o-mini` as the backbone). The agent has three tools:

- **`mongodb_vector_search_retriever`** — hybrid semantic + BM25 full-text search over my RAG index
- **`openai_summarizer`** — summarizes the retrieved document chunks into a concise answer
- **`what_can_i_do`** — describes what the assistant can help with

Every run is traced via **Opik** so I can monitor quality and evaluate RAG performance over time.

---

## Tech Stack

| Layer | Tools |
|-------|-------|
| **Orchestration** | ZenML |
| **Vector DB** | MongoDB Atlas (local via Docker) |
| **Embeddings** | OpenAI / Hugging Face |
| **LLM** | OpenAI gpt-4o-mini (+ optional fine-tuned Llama 3.1 8B on HF Dedicated Endpoint) |
| **Agent framework** | smolagents |
| **Web crawling** | crawl4ai |
| **UI** | Gradio |
| **Observability** | Opik / Comet ML |
| **Package manager** | uv |
| **Python** | ≥3.12 (offline), ≥3.11 (online) |

---

## Data Source

I use my personal Notion database of AI/ML resources — GenAI, LLMs, RAG, MLOps, and more (~100 pages, 500+ links).

You don't need Notion to run this. I exported a snapshot that gets loaded automatically. If you want to point it at your own Notion workspace, the pipeline supports any Notion database out of the box.

---

## Project Structure

```
.
├── apps/
│   ├── infrastructure/           # Docker setup for local MongoDB
│   ├── second-brain-offline/     # Offline ML pipelines
│   └── second-brain-online/      # Live AI assistant
├── static/                       # Architecture diagrams
└── workshops/                    # RAG workshop notebooks
```

---

## Getting Started

**Prerequisites:**
- Docker (for local MongoDB)
- Python ≥3.11
- `uv` for dependency management
- OpenAI API key (~$1–3 to run everything end-to-end)

Find detailed setup instructions for each app:

- **Offline pipelines** → [`apps/second-brain-offline`](apps/second-brain-offline)
- **Online assistant** → [`apps/second-brain-online`](apps/second-brain-online)

---

## Key Design Decisions

- **FTI Architecture** — Feature, Training, and Inference pipelines are fully separated. The offline batch work is completely decoupled from the online assistant.
- **Dual quality scoring** — heuristic (URL-ratio check, fast) + LLM-as-judge (gpt-4o-mini, async) to filter out low-quality crawled content before indexing.
- **Swappable retrieval strategies** — contextual hybrid search (vector + BM25) or parent-document retrieval, selected via config YAML with no code changes.
- **Mock mode** — all pipelines support `mock=True` to run without burning API credits during development.
- **LLMOps-first** — Opik traces every agent step, tool call, and token count. Evaluation metrics (heuristic + LLM judge) run as part of the observation pipeline.

---

## References

This project was built while following a structured curriculum on production LLM systems. The course that informed a lot of the architectural decisions can be found [on Decoding ML's Substack](https://decodingml.substack.com/p/build-your-second-brain-ai-assistant).

---

## License

MIT
