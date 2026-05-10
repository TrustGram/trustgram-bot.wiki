# TrustGram Bot — Wiki

> **trustgram-bot** is the backend spine of the TrustGram end-to-end encrypted messenger.
> It is a **Zero-Trust Key Server and Encrypted Message Relay** built with FastAPI and aiogram.
> The server stores only ciphertext — it never sees plaintext or private keys.

---

## Quick Links

| Topic | Description |
| --- | --- |
| [Project Overview](Project-Overview) | What TrustGram is and how the three repos fit together |
| [Architecture](Architecture) | System diagram, request flow, and component roles |
| [Getting Started](Getting-Started) | Clone → install → configure → run in under 5 minutes |
| [Configuration Reference](Configuration-Reference) | Every environment variable explained |
| [API Reference](API-Reference) | All REST endpoints with request/response schemas |
| [Database Schema](Database-Schema) | ORM models, table relationships, and ER diagram |
| [Security Model](Security-Model) | Zero-trust design, Telegram initData auth, HMAC validation |
| [Cryptography](Cryptography) | X3DH, Double Ratchet, ECDH P-256, AES-256-GCM |
| [Testing Guide](Testing-Guide) | Unit tests, integration tests, coverage, fixtures |
| [Deployment](Deployment) | Docker, Render hosting, Alembic migrations, webhook setup |
| [Development Guide](Development-Guide) | Project structure and local workflow |
| [CLI Auth Generator](CLI-Auth-Generator) | Utility for generating valid auth headers for testing |
| [CI/CD Pipelines](CI-CD-Pipelines) | GitHub Actions: lint, test, release, version bump |
| [Roadmap](Roadmap) | Planned features and future improvements |

---

## Repository Map

```mermaid
graph TD
    ROOT["trustgram-bot/"]

    ROOT --> APP["app/"]
    ROOT --> ALEMBIC["alembic/"]
    ROOT --> TESTS["tests/"]
    ROOT --> GHA[".github/workflows/"]
    ROOT --> CFG_FILES["Config files"]

    APP --> MAIN["main.py — FastAPI entry point"]
    APP --> API["api/v1/ — REST endpoints"]
    APP --> BOT["bot/ — aiogram dispatcher"]
    APP --> CORE["core/ — config · database · security"]
    APP --> MODELS["models/ — SQLAlchemy ORM"]
    APP --> SCHEMAS["schemas/ — Pydantic v2"]

    ALEMBIC --> AENV["env.py — async migration runner"]
    ALEMBIC --> AVERS["versions/ — migration scripts"]

    GHA --> GHCI["ci.yml — lint + test + coverage"]
    GHA --> GHREL["release.yml — tag + GitHub Release"]
    GHA --> GHBUMP["version-bump.yml — auto patch bump"]

    TESTS --> UNIT["unit/"]
    TESTS --> INTEG["integration/"]

    CFG_FILES --> ENV[".env / .env.example"]
    CFG_FILES --> DOCKER["Dockerfile / docker-compose.yml"]
    CFG_FILES --> RENDERYML["render.yaml"]
    CFG_FILES --> VERSION["VERSION"]
    CFG_FILES --> PYPROJECT["pyproject.toml"]
    CFG_FILES --> REQ["requirements*.txt"]
```

---

## Technology Stack

| Layer | Technology | Version |
| ----- | ---------- | ------- |
| API Framework | [FastAPI](https://fastapi.tiangolo.com/) | ≥ 0.115 |
| ASGI Server | [Uvicorn](https://www.uvicorn.org/) | ≥ 0.34 |
| Telegram Bot | [aiogram](https://docs.aiogram.dev/) | ≥ 3.16 |
| ORM | [SQLAlchemy (async)](https://www.sqlalchemy.org/) | ≥ 2.0 |
| Migrations | [Alembic](https://alembic.sqlalchemy.org/) | ≥ 1.15 |
| Database (dev) | SQLite + aiosqlite | ≥ 0.21 |
| Database (prod) | PostgreSQL + asyncpg | ≥ 0.30 |
| Validation | [Pydantic v2](https://docs.pydantic.dev/) | ≥ 2.10 |
| Config | [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/) | ≥ 2.7 |
| Containerization | [Docker](https://www.docker.com/) | — |
| Linting | [Ruff](https://docs.astral.sh/ruff/) | ≥ 0.11 |
| CI/CD | [GitHub Actions](https://github.com/features/actions) | — |
| Testing | pytest + pytest-asyncio + httpx | — |
| Hosting | [Render](https://render.com/) | — |

---

## Key Design Principles

- 🔒 **Zero-Trust** — The server never decrypts anything; all crypto is client-side.
- 🔑 **Keys Never Leave the Device** — Private keys live in the browser's IndexedDB only.
- 🏛️ **Minimal Surface** — Endpoints do exactly what is needed: store, relay, delete.
- 🧪 **Fully Tested** — Every endpoint and security path is covered by automated tests.
- ⚡ **Async Throughout** — FastAPI + SQLAlchemy async + aiogram = no blocking I/O.

---

*Wiki maintained alongside the codebase. When you change the code, update the relevant wiki page.*
