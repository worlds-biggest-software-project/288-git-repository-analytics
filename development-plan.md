# Git Repository Analytics — Phased Development Plan

> Project: 288-git-repository-analytics · Created: 2026-05-30
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan synthesises `research.md`, `features.md`, `standards.md`, `README.md`, and the four
`data-model-suggestion-*.md` files. The chosen data model is **Suggestion 3 (Hybrid Relational +
JSONB + TimescaleDB)** because it serves the project's core constraint — privacy-first self-hosted
deployment on a single database engine — while still supporting forge-agnostic core entities,
efficient time-series aggregation, flexible per-forge metadata, and unstructured AI insight storage.
Graph-style queries (bus factor, co-change, contributor networks) are implemented with recursive
CTEs and pre-computed snapshot tables rather than requiring a second database, keeping the ops
burden low for on-premise users.

---

## Core Requirements (extracted)

- **What it does**: Mines Git commit history (locally cloned repos and forge APIs) to surface
  contribution patterns, code churn, repository health, bus factor / knowledge concentration,
  DORA metrics, and AI-generated plain-English insights — without per-developer SaaS pricing.
- **Who uses it**: Engineering managers, VPs of Engineering, platform teams, CTOs (incl. M&A due
  diligence). Privacy-sensitive orgs that cannot send source history to a third-party SaaS.
- **Differentiators**: Self-hosted/open-source, no developer-surveillance pricing optics,
  CHAOSS-aligned metric vocabulary, DORA-native output, and an AI layer that combines bus factor +
  churn + criticality into risk flags, executive summaries, and onboarding guides.
- **Deployment model**: Hybrid — primary target is self-hosted via Docker Compose (engine + worker
  + Postgres/TimescaleDB + web UI); the same image runs as a managed SaaS. A standalone CLI runs
  analysis against a local clone with zero server.
- **Integration surface**: GitHub (REST + GraphQL), GitLab, Bitbucket via OAuth 2.0 / PATs / GitHub
  App (JWT); direct local Git via libgit2 bindings; an LLM provider abstraction (Anthropic / OpenAI /
  local) for the AI layer.
- **Standards**: DORA, SPACE (Activity), CHAOSS, Conventional Commits v1.0.0, OpenAPI 3.1 for the
  exposed API, JSON Schema 2020-12 for exports, OAuth 2.0 (RFC 6749/6750), JWT (RFC 7519),
  ISO/IEC 25010 quality dimensions for health scoring, OWASP Top 10 for token handling, WCAG 2.2 AA
  for the dashboard.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary language | **Python 3.12** | The domain is data/analytics + LLM-heavy. Best ecosystem for Git mining (`pygit2`/libgit2), forge SDKs (`PyGithub`, `python-gitlab`), data work (`pandas`, `numpy`), and LLM SDKs. CHAOSS reference tooling (Augur) is Python, easing metric-definition alignment. |
| API framework | **FastAPI** | Async (needed for forge API fan-out and the GitHub 202-poll pattern), first-class Pydantic models, and automatic **OpenAPI 3.1** generation — a required standard. |
| Git access | **pygit2 (libgit2)** | Direct work against Git internals (packfiles, refs) is called out in the README as essential for large-repository performance; libgit2 reads commit DAGs and diffs far faster than shelling out to `git`. A `git` subprocess fallback covers environments without libgit2. |
| Database | **PostgreSQL 16 + TimescaleDB 2.x** | Single engine satisfies relational core, JSONB flexibility, and time-series hypertables (Suggestion 3). Ships as one Docker image (`timescale/timescaledb`), critical for privacy-first on-prem. Recursive CTEs cover graph queries without a second DB. |
| ORM / query | **SQLAlchemy 2.0 (async) + Alembic** | Mature, supports raw SQL for JSONB/CTE-heavy analytics and hypertable DDL via Alembic migrations. |
| Task queue | **Celery + Redis** | Repository sync, async metric computation, the GitHub statistics 202-poll/backoff loop, and LLM calls are long-running and must not block the API. Redis doubles as hot-snapshot cache. |
| LLM layer | **Provider abstraction** (`anthropic`, `openai`, Ollama) | The AI-native features (risk flags, executive summaries, onboarding guides, anomaly explanations) need a swappable backend; self-hosted users may require a local model so no source data leaves the boundary. |
| Frontend | **React 18 + TypeScript + Vite**, Recharts/visx, TanStack Query | Interactive dashboard with trend charts, hotspot heatmaps, contributor leaderboards, bus-factor risk views. WCAG 2.2 AA target. Talks only to the documented REST API. |
| Containerisation | **Docker + Docker Compose** | Primary deployment is self-hosted; Compose wires engine + worker + Postgres + Redis + UI. |
| Testing | **pytest + pytest-asyncio + testcontainers** (Python); **Vitest + Testing Library + Playwright** (frontend) | testcontainers spins real Postgres/TimescaleDB for integration tests; Playwright covers dashboard E2E. |
| Code quality | **Ruff (lint+format), mypy** (Python); **ESLint + Prettier, tsc** (frontend) | Standard, fast, strict typing for a data-correctness-sensitive domain. |
| Package mgmt | **uv / pyproject.toml** (Python); **pnpm** (frontend) | Fast, reproducible installs. |
| Config/secrets | **pydantic-settings** + env vars; tokens **encrypted at rest** (Fernet/`cryptography`) | OWASP A02 and the Waydev breach mandate no plaintext token storage. |
| CLI | **Typer** | Shares the analytics core; `gra analyze ./repo` runs zero-server local analysis and prints/export reports. |

