# AGENTS.md Optimization

A starter kit for turning AI coding agents into cleaner technical operators inside real repositories.

This repo packages:

- `AGENTS.md`: global operating rules for repo hygiene, context preservation, branch discipline, codebase clarity, verification, and handoff.
- `skills/agent-copy/`: a reusable skill that copies the global `AGENTS.md` into a repo and appends repo-specific guidance.
- `skills/new-repo/`: a reusable skill for creating new repos with clean GitHub defaults, repo-local agent instructions, and stack/run/test notes.
- `docs/article-base.txt`: Shane's draft article base for social posts and README positioning.

## Why This Exists

AI coding agents are useful, but without operating rules they can drift, overbuild, rewrite user-provided context, and pollute Git branches with tool-generated branch names.

This starter kit is built to prevent that by giving agents a clear operating contract before they touch a codebase.

## Install

Copy `AGENTS.md` into your global agent instruction folder:

```bash
mkdir -p ~/.codex
cp AGENTS.md ~/.codex/AGENTS.md
```

Optional Claude-style install:

```bash
mkdir -p ~/.claude
cp AGENTS.md ~/.claude/AGENTS.md
```

Then copy the skills into your agent skill directory:

```bash
mkdir -p ~/.codex/skills
cp -R skills/agent-copy ~/.codex/skills/
cp -R skills/new-repo ~/.codex/skills/
```

## Recommended Workflow

Use `AGENTS.md` as the global instruction layer, then use `agent-copy` inside each repo to create repo-local agent instructions.

The repo-local version is important because agent apps do not always reliably load global/root instruction files across every session. A local `AGENTS.md` gives Codex, Claude-style agents, and other coding agents explicit instructions every time they start work in that repository.

## New Repo Skill

The `new-repo` skill exists to make new project creation less chaotic.

It instructs the agent to verify Git identity, branch defaults, repo visibility, remotes, stack choices, run/test commands, and repo-local agent guidance before implementation work begins. It is meant to stop new repos from starting with unclear ownership, wrong author identity, missing instruction files, or accidental GitHub defaults.

## Agent Copy Skill

The `agent-copy` skill copies the global `AGENTS.md` into the current repo and appends a repo-specific guide.

It preserves the global rules exactly, then documents the local repo's stack, commands, branch rules, build/test flow, project-specific operating notes, and boundaries.

## Repo Structure

```text
agents-md-optimization/
  AGENTS.md
  README.md
  docs/
    article-base.txt
  skills/
    agent-copy/
      SKILL.md
    new-repo/
      SKILL.md
```

## GitHub Defaults

This repo follows the same branch hygiene rules as the included `AGENTS.md`:

- `main` is the source-of-truth integration branch.
- Do not create `codex/*`, `claude/*`, generated, detached, temporary, or orphan branches.
- Use human-readable branches only when branch isolation is needed.
- Do not push to GitHub without user confirmation.
