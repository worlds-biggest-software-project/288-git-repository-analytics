# Git Repository Analytics

> Candidate #288 · Researched: 2026-05-02

## Existing Products and Software Packages

| Tool | Description | Type | Pricing | Strengths / Weaknesses |
|------|-------------|------|---------|------------------------|
| CodeScene | Behavioural analysis of Git history; hotspot detection, team coupling, knowledge loss risk | SaaS | Per-developer pricing | S: industry-leading temporal analysis; W: premium price, complex onboarding |
| Git-Analytics | On-premise analytics transforming Git history into commits, churn, bus factor, and trend data | SaaS / Self-hosted | Pricing not public | S: privacy-first, on-premise option; W: limited public information |
| Code Maat | Command-line tool for mining version-control data: entity churn, author churn, coupling analysis | Open source | Free | S: foundational research tool (Adam Tornhill); W: no UI, requires scripting |
| Repowise | AI-assisted Git analysis: hotspot detection, ownership percentages, co-change pairs, commit summaries | Open source | Free | S: MCP-integrated, modern AI approach; W: alpha-stage, limited scalability |
| gitrolysis | Web-based Git analytics with code churn metrics and visualisations | SaaS | Freemium | S: accessible UI; W: narrower feature set than CodeScene |
| Axify | Engineering metrics platform covering DORA metrics and Git activity | SaaS | Usage-based | S: combines Git analytics with deployment metrics; W: newer entrant |
| LinearB | Engineering performance platform combining Git, Jira, and CI/CD data | SaaS | Per-developer | S: broad data integration; W: expensive at scale |
| Waydev | Git analytics for contribution measurement, code churn, and review velocity | SaaS | Per-developer | S: manager-friendly dashboards; W: controversy around surveillance optics |
| DevActivity | Git statistics and developer activity tracking | SaaS | Per-developer | S: detailed contribution graphs; W: focuses more on activity than code health |
| truegitcodechurn | Python script computing "true" code churn (excluding immediate self-rewrites) | Open source | Free | S: corrects a common churn measurement flaw; W: single-purpose script |

## Relevant Industry Standards or Protocols

- **DORA Metrics** — deployment frequency, lead time for changes, MTTR, and change failure rate; Git commit and merge data is the primary input for lead time and deployment frequency calculations
- **SPACE Framework** — Microsoft Research's developer productivity framework (Satisfaction, Performance, Activity, Communication, Efficiency); Git analytics feeds the Activity dimension
- **Conventional Commits** — commit message format (`feat:`, `fix:`, `chore:`) enabling automated changelog generation and semantic analysis of commit intent
- **Git Internals (packfiles, refs)** — understanding Git's object model is prerequisite for building efficient large-repository analytics at scale
- **OpenSSF Scorecard** — open-source security health metrics that partially overlap with Git analytics (contribution activity, branch protection, signed commits)

## Available Research Materials

1. Git-Analytics (2026). *Git-Analytics — An Analytics Tool for Git Repositories*. git-analytics.com. https://git-analytics.com/
2. Adam Tornhill (2024). *Code Maat: Mine and Analyse Data from Version-Control Systems*. github.com. https://github.com/adamtornhill/code-maat
3. repowise-dev (2026). *Repowise: Codebase Intelligence for AI-Assisted Engineering Teams*. github.com. https://github.com/repowise-dev/repowise
4. Axify (2026). *Git Analytics: Challenges, Tools & Key Metrics*. axify.io. https://axify.io/blog/git-analytics
5. flacle (2024). *truegitcodechurn: Compute "True" Code Churn of a Git Repository*. github.com. https://github.com/flacle/truegitcodechurn
6. gitrolysis (2025). *Code Churn Rate: What It Is and How to Reduce It*. gitrolysis.com. https://gitrolysis.com/posts/2025/11/code-churn-rate-what-it-is-and-how-to-reduce-it/
7. DEV Community / DevActivity (2024). *Unleashing the Power of Git Statistics*. dev.to. https://dev.to/devactivity-app/unleashing-the-power-of-git-statistics-how-to-track-analyze-and-improve-your-codebase-26c0
8. andymeneely (2024). *git-churn: A Fast Tool for Collecting Code Churn Metrics*. github.com. https://github.com/andymeneely/git-churn

## Market Research

**Market Size:** Engineering analytics is a sub-segment of the developer tools market. The engineering intelligence market (covering DORA, Git analytics, and developer productivity) is estimated at USD 1.2 billion in 2025, growing at ~30% CAGR as organisations seek data-driven engineering management.

**Funding:** LinearB raised $50M Series B. Waydev raised $7M Seed. CodeScene is bootstrapped and profitable. Axify is seed-funded. The space is fragmented with several well-funded players (LinearB, Jellyfish, Faros AI) targeting the DORA + engineering metrics angle alongside pure Git analytics.

**Pricing Landscape:** Per-developer pricing dominates at $15–$40/developer/month. Larger platforms like LinearB and Jellyfish target VP Engineering buyers with enterprise contracts ($50K–$200K/yr). Open-source tools (Code Maat, git-churn) are free but require significant scripting to produce actionable dashboards.

**Key Buyer Personas:** Engineering managers tracking team health and delivery velocity; VPs of Engineering reporting productivity metrics to boards; platform teams identifying knowledge silos before key engineers leave; CTOs assessing acquisition targets' codebase health.

**Notable Trends:** Bus factor analysis — identifying files or services owned predominantly by a single engineer — is gaining urgency as engineering team mobility increases. AI-generated code is disrupting traditional author attribution metrics. DORA metrics have become the default reporting language for engineering performance, pulling Git analytics platforms to integrate CI/CD data alongside commit history.

## AI-Native Opportunity

- Automatically identify files at highest organisational risk by combining bus factor score, recent churn rate, and business criticality of the owning service
- Generate onboarding guides for new team members based on commit history, co-change patterns, and module ownership data from the repository
- Detect anomalous commit patterns suggesting technical debt accumulation — sustained high churn in the same files, repeated large refactors of the same module — and surface them proactively
- Summarise a repository's health in plain English for executive audiences: "three engineers own 80% of the payment service, and that service has the highest defect density in the codebase"
- Predict delivery risk for in-flight features by correlating current code churn patterns with historical patterns preceding delayed or incident-causing releases
