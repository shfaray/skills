---
name: skill-routing
description: |
  Always load this skill at the start of every session, before any other skill. It routes a request to the right skill and names the precedence patch to load first, so overlapping skills stop fighting.
  Covers: commits, commit messages, branches, PRs, releases, history rewrites, Gradle audits/runs/wrapper upgrades, rewrites, humanizing, persuasive edits, commit or PR bodies, presentations and slide decks, AGENTS.md and SKILL.md edits.
  Триггеры: коммит, сообщение коммита, PR, ветка, rebase, gradle, проверь билд, humanize, очеловечь, перепиши, убедительнее, слайды, презентация, pptx.
---

# Skill routing

Load order for every task: this file, then the precedence patch it names,
then one owner skill.

## Precedence patches

- `git-precedence` — any commit, commit message, branch, PR, release or history
  rewrite. Routes `git-commit`, `commit-message-storyteller`,
  `git-workflow-and-versioning`, `git-conventions`, `git-advanced-workflows`.
- `gradle-precedence` — any Gradle audit, run, failure or wrapper upgrade.
  Routes `gradle-best-practices`, `gradle-run`, `gradle-wrapper-upgrade`.
- `text-precedence` — any rewrite, humanize, persuasive edit, commit/PR body or
  `AGENTS.md`/`SKILL.md` edit. Routes `universal-humanizer`, `hum-rhetoric`,
  `pr`, `git-commit`, `writing-for-agents`.
- `slides-precedence` — any presentation, slide deck or `.pptx`/`.potx` work.
  Routes `pptx`, `slides`, `baoyu-slide-deck`.

## Rules

- Never pick an underlying skill from its own description alone when a patch
  covers the topic. The patch table is the source of truth for routing.
- Load one owner from the cluster, plus the rule-holder (`git-conventions`) when
  the task is a commit or PR. Do not load the whole cluster.
- If a patch cannot be loaded, say so instead of improvising the routing.
- Do not edit the routed skills to "fix" a conflict. The patches are the
  intended override layer; the originals stay read-only.
- Patches live in `~/.agents/skills/<name>/SKILL.md`.
- If this file is missing from context and a request falls under a cluster
  above, read it before choosing a skill.
