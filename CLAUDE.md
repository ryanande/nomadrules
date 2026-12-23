# CLAUDE.md

## Passport
- **Identity:** NomadRules, a paid service that watches state and federal law changes for full-time RVers and sends plain-English digests and renewal alerts for each subscriber's domicile state.
- **Owns:** subscriber profiles; crawling, diffing and classifying law changes; AI summaries and scoring; renewal alerts; billing (Stripe); digest delivery (Resend).
- **Does not own:** marketing and community content; the government sources; legal validation (external editorial review).
- **Depends on / depended on by:** external only: Azure (AKS, Service Bus, PostgreSQL Flexible Server, Entra), Claude API, Stripe, Resend. Independent of the other notlost repos.
- **Deploys to / runs on:** Azure AKS, by a CI-driven `helm upgrade` (`.github/workflows/images.yml`); Terraform in `infra/terraform/`. Not the RV's K3s cluster.
- **Entry points:** [docs/LOCAL_DEVELOPMENT.md](docs/LOCAL_DEVELOPMENT.md) (how the pipeline really runs), `src/`, `openspec/changes/`.
- **Hard rules:**
  - Scope is insurance only, for Texas and South Dakota. Widening it is a product decision.
  - Messaging goes through the transport seam (`IMessagePublisher`, `IMessageSource`); an unknown `TRANSPORT` fails fast. Settle a message only after its database row is durable, or changes are lost.
  - Each database is owned by one service boundary, which can hold several services; anything outside it gets the data through the boundary's API or events. The code isn't there yet: four services share one Postgres database. Don't add new table access across boundaries, and check every service in `src/` before changing a table ([who uses what](docs/decisions.md#service-boundaries)).
  - Between boundaries, prefer events. Exceptions are fine with a reason, recorded in [decisions](docs/decisions.md#service-boundaries).
  - Schema changes are new numbered scripts in `src/db-migrations/`; never rename one that has run.
  - Real keys never go in git: environment variables locally, Key Vault in AKS.
- **Read first when:** working on the queue or adding a transport: [messaging](docs/messaging.md); questioning scope, stack or a past choice: [decisions](docs/decisions.md); changing Azure: [infra/terraform/README.md](infra/terraform/README.md).
- **Docs:** `docs/`, `openspec/`. `README.md`, `.claude/ARCHITECTURE.md`, `AGENTS.md` and `docs/01` to `06` describe the original plan and are partly out of date: where they disagree with the code, trust the code.

## Layout

| Path | What | Language |
|---|---|---|
| `src/crawler/` | scrapes sources, detects changes, publishes to the queue | TypeScript, Playwright |
| `src/ingest/` | queue to `law_changes` | C# |
| `src/summarizer/` | summaries and severity through the Claude API | C# |
| `src/email-service/` | digests and renewal alerts through Resend | C# |
| `src/api/` | subscriber API and billing | C#, ASP.NET Core |
| `src/portal/` | subscriber web app | React, Vite |
| `src/db-migrations/` | DbUp runner | C# |
