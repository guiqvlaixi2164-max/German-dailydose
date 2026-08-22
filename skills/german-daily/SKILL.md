---
name: german-daily
description: >
  Daily ~20-minute German practice session — B2 vocabulary, grammar and reading with
  A2-B1 spiral revision and A2-B1.5 translation writing. Six sections delivered as one
  worksheet, then corrected. Use when the user asks for German practice, a German
  exercise, Deutschuebung, daily German, or invokes /german-daily.
---

# german-daily

**STATUS: NOT YET IMPLEMENTED — Stage 0 of BUILD_PLAN.md.**

If this skill is invoked right now, say exactly this and stop:

> The `german-daily` skill is still under construction — only the repo skeleton (Stage 0)
> exists. The session logic arrives in Stage 5. See BUILD_PLAN.md for what is left.

Do **not** improvise a German session from this file. An improvised session would write a
malformed entry to the learner log and corrupt the rotation state that later stages depend on.

---

## Recorded design decisions (Stage 0)

These are fixed now because later stages depend on them.

### Data directory resolution

Resolve once at session start, first hit wins:

1. `$GERMAN_DAILY_HOME` — if set and non-empty
2. `~/.german-daily/` — the default (on Windows: `%USERPROFILE%\.german-daily\`)

Create the directory if it does not exist, and tell the user the path the first time.

Layout inside it:

```
<data-dir>/
├── progress.md          append-only session log
├── profile.md           optional, hand-edited by the user
└── worksheets/
    └── YYYY-MM-DD.md    archived worksheet + corrections
```

### Hard rule: no learner data inside this repository

Before writing anything, check the resolved data directory against the location of this
skill file. **If the resolved path lies inside the skill repository, stop and report the
problem — do not write.** The repository is published publicly; a stray `progress.md` is a
privacy leak, not a tidiness issue.

`.gitignore` blocks `progress.md`, `profile.md`, `worksheets/`, `data/` and `.german-daily/`
as a second line of defence, but the check above is the real one.

### Reference-loading discipline

Reference files under `references/` are loaded in **slices**, never whole: the two grammar
entries selected for the day, and the one vocabulary domain in play. Loading a full reference
file wastes the session's token budget on material that will not be used.

---

## What lands here later

| Stage | Adds |
|---|---|
| S5 | data-dir resolution, startup log read, topic selection, Sections 1–5, correction pass, log write |
| S6 | Section 6 translation generator and its correction procedure |
| S7 | `--focus`, `--topic`, `--short`, `--drills`, `--translate`, `--b2`, `--review`, `--stats` |
