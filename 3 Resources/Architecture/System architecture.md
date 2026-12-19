---
tags: [resource, architecture]
---

# System architecture

Three parts plus the app. One database holds everything.

```
Ingestion pipeline  ──writes──>  PostgreSQL 16 + pgvector  ──reads──>  Question answering
   10 stages                        one database, 13 tables              router, SQL, search
   7 readers                        chunks and embeddings                answer with citations
                                    extracted rows                              ^
                                    shared issue log                            |
                                                                          Streamlit app
```

Ingestion and question answering never talk to each other directly. Everything passes through the database.

There is **no separate vector database and no second store**. Chunks, embeddings, page text, document details, extracted rows and the keyword search index all live in the same PostgreSQL instance, in a Docker container named `cengrs-db`. That is what makes the system portable to managed PostgreSQL on either cloud.

Client PDFs and page images sit on local disk, not in the database.

## The two forms of the same report

Each report lives in the database twice, in two forms, because the two answer different kinds of question.

| Form | What it is | Answers |
| --- | --- | --- |
| **Chunks** | Pieces of report text, with embeddings. A chunk can hold a paragraph or a whole table as text | "What does the report say about…" |
| **Rows** | Values pulled out of tables into proper columns: borehole BH-1, sample at 3 m, cohesion this much | "Give me the exact number" |

The router decides which to use. See [[Query path]].

Related: [[Tech stack]], [[Data model]], [[Ingestion pipeline]]
