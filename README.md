# /critique — Multi-perspective spec self-audit

A [Claude Code](https://claude.com/claude-code) skill that pressure-tests a
**finished spec, design doc, or implementation plan** before you build it.

Run it after a spec is written and before implementation. It convenes a panel of
independent sub-agents — six fixed perspectives (senior coding expert, repository
expert, optimist, neutral, pessimist, consumer), plus every domain expert defined
in the target repo, plus a design lens — and synthesizes their findings into one
**go / revise / hold** verdict.

The value is the *fixed structure*: instead of a single agent inventing its own
lenses and channeling them inline, `/critique` spawns real sub-agents so each
perspective is genuinely independent, then merges them — surfacing the dissent and
tradeoffs rather than averaging them away.

## What you get

- **Six fixed perspectives** so every run covers the same ground.
- **Repo-aware experts** — auto-discovered from `.claude/orchestrator-manifest.json`
  or `.claude/agents/*-expert.md`; irrelevant ones abstain in one line.
- **A single synthesized report** with a verdict, consensus, dissent & tensions,
  prioritized must-fixes, repo-fit findings, and open questions — saved next to the
  spec it reviewed.

## Install

The skill is a single self-contained file. Drop it in your Claude Code skills
directory so the folder name matches the skill name (`critique`).

**Option A — clone (easiest to update later):**

```bash
git clone https://github.com/boostframe/critique-skill ~/.claude/skills/critique
```

That places `SKILL.md` at `~/.claude/skills/critique/SKILL.md`. The extra files
(README, LICENSE, `.git`) sit alongside it harmlessly — Claude Code only reads
`SKILL.md`.

**Option B — copy the one file:**

Download [`SKILL.md`](./SKILL.md) and save it to:

```
~/.claude/skills/critique/SKILL.md
```

On Windows that's `C:\Users\<you>\.claude\skills\critique\SKILL.md`.

Restart Claude Code (or start a new session) and the skill is available.

## Usage

Once a spec exists, run:

```
/critique
```

It finds your most-recent spec (searching `docs/superpowers/specs/`, `docs/specs/`,
`docs/`, then the repo root) — or pass a path:

```
/critique path/to/my-spec.md
```

You can also just say "critique this spec", "pressure-test this design", or
"panel-review before I build".

## Requirements

- [Claude Code](https://claude.com/claude-code) (the skill uses its `Agent` tool to
  spawn the panel).
- Works in any git repo, and in non-git folders too (it falls back to the six fixed
  perspectives).

## License

[MIT](./LICENSE)
