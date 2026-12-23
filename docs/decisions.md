# Decisions, assumptions and pivots

Moved from `CLAUDE.md`. These are the v0.1 positions, in their original words. Where the code has moved on:

- Principles 3 and 5 below are replaced by [Service boundaries](#service-boundaries).
- South Dakota is supported alongside Texas
  ([design](superpowers/specs/2026-10-17-second-state-south-dakota-design.md)).
- The .NET services do not use Flint.
- Deployment is CI-driven `helm upgrade`; Argo CD is deferred.

## Service boundaries

Set by the owner on 2026-12-23. Replaces principles 3 and 5 below.

- **Rule: each database is explicitly owned by one service boundary.** A boundary can hold more than one service, and
  those services can share its tables. Anything outside gets the data through the boundary's API or events.
- **Goal: boundaries talk through events.** This is the default, not an absolute. An exception is fine when it fits
  better; record it here with the reason.

Where the code stands: one Postgres database holds every table, and one queue exists (crawler to ingest).

| Boundary | Services that write | Tables | Read from outside by |
|---|---|---|---|
| Law changes | ingest, summarizer | `law_changes`, `summarizer_costs` | API, email delivery (`law_changes`) |
| Subscribers | API | `subscribers` | email delivery |
| Delivery | email delivery | `notifications`, `renewal_alerts` | none |

The boundaries are drawn from which services write each table today. The gaps are the single shared database and the
reads from outside a boundary. No exceptions are recorded yet.

## Core Architecture Principles

1. **Business needs first** — Revenue model (renewal alerts) shapes technical decisions (event-driven, not time-triggered)
2. **Choreography over orchestration** — Services emit events through a message transport (Azure Service Bus in prod, behind a seam); no central saga coordinator
3. *(Replaced)* **Async over sync** — All inter-service communication is event-driven
4. **Consumer-driven contracts** — Each service defines what events it produces/consumes; versioned in code
5. *(Replaced)* **Autonomous services** — Services own their database schema; no shared tables across services
6. **Vertical slices** — API organized by domain concept (SubscriberRegistration, LawChangeFeed, RenewalAlerts), not technical layers
7. **Observable services** — All services emit logs, metrics, traces; central observability stack (Prometheus, Grafana, Jaeger)
8. **Pragmatism over dogmatism** — SQLite for v0.1 (not Cosmos), simple queue table (not NServiceBus); superseded by Azure Database for PostgreSQL Flexible Server once every service moved into AKS (see `openspec/changes/archive/2026-07-05-aks-secure-platform-deployment/`). Auth was magic links for v0.1; superseded by Azure Entra External ID (CIAM) for subscribers + Entra ID RBAC for team/admin access, both provisioned via Terraform (see `openspec/changes/azure-entra-auth-iac/`)
9. **Progressive disclosure** — Documentation unfolds from executive vision (Level 0) to implementation details (Level 4)
10. **Monorepo, multiple languages** — Single git repo; crawlers in TypeScript, backend in .NET (Flint pattern), portal in React/TypeScript
11. **Kubernetes-native deployment** — All services run as K8s Deployments/StatefulSets/CronJobs; Helm templates, ArgoCD GitOps
12. **Insurance-first, insurance-only for MVP** — v0.1 covers insurance-only and Texas-only; multi-category and multi-state follow
13. **Tight feedback loop** — Weekly validation signals from real users drive feature prioritization

## Key Design Decisions

**Decision: Event-triggered alerts (not time-based monitoring)**
- **Why**: Renewal dates create a natural ROI moment ("protect your insurance renewal"); lower churn; better B2B positioning
- **Trade-off**: Requires accurate renewal date entry (mitigation: calendar tool with public feed for validation)

**Decision: Insurance-only for v0.1 (multi-category in v1.1)**
- **Why**: Reduces scraper fragility, Claude hallucination risk, and complexity; allows fast iteration
- **Trade-off**: Limits TAM initially; multi-category pivot requires new scrapers and categorization logic

**Decision: Monorepo with Kubernetes**
- **Why**: Single change root; easier refactoring across services; K8s is industry standard for production
- **Trade-off**: Steeper setup (mitigated by Helm charts and local docker-compose)

**Decision: Flint pattern for .NET backend**
- **Why**: Convention-based startup reduces boilerplate; aligns with PrePass.Core.Startup patterns
- **Trade-off**: Team must be familiar with Flint; less flexible than explicit DI config

**Decision: choreography (not orchestration)**
- **Why**: No single point of failure; easier to add new consumers; simpler than Saga pattern
- **Trade-off**: Event ordering and consistency harder to reason about; requires careful event design

## Technology Stack at a Glance

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Crawlers** | TypeScript, Playwright, Node.js | Playwright handles JS-rendered content; node ecosystem strong for web scraping |
| **Backend API** | C# ASP.NET Core, Flint pattern | Type-safe, LINQ for Cosmos/SQL queries, DI via Flint convention-based startup |
| **Summarizer** | C# Azure Functions or dedicated service | CPU-bound; Functions for cost efficiency, dedicated svc for throughput control |
| **Email Service** | C# async handler, Resend API | Event-driven delivery; Resend for simplicity and relay support |
| **Portal** | React, TypeScript, shadcn/ui, Vite | Modern, accessible, responsive; shadcn/ui for pre-built components |
| **Messaging** | Azure Service Bus (Basic queue) behind a transport seam; local-file queue in dev | Managed, ~$1/month, no broker to operate. Broker is swappable (RabbitMQ on another cloud): see [messaging](messaging.md) |
| **Database** | Azure Database for PostgreSQL Flexible Server, VNet-integrated | ACID guarantees; managed backups/patching; Dapper for data access |
| **Deployment** | Kubernetes (AKS), Helm, CI-driven `helm upgrade` | Native K8s for production readiness; Helm for templating; ArgoCD/GitOps deferred until a second environment justifies it (see `openspec/changes/archive/2026-07-05-aks-secure-platform-deployment/design.md`) |
| **Observability** | Prometheus + Grafana, Jaeger, ELK/Seq | Standard K8s monitoring; Jaeger for distributed tracing |

## Success Criteria (MVP)

**Week 1**: Renewal calendar public and collecting emails (50+)
**Week 2**: Crawler finding changes, first summaries processed; API accepting subscribers
**Week 3**: Renewal alerts triggering for calendar users; first paid conversion
**Month 1**: 100+ free users, 5+ paid subscribers, <1% error rate in summarization

## Validation & Pivots

**Load-bearing assumptions**:
1. Claude can reliably summarize insurance law changes without hallucination
2. Renewal dates from calendar tool are accurate enough for 60/30/7-day triggering
3. RVers have $9–$25/month willingness-to-pay
4. Scrapers won't break frequently (monitored via alerts)

**Pivot triggers**:
- Claude hallucination rate >5% → switch to hybrid (Claude + human review) or GPT-4
- Renewal date accuracy <80% → implement auto-population via data partnerships
- Churn >10% by month 2 → pivot to time-based monitoring or increase B2B focus
- Scraper failure rate >10% per week → re-prioritize source resilience or reduce source count

More in [assumptions and risks](00-assumptions-and-risks.md).
