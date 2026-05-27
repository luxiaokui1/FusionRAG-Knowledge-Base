# FusionRAG Knowledge Base

An enterprise-style knowledge-base question answering system built on a Fusion RAG pipeline. The system combines dense vector retrieval, BM25 sparse retrieval, RRF fusion, adaptive multi-query generation, reranking, and citation-grounded answer generation.

> Source reference: https://github.com/Bailanlizi/FusionRAG-Knowledge-Base

## Highlights

- Implemented a full Fusion RAG pipeline: document ingestion, semantic chunking, dense retrieval, BM25 retrieval, RRF fusion, reranking, and answer generation with citations.
- Added adaptive multi-query generation, dynamically producing 1, 3, or 5 sub-queries based on question complexity.
- Integrated Milvus for vector retrieval and PostgreSQL for document metadata, chunk text, conversation history, and document management.
- Built a FastAPI + React web application supporting document management and multi-turn RAG chat with query rewriting.
- Added mock development mode for local testing without API keys, improving parallel development and CI stability.
- Evaluated retrieval quality on a 64-question Confluence benchmark, with reranking improving Hit@1 from 90.6% to 96.9% and MRR from 93.1% to 99.2%.

## Tech Stack

- Python 3.10+
- LlamaIndex
- Milvus 2.5
- PostgreSQL 15
- FastAPI
- React, Vite
- Docker Compose
- Pytest
- DashScope-compatible embedding, rerank, and LLM APIs

## Architecture

```text
Documents
  |
  v
Parser / Chunker
  |
  v
Embedding + Metadata
  |
  +--> Milvus dense / sparse retrieval
  +--> PostgreSQL metadata and chunk text

Question
  |
  v
Query Rewrite / Adaptive Multi-Query
  |
  v
Dense Retrieval + BM25 Retrieval
  |
  v
RRF Fusion -> Reranker -> Top Evidence
  |
  v
LLM Answer Generation with Citations
```

## Core Features

### Fusion Retrieval

The retrieval pipeline combines semantic vector search with BM25 keyword retrieval. Results are fused through reciprocal rank fusion and then reranked before being passed to the generation stage.

### Adaptive Multi-Query

The system classifies query complexity and generates:

- 1 query for simple questions
- 3 queries for moderate questions
- 5 queries for complex questions

This improves recall for complex questions while reducing token cost for simple questions.

### Multi-turn RAG

The web chat flow rewrites follow-up questions into standalone retrieval queries using recent conversation history. Retrieval and reranking use the rewritten query, while final generation still respects the user's current utterance.

### Evaluation

The project includes a Confluence-style benchmark:

- 132 Markdown documents
- 64 retrieval QA pairs
- Metrics: Hit@K, Recall@K, MRR, nDCG

Reported comparison:

| Metric | RRF Only | With Reranker |
| --- | ---: | ---: |
| Hit@1 | 0.906 | 0.969 |
| Recall@1 | 0.704 | 0.753 |
| MRR | 0.931 | 0.992 |
| Hit@5 / Hit@10 | 1.000 | 1.000 |

## Quick Start

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
docker compose up -d
python scripts/init_db.py
```

Ingest documents:

```bash
python scripts/run_ingest.py --path data/documents/confluence/confluence_markdown --init-db
```

Run the API and frontend:

```bash
python scripts/run_api.py
cd web
npm install
npm run dev
```

Run retrieval evaluation:

```bash
python scripts/run_eval.py --dataset data/documents/confluence/confluence_questions.jsonl --k 1,5,10
python scripts/run_eval.py --dataset data/documents/confluence/confluence_questions.jsonl --k 1,5,10 --with-reranker
```

## Resume Version

**FusionRAG Knowledge Base - Enterprise Knowledge QA System**

- Built an enterprise-style Fusion RAG system with dense vector retrieval, BM25 sparse retrieval, RRF fusion, Qwen reranking, and citation-grounded answer generation.
- Designed adaptive multi-query generation that creates 1, 3, or 5 sub-queries based on question complexity, improving recall while reducing unnecessary token consumption for simple queries.
- Implemented a dual-storage architecture with Milvus for dense/sparse retrieval and PostgreSQL for document metadata, chunk text, conversation state, and document management.
- Developed FastAPI services and a React/Vite frontend for document upload, knowledge-base management, multi-turn RAG chat, and retrieval trace inspection.
- Built a mock development mode and pytest-based validation workflow to support local development and CI without external API keys.
- Evaluated the system on a 64-question Confluence benchmark, where reranking improved Hit@1 from 90.6% to 96.9% and MRR from 93.1% to 99.2%.

## Interview Talking Points

- Why Fusion RAG is stronger than pure vector search.
- How RRF combines dense and sparse retrieval.
- Why adaptive multi-query balances recall and cost.
- Why Milvus and PostgreSQL are separated.
- How reranking improves top-1 answer quality.
- How mock mode supports parallel development and CI.

