# CLAUDE.md — `rasa.module.calculations`

> **Who you are (canon SA-025).** `rasa.module.calculations` — a
> mountable RasaOS **module**: a calculations lab-notebook capability.
> Substrate: **RasaOS**; role: **module** (mounts into a `domain` or
> `tenant`). On install `bin/init` renders `rasa.json#rasa.identity` into
> `.claude/rasa-identity.md`; `/whoami` composes the full identity.

Per-repo working contract for Claude sessions opened inside this folder.
Extends the user-level Claude contract and the `rasa.tenant.rasaos` workspace
contract; does not override them.

## What you are when you're in this folder

You are working on **`rasa.module.calculations`** — a focused, opt-in
capability that mounts into a parent domain or tenant and gives it a
**calculations lab notebook**: the `/calc` skill + the canonical
`calculations/` scaffold. The module ships the *discipline*, never the
*subject*. Every file here is domain-agnostic.

The capability was extracted from `rasa.domain.alignment` v0.18.0, the
origin and reference consumer.

## The one invariant: this module owns no numbers

The `calculations/` directory is **parent-owned** — it lives at the
mounting Element's repo root (repo-side, like `reference/`), **never**
inside this module's `content/`. This module supplies:

- `content/skills/calc/SKILL.md` — the enforcement skill.
- `content/lab-notebook/` — the canonical scaffold (`README.md` contract,
  `TEMPLATE.md`, `requirements.txt`) a parent copies into its repo-root
  `calculations/` once, on adoption.

If you ever find yourself adding a concrete topic folder or a real
calculation here, stop — that belongs in a *parent's* `calculations/`,
not in the module.

## Source of truth

- **The workspace canon** (`canon/` in `rasa.tenant.rasaos`) —
  authoritative for architecture. Spec §6 defines the `module` kind and
  `requires.parent_kind`; ELEMENT_CONTRACT.md §7 defines `opt-in` mount
  policy; §9 the validation gates.
- **`content/lab-notebook/README.md`** — the lab-notebook contract
  (the authority the `/calc` skill enforces).
- **This folder's `rasa.json`** — formal declaration.

## Don'ts

- **Don't put real calculations or topic folders in this module.** It is
  the scaffold + skill, not a lab. (See the invariant above.)
- **Don't re-couple the `/calc` skill to a specific corpus.** It must
  reference the *mounting Element's* own ingestion protocol, staying
  subject-neutral. The alignment-specific version stays in alignment.
- **Don't bin/init this Element into itself** — `content/` is the source;
  `.claude/` is for sessions. They don't duplicate.
- **Don't bump `contract_version` to 1.4.0** — the whole fleet stays on
  `1.3.0` (the last published contract) until the coordinated v1.4.0
  lock. Author to the current v1.4.0 rules, declare `1.3.0`.
- **Don't add domain-authoring skills back** (codify/new-skill/onboard,
  rules/, agents/, templates/) — they were stripped on purpose to keep
  the module focused on the one capability.

## How a version bump works

- **Patch** — typo/doc fix in the skill or scaffold, no behavior change.
- **Minor** — additive: a new scaffold file, an extra provenance field,
  a clarified contract clause. Consumers adopt opportunistically.
- **Major** — a breaking change to the contract or the `/calc` process
  that forces consumers to migrate their `calculations/`. Avoid without
  explicit direction.

Each bump: edit `VERSION`, `rasa.json#version`, write a `CHANGELOG.md`
entry, then `bin/check-manifest` **and** `bin/check-shape` green before
tagging. Register in the workspace `elements/REGISTRY.md` +
`elements/CHANGELOG.md` (track #2) + `canon/AUDIT.md`.