### Project Structure

```
git-repository-analytics/
├── pyproject.toml
├── uv.lock
├── Dockerfile                       # engine + worker image
├── docker-compose.yml               # postgres/timescale + redis + api + worker + web
├── alembic.ini
├── .env.example
├── README.md
├── openapi.json                     # generated artefact, committed for SDK gen
├── migrations/                      # Alembic revisions (incl. hypertable + continuous aggregates)
│   └── versions/
├── src/
│   └── gra/
│       ├── __init__.py
│       ├── config.py                # pydantic-settings
│       ├── db/
│       │   ├── session.py           # async engine/session factory
│       │   ├── models.py            # SQLAlchemy ORM (repository, commit, file, ...)
│       │   └── schemas.py           # Pydantic DTOs + JSONB sub-schemas (Zod-equivalent)
│       ├── git/
│       │   ├── repo.py              # pygit2 wrapper, subprocess fallback
│       │   ├── walker.py            # commit DAG walk -> normalized commit/file_change records
│       │   ├── diff.py             # per-file added/deleted, rename detection
│       │   └── true_churn.py       # "true churn" (excludes self-rewrites)
│       ├── forges/
│       │   ├── base.py             # ForgeClient protocol
│       │   ├── github.py           # REST+GraphQL, 202-poll, GitHub App JWT
│       │   ├── gitlab.py
│       │   ├── bitbucket.py
│       │   └── tokens.py           # encrypted token store (Fernet)
│       ├── parse/
│       │   └── conventional.py     # Conventional Commits v1.0.0 parser
│       ├── ingest/
│       │   ├── service.py          # orchestrates clone/fetch -> upsert
│       │   └── identity.py         # contributor dedup / identity merge
│       ├── metrics/
│       │   ├── activity.py         # commits, churn, file/module stats
│       │   ├── contributors.py     # rankings, active days
│       │   ├── hotspots.py         # change frequency x churn
│       │   ├── health.py           # ISO 25010-aligned health score
│       │   ├── bus_factor.py       # ownership %, bus factor, risk level
│       │   ├── pull_requests.py    # cycle time, review efficiency
│       │   ├── dora.py             # lead time, deploy freq, CFR, MTTR
│       │   └── anomaly.py          # churn-spike / refactor-loop detection
│       ├── ai/
│       │   ├── provider.py         # LLM provider abstraction
│       │   ├── summaries.py        # executive health summary
│       │   ├── risk.py             # risk-flag synthesis
│       │   ├── onboarding.py       # onboarding guide generation
│       │   └── prompts.py          # prompt templates
│       ├── api/
│       │   ├── main.py             # FastAPI app + OpenAPI metadata
│       │   ├── deps.py
│       │   └── routers/
│       │       ├── repositories.py
│       │       ├── metrics.py
│       │       ├── contributors.py
│       │       ├── hotspots.py
│       │       ├── bus_factor.py
│       │       ├── dora.py
│       │       ├── insights.py
│       │       └── exports.py
│       ├── tasks/
│       │   ├── app.py              # Celery app
│       │   ├── sync.py             # repository sync task
│       │   └── compute.py          # metric/snapshot computation tasks
│       ├── export/
│       │   ├── json_export.py      # JSON Schema 2020-12 payloads
│       │   ├── csv_export.py
│       │   └── schemas/            # committed JSON Schema files
│       └── cli/
│           └── main.py             # Typer CLI
├── web/                             # React + TS dashboard
│   ├── package.json
│   ├── vite.config.ts
│   └── src/
│       ├── api/                     # generated client from openapi.json
│       ├── components/
│       ├── pages/
│       └── charts/
└── tests/
    ├── conftest.py                  # testcontainers fixtures
    ├── fixtures/                     # committed sample repos / API responses
    ├── unit/
    ├── integration/
    └── e2e/
```

---

## Phase 1: Foundation, Config & Data Model

### Purpose
Establish the project skeleton, configuration, the PostgreSQL/TimescaleDB schema, and the migration
pipeline. After this phase the database can be created from scratch, the app boots, and a health
endpoint responds. Everything else builds on this schema.

### Tasks

#### 1.1 — Project scaffolding & tooling

**What**: Create the `pyproject.toml`, dependency set, Ruff/mypy config, Dockerfile, and a Compose
file with Postgres/TimescaleDB and Redis.

**Design**:
- `pyproject.toml` declares deps: `fastapi`, `uvicorn[standard]`, `sqlalchemy[asyncio]>=2`, `asyncpg`,
  `alembic`, `pydantic>=2`, `pydantic-settings`, `pygit2`, `PyGithub`, `python-gitlab`,
  `atlassian-python-api`, `celery[redis]`, `redis`, `cryptography`, `anthropic`, `openai`, `typer`,
  `httpx`. Dev: `pytest`, `pytest-asyncio`, `testcontainers[postgres]`, `ruff`, `mypy`.
- `config.py`:
  ```python
  class Settings(BaseSettings):
      database_url: str = "postgresql+asyncpg://gra:gra@localhost:5432/gra"
      redis_url: str = "redis://localhost:6379/0"
      token_encryption_key: str          # base64 32-byte Fernet key, required
      llm_provider: Literal["anthropic", "openai", "ollama", "none"] = "none"
      llm_model: str = "claude-3-5-sonnet-latest"
      llm_api_key: str | None = None
      clone_dir: Path = Path("/var/lib/gra/repos")
      model_config = SettingsConfigDict(env_prefix="GRA_", env_file=".env")
  ```
