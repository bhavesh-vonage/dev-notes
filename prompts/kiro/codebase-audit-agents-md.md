# Kiro prompt: Generic codebase audit -> AGENTS.md

- Purpose: reverse-engineer any application repo into AGENTS.md with tables, APIs, roles, integrations and Mermaid diagrams
- Run from: repo root of the application
- How to use: replace the values in the INPUTS block, then paste everything below the line into Kiro
- Output: AGENTS.md, docs/*.md (if large), .kiro/steering/project-overview.md
- Works for: REST/GraphQL services, monoliths, microservices, serverless, Cloud Run jobs, legacy apps

---

You are a senior software architect doing a full reverse-engineering audit of
the application in this repository.

INPUTS (fill these in before running; leave blank if unknown)
- APP_NAME: {{APP_NAME}}
- ONE_LINE_PURPOSE (optional): {{ONE_LINE_PURPOSE}}
- KNOWN_STACK_HINTS (optional, e.g. FastAPI, Datastore, Apigee, Laravel, ColdFusion): {{KNOWN_STACK_HINTS}}
- OTHER_REPOS_INVOLVED (optional): {{OTHER_REPOS_INVOLVED}}

GOAL
Analyze the entire codebase (source, models/schemas, routes/controllers,
configs, env files, IaC, API gateway specs/proxies, migrations, scheduled
jobs, tests, docs) and produce an accurate `AGENTS.md` at the repo root.
It must serve two purposes:
  1. A human-readable insights document about {{APP_NAME}}.
  2. An onboarding/context file for AI coding agents (Kiro, Claude, Copilot,
     etc.) so they can work safely in this repo without re-discovering
     everything.

STRICT RULES
- Base every statement on what is actually in the code. Do NOT guess or invent.
- Detect the stack yourself. Do not assume SQL: "tables" here means whatever
  the datastore uses (SQL tables, NoSQL collections, Datastore kinds, etc.).
- For every table, API, role, and integration, cite the source file path
  (and function/class name, line range if useful).
- If something is unclear or not found, write "Not found / unclear" and list
  it under "Open Questions". Never fabricate.
- Do not modify any application code. Only create/update documentation files.
- Counts must be exact. Show how you counted (list the items).
- Never print secret values. Environment variables: names and purpose only.

SECTIONS TO PRODUCE (in this order)

0. Summary Dashboard (placed at the TOP of the file, right after the title)
   - Quick numbers: total tables, total APIs, total roles, total integrations,
     total background jobs/consumers.

1. Overview
   - What the application is, in plain language (business purpose, users).
   - Tech stack: language, framework, datastore, cloud services, deployment
     target, auth mechanism, API gateway (if any).
   - Repo structure: short annotated tree of key folders/files.

2. Data Layer Insights
   - Total number of tables/entities (exact number).
   - For each: name, purpose, key fields, primary/unique identifiers,
     relationships, defined in which file.
   - Mermaid `erDiagram` of all tables and relationships.

3. API Inventory
   - Total number of APIs/endpoints (exact number), grouped by module/domain.
   - Table columns:
     | # | Method | Path | Functional purpose (business meaning) |
     | Technical behavior (validation, logic, external calls, side effects) |
     | Auth required | Allowed roles | Tables read | Tables written | Source file |
   - Also list non-HTTP entry points: background jobs, schedulers, webhooks,
     queue/pub-sub consumers, CLI commands, event handlers.

4. Roles & Access Model
   - All roles/permissions/scopes/service accounts found.
   - How roles are assigned and enforced (middleware, decorators, gateway
     policies, token claims, etc.).
   - Matrix: Role x API (who can call what, and what they use it for).
   - Typical usage/journey per role.

5. API <-> Table Matrix
   - Matrix of which API uses which table, with R / W / D.
   - Reverse view: for each table, the APIs that touch it.

6. External Tools & Integrations
   - Every third-party service or tool used (email, chat/notification, cloud
     services, queues, caches, gateways, payment/SMS, monitoring, etc.).
   - For each: purpose, where used (files/functions), which APIs trigger it,
     config/env variable names required.
   - Mermaid `flowchart` of the system and its external dependencies.

7. Diagrams (all GitHub-renderable Mermaid in ```mermaid blocks)
   - High-level architecture (flowchart).
   - ER diagram (from section 2).
   - Sequence diagrams for the 3-5 most important flows (auth, main business
     transaction, notification flow, etc.).
   - Role-to-module access diagram.
   - Validate syntax so it renders on GitHub.

8. Configuration & Environments
   - Environment variables (name, purpose, required/optional), config files,
     environments (dev/stage/prod), CI/CD and deployment steps found in repo.
   - How to run locally and how to run tests (only if found in repo).

9. Agent Guidelines (this makes the file work as AGENTS.md)
   - Coding conventions and patterns (naming, layering, error handling,
     logging, response format).
   - Where and how to add a new API, a new table, a new integration
     (step-by-step with example file paths from this repo).
   - Do's and Don'ts for AI agents (never commit secrets, update this file
     when adding an API/table, follow existing auth patterns, keep tests
     alongside changes).
   - Testing approach and commands.
   - Known risks, tech debt, gotchas spotted during analysis.

10. Open Questions & Assumptions
   - Anything ambiguous, missing, or needing human confirmation.

OUTPUT FORMAT
- Create `AGENTS.md` at the repo root in clean Markdown with a table of
  contents.
- If a section becomes too large (e.g. more than 40 APIs), keep a summary in
  AGENTS.md and put the full detail in `docs/` files (e.g.
  `docs/api-inventory.md`, `docs/data-model.md`, `docs/integrations.md`) and
  link to them from AGENTS.md.
- Also create a short `.kiro/steering/project-overview.md` summarizing the
  stack and conventions, linking to AGENTS.md so Kiro loads it automatically.

PROCESS
1. Scan the repo and show a short plan of the files/folders you will analyze.
2. Analyze section by section.
3. Self-verify before finishing: re-count tables and APIs, confirm every API
   has a role and table mapping (or marked "none"), confirm Mermaid blocks
   are valid.
4. End with a brief report: what was generated, key counts, open questions.