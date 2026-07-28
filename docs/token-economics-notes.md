# Token Economics Notes (living document)

Tokens are money, and money is always scarce. This file collects what I learn
about running agents economically. It will keep changing — watch the repo.

## What I know so far

**Surface matters more than model.** The same model through different surfaces
has radically different token economics. The Xcode plugin exhausted my limits
in under 10 minutes; Claude Code CLI on the same project ran about an hour.
Measure, compare, and pick your surface deliberately.

**Standing knowledge belongs in the environment, not the prompt.** Skills,
CLAUDE.md, and memory files carry the methodology so I never re-explain it.
My working prompts are two to three lines: intent only.

**Small features mean small contexts.** One focused feature at a time keeps
the context lean and the agent's reads targeted.

**Advisors are a luxury good.** Sub-agents, advisor agents, and adversary
agents each burn their own context. The quality gain is real; so is the cost.
Current practice: reserve multi-agent review for gates that matter (PRs,
deployments) rather than every interaction.

## Open experiments

- Instructing agents toward less verbose output: tighter responses, less
  narration, answer-shaped answers. Both directions count — what goes to
  the model AND what comes back.
- Tuning when advisors are worth their tokens vs. when a checklist in the
  main agent's skill is enough.
- Measuring per-feature token cost to find the expensive patterns.

## Findings log

- (add dated entries here as experiments conclude)
