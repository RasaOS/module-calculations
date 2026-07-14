# content/ — what `rasa.module.calculations` ships

A **toolkit-shaped module**: one capability (a calculations lab
notebook) mounted into a parent domain or tenant. Everything here is
generic — zero subject knowledge. The parent supplies the subject; this
module supplies the discipline.

| Path | Installs to | What it is |
|---|---|---|
| `skills/calc/` | `.claude/skills/calc/` | **The capability.** `/calc` — enforces one topic folder per question (stamped record + exact script + env-stamped run capture) in the parent's repo-side `calculations/`. |
| `skills/sync/`, `skills/promote/`, `skills/whoami/` | `.claude/skills/…` | Inherited Element-mechanics (SA-024/025): smart-pull upstream (`/sync`), smart-push local (`/promote`), state the composed identity (`/whoami`). |
| `skills/README.md` | `.claude/skills/README.md` | Skill-folder conventions. |
| `lab-notebook/` | *(copied by hand into the parent's repo-root `calculations/`)* | The canonical scaffold the parent adopts once: `README.md` (the contract + index), `TEMPLATE.md` (the topic record), `requirements.txt` (numpy/scipy). Authoring-time, not auto-installed. |

## The adapter seam

The per-project concern this module delegates to the parent is the
**`calculations/` directory itself** — it lives at the *parent's* repo
root (like `reference/`), is parent-owned, and holds the parent's own
topics and its ingestion/authoring coupling. This module ships only the
generic skill + the scaffold + the contract; it never owns a parent's
numbers. On first use the parent copies `lab-notebook/*` into its
repo-root `calculations/` and extends from there.

## Reference adoption

`rasa.domain.alignment` is the origin and reference consumer — the
`/calc` discipline and this scaffold were extracted from it. See its
`calculations/` for worked topics.
