# SPEC — `german-daily` Claude Code Skill

**Status:** approved scope, not yet implemented
**Revision:** 4 (2026-08-22) — Section 6 decoupled from the day's topics, sampling randomly
across A2–B1.5; carry-forward quotas lowered throughout.
*(Rev. 3: writing block dropped to B1; Bonussatz and `--b2`.)*
*(Rev. 2: public/private split, example-density rules, translation-based writing, lenient spelling.)*
**Repo:** this directory, to be published as a **public** GitHub repo

---

## 1. Goal

A Claude Code skill that delivers **one balanced German practice session per run** — roughly
20–25 minutes. Core level **B2**, with built-in **A2–B1 spiral revision** so earlier material
does not rot. Every run covers all written modalities in comparable weight: vocabulary,
grammar, reading, revision, collocations, and productive writing.

**Reception at B2, production at B1.** Sections 1–5 push at B2; the writing block (§6) is
deliberately one level lower, so the user finishes six correct sentences rather than
half-finishing six ambitious ones. It moves up when B1 sentences stop generating errors.

Explicitly **not** a course, not a chatbot tutor, not a gamified app. It is a daily
Arbeitsblatt generator with a correction pass and a memory of what came before.

Two hard constraints drive the design:
- **The skill is public; the learner's data is not.** They live in separate directories and
  the repo can never accidentally carry personal progress (§8).
- **Explanations must teach, not merely correct.** Every rule and every key word is shown
  across several sentences that differ in meaning, case, or form (§7).

---

## 2. Build vs. fork — decision

**Decision: build from scratch. Borrow ideas, not code.**

