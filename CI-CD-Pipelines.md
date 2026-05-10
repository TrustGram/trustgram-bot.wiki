# CI/CD Pipelines

`trustgram-bot` uses **GitHub Actions** for continuous integration, automated releases, and version management. This page documents every pipeline and how they connect.

---

## Pipeline Overview

```mermaid
graph LR
    subgraph Triggers
        PUSH["Push to develop"]
        PR["PR to develop / main"]
        MERGE["PR merged to main"]
        RELEASE["Release completed"]
    end

    subgraph Pipelines
        CI["CI<br/>ci.yml"]
        REL["Release<br/>release.yml"]
        BUMP["Version Bump<br/>version-bump.yml"]
    end

    PUSH --> CI
    PR --> CI
    MERGE --> REL
    RELEASE --> BUMP
```

---

## CI — Quality Gate

**File:** `.github/workflows/ci.yml`

**Triggers:** Every push to `develop` and every PR targeting `develop` or `main`.

### Jobs

| Job | Description | Dependencies |
| --- | --- | --- |
| `lint` | Runs Ruff linter and formatter check | None |
| `test` | Runs pytest with coverage, fails if < 90% | `lint` |

### Lint Job

Uses [Ruff](https://docs.astral.sh/ruff/) — a fast Python linter and formatter:

```bash
ruff check app/ tests/       # Lint rules (E, F, I, UP, B)
ruff format --check app/ tests/  # Formatting consistency
```

Configuration lives in `pyproject.toml`:

```toml
[tool.ruff]
target-version = "py310"
line-length = 120

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]
ignore = ["E501", "B008"]
```

### Test Job

- Spins up a **PostgreSQL 16** service container (available for future integration tests).
- Uses in-memory SQLite for current tests (fast, isolated).
- Enforces **90% minimum coverage** — the job fails if coverage drops below this threshold.
- Uploads `coverage.xml` as a build artifact (retained 14 days).

### Concurrency

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

If you push again while CI is running, the previous run is cancelled to save resources.

---

## Release — Tag & Publish

**File:** `.github/workflows/release.yml`

**Triggers:** When a PR from `develop` is **merged** into `main`.

### Steps

1. **Final test gate** — runs the full test suite one last time on `main`.
2. **Read version** — reads the version string from the `VERSION` file.
3. **Verify tag** — ensures `vX.Y.Z` doesn't already exist.
4. **Create Git tag** — creates an annotated tag `vX.Y.Z`.
5. **Generate changelog** — builds release notes from commit messages since the previous tag.
6. **Publish GitHub Release** — creates a release on GitHub with the changelog.

### VERSION File

The `VERSION` file at the project root is the **single source of truth** for the project version:

```text
0.1.0
```

It is read by:

- `app/main.py` — sets the FastAPI app version and `/health` response.
- `release.yml` — determines the Git tag and release name.
- `version-bump.yml` — increments the patch number after a release.

---

## Version Bump — Auto Increment

**File:** `.github/workflows/version-bump.yml`

**Triggers:** After the Release workflow completes successfully.

### Behaviour

Increments the **patch** version in `VERSION` on the `develop` branch:

```text
Release publishes v0.1.0  →  develop is bumped to 0.1.1
Release publishes v0.1.1  →  develop is bumped to 0.1.2
```

The commit message includes `[skip ci]` to avoid re-triggering the CI pipeline:

```text
chore: bump version to 0.1.1 [skip ci]
```

### Manual Version Bumps

For **minor** or **major** version bumps, edit the `VERSION` file manually on `develop` before creating the release PR:

```bash
echo "0.2.0" > VERSION
git add VERSION
git commit -m "chore: bump version to 0.2.0"
git push origin develop
```

---

## Complete Release Flow

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Develop as develop branch
    participant Main as main branch
    participant CI as CI Pipeline
    participant Rel as Release Pipeline
    participant Bump as Version Bump
    participant Render as Render

    Dev->>Develop: Push feature commits
    Develop->>CI: CI runs (lint + test)
    CI-->>Develop: ✅ Checks pass

    Dev->>Main: Create PR (develop → main)
    Main->>CI: CI runs on PR
    CI-->>Main: ✅ Ready to merge

    Dev->>Main: Merge PR
    Main->>Rel: Release pipeline triggered
    Rel->>Rel: Run final tests
    Rel->>Main: Create tag v0.1.0
    Rel->>Main: Publish GitHub Release
    Rel->>Bump: Trigger version bump
    Bump->>Develop: Commit "bump to 0.1.1"

    Main->>Render: Webhook → auto-deploy
    Render->>Render: Docker build
    Render->>Render: alembic upgrade head
    Render->>Render: Start uvicorn
```

---

## GitHub Repository Setup

### Branch Protection (main)

Configure under **Settings → Branches → Add rule**:

- Branch name pattern: `main`
- ✅ Require a pull request before merging
- ✅ Require status checks to pass before merging
  - Select: `Lint (Ruff)` and `Test (pytest)`
- ✅ Require branches to be up to date before merging

### Secrets & Variables

No repository secrets are required for CI — tests use mock tokens. The `GITHUB_TOKEN` is automatically provided by GitHub Actions.

---

## Running Locally

You can simulate the CI pipeline locally:

```bash
# Lint
ruff check app/ tests/
ruff format --check app/ tests/

# Test with coverage
$env:BOT_TOKEN="mock_token"; $env:WEBAPP_URL="https://test.example.com"
pytest tests -v --cov=app --cov-report=term-missing --cov-fail-under=90
```

---

## Related Pages

- [Deployment](Deployment) — Render setup and deployment flow
- [Testing Guide](Testing-Guide) — test architecture and fixtures
- [Development Guide](Development-Guide) — local workflow and conventions
