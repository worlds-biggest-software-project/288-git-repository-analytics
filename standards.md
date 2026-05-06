# Standards & API Reference

> Project: Git Repository Analytics · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 25010:2023 — Systems and Software Quality Requirements and Evaluation (SQuaRE)**
- URL: https://www.iso.org/standard/35733.html
- Defines nine product quality characteristics including maintainability, reliability, and security. Git analytics tools that produce repository health scores should align output dimensions with this model — maintainability sub-characteristics (modularity, analysability, modifiability, testability) map directly to metrics derived from commit churn, coupling analysis, and contributor concentration.

**ISO/IEC 25020-25024 — SQuaRE Measurement Reference Model**
- URL: https://www.iso.org/standard/35747.html (series)
- Companion standards defining how to measure the quality characteristics described in ISO 25010. Analytics tools computing code quality indicators should document their measurement methods in terms compatible with this reference model to allow cross-tool comparison.

**ISO/IEC 27001:2022 — Information Security Management Systems**
- URL: https://www.iso.org/standard/82875.html
- Relevant when a Git analytics platform stores OAuth tokens, repository clones, or commit metadata on behalf of users. Several competing platforms (CodeScene, LinearB) hold SOC 2 Type II and ISO 27001 certifications. An AI-native tool handling customer repository data should plan for this certification.

### W3C & IETF Standards

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- The standard mechanism by which Git analytics tools obtain read access to GitHub, GitLab, and Bitbucket repositories on behalf of users. All major forges implement OAuth 2.0 for third-party app authorisation. Scopes are typically `repo:read` or equivalent. Waydev's 2020 breach (stolen OAuth tokens stored in a database) demonstrates why token handling must follow RFC 6749 best practices and tokens should not be stored in plaintext.

**RFC 6750 — The OAuth 2.0 Bearer Token Usage**
- URL: https://datatracker.ietf.org/doc/html/rfc6750
- Defines how bearer tokens should be transmitted in HTTP requests. Git analytics API clients authenticating to GitHub or GitLab REST APIs must comply with this standard.

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- GitHub Apps use JWT for authentication prior to obtaining installation access tokens. Analytics tools built as GitHub Apps (rather than OAuth Apps) must implement JWT generation and rotation per this RFC.

**RFC 2616 / RFC 7231 — HTTP/1.1 Semantics**
- URL: https://datatracker.ietf.org/doc/html/rfc7231
- Git's own HTTP smart protocol (documented at git-scm.com/docs/gitprotocol-http) is layered on top of standard HTTP/1.1. Analytics tools that clone or fetch repository data directly over HTTPS must implement standard HTTP semantics including caching headers and content negotiation.

**W3C WCAG 2.2 — Web Content Accessibility Guidelines**
- URL: https://www.w3.org/TR/WCAG22/
- Applicable to any web-based analytics dashboard. Engineering platforms sold to enterprise customers increasingly require WCAG 2.1 AA or 2.2 AA compliance as a procurement condition.

### Data Model & API Specifications

**OpenAPI 3.1 Specification**
- URL: https://spec.openapis.org/oas/v3.1.0
- The de-facto standard for documenting REST APIs. GitHub's REST API is specified in OpenAPI. An AI-native Git analytics tool exposing its own REST API should publish an OpenAPI 3.1 document to enable SDK generation, partner integrations, and automated testing.

**Conventional Commits v1.0.0**
- URL: https://www.conventionalcommits.org/en/v1.0.0/
- A lightweight specification for structuring commit messages (`feat:`, `fix:`, `chore:`, `BREAKING CHANGE:`) to enable automated changelog generation and semantic version inference. A Git analytics tool that analyses commit intent should implement a parser for this specification, as it is widely adopted in open-source projects. Integrates with Semantic Versioning (semver.org).

**GraphQL Specification (June 2018)**
- URL: https://spec.graphql.org/June2018/
- GitHub's primary developer API is GraphQL (github.com/octokit/graphql-schema). High-volume analytics queries — particularly those traversing contributors across many repositories — perform significantly better over GraphQL than REST because the caller can specify exactly what fields are needed. Augur and other analytics platforms use GitHub's GraphQL API for bulk data collection.