- `docker-compose.yml` services: `db` (`timescale/timescaledb-ha:pg16`), `redis`, `api`, `worker`,
  `web`. `db` runs an init script enabling the `timescaledb` extension.

**Testing**:
- `Unit: Settings loads from env vars → fields populated with GRA_ prefix`
- `Unit: missing token_encryption_key → ValidationError naming the field`
- `Integration: docker compose up db → CREATE EXTENSION timescaledb succeeds`

#### 1.2 — ORM models & JSONB sub-schemas

**What**: Implement SQLAlchemy models for all core tables from Suggestion 3, plus Pydantic models
validating each JSONB payload shape at the application layer.

**Design**: Implement tables `repository`, `contributor`, `commit`, `file`, `file_change`,
`pull_request`, `pr_review` exactly as in `data-model-suggestion-3.md` (typed core columns + `meta`
JSONB; `commit.parent_shas VARCHAR(40)[]`; `contributor.identities` JSONB array). Validate JSONB with
Pydantic, e.g.:
```python
class CommitMeta(BaseModel):
    co_authors: list[str] = []
    signed: bool = False
    ai_generated_pct: float | None = None
    conventional: ConventionalParts | None = None
    forge: dict[str, Any] = {}

class ContributorIdentity(BaseModel):
    forge: Literal["github", "gitlab", "bitbucket"]
    username: str
    email: str | None = None
```
GIN indexes on `commit.meta`, `pull_request.meta`, `contributor.identities` (`jsonb_path_ops`).

**Testing**:
- `Unit: CommitMeta accepts valid dict, coerces ai_generated_pct to float`
- `Unit: ContributorIdentity rejects forge='svn' → ValidationError`
- `Integration (testcontainers): create_all → all tables + GIN indexes exist (query pg_indexes)`

#### 1.3 — Migrations, hypertables & continuous aggregates

**What**: Alembic baseline migration creating all relational tables, the `metric_ts` hypertable, and
the `daily_commit_activity` / `weekly_churn` continuous aggregates from Suggestion 3.

**Design**:
- Alembic revision runs `create_hypertable('metric_ts','time')` and the two
  `CREATE MATERIALIZED VIEW ... WITH (timescaledb.continuous)` statements via `op.execute`.
- Snapshot tables `bus_factor_snapshot`, `dora_snapshot`, `ai_insight` (Suggestion 3) included.
- Add compression policy (`compress` chunks >7 days) and retention policy (drop `metric_ts` >2y) as
  `op.execute` calls guarded by `IF timescaledb available`.

**Testing**:
- `Integration: alembic upgrade head on fresh DB → exit 0`
- `Integration: alembic upgrade head then downgrade base → no residual tables`
- `Integration: timescaledb_information.hypertables contains 'metric_ts'`

#### 1.4 — App bootstrap & health endpoint

**What**: FastAPI app with OpenAPI 3.1 metadata, DB session dependency, and `GET /healthz`.

**Design**: `GET /healthz` → `{"status":"ok","db":"ok","redis":"ok"}` (200) or 503 if a dependency
check fails. `main.py` sets `openapi_version="3.1.0"`, title, and version; a startup task writes
`openapi.json`.

**Testing**:
- `Integration: GET /healthz with deps up → 200, all "ok"`
- `Integration: GET /healthz with Redis down → 503, redis:"error"`
- `Unit: generated openapi.json has openapi == "3.1.0"`

---

## Phase 2: Git Mining Engine

### Purpose
Build the core that turns a Git history into normalized commit and file-change records — independent
of any forge or database. This is the heart of the product; it is exercised directly by the CLI and
by the ingestion service.

### Tasks

#### 2.1 — Repository access wrapper

**What**: `git/repo.py` opens a local clone via pygit2 (subprocess `git` fallback) and exposes refs,
the default branch, and a commit iterator.

**Design**:
```python
class GitRepo:
    @classmethod
    def open(cls, path: Path) -> "GitRepo": ...
    @classmethod
    def clone(cls, url: str, dest: Path, token: str | None = None) -> "GitRepo": ...
    def default_branch(self) -> str: ...
    def refs(self) -> list[Ref]: ...                 # Ref(name, type, head_sha, is_default)
    def walk(self, since_sha: str | None = None) -> Iterator[RawCommit]: ...
```
Clone uses token via authenticated HTTPS; tokens never logged. `walk` yields ancestry-ordered
commits, optionally incremental from `since_sha`.

**Testing**:
- `Fixture: open committed bare sample repo → default_branch == "main"`
- `Unit: walk yields commits newest-first; count matches fixture`
- `Unit: walk(since_sha=X) → only commits after X`
- `Integration (real, optional): clone public repo over HTTPS → succeeds`

#### 2.2 — Commit & diff extraction

**What**: `walker.py` + `diff.py` convert each commit into a `RawCommit` with per-file changes,
including rename detection.

