---
tags: [resource, stack]
---

# Tech stack

| Layer | Technology | Used for |
| --- | --- | --- |
| Language | Python 3.12 | All ingestion, query and evaluation code |
| Database | PostgreSQL 16 + pgvector, Docker container `cengrs-db` | Everything stored |
| PDF parsing | Docling, PyMuPDF fallback | Page text. PyMuPDF takes over where Docling cannot lay out a page, such as borelog plates |
| Embeddings | bge-m3, 1024 dimensions, local | Vector search |
| Reranker | bge-reranker-base | Built, **switched off**: 19 to 24 seconds for 20 candidates on CPU |
| Language model | Claude, Anthropic API | Classification, metadata, readers, router fallback, SQL generation, answer writing |
| Interface | Streamlit | The app |
| Keyword search | PostgreSQL full-text, BM25 with OR matching via `to_tsquery` | Keyword half of hybrid retrieval |

## LangChain

Used as a **library only**, for individual components. No chain, graph or agent framework runs the pipeline; the pipeline is ordinary Python.

| Component | Status |
| --- | --- |
| `PGVector` store | Used |
| `BM25Retriever` | Used |
| `EnsembleRetriever` | Used |
| `CrossEncoderReranker` | Used, off |
| `ChatAnthropic` | Used |

## Deliberately not used

| Thing | Why not |
| --- | --- |
| LangGraph | The pipeline is sequential Python. A graph framework would add a dependency without removing one |
| LangSmith | Paid, and traces would sit outside the client's account |
| LangServe | Streamlit serves the app directly |
| Langfuse | **Specified and never built.** Container down for over three weeks. See [[Observability plan]] |
| FastAPI | Was in the early architecture brief, removed. Streamlit does the job |

Related: [[System architecture]], [[Cloud - AWS vs GCP]]
