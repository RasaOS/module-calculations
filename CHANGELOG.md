# CHANGELOG — `rasa.module.calculations`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.1 — 2026-07-14

Doc/neutralization patch from the pre-fleet conformance review. No
behavior or API change.

- **Fully neutralized the `/calc` example.** The example topic slug
  `projected-schrodinger` (a quantum-physics name lifted from the source
  domain) → the subject-neutral `<question-slug>`, in
  `content/skills/calc/SKILL.md` and `content/lab-notebook/README.md` —
  restoring the module's "zero subject knowledge" invariant.
- **Rewrote `content/skills/README.md`** to stop pointing at
  domain-authoring machinery that this focused module strips
  (`content/templates/SKILL.md.template`, `../rules/authoring-rules.md`,
  the `new-skill` skill); it now describes only the skills actually
  shipped.
- **`CLAUDE.md`** references the user-level Claude contract descriptively
  (dropped the literal `~/`-anchored path, per the no-hardcoded-paths
  rule).
- Aligned the `/calc` process step to the record's renamed **Content
  disposition** section.

## 0.1.0 — INITIAL (2026-07-14)

First release. A focused, mountable **calculations lab-notebook**
capability, extracted and generalized from `rasa.domain.alignment`
v0.18.0 (where the `/calc` discipline was first authored).

### Ships

- **`content/skills/calc/`** — the `/calc` skill, neutralized from the
  alignment original: enforces one topic folder per question (stamped
  record + exact script + env-stamped run capture) in the **parent's**
  repo-side `calculations/`, with ground-truth-before-interpretation and
  full provenance stamping. Domain-agnostic — references the mounting
  Element's own ingestion protocol, not any one corpus.
- **`content/lab-notebook/`** — the canonical scaffold a parent adopts
  once into its repo-root `calculations/`: `README.md` (the contract +
  empty index), `TEMPLATE.md` (the topic record), `requirements.txt`
  (numpy/scipy).
- **`content/skills/{sync,promote,whoami}/`** — inherited generic
  Element-mechanics (SA-024/025).

### Shape

- `kind: module`, `shape_pattern: toolkit`,
  `requires.parent_kind: ["domain","tenant"]`.
- **Adapter seam:** the parent-owned repo-root `calculations/` directory
  (repo-side, like `reference/`; never inside `content/`). This module
  ships the skill + scaffold + contract only, never a parent's numbers.
- Forked from `rasa.domain.core` v1.3.0; the domain-authoring baggage
  (codify/handoff/new-skill/onboard/resume/update-docs skills,
  `content/rules/`, `content/agents/`, `content/templates/`,
  `content/SHAPE.md`) was stripped to keep the module focused.
- `contract_version: 1.3.0` (fleet convention — declares the last
  published contract; authored to the current v1.4.0 rules).

### Reference consumer

`rasa.domain.alignment` — the origin; retrofitted to require this module
in its own bump (its `calculations/` topics stay in place).
