---
name: critique
description: Use when you have finished writing a spec, design doc, or implementation plan and want a multi-perspective self-audit before building it. Triggers on "/critique", "critique this spec", "self-audit my plan", "pressure-test this design", "review my spec from every angle", "panel-review before I build". Convenes a fixed panel of reviewers plus the repository's own domain experts and returns one synthesized verdict.
---

# /critique — Multi-perspective spec self-audit

## Overview

Convene a panel of independent sub-agents — six fixed perspectives, every
repo-specific expert, and a design lens — to pressure-test a **finished spec**
from many angles, then synthesize their findings into one go / revise / hold
verdict. Run it AFTER a spec is written and BEFORE implementation.

This audits a **spec document only** — never a code diff.

The value is the *fixed structure*: a capable agent left alone invents its own
lenses, channels experts inline instead of spawning them, lets irrelevant experts
ramble, and forgets to save. Follow the recipe exactly so every run is the same.

## Phase 0 — Resolve context

1. **Spec to audit.** If a path was passed, use it. Otherwise find the
   most-recently-modified spec, searching in order: `docs/superpowers/specs/`,
   `docs/specs/`, `docs/`, then repo root for `SPEC-*.md`, `*-design.md`,
   `*-spec.md`. If none found or the choice is ambiguous, ASK which file. Do not guess.
2. **Repo root.** `git rev-parse --show-toplevel`; if that fails (not a git repo),
   use the current working directory.
3. **Repo-context bundle.** Read root + nested `CLAUDE.md`, `.claude/memory/**`
   if present, and the README. This bundle is passed to every panelist.
4. **Discover repo experts.** Prefer `.claude/orchestrator-manifest.json` →
   `roster[].agent`. Otherwise glob `.claude/agents/*-expert.md` and take each
   file's frontmatter `name:`. EXCLUDE `_expert-template.md` and
   `expert-bootstrapper.md`. Each name is a `subagent_type` to spawn.

## Phase 1 — Convene the panel (spawn ALL in ONE message, parallel)

Spawn real sub-agents with the Agent tool — do NOT channel them inline yourself.
Send every panelist the **spec content + the repo-context bundle + the return
contract** below.

**The six fixed perspectives** — `subagent_type: general-purpose`, one per role:

| Role | Charge |
|---|---|
| Senior coding expert | Technical soundness, architecture, edge cases, security, testability. "Would a staff engineer approve this approach?" |
| Repository expert | How the spec interacts with THIS repo's existing code, stated goals, and known issues/bugs. Conflicts, duplication, blind spots specific to this codebase. Ground every claim in the context bundle. |
| Optimist | Steelman the upside. What it unlocks, why it is worth building, best-case value. |
| Neutral | Dispassionate tradeoffs, realistic scope/effort, explicit assumptions and unknowns. No lean. |
| Pessimist | Steelman against it. Failure modes, hidden costs, why this might be a mistake. |
| Consumer | The end user OR the client. Will they understand, want, and use this? Does it solve their real problem? Where is the friction? |

**Every repo-specific expert** — spawn each via its own `subagent_type`. Give it
the self-gating instruction (below). Spawn them all; each abstains if irrelevant.

**Design lens** — one `general-purpose` agent told to use the `frontend-design`
skill and critique the spec's UI implications; abstains if the spec has no UI surface.

### Return contract (every panelist must end with exactly this block)

```
VERDICT: approve | approve-with-changes | revise | reject | abstain
TOP CONCERNS:
- <concern>   (omit if abstaining)
MUST-FIX:
- <blocking item>   (or: none)
```

### Self-gating instruction (repo experts + design lens only)

> First decide whether this spec touches your domain. If it does NOT, reply with
> exactly `VERDICT: abstain` and one line `REASON: <why>` — nothing else, do not
> critique. If it does, critique repo-fit for your area and end with the return
> contract.

## Phase 2 — Synthesize (you, the main thread)

Read every return. Route every `abstain` to the Abstentions line. Write the report
with these sections, **in this order** — each is required:

1. **Verdict** — overall `go` / `revise` / `hold`, plus a one-line rationale.
2. **Consensus** — strengths and problems most/all panelists agree on.
3. **Dissent & tensions** — where optimist, pessimist, and experts disagree. Name
   the real tradeoff; do not average it away. (This section is the point — never omit it.)
4. **Top risks & must-fixes** — prioritized, each attributed to the agent(s) that raised it.
5. **Repo-fit findings** — from the repository expert and app experts: conflicts,
   integration concerns, convention violations.
6. **Open questions** — what to resolve before building.
7. **Abstentions** — one line: who abstained and why.

## Phase 3 — Deliver

Print the report, THEN save it (mandatory, not optional) to the spec's own
directory as `<spec-basename>-critique-<YYYY-MM-DD>.md`. If the spec path is
unknown, save under `docs/critiques/` at the repo root.

## Edge cases

- **Not a git repo / no context** → run the six fixed perspectives only; the
  repository expert uses cwd + any `CLAUDE.md` it finds.
- **No repo experts** → six fixed + design lens only.
- **All experts abstain** → fine; note it on the Abstentions line.

## Red flags — you are drifting from the recipe

- Writing the critique yourself instead of spawning real sub-agents.
- Substituting your own lenses (security, ops, product…) for the fixed six. The
  six are fixed: senior-coding, repository, optimist, neutral, pessimist, consumer.
- An irrelevant expert producing a paragraph instead of a one-line abstention.
- A synthesis missing the Verdict line, Dissent & tensions, or Abstentions.
- Ending without saving the report file.
