# Development Guide

This page covers the day-to-day development workflow, project structure, coding conventions, and tips for working efficiently with `trustgram-bot`.

---

## Project Structure

```text
trustgram-bot/
├── app/                        # Application package
│   ├── __init__.py
│   ├── main.py                 # FastAPI app, lifespan, webhook, router mount
│   ├── api/
│   │   └── v1/
│   │       ├── router.py       # Aggregates sub-routers under /api/v1
│   │       ├── auth.py         # GET /auth/me
│   │       ├── keys.py         # POST /keys/register, GET /keys/{id}, POST /keys/otk
│   │       └── chat.py         # POST /chat/send, GET /chat/inbox, DELETE /chat/message/{id}
│   ├── bot/
│   │   └── bot.py              # aiogram Bot, Dispatcher, handlers, lifecycle hooks
│   ├── core/
│   │   ├── config.py           # pydantic-settings Settings singleton
│   │   ├── database.py         # Async engine, session factory, Base, get_db
│   │   ├── logger.py           # Properties-driven logging setup
│   │   └── security.py         # initData HMAC validation, get_current_user dependency
│   ├── models/
│   │   └── models.py           # User, PublicBundle, OneTimeKey, Message ORM models
│   └── schemas/
│       └── schemas.py          # Pydantic v2 request/response schemas
│
├── alembic/                    # Database migration system
│   ├── env.py                  # Async-aware migration runner
│   ├── script.py.mako          # Migration file template
│   └── versions/               # Migration scripts (version-controlled)
│       └── 001_initial_schema.py
│
├── tests/
│   ├── conftest.py             # Shared fixtures: engine, db_session, client
│   ├── unit/                   # security · schemas · database · bot · logger
│   └── integration/            # full HTTP lifecycle tests
│
├── .github/workflows/          # CI/CD pipelines
│   ├── ci.yml                  # Lint + test + coverage gate
│   ├── release.yml             # Tag + GitHub Release
│   └── version-bump.yml        # Auto patch bump on develop
│
├── scripts/
│   └── gen_auth.py             # CLI auth header generator
│
├── .env / .env.example         # Environment variables
├── alembic.ini                 # Alembic configuration
├── Dockerfile                  # Production container image
├── docker-compose.yml          # Local dev stack (PostgreSQL + app)
├── render.yaml                 # Render Blueprint (IaC)
├── VERSION                     # Single source of truth for version
├── pyproject.toml              # Ruff linter config
├── pytest.ini                  # Test runner config
├── .coveragerc                 # Coverage measurement config
├── requirements.txt            # Production dependencies
├── requirements-dev.txt        # Test + lint dependencies
├── LICENSE
└── README.md
```

---

## Local Development Workflow

```mermaid
flowchart LR
    A([Edit code]) --> B[Run tests]
    B --> C{All pass?}
    C -->|No| D[Fix issues]
    D --> A
    C -->|Yes| E[Start dev server]
    E --> F[Test via Swagger UI\nor curl]
    F --> G{Happy?}
    G -->|No| A
    G -->|Yes| H([Commit and push])
```

### 1. Start the Dev Server

```bash
# Ensure venv is active
uvicorn app.main:app --reload
```

`--reload` enables hot-reloading on file changes.

### 2. Open Interactive Docs

- Swagger UI: <http://127.0.0.1:8000/docs>
- ReDoc: <http://127.0.0.1:8000/redoc>

Docs are **always accessible with no key** when `ENVIRONMENT=development` (the default).

