# AI Legal Assistant — Architecture Case Study

**English** | [Русский](README.ru.md)

> A production Telegram + Max bot that answers legal questions with a
> Retrieval-Augmented Generation pipeline over a curated legal knowledge base,
> guides users through document-generating scenarios, takes payments, and runs a
> web moderation panel.
>
> *This is an architecture write-up of a client project — not its source code.
> The client and brand are kept anonymous; prompts, knowledge-base content and
> deployment specifics are omitted.*

## What it does

- **Answers legal questions** in free-form dialogue, grounded in a curated
  knowledge base (RAG) and citing the sources it used.
- **Guided scenarios** walk a user through a structured Q&A tree and generate a
  ready-to-use **DOCX** document (claim, application, etc.) from the answers.
- **One account across Telegram and Max** — profile, history, subscription and
  limits are shared, linked by phone number.
- **Payments & subscriptions**, usage limits, and escalation to a human lawyer.
- **Web admin panel** — knowledge-base management, user moderation, statistics.

## My role

Sole developer. Designed the architecture and built it end to end: the bots
(Telegram + Max), the RAG pipeline, background processing, the FastAPI web panel,
payments, personal-data protection, and deployment.

## Stack

Python 3.11 · aiogram 3 (Telegram) · maxapi (Max) · FastAPI (web panel) ·
PostgreSQL 15 + pgvector · SQLAlchemy 2.0 async + Alembic · Redis 7 + arq ·
OpenAI (chat + embeddings, Structured Outputs) · Docker Compose · `uv`.

## Architecture

A message is classified first; from there it either follows a guided scenario or
becomes a free RAG dialogue. Anything heavy (LLM calls, embeddings, DOCX
rendering) is pushed to a background worker so the webhook never blocks.

```mermaid
flowchart TD
    TG[Telegram bot<br/>aiogram 3] --> APP
    MAX[Max bot<br/>maxapi] --> APP
    APP[Platform-agnostic core<br/>session flow] --> CLS{Intent classification<br/>LLM · Structured Outputs}

    CLS -->|guided scenario| SC[Scenario engine<br/>Q&A decision tree]
    SC --> DOC[DOCX generation<br/>sandboxed Jinja templates]

    CLS -->|free question| RAG[RAG retrieval<br/>pgvector cosine + relevance threshold]
    RAG --> ANS[LLM answer<br/>with cited sources]

    SC -. heavy work .-> Q[[arq worker · Redis queue]]
    RAG -. heavy work .-> Q
    DOC -. heavy work .-> Q
    Q --> OUT[Reply to user]

    RAG --- PG[(PostgreSQL + pgvector<br/>knowledge chunks)]
    APP --- PG2[(PostgreSQL<br/>users · sessions · payments)]

    WEB[FastAPI admin panel<br/>KB · moderation · stats] --- PG
```

### Key decisions

- **RAG over PostgreSQL + pgvector**, not a separate vector database — one datastore
  to run and back up. Article-level chunking keeps each retrieved passage
  self-contained; a tunable relevance threshold controls precision, and stronger
  hits are cited back to the user.
- **Background-first.** The Telegram webhook (and Max) must never block on a slow
  LLM call, so every heavy operation is queued to an `arq` worker on Redis. The
  handler stays fast; the worker sends the reply when it is ready.
- **Structured Outputs over button mazes.** Intent classification and data
  extraction use the LLM's structured-output mode against Pydantic schemas, so the
  conversation stays natural instead of forcing users through rigid FSM menus.
- **One identity across platforms.** Telegram and Max are two identifiers of a
  single account, linked by a hashed phone number (no plaintext PII stored). A
  registration on either platform resolves to *new / linked / already / conflict*.
- **Personal-data protection.** Names/locations are encrypted at rest (AES); the
  phone number is stored only as a hash. Templates render in a sandboxed Jinja
  environment with escaped user input.
- **Deployed on a Russian VPS under network restrictions** (details omitted).

## Reusable components (open-sourced)

Three self-contained pieces were extracted from this project into clean,
MIT-licensed libraries — the reusable engineering, with zero client data:

| Repo | What it is |
| --- | --- |
| [pgvector-rag](https://github.com/xvin84/pgvector-rag) | Async RAG toolkit over pgvector: heading-aware chunking, cosine search with per-document weighting and a relevance threshold. |
| [tg-max-identity](https://github.com/xvin84/tg-max-identity) | Unified cross-platform account identity linked by a hashed phone number, with a new/linked/already/conflict resolver. |
| [retry-aiohttp-session](https://github.com/xvin84/retry-aiohttp-session) | Drop-in aiogram session that retries Bot API calls on transient network errors. |

## Screenshots

_Screenshots of the bot dialogue, a generated document and the admin panel go in
[`docs/screenshots/`](docs/screenshots/)._

<!-- ![Consultation dialogue](docs/screenshots/dialogue.png) -->
<!-- ![Generated DOCX](docs/screenshots/document.png) -->
<!-- ![Admin panel](docs/screenshots/admin.png) -->
