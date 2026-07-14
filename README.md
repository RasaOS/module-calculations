# Rasa · Module · Calculations

**Canonical name:** `rasa.module.calculations`
**Repo / folder:** `module-calculations`
**Kind:** `module` (canon Spec §6; mounts into a `domain` or `tenant`)
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0 (initial)
**Status:** Live scaffold — the `/calc` capability + lab-notebook scaffold, extracted from `rasa.domain.alignment`.

## What this is

A focused, mountable capability: a **calculations lab notebook**. When a
domain or tenant requires this module, it gets the `/calc` skill and a
canonical scaffold that turn every calculation, numerical test,
simulation, or math script into a **traceable topic** — a stamped
record, the exact script, and an env-stamped run capture — so no number
the Element quotes is an orphan, and every result can be re-run years
later.

The discipline: **one topic = one question**; **no orphan numbers**;
**validate against a known answer before interpreting**; **stamp every
provenance field**. The full contract lives in
`content/lab-notebook/README.md`; the enforcement lives in
`content/skills/calc/SKILL.md`.

## How it mounts (the adapter seam)

A module ships the generic capability and delegates the per-project
concern to a **parent-owned seam**. Here the seam is the parent's own
repo-root **`calculations/`** directory (repo-side, like `reference/` —
never inside `content/`). On adoption the parent copies
`content/lab-notebook/{README.md,TEMPLATE.md,requirements.txt}` into its
`calculations/` once, then owns and extends its own ledger. This module
supplies only the skill, the scaffold, and the contract — never a
parent's numbers.

Declare it in a parent's `rasa.json`:

```json
"requires": { "elements": [ { "name": "rasa.module.calculations", "version": ">=0.1.0" } ] }
```

## Layout

| Path | What |
|---|---|
| `content/skills/calc/` | `/calc` — the enforcement skill (the capability). |
| `content/skills/{sync,promote,whoami}/` | Inherited Element-mechanics (SA-024/025). |
| `content/lab-notebook/` | The canonical `calculations/` scaffold (contract + template + deps) the parent adopts. |
| `rasa.json` | Formal declaration (`kind: module`, `requires.parent_kind`, `element.files`). |
| `bin/` | `init`, `check-manifest`, `check-shape` (inherited Element tooling). |

## Origin

Extracted from `rasa.domain.alignment` v0.18.0, where the `/calc`
discipline was first authored (its `calculations/` holds the reference
topics). This module generalizes it so any domain or tenant can adopt
the same provenance discipline.

## See also

- `content/lab-notebook/README.md` — the lab-notebook contract (authority).
- `content/skills/calc/SKILL.md` — the `/calc` enforcement skill.
- Canon Spec §6 — the `module` kind; `requires.parent_kind`.
- `elements/REGISTRY.md` — this Element's registry row.
