# Development Guide

This page covers the day-to-day development workflow, project structure, coding conventions, and tips for working efficiently with `trustgram-bot`.

---

## Project Structure

```text
trustgram-bot/
├── app/                        # Application package
│   ├── __init__.py
│   ├── main.py                 # FastAPI app, lifespan, webhook, router mount
│   │
│   ├── api/
│   │   └── v1/
│   │       ├── __init__.py
│   │       ├── router.py       # Aggregates sub-routers under /api/v1
│   │       ├── auth.py         # GET /auth/me
│   │       ├── keys.py         # POST /keys/register, GET /keys/{id}, POST /keys/otk
│   │       └── chat.py         # POST /chat/send, GET /chat/inbox, DELETE /chat/message/{id}
│   │
│   ├── bot/
│   │   ├── __init__.py
│   │   └── bot.py              # aiogram Bot, Dispatcher, handlers, lifecycle hooks
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py           # pydantic-settings Settings singleton
│   │   ├── database.py         # Async engine, session factory, Base, get_db
│   │   └── security.py         # initData HMAC validation, get_current_user dependency
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   └── models.py           # User, PublicBundle, OneTimeKey, Message ORM models
│   │
│   └── schemas/
│       ├── __init__.py
│       └── schemas.py          # Pydantic v2 request/response schemas
│
├── tests/
│   ├── __init__.py
│   ├── conftest.py             # Shared fixtures: engine, db_session, client
│   │
│   ├── unit/
│   │   ├── __init__.py
│   │   ├── test_security.py
│   │   ├── test_schemas.py
│   │   ├── test_database.py
│   │   └── test_bot.py
│   │
│   └── integration/
│       ├── __init__.py
│       ├── test_api_keys.py
│       ├── test_api_chat.py
│       ├── test_api_auth.py
│       └── test_main.py
│
├── .env                        # Local config (git-ignored)
├── .env.example                # Config template (committed)
├── .coveragerc                 # Coverage measurement config
├── pytest.ini                  # Test runner config
├── requirements.txt            # Production dependencies
├── requirements-dev.txt        # Test dependencies (includes requirements.txt)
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
4. Tables are auto-created on next server startup via `init_db()`.

For production, generate an Alembic migration instead of relying on `create_all`.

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
    branch feature/new-endpoint
    checkout feature/new-endpoint
    commit id: "Add schema"
    commit id: "Add route"
    commit id: "Add tests"
    checkout main
    merge feature/new-endpoint id: "Merge PR"
    commit id: "Tag release"
```

- Branch from `main` for every feature or fix.
- All tests must pass before merging.
- Pushes to `main` trigger automatic deployment on Render.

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
- [API Reference](API-Reference) — endpoint documentation to keep up-to-date
- [Database Schema](Database-Schema) — ORM model reference
- [Deployment](Deployment) — pushing to production
