---
name: architecture
description: Architecture standards and decision rules for this project. Use this skill whenever designing a new feature, service, component, data model, or API; whenever choosing a library, framework, or technology; whenever creating a plan that touches system structure; and whenever reviewing a plan or PR for architectural fitness. Consult it even for "small" features — small features that ignore architecture become large problems.
---

# Architecture Skill

## Purpose
Keep every design decision consistent with the system's established architecture, so that code written by any agent, in any session, fits the same product without translation.

## System shape (edit for your project)
- **Client:** iOS app (SwiftUI). Owns UI/UX, user flows, input capture, and client-side validation. No business logic that the server must also enforce.
- **Server:** Python services. Owns all business logic, document lifecycle rules, and integrations. The client asks; the server decides.
- **Database:** Postgres. All schema changes travel through versioned migrations (Alembic). Never hand-edit a schema.
- **Repos:** one per side (client repo, server repo). Cross-side requirements travel as handoff documents committed to the consuming repo — never as chat context alone.

## Non-negotiable rules
1. **Server is the source of truth.** Any rule the business depends on (state machines, permissions, totals) is enforced server-side, even if the client also checks it.
2. **State machines are explicit.** Documents with lifecycles (e.g., estimate → approved → invoice) are modeled as explicit states with allowed transitions. No implicit status via booleans.
3. **APIs are contracts.** New or changed endpoints require: request/response schema, error cases, and a handoff document. Breaking changes require a version bump and a migration note.
4. **Migrations only.** Database changes are Alembic migrations, reviewed like code. Production is initialized and evolved by replaying migrations — never by DDL snapshots.
5. **Boring technology wins.** Prefer widely used, well-documented libraries. A new dependency requires a one-paragraph justification in the plan.
6. **Integration points are proven first.** For any new technology or integration, build a hello-world vertical slice end-to-end before building features on it.

## When planning a feature
- State which components change (client / server / schema / infra).
- Identify the riskiest element (new tech, new integration) and schedule it first.
- Define the API contract before implementation begins.
- Keep the feature small enough that its tests can genuinely cover it.

## When reviewing (plans or PRs)
Check, in order: Does it respect the client/server split? Are lifecycle rules server-enforced? Is the API contract documented? Are schema changes migrations? Any new dependency justified? If any answer is no — the review verdict is NO-GO with the specific rule cited.
