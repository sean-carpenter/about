# Sean E. Carpenter

**sean.elias.carpenter@gmail.com | 978.317.6416 | North Reading, MA 01864**

---

## Professional Summary

Technical leader and platform architect with 10+ years of experience driving engineering teams, strategic platform decisions, and AI-integrated systems on Azure. Led the architecture and delivery of an enterprise IoT agent orchestration platform from POC to production, personally selected by leadership over two senior architects to own the initiative. Mentored 12 engineers through hands-on code review and pairing, established coding standards and testing strategies adopted org-wide, and partnered with product owners, security advisors, and DevOps to align technical decisions with business goals. Passionate about building high-performing teams that leverage AI agents, automation, and disciplined engineering practices to ship faster with less risk.

---

## Technical Skills

| Domain | Technologies |
|--------|-------------|
| **AI & Agentic Systems** | LLM integration (OpenAI/GPT-4o, Ollama), RAG pipelines, vector search (Qdrant), GitHub Copilot agent authoring, prompt engineering, autonomous agent orchestration |
| **Cloud & Infrastructure** | Azure (AKS, App Service, Key Vault, IoT Hub, Event Hub, Service Bus), Terraform, Kubernetes, Docker, CI/CD (Azure DevOps, GitHub Actions, SonarQube, CodeQL), OpenTelemetry |
| **Backend** | .NET 10, C#, Clean Architecture, CQRS/MediatR, Entity Framework Core, MQTT/EMQX, SignalR, mTLS, ABAC/RBAC |
| **Frontend** | React 19, Angular, TypeScript, Blazor, Tailwind CSS |
| **Data** | SQL Server, PostgreSQL, Cosmos DB, MongoDB, Elasticsearch, Azure Data Explorer |

---

## Employment History

### Schneider Electric, Andover, MA
**Tech Lead & Senior Software Engineer** | April 2021 – Present

#### Connectors Platform: Autonomous Agent Orchestration System (Sole Architect)

Took ownership of a proof-of-concept and re-architected it into a production enterprise platform. The business chose me over two senior architects for this strategic initiative.

- **Selected by leadership** to own the organization's most strategic platform. Made technology selection decisions (AKS over App Service, EMQX over Azure IoT Hub, Terraform over Bicep) aligned with the team's operational capabilities and long-term maintainability
- **Designed the agent orchestration architecture**, including async provisioning, heartbeat monitoring, and graceful lifecycle management. This enabled the platform to autonomously manage distributed IoT agents without manual intervention
- **Partnered with security advisors** to implement zero-trust security (mTLS, managed identity RBAC, NIST SP 800-53 audit logging). Passed security review with zero findings and unblocked deployment into regulated enterprise environments
- **Engineered infrastructure-as-code** (14 Terraform modules, 6 environments) that reduced new environment provisioning from days of manual setup to a single pipeline run. This eliminated a recurring DevOps bottleneck
- **Stood up end-to-end observability** (OpenTelemetry, Serilog, Azure Monitor) and authored runbooks. The team can now self-serve on production triage instead of escalating for every incident
- **Established CI/CD pipelines** with automated quality gates (SonarQube, CodeQL) and achieved a 7x Docker build speedup. This accelerated release cadence from weekly to on-demand and removed a key source of developer frustration
- **Authored all platform documentation**: architecture layer guides, clean architecture standards, EMQX blue-green migration runbook, test strategy, and developer onboarding materials

#### AI Agent Tooling & Team Enablement

- **Identified that teams were spending hours manually configuring AI coding agents.** Created autonomous agent generators that scan codebases and produce role-based Copilot agents in minutes, then drove adoption across multiple engineering teams
- **Championed AI-assisted code quality** by building specialized auditing agents (SQL N+1 detection, API performance profiling) that surface issues at PR time, shifting quality left and reducing production regressions
- **Defined the team's AI pair-programming standards** by authoring architecture-aware coding instructions for multiple repositories, ensuring AI-generated code aligns with team conventions and reducing reviewer burden

#### BuildingGraph.Bionic: Platform Evolution & Security Architecture

- **Led the Permission Groups (ABAC) migration.** Coordinated across backend, frontend, and QA to replace the legacy authorization model across every API endpoint and UI view, unblocking a major customer requirement for granular access control
- **Identified and resolved a noisy-neighbor problem** that had been causing cascading tenant slowdowns. Designed rate limiter middleware with tenant/user partitioning that eliminated the issue
- **Created EventHubManager and IotHubManager** as reusable infrastructure services. Advocated for org-wide adoption, eliminating duplicated boilerplate across 4+ consuming projects and reducing onboarding time for new services
- **Drove a security hardening campaign** (CSP, HSTS, BitSight remediation) in partnership with the security team, improving the organization's external security rating and closing audit findings
- **Established the team's quality culture**: nightly integration test pipeline, SonarQube quality gates, and structured code review practices that reduced bug escape rate into QA

#### Leadership Impact

- Mentored 12 engineers through code review dialogues and pairing across 10 repositories
- Educated 2 senior developers, 1 product owner, and 1 security advisor on platform architecture
- Authored team coding standards, test strategy, and onboarding documentation adopted as the engineering baseline

---

### Personal Projects: AI & Agentic Applications (2025–2026)

#### EdgeReaper: AI-Powered Trading Signal Platform

Built an LLM-integrated pre-market gap trading system with autonomous analysis and decision-making capabilities.

- **Integrated LLM reasoning engine** (OpenAI GPT-4o-mini / Ollama) for catalyst classification and gap sentiment analysis
- **Built RAG pipeline** with Qdrant vector database and embeddings for historical analog search
- **Designed signal aggregation engine**: weighted scoring (gap 40%, sentiment 25%, volume ratio 20%, recency 15%) with article count gating
- **Implemented trading bot** with paper trading support (Alpaca Markets API), real-time SignalR status broadcasts, and background worker orchestration
- **Tech**: .NET 10, Clean Architecture/CQRS, SQL Server, Qdrant, OpenTelemetry, .NET Aspire

#### ProgressFlow: Multi-Tenant SaaS with Facial Recognition

- **Integrated facial recognition** (face-api.js) for touchless kiosk check-in with face encoding storage/comparison
- **Tech**: .NET 10, React 19, PostgreSQL, Keycloak (OAuth2/OIDC), Terraform, .NET Aspire

---

### Payscale (formerly Payfactors), Burlington, MA
**Software Development Engineer** | September 2019 – April 2021

- Architected an asynchronous antivirus scanning service for user uploads, eliminating a blocking security gap that had been flagged in a penetration test
- Designed integration APIs for third-party compensation data providers, enabling customers to benchmark salary data without leaving the platform
- Migrated legacy ASP pages to Angular with NgRx, improving page load times and enabling the team to retire a legacy codebase

### Philips, Andover, MA
**Software Development Engineer** | June 2018 – September 2019

- Delivered full-stack features (C#/.NET, Angular, MS SQL) across a distributed healthcare platform used by clinical teams for patient monitoring

### Lindt & Sprüngli (USA), Inc., Stratham, NH
**Python Developer & Import/Export Compliance Planner** | May 2015 – June 2018

- Architected a Twitter sentiment analysis system in Python for customer insight
- Project lead for business intelligence analytics practicum with University of New Hampshire

---

## Education

**Boston University**, Boston, MA
Master of Science, Software Development

**Salem State University**, Salem, MA
Bachelor of Science, International Business (Minor: Political Science, Geopolitics)

---

## Certifications & Continuous Learning

- Convolutional Neural Networks (Keras/TensorFlow), applied research internship, Changsha Active Network Technology (2018)