**Design**:
```python
@dataclass
class RawFileChange:
    path: str
    previous_path: str | None     # set on rename
    change_type: Literal["added","modified","deleted","renamed"]
    lines_added: int
    lines_deleted: int

@dataclass
class RawCommit:
    sha: str
    parent_shas: list[str]
    author_name: str; author_email: str
    committer_name: str; committer_email: str
    message: str
    authored_at: datetime; committed_at: datetime
    is_merge: bool
    file_changes: list[RawFileChange]
```
Diff against first parent (skip diffs for merge commits unless `--include-merges`). Rename detection
via libgit2 `find_similar`. Binary files report 0/0 and `meta.binary=true`.

**Testing**:
- `Fixture: commit adding a file → one RawFileChange type="added", lines_deleted==0`
- `Fixture: rename commit → change_type="renamed", previous_path set`
- `Unit: merge commit → is_merge True, file_changes empty by default`
- `Unit: binary file change → lines 0/0`

#### 2.3 — Conventional Commits parser

**What**: `parse/conventional.py` parses messages per Conventional Commits v1.0.0.

**Design**:
```python
@dataclass
class ConventionalParts:
    type: str | None          # feat, fix, chore, ...
    scope: str | None
    breaking: bool
    description: str
def parse_conventional(message: str) -> ConventionalParts: ...
```
Recognise `type(scope)!: desc`, `BREAKING CHANGE:` footer. Non-conforming → all None, `breaking=False`.

**Testing**:
- `Unit: "feat(auth): add login" → type=feat, scope=auth, breaking=False`
- `Unit: "fix!: drop v1" → type=fix, breaking=True`
- `Unit: "merge branch main" → type None`

#### 2.4 — True churn calculation

**What**: `true_churn.py` computes churn that excludes immediate self-rewrites (per
truegitcodechurn), distinguishing new work from rework.

**Design**: For a window, track per-file/line additions vs. lines that overwrite the same author's
recent additions within `rewrite_window_days` (default 14). Return
`ChurnReport(new_lines, rework_lines, churn_ratio)` per file and aggregated.

**Testing**:
- `Fixture: author adds 100 lines then rewrites 30 within window → rework_lines==30`
- `Unit: rewrite outside window → counted as new work`
- `Unit: empty range → zeros, no division error`

---

## Phase 3: Ingestion, Identity & Local CLI

### Purpose
Persist mined data into the schema with idempotent upserts and contributor deduplication, and ship a
zero-server CLI. After this phase a user can run `gra analyze ./repo` and get real stored analytics —
the first end-to-end vertical slice and earliest shippable value.

### Tasks

#### 3.1 — Contributor identity resolution

**What**: `ingest/identity.py` maps `(name,email)` pairs to a deduplicated `contributor`, merging
known aliases.

**Design**:
```python
async def resolve_contributor(session, name: str, email: str,
                              forge: str | None = None, username: str | None = None) -> UUID: ...
```
Match by normalized email first, then exact display name; on new contributor create row and append to
`identities` JSONB. Detect bots (`[bot]` suffix, known bot emails) → `is_bot=True`. Provide
`merge_contributors(primary, duplicate)` for manual de-dup.

**Testing**:
- `Integration: two commits, same email diff names → one contributor, both identities recorded`
- `Unit: "dependabot[bot]" → is_bot True`
- `Integration: merge_contributors → file_change/commit author_id repointed`

#### 3.2 — Ingestion service (idempotent upsert)

**What**: `ingest/service.py` walks a `GitRepo` and upserts repository, commits, files, file_changes,
and emits `metric_ts` rows.

**Design**:
```python
async def ingest_repository(session, repo: GitRepo, repository_id: UUID,
                            since_sha: str | None = None) -> IngestResult: ...
```
Upsert on conflict keys (`repository_id,sha`; `repository_id,path`; `commit_id,file_id`). For each
commit emit `metric_ts` rows (`metric_name` in `commit|lines_added|lines_deleted|churn`, `dimensions`
carrying `contributor_id`, `file_path`, `module`). Set `commit.conventional_type` and `meta.conventional`.
Update `repository.last_synced_at` and return counts. Re-running yields zero net new rows.

**Testing**:
- `Integration: ingest fixture repo → commit/file/file_change counts match`
- `Integration: ingest twice → second run inserts 0 new commits (idempotent)`
- `Integration: metric_ts populated with commit rows carrying contributor_id dimension`

#### 3.3 — CLI: analyze, report, export

**What**: Typer CLI `gra` running analysis against a local clone using an embedded SQLite/ephemeral
Postgres or a configured DB.

**Design**:
- `gra analyze PATH [--since SHA] [--db URL]` → ingest + compute core metrics, print summary table.
- `gra report PATH [--format table|json]` → contributor rankings, churn, top hotspots.
- `gra export PATH --out report.json` → JSON Schema 2020-12 payload.
- Exit 0 on success, non-zero on error; respects `--quiet`.

**Testing**:
- `E2E: gra analyze ./fixture-repo → summary printed, exit 0`
- `E2E: gra export ... --out f.json → file validates against committed JSON Schema`
- `E2E: gra analyze /nonexistent → exit !=0, clear error`

---

## Phase 4: Core Analytics (Activity, Contributors, Hotspots, Health)

### Purpose
Implement the MVP analytics and expose them over the REST API: commit statistics, contributor
metrics/rankings, churn and change-frequency, file/module statistics, hotspots, branch/merge
analysis, and an ISO 25010-aligned repository health score.

### Tasks

#### 4.1 — Activity & churn metrics

**What**: `metrics/activity.py` computes time-bucketed commit counts, lines added/deleted, churn, and
file/module-level stats, leveraging TimescaleDB continuous aggregates.

