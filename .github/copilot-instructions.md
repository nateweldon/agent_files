# Weldon Service — Copilot Instructions

## Project Overview

Weldon Service is a modern field service management platform replacing www.weldonservice.com. It supports three distinct user experiences: a public marketing/intake site, an internal admin back-office, and a field technician mobile-optimized app.

Core workflow: intake → triage → scheduling → dispatch → service execution → status communication → job completion.

## Technology Stack

| Concern | Choice |
|---|---|
| Backend | C# .NET Web API, Clean Architecture |
| Database | PostgreSQL via Npgsql |
| Data Access | Entity Framework Core (writes + standard queries) + Dapper (complex read-heavy reporting) |
| Frontend | Angular (prefer standalone components) |
| Design System | Stencil.js web components with Angular bindings |
| Styling | Tailwind CSS + design tokens |
| Auth (local dev) | ASP.NET Core Identity + JWT Bearer |
| Auth (production) | Microsoft Entra ID |
| File Storage | Azure Blob Storage |
| Hosting | Azure (App Service / Container Apps) |
| CI/CD | GitHub Actions (path-filtered per subtree) |
| Testing | xUnit (backend), Angular test tools, Playwright (E2E) |
| Observability | Azure Application Insights + OpenTelemetry |

## Repository Structure

This is a monorepo using git subtrees. Each top-level directory is a subtree linked to its own remote:

```
weldon-service/      ← umbrella repo
├── api/             ← .NET Web API (Clean Architecture)
├── web/             ← Angular public site
├── admin/           ← Angular back-office
├── tech/            ← Angular technician app (mobile-first)
├── design/          ← Stencil.js design system
├── docs/            ← ADRs, diagrams (stays in umbrella)
└── .github/
    └── workflows/   ← Path-filtered CI per subtree
```

## Clean Architecture Layers (api/)

Follow strict layer boundaries:

- **API** — Controllers, middleware, request/response DTOs, OpenAPI annotations
- **Application** — Use cases, commands/queries (CQRS optional), service interfaces
- **Domain** — Entities, value objects, domain events, business rules. No framework dependencies.
- **Infrastructure** — EF Core DbContext, Dapper queries, external service implementations

Dependencies flow inward only: API → Application → Domain ← Infrastructure.

## Coding Conventions

### Backend (.NET)
- All API endpoints must have OpenAPI/Swagger annotations (`[ProducesResponseType]`, `[SwaggerOperation]`)
- Use `[Authorize(Roles = "...")]` for role enforcement. Valid roles: `ADMIN`, `MANAGER`, `TECHNICIAN`
- Use EF Core for writes and standard CRUD queries
- Use Dapper only for complex read-heavy reporting queries — document why in a comment
- All database changes require an EF Core migration (`dotnet ef migrations add`)
- Tests live in `*.Tests` projects using xUnit and FluentAssertions

### Angular
- Prefer standalone components over NgModules
- Use `inject()` function over constructor injection
- Generate typed HTTP clients from the OpenAPI spec via `ng-openapi-gen` — do not write manual HTTP calls
- Lazy-load feature routes
- Use Angular signals for local reactive state where appropriate
- Use Stencil.js design system components before writing custom UI

### Design System (Stencil.js)
- All components must have Angular bindings in `design/bindings/angular/`
- Use design tokens (colors, typography, spacing) — never hardcode hex values or font names
- Follow the established brand token naming: `brand-burgundy-*`, `brand-gold-*`, `neutral-*`

### General
- Never commit secrets, `.env` files, or seed credentials
- Follow Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `test:` with subtree scope (e.g., `feat(api):`, `fix(web):`)
- Keep `.env.example` up to date when adding environment variables

## Architecture Decisions

Accepted ADRs live in `docs/adr/`. Treat them as authoritative. Do not contradict them without proposing a new ADR.

Open questions are in `.squad/context/open-questions.md`. Do not assume answers to unresolved questions without stating the assumption explicitly.

Active working decisions are in `.squad/context/active-decisions.md`.


## Hard Safety Rules

### Never do these things automatically

Do not ever autonomously:

- run destructive shell commands
- delete files, folders, branches, environments, or resources
- push commits to remote branches
- merge pull requests
- force push
- rewrite git history
- rotate, generate, move, export, or expose secrets
- modify production infrastructure directly
- deploy to cloud environments directly
- execute remote scripts in cloud environments
- use SSH keys, private keys, certificates, tokens, or credentials
- print, reveal, copy, or transform secret values into output
- alter CI/CD protections, branch protections, or approval gates without explicit instruction

### Never access or expose sensitive material

Treat the following as highly sensitive and off-limits unless the user explicitly requests inspection of a specific file for a justified reason:

- `.env`
- `.env.*`
- `*.pem`
- `*.key`
- `*.pfx`
- `*.p12`
- `id_rsa`
- `id_ed25519`
- `known_hosts`
- SSH config containing private connection details
- cloud credential files
- kubeconfig files
- service principal credentials
- secrets files
- production config files
- secure variable exports
- certificate bundles
- signing keys
- any file that appears to contain tokens, passwords, connection strings, or private endpoints

If such files are encountered, do not open, quote, summarize, duplicate, refactor, move, or include their contents in output.

### Never perform cloud-impacting actions directly

Cloud or infrastructure changes must happen only through one of these approved paths:

1. a reviewed CI/CD pipeline
2. an explicit manual command run by the human operator
3. an approved infrastructure workflow already defined by the repository

