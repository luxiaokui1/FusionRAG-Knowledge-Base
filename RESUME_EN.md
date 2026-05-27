# Resume Packaging - FusionRAG Knowledge Base

## One-line Pitch

An enterprise-style Fusion RAG knowledge-base system that combines dense retrieval, BM25, RRF fusion, adaptive multi-query, reranking, and citation-grounded generation.

## English Resume Bullets

- Built a Fusion RAG knowledge-base QA system with dense vector retrieval, BM25 sparse retrieval, RRF fusion, reranking, and citation-grounded LLM answer generation.
- Designed adaptive multi-query generation to dynamically produce 1, 3, or 5 retrieval queries based on question complexity, improving recall while reducing unnecessary token usage.
- Implemented a dual-storage design with Milvus for dense/sparse retrieval and PostgreSQL for document metadata, chunk text, conversation history, and document management.
- Developed FastAPI APIs and a React/Vite frontend for document ingestion, knowledge-base management, multi-turn RAG chat, and retrieval trace inspection.
- Built mock mode and pytest-based validation to support local development, CI, and API-key-free collaboration.
- Evaluated retrieval on a 64-question Confluence benchmark; reranking improved Hit@1 from 90.6% to 96.9% and MRR from 93.1% to 99.2%.

## Short Project Description

FusionRAG Knowledge Base is a production-style internal knowledge QA system. It improves retrieval quality by combining semantic vector search with keyword search, fusing candidates through RRF, and reranking the final evidence before generation. The system also supports multi-turn query rewriting and a web UI for document management and chat-based QA.

