# Testing Guide

`trustgram-bot` has a comprehensive automated test suite powered by **pytest**. Tests run against an isolated in-memory SQLite database and mock the Telegram authentication layer — they never touch the production database or require a real bot token.

In CI (GitHub Actions), tests are enforced with a **90% minimum coverage threshold**.

---

## Test Architecture

```mermaid
graph TD
    subgraph Suite["tests/"]
        CONF["conftest.py\nShared fixtures for the whole suite"]

        subgraph Unit["tests/unit/"]
            TS["test_security.py\n_validate_init_data · get_current_user"]
            TSCH["test_schemas.py\nPydantic model validation"]
            TDB["test_database.py\nSession lifecycle · init_db"]
            TBOT["test_bot.py\nBot lifecycle · fallback handler"]
        end

        subgraph Integration["tests/integration/"]
            TK["test_api_keys.py\nPOST /register · GET /{id} · POST /otk"]
            TC["test_api_chat.py\nPOST /send · GET /inbox · DELETE /message"]
            TA["test_api_auth.py\nGET /auth/me"]
            TM["test_main.py\nGET /health · webhook endpoint"]
        end
    end

    CONF --> Unit
    CONF --> Integration
```

---

## Running the Tests

### First-Time Setup

Install test dependencies:

```bash
pip install -r requirements-dev.txt
```

### Run the Full Suite

```bash
# Linux / macOS
BOT_TOKEN="mock_token" pytest tests -v

# Windows (PowerShell)
$env:BOT_TOKEN="mock_token"; pytest tests -v
```

`BOT_TOKEN` must be set because `pydantic-settings` validates it as a required field on import. The value `mock_token` is sufficient — the real Bot API is never called during tests.

### Run with Coverage Report

Coverage is enabled by default in `pytest.ini`:

```bash
$env:BOT_TOKEN="mock_token"; pytest tests -v
```

This produces:

- A terminal summary with missing lines highlighted.
- An HTML report in `htmlcov/index.html` (open in a browser for a line-by-line view).

### Run Only Unit Tests

```bash
$env:BOT_TOKEN="mock_token"; pytest tests/unit -v
```

### Run Only Integration Tests

```bash
$env:BOT_TOKEN="mock_token"; pytest tests/integration -v
```

### Run a Single File

```bash
$env:BOT_TOKEN="mock_token"; pytest tests/unit/test_security.py -v
```

---

## Fixture Architecture (`conftest.py`)

```mermaid
sequenceDiagram
    participant PY as pytest
    participant CONF as conftest.py
    participant BOT as aiogram.Bot (patched)
    participant APP as FastAPI app
    participant DB as in-memory SQLite

    PY->>CONF: collect fixtures
    CONF->>BOT: patch("aiogram.Bot") at import time
    Note over BOT: Replaced with MagicMock<br/>No token validation
    CONF->>APP: import app.main.app
    APP-->>CONF: FastAPI instance ready

    PY->>CONF: request async_engine fixture
    CONF->>DB: create_async_engine("sqlite+aiosqlite:///:memory:")
    CONF->>DB: Base.metadata.create_all
    DB-->>CONF: tables created

    PY->>CONF: request db_session fixture
    CONF->>DB: async_sessionmaker() → AsyncSession
    DB-->>CONF: session ready

    PY->>CONF: request client fixture
    CONF->>APP: override get_db → in-memory session
    CONF->>APP: override get_current_user → MOCK_USER
    CONF->>APP: AsyncClient(ASGITransport(app))
    APP-->>CONF: test client ready

    PY->>PY: run test (uses client)

    CONF->>APP: clear dependency_overrides
    CONF->>DB: drop_all tables
    CONF->>DB: dispose engine
```

### Key Fixtures

| Fixture | Scope | Description |
| ------- | ----- | ----------- |
| `async_engine` | function | Fresh in-memory SQLite engine with all tables created |
| `db_session` | function | `AsyncSession` backed by the in-memory engine |
| `client` | function | `httpx.AsyncClient` with app dependencies overridden |
| `MOCK_USER` | module | `{"id": 12345678, "username": "test_user", ...}` |

Every fixture is **function-scoped** — each test gets a clean, independent database. There is no shared state between tests.

### aiogram Patch

The `aiogram.Bot` constructor validates the token format on instantiation. Since tests don't need a real bot, `conftest.py` patches the entire class **before any app module is imported**:

```python
_mock_bot = MagicMock()
_mock_bot.session.close = AsyncMock()
_mock_bot.set_chat_menu_button = AsyncMock()

_bot_patch = patch("aiogram.Bot", return_value=_mock_bot)
_bot_patch.start()

# Now safe to import app modules
from app.main import app
```

---

## pytest Configuration (`pytest.ini`)