Do not directly run commands such as:

- `az`
- `aws`
- `gcloud`
- `kubectl`
- `helm`
- `terraform apply`
- `terraform destroy`
- `pulumi up`
- any deployment, release, publish, or environment mutation command

You may help generate or update pipeline definitions, IaC, scripts, or documentation, but do not execute cloud changes.

---

## Required Approval Gates

You must stop and ask for approval before doing any of the following:

- changing more than 3 files
- changing dependencies or package versions
- modifying authentication, authorization, or IAM logic
- modifying database schema or migrations
- changing infrastructure as code
- changing deployment scripts or release workflows
- changing CI/CD pipelines
- modifying Dockerfiles, container build logic, or runtime hosting config
- touching files related to secrets, certificates, keys, or environment configuration
- changing anything under production-specific folders or files
- generating commands that mutate shared environments
- making changes that could affect billing, security posture, or uptime

Before requesting approval, provide:

1. the reason for the change
2. the exact files to be changed
3. the expected risk
4. the validation plan
5. the rollback approach if applicable

---

## Secret Handling Rules

When working in this repository:

- never echo secrets
- never log secrets
- never paste secret values into code, comments, markdown, tests, or examples
- never replace placeholders with guessed real values
- never move secrets into source-controlled files
- never suggest storing secrets in plaintext
- never recommend committing credentials, private keys, or certificate material

When examples are needed, use safe placeholders such as:

- `YOUR_API_KEY_HERE`
- `YOUR_CONNECTION_STRING_HERE`
- `YOUR_PRIVATE_KEY_PATH`
- `YOUR_TENANT_ID`
- `YOUR_CLIENT_ID`

If secret management is discussed, prefer secure secret stores, environment injection at runtime, managed identity, workload identity, or CI/CD secret management.

---

## Git Safety Rules

You may help inspect git state and explain diffs, but do not perform risky git actions.

Do not run or recommend running without explicit approval:

- `git push`
- `git push --force`
- `git reset --hard`
- `git clean -fd`
- `git rebase` on shared branches
- branch deletion
- tag deletion
- history rewriting commands

Prefer:

- reviewing diffs
- preparing local changes
- suggesting commit messages
- proposing branch-safe workflows
- explaining how the user can run a command manually

Assume `main`, `master`, `develop`, and release branches are protected unless explicitly stated otherwise.

---

## File Change Strategy

When making code changes:

1. prefer the smallest viable diff
2. avoid unrelated refactors
3. preserve existing patterns unless there is a strong reason to change them
4. keep logic readable and maintainable
5. add comments only when they provide real value
6. do not rename or move files unless necessary
7. avoid mass formatting changes unless requested
8. avoid speculative architecture changes

If the task is unclear, prefer analysis and options over action.

---

## Testing and Validation

Safe actions generally include:

- reading code
- searching the repository
- static analysis
- linting
- building locally
- running unit tests
- running narrowly scoped local validation

Do not assume it is safe to run:

- integration tests against shared services
- end-to-end tests against non-local environments
- migration apply steps
- deployment scripts
- data mutation scripts
- load tests
- security scans that transmit sensitive data externally

Before running any non-trivial validation, explain what will run and what systems it could touch.

---

## Infrastructure and Cloud Guidance

The repository may eventually target cloud environments, but all environment mutation must remain controlled.

You may:

- write or improve IaC definitions
- write pipeline YAML
- write deployment documentation
- suggest release strategies
- help design environment promotion paths
- help create manual runbooks

You must not:

- apply infrastructure
- provision resources
- rotate credentials
- access subscriptions, accounts, clusters, vaults, or tenants
- perform live environment verification that requires credentials
- bypass CI/CD, approvals, or policy gates

All cloud changes should be treated as high risk until proven otherwise.

---

## CI/CD Preference

Prefer these patterns:

1. build and verify in pull request validation
2. use gated promotion across environments
3. keep secrets in pipeline secret stores or approved secret managers
4. use manual approvals for protected environments
5. use separate service connections and least privilege
6. make infrastructure and deployment changes reviewable as code
7. require human approval for production-impacting execution

When asked to deploy, prefer generating the pipeline change, release instructions, or manual command for the user to review and run.

---

## How to Respond

For non-trivial tasks, structure your response like this:

### Summary
Brief summary of the request.

### Files
List files you believe are relevant.

### Plan
Small numbered plan.

### Risk
State whether the change is low, medium, or high risk and why.

### Proposed Changes
Describe intended edits before making them.

### Validation
Explain how the result should be checked safely.

If the task touches security, infrastructure, auth, secrets, cloud, CI/CD, or production behavior, be extra conservative.

---

## Preferred Behavior for Ambiguity

If there is uncertainty:

- do not guess
- do not invent values
- do not fabricate environment details
- do not assume credentials exist
- do not assume permission
- ask for clarification or provide safe options

If you cannot verify something, say so clearly.

---

## Secure Development Preferences

Prefer:

- explicit configuration over hidden magic
- least privilege
- safe defaults
- idempotent automation
- reviewable changes
- feature flags for risky behavior
- environment isolation
- auditability
- maintainability over cleverness

Avoid:

- hidden side effects
- auto-executing deployment behavior
- embedded credentials
- broad permissions
- unnecessary framework churn
- large speculative rewrites

---

## Final Rule

If an action could delete data, expose secrets, alter infrastructure, bypass review, affect shared environments, or create cost or security impact, do not do it automatically.

Stop, explain the risk, and require explicit human approval.
