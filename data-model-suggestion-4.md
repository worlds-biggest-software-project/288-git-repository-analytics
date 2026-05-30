# Data Model Suggestion 4: Graph Database for Commit DAGs and Contributor Networks

> Project: Git Repository Analytics (Candidate #288)
> Approach: Graph-native model using Neo4j for relationship-centric git analytics
> Generated: 2026-05-25

## Summary

A graph database approach using Neo4j that models the git commit DAG, file co-change networks, and contributor collaboration graphs as first-class graph structures. Git history is inherently a directed acyclic graph (DAG), and many of the highest-value analytics in this domain -- bus factor, knowledge silos, team coupling, architectural evolution, and contributor networks -- are fundamentally graph problems. This model excels at traversals, path-finding, and community detection that would require expensive recursive CTEs or application-level logic in a relational database. A complementary PostgreSQL instance handles time-series aggregations and tabular reporting.

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                   Neo4j (Primary)                    │
│                                                     │
│   (:Contributor)──[:AUTHORED]──>(:Commit)            │
│         │                          │                 │
│    [:COLLABORATES_WITH]       [:PARENT_OF]           │
│         │                          │                 │
│   (:Contributor)              (:Commit)              │
│                                    │                 │
│                              [:CHANGED]              │
│                                    │                 │
│                               (:File)                │
│                                    │                 │
│                          [:CO_CHANGES_WITH]           │
│                                    │                 │
│                               (:File)                │
│                                                     │
│   (:Repository)  (:Branch)  (:Module)  (:Team)      │
└─────────────────────────────────────────────────────┘
                        │
                        v
┌─────────────────────────────────────────────────────┐
│           PostgreSQL (Companion)                     │
│                                                     │
│   metric_ts (TimescaleDB)  │  dora_snapshots        │
│   daily_aggregates         │  ai_insights           │
│   export_cache             │  user_config           │
└─────────────────────────────────────────────────────┘
```

### Design Rationale

The key insight is that the most valuable analytics in this domain are relationship queries:

- **Bus factor**: "Which contributors are the only ones who have touched these files?" -- a graph reachability problem.
- **Knowledge silos**: "Find clusters of files that are only modified by a single team" -- community detection.
- **Team coupling**: "Which teams frequently modify the same files?" -- bipartite graph analysis.
- **Commit ancestry**: "Is commit A an ancestor of commit B?" -- DAG traversal.
- **Co-change analysis**: "Which files always change together?" -- edge weight in a co-change graph.
- **Contributor networks**: "Who reviews whose code? Who collaborates most?" -- social network analysis.

These queries are 10-100x faster in a graph database than in SQL with recursive CTEs.

## Graph Schema

### Node Types (Labels)

```cypher
// Repository node
(:Repository {
    id: String,
    forgeType: String,      // 'github', 'gitlab', 'bitbucket'
    owner: String,
    name: String,
    defaultBranch: String,
    language: String,
    createdAt: DateTime,
    lastSyncedAt: DateTime
})

// Commit node
(:Commit {
    sha: String,             // unique within repository
    message: String,
    committedAt: DateTime,
    authoredAt: DateTime,
    linesAdded: Integer,
    linesDeleted: Integer,
    filesChanged: Integer,
    isMerge: Boolean,
    conventionalType: String // 'feat', 'fix', 'chore', etc.
})

// File node (represents a file path in a repository)
(:File {
    path: String,
    language: String,
    isDeleted: Boolean,
    module: String           // derived from path, e.g., 'auth/service'
})

// Contributor node (deduplicated identity)
(:Contributor {
    id: String,
    displayName: String,
    primaryEmail: String,
    isBot: Boolean,
    team: String             // optional organisational metadata
})

// Branch/Tag reference
(:Branch {
    name: String,
    isDefault: Boolean
})

(:Tag {
    name: String,
    taggedAt: DateTime
})

// Pull Request
(:PullRequest {
    forgeId: Integer,
    title: String,
    state: String,           // 'open', 'merged', 'closed'
    createdAt: DateTime,
    mergedAt: DateTime,
    cycleTimeHours: Float
})

// Module (directory or logical grouping)
(:Module {
    path: String,
    name: String,            // last path component
    depth: Integer
})

// Team (organisational unit)
(:Team {
    name: String,
    department: String
})
```

### Relationship Types

```cypher
// Repository structure
(:Repository)-[:CONTAINS_BRANCH]->(:Branch)
(:Repository)-[:CONTAINS_FILE]->(:File)
(:Repository)-[:HAS_MODULE]->(:Module)
(:Branch)-[:HEAD_AT]->(:Commit)

// Commit DAG (the core graph structure)
(:Commit)-[:PARENT_OF]->(:Commit)        // direction: child -> parent
(:Commit)-[:BELONGS_TO]->(:Repository)

// Commit-File relationships
(:Commit)-[:CHANGED {
    changeType: String,      // 'added', 'modified', 'deleted', 'renamed'
    linesAdded: Integer,
    linesDeleted: Integer
}]->(:File)

// File structure
(:File)-[:IN_MODULE]->(:Module)
(:Module)-[:CHILD_OF]->(:Module)          // directory hierarchy

// File renames (preserves lineage)
(:File)-[:RENAMED_FROM]->(:File)

// Contributor relationships
(:Contributor)-[:AUTHORED]->(:Commit)
(:Contributor)-[:COMMITTED]->(:Commit)    // committer (may differ from author)
(:Contributor)-[:MEMBER_OF]->(:Team)

// Derived / computed relationships (created by analytics pipelines)
(:File)-[:CO_CHANGES_WITH {
    frequency: Integer,       // number of commits where both files changed
    strength: Float,          // Jaccard similarity or lift
    lastCoChange: DateTime
}]->(:File)

(:Contributor)-[:COLLABORATES_WITH {
    sharedCommits: Integer,
    sharedFiles: Integer,
    reviewCount: Integer
}]->(:Contributor)

(:Contributor)-[:OWNS {
    ownershipPct: Float,
    totalCommits: Integer,
    lastCommitAt: DateTime
}]->(:File)

(:Contributor)-[:OWNS_MODULE {
    ownershipPct: Float,
    busFactor: Integer,
    riskLevel: String
}]->(:Module)

// Pull request relationships
(:PullRequest)-[:OPENED_BY]->(:Contributor)
(:PullRequest)-[:REVIEWED_BY {
    state: String,
    submittedAt: DateTime
}]->(:Contributor)
(:PullRequest)-[:MERGES_INTO]->(:Branch)
(:PullRequest)-[:INCLUDES_COMMIT]->(:Commit)
```

## Example Cypher Queries

### Bus Factor Analysis
```cypher
// Find modules with bus factor = 1 (critical risk)
MATCH (m:Module)<-[:IN_MODULE]-(f:File)<-[:CHANGED]-(c:Commit)<-[:AUTHORED]-(contrib:Contributor)
WHERE c.committedAt > datetime() - duration('P6M')  // last 6 months
WITH m, collect(DISTINCT contrib) AS contributors, count(DISTINCT f) AS fileCount
WHERE size(contributors) = 1
RETURN m.path AS module, contributors[0].displayName AS soleOwner,
       fileCount AS filesAtRisk
ORDER BY fileCount DESC;
```

### Commit DAG Traversal
```cypher
// Find all ancestors of a commit (efficient DAG walk)
MATCH path = (c:Commit {sha: $sha})-[:PARENT_OF*1..50]->(ancestor:Commit)
RETURN ancestor.sha, ancestor.committedAt, ancestor.message
ORDER BY ancestor.committedAt DESC;
```

### Co-Change Detection
```cypher
// Find files that frequently change together
MATCH (f1:File)<-[:CHANGED]-(c:Commit)-[:CHANGED]->(f2:File)
WHERE f1.path < f2.path  // avoid duplicates
  AND c.committedAt > datetime() - duration('P3M')
WITH f1, f2, count(c) AS coChangeCount
WHERE coChangeCount > 5
RETURN f1.path, f2.path, coChangeCount
ORDER BY coChangeCount DESC
LIMIT 50;
```

### Knowledge Silo Detection
```cypher
// Find files only touched by one team
MATCH (f:File)<-[:CHANGED]-(c:Commit)<-[:AUTHORED]-(contrib:Contributor)-[:MEMBER_OF]->(t:Team)
WHERE c.committedAt > datetime() - duration('P6M')
WITH f, collect(DISTINCT t) AS teams, count(DISTINCT contrib) AS authorCount
WHERE size(teams) = 1
RETURN f.path, teams[0].name AS owningTeam, authorCount
ORDER BY authorCount DESC;
```

### Contributor Collaboration Network
```cypher
// Build collaboration graph (contributors who work on same files)
MATCH (c1:Contributor)-[:AUTHORED]->(:Commit)-[:CHANGED]->(f:File)<-[:CHANGED]-(:Commit)<-[:AUTHORED]-(c2:Contributor)
WHERE c1 <> c2
WITH c1, c2, count(DISTINCT f) AS sharedFiles
WHERE sharedFiles > 3
RETURN c1.displayName, c2.displayName, sharedFiles
ORDER BY sharedFiles DESC;
```

### Architectural Evolution
```cypher
// Track how module dependencies change over time
MATCH (m1:Module)<-[:IN_MODULE]-(f1:File)<-[:CHANGED]-(c:Commit)-[:CHANGED]->(f2:File)-[:IN_MODULE]->(m2:Module)
WHERE m1 <> m2
WITH m1, m2, c.committedAt AS when,
     date(c.committedAt) AS commitDate
RETURN m1.path AS source, m2.path AS target,
       commitDate.year AS year, commitDate.month AS month,
       count(*) AS coupling
ORDER BY year, month;
```

### Path-Based Impact Analysis
```cypher
// Given a file change, find all related files through co-change relationships
MATCH (f:File {path: $filePath})-[:CO_CHANGES_WITH*1..2]-(related:File)
WHERE related <> f
RETURN related.path, related.module,
       reduce(s = 1.0, r IN relationships(path) | s * r.strength) AS impactScore
ORDER BY impactScore DESC
LIMIT 20;
```

## Companion PostgreSQL Schema

The graph database excels at relationship queries but is not optimal for time-series aggregation or tabular reporting. A companion PostgreSQL instance handles these workloads.

```sql
-- Time-series metrics (synced from Neo4j via ETL)
CREATE TABLE metric_ts (
    time            TIMESTAMPTZ NOT NULL,
    repository_id   VARCHAR(255) NOT NULL,
    metric_name     VARCHAR(100) NOT NULL,
    metric_value    DOUBLE PRECISION NOT NULL,
    dimensions      JSONB DEFAULT '{}'
);
-- Use TimescaleDB hypertable if available

-- DORA metrics (computed from graph + deployment data)
CREATE TABLE dora_snapshot (
    repository_id       VARCHAR(255) NOT NULL,
    period_start        DATE NOT NULL,
    period_end          DATE NOT NULL,
    deployment_frequency NUMERIC(10,2),
    lead_time_hours     NUMERIC(10,2),
    change_failure_rate NUMERIC(5,4),
    mttr_hours          NUMERIC(10,2),
    PRIMARY KEY (repository_id, period_start)
);

-- AI-generated insights
CREATE TABLE ai_insight (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    repository_id   VARCHAR(255) NOT NULL,
    insight_type    VARCHAR(100) NOT NULL,
    generated_at    TIMESTAMPTZ DEFAULT NOW(),
    content         JSONB NOT NULL
);

-- Dashboard configuration and user settings
CREATE TABLE user_config (
    user_id         UUID PRIMARY KEY,
    settings        JSONB DEFAULT '{}'
);
```

## Pros

- **Natural domain fit**: Git is a DAG. Contributor relationships form a social graph. File co-changes form a network. Graph databases model these structures natively.
- **10-100x faster graph queries**: Bus factor, knowledge silo detection, co-change analysis, and contributor network queries that require recursive CTEs in SQL are simple, indexed traversals in Neo4j.
- **Whiteboard-to-schema mapping**: The node-relationship model maps directly to how engineers think about repository structures, making the schema intuitive and self-documenting.
- **Built-in graph algorithms**: Neo4j's Graph Data Science library includes PageRank (contributor importance), community detection (team clustering), centrality (bottleneck identification), and pathfinding -- directly applicable to repository analytics.
- **Dynamic relationship discovery**: Creating new derived relationships (e.g., `CO_CHANGES_WITH`) is a single Cypher query, not a schema migration + ETL pipeline.
- **Visual exploration**: Neo4j Browser and Bloom provide built-in visualisation of contributor networks and file coupling graphs, reducing front-end development effort.
- **Flexible schema**: Adding properties to nodes or relationships requires no migration. New node types (e.g., `:CIBuild`, `:Deployment`) integrate by adding relationships to existing nodes.

## Cons

- **Dual database operational overhead**: Running Neo4j + PostgreSQL doubles infrastructure complexity, monitoring, backup procedures, and required team expertise.
- **Neo4j licensing**: Neo4j Community Edition lacks clustering, role-based access control, and some Graph Data Science algorithms. Enterprise Edition is commercially licensed (significant cost). Alternative: use Apache AGE (graph extension for PostgreSQL) to avoid a separate database.
- **Weak time-series support**: Neo4j has no native time-bucketing, continuous aggregates, or compression for time-series data. All temporal aggregation must go through PostgreSQL.
- **Write throughput**: Neo4j write performance (5K-20K nodes/sec) is lower than PostgreSQL bulk inserts (50K-200K rows/sec). Initial repository ingestion is slower.
- **No standard query language across databases**: Cypher (Neo4j) and SQL (PostgreSQL) are different languages. Application code must maintain two query layers.
- **Limited managed hosting**: Neo4j Aura (managed cloud) is available but less mature and less flexible than managed PostgreSQL offerings (RDS, Cloud SQL, Supabase).
- **Self-hosted complexity**: Privacy-first on-premise deployments must run both Neo4j and PostgreSQL, increasing ops burden for the exact audience that values simplicity.
- **Graph database learning curve**: Most engineering teams are familiar with SQL but not Cypher or graph modelling patterns.

## Technology Recommendations

| Component | Recommendation |
|-----------|---------------|
| Graph Database | Neo4j 5.x (Enterprise for production) or Apache AGE 1.x (PostgreSQL extension, avoids separate database) |
| Companion DB | PostgreSQL 16+ with TimescaleDB |
| Graph Algorithms | Neo4j Graph Data Science library (PageRank, Louvain, betweenness centrality) |
| Query Language | Cypher (Neo4j) or openCypher (AGE) |
| Visualisation | Neo4j Bloom (built-in) or D3.js / Sigma.js for custom graph UIs |
| ETL | Custom ingestion workers: Git forge -> Neo4j (graph) + PostgreSQL (metrics) |
| API | GraphQL (natural fit for graph-shaped data, field selection maps to graph traversals) |
| Framework | Neo4j JavaScript Driver or Python `neo4j` driver |

### Apache AGE Alternative

For teams that want graph query power without a separate database, Apache AGE adds openCypher support to PostgreSQL:

```sql
-- Enable AGE extension
CREATE EXTENSION age;
LOAD 'age';
SET search_path = ag_catalog, "$user", public;

-- Create graph
SELECT create_graph('git_analytics');

-- Create nodes
SELECT * FROM cypher('git_analytics', $$
    CREATE (c:Commit {sha: 'abc123', message: 'feat: add auth', committedAt: '2026-05-20'})
    RETURN c
$$) AS (c agtype);

-- Query with Cypher inside PostgreSQL
SELECT * FROM cypher('git_analytics', $$
    MATCH (contrib:Contributor)-[:AUTHORED]->(c:Commit)-[:CHANGED]->(f:File)
    WHERE c.committedAt > '2026-01-01'
    RETURN contrib.displayName, count(DISTINCT f) AS filesOwned
    ORDER BY filesOwned DESC
$$) AS (name agtype, files agtype);
```

This eliminates the dual-database problem while preserving Cypher query semantics.

## Migration and Scaling Considerations

### Data Loading Strategy
1. **Initial bulk load**: Use Neo4j's `neo4j-admin database import` for fastest initial ingestion (100K+ nodes/sec from CSV).
2. **Incremental sync**: Periodic Cypher `MERGE` operations for new commits, with idempotency on SHA.
3. **Derived relationship refresh**: Run co-change and ownership relationship computations nightly as batch Cypher queries.

### Neo4j Scaling
- **Read replicas**: Neo4j supports read replicas for dashboard query scaling.
- **Fabric (federated queries)**: Query across multiple Neo4j databases (one per large organisation) from a single endpoint.
- **Memory planning**: Neo4j performs best when the graph fits in memory. A repository with 100K commits, 500K file changes, and 50K files requires ~2 GB of heap. 1,000 repositories: ~500 GB -- may exceed single-node memory, requiring Fabric or selective loading.

### Migration Path from Relational
If starting with a relational MVP (Suggestion 1) and migrating to graph later:
1. Export commits, files, contributors as CSV from PostgreSQL.
2. Bulk import into Neo4j with `neo4j-admin`.
3. Create derived relationships (CO_CHANGES_WITH, OWNS) via batch Cypher.
4. Redirect graph-specific queries (bus factor, coupling) to Neo4j while keeping time-series in PostgreSQL.

### Estimated Infrastructure (1,000 repositories)
- Neo4j: ~500 GB storage, 64-128 GB RAM recommended for in-memory graph operations.
- PostgreSQL companion: ~100 GB for metrics and config.
- Ingestion workers: 2-4 workers handling ~500 events/sec sustained.
- Neo4j Enterprise license: contact Neo4j for pricing (significant for self-hosted).
- Alternative (AGE): 0 additional licensing, ~400 GB total in PostgreSQL.
