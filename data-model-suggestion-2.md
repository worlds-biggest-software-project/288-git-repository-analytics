# Data Model Suggestion 2: Event-Sourced / CQRS Approach

> Project: Git Repository Analytics (Candidate #288)
> Approach: Event Sourcing with Command Query Responsibility Segregation
> Generated: 2026-05-25

## Summary

An event-sourced architecture where every change to repository state is captured as an immutable event in an append-only event store. CQRS separates the write path (ingesting raw forge events) from the read path (pre-computed projections optimised for specific dashboard queries). This approach is a natural fit for git analytics because git itself is fundamentally an event log -- each commit is an immutable event, and the repository state at any point is derived by replaying the event history.

## Architecture Overview

```
                    WRITE SIDE                          READ SIDE
                    
  GitHub ──┐                                    ┌── Dashboard API
  GitLab ──┤   ┌────────────┐   ┌──────────┐   ├── Bus Factor Query
  Bitbucket┤──>│  Ingestion  │──>│  Event   │──>│   Projector      │──> Read Models
  Local Git┘   │  Commands   │   │  Store   │   │   (Consumers)    │    (Views)
               └────────────┘   └──────────┘   └──────────────────┘
                                     │
                                     v
                              ┌──────────┐
                              │  Event   │
                              │  Replay  │
                              └──────────┘
```

### Core Principles

1. **Events are the source of truth** -- The event store is the canonical record. All read models are derived projections that can be rebuilt from scratch.
2. **Immutable append-only log** -- Events are never updated or deleted, only appended.
3. **Temporal queries for free** -- "What was the bus factor of this module 6 months ago?" is answered by replaying events up to that point.
4. **Read model diversity** -- Different projections serve different query patterns without compromising the write model.

## Key Entities and Event Types

### Event Store Schema

```sql
-- Core event store (append-only)
CREATE TABLE events (
    event_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       VARCHAR(255) NOT NULL,  -- e.g., 'repo:github:owner/name'
    stream_type     VARCHAR(100) NOT NULL,   -- 'repository', 'contributor'
    event_type      VARCHAR(100) NOT NULL,
    event_data      JSONB NOT NULL,
    metadata        JSONB DEFAULT '{}',      -- correlation_id, causation_id, source
    sequence_number BIGINT NOT NULL,
    occurred_at     TIMESTAMPTZ NOT NULL,
    ingested_at     TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (stream_id, sequence_number)
);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_occurred ON events(occurred_at);
CREATE INDEX idx_events_stream ON events(stream_id, sequence_number);

-- Tracks projector positions for resumable consumption
CREATE TABLE projector_checkpoints (
    projector_name  VARCHAR(100) PRIMARY KEY,
    last_event_id   UUID REFERENCES events(event_id),
    last_sequence   BIGINT NOT NULL DEFAULT 0,
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);
```

### Event Types

```typescript
// Repository lifecycle events
interface RepositoryRegistered {
  type: 'RepositoryRegistered';
  data: {
    repositoryId: string;
    forgeType: 'github' | 'gitlab' | 'bitbucket';
    owner: string;
    name: string;
    defaultBranch: string;
  };
}

// Commit events (one per commit ingested)
interface CommitIngested {
  type: 'CommitIngested';
  data: {
    repositoryId: string;
    sha: string;
    authorEmail: string;
    authorName: string;
    committerEmail: string;
    message: string;
    committedAt: string;       // ISO 8601
    parentShas: string[];
    isMerge: boolean;
    conventionalType?: string; // 'feat', 'fix', etc.
  };
}

// File change events (one per file per commit)
interface FileChanged {
  type: 'FileChanged';
  data: {
    repositoryId: string;
    commitSha: string;
    filePath: string;
    changeType: 'added' | 'modified' | 'deleted' | 'renamed';
    previousPath?: string;     // for renames
    linesAdded: number;
    linesDeleted: number;
    language?: string;
  };
}

// Pull request events
interface PullRequestOpened {
  type: 'PullRequestOpened';
  data: {
    repositoryId: string;
    prNumber: number;
    title: string;
    authorIdentity: string;
    sourceBranch: string;
    targetBranch: string;
    openedAt: string;
  };
}

interface PullRequestMerged {
  type: 'PullRequestMerged';
  data: {
    repositoryId: string;
    prNumber: number;
    mergedBy: string;
    mergedAt: string;
    mergeCommitSha: string;
    cycleTimeHours: number;
  };
}

interface PullRequestReviewed {
  type: 'PullRequestReviewed';
  data: {
    repositoryId: string;
    prNumber: number;
    reviewerIdentity: string;
    state: 'approved' | 'changes_requested' | 'commented';
    submittedAt: string;
  };
}

// Contributor identity mapping events
interface ContributorIdentityLinked {
  type: 'ContributorIdentityLinked';
  data: {
    contributorId: string;
    forgeType: string;
    username: string;
    email: string;
  };
}

// Computed / derived events (emitted by analytics processors)
interface BusFactorCalculated {
  type: 'BusFactorCalculated';
  data: {
    repositoryId: string;
    modulePath: string;
    busFactor: number;
    topContributors: Array<{ contributorId: string; percentage: number }>;
    riskLevel: 'critical' | 'high' | 'medium' | 'low';
    calculatedAt: string;
  };
}

interface AnomalyDetected {
  type: 'AnomalyDetected';
  data: {
    repositoryId: string;
    anomalyType: string;
    description: string;
    severity: 'info' | 'warning' | 'critical';
    affectedFiles?: string[];
    detectedAt: string;
  };
}
```

### Read Model Projections (CQRS Query Side)

```sql
-- Projection: Repository overview (updated by CommitIngested, PullRequestMerged)
CREATE TABLE rm_repository_overview (
    repository_id   VARCHAR(255) PRIMARY KEY,
    owner           VARCHAR(255),
    name            VARCHAR(255),
    total_commits   INTEGER DEFAULT 0,
    total_contributors INTEGER DEFAULT 0,
    total_files     INTEGER DEFAULT 0,
    total_prs_merged INTEGER DEFAULT 0,
    last_commit_at  TIMESTAMPTZ,
    health_score    NUMERIC(5,2),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

-- Projection: Daily activity metrics (updated by CommitIngested, FileChanged)
CREATE TABLE rm_daily_activity (
    repository_id   VARCHAR(255) NOT NULL,
    metric_date     DATE NOT NULL,
    commits         INTEGER DEFAULT 0,
    unique_authors  INTEGER DEFAULT 0,
    lines_added     INTEGER DEFAULT 0,
    lines_deleted   INTEGER DEFAULT 0,
    files_changed   INTEGER DEFAULT 0,
    churn_rate      NUMERIC(10,4),
    PRIMARY KEY (repository_id, metric_date)
);

-- Projection: Contributor leaderboard (updated by CommitIngested)
CREATE TABLE rm_contributor_stats (
    repository_id   VARCHAR(255) NOT NULL,
    contributor_id  VARCHAR(255) NOT NULL,
    display_name    VARCHAR(255),
    total_commits   INTEGER DEFAULT 0,
    lines_added     INTEGER DEFAULT 0,
    lines_deleted   INTEGER DEFAULT 0,
    files_touched   INTEGER DEFAULT 0,
    first_commit_at TIMESTAMPTZ,
    last_commit_at  TIMESTAMPTZ,
    active_days     INTEGER DEFAULT 0,
    PRIMARY KEY (repository_id, contributor_id)
);

-- Projection: File hotspots (updated by FileChanged)
CREATE TABLE rm_file_hotspots (
    repository_id   VARCHAR(255) NOT NULL,
    file_path       TEXT NOT NULL,
    total_changes   INTEGER DEFAULT 0,
    unique_authors  INTEGER DEFAULT 0,
    lines_churned   INTEGER DEFAULT 0,
    last_changed_at TIMESTAMPTZ,
    hotspot_score   NUMERIC(10,4),
    PRIMARY KEY (repository_id, file_path)
);

-- Projection: Bus factor per module (updated by BusFactorCalculated)
CREATE TABLE rm_bus_factor (
    repository_id   VARCHAR(255) NOT NULL,
    module_path     TEXT NOT NULL,
    bus_factor      INTEGER NOT NULL,
    risk_level      VARCHAR(20),
    top_contributors JSONB,
    calculated_at   TIMESTAMPTZ,
    PRIMARY KEY (repository_id, module_path)
);

-- Projection: DORA metrics (updated by PullRequestMerged, deployment events)
CREATE TABLE rm_dora_metrics (
    repository_id       VARCHAR(255) NOT NULL,
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,
    deployment_frequency NUMERIC(10,2),
    lead_time_hours     NUMERIC(10,2),
    change_failure_rate NUMERIC(5,4),
    mttr_hours          NUMERIC(10,2),
    PRIMARY KEY (repository_id, period_start)
);
```

## Projection Update Flow

```
Event Store          Projector                    Read Model
───────────         ──────────                   ──────────
CommitIngested ──>  ActivityProjector ──────────> rm_daily_activity
                    ContributorProjector ───────> rm_contributor_stats
                    OverviewProjector ──────────> rm_repository_overview

FileChanged ─────>  HotspotProjector ──────────> rm_file_hotspots
                    ActivityProjector ──────────> rm_daily_activity

PullRequestMerged > DORAProjector ─────────────> rm_dora_metrics
                    OverviewProjector ──────────> rm_repository_overview

BusFactorCalculated > BusFactorProjector ──────> rm_bus_factor
```

## Pros

- **Perfect audit trail**: Every ingested data point is preserved forever. "What did the bus factor look like 6 months ago?" is answered by replaying events to that timestamp.
- **Natural fit for git**: Git is inherently an event-sourced system (commits are immutable events). The data model mirrors the domain perfectly.
- **Retroactive analytics**: When new metrics are invented (e.g., AI-code attribution), a new projector can replay the entire event history to backfill the metric without re-ingesting from forges.
- **Independent read scaling**: Each read model (projection) can be stored in the most appropriate technology -- PostgreSQL for relational queries, Elasticsearch for full-text search, Redis for real-time dashboards.
- **Schema evolution without migrations**: New event types can be added without altering existing tables. New projectors can be deployed independently.
- **Fault tolerance**: If a projector crashes, it resumes from its checkpoint. The event store is the recovery mechanism.
- **Multi-tenant isolation**: Stream IDs naturally namespace events by repository/organisation.

## Cons

- **Eventual consistency**: Read models are updated asynchronously. Dashboard data may lag seconds to minutes behind real-time, which is acceptable for analytics but must be communicated.
- **Operational complexity**: Running event store + multiple projectors + read model databases is significantly more infrastructure than a single PostgreSQL instance.
- **Event schema evolution is hard**: Changing the shape of existing event types requires versioning strategies (upcasting, schema registry). Getting this wrong breaks all downstream projectors.
- **Storage growth**: The event store grows monotonically. A repository with 100K commits and 500K file changes produces ~600K events at ~1KB each = ~600 MB. At 1,000 repositories: ~600 GB of events alone, plus read model storage.
- **Rebuild time**: Replaying millions of events to rebuild a projection from scratch can take hours. Snapshotting strategies add complexity.
- **Over-engineering risk**: For an MVP serving <50 repositories, the CQRS overhead may not justify the complexity. The benefits compound at scale but the costs are immediate.
- **Debugging difficulty**: Tracing why a read model shows incorrect data requires correlating events, projector logic, and checkpoint state.

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Event Store | EventStoreDB (purpose-built) or PostgreSQL with append-only table |
| Event Bus | Apache Kafka or NATS JetStream for projector fan-out |
| Projectors | TypeScript/Node.js or Go workers consuming from event bus |
| Read Model DB | PostgreSQL for relational projections |
| Real-time views | Redis for live dashboard counters |
| Search | Elasticsearch for commit message and anomaly full-text search |
| Serialisation | JSON with schema registry (e.g., Confluent Schema Registry or custom) |
| Framework | Marten (.NET), Axon (Java), or custom (TypeScript/Go) |

## Migration and Scaling Considerations

### MVP Path
For an MVP, use PostgreSQL as both the event store and read model database. The `events` table is append-only; read model tables are in the same database. This avoids distributed systems complexity while preserving the event-sourced semantics. Migrate to dedicated infrastructure (EventStoreDB, Kafka) when throughput demands it.

### Event Store Scaling
- **Partitioning**: Partition the `events` table by `occurred_at` (monthly) for time-range scans and by `stream_id` for stream-specific replays.
- **Archival**: Events older than 2 years can be archived to object storage (Parquet format) while remaining replayable for full rebuilds.
- **Compression**: JSONB event data compresses well (2-4x) with PostgreSQL TOAST or upstream compression in Kafka.

### Projection Rebuild Strategy
- Maintain event snapshots every 100K events per stream to bound rebuild time.
- Use parallel projection rebuilds: multiple projector instances process different stream partitions concurrently.
- Target rebuild time: <30 minutes for 10M events on a single projector instance.

### Multi-Region Deployment
- Event store replication across regions for disaster recovery.
- Read models can be region-local projections consuming from a replicated event bus.
- Especially relevant for self-hosted deployments where repository data must not leave a geographic boundary.

### Estimated Infrastructure (1,000 repositories)
- Event store: ~600 GB (PostgreSQL) or ~400 GB (EventStoreDB with compression).
- Read models: ~50 GB across all projections.
- Kafka/NATS: Minimal storage (events are consumed and checkpointed).
- 3-5 projector workers processing ~1,000 events/second sustained.
