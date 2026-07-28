---
name: documentation
description: Documentation standards and required templates for this project. Use this skill whenever producing any project document — feature plans, handoffs, release notes, capability documentation, production release records, or incident reports. Also trigger it when a plan, release, deployment, or incident occurs without documentation, because in this project undocumented work is unfinished work.
---

# Documentation Skill

## Principles
- **Documents are the system of record.** Contracts, decisions, and rationale live in the repo, not in chat context. If it matters after this session, write it down.
- **Write for the next agent.** Assume the reader is a fresh session with zero context. State what exists, what changed, and why.
- **Short and structured beats long and clever.** Use the templates below; fill every section or write "N/A — reason".
- **Decisions carry their why.** When a debate is settled (e.g., by an advisor), record the winning rationale in the relevant document.

## Where documents live
```
docs/
├── plans/          # feature plans and handoffs
├── releases/       # release notes + production release records
├── capabilities/   # living documentation of what the product does
└── incidents/      # incident reports
```

## Templates

### 1. Feature plan (docs/plans/PLAN-<feature>.md)
- **Feature:** one-sentence intent (mirror the Leader's prompt).
- **Scope:** what is in / out.
- **Components touched:** client / server / schema / infra.
- **Risk first:** the riskiest element and how it is proven early.
- **API contract:** endpoints, schemas, errors (or "client-only").
- **Test plan:** cases that constitute 100% coverage for this feature.
- **Open questions:** anything requiring Leader decision.

### 2. Handoff (committed to the CONSUMING repo, docs/plans/HANDOFF-<feature>.md)
- **From / To:** e.g., ios_car_agent → ubuntu_car_agent.
- **What the client has built:** flows, data captured, states.
- **What is required:** operations, data, contract expectations.
- **Return handoff:** implementing agent appends what now exists and how to call it.

### 3. Release notes (docs/releases/RELEASE-<version>.md)
- **Version / date / branch promoted.**
- **Features:** user-visible changes, one line each.
- **Fixes:** bugs resolved.
- **Known gaps:** honest list; empty is suspicious.

### 4. Capability document (docs/capabilities/<area>.md — living)
- **What the product can do** in this area, in user terms.
- **How it works** at contract level (not implementation detail).
- Update in the same PR as the feature that changes it.

### 5. Production release record (docs/releases/PROD-<version>.md)
- **What was deployed, where, when, by whom (agent + Leader approval).**
- **Gates passed:** pr-gate result, deployment-gate result, human QA sign-off.
- **Migrations applied.**
- **Verification:** post-deploy checks run and their results.
- **Rollback plan:** exact steps if this release must be reverted.

### 6. Incident report (docs/incidents/INC-<date>-<slug>.md)
- **Summary:** what broke, user impact, duration.
- **Timeline:** detection → mitigation → resolution.
- **Root cause:** technical cause, stated plainly. No blame language.
- **What caught it / what missed it:** which gate or test should have caught this.
- **Actions:** concrete changes — each becomes a skill update, a test, or a gate improvement. An incident that doesn't improve a gate is wasted.
