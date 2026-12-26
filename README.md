# Skills

OpenCode skills used on this machine, kept under version control. Each
directory is one skill: a `SKILL.md` with `name` and `description` frontmatter,
plus optional `references/` and `scripts/`.

## Layout

| Path | What it is |
|---|---|
| `<skill>/SKILL.md` | One skill, loaded by the model on demand |
| `universal-humanizer/` | Submodule → `git@github.com:shfaray/universal-humanizer.git` |
| `.gitmodules` | Submodule URL |

## Install

OpenCode discovers `~/.agents/skills` as a global compatibility source, so a
clone placed there is picked up without extra config. On another machine:

```sh
git clone --recurse-submodules git@github.com:shfaray/skills.git ~/.agents/skills
```

Skills load on demand. At each step the model sees only the ID, name and
description, then loads one with the `skill` tool. To hide a skill from that
list, set `metadata.opencode/autoinvoke: false` in its frontmatter; it stays
loadable by ID.

## Routing patches

A few skills overlap on trigger phrases, so one small skill resolves the
overlap without touching the originals:

- `text-precedence` — structure vs style, humanizer vs rhetoric, agent docs.

The patch decides ownership; the routed skill still owns its detail. Keep the
patch small and edit the originals only when a rule itself changes.

## Contents

| Area | Skills |
|---|---|
| Git | `git-commit`, `pr` |
| Text | `universal-humanizer`, `hum-rhetoric`, `writing-for-agents` |
| Documents | `docx`, `pdf`, `pptx` |
| Research and meta | `research`, `find-skills` |
| Other | `handoff`, `retro` |

`handoff` and `retro` set `disable-model-invocation: true`, so the model never
picks them on its own; invoke them by name.

## Disabled skills

These sit in `~/.agents/.disabled-skills`, outside this repo, and are not
loaded: `milestone-planning`, `minecraft-modding`, `minecraft-texture`,
`technical-design-document`. Move a directory back into `skills/` to re-enable
it, then commit.

## Adding a skill

1. Create `skills/<id>/SKILL.md`.
2. Write a specific `description`. It is the only text the model sees before
   loading the skill.
3. Add the skill to the table above if it belongs to a cluster.
4. Commit.

## Updating the submodule

```sh
git submodule update --remote universal-humanizer
git add universal-humanizer
git commit -m "chore: bump universal-humanizer"
```
