# edgar-qa

Question-answering over SEC filings, with cited answers grounded strictly in the source documents.

## What it does

You ask a question in plain English. The system finds the relevant passages across the filing corpus, returns an answer, and shows you exactly which filing and page it came from — so you can verify it in under a minute.

If the answer isn't in the corpus, it says so.

## Corpus

10-K filings for Apple, Amazon, Alphabet, Microsoft, and NVIDIA — fiscal years 2021 through 2025. Sourced from SEC EDGAR (public domain).

## Why cited answers matter

The system is designed for research workflows where a wrong but confident answer is worse than no answer. Every claim links back to the source passage. Nothing is inferred beyond what the filings say.

## Stack

| Layer              | Choice                                               |
| ------------------ | ---------------------------------------------------- |
| Backend            | Python + FastAPI                                     |
| Frontend           | Vite + React SPA + TypeScript                        |
| Database           | Supabase Postgres (users, chats, documents, chunks)  |
| Migrations         | SQLAlchemy models + Alembic                          |
| Retrieval          | Supabase `pgvector` + Postgres full-text search      |
| Auth               | Supabase Auth (email only)                           |
| Hosting            | Railway                                              |
| LLM + embeddings   | OpenAI                                               |

## Repo layout

```text
document-copilot/
├── CLAUDE.md           # agent instructions (read first)
├── README.md           # this file
├── data/               # local corpus + download script (payloads gitignored)
├── docs/
│   └── client-brief.md # the client one-pager
├── backend/            # FastAPI service
└── frontend/           # React SPA (Vite)
```

## Getting started

> To be filled in during build.

## See also

[`PROBLEM_STATEMENT.md`](./PROBLEM_STATEMENT.md) — full problem context, example queries, and constraints.