**JSON Schema (Draft 2020-12)**
- URL: https://json-schema.org/draft/2020-12/schema
- Useful for defining and validating the schema of analytics result payloads exported by the tool (contributor stats, churn metrics, hotspot reports). Ensures interoperability when downstream tools consume exported data.

### Security & Authentication Standards

**OAuth 2.0 Scopes for Git Forges**
- GitHub: `repo` (full read/write), `repo:status`, `read:org` — analytics tools should request only `repo` read scope. URL: https://docs.github.com/en/developers/apps/building-oauth-apps/scopes-for-oauth-apps
- GitLab: `read_repository`, `read_api` — URL: https://docs.gitlab.com/api/oauth2/
- Bitbucket: `repository:read` — URL: https://developer.atlassian.com/cloud/bitbucket/rest/

**OWASP Top 10 (2021)**
- URL: https://owasp.org/www-project-top-ten/
- Token storage (A02: Cryptographic Failures), insecure third-party integrations (A08: Software and Data Integrity Failures), and server-side request forgery via webhook URLs (A10: SSRF) are the most relevant categories for a Git analytics platform. The Waydev breach is a documented real-world example of A02 in this domain.

**NIST SP 800-53 Rev 5 — Security and Privacy Controls**
- URL: https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final
- Enterprise customers in regulated sectors (finance, healthcare) require that SaaS analytics tools implement controls from this catalogue. Relevant control families: AC (Access Control), AU (Audit and Accountability), SC (System and Communications Protection).

### Open Source Health Metric Standards

**CHAOSS Metrics — Community Health Analytics in Open Source Software**
- URL: https://chaoss.community/ · Metrics repo: https://github.com/chaoss/metrics
- A Linux Foundation project defining implementation-agnostic metrics for open source community health and sustainability. Categories include Evolution (commit activity, contributor growth), Risk (bus factor, contributor absence), and Diversity, Equity & Inclusion. The CHAOSS project is actively working toward formal ISO standardisation of these metrics. An AI-native Git analytics tool should align its metrics taxonomy with CHAOSS definitions to interoperate with GrimoireLab and Augur.

**OpenSSF Scorecard**
- URL: https://scorecard.dev/ · GitHub: https://github.com/ossf/scorecard · API: https://www.endorlabs.com/learn/introducing-the-openssf-scorecard-api
- Automated checks (scored 0–10) for open-source repository security health: branch protection, signed commits, code review enforcement, dependency update automation, vulnerability disclosure. Scans over 1 million repositories per week. Results are stored in BigQuery and available via a public API. A Git analytics tool could integrate Scorecard results as a security health dimension alongside churn and bus factor metrics.

**DORA Metrics — DevOps Research and Assessment**
- URL: https://dora.dev/guides/dora-metrics/
- Four canonical software delivery performance metrics: Deployment Frequency, Lead Time for Changes, Change Failure Rate, and Mean Time to Restore. Commit and merge data from Git is the primary input for Lead Time for Changes and Deployment Frequency. Any Git analytics platform targeting engineering managers must produce DORA-compatible metrics. GitLab and Google Cloud both publish DORA computation methodology.

**SPACE Framework — Developer Productivity**
- URL: https://www.microsoft.com/en-us/research/publication/the-space-of-developer-productivity-theres-more-to-it-than-you-think/ · ACM Queue: https://queue.acm.org/detail.cfm?id=3454124
- Published by researchers from Microsoft Research, GitHub, and the University of Victoria (2021). Five dimensions: Satisfaction & Well-being, Performance, Activity, Communication & Collaboration, Efficiency & Flow. Git commit activity feeds the Activity dimension. The framework specifies that no fewer than three dimensions should be measured simultaneously to avoid metric gaming — important guidance for AI-native tools that generate productivity scores.

---

## Similar Products — Developer Documentation & APIs

### GitHub REST & GraphQL API