```ini
[pytest]
asyncio_mode = auto
asyncio_default_fixture_loop_scope = function
testpaths = tests
addopts =
    -v
    --cov=app
    --cov-report=term-missing
    --cov-report=html:htmlcov
```

- `asyncio_mode = auto` — all `async def` test functions run as coroutines automatically (no `@pytest.mark.asyncio` needed, though it is added for clarity).
- `--cov=app` — measures coverage for the `app/` package only.
- `--cov-report=term-missing` — shows uncovered line numbers in the terminal.
- `--cov-report=html:htmlcov` — generates a browseable HTML report.

---

## Coverage Configuration (`.coveragerc`)

```ini
[run]
source = app
concurrency = thread,greenlet

[report]
exclude_lines =
    pragma: no cover
    raise NotImplementedError
    if TYPE_CHECKING:
```

`concurrency = thread,greenlet` is required for accurate coverage measurement with asyncio and SQLAlchemy's greenlet-based async mode.

---

## Unit Test Overview

### `test_security.py`

Tests `app/core/security.py` in isolation using `unittest.mock.patch` to control `settings`:

| Test | Scenario |
| ---- | -------- |
| `test_valid_signature_returns_user` | Valid HMAC → returns user dict |
| `test_missing_hash_raises_403` | No `hash` field → `HTTP 403` |
| `test_invalid_hash_raises_403` | Tampered hash → `HTTP 403` |
| `test_missing_user_field_raises_403` | Valid HMAC but no `user` field → `HTTP 403` |
| `test_no_header_raises_403` | No header → `HTTP 403` |
| `test_valid_header_delegates_to_validate` | Valid header in production → calls `_validate_init_data` |

### `test_schemas.py`

Validates Pydantic model behaviour: required fields, optional fields, type coercion, and validation errors.

### `test_database.py`

Verifies the session lifecycle: auto-commit on success, auto-rollback on exception, `init_db()` idempotency.

### `test_bot.py`

Tests the aiogram lifecycle hooks (`on_startup`, `on_shutdown`) and the fallback message handler — all against the mocked bot.

---

## Integration Test Overview

### `test_api_keys.py`

Full HTTP round-trips through the key management API:

| Test class | Scenarios |
| ---------- | --------- |
| `TestRegisterBundle` | New user 201, key rotation 201, registration without OTKs |
| `TestGetBundle` | Bundle with OTK (consumed), no OTK (null), 404 for unknown user |
| `TestRefillOTK` | Adds keys to empty pool, keys become fetchable |

### `test_api_chat.py`

Full HTTP round-trips through the messaging API:

| Test class | Scenarios |
| ---------- | --------- |
| `TestSendMessage` | Returns 201, correct `sender_id` stored |
| `TestGetInbox` | Empty inbox, only own messages, timestamp ordering |
| `TestDeleteMessage` | Delete own message, 404 for non-existent, 404 for another user's message |

### `test_api_auth.py`

Verifies `GET /api/v1/auth/me` returns the mock user dict.

### `test_main.py`

Verifies `GET /health` and the `/webhook` endpoint.

---

## Writing New Tests

### Unit test template

```python
# tests/unit/test_my_module.py
import pytest
from unittest.mock import patch

class TestMyFeature:
    def test_happy_path(self):
        with patch("app.core.config.settings") as mock_settings:
            mock_settings.some_value = "test"
            result = my_function()
        assert result == expected

    @pytest.mark.asyncio
    async def test_async_path(self):
        result = await my_async_function()
        assert result is not None
```

### Integration test template

```python
# tests/integration/test_api_my_route.py
import pytest
from httpx import AsyncClient

class TestMyRoute:
    @pytest.mark.asyncio
    async def test_returns_200(self, client: AsyncClient):
        resp = await client.get("/api/v1/my-route")
        assert resp.status_code == 200
        assert resp.json()["key"] == "expected_value"
```

The `client` fixture is automatically provided by `conftest.py` — you do not need to import it.

---

## CI Pipeline Integration

Tests run automatically on every push to `develop` and on every PR via GitHub Actions:

```bash
# CI executes (simplified):
ruff check app/ tests/           # Lint gate (must pass first)
pytest tests -v --cov=app --cov-fail-under=90  # Test + coverage gate
```

- Coverage XML is uploaded as a build artifact for each run.
- The release pipeline runs the test suite one final time before tagging.

See [CI/CD Pipelines](CI-CD-Pipelines) for full details.

---

## Related Pages

- [Architecture](Architecture) — how the modules under test are connected
- [Development Guide](Development-Guide) — local workflow including running tests
- [CI/CD Pipelines](CI-CD-Pipelines) — automated test execution in GitHub Actions
- [API Reference](API-Reference) — what each integration test is exercising