**Design**:
```python
async def activity_series(session, repo_id, bucket: Literal["day","week","month"],
                          start, end) -> list[ActivityPoint]: ...
async def module_stats(session, repo_id) -> list[ModuleStat]: ...   # path, commits, churn, authors
```
Read from `daily_commit_activity`/`weekly_churn` where possible; module derived from file path prefix.

**Testing**:
- `Integration: ingest fixture → weekly activity_series sums match raw commit counts`
- `Unit: module_stats groups src/auth/* under module "src/auth"`
- `Unit: empty range → []`

#### 4.2 — Contributor metrics & rankings

**What**: `metrics/contributors.py` ranks contributors by commits, churn, files touched, active days.

**Design**:
```python
async def contributor_rankings(session, repo_id, start, end,
                               sort: str = "commits", exclude_bots=True) -> list[ContributorStat]: ...
```
`ContributorStat` includes first/last commit, active_days (distinct commit dates), lines added/deleted.

**Testing**:
- `Integration: rankings sorted desc by commits; bots excluded by default`
- `Unit: active_days counts distinct dates not commits`
- `Integration: exclude_bots=False includes dependabot`

#### 4.3 — Hotspots & change frequency

**What**: `metrics/hotspots.py` scores files by change frequency × churn (Code Maat / CodeScene style).

**Design**:
```python
async def file_hotspots(session, repo_id, start, end, limit=50) -> list[Hotspot]: ...
# hotspot_score = normalize(change_count) * normalize(lines_churned)
```
Return path, change_count, unique_authors, lines_churned, hotspot_score (0–1), last_changed_at.

**Testing**:
- `Integration: file changed most often with high churn ranks #1`
- `Unit: scores normalized to [0,1]`
- `Unit: file with 1 change → low but nonzero score`

#### 4.4 — Branch/merge analysis & repository health score

**What**: Branch/merge stats plus `metrics/health.py` producing an ISO/IEC 25010-aligned 0–100 health
score with sub-scores.

**Design**:
```python
@dataclass
class HealthScore:
    overall: float
    maintainability: float   # churn concentration, hotspot density
    modularity: float        # coupling / co-change spread
    knowledge_risk: float    # inverse of bus factor coverage
    activity: float          # SPACE Activity dimension
    rationale: dict[str, float]
async def repository_health(session, repo_id) -> HealthScore: ...
```
Document each sub-metric's formula in docstrings per ISO 25020-25024 measurement-method guidance.
Branch/merge analysis counts merge commits, merge ratio, active branches.

**Testing**:
- `Unit: high single-author churn → low knowledge_risk sub-score`
- `Integration: health score in [0,100], sub-scores present`
- `Unit: rationale keys map to every sub-score`

#### 4.5 — REST API for core analytics

**What**: Routers exposing the Phase 4 metrics, all in the OpenAPI 3.1 spec.

**Design** (selected endpoints, all return Pydantic models):
- `GET /repositories` → list; `POST /repositories` → register `{forge_type,url}`.
- `GET /repositories/{id}/activity?bucket=week&start=&end=`
- `GET /repositories/{id}/contributors?sort=commits&exclude_bots=true`
- `GET /repositories/{id}/hotspots?limit=50`
- `GET /repositories/{id}/health`
- `GET /repositories/{id}/branches`
Standard error envelope `{detail, code}`; 404 for unknown repo.

**Testing**:
- `Integration: GET /repositories/{id}/health → 200, schema valid`
- `Integration: unknown id → 404 with code`
- `Unit: every router operation appears in openapi.json`

---

## Phase 5: Forge Integrations & Async Sync

### Purpose
Connect to GitHub, GitLab, and Bitbucket to register and continuously sync repositories without
manual cloning, with secure token handling and background processing. Can be developed in parallel
with Phase 6.

### Tasks

#### 5.1 — Encrypted token store & forge auth

**What**: `forges/tokens.py` stores forge credentials encrypted at rest; auth helpers for OAuth 2.0,
PATs, and GitHub App JWT.

**Design**:
```python
class TokenStore:
    def put(self, owner_key: str, forge: str, token: str, refresh: str | None = None) -> None: ...
    def get(self, owner_key: str, forge: str) -> ForgeToken: ...   # decrypts
```
Fernet encryption with `GRA_TOKEN_ENCRYPTION_KEY`. GitHub App path: generate RS256 JWT (RFC 7519),
exchange for short-lived installation token, cache with expiry. Request least-privilege scopes
(`repo:read` / `read_repository` / `repository:read`). Tokens never logged (OWASP A02).

**Testing**:
- `Unit: put then get → plaintext round-trips; DB column ciphertext != plaintext`
- `Unit: GitHub App JWT has correct iss/exp claims (RFC 7519)`
- `Unit: expired installation token → refreshed before use`

#### 5.2 — Forge clients (GitHub/GitLab/Bitbucket)

**What**: `forges/base.py` protocol + three implementations fetching repo metadata, commits, PRs, and
reviews; GitHub uses GraphQL for bulk contributor traversal and handles the 202-poll pattern.

**Design**:
```python
class ForgeClient(Protocol):
    async def get_repo(self, owner: str, name: str) -> ForgeRepo: ...
    async def list_pull_requests(self, repo, since=None) -> AsyncIterator[ForgePR]: ...
    async def list_reviews(self, repo, pr_number) -> list[ForgeReview]: ...
    def clone_url(self, repo) -> str: ...
```
GitHub statistics endpoints: on `202` retry with exponential backoff until `200` (cap attempts).
GraphQL for contributor/PR bulk reads (fewer round-trips). Map forge-specific fields into `*.meta`
JSONB (e.g., `pull_request.meta.labels`, `meta.ci_status`).

