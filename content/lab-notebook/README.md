# calculations/ — the lab notebook

> **Scaffold copy.** This is the canonical lab-notebook contract shipped
> by `rasa.module.calculations`. On first use, a mounting Element (a
> domain or tenant) copies this file — plus `TEMPLATE.md` and
> `requirements.txt` — into its **own repo-root `calculations/`**, then
> owns and extends it from there. The `/calc` skill enforces this
> contract; this file is the authority if the two ever disagree.

Every piece of math, numerical work, or scripted calculation done for
the mounting Element gets a **topic folder** here: the record, the exact
script, and the captured run — so any result the Element quotes can be
traced to the code and numbers that produced it, and re-run years later.

Repo-side only (not installed to consumers; outside the `content/`
manifest — like `reference/`). The discipline is enforced by the
**`/calc` skill** that `rasa.module.calculations` mounts into the parent.

```
calculations/
  README.md                 <- this ledger (index + contract)
  TEMPLATE.md               <- copy-me topic record
  requirements.txt          <- shared deps for the suite
  <topic-slug>/
    README.md               <- the record: stamped metadata + narrative
    <script>.py             <- the exact code that produced the numbers
    run-YYYY-MM-DD.txt      <- captured output, env-stamped
```

## The contract (how a calculation gets logged)

1. **One topic = one question.** Name the folder a short kebab-case
   slug of the question (`projected-schrodinger`), not of the method.
2. **Copy `TEMPLATE.md`** to `<topic>/README.md` and fill **every**
   metadata field — date, session, version-context, scripts, runs,
   ground truth, verdict. An unfilled field is a hole in provenance.
3. **Commit the script beside it** — the exact code that produced the
   numbers, runnable as-is (no scratchpad paths, no absolute paths).
4. **Capture the run.** Prepend the env stamp (date · Element version ·
   session branch · python/numpy/scipy versions · command), save as
   `run-YYYY-MM-DD.txt`, commit it. The record quotes key numbers; the
   capture holds them all.
5. **Validate before interpreting.** A solver must reproduce a *known*
   answer (closed form, scipy special functions, a theorem) before its
   novel numbers mean anything. The record's Ground-truth field says
   what anchored it.
6. **Add the index row** below (newest first).
7. **If the result changes the Element's content** — a new equation, a
   re-statused row, a ruling — follow the Element's own
   ingestion/authoring protocol (`CLAUDE.md`): equation registry, source
   record if it's a ruling, CHANGELOG, version bump. Link record ↔
   content both ways.
8. **Versioning:** a calculation alone does not bump the Element
   version (it is lab provenance, like `reference/`); the content
   changes it motivates do.

## Index

| Topic | Date | Status | Question | Verdict |
|---|---|---|---|---|
| _(none yet — add rows newest-first as topics land)_ | | | | |

## Running

```
pip install -r calculations/requirements.txt
python3 calculations/<topic>/<script>.py
```
