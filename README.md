# Campus JARVIS

Campus JARVIS is a private, locally powered campus knowledge assistant for the ASYNC'26 Sovereign AI Track.

It ingests campus document text, creates vector embeddings with Ollama, stores and retrieves evidence in PostgreSQL with pgvector, and generates grounded answers through a local language model. Retrieved evidence includes document and chunk metadata for source citations.

## Current status

The backend prototype provides document ingestion, retrieval, and grounded question answering. The React frontend is currently a running foundation page and is not yet connected to the backend APIs.

| Area | Status |
|---|---|
| Document ingestion API | Available |
| Text chunking and overlap | Available |
| Ollama embeddings | Available |
| PostgreSQL/pgvector retrieval | Available |
| Exact-content retrieval diversity | Available |
| Grounded `/ask` QA API | Available |
| Insufficient-evidence responses | Available |
| Source citations | Available |
| React chat interface | Not implemented yet |

## Features

- Ingest campus notice text through `POST /documents`
- Chunk documents into 500-word windows with 50-word overlap
- Generate 768-dimensional embeddings with `nomic-embed-text`
- Store documents and chunk embeddings in PostgreSQL
- Search chunks with pgvector cosine distance
- Fetch an over-retrieval pool and remove exact duplicate chunk content
- Generate answers with `qwen2.5:3b` through Ollama
- Return citations as chunk, document, title, source, and document-type metadata
- Instruct the QA model to abstain when the supplied evidence is insufficient
- Hash complete document content and avoid re-ingesting an identical document

## Architecture

```text
Campus document text
        |
        v
POST /documents
        |
        v
500-word chunking, 50-word overlap
        |
        v
Ollama: nomic-embed-text
        |
        v
PostgreSQL + pgvector
Documents and 768-dimensional chunk embeddings
        |
        v
Natural-language query
        |
        v
POST /query or POST /ask
        |
        +-------------------------+
        |                         |
        v                         v
Cosine-distance retrieval    Evidence prompt
and exact-content dedupe     construction
        |                         |
        +-------------+-----------+
                      v
             Ollama: qwen2.5:3b
                      |
                      v
             Answer + citations
```

## Technology stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11+, FastAPI |
| API validation | Pydantic |
| Database | PostgreSQL |
| Vector search | pgvector, cosine distance, HNSW index |
| Embeddings | Ollama `nomic-embed-text`, 768 dimensions |
| Generation | Ollama `qwen2.5:3b` |
| Frontend foundation | React, TypeScript, Vite |
| Backend testing | pytest |

## Retrieval behavior

`retrieve_chunks()` validates the query and embedding, searches chunks by ascending cosine distance, and constructs `RetrievedChunk` results with document provenance.

Phase 5.1 exact-content diversity currently:

1. Fetches `2 * top_k` candidate rows.
2. Preserves cosine-distance ranking.
3. Deduplicates by exact Python string equality on chunk content.
4. Keeps the first occurrence and its chunk/document metadata and cosine distance.
5. Stops after `top_k` unique chunks.
6. Returns fewer than `top_k` only if fewer unique candidates are available.
7. Adds no threshold, semantic deduplication, MMR, per-document limit, or iterative database fetch.

In the retained SQL, cosine ties are ordered by ascending chunk ID.

## API

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/health` | Backend health check |
| `POST` | `/documents` | Ingest a campus document |
| `POST` | `/query` | Return retrieved chunks only |
| `POST` | `/ask` | Generate a grounded answer with citations |

Interactive documentation is available at `/docs` when the FastAPI server is running.

### Ingest a document

```http
POST /documents
Content-Type: application/json
```

```json
{
  "title": "Library hours",
  "source": "library-hours.txt",
  "document_type": "notice",
  "content": "The campus library is open Monday through Friday from 9 AM to 5 PM. It is closed on public holidays."
}
```

### Retrieve chunks

```http
POST /query
Content-Type: application/json
```

```json
{
  "query": "When does the campus library close?",
  "top_k": 5
}
```

### Ask a grounded question

```http
POST /ask
Content-Type: application/json
```

```json
{
  "question": "When does the campus library close?",
  "top_k": 5
}
```

The generated answer includes a citation list and an `insufficient_evidence` boolean. Actual answers depend on the stored corpus and retrieved evidence.

## Setup

### Prerequisites

- Python 3.11 or newer
- PostgreSQL with the pgvector extension
- Ollama
- Node.js and npm for the frontend
- `uv` for the Python environment

### 1. Clone the repository

```bash
git clone https://github.com/NSR16/Campus-Jarvis.git
cd Campus-Jarvis
```

### 2. Configure the backend

```bash
cd backend
uv sync
Copy-Item .env.example .env
```

Configure the database, Ollama base URL, and model names in `backend/.env` if they differ from the defaults.

The backend defaults are defined in `app/core/config.py`:

```text
Database: localhost:5432/campus_jarvis
Database user/password: postgres/postgres
Ollama: http://localhost:11434
Embedding model: nomic-embed-text
Generation model: qwen2.5:3b
Frontend origin: http://localhost:5173
```

Do not commit `.env`, passwords, or database credentials.

### 3. Initialize PostgreSQL

Create the `campus_jarvis` database and install pgvector for the PostgreSQL instance, then run:

```bash
uv run python -m app.db.initialize_schema
```

The FastAPI lifespan opens the connection pool but does not create the database or schema automatically.

### 4. Start Ollama

```bash
ollama pull nomic-embed-text
ollama pull qwen2.5:3b
ollama serve
```

Keep Ollama running while using ingestion, retrieval, or `/ask`.

### 5. Start the backend

```bash
uv run uvicorn app.main:app --reload
```

Open:

- API: `http://localhost:8000`
- Interactive docs: `http://localhost:8000/docs`
- Health: `http://localhost:8000/health`

### 6. Start the frontend

The frontend currently requires no backend connection:

```bash
cd ../frontend
npm install
npm run dev
```

Vite serves the foundation UI on the address shown in its terminal output, normally `http://localhost:5173`.

## Tests

From `backend`:

```bash
uv run --locked --group dev pytest
```

Run a focused module:

```bash
uv run --locked --group dev pytest tests/test_retrieval.py
```

The suite currently reports 115 tests passing, including unit, API, ingestion, retrieval, and grounded QA coverage. The live database and Ollama services are required only for integration demonstrations; mocked tests do not require them.

## Evaluation and quality

[backend/retrieval-evaluation-2026-10-02.md](backend/retrieval-evaluation-2026-10-02.md) documents the original 20-question retrieval evaluation.

The original top-five baseline reported:

- Unique-content Recall@1: 81.25%
- Unique-content Recall@3: 100%
- Unique-content Recall@5: 100%
- Complete-evidence coverage at rank 1: 10/13
- Complete-evidence coverage by rank 3: 13/13

It also identified c4/c5, an exact duplicate workshop chunk pair, and overlap between relevant and irrelevant cosine-distance distributions. No similarity threshold is currently applied.

## Project layout

```text
backend/
  app/
    api/routes/       FastAPI endpoints
    core/             application settings
    db/               PostgreSQL pool and schema
    services/         chunking, embeddings, ingestion,
                      retrieval, generation, and QA
  scripts/            retrieval and generation demos
  tests/              backend test suite
frontend/
  src/                React and TypeScript application
  index.html
```

## Privacy

Campus JARVIS uses self-hosted PostgreSQL storage and locally running Ollama inference. Its local-data and deployment guarantees depend on the machine, database, model runtime, network configuration, and access controls used by the operator.