**Testing**:
- `Integration (mocked httpx): GitHub 202 then 200 → returns stats, retried once`
- `Integration (mocked): list_pull_requests paginates correctly`
- `Unit: GitLab PR mapped to ForgePR with cycle_time computed from created/merged`
- `Integration (real, optional, env-gated): fetch a public repo's metadata`

#### 5.3 — Async sync tasks

**What**: Celery tasks that clone/fetch a registered repo, run ingestion, fetch PR/review data, and
schedule periodic re-sync.

**Design**:
```python
@celery.task(bind=True, max_retries=5)
def sync_repository(self, repository_id: str, full: bool = False): ...
```
Full sync clones; incremental fetches and walks from last synced SHA. Also upserts `pull_request` /
`pr_review`. Beat schedule honours `repository.sync_config.sync_interval_minutes`. Failures retry with
backoff; sync status surfaced on the repository record.

**Testing**:
- `Integration (mocked forge + local fixture): sync_repository → repo+commits+PRs persisted`
- `Integration: incremental sync after new commit → only new commit ingested`
- `Unit: task failure → retry with backoff, status="error" recorded`

#### 5.4 — Registration & sync API

**What**: Endpoints to register a repo by URL, store credentials, trigger sync, and read sync status.

**Design**:
- `POST /repositories` `{forge_type,url}` → enqueues full sync, returns repo + `sync_status:"queued"`.
- `POST /repositories/{id}/sync` → enqueue incremental sync.
- `POST /forges/{forge}/credentials` `{token}` → store encrypted (never echoed back).
- `GET /repositories/{id}/sync-status`

**Testing**:
- `Integration: POST /repositories → 202, sync task enqueued (mock Celery)`
- `Integration: POST credentials → 204, token stored encrypted, not in response`
- `Integration: GET sync-status reflects task state`

---

## Phase 6: Bus Factor, PR/Review Efficiency & DORA

### Purpose
Deliver the differentiating v1.1 analytics: bus factor / knowledge concentration, code-review and PR
cycle efficiency, and DORA metrics — the lingua franca required for engineering-management adoption.
Depends on Phase 4 (and Phase 5 for PR data); parallelisable with Phase 5's later tasks.

### Tasks

#### 6.1 — File & module ownership / bus factor

**What**: `metrics/bus_factor.py` computes per-file ownership %, per-module bus factor, and risk level,
persisting `bus_factor_snapshot`.

**Design**:
```python
async def compute_bus_factor(session, repo_id, window_days=180) -> list[ModuleBusFactor]: ...
# ownership_pct per contributor per module via recursive grouping on file paths;
# bus_factor = min contributors covering >=50% of commits in module
# risk_level: bus_factor==1 -> critical, 2 -> high, 3 -> medium, else low
```
Uses recursive CTE over `file_change` joined to `commit.author_id`. Stores full `breakdown` JSONB for
UI. CHAOSS "bus factor / contributor absence" alignment noted in docstring.

**Testing**:
- `Integration: module where one author has >50% commits → bus_factor 1, risk critical`
- `Unit: evenly split among 4 authors → bus_factor >=3, risk low/medium`
- `Integration: snapshot row written with breakdown JSONB`

#### 6.2 — PR cycle time & review efficiency

**What**: `metrics/pull_requests.py` computes PR cycle time, review latency, approvals-per-PR, and
bottleneck flags.

**Design**:
```python
@dataclass
class PRMetrics:
    median_cycle_hours: float
    median_time_to_first_review_hours: float
    avg_reviews_per_pr: float
    bottlenecks: list[str]    # e.g., "review latency p90 > 48h"
async def pr_metrics(session, repo_id, start, end) -> PRMetrics: ...
```
Cycle time = merged_at − created_at; first-review latency from `pr_review.submitted_at`.

**Testing**:
- `Integration: fixture PRs → median_cycle_hours matches hand calc`
- `Unit: PR with no reviews excluded from review-latency median`
- `Unit: high p90 latency → bottleneck string emitted`

#### 6.3 — DORA metrics

**What**: `metrics/dora.py` computes Deployment Frequency, Lead Time for Changes, Change Failure Rate,
and MTTR, persisting `dora_snapshot`.

**Design**:
```python
async def compute_dora(session, repo_id, period_start, period_end,
                       deploy_signal: DeploySignal) -> DoraSnapshot: ...
```
`DeploySignal` configurable: tags matching a regex, merges to default branch, or release events.
Lead time = commit authored_at → deploy time. CFR/MTTR from incident signal (labels or external feed);
when unavailable, fields null and flagged. Follows GitLab/Google DORA methodology; output keys match
DORA vocabulary.

**Testing**:
- `Integration: tag-based deploys → deployment_frequency = deploys/period`
- `Unit: lead_time_hours = median(deploy_time - commit_time)`
- `Unit: no incident signal → CFR/MTTR null, flagged in details JSONB`

#### 6.4 — Snapshot computation tasks & API

**What**: Celery tasks to (re)compute bus-factor and DORA snapshots on schedule; routers to read them.

**Design**:
- `GET /repositories/{id}/bus-factor`, `GET /repositories/{id}/pr-metrics`,
  `GET /repositories/{id}/dora?period_start=&period_end=`.
