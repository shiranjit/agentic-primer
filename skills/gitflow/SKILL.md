---
name: gitflow
description: Source-control workflow for this project. Use this skill whenever creating branches, committing, opening or merging pull requests, promoting code between environments, tagging releases, or cleaning up branches. Also consult it before any git operation that modifies remote state, and whenever a plan includes "push", "merge", "release", or "deploy" steps.
---

# Gitflow Skill

## Branch model

```
feature/* ──PR──▶ dev ──PR──▶ release ──PR──▶ production
```

| Branch       | Purpose                     | Direct commits | Deletable |
|--------------|-----------------------------|----------------|-----------|
| feature/*    | All development work        | YES (only here)| YES — delete after merge |
| dev          | Integration                 | NO             | NEVER |
| release      | QA / release candidate      | NO             | NEVER |
| production   | Live code                   | NO             | NEVER |

## Hard rules
1. **Feature branches are the only branches that accept direct commits.** Everything else changes only by PR + merge commit.
2. **Every promotion is a PR:** feature → dev, dev → release, release → production. No exceptions, no fast-forward pushes, no direct merges.
3. **Never delete dev, release, or production.** Delete feature branches after merge to keep the tree clean.
4. **No force-push. No history rewrite on shared branches. No branch deletion beyond merged feature branches.** If an operation would delete or rewrite anything outside a feature branch: STOP and ask the Leader.
5. **Every PR is gated.** Before merge, invoke the `pr-gate` skill: an advisor agent reviews the PR through the project's defined review lens and returns GO / NO-GO. NO-GO blocks the merge.
6. **Promotion to production additionally requires** that the release candidate has passed human QA on a real device. The Leader's approval is the final gate.

## Naming and hygiene
- Branch names: `feature/<short-kebab-description>` (e.g., `feature/estimate-approval-flow`).
- One feature per branch. Small branches merge sooner and break less.
- Commit messages: imperative mood, first line ≤ 72 chars, body explains *why* when non-obvious.
- Keep feature branches current with dev by merging dev in; do not rebase shared work.

## Credentials
- Repository operations use scoped, least-privilege access tokens retrieved from the password manager. Never request, echo, store, or commit credentials. Never widen a token's scope to make an operation easier — ask the Leader instead.

## Automated promotion protocol
When a gate passes, the agent may promote automatically via the hosting provider's API (create PR → advisor review via `pr-gate` → merge on GO), provided: (a) the operation is on the standard promotion path above, (b) no rule in this skill is violated, and (c) production promotions still receive explicit Leader approval before merge.
