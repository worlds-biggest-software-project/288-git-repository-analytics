# Data Model Suggestion 1: Normalized Relational (PostgreSQL)

> Project: Git Repository Analytics (Candidate #288)
> Approach: Fully normalized relational schema with PostgreSQL
> Generated: 2026-05-25

## Summary

A traditional normalized relational schema in PostgreSQL, following the patterns established by Gitana (the academic SQL-based Git repository inspector) and Apache DevLake's domain layer. All entities are represented as first-class tables with strict foreign key relationships, enabling powerful SQL-based analytics, joins across dimensions, and ACID-compliant writes. This is the most mature and widely understood approach for engineering analytics platforms.

## Architecture Overview

The schema follows a three-layer architecture inspired by Apache DevLake:

1. **Raw Layer** -- Stores raw JSON responses from Git forges (GitHub, GitLab, Bitbucket) for auditability and reprocessing.
2. **Staging Layer** -- Intermediate tables for ETL transformation and deduplication.
3. **Domain Layer** -- Normalized, forge-agnostic analytics tables that power dashboards and API queries.

All analytics queries run against the Domain Layer, ensuring that metrics logic is implemented once regardless of source forge.

## Key Entities and Relationships

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│  repository  │────<│    commit     │>────│   contributor    │
└─────────────┘     └──────────────┘     └─────────────────┘
       │                   │                      │
       │                   │                      │
       v                   v                      v
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│    branch    │     │ file_change  │     │  contributor_    │
│     /ref     │     │              │     │   identity      │
└─────────────┘     └──────────────┘     └─────────────────┘
       │                   │
       v                   v
┌─────────────┐     ┌──────────────┐
│  merge_event │     │     file     │
└─────────────┘     └──────────────┘
```

### Core Tables

```sql
-- Repositories being tracked
CREATE TABLE repository (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    forge_type      VARCHAR(20) NOT NULL,  -- 'github', 'gitlab', 'bitbucket'
    forge_id        VARCHAR(255) NOT NULL, -- external ID on forge
    owner           VARCHAR(255) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    default_branch  VARCHAR(255) DEFAULT 'main',
    language        VARCHAR(100),
    created_at      TIMESTAMPTZ,
    last_synced_at  TIMESTAMPTZ,
    UNIQUE (forge_type, forge_id)
);

-- Contributors (deduplicated across forges)
CREATE TABLE contributor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    display_name    VARCHAR(255) NOT NULL,
    primary_email   VARCHAR(255),
    is_bot          BOOLEAN DEFAULT FALSE,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Maps multiple forge identities to a single contributor
CREATE TABLE contributor_identity (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contributor_id  UUID NOT NULL REFERENCES contributor(id),
    forge_type      VARCHAR(20) NOT NULL,
    forge_username  VARCHAR(255),
    email           VARCHAR(255),
    UNIQUE (forge_type, forge_username)
);

-- Individual commits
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
    conventional_type VARCHAR(50),  -- 'feat', 'fix', 'chore', etc.
    UNIQUE (repository_id, sha)
);
CREATE INDEX idx_commit_repo_date ON commit(repository_id, committed_at);
CREATE INDEX idx_commit_author ON commit(author_id);

-- Commit parent relationships (supports merge commits with multiple parents)
CREATE TABLE commit_parent (
    commit_id       UUID NOT NULL REFERENCES commit(id),
    parent_sha      VARCHAR(40) NOT NULL,
    ordinal         INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (commit_id, parent_sha)
);

-- File paths tracked across renames
CREATE TABLE file (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    path            TEXT NOT NULL,
    language        VARCHAR(100),
    is_deleted      BOOLEAN DEFAULT FALSE,
    renamed_from_id UUID REFERENCES file(id),
    UNIQUE (repository_id, path)
);

-- Per-file changes within a commit
CREATE TABLE file_change (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    commit_id       UUID NOT NULL REFERENCES commit(id),
    file_id         UUID NOT NULL REFERENCES file(id),
    change_type     VARCHAR(20) NOT NULL,  -- 'added', 'modified', 'deleted', 'renamed'
    lines_added     INTEGER DEFAULT 0,
    lines_deleted   INTEGER DEFAULT 0,
    UNIQUE (commit_id, file_id)
);
CREATE INDEX idx_file_change_file ON file_change(file_id);

-- Branches and tags
CREATE TABLE ref (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    name            VARCHAR(255) NOT NULL,
    ref_type        VARCHAR(20) NOT NULL,  -- 'branch', 'tag'
    head_sha        VARCHAR(40),
    is_default      BOOLEAN DEFAULT FALSE,
    UNIQUE (repository_id, name, ref_type)
);
```

### Pull Request / Merge Request Tables

```sql
CREATE TABLE pull_request (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    forge_pr_id     INTEGER NOT NULL,
    title           TEXT,
    author_id       UUID REFERENCES contributor(id),
    state           VARCHAR(20) NOT NULL,  -- 'open', 'merged', 'closed'
    source_branch   VARCHAR(255),
    target_branch   VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL,
    merged_at       TIMESTAMPTZ,
    closed_at       TIMESTAMPTZ,
    review_comments INTEGER DEFAULT 0,
    additions       INTEGER DEFAULT 0,
    deletions       INTEGER DEFAULT 0,
    merge_commit_sha VARCHAR(40),
    cycle_time_hours NUMERIC(10,2),
    UNIQUE (repository_id, forge_pr_id)
);

