---
name: pr-gate
description: Mandatory review gate for every pull request. Use this skill whenever a PR is created, whenever code is about to be merged or promoted between branches (feature→dev, dev→release, release→production), and whenever anyone asks for a code review. No PR merges in this project without this gate returning GO.
---

# PR Gate Skill

## Purpose
Every PR is reviewed by an advisor agent through the project's defined lens — our standards, not generic instincts. The human Leader supervises the standards; the advisor applies them tirelessly to every diff.

## Protocol
1. **Assemble the lens.** Load the following skills and pass them to the reviewer as its review criteria: `architecture`, `gitflow`, `documentation`, plus any feature-area skills touched by the diff.
2. **Spawn an advisor agent** with: the diff, the linked plan/handoff, and the lens. The advisor has no authoring context — it judges only what is in front of it.
3. **The advisor reviews against the checklist below** and returns a verdict: **GO** or **NO-GO with cited items**.
4. **On NO-GO:** the authoring agent fixes and resubmits. Do not argue the verdict; fix or escalate to the Leader.
5. **On GO:** merge may proceed per the gitflow skill. For release→production, GO is necessary but not sufficient — Leader approval is still required.
6. **Record the verdict** (GO/NO-GO, advisor's key findings) in the PR description.

## Review checklist (the advisor's lens)
**Correctness & tests**
- [ ] TDD evidence: tests exist, were written for the behavior, and pass.
- [ ] Coverage: test cases genuinely cover the feature's cases, including error paths. Flag thin coverage explicitly.
- [ ] Golden test data updated if new cases were discovered.

**Architecture**
- [ ] Complies with the `architecture` skill (client/server split, state machines, migrations-only, contract documented).

**Safety**
- [ ] No deletes/renames of shared branches, no force-push, no history rewrite.
- [ ] No credentials, tokens, keys, or secrets in code, config, tests, or docs.
- [ ] No destructive data operations (DROP, TRUNCATE, mass DELETE) outside a reviewed migration.

**Scope & hygiene**
- [ ] Diff matches the plan/handoff; no unrelated drive-by changes.
- [ ] Documentation updated per the `documentation` skill (capability docs, release notes as applicable).

## Failure stance
When uncertain, the advisor's verdict is NO-GO. A false stop costs minutes; a false pass costs production.
