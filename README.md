# german-daily

A Claude Code skill that gives you **one balanced German practice session per run** — about
20–25 minutes, six sections, all written skills in comparable weight. Reception at B2,
production at A2–B1.5, with A2–B1 revision built into every session so earlier material does
not rot.

No listening, no speaking, no audio — written practice only, by design.

```
Turn 1  Claude → Sections 1–5 as one worksheet, no answers
Turn 2  you    → all answers in one message
Turn 3  Claude → corrections, per-section scores, Diagnose, then the translation block
Turn 4  you    → six German translations
Turn 5  Claude → corrections, model versions, building blocks, log entry
```

A full run in [examples/sample-session.md](examples/sample-session.md).

| § | Section | Level | Items |
|---|---|---|---|
| 1 | Wortschatz | B2 | 6 |
| 2 | Grammatik — one focused topic | B2 | 6 |
| 3 | Lesen — 180–250 word text | B2 | 4 |
| 4 | Wiederholung | A2–B1 | 5 |
| 5 | Rektion & feste Wendungen | B1–B2 | 3 |
| 6 | Schreibtraining: Übersetzung | A2–B1.5 | 6 |

Three rotations advance one step per run, so 14 B2 grammar topics, 12 revision topics and 4
content domains all come round without repeating: no B2 topic returns within 14 days.

**Writing practice is translation with hints.** You get an English sentence and a bare hint
word — `(Hinweis: erinnern)`, never `sich erinnern an + Akk`. Recalling the construction is the
exercise. The six sentences fill the six slots of an argumentative paragraph (These, Begründung,
Beispiel, Einräumung, Folge, Fazit), so they double as essay building blocks.

## Requirements

Claude Code. Nothing else — no Python, no dependencies, no background processes.

## Install

Clone, then make the skill visible to Claude Code.

```bash
git clone <repo-url> german-daily && cd german-daily
```

**As a user skill** (available from any directory) — bash:

```bash
ln -s "$PWD/skills/german-daily" ~/.claude/skills/german-daily
```

PowerShell (a junction needs no admin rights or Developer Mode):

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\german-daily" `
         -Target "$PWD\skills\german-daily"
```

If symlinks are unavailable, copy the directory instead — but then re-copy after every `git pull`.

**As a project skill** (only inside the clone) — the link is not in the repository, so create
it once after cloning:

```bash
mkdir -p .claude && ln -s "$PWD/skills" .claude/skills
```

```powershell
New-Item -ItemType Directory -Force .claude | Out-Null
New-Item -ItemType Junction -Path ".claude\skills" -Target "$PWD\skills"
```

`.claude/` is gitignored, so this stays local and never travels with the repo.

## First run

```
/german-daily
```

The first session **calibrates**: the same six sections, but items spread across A2, B1 and B2
so the first log entry is informative. Claude also creates your data directory and tells you
where it is — by default `~/.german-daily/` (`%USERPROFILE%\.german-daily\` on Windows).

Later runs adapt: rotations advance, one item carries forward, and your most frequent error tags
steer what gets drilled.

## Daily use

Answer the whole worksheet in one message, numbering however you like. Partial answers are fine
— unanswered items are marked `nicht bearbeitet` and the score uses a reduced denominator.

**Type umlauts however you can.** `ae/oe/ue` for `ä/ö/ü` and `ss` for `ß` are accepted silently
and never cost you a point. What *is* counted is a missing umlaut that changes the form:
`Muetter` is fine, `Mutter` where the plural `Mütter` is meant is a grammar error.

## Arguments

| Command | What it does |
|---|---|
| `/german-daily` | the standard run |
| `/german-daily --short` | ~10 minutes: fewer items, no Rektion, 4 translations |
| `/german-daily --drills` | Sections 1–5 only |
| `/german-daily --translate` | translation block only |
| `/german-daily --focus <topic>` | force today's B2 grammar topic |
| `/german-daily --topic <domain>` | force today's content domain |
| `/german-daily --b2` | raise the translation block to B2 |
| `/german-daily --review` | build the whole run from what you got wrong |
| `/german-daily --stats` | summarise your log — trends, coverage, vocabulary count |

Plain language works too: „kurze Runde heute“ is `--short`.

## Your data

Everything personal lives **outside this repository**, in your data directory:

```
~/.german-daily/
├── progress.md          one appended block per session
├── profile.md           optional, hand-edited by you — goals, weak spots
└── worksheets/
    └── YYYY-MM-DD.md    archived worksheet + corrections
```

Set `GERMAN_DAILY_HOME` to put it somewhere else. Nothing is uploaded anywhere, and the skill
refuses to write learner data inside the repository even if invoked from it. `.gitignore`
blocks `progress.md`, `profile.md` and `worksheets/` as a second line of defence.

Only the last 7 log blocks are read on a normal run, so cost stays flat as the log grows.
`--stats` is the one command that reads the whole file.

## Customising

Everything the skill teaches lives in `skills/german-daily/references/`:

| File | Change it to… |
|---|---|
| `grammar-b2.md` | add or reorder the 14 B2 topics — the index table is the rotation |
| `grammar-a2b1.md` | same for the 12 revision topics |
| `vocab-pools.md` | swap the four domains, or add words; `[B1]` marks safe hint words |
| `translation-bank.md` | scaffolding phrases, and the A2–B1.5 structures §6 samples |
| `correction-style.md` | error tags, spelling leniency, how much explanation you get |

Ids in the index tables are the log keys — rename a topic freely, but keep its id, or rotation
loses its place. To practise at a different level, change which structures `translation-bank.md`
lists as sampleable and which as excluded.

Design notes: [SPEC.md](SPEC.md) for what it does and why, [BUILD_PLAN.md](BUILD_PLAN.md) for
how it was built and what each stage verified.

## License

MIT — see [LICENSE](LICENSE).