CREATE TABLE pr_review (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    pull_request_id UUID NOT NULL REFERENCES pull_request(id),
    reviewer_id     UUID REFERENCES contributor(id),
    state           VARCHAR(20) NOT NULL,  -- 'approved', 'changes_requested', 'commented'
    submitted_at    TIMESTAMPTZ NOT NULL
);
```

### Computed Metrics Tables

```sql
-- Daily aggregated metrics per repository
CREATE TABLE daily_repo_metrics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    metric_date     DATE NOT NULL,
    total_commits   INTEGER DEFAULT 0,
    unique_authors  INTEGER DEFAULT 0,
    lines_added     INTEGER DEFAULT 0,
    lines_deleted   INTEGER DEFAULT 0,
    files_changed   INTEGER DEFAULT 0,
    prs_opened      INTEGER DEFAULT 0,
    prs_merged      INTEGER DEFAULT 0,
    avg_pr_cycle_hours NUMERIC(10,2),
    UNIQUE (repository_id, metric_date)
);

-- Bus factor per file (recalculated periodically)
CREATE TABLE file_ownership (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    file_id         UUID NOT NULL REFERENCES file(id),
    contributor_id  UUID NOT NULL REFERENCES contributor(id),
    ownership_pct   NUMERIC(5,2) NOT NULL,
    total_commits   INTEGER NOT NULL,
    last_commit_at  TIMESTAMPTZ,
    calculated_at   TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (file_id, contributor_id, calculated_at)
);

-- Bus factor per module/directory
CREATE TABLE module_bus_factor (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   UUID NOT NULL REFERENCES repository(id),
    module_path     TEXT NOT NULL,
    bus_factor      INTEGER NOT NULL,
    top_contributors JSONB,  -- [{contributor_id, pct}] for display
    risk_level      VARCHAR(20),  -- 'critical', 'high', 'medium', 'low'
    calculated_at   TIMESTAMPTZ DEFAULT NOW()
);

-- DORA metrics snapshots
CREATE TABLE dora_metrics (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id       UUID NOT NULL REFERENCES repository(id),
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,
    deployment_frequency NUMERIC(10,2),
    lead_time_hours     NUMERIC(10,2),
    change_failure_rate NUMERIC(5,4),
    mttr_hours          NUMERIC(10,2),
    UNIQUE (repository_id, period_start, period_end)
);
```

## Pros

- **Mature ecosystem**: PostgreSQL is battle-tested with exceptional tooling, backup/restore, replication, and monitoring.
- **Strong consistency**: ACID transactions ensure data integrity during ETL ingestion from multiple forges.
- **Powerful querying**: Complex multi-dimensional analytics (e.g., "files with highest churn owned by contributors who left") are natural in SQL with JOINs.
- **Industry precedent**: Apache DevLake, Augur (CHAOSS), and Gitana all use normalized relational schemas for git analytics, validating this approach.
- **Referential integrity**: Foreign keys prevent orphaned records (e.g., file_changes referencing non-existent commits).
- **Team familiarity**: Most engineering teams already know SQL, reducing onboarding friction.
- **Broad integration**: Grafana, Metabase, dbt, and virtually all BI tools connect natively to PostgreSQL.

## Cons

- **Schema rigidity**: Adding new metric dimensions (e.g., AI-generated code attribution) requires migrations, which can be disruptive at scale.
- **Graph queries are expensive**: Traversing the commit DAG (e.g., "find all ancestors of this commit") requires recursive CTEs, which perform poorly on deep histories (100K+ commits).
- **Write amplification**: Normalisation means a single commit ingestion touches 4-6 tables (commit, commit_parent, file_change, file, contributor_identity, etc.), increasing write latency during bulk sync.
- **Denormalisation pressure**: Dashboard queries that join 5+ tables become slow; materialized views or summary tables are needed, adding maintenance complexity.
- **Time-series aggregation**: Rolling-window queries (e.g., "30-day moving average of churn") are expressible but not optimised compared to purpose-built time-series engines.
- **Contributor deduplication**: The contributor_identity mapping table requires careful maintenance as developers change emails, usernames, or forges.

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Database | PostgreSQL 16+ |
| Migrations | Flyway or golang-migrate |
| ORM/Query | SQLAlchemy (Python) or Prisma (TypeScript) |
| ETL | Custom ingestion workers + Apache DevLake patterns |
| Dashboards | Grafana with PostgreSQL data source |
| Caching | Redis for hot metric snapshots |
| Search | PostgreSQL full-text search for commit messages |

## Migration and Scaling Considerations

### Partitioning Strategy
- Partition `commit` and `file_change` tables by `committed_at` using PostgreSQL native range partitioning (monthly or quarterly partitions).
- Partition `daily_repo_metrics` by `metric_date` for efficient time-range queries.
- Keep reference tables (`repository`, `contributor`, `file`) unpartitioned.

### Scaling Path
1. **Vertical scaling** (up to ~50 repositories, 10M commits): Single PostgreSQL instance with read replicas for dashboard queries.
2. **Read replicas** (50-500 repositories): Separate read replicas for analytics workloads; writes go to primary.
3. **Connection pooling**: PgBouncer in front of PostgreSQL for connection management.
4. **Materialized views**: Pre-compute expensive aggregations (bus factor, DORA metrics) on a schedule (hourly or daily).
5. **Citus extension** (500+ repositories): Distribute tables by `repository_id` for horizontal write scaling if needed.

### Data Retention
- Keep full commit and file_change history indefinitely (this is the core analytical asset).
- Aggregate raw data into `daily_repo_metrics` and archive raw forge API responses (Raw Layer) to object storage after 90 days.
- Retain DORA and bus factor snapshots for trend analysis (minimum 2 years).

### Estimated Storage
- ~500 bytes per commit row, ~200 bytes per file_change row.
- A repository with 100K commits and 500K file changes: ~250 MB.
- 1,000 repositories at this scale: ~250 GB (comfortably within single-node PostgreSQL).