In production (`ENVIRONMENT=production`) the same URLs return **404** unless you pass the `X-Docs-Key` header with the value of `DOCS_API_KEY`. See [Configuration Reference](Configuration-Reference#docs_api_key) for details.

To test endpoints under `/api/v1/`, you must also provide a valid `X-Init-Data` header from a Telegram Mini App.

### 3. Run Tests Continuously

```bash
# Windows PowerShell
pytest tests -v --tb=short
```

---

## Adding a New API Endpoint

```mermaid
flowchart TD
    A["1. Add Pydantic schema\napp/schemas/schemas.py"] --> B
    B["2. Add ORM model if needed\napp/models/models.py"] --> C
    C["3. Create route in\napp/api/v1/your_module.py"] --> D
    D["4. Register router in\napp/api/v1/router.py"] --> E
    E["5. Write unit tests\ntests/unit/"] --> F
    F["6. Write integration tests\ntests/integration/"] --> G
    G["7. Run full suite\npytest tests -v"] --> H
    H["8. Update API Reference\nin wiki"]
```

### Step-by-step example

**Schema** (`app/schemas/schemas.py`):

```python
class MyNewRequest(BaseModel):
    some_field: str

class MyNewResponse(BaseModel):
    ok: bool = True
    result: str
```

**Route** (`app/api/v1/my_module.py`):

```python
router = APIRouter(prefix="/my-resource", tags=["my-resource"])

@router.post("/", response_model=MyNewResponse, status_code=201)
async def create_thing(
    body: MyNewRequest,
    user: dict = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    ...
    return MyNewResponse(result="created")
```

**Register** (`app/api/v1/router.py`):

```python
from app.api.v1.my_module import router as my_router
router.include_router(my_router)
```

---

## Adding a New Database Model

1. Define the model in `app/models/models.py`, inheriting from `Base`.
2. Add relationships to related models if needed.
3. Add cascade delete on any foreign key pointing to `users.telegram_id`.
4. Generate an Alembic migration:

```bash
alembic revision --autogenerate -m "add new_table"
alembic upgrade head
```

5. Review the generated migration file in `alembic/versions/` before committing.

---

## Linting (Ruff)

The project uses [Ruff](https://docs.astral.sh/ruff/) for linting and formatting. Configuration lives in `pyproject.toml`.

```bash
# Check for lint errors
ruff check app/ tests/

# Auto-fix fixable issues
ruff check app/ tests/ --fix

# Check formatting
ruff format --check app/ tests/

# Auto-format
ruff format app/ tests/
```

CI enforces both lint and format checks on every push.

---

## Dependency Management

### Adding a production dependency

```bash
pip install <package>
pip freeze | grep <package> >> requirements.txt
```

Or edit `requirements.txt` directly with a version pin.

### Adding a dev-only dependency

Add to `requirements-dev.txt` (which already includes `-r requirements.txt`):

```bash
pip install <package>
echo "<package>>=<version>" >> requirements-dev.txt
```

---

## Code Style Conventions

| Convention | Rule |
| --- | --- |
| Formatting | Follow PEP 8; prefer black-compatible style |
| Type hints | All function signatures must have type annotations |
| Docstrings | Module-level and function-level docstrings required |
| Async | All I/O-bound code must be `async def` |
| Imports | `app.*` absolute imports only (no relative imports) |
| Sections | Separate logical sections with `# ── Section ─────` comments |

---

## IDE Recommendations

### VS Code

Recommended extensions:

- **Python** (Microsoft) — linting, IntelliSense
- **Pylance** — type checking
- **REST Client** — test endpoints from `.http` files

Select the virtual environment interpreter:

1. `Ctrl + Shift + P` → **Python: Select Interpreter**
2. Choose `.\venv\Scripts\python.exe`

### PyCharm

Mark `app/` and `tests/` as source roots. Set the project interpreter to `venv/Scripts/python.exe`.

---

## Git Workflow

```mermaid
gitGraph
    commit id: "Initial setup"
    branch develop
    checkout develop
    commit id: "Feature work"
    commit id: "Add tests"
    checkout main
    merge develop id: "Release PR"
    commit id: "v0.1.0 tag" type: HIGHLIGHT
    checkout develop
    commit id: "Bump to 0.1.1"
```

- Work on `develop` — push features, fixes, and tests.
- Create a **PR from `develop` to `main`** for each release.
- CI must pass before merging.
- Merging to `main` triggers the Release pipeline (tag + changelog + GitHub Release).
- After release, `develop` is auto-bumped to the next patch version.

See [CI/CD Pipelines](CI-CD-Pipelines) for full pipeline details.

---

## Docker Development

### Using Docker Compose

```bash
# Start PostgreSQL + app with hot-reload
docker compose up

# Start only PostgreSQL (use local venv for app)
docker compose up -d db

# Then in your venv:
alembic upgrade head
uvicorn app.main:app --reload

# Stop everything
docker compose down -v
```

### Without Docker

The SQLite workflow still works:

```bash
alembic upgrade head
uvicorn app.main:app --reload
```

---

## Manual API Testing

When testing endpoints via Swagger UI or `curl`, you must provide a valid `X-Init-Data` header. Since the `DEBUG` auth bypass is no longer available, use the provided utility script.

### Using the Auth Generator

1. Run the script to get a signed header:

   ```bash
   python scripts/gen_auth.py --user-id 12345 --username dev_user
   ```

2. Copy the resulting string.
3. In Swagger UI (`/docs`), paste it into the `X-Init-Data` field for the desired endpoint.

For more details, see the [CLI Auth Generator](CLI-Auth-Generator) documentation.

---

## Related Pages

- [Getting Started](Getting-Started) — first-time setup
- [Testing Guide](Testing-Guide) — writing and running tests
- [CI/CD Pipelines](CI-CD-Pipelines) — GitHub Actions workflow details
- [API Reference](API-Reference) — endpoint documentation to keep up-to-date
- [Database Schema](Database-Schema) — ORM model reference
- [Deployment](Deployment) — pushing to production
