# Data Model Suggestion 3: Hybrid Relational + JSONB/Document Approach

> Project: Git Repository Analytics (Candidate #288)
> Approach: PostgreSQL with strategic JSONB columns for flexible analytics
> Generated: 2026-05-25

## Summary

A pragmatic hybrid model that uses normalised relational tables for core entities (repositories, commits, contributors) while leveraging PostgreSQL's JSONB columns for variable-structure data such as per-forge metadata, custom metric payloads, and extensible configuration. This approach captures the best of both worlds: relational integrity and SQL power where structure is known, combined with document-style flexibility where schema varies across forges, metric types, or tenant configurations. TimescaleDB hypertables are used for time-series metric storage.

## Architecture Overview

```
┌──────────────────────────────────────────────────────────┐
│                    PostgreSQL 16+                         │
│                                                          │
│  ┌────────────────┐  ┌───────────────┐  ┌─────────────┐ │
│  │  Relational    │  │   JSONB       │  │ TimescaleDB  │ │
│  │  Core Tables   │  │   Columns     │  │ Hypertables  │ │
│  │                │  │               │  │              │ │
│  │  repository    │  │  commit.meta  │  │  metric_ts   │ │
│  │  commit        │  │  file.meta    │  │  event_log   │ │
│  │  contributor   │  │  pr.meta      │  │              │ │
│  │  file          │  │  repo.config  │  │              │ │
│  │  pull_request  │  │               │  │              │ │
│  └────────────────┘  └───────────────┘  └─────────────┘ │
│                                                          │
│  GIN indexes on JSONB  │  B-tree on relational columns   │
└──────────────────────────────────────────────────────────┘
```

### Design Principles

1. **Typed columns for known, frequently queried fields** -- sha, authored_at, lines_added, contributor_id.
2. **JSONB for forge-specific, variable, or evolving data** -- GitHub check runs, GitLab pipeline metadata, custom labels, AI-generated annotations.
3. **TimescaleDB hypertables for time-series metrics** -- commit activity, churn rates, DORA snapshots, enabling efficient time-bucketed aggregations.
4. **Single database engine** -- No operational overhead of separate document stores or time-series databases.

## Key Entities and Schema

### Core Relational Tables

```sql
-- Repositories
CREATE TABLE repository (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    forge_type      VARCHAR(20) NOT NULL,
    forge_id        VARCHAR(255) NOT NULL,
    owner           VARCHAR(255) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    default_branch  VARCHAR(255) DEFAULT 'main',
    language        VARCHAR(100),
    created_at      TIMESTAMPTZ,
    last_synced_at  TIMESTAMPTZ,
    -- JSONB for forge-specific settings and metadata
    forge_meta      JSONB DEFAULT '{}',
    -- e.g., {"visibility": "private", "topics": ["api", "microservice"],
    --        "has_wiki": true, "license": "MIT",
    --        "github": {"stargazers_count": 1200, "fork_count": 340}}
    sync_config     JSONB DEFAULT '{}',
    -- e.g., {"sync_interval_minutes": 60, "excluded_paths": ["vendor/*"],
    --        "branch_filter": ["main", "develop"]}
    UNIQUE (forge_type, forge_id)
);

-- Contributors (deduplicated)
CREATE TABLE contributor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    display_name    VARCHAR(255) NOT NULL,
    primary_email   VARCHAR(255),
    is_bot          BOOLEAN DEFAULT FALSE,
    -- JSONB for identity mappings across forges
    identities      JSONB DEFAULT '[]',
    -- e.g., [{"forge": "github", "username": "jdoe", "email": "j@co.com"},
    --         {"forge": "gitlab", "username": "john.doe", "email": "john@co.com"}]
    profile_meta    JSONB DEFAULT '{}',
    -- e.g., {"team": "platform", "location": "Berlin", "start_date": "2023-01-15"}
    created_at      TIMESTAMPTZ DEFAULT NOW()
);
CREATE INDEX idx_contributor_identities ON contributor
    USING GIN (identities jsonb_path_ops);

-- Commits (typed core fields + JSONB for variable metadata)
CREATE TABLE commit (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    sha             VARCHAR(40) NOT NULL,
    author_id       UUID REFERENCES contributor(id),
    committer_id    UUID REFERENCES contributor(id),
    message         TEXT,
    committed_at    TIMESTAMPTZ NOT NULL,
    authored_at     TIMESTAMPTZ NOT NULL,
    lines_added     INTEGER DEFAULT 0,
    lines_deleted   INTEGER DEFAULT 0,
    files_changed   INTEGER DEFAULT 0,
    is_merge        BOOLEAN DEFAULT FALSE,
    parent_shas     VARCHAR(40)[] DEFAULT '{}', -- PostgreSQL array for parents
    conventional_type VARCHAR(50),
    -- JSONB for extended commit metadata
    meta            JSONB DEFAULT '{}',
    -- e.g., {"co_authors": ["alice@co.com"], "signed": true,
    --        "gpg_key_id": "ABC123",
    --        "ai_generated_pct": 0.35,
    --        "github": {"verified": true, "check_suite_status": "success"},
    --        "conventional": {"scope": "auth", "breaking": false}}
    UNIQUE (repository_id, sha)
);
CREATE INDEX idx_commit_repo_date ON commit(repository_id, committed_at);
CREATE INDEX idx_commit_author ON commit(author_id);
CREATE INDEX idx_commit_meta ON commit USING GIN (meta jsonb_path_ops);

-- Files
CREATE TABLE file (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    path            TEXT NOT NULL,
    language        VARCHAR(100),
    is_deleted      BOOLEAN DEFAULT FALSE,
    renamed_from_id UUID REFERENCES file(id),
    -- JSONB for file-level metadata
    meta            JSONB DEFAULT '{}',
    -- e.g., {"complexity_score": 42, "test_coverage_pct": 78.5,
    --        "codeowners": ["@platform-team"], "module": "auth/service"}
    UNIQUE (repository_id, path)
);

-- File changes per commit
CREATE TABLE file_change (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    commit_id       UUID NOT NULL REFERENCES commit(id),
    file_id         UUID NOT NULL REFERENCES file(id),
    change_type     VARCHAR(20) NOT NULL,
    lines_added     INTEGER DEFAULT 0,
    lines_deleted   INTEGER DEFAULT 0,
    -- JSONB for diff metadata
    meta            JSONB DEFAULT '{}',
    -- e.g., {"hunks": 3, "binary": false,
    --        "functions_changed": ["processPayment", "validateCard"]}
    UNIQUE (commit_id, file_id)
);
CREATE INDEX idx_file_change_file ON file_change(file_id);
```

### Pull Request Tables with JSONB

```sql
CREATE TABLE pull_request (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    forge_pr_id     INTEGER NOT NULL,
    title           TEXT,
    author_id       UUID REFERENCES contributor(id),
    state           VARCHAR(20) NOT NULL,
    source_branch   VARCHAR(255),
    target_branch   VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL,
    merged_at       TIMESTAMPTZ,
    closed_at       TIMESTAMPTZ,
    additions       INTEGER DEFAULT 0,
    deletions       INTEGER DEFAULT 0,
    merge_commit_sha VARCHAR(40),
    cycle_time_hours NUMERIC(10,2),
    -- JSONB for forge-specific PR data
    meta            JSONB DEFAULT '{}',
    -- e.g., {"labels": ["bug", "priority-high"],
    --        "reviewers_requested": ["alice", "bob"],
    --        "ci_status": "passed", "draft": false,
    --        "github": {"auto_merge_enabled": true},
    --        "gitlab": {"merge_when_pipeline_succeeds": true}}
    UNIQUE (repository_id, forge_pr_id)
);
CREATE INDEX idx_pr_meta ON pull_request USING GIN (meta jsonb_path_ops);

CREATE TABLE pr_review (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pull_request_id UUID NOT NULL REFERENCES pull_request(id),
    reviewer_id     UUID REFERENCES contributor(id),
    state           VARCHAR(20) NOT NULL,
    submitted_at    TIMESTAMPTZ NOT NULL,
    meta            JSONB DEFAULT '{}'
);
```

### TimescaleDB Hypertables for Time-Series Metrics

```sql
-- Enable TimescaleDB extension
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- Time-series metric storage (one row per metric per time bucket)
CREATE TABLE metric_ts (
    time            TIMESTAMPTZ NOT NULL,
    repository_id   UUID NOT NULL,
    metric_name     VARCHAR(100) NOT NULL,
    metric_value    DOUBLE PRECISION NOT NULL,
    dimensions      JSONB DEFAULT '{}',
    -- e.g., {"contributor_id": "...", "file_path": "src/auth/...",
    --        "module": "auth", "branch": "main"}
    tags            JSONB DEFAULT '{}'
);
SELECT create_hypertable('metric_ts', 'time');
CREATE INDEX idx_metric_ts_repo ON metric_ts(repository_id, time DESC);
CREATE INDEX idx_metric_ts_name ON metric_ts(metric_name, time DESC);
CREATE INDEX idx_metric_ts_dims ON metric_ts USING GIN (dimensions jsonb_path_ops);

-- Continuous aggregates for common dashboard queries
CREATE MATERIALIZED VIEW daily_commit_activity
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS day,
    repository_id,
    (dimensions->>'contributor_id')::UUID AS contributor_id,
    COUNT(*) AS commit_count,
    SUM(metric_value) FILTER (WHERE metric_name = 'lines_added') AS lines_added,
    SUM(metric_value) FILTER (WHERE metric_name = 'lines_deleted') AS lines_deleted
FROM metric_ts
WHERE metric_name IN ('commit', 'lines_added', 'lines_deleted')
GROUP BY day, repository_id, contributor_id;

-- Weekly churn aggregation
CREATE MATERIALIZED VIEW weekly_churn
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 week', time) AS week,
    repository_id,
    SUM(metric_value) FILTER (WHERE metric_name = 'lines_added') AS added,
    SUM(metric_value) FILTER (WHERE metric_name = 'lines_deleted') AS deleted,
    SUM(metric_value) FILTER (WHERE metric_name = 'churn') AS churn
FROM metric_ts
WHERE metric_name IN ('lines_added', 'lines_deleted', 'churn')
GROUP BY week, repository_id;
```

### Analytics Snapshots with JSONB

```sql
-- Bus factor snapshots (JSONB for flexible contributor breakdown)
CREATE TABLE bus_factor_snapshot (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    module_path     TEXT NOT NULL,
    bus_factor      INTEGER NOT NULL,
    risk_level      VARCHAR(20),
    calculated_at   TIMESTAMPTZ DEFAULT NOW(),
    -- Full breakdown in JSONB for rich UI rendering
    breakdown       JSONB NOT NULL
    -- e.g., {"contributors": [
    --          {"id": "...", "name": "Alice", "ownership_pct": 72.3,
    --           "commits": 234, "last_active": "2026-05-20"},
    --          {"id": "...", "name": "Bob", "ownership_pct": 18.1, ...}
    --        ],
    --        "total_files": 47, "total_lines": 12500,
    --        "recommendation": "Critical risk: Alice owns 72% of auth module"}
);

-- DORA metrics with extensible dimensions
CREATE TABLE dora_snapshot (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id       UUID NOT NULL REFERENCES repository(id),
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,
    deployment_frequency NUMERIC(10,2),
    lead_time_hours     NUMERIC(10,2),
    change_failure_rate NUMERIC(5,4),
    mttr_hours          NUMERIC(10,2),
    -- JSONB for additional DORA context and drill-down data
    details             JSONB DEFAULT '{}',
    -- e.g., {"deployments": [...], "incidents": [...],
    --        "team_breakdown": {"platform": {...}, "frontend": {...}},
    --        "trend": "improving", "percentile": "elite"}
    UNIQUE (repository_id, period_start, period_end)
);

-- AI-generated insights stored as JSONB documents
CREATE TABLE ai_insight (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    insight_type    VARCHAR(100) NOT NULL,
    -- 'health_summary', 'risk_alert', 'onboarding_guide', 'anomaly'
    generated_at    TIMESTAMPTZ DEFAULT NOW(),
    expires_at      TIMESTAMPTZ,
    content         JSONB NOT NULL
    -- e.g., {"summary": "Three engineers own 80% of the payment service...",
    --        "risk_score": 8.2, "affected_modules": ["payments/core"],
    --        "recommendations": ["Cross-train Bob on payment reconciliation"],
    --        "data_points": {"bus_factor": 1, "churn_rate": 0.34, ...}}
);
CREATE INDEX idx_ai_insight_type ON ai_insight(repository_id, insight_type);
```

## Example Queries

### Flexible metric querying with JSONB dimensions
```sql
-- Get weekly commit activity for a specific contributor
SELECT
    time_bucket('1 week', time) AS week,
    SUM(metric_value) AS commits
FROM metric_ts
WHERE repository_id = $1
  AND metric_name = 'commit'
  AND dimensions->>'contributor_id' = $2
GROUP BY week
ORDER BY week DESC
LIMIT 26;

-- Find all commits that are AI-generated above a threshold
SELECT sha, message, committed_at, meta->>'ai_generated_pct' AS ai_pct
FROM commit
WHERE repository_id = $1
  AND (meta->>'ai_generated_pct')::numeric > 0.5
ORDER BY committed_at DESC;

-- Cross-forge contributor lookup via JSONB identities
SELECT * FROM contributor
WHERE identities @> '[{"forge": "github", "username": "jdoe"}]';

-- Find PRs with specific labels (JSONB containment)
SELECT * FROM pull_request
WHERE repository_id = $1
  AND meta->'labels' ? 'security';
```

## Pros

- **Single database engine**: PostgreSQL handles relational, document, and time-series workloads (with TimescaleDB). One backup strategy, one monitoring stack, one team skill set.
- **Forge-agnostic core with forge-specific flexibility**: Core commit/PR fields are typed and indexed; GitHub-specific, GitLab-specific, or Bitbucket-specific metadata lives in JSONB without schema changes.
- **Schema evolution without migrations**: New metadata fields (e.g., `ai_generated_pct`) are added to JSONB columns without ALTER TABLE. Only promote to typed columns when query patterns stabilise.
- **Efficient time-series aggregation**: TimescaleDB continuous aggregates pre-compute daily/weekly roll-ups with automatic refresh, outperforming manual materialized views.
- **GIN indexing on JSONB**: Containment queries (`@>`, `?`) are index-accelerated, enabling fast filtering on variable metadata (labels, teams, custom tags).
- **AI insight storage**: The `ai_insight` table with JSONB `content` naturally accommodates diverse AI-generated output (summaries, risk alerts, onboarding guides) without rigid schemas.
- **Progressive denormalisation**: Start with normalised tables and selectively embed data in JSONB as access patterns become clear.

## Cons

- **JSONB query performance**: While GIN indexes help, complex JSONB path queries are slower than equivalent typed-column queries. Frequently queried JSONB fields should be promoted to typed columns.
- **No JSONB referential integrity**: Foreign keys cannot reference values inside JSONB columns. The `identities` array in `contributor` cannot enforce that referenced forge types exist.
- **JSONB storage overhead**: JSONB stores key names in every row, consuming more space than typed columns for repeated structures. A `meta` column with 10 keys across 1M rows wastes ~20 MB on repeated key strings.
- **Discipline required**: Without clear guidelines on what belongs in typed columns versus JSONB, the schema degrades into a "dump everything in meta" anti-pattern, making queries unpredictable.
- **TimescaleDB dependency**: Adding TimescaleDB means requiring the extension in all environments (dev, CI, production). Self-hosted users must install it. Not available on all managed PostgreSQL providers.
- **Testing complexity**: JSONB data shapes must be validated at the application layer (JSON Schema or Zod), not by the database. Schema drift in JSONB columns is silent.
- **Index bloat**: GIN indexes on large JSONB columns can grow substantially (2-3x the column size), requiring monitoring and periodic reindexing.

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ with TimescaleDB 2.x extension |
| JSONB validation | Zod (TypeScript) or Pydantic (Python) for application-layer schema enforcement |
| JSONB indexing | GIN with `jsonb_path_ops` for containment queries; expression indexes for frequently accessed paths |
| ORM | Prisma (TypeScript) with raw SQL for JSONB queries; or Drizzle ORM with JSONB support |
| Migrations | Prisma Migrate or golang-migrate |
| Dashboards | Grafana with PostgreSQL + TimescaleDB data sources |
| API | GraphQL (for flexible field selection matching JSONB flexibility) |

## Migration and Scaling Considerations

### Column Promotion Pattern
When a JSONB field is queried frequently enough to justify it, promote it to a typed column:

```sql
-- 1. Add the typed column
ALTER TABLE commit ADD COLUMN ai_generated_pct NUMERIC(5,4);

-- 2. Backfill from JSONB
UPDATE commit SET ai_generated_pct = (meta->>'ai_generated_pct')::numeric
WHERE meta ? 'ai_generated_pct';

-- 3. Add index
CREATE INDEX idx_commit_ai_pct ON commit(ai_generated_pct) WHERE ai_generated_pct IS NOT NULL;

-- 4. Update application to write to both column and JSONB (or remove from JSONB)
```

### TimescaleDB Scaling
- **Compression**: Enable native compression on hypertables older than 7 days (10-20x compression ratio for metric data).
- **Retention policies**: Automatically drop raw metric data older than 2 years; retain continuous aggregates indefinitely.
- **Chunk intervals**: Use 1-week chunk intervals for `metric_ts` (balancing query performance and chunk management overhead).

### Storage Estimates (1,000 repositories)
- Core relational tables: ~200 GB
- JSONB overhead: ~50 GB (meta columns across all tables)
- TimescaleDB metric_ts: ~100 GB raw, ~10 GB compressed
- GIN indexes: ~60 GB
- Total: ~420 GB on a single PostgreSQL + TimescaleDB instance

### Self-Hosted Deployment
- PostgreSQL + TimescaleDB ships as a single Docker image (`timescale/timescaledb`).
- No external dependencies beyond PostgreSQL -- critical for privacy-first on-premise deployments.
- Backup/restore with standard `pg_dump` / `pg_restore` -- TimescaleDB tables are included automatically.