- **Description:** GitHub's official API suite providing endpoints for repository statistics, commit history, contributor data, traffic analytics, code frequency, and participation metrics. The statistics endpoints are computed asynchronously (202 response triggers background job; retry for 200).
- **API Documentation:** https://docs.github.com/en/rest/metrics
- **Repository Statistics:** https://docs.github.com/en/rest/metrics/statistics
- **Traffic Endpoints:** https://docs.github.com/en/rest/metrics/traffic
- **Copilot Metrics:** https://docs.github.com/en/rest/copilot/copilot-metrics
- **GraphQL Schema:** https://github.com/octokit/graphql-schema
- **SDKs/Libraries:** Octokit (JavaScript: `@octokit/rest`, Python: `PyGithub`, Go: `google/go-github`, Ruby: `octokit/octokit.rb`)
- **Developer Guide:** https://docs.github.com/en/rest/guides/getting-started-with-the-rest-api
- **Standards:** REST/JSON, GraphQL, OpenAPI 3.0
- **Authentication:** GitHub App (JWT + installation token), OAuth 2.0 (RFC 6749), Personal Access Token

### GitLab REST & GraphQL API

- **Description:** GitLab's comprehensive API covering repository commits, project statistics, contribution analytics, DORA metrics, and repository analytics. Supports both SaaS (gitlab.com) and self-hosted deployments.
- **API Documentation:** https://docs.gitlab.com/api/
- **Commits API:** https://docs.gitlab.com/api/commits/
- **Project Statistics:** https://docs.gitlab.com/api/project_statistics/
- **DORA Metrics API:** https://docs.gitlab.com/api/dora/metrics/
- **Contribution Analytics:** https://docs.gitlab.com/user/group/contribution_analytics/
- **SDKs/Libraries:** `python-gitlab`, `go-gitlab`, `gitlab` (Node.js)
- **Developer Guide:** https://docs.gitlab.com/api/api_resources/
- **Standards:** REST/JSON, GraphQL
- **Authentication:** OAuth 2.0, Personal Access Tokens, Project Access Tokens

### Bitbucket Cloud REST API

- **Description:** Atlassian's Bitbucket REST API v2.0. Provides commit history, pull request data, and Code Insights (CI/CD quality annotations on PRs). Native team analytics are limited; third-party extensions fill the gap.
- **API Documentation:** https://developer.atlassian.com/cloud/bitbucket/rest/
- **Code Insights (Reports):** https://developer.atlassian.com/cloud/bitbucket/rest/api-group-reports/
- **SDKs/Libraries:** `atlassian-python-api`, `bitbucket-api` (Node.js)
- **Developer Guide:** https://developer.atlassian.com/cloud/bitbucket/
- **Standards:** REST/JSON, OpenAPI 2.0
- **Authentication:** OAuth 2.0, App Passwords, Repository Access Tokens

### Apache DevLake

- **Description:** Open-source dev data platform (Apache Incubator) that ingests data from GitHub, GitLab, Jira, Jenkins, SonarQube and others, normalises it into a unified domain model, and exposes a REST/Swagger API plus a dbt plugin for custom transformations. Implements DORA metrics out of the box.
- **API Documentation:** https://devlake.apache.org/docs/Overview/References/
- **Swagger UI:** `http://<DEVLAKE_HOST>:<PORT>/swagger/index.html` (self-hosted)
- **GitHub Plugin:** https://devlake.apache.org/docs/Plugins/github/
- **GitLab Plugin:** https://devlake.apache.org/docs/Plugins/gitlab/
- **GitHub Repository:** https://github.com/apache/incubator-devlake
- **SDKs/Libraries:** REST API; dbt integration for custom SQL transformations
- **Standards:** REST/JSON, OpenAPI (Swagger)
- **Authentication:** API key per connection; OAuth delegated to underlying forge

### CodeScene Enterprise REST API

- **Description:** CodeScene's REST API exposes hotspot analysis, code health KPIs, author statistics, team coupling metrics, and KPI trend data (the data behind CodeScene's four-factors dashboards). Swagger-based interactive documentation is bundled with on-premise installations.
- **API Documentation:** https://docs.enterprise.codescene.io/latest/integrations/rest-api.html
- **Public API (Cloud):** https://codescene.io/docs/integrations/rest-api.html
- **SDKs/Libraries:** No official SDK; REST/JSON consumed directly
- **Standards:** REST/JSON, Swagger/OpenAPI
- **Authentication:** Username + password (Swagger Authorize), API token for CI integrations