- `compute.recompute_snapshots(repository_id)` enqueued after each sync.

**Testing**:
- `Integration: GET /dora → 200, schema valid, matches snapshot`
- `Integration: recompute task updates snapshot timestamps`
- `Unit: endpoints present in openapi.json`

---

## Phase 7: AI-Native Insight Layer

### Purpose
Add the AI differentiators: plain-English executive health summaries, combined risk flags
(bus factor × churn × criticality), anomaly detection with explanations, and auto-generated onboarding
guides. Depends on Phases 4 and 6.

### Tasks

#### 7.1 — LLM provider abstraction

**What**: `ai/provider.py` swappable backend (Anthropic / OpenAI / Ollama / none).

**Design**:
```python
class LLMProvider(Protocol):
    async def complete(self, system: str, user: str, *, max_tokens=1024,
                       json_schema: dict | None = None) -> str: ...
def get_provider(settings) -> LLMProvider: ...   # "none" -> raises/feature-disabled
```
Local (Ollama) path keeps source data on-prem. Retries/timeouts; never sends raw source code unless a
config flag allows it (default: metrics + paths only).

**Testing**:
- `Unit: get_provider("anthropic") → AnthropicProvider`
- `Unit: provider="none" + insight request → 501/feature-disabled`
- `Integration (mocked): complete returns parsed string`

#### 7.2 — Anomaly detection

**What**: `metrics/anomaly.py` flags churn spikes and repeated-refactor loops on commit/churn series.

**Design**:
```python
async def detect_anomalies(session, repo_id) -> list[Anomaly]: ...
# z-score on rolling churn; repeated large refactors of same module within N weeks;
# Anomaly(type, severity, description, affected_files, detected_at)
```
Statistical (no LLM) detection; explanations optionally enriched by the LLM in 7.3.

**Testing**:
- `Integration: injected churn spike (>3σ) → anomaly severity warning/critical`
- `Unit: stable history → no anomalies`
- `Unit: repeated refactor of same module → "refactor loop" anomaly`

#### 7.3 — Insight generation (summaries, risk, onboarding)

**What**: `ai/summaries.py`, `ai/risk.py`, `ai/onboarding.py` build prompts from computed metrics and
store results in `ai_insight`.

**Design**: Prompt templates in `ai/prompts.py`. Example system prompt for the executive summary:
```
You are an engineering-intelligence analyst. Given repository metrics (bus factor, churn,
hotspots, DORA), write a concise plain-English health summary for a non-technical executive.
State the top three organisational risks with the owning module and the supporting numbers.
Do not invent data; use only the provided metrics.
```
Risk flags combine `module_bus_factor`, recent churn, and a criticality hint (config/service tags).
Each insight persists to `ai_insight.content` JSONB with `insight_type`, `risk_score`, `recommendations`.

**Testing**:
- `Integration (mocked LLM): generate_summary → ai_insight row, type "health_summary"`
- `Unit: risk synthesis ranks bus_factor=1 + high churn module highest`
- `Unit: onboarding guide references actual top-owned modules from metrics`

#### 7.4 — Insights API

**What**: Endpoints to trigger and read insights.

**Design**:
- `POST /repositories/{id}/insights` `{type}` → enqueue generation.
- `GET /repositories/{id}/insights?type=` → list latest insights.
- `GET /repositories/{id}/anomalies`

**Testing**:
- `Integration: POST insights → 202, task enqueued`
- `Integration: GET insights → returns stored insight`
- `Integration: provider=none → POST insights → 501`

---

## Phase 8: Dashboard, Exports & Reporting

### Purpose
Deliver the interactive web dashboard (visualisation, historical trends), the export/reporting surface
(JSON Schema 2020-12 + CSV), and a published OpenAPI 3.1 spec — completing the MVP "Visualisation &
Reporting" requirements. Depends on the API from Phases 4/6/7.

### Tasks

#### 8.1 — Frontend scaffold & API client

**What**: Vite + React + TS app with a typed client generated from `openapi.json`, routing, and layout.

**Design**: TanStack Query for data fetching; generated client in `web/src/api`. Pages: Overview,
Contributors, Hotspots, Bus Factor, DORA, Insights. WCAG 2.2 AA: semantic landmarks, keyboard nav,
contrast tokens.

**Testing**:
- `Unit (Vitest): API client typed against openapi schema (compile check)`
- `Component: layout renders nav landmarks (role="navigation")`
- `a11y: axe check on layout → no critical violations`

#### 8.2 — Dashboard views & charts

**What**: Trend charts (activity/churn over time), contributor leaderboard, hotspot heatmap, bus-factor
risk panel, DORA panel, AI insight cards.

**Design**: Recharts/visx; date-range selector drives query params; loading/empty/error states for each
panel. Hotspot heatmap colour-encodes `hotspot_score`; bus-factor panel highlights `critical` modules.

**Testing**:
- `Component: activity chart given series → renders N points`
- `Component: empty hotspots → empty-state, no crash`
- `E2E (Playwright): register repo (mock API) → overview shows metrics`

#### 8.3 — Exports & reporting

**What**: `export/` JSON (JSON Schema 2020-12) and CSV exports for contributors, hotspots, bus factor,
DORA; dashboard "Export" buttons.

**Design**:
- `GET /repositories/{id}/export?format=json|csv&dataset=contributors|hotspots|dora|bus_factor`
- JSON payloads validate against committed schemas in `export/schemas/`.
- CSV via streaming response for large datasets.