| Repo | License | What it is | Why not fork |
|---|---|---|---|
| [m98/fluent](https://github.com/m98/fluent) | MIT | 12 skills, Python hooks, 6 JSON state DBs, SM-2, streaks, marketplace plugin | Closest candidate, but splits modalities into *separate commands* (`/fluent-vocab`, `/fluent-writing`, …) — the opposite of one balanced run. Language-agnostic, so no German grammar spine. Forking means deleting ~70% and still writing the German content ourselves. |
| [gislio/claude-language-tutor](https://github.com/gislio/claude-language-tutor) | GPL-3.0 | 5 `.skill` files, A1–C2, 5–60 min lessons | Lesson-shaped, not drill-shaped. GPL-3.0 is viral — a problem for a public repo we want permissively licensed. 3 commits, unmaintained. |
| [hamsamilton/lang-tutor](https://github.com/hamsamilton/lang-tutor) | — | Corrects your German while you code | Different product. |
| [zaoshuidy/AI-learning-skill](https://github.com/zaoshuidy/AI-learning-skill), [hluaguo/learn-faster-kit](https://github.com/hluaguo/learn-faster-kit) | — | Generic learning-science scaffolds | No language content. |

**Borrowed from fluent (MIT):** persistent learner state driving content selection;
error-pattern tracking across sessions. **Dropped:** SM-2 JSON databases, Python hooks,
gamification, per-modality commands.

---

## 3. Confirmed requirements

| Decision | Choice |
|---|---|
| Session flow | **Hybrid** — drills batched and corrected in one pass, translation block interactive (§6) |
| Meta language | **German-first, English fallback** — tasks in German, rule explanations and error notes in English |
| State | **Lightweight append-only markdown log**, no JSON, no SRS algorithm |
| Session size | **~20–25 min, 6 sections, ~24 drill items + 6 translation sentences** |
| Exam target | **General B2 competence** — no Prüfung rubric constraints |
| Topics | Alltag & Gesellschaft · Technik & IT · Beruf & Bewerbung · Wissenschaft & Umwelt |
| Writing practice | **EN→DE sentence translation with mandatory hint words at B1 level** (§6) — no free essays in v1 |
| Explanations | **Multi-example rule** — every key word/rule gets 2–4 contrasting examples (§7) |
| Spelling | **Lenient tiering** for keyboards without German layout (§9) |
| Install | Public skill repo + **separate private data directory** (§8) |
| Out of scope | Listening, speaking, audio, TTS — token cost, per user instruction |

---

## 4. Session structure — the six sections

Fixed spine. Every run has all six, in this order. Item counts are targets, ±1 acceptable.

| # | Section | Level | Items | Content |
|---|---|---|---|---|
| 1 | **Wortschatz** | B2 | 6 | Target words. Rotate format: gap-fill with Wortbank / definition matching / Wortfamilie derivation / synonym-nuance choice. **Exactly 1 of 6 carried forward** from the last 3 sessions (2 only if the last session scored ≤3/6). The other five are new. |
| 2 | **Grammatik** | B2 | 6 | **One** focused topic per run, drilled properly — not six unrelated rules. |
| 3 | **Lesen** | B2 | 4 | One authentic-style text, **180–250 words**, from a rotating topic domain. 2 comprehension + 2 inference/vocab-in-context items. |
| 4 | **Wiederholung** | A2–B1 | 5 | Spiral revision of one earlier topic, rotating through a fixed list. |
| 5 | **Rektion & feste Wendungen** | B1–B2 | 3 | Verb/noun/adjective + preposition, and fixed expressions. **≥1 item must be high-frequency B1 Rektion** (warten auf, sich freuen über, denken an). **At most 1 of 3 carried forward**, and only if that Rektion item was previously wrong. |
| 6 | **Schreibtraining: Übersetzung** | **A2–B1.5** | 6 | EN→DE with hint words, deliberately below the rest of the session and **independent of today's topics** — content drawn freely across the whole A2–B1.5 range. Delivered *after* the drill correction. Full design in §6. |

**B2 grammar rotation (§2)** — no topic repeats within 14 days:
Konjunktiv II (irreal, höflich) · Passiv & Passiv-Ersatzformen · Nominalisierung ↔ Verbalisierung ·
Partizipialattribute · zweiteilige Konnektoren · indirekte Rede (Konjunktiv I) · Verben mit festen
Präpositionen + Präpositionalpronomen (darauf, worüber) · Relativsätze (was/wo-/Genitiv) ·
n-Deklination · subjektive Modalverben (er soll krank sein) · Futur II · Nebensatzkonnektoren
(indem, sodass, ohne dass, anstatt zu) · erweiterte Infinitivkonstruktionen · Genitivpräpositionen.

**A2–B1 revision rotation (§4)** — cycles independently of §2. Each topic has a stable `id`
defined in `references/grammar-a2b1.md`; that id, not the German name, is the log key:
Wechselpräpositionen · Perfekt vs. Präteritum · Adjektivdeklination (alle drei) ·
Dativ-/Akkusativverben · trennbare/untrennbare Verben · Komparativ & Superlativ ·
dass/weil/wenn/als · Reflexivverben · Imperativ · Possessiv- und Personalpronomen ·
Wortstellung (TeKaMoLo) · Konjunktiv II der Höflichkeit.

**Topic rotation (§3, §6):** cycle the four domains so none appears twice in any three
consecutive runs. Sections 3 and 6 share the same domain within a run.

---

## 5. Turn-by-turn flow

```
Turn 1  Claude  → read log, then emit Sections 1–5 as one worksheet
                  (no answers, no hints; header names today's grammar + revision focus
                   and repeats the ae/oe/ue typing note)
Turn 2  User    → all answers in one message, free-form numbering
Turn 3  Claude  → full correction of 1–5, per-section score, one-line Diagnose,
                  then Section 6: the six English sentences with hints
Turn 4  User    → their six German translations
Turn 5  Claude  → per-sentence correction + Musterübersetzung + "Bausteine" recap,
                  session summary, and append the log entry
```

Rules:
- Turn 1 never leaks answers, not even in a collapsed block.
- Partial answers: correct what is there, mark the rest `nicht bearbeitet`, never re-print the
  worksheet.
- `skip` / `später` at Turn 4 closes the session at Turn 3 and logs it as drills-only.
- Total budget target: **≤ 6 assistant turns per run.**

---

## 6. Section 6 — translation as writing practice (A2–B1.5)

Replaces free essay writing. Six English sentences, all on **today's reading domain**, each
one **directly reusable in an essay**.

**Level: A2–B1.5, deliberately.** The rest of the session receives B2; production happens
lower so the user can actually finish six correct sentences instead of half-finishing six
ambitious ones. Concretely: one idea per sentence, at most one subordinate clause, common
vocabulary, the standard B1 connector inventory. The *precision* demanded stays high — gender,
case, verb position and Rektion are all still marked — but nothing needs Konjunktiv I,
Partizipialattribute, or Nominalisierung to come out right.

**"B1.5" means:** B1 core, plus the structurally simple lower half of B2 — Konjunktiv II der
Höflichkeit, Passiv Präsens/Präteritum, Relativsätze im Nominativ/Akkusativ, `obwohl`/`damit`/
`sodass`, attributiver Genitiv, `um … zu`. Excluded from this section at any time: Konjunktiv I,
Partizipialattribute, Nominalisierung, Passiv-Ersatzformen, Futur II, subjektive Modalverben.

**Independent of the rest of the run.** Section 6 does *not* have to exercise today's B2
grammar, today's A2–B1 revision topic, or recent vocabulary. Structures and words are drawn
**freely and randomly across the whole A2–B1.5 range**, so this block behaves as broad
maintenance of everything already learned rather than as reinforcement of today's lesson.
Incidental overlap with the day's topics is fine and never something to engineer away.

Coverage over time is handled by sampling, not by alignment: no structure may be the *primary*
target of two consecutive runs, and the generator prefers structures not seen in the last 7 log
blocks — but this is a preference, not a quota, and genuine randomness within the range is the
goal. Only the topic *domain* is shared with Section 3, so the sentences hang together as
essay material.

### 6.1 Rhetorical spine

The six sentences are not random. Each fills one slot of a simple argumentative paragraph, so
the set doubles as a stock of essay building blocks. Scaffolding is B1-standard:

| # | Function | B1 German scaffolding being trained |
|---|---|---|
| 1 | **These** — state the position | Ich bin der Meinung, dass … / Viele Menschen glauben, dass … |
| 2 | **Begründung** — justify it | Der Grund dafür ist, dass … / Das liegt daran, dass … / …, denn … |
| 3 | **Beispiel** — concretise | Ein gutes Beispiel dafür ist … / Zum Beispiel … |
| 4 | **Einräumung** — concede the counter-view | Zwar …, aber … / Natürlich …, trotzdem … / Auf der einen Seite …, auf der anderen Seite … |
| 5 | **Folge** — draw the consequence | Deshalb … / Deswegen … / Das bedeutet, dass … |
| 6 | **Fazit** — conclude | Insgesamt … / Alles in allem … / Zusammenfassend kann man sagen, dass … |

Two structures recur here and are worth drilling every single day, because they are where B1
learners lose the sentence: **verb-final in the `dass`/`weil` clause**, and **inversion after a
fronted adverbial** (`Deshalb *ist* das Problem …`). Both appear in the scaffolding above.

The scaffolding is *not* printed in the task. It is what the user should end up producing, and
it is revealed in the Musterübersetzung.

### 6.2 Hint-word rules

The hint is the crux of the exercise: it names the lexeme but **withholds the construction**,
forcing recall.

- Give **1–2 hints per sentence**, in bare citation form.
- **Verbs:** bare infinitive only. `(Hinweis: erinnern)` — never `sich erinnern an + Akk`.
- **Nouns:** bare stem, **no article, no plural marker** — so gender and plural must be recalled.
  `(Hinweis: Auswirkung)` — never `die Auswirkung, -en`.
- **Adjectives:** uninflected base form. `(Hinweis: nachvollziehbar)`
- Never hint at: case, preposition, reflexivity, separability, word order, or tense.
- Hint words are drawn **freely from the whole A2–B1.5 range** — high-frequency words the user
  plausibly met at some point, not necessarily recently and not necessarily from this session.
  At most **one** of the six may be a B2 word.
- **Carry-forward is optional here: 0–2 hints may come from recent `Mitnehmen`, and zero is a
  perfectly good set.** Spaced review is Section 1's job; this block is broad maintenance.

Difficulty is enforced by *structure*, not by topic alignment:

- **≥4 of the 6 sentences must fail a literal, word-order-preserving rendering** of the English.
  That is the real bar — a sentence you can translate word for word teaches nothing.
- The targeted structures are **sampled randomly from the A2–B1.5 inventory** (§6 intro), and
  the six sentences must hit **≥3 distinct structures** — not four sentences of the same
  Wechselpräposition drill.
- Today's B2 grammar topic and today's revision topic carry **no special status**: they may be
  sampled like anything else, and a B2 structure appears only where a B1 paraphrase would also
  be accepted.

Worked example of the intended difficulty (sampled structure: Wechselpräpositionen):

> **2. (Begründung)** The reason is that many people put their phone on the table during dinner.
> *(Hinweis: Grund, legen)*
>
> Requires: `Der Grund ist, dass …` with verb-final; `der Grund` (masc.); `legen` not `liegen`;
> `auf den Tisch` — Akkusativ, because it is a movement. None of that was given. But every piece
> of it is B1, and the sentence is one clause plus one `dass`-clause.

Counter-example — **too hard for this section**, belongs in the drills instead:
> *It can hardly be denied that the effects of this decision were underestimated.*
> (needs `es lässt sich kaum bestreiten`, Passiv Präteritum, and a B2 abstract noun)

### 6.3 English source-text rules

- Natural, essay-register English, but **simple**: one idea per sentence, at most one
  subordinate clause, no participial or infinitive stacking in the English either.
- Length **8–18 words**.
- Where genuine ambiguity exists, the hint word resolves it (that is what hints are for).
- No proper nouns that need cultural knowledge; no idioms without a clean German equivalent.
- The six sentences share a topic but need **not** form a coherent paragraph.
- Difficulty ramp within the set: sentences 1–2 short and safe, 3–5 the real work, 6 short again
  so the session ends on a completed sentence rather than a struggle.

### 6.4 Correction of Section 6

Per sentence, in this order:

1. **Deine Version** — quoted verbatim.
2. **Korrektur** — minimal edit of *their* sentence, only what is actually wrong.
3. **Musterübersetzung** — the idiomatic **B1** version with the rhetorical scaffolding. It must
   be a sentence the user could plausibly have written today, not a display of range.
4. **Auch möglich** — if their rendering was valid but different, say so explicitly and do
   **not** mark it as an error. Alternative-but-correct is never scored down. If they reached
   *above* B1 and got it right, note it in one line and move on — never rewrite a correct
   sentence downward to match the model.
5. Tagged rule note in English, ≤2 lines (§7).

Then one **Bausteine** block closing the session: every collocation that appeared, each with
2–3 contrasting example sentences per §7. These are the lines worth memorising.

Optionally, one **Bonussatz** may follow the six: a single B2 upgrade of one sentence the user
already got right, shown as `B1: … → B2: …`, with the difference named in one line. It is
demonstration, not a task — never corrected, never scored.

### 6.5 Deferred

Free essay writing (`--essay`) is documented in §10 as a v2 option, not built in v1.
Raising Section 6 to B2 is likewise a later decision, taken when six B1 sentences stop
producing errors — the `--b2` flag in §10 exists for trying that early.

---

## 7. Explanations — the multi-example rule

**Every** rule note and every new key word is illustrated with **2–4 example sentences that
differ from each other in a stated way** — never two examples showing the same thing. Each
example carries a short English gloss. Vary along these axes:

| Item type | Axes the examples must span |
|---|---|
| **Verb** | different meanings; different valency (Akk vs. Dat vs. Präp-Objekt); reflexive vs. non-reflexive; separable vs. inseparable; a non-present tense/mood where the form is irregular |
| **Noun** | Singular vs. Plural (showing the actual plural form); at least two different cases, one of them Dativ or Genitiv; one fixed collocation |
| **Adjective** | attributive vs. predicative; a strong and a weak ending; comparative/superlative if irregular |
| **Preposition** | each case it can govern; literal vs. figurative use |
| **Grammar rule** | main clause vs. subordinate clause; a form where the rule visibly changes something; one common wrong version marked ✗ |

Illustrative shape (the depth expected, not a template to copy verbatim):

```
erinnern — three constructions, three meanings:
  • Ich erinnere mich gut an meinen ersten Arbeitstag.   [refl. + an + Akk] I remember …
  • Der Kollege erinnerte mich an den Termin.            [+ Akk + an + Akk] He reminded me …
  • Das Gebäude erinnert an einen Bahnhof.               [+ an + Akk, figurative] It's reminiscent of …
  ✗ Ich erinnere den Termin. — erinnern is never bare-transitive in this sense.

die Auswirkung, -en — f., almost always plural in argument:
  • Die Auswirkungen sind erheblich.                     [Nom. Pl.] The effects are considerable.
  • Man hat die Auswirkung auf das Klima unterschätzt.   [Akk. Sg. + auf + Akk] the effect on …
  • Von den Auswirkungen war kaum die Rede.              [Dat. Pl. after von] little was said of …
```

Budget guard: this rule applies to **key** items — the day's target vocabulary, the day's
grammar topic, and any word the user actually got wrong. Incidental words get a one-line gloss.

---

## 8. Folder structure — public skill vs. private data

**Hard rule: no learner data ever lives inside the repo.** The skill resolves its data
directory at runtime and writes only there.

### 8.1 Public repo (this folder → GitHub)

```
cc_german/
├── README.md                      ← install + reproduce steps (§8.4)
├── LICENSE                        ← MIT
├── SPEC.md                        ← this file
├── .gitignore                     ← belt-and-braces: progress.md, worksheets/, data/, *.local.md
├── skills/
│   └── german-daily/
│       ├── SKILL.md               ← session protocol, flow, correction rules
│       └── references/
│           ├── grammar-b2.md      ← 14 topics: rule summary + multi-example set (§7) + 2 drill patterns
│           ├── grammar-a2b1.md    ← 12 revision topics, same shape
│           ├── vocab-pools.md     ← B2 items per topic domain, glossed, with one collocation each
│           ├── translation-bank.md← B1 rhetorical scaffolding per function (§6.1) + B2 upgrades
│           └── correction-style.md← §7 multi-example rule + §9 spelling tiers, as skill-readable rules
└── examples/
    └── sample-session.md          ← one full anonymised run, for readers of the repo
```

### 8.2 Private data directory (never in the repo)

Resolution order, first hit wins:

1. `$GERMAN_DAILY_HOME` environment variable
2. `~/.german-daily/` — on Windows `%USERPROFILE%\.german-daily\`

```
~/.german-daily/
├── progress.md                    ← append-only session log (§9.3)
├── profile.md                     ← optional, hand-edited: goals, interests, weak spots
└── worksheets/
    └── YYYY-MM-DD.md              ← archived worksheet + corrections
```

If the directory does not exist, the skill creates it on first run and says where it put it.
The skill **must refuse** to write progress data anywhere inside the repo, even if invoked
from the repo root.

### 8.3 Installation

The skill is usable three ways; README documents all three:

| Mode | How | Data dir |
|---|---|---|
| **User skill** (recommended) | copy or symlink `skills/german-daily` → `~/.claude/skills/german-daily` | `~/.german-daily/` |
| **Project skill** | clone the repo, then create `.claude/skills` → `skills/` locally (the link is gitignored, so it is never in the clone) | still `~/.german-daily/` |
| **Read-only trial** | `/german-daily` after pointing Claude at the cloned folder | `~/.german-daily/` |

Windows symlink command for the README:
`New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\german-daily" -Target "<repo>\skills\german-daily"`
(with a plain-copy fallback for machines without Developer Mode).

### 8.4 README contents — steps to reproduce

Required sections, in order:

1. **What it is** — one paragraph, plus a screenshot-style excerpt of a real session.
2. **Requirements** — Claude Code; no Python, no other dependencies.
3. **Install** — the three modes above, with copy-pasteable PowerShell **and** bash commands.
4. **First run** — `/german-daily`; what the calibration session does; where the data dir was created.
5. **Daily use** — the turn flow (§5) in six lines; the `ae/oe/ue` typing note.
6. **Arguments** — the table from §10.
7. **Your data** — exactly which files exist, that they live outside the repo, that nothing is
   uploaded anywhere, and how to relocate them with `GERMAN_DAILY_HOME`.
8. **Customising** — how to edit the rotations in `references/`, add topic domains, change level.
9. **Contributing / License** — MIT.

---

## 9. Correction conventions

### 9.1 Error format

Three lines per error, terse, no praise padding:

```
✗ Ich habe an den Termin gedacht.        (intended: "I remembered the appointment")
✓ Ich habe mich an den Termin erinnert.
  [LEX/PRP] denken an + Akk = think about; sich erinnern an + Akk = remember.
            Same preposition, different verb — see the erinnern examples above.
```

- The item, the correction and the model answer are in **German**; the rule note is in **English**, ≤2 lines.
- Key items additionally get the multi-example treatment of §7.
- Every error carries a **tag**:
  `KAS` case · `GEN` gender/plural form · `WOR` word order · `VRB` verb form/tense/mood · `PRP` preposition ·
  `ADJ` adjective ending · `LEX` word choice · `ORT` spelling/capitalisation · `STL` register/style.
- A compound tag (`[ORT/GEN]`) is **one** error and is counted once, under its first tag; the
  `Fehler:` totals must sum to the errors actually marked.
- Per-section score `x/y`, then a **one-line Diagnose** naming the single most frequent tag.

### 9.2 Lenient spelling policy

The user often types on a keyboard with no German layout. Three tiers:

**Tier 0 — accepted silently, never an error, never logged:**
- `ae oe ue` for `ä ö ü`, and `ss` for `ß`, in either direction (`Muetter`, `strasse`, `gross`)
- missing/straight quotation marks, missing final punctuation, odd spacing
- ASCII-only apostrophes

**Tier 1 — corrected inline, mentioned at most once per session, not counted in the score:**
- obvious adjacent-key typos that leave the word unambiguous (`Termim` → `Termin`)
- lowercase nouns (`der termin`) — flagged once as a reminder; counted only if it happens in
  more than half of that session's nouns, in which case it becomes one `ORT` entry, not many

**Tier 2 — counted as `ORT` or the relevant grammatical tag:**
- a missing umlaut that changes the grammatical form or the word: `Mutter` where `Mütter`
  (Pl.) is required, `schon` vs. `schön`, `grosser` vs. `größer` when the comparative is meant.
  *Note the asymmetry:* `Muetter` is Tier 0 (correct form, ASCII typing); `Mutter` for the
  plural is Tier 2 (wrong form).
- wrong stem, wrong ending, wrong word — these are morphology errors wearing a spelling costume
- ß/ss where the rule is genuinely at stake and the user did use umlauts elsewhere
  (e.g. `dass` vs. `das`) — this is `LEX`/`WOR`, not a keyboard issue

Every worksheet header carries one line: *„Umlaute dürfen als ae/oe/ue, ß als ss getippt werden."*

### 9.3 The log

**One file, append-only:** `<data-dir>/progress.md`. No JSON, no SRS algorithm.

```markdown
## 2026-08-22
- Grammatik: konj2-irreal — 5/6
- Wiederholung: wechselpraep — 4/5
- Lesen: Technik & IT — 4/4 | Wortschatz: 5/6 | Rektion: 2/3 | Übersetzung: 4/6
- Neu: die Auswirkung (impact), abwägen (weigh up), der Vorbehalt (reservation),
       nachvollziehbar (comprehensible), sich durchsetzen (prevail), zumal (especially since)
- Fehler: KAS×3, PRP×2, WOR×1
- Mitnehmen: abwägen, der Vorbehalt, sich erinnern an + Akk, Wechselpräp. mit stellen/stehen
```

Read policy (keeps per-run cost flat as the log grows):
- At Turn 1 read **only the last 7 blocks** (tail, not the whole file).
- Use them to: advance all three rotations **positionally** — the B2 topic, the A2–B1 revision
  topic and the domain each move one step from the most recent entry, wrapping. Positional
  rotation is what makes „no B2 repeat within 14 days“ and „no domain twice in three runs“ hold
  by construction; „first one not seen recently“ does not — it starves the tail of each list.
- Use them further to:
  pull **one** `Mitnehmen` item into Section 1 (a second only after a ≤3/6 vocabulary score),
  and at most one into Section 5 if that Rektion item was previously wrong; bias Section 5
  toward the two most frequent error tags; note which structures Section 6 has recently
  targeted, as a **preference** for sampling elsewhere in the A2–B1.5 range (§6).
- Section 6 needs no carry-forward input. If the log is unavailable or unreadable, Section 6
  is still fully generatable.
- No log file → create the data dir and run a **calibration session**: same six sections spread
  across three difficulty levels, so the first entry is informative.
- Worksheet archiving to `<data-dir>/worksheets/YYYY-MM-DD.md` is **on** by default and never
  read back automatically.

---

## 10. Invocation & arguments

| Invocation | Behaviour |
|---|---|
| `/german-daily` | Standard run |
| `/german-daily --focus <topic>` | Override today's B2 grammar topic |
| `/german-daily --topic <domain>` | Override today's content domain |
| `/german-daily --short` | Halve sections 1, 2, 4; drop section 5; keep reading + 4 translations |
| `/german-daily --drills` | Sections 1–5 only |
| `/german-daily --translate` | Section 6 only — 6 sentences + correction |
| `/german-daily --b2` | Raise Section 6 to B2 for this run (longer sources, B2 scaffolding, today's B2 grammar required) |
| `/german-daily --review` | Whole run built from `Mitnehmen` items and top error tags |
| `/german-daily --stats` | Summarise the log: error-tag trend, topics covered, vocab count. No exercises. |
| `/german-daily --essay` | **v2, not in scope** — free 150–200 word essay + rubric-free correction |

---

## 11. Non-goals

- No listening, speaking, audio, TTS, pronunciation. (Token cost, per user instruction.)
- No free essay writing in v1 (§6.5).
- No Python, no hooks, no `settings.json` changes, no background processes.
- No SM-2 / JSON databases / streaks / XP / achievements.
- No A1 content; no C1 content except incidental stretch vocabulary.
- No exam-format constraints (Goethe / telc / TestDaF).
- No external API calls or web fetches during a session — content is generated, not scraped.
- **No learner data in the repo, ever.**

---

## 12. Acceptance criteria

A run is correct when:

1. All six sections present, in the order of §4, ~24 drill items ±3 plus 6 translations.
2. Section 2 drills exactly one B2 topic, unused in the last 7 log blocks.
3. Section 4 is genuinely A2–B1, next in rotation, not a repeat of Section 2.
4. Exactly 1 vocabulary item in Section 1 is carry-forward (2 only after a ≤3/6 session); the
   rest are new.
5. Reading text is 180–250 words, in a domain unused in the previous two runs; Section 6 shares
   that domain.
6. Section 6 satisfies §6.2 in full: six rhetorical functions, bare-form hints only, ≥4
   sentences that fail a literal word-order rendering, ≥3 distinct structures across the set,
   structures sampled from the A2–B1.5 range rather than copied from today's topics.
7. Section 6 is genuinely A2–B1.5: sources 8–18 words, ≤1 subordinate clause each, at most one
   B2 hint word, no excluded structure (§6 intro) in any Musterübersetzung.
8. No hint reveals a preposition, case, reflexive pronoun, or article.
9. Every key word and the day's grammar rule are explained with ≥2 contrasting examples per §7,
   and the contrast axis is evident.
10. No answers appear before the user has responded.
11. Tier 0 spelling variants are not marked at all; a Tier 2 umlaut/form error is marked with a
    grammatical tag, not dismissed as a typo.
12. Valid alternative translations are marked "auch möglich", never scored as errors.
13. The run completes in ≤6 assistant turns.
14. `progress.md` gains exactly one well-formed block **in the data directory**, and nothing is
    written inside the repo.

---

## 13. Implementation plan

1. `.gitignore`, `LICENSE` (MIT), repo skeleton per §8.1.
2. `references/grammar-b2.md` — 14 topics; each: rule summary, multi-example set per §7,
   two drill patterns, two translation-sentence patterns.
3. `references/grammar-a2b1.md` — 12 revision topics, same shape, shorter.
4. `references/vocab-pools.md` — ~60 B2 items per domain: gloss, gender+plural, one collocation,
   one example sentence.
5. `references/translation-bank.md` — 6–10 **B1** scaffolding phrases per rhetorical function
   (§6.1), each with the verb position marked; plus a B2 upgrade line per function for the
   optional Bonussatz and the `--b2` flag.
6. `references/correction-style.md` — §7 and §9.2 rendered as directives the skill can follow.
7. `SKILL.md` — data-dir resolution, flow, section spec, §6 generator rules, correction format,
   log read/write.
8. `README.md` per §8.4; `examples/sample-session.md` from a real dry run.
9. Dry-run three consecutive sessions: verify rotation, carry-forward, hint discipline, log format.
10. Verify `--short`, `--translate`, `--review`, `--stats`, and the no-log first-run path.
11. Verify the repo is clean: `git status` shows no progress/worksheet files after a session.

---

## 14. Defaults chosen without asking (change if wrong)

- Data directory is `~/.german-daily/`, overridable via `GERMAN_DAILY_HOME`.
- License MIT (permissive, matches the fluent code we drew ideas from).
- Section 6 is fixed at six sentences mapped to six rhetorical functions — this is what makes
  them essay-ready rather than random.
- Section 6 samples **randomly across A2–B1.5** and is deliberately decoupled from the day's
  topics. It is broad maintenance of everything already learned, not reinforcement of today's
  lesson; difficulty is held up by the "must fail a literal rendering" rule instead.
- Carry-forward quotas are deliberately low — 1 item in Section 1, at most 1 in Section 5, none
  required in Section 6 — so most of each session is new ground rather than review.
- A single optional **Bonussatz** (B1 → B2 upgrade of a sentence the user already got right)
  keeps B2 structures visible without making them the task.
- Promotion criterion left informal for now: raise Section 6 to B2 when `--stats` shows the
  translation score at 6/6 for roughly a week. `--b2` exists to try it early without committing.
- Section 5 (Rektion) is new in this revision; it exists to prime Section 6 and can be folded
  back into Section 1 if the session feels long.
- Free essay writing deferred to v2 rather than dropped permanently.
- Worksheet archiving on by default.
- Reading texts are model-generated in authentic register, not quoted from real publications.
