# VOKA | Studio & Conversational AI

**A local, character-based conversational AI prototype for the Voikes initiative.**

VOKA combines a text/voice companion, a local web studio, persistent conversation memory and semantic document retrieval. Ollama generates replies using character rules, conversation context and optional emotion estimates.

<p align="center">
  <img src="docs/readme-pipeline.svg" width="100%" alt="VOKA conversation pipeline: safety screening, emotion classification, memory extraction, retrieval, local generation and persistence."/>
</p>

![Python](https://img.shields.io/badge/Python-Runtime-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Studio-009688?style=flat-square&logo=fastapi&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Gemma%203-493176?style=flat-square&logo=ollama&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Memory-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-Retrieval-7551B8?style=flat-square)
![Status](https://img.shields.io/badge/Status-Prototype-30234B?style=flat-square)

[Quick start](#quick-start) · [Voka Studio](#voka-studio) · [Architecture](#architecture) · [Document retrieval](#document-retrieval)

## What is implemented

| Feature | Current implementation |
| --- | --- |
| Five companions | Manya, Umesh, Prabhat, Prakriti and Advit; character-specific prompts and rules |
| Conversation | English and Hindi/Hinglish text handling with local Gemma 3 generation |
| Voka Studio | FastAPI web interface with persistent chats, memory graph and streamed pipeline-stage events |
| Voice CLI | Microphone recognition and spoken replies |
| Emotion context | Optional local DistilBERT classifier; unknown when unavailable |
| Memory | PostgreSQL conversation history, messages and extracted fact/preference notes |
| Retrieval | Qdrant semantic search over personal memory vectors and shared document chunks |
| Safety routing | Rule-based interception that records a predefined response and bypasses the normal model pipeline |

## Voka Studio

Select a companion, create or reopen a persisted chat, send a typed message, inspect the six processing stages and view stored memories as a graph.

Studio streams **actual backend stage events using server-sent events (SSE)**, not model response tokens. It is a typed-message interface; speech input and output are handled by the CLI.

See [Studio documentation](voka_web/README.md) for more details.

## Architecture

~~~mermaid
flowchart LR
    UI["Studio / CLI"] --> S["Language + safety check"]
    S -->|"Safety match"| R["Predefined reply"]
    S -->|"Normal turn"| E["Optional emotion"]
    E --> M["Extract memory"]
    M --> C["Assemble context"]
    PG[("PostgreSQL")] --> C
    Q[("Qdrant")] --> C
    C --> L["Ollama / Gemma 3"]
    L --> P["Persist turn"]
    R --> P
    P --> PG
    P --> UI
~~~

- **PostgreSQL** is the primary persistence layer and is required by the current runtime.
- **Qdrant** enables semantic memory and document retrieval using local sentence-transformer embeddings. If retrieval is unavailable, chat can continue with PostgreSQL context.
- **Ollama** serves the local LLM. Google speech recognition and Edge TTS can use external services, so the complete system is not fully offline.
- Safety matches skip the emotion classifier, memory extraction, retrieval and model generation; the turn is still recorded.

## Quick start

### 1. Configure the environment

Prerequisites: Python compatible with [requirements.txt](requirements.txt), PostgreSQL, Ollama, and (for optional semantic retrieval) Docker with Compose.

From the repository root on Windows PowerShell:

~~~powershell
git clone https://github.com/ananvaypandey/chat.git
cd chat
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-web.txt
if (!(Test-Path .env)) { Copy-Item .env.example .env }
~~~

Activate the environment with `.\.venv\Scripts\Activate.ps1` on Windows or `source .venv/bin/activate` on Linux/macOS. On Windows you can also substitute `.\.venv\Scripts\python.exe` for `python` in later commands. Audio libraries may require OS-specific packages.

Start PostgreSQL, create the configured local database and set its connection details in `.env` using [.env.example](.env.example). The application initializes its schema and characters on connection. Keep secrets and real conversations out of commits.

With Ollama running locally:

~~~bash
ollama pull gemma3
~~~

### 2. Enable semantic retrieval (optional)

Set the embedding model and Qdrant URL in `.env` before collection initialization.

~~~bash
docker compose -f docker-compose.qdrant.yml up -d
python -c "from voka.rag.collections import init_collections; init_collections()"
~~~

This prepares the `voka_memories` and `voka_knowledge` collections. The model may download on first use. Existing collections must match the loaded embedding dimension; **do not delete collections or Docker volumes to resolve a mismatch**.

### 3. Launch Studio or CLI

| Interface | Command from the repository root |
| --- | --- |
| Web | `python -m uvicorn voka_web.server:app --host 127.0.0.1 --port 8000` |
| CLI | `python -m voka.app` |

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) for Studio. In the CLI select a character, then choose `t` for text or `v` for voice.

For the exact PowerShell workflow, service checks and troubleshooting, see [Local Web + Qdrant setup](SETUP_WEB_AND_QDRANT.md).

## Document retrieval

The ingestion pipeline supports PDF, DOCX and text extraction, overlapping chunks, sentence-transformer embeddings and Qdrant indexing. Document metadata is tracked in PostgreSQL. Ingestion is explicit, not automatic indexing of the entire repository.

Once PostgreSQL and Qdrant are initialized, use a non-sensitive local fixture:

~~~python
from pathlib import Path
from voka.rag.ingest import ingest_document

result = ingest_document(Path("sample.txt"), category="general")
print(result.success, result.chunks_ingested)
~~~

Retrieval thresholds, embedding model and chunking are configurable in `.env`.

## Code map

| Location | Responsibility |
| --- | --- |
| [voka/app.py](voka/app.py) | Current modular CLI and response orchestration |
| [voka_web/](voka_web) | FastAPI, static web UI, chat and trace endpoints |
| [voka/config/](voka/config) | Character rules, voices and configuration |
| [voka/safety/](voka/safety) · [voka/emotion/](voka/emotion) | Rule-based safety routing and optional emotion estimation |
| [voka/llm/](voka/llm) · [voka/speech/](voka/speech) | Prompt composition, model calls and voice utilities |
| [voka/database/](voka/database) · [voka/memory/](voka/memory) | PostgreSQL schema, sessions and memory processing |
| [voka/rag/](voka/rag) | Collections, ingestion, embedding, query and prompt context |
| [tests/](tests) | Runtime, database, RAG and web tests |

The root `app.py` is an older prototype; use `voka.app` for the current runtime. The experimental emotion classifier can be trained with [model.py](model.py); no accuracy or clinical validity is claimed.

## Tests

~~~bash
python -m pip install -r requirements-dev.txt
python -m pytest tests
~~~

Use only a **disposable test PostgreSQL database**. Some test fixtures delete test-table rows and must never point at real user data.

## Limitations & privacy

- This is a single-user, local prototype with no web authentication. Keep Studio and Qdrant on localhost; do not expose them publicly.
- Safety and emotion classification can be wrong. VOKA is not a clinical, diagnostic or emergency-support tool.
- Conversations and extracted memories persist locally; test with non-sensitive data and consider external speech-service usage.
- Model outputs are not guaranteed to be accurate. The CLI voice call has a known argument-order mismatch; Studio provides a text-only alternative.
