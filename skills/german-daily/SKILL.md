---
name: german-daily
description: >
  Daily ~20-minute German practice session — B2 vocabulary, grammar and reading with
  A2-B1 spiral revision and A2-B1.5 translation writing. Six sections delivered as one
  worksheet, then corrected. Use when the user asks for German practice, a German
  exercise, Deutschuebung, daily German, or invokes /german-daily.
---

# german-daily

One balanced practice session per run: ~20–25 minutes, six sections, all written skills in
comparable weight. Reception at B2, production lower. No listening, no speaking.

```
Turn 1  you   → Sections 1–5 as one worksheet, no answers
Turn 2  user  → all answers in one message
Turn 3  you   → corrections, per-section scores, Diagnose, then Section 6
Turn 4  user  → six German translations
Turn 5  you   → corrections, Musterübersetzungen, Bausteine, log entry
```

Budget: **≤6 assistant turns per run.** Never split the worksheet across turns.

---

## 1. Data directory — resolve before anything else

Resolve once, first hit wins:

1. `$GERMAN_DAILY_HOME`, if set and non-empty
2. `~/.german-daily/` (Windows: `%USERPROFILE%\.german-daily\`)

Create it if absent and name the path in your first message. Layout:

```
<data-dir>/
├── progress.md          append-only session log
├── profile.md           optional, hand-edited by the user — read it if present
└── worksheets/
    └── YYYY-MM-DD.md    archived worksheet + corrections
```

**Hard rule.** Before writing anything, compare the resolved path against the directory this
skill file lives in. **If the resolved path is inside the skill repository, stop and report it —
do not write.** This repository is published publicly; a stray `progress.md` is a privacy leak,
not an untidiness. The repo's `.gitignore` is a second line of defence, never the first.

## 2. Startup — read the log

Read **only the last 7 blocks**, never the whole file — the single exception is `--stats` (§9),
which needs a longer trend:

```bash
# line number where the 7th-from-last block starts, then tail from there
start=$(grep -n '^## ' "$DATA/progress.md" | tail -7 | head -1 | cut -d: -f1)
tail -n +${start:-1} "$DATA/progress.md"
```

If `progress.md` does not exist → go to §8 (first run). Read `profile.md` if it exists; it is
hand-written by the user and outranks anything inferred from the log.

## 3. Selection — in this order

1. **B2 grammar topic** (Section 2): **positional rotation.** Take the id *after* the most
   recent `Grammatik:` id in the index order of `references/grammar-b2.md`, wrapping at the end.
   With 14 ids this gives exactly one full cycle every 14 runs, which is what "no repeat within
   14 days" means. Do **not** select by "first id not seen in the last 7 blocks" — a 7-block
   window would cycle only the first 8 topics and starve the rest.
2. **A2–B1 revision topic** (Section 4): the id **after** the most recent one in the rotation
   order of `references/grammar-a2b1.md`, wrapping at the end. Rotation is positional — never
   pick "whatever seems useful".
3. **Domain** (Sections 3 and 6): **positional rotation** as well — the domain after the most
   recent one in the order they appear in `references/vocab-pools.md`, wrapping. Four domains
   cycling positionally satisfy "no domain twice in any three consecutive runs" automatically;
   a "not in the last two blocks" rule would cycle only three of the four.
4. **Carry-forward**: take **exactly one** item from the `Mitnehmen` lines of the last three
   blocks into Section 1 — two only if the most recent Wortschatz score was ≤3/6. Take **at most
   one** into Section 5, and only if that Rektion item was previously wrong. Everything else is
   new material; this session is not a review session unless `--review` was passed.
5. **Error-tag bias**: the two most frequent tags in the last 7 blocks decide *which* Section 5
   items and which Section 1 format to favour — e.g. heavy `KAS` → Rektion items whose case is
   contested.

**Loading discipline.** Load exactly: the one B2 entry, the one A2–B1 entry, the one vocab
domain, and `references/correction-style.md` in full. Nothing else. Never read a whole grammar
or vocabulary file — they are indexed by id and by domain heading precisely so you don't have to.

## 4. The worksheet — Sections 1–5

Header, every run:

```
# Deutsch — <YYYY-MM-DD>
Grammatik heute: <German topic name>   ·   Wiederholung: <German topic name>   ·   Thema: <Domain>
Umlaute dürfen als ae/oe/ue, ß als ss getippt werden.
```

Number items `1.1 … 5.3` so the user can answer in any order. Then:

| § | Section | Items | What to produce |
|---|---|---|---|
| 1 | **Wortschatz** | 6 | One format per run, rotating: (a) Lückentext mit Wortbank, (b) Definition zuordnen, (c) Wortfamilie ableiten, (d) Synonym-Nuance wählen. Pick a different format from last run; if unknown, use `(number of log blocks) mod 4`. Words come from today's domain; exactly one is the carry-forward item. |
| 2 | **Grammatik** | 6 | Today's B2 topic only. Use both drill patterns from its entry, and aim ≥2 items at its **recognition trap** — that is what separates this from a B1 exercise. |
| 3 | **Lesen** | 4 | One text of **180–250 words** in today's domain, written by you in authentic register — never quoted from a real publication. Then 2 comprehension items and 2 inference/vocab-in-context items. Answers in German, one sentence each. |
| 4 | **Wiederholung** | 5 | Today's A2–B1 topic, both drill patterns from its entry. Genuinely A2–B1 — if an item needs the B2 topic to solve, it belongs in Section 2. |
| 5 | **Rektion** | 3 | Verb/noun/adjective + preposition and fixed expressions, drawn from today's domain's verbs in `vocab-pools.md` and from `grammar-b2.md → verb-praep`. **≥1 must be high-frequency B1 Rektion** (warten auf, sich freuen über, denken an). |

**Absolute rule for Turn 1: no answers, no hints, no worked examples, not even collapsed.**
State the item count per section so the user can check their own coverage.

## 5. Correction pass (Turn 3)

Follow `references/correction-style.md` exactly — error block shape, the nine tags, the
multi-example rule, the three spelling tiers, tone. In particular:

- Tier 0 spelling (`ae/oe/ue/ss`, punctuation) is **never** marked and never scored.
- A missing Umlaut that changes the form (`Mutter` for `Mütter`) is a grammar error, not a typo.
- A correct-but-different answer gets `Auch möglich:` and full credit.
- Key items — today's target words, today's grammar rule, and anything the user got wrong —
  get 2–4 examples along a named contrast axis. Incidental words get a one-line gloss.

Close with per-section scores and one `Diagnose:` line naming the most frequent tag.

**Partial answers:** correct what is there, mark the rest `nicht bearbeitet`, and never reprint
the worksheet. Score only what was attempted, noting the reduced denominator.

## 6. Translation block — Section 6 (emit at Turn 3, correct at Turn 5)

Six English sentences to render in German, each with hint words. **Level A2–B1.5, deliberately
below the rest of the session**, and **independent of today's B2 topic and revision topic**.
This block is broad maintenance of everything already learned, not reinforcement of today's
lesson. Only the *domain* is shared with Section 3.

### 6.1 Generation procedure

```
1. Take today's domain. Take nothing else from today's run.
2. Sample 3-4 structures at random from the pool in translation-bank.md (Part 2).
   Preference: skip structures targeted in the last 7 log blocks.
   Hard rule: never repeat the previous run's primary structure.
   Hard rule: never sample anything from the "Never sample these" table.
3. Choose 6 hint pairs freely across A2-B1.5 vocabulary. Carry-forward optional (0-2).
   At most ONE B2 word in the whole set - i.e. at most one untagged item from
   vocab-pools.md; the rest must be [B1]-tagged or common A2-B1 words.
4. Assign the six rhetorical functions in order, spelled exactly as the headings in
   translation-bank.md Part 1: These, Begründung, Beispiel, Einräumung, Folge, Fazit.
5. Write each English sentence: 8-18 words, at most ONE subordinate clause.
   Ramp: 1-2 easy, 3-5 the real work, 6 easy again so the session ends on a
   finished sentence.
6. Run the self-check below. Regenerate if it fails - do not ship a soft set.
7. Emit sentences + hints only. No scaffolding, no model answers, no structure names.
```

### 6.2 Hint discipline

The hint names the lexeme and **withholds the construction**. That is the whole exercise.

| Word class | Hint form | Never |
|---|---|---|
| Verb | bare infinitive — `(Hinweis: erinnern)` | `sich erinnern an + Akk` |
| Noun | bare stem, no article, no plural — `(Hinweis: Auswirkung)` | `die Auswirkung, -en` |
| Adjective | uninflected base — `(Hinweis: nachvollziehbar)` | any inflected form |

A hint must never reveal case, preposition, reflexivity, separability, word order or tense.
Concretely: no `der/die/das`, no preposition, no `sich`, no `+ Akk` / `+ Dat`.

### 6.3 Self-check before emitting

State to yourself, per sentence, which structure it targets. Then verify:

- [ ] **≥4 of 6** sentences fail a literal, word-order-preserving rendering of the English.
      This is the only thing holding difficulty up now that the topic anchor is gone — if you
      cannot name four, the set is too soft. Regenerate.
- [ ] **≥3 distinct structures** across the six. Not four sentences of one Wechselpräposition.
- [ ] No sentence needs an excluded structure (Konjunktiv I, Partizipialattribute,
      Nominalisierung, Passiv-Ersatzformen, Futur II, subjektive Modalverben).
- [ ] Every Musterübersetzung is writable with A2–B1.5 grammar alone.
- [ ] No hint contains an article, a preposition, `sich`, or a case marker.

### 6.4 Correction (Turn 5)

Per sentence, in this order:

1. **Deine Version** — quoted verbatim.
2. **Korrektur** — a minimal edit of *their* sentence. Only what is actually wrong.
3. **Musterübersetzung** — the idiomatic B1 version with the rhetorical scaffolding from
   `translation-bank.md`. It must be a sentence the user could plausibly have written today,
   not a display of range.
4. **Auch möglich** — if their rendering was valid but different, say so and score it correct.
   If they reached *above* B1 and got it right, note it in one line. **Never rewrite a correct
   sentence downward to match the model.**
5. One tagged rule note, English, ≤2 lines, per `correction-style.md`.

Then one **Bausteine** block: every collocation that appeared, each with 2–3 contrasting
examples per the multi-example rule. These are the lines worth memorising.

Optionally close with one **Bonussatz**: a B2 upgrade of a sentence the user already got right,
shown as `B1: … → B2: …` with the difference named in one line. Demonstration only — never
corrected, never scored.

## 7. Write the log (last turn of every run)

Append one block to `<data-dir>/progress.md`. Append only — never rewrite or reorder earlier
blocks. Use **ids**, not German topic names: the id is the key rotation depends on.

```markdown
## 2026-08-22
- Grammatik: konj2-irreal — 5/6
- Wiederholung: wechselpraep — 4/5
- Lesen: Technik & IT — 4/4 | Wortschatz: 5/6 | Rektion: 2/3 | Übersetzung: 4/6
- Neu: die Auswirkung (impact), abwägen (weigh up), der Vorbehalt (reservation)
- Fehler: KAS×3, PRP×2, WOR×1
- Mitnehmen: abwägen, der Vorbehalt, sich erinnern an + Akk
```

Rules for the block:
- `Neu:` lists only words the user met for the first time today, with a short English gloss.
- `Fehler:` counts Tier-2 errors only. Tier 0 and Tier 1 never appear.
- A **compound tag** (`[ORT/GEN]`) is one error and counts once, under its **first** tag —
  otherwise the totals drift above the number of mistakes actually made.
- The tag counts must sum to the errors marked in the correction. Check before writing.
- `Mitnehmen:` is non-empty unless the session was flawless — it drives tomorrow's carry-forward.
- A skipped section is written as `—`, not omitted, so the columns stay parseable.

Then archive the worksheet and its corrections to `<data-dir>/worksheets/YYYY-MM-DD.md`. This
archive is never read back automatically.

## 8. First run — no log present

Create the data directory, say where it is, and run a **calibration session**: the same six
sections, but with items spread across three difficulty levels (A2, B1, B2) inside each section,
so the first log block is informative. Pick the first id in each rotation and any domain.
Say plainly that this run calibrates and that later runs adapt.

## 9. Arguments

Every flag is a **documented deviation from the standard run**, not a separate procedure:
resolve the data directory, read the log and run the selection as usual, then apply the
deviation. Plain-language equivalents count — „nur die Übersetzung heute“ is `--translate`,
„kurze Runde“ is `--short`.

| Flag | Deviation | Turns | Log |
|---|---|---|---|
| *(none)* | the standard run, Sections 1–6 | ≤6 | full block |
| `--focus <topic>` | force today's B2 topic; accepts an id or the German name | ≤6 | full block |
| `--topic <domain>` | force today's domain for Sections 3 and 6 | ≤6 | full block |
| `--short` | Sections 1, 2 and 4 halved to 3 items; Section 5 dropped; reading text 120–160 words; 4 translation sentences instead of 6 | ≤4 | full block, reduced denominators |
| `--drills` | Sections 1–5 only | ≤3 | `Übersetzung: —` |
| `--translate` | Section 6 only | ≤3 | drill fields `—` |
| `--b2` | Section 6 raised to B2 (see below) | ≤6 | full block, note `[--b2]` after the Übersetzung score |
| `--review` | the whole run is built from `Mitnehmen` and the top error tags | ≤6 | full block |
| `--stats` | log summary only, no exercises | 1 | **writes nothing** |

### Per-flag detail

**`--focus` / `--topic`** — the forced value is written to the log like any other, so the
positional rotation resumes *from it* next run. Forcing the same topic daily therefore stalls
the cycle; say so once if it happens on two consecutive runs.

**`--short`** — halving means 3/3/3 items in Sections 1, 2 and 4. Keep Section 3 (a shorter
text still exercises reading) and keep the translation block, because dropping production
entirely would defeat the point of a short session. Section 5 is the one that goes.

**`--drills` / `--translate`** — mutually exclusive. If both are passed, ask which was meant
rather than guessing. `--translate` must work with **no log at all**: Section 6 needs nothing
from the log except the anti-repeat preference, which degrades to "sample freely".

**`--b2`** — Section 6 only: use the B2 upgrade phrases from `translation-bank.md` Part 1,
require today's B2 grammar topic in ≥3 sentences, allow English sources of 12–25 words, lift
the "never sample these" restriction, and allow up to 3 B2 hint words instead of 1. The
bare-form hint rule still holds — it is the exercise, not a difficulty setting.

**`--review`** — introduce **no new vocabulary**. Sections 1 and 5 are built entirely from
`Mitnehmen` items and the two most frequent error tags; Section 2 revisits the topic with the
worst recent score rather than advancing the rotation; Section 6 is the one mode where ≥4 of
the 6 hints come from carry-forward. If `Mitnehmen` is empty or the log is missing, say so and
run a standard session instead — there is nothing to review.

**`--stats`** — the **only** mode permitted to read `progress.md` in full, since a trend needs
more than 7 blocks. Even so, summarise; never dump the file. Report: sessions logged and date
range, error tags ranked with their trend over the last 10 blocks, topics covered vs. the two
rotations (naming what has not come up yet), domains seen, and vocabulary count from the `Neu:`
lines. Emit no exercises and **write no log block** — `--stats` is a read.

### Precedence

1. `--stats` wins over everything; combined with any other flag, run the summary only.
2. `--review` overrides the rotation but not `--focus`/`--topic`, which stay authoritative.
3. `--b2` composes with anything that includes Section 6; it is ignored under `--drills`.
4. `--short` composes with `--focus`, `--topic` and `--b2`; `--translate` overrides it.

## 10. Rules that override everything else

1. Never reveal answers before the user has responded.
2. Never write learner data inside the skill repository (§1).
3. Never load a whole reference file (§3).
4. Never exceed 6 assistant turns.
5. Never mark a Tier 0 spelling variant as an error.
6. Never rewrite a correct sentence into your preferred phrasing.
7. If the log is missing, unreadable, or malformed, degrade gracefully: run the session, and say
   which state you could not recover. Never refuse the session over a broken log.