### Pluralsight Flow (formerly GitPrime) API

- **Description:** Engineering intelligence platform analysing Git commit activity, code impact, efficiency, and DORA metrics for individual developers and teams. Provides a REST API for coding metrics (coding days, commits per day, impact, efficiency) and an integrations API for connection status.
- **API Documentation:** https://help.pluralsight.com/hc/en-us/articles/24285562906260-Flow-REST-API-introduction
- **Coding Metrics API:** https://help.pluralsight.com/hc/en-us/articles/24286056249876-Legacy-Coding-metrics-API
- **Integrations API:** https://help.pluralsight.com/hc/en-us/articles/24285986280212-Integrations-API
- **SDKs/Libraries:** No official SDK; REST/JSON
- **Standards:** REST/JSON
- **Authentication:** Bearer token (API key from account settings)

### LinearB REST API

- **Description:** Engineering performance platform combining Git, Jira, and CI/CD data. REST API provides a unified interface for retrieving engineering metrics, team data, and DORA indicators.
- **API Documentation:** https://docs.linearb.io/api-overview/
- **SDKs/Libraries:** No official SDK; REST/JSON
- **Standards:** REST/JSON
- **Authentication:** API key

### GitClear Public API

- **Description:** Developer-friendly analytics platform focused on AI-era code quality (churn, wasted work, copy-paste detection). The public API currently covers repo release events, critical defects, and developer/team configuration; additional endpoints available on request.
- **API Documentation:** https://www.gitclear.com/api_reference
- **SDKs/Libraries:** No official SDK; REST/JSON
- **Standards:** REST/JSON, Bearer token
- **Authentication:** Bearer token (generated in Settings → API Dashboard)

### Augur (CHAOSS Project)

- **Description:** Python library and web service for open-source software health metrics, implementing CHAOSS metric definitions. Collects data from GitHub and GitLab via REST and GraphQL. Exposes its own REST API and stores results in a PostgreSQL database for custom querying.
- **API Documentation:** https://oss-augur.readthedocs.io/en/main/
- **GitHub Repository:** https://github.com/chaoss/augur
- **SDKs/Libraries:** Python (`augur` library); direct DB access via PostgreSQL
- **Standards:** REST/JSON, CHAOSS Metrics definitions
- **Authentication:** API key (self-hosted)

---

## Notes

**CHAOSS → ISO Transition:** The CHAOSS project is actively working to formalise its community health metrics as ISO standards (see CHAOSScast Episode 92). An AI-native tool built today should use CHAOSS definitions as the authoritative metric vocabulary, anticipating that these will become formal ISO standards within 2–4 years.

**GitHub Statistics Caching:** GitHub's repository statistics endpoints (commit activity, code frequency, contributors) are computed asynchronously. A 202 response means the background job has been queued; the caller must poll until a 200 is returned. Analytics tools must implement retry logic with appropriate backoff rather than treating 202 as an error.

**OAuth Token Security:** The Waydev breach (2020) demonstrated that storing forge OAuth tokens in a plaintext database is a critical vulnerability in this domain. Any new tool in this space should store tokens encrypted at rest, prefer short-lived tokens with refresh rotation, and follow the principle of least privilege when requesting OAuth scopes (prefer `repo:read` over full `repo`).

**DORA as the Lingua Franca:** DORA metrics have become the default reporting language for engineering performance discussions. GitLab, Google Cloud, Datadog, and Apache DevLake all implement DORA natively. A new Git analytics tool that cannot produce DORA output will face a significant adoption barrier with engineering management buyers.

**AI Code Attribution Gap:** Traditional Git analytics relies on commit authorship for contribution metrics. The rapid adoption of AI coding tools (GitHub Copilot, Cursor, etc.) means a growing fraction of committed code is AI-generated. No current standard exists for attributing AI-assisted code within Git commit metadata; this is an emerging gap that an AI-native analytics tool is well-positioned to address.