**Testing**:
- `Integration: JSON export validates against its JSON Schema`
- `Integration: CSV export has correct header row and row count`
- `E2E: dashboard export button downloads file`

#### 8.4 — Historical trend tracking & OpenAPI publish

**What**: Trend endpoints over snapshot history (health, bus factor, DORA) and a CI step publishing
`openapi.json`.

**Design**:
- `GET /repositories/{id}/trends?metric=health|bus_factor|dora&from=&to=` reads snapshot tables.
- CI regenerates and diff-checks `openapi.json`; build fails if uncommitted drift.

**Testing**:
- `Integration: trends returns ordered time series from snapshots`
- `Unit: CI openapi-drift check fails on stale committed spec`
- `Component: trend chart renders historical health line`

---

## Phase 9: Hardening, Security & Deployment

### Purpose
Make the platform production- and audit-ready: security controls, observability, performance on large
repositories, and turnkey self-hosted deployment.

### Tasks

#### 9.1 — Security hardening

**What**: AuthN/Z on the API, rate limiting, SSRF protection on user-supplied URLs, secrets handling
review.

**Design**: API key / OAuth-protected endpoints; role separation (viewer/admin). Validate and
allow-list forge/clone URLs to prevent SSRF (OWASP A10). Confirm tokens encrypted at rest (A02) and
absent from logs. Map controls to NIST SP 800-53 AC/AU/SC families in `SECURITY.md`.

**Testing**:
- `Integration: unauthenticated request to protected route → 401`
- `Unit: clone URL pointing at 169.254.169.254/internal host → rejected`
- `Unit: logs scrubbed of token values`

#### 9.2 — Observability & audit logging

**What**: Structured logging, request tracing, and an audit log (AU control family).

**Design**: JSON logs with correlation IDs; audit entries for credential changes, repo registration,
exports. Metrics endpoint (`/metrics`, Prometheus) for sync durations and task queue depth.

**Testing**:
- `Integration: credential change writes an audit entry`
- `Unit: log records carry correlation_id`
- `Integration: /metrics exposes task counters`

#### 9.3 — Large-repository performance

**What**: Validate and tune ingestion/query performance on a large history.

**Design**: Benchmark ingest of a 100K-commit repo; ensure incremental walk uses packfile-efficient
pygit2 paths; verify partition/compression policies and continuous-aggregate refresh; add indexes
where query plans show scans.

**Testing**:
- `Perf (gated): ingest 100K-commit fixture within target wall-clock; record baseline`
- `Perf: hotspot query p95 under threshold on large dataset`
- `Integration: incremental re-sync touches only new chunks`

#### 9.4 — Deployment, docs & release

**What**: Finalise Docker images, Compose, `.env.example`, install docs, and a versioned release.

**Design**: Multi-stage Dockerfile (api+worker share image; web served via nginx or static host).
Compose brings up the full stack with one command. Document self-hosted, SaaS, and CLI modes; include
backup/restore (`pg_dump` covers TimescaleDB tables). Tag a release; publish `openapi.json` and
schemas.

**Testing**:
- `E2E: docker compose up → /healthz 200, register+sync fixture repo via mock forge, dashboard loads`
- `Integration: pg_dump/pg_restore round-trip preserves hypertable data`
- `Smoke: CLI works from the published image`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Data Model        ─── required by everything
    │
Phase 2: Git Mining Engine              ─── requires Phase 1
    │
Phase 3: Ingestion, Identity & CLI      ─── requires Phases 1,2  (first shippable slice)
    │
Phase 4: Core Analytics + REST API      ─── requires Phase 3
    ├── Phase 5: Forge Integrations & Sync   ─── requires Phase 4; parallel with Phase 6
    └── Phase 6: Bus Factor, PR/Review, DORA ─── requires Phase 4 (+Phase 5 for PR data)
             │
Phase 7: AI Insight Layer               ─── requires Phases 4,6
    │
Phase 8: Dashboard, Exports & Reporting ─── requires Phases 4,6,7
    │
Phase 9: Hardening, Security & Deploy    ─── requires all prior phases
```

**Parallelism opportunities**
- Phases 5 and 6 can be built concurrently once Phase 4 lands (Phase 6 PR/review metrics need Phase 5
  PR data, but bus factor and the rest of Phase 6 do not).
- Frontend scaffold (8.1) can begin against the Phase 4 API while Phases 6–7 are in progress.
- Anomaly detection (7.2) is statistical and can be built before the LLM provider (7.1).

---

## Definition of Done (per phase)

1. All tasks in the phase implemented.
2. All unit and integration tests for the phase pass (`pytest`; `vitest`/Playwright for frontend phases).
3. Linting and formatting pass (`ruff check`, `ruff format --check`; `eslint`, `prettier --check`).
4. Type checking passes (`mypy src`; `tsc --noEmit`).
5. Docker build succeeds and `docker compose up` reaches a healthy state where the phase applies.
6. The phase's feature works end-to-end (CLI command, API endpoint, or dashboard view as relevant).
7. New configuration options documented in `.env.example` and README.
8. New API endpoints appear in the regenerated `openapi.json` (drift check passes).
9. Database changes ship as reversible Alembic migrations (upgrade and downgrade verified).
10. Security-relevant changes follow OWASP guidance (no plaintext tokens, no secrets in logs).
```
