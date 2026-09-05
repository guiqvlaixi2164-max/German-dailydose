# BUILD PLAN — `german-daily`

Companion to [SPEC.md](./SPEC.md). The spec says *what*; this says *in what order, and how you
know each part is done*. Section references like §6.2 point into SPEC.md.

Nine stages. Each is one sitting's work, each ends with something checkable, and each leaves
the repo in a state you could stop at without leaving debris.

---

## Dependency map

```
S0 skeleton ──┬─→ S1 correction-style ──┬─→ S5 SKILL.md core (drills + log)
              │                          │
              ├─→ S2a grammar-a2b1 ──────┤
              │        │                 │
              ├─→ S2b grammar-b2 ────────┤
              │                          │
              ├─→ S3 vocab-pools ────────┤
              │                          │
              └─→ S4 translation-bank ───┴─→ S6 SKILL.md §6 generator
                                                     │
                                              S7 modes & flags
                                                     │
                                              S8 dry runs
                                                     │
                                              S9 README + publish
```

**Shortest path to a usable skill:** S0 → S1 → S2a → S4 → S5 → S6. Vocabulary can come from the
model's own knowledge until S3 lands; the pools only make word choice *repeatable*. Stop after
S6 and you have a working daily session, just without flags and without a README.

Note on S4: since Section 6 samples structures freely across A2–B1.5 rather than following the
day's revision topic (§6), the **structure pool lives in `translation-bank.md`**, and S6 depends
on S4 for it — not on S2a. S2a still comes first because its seed frames feed that pool.

**Content-heavy stages** (splittable across days, no logic risk): S2a, S2b, S3, S4.
**Logic-heavy stages** (do in one sitting, they are where the design can go wrong): S5, S6, S7.

---

## Stage 0 — Repo skeleton and guardrails

**Goal:** the public/private split is physically enforced before a single line of learner data
can exist.

**Deliverables**

- `git init`; first commit.
- `LICENSE` — MIT, current year, owner name.
- `.gitignore`:
  ```
  progress.md
  worksheets/
  data/
  *.local.md
  .german-daily/
  ```
- Directory skeleton per §8.1: `skills/german-daily/references/`, `examples/`.
- `README.md` stub — title, one-line description, "under construction", nothing else. Real
  README is S9.
- Placeholder `skills/german-daily/SKILL.md` with valid frontmatter only, so the skill is
  discoverable while empty.

**Decide and record here (in SKILL.md as a comment):** the data-dir resolution order —
`$GERMAN_DAILY_HOME`, else `~/.german-daily/`.

**Done when**

- [x] `git status` clean after creating a dummy `progress.md` at the repo root (it must be ignored)
      — verified with `git check-ignore -v` for `progress.md`, `profile.md`, `worksheets/`,
      `data/` and `.claude/`
- [x] `ls skills/german-daily` shows `SKILL.md` and `references/`
- [x] Claude Code lists `german-daily` among available skills — confirmed. `.claude/skills` is a
      **junction** to `skills/` (`New-Item -ItemType Junction`, no admin rights needed), and the
      skill appeared in the listing at the next session start

---

## Stage 1 — `references/correction-style.md`

**Goal:** the one file every later stage quotes. Written first because if the correction voice
is vague, every drill and every reference inherits the vagueness.

**Contents**

1. **Error tag taxonomy** — the nine tags from §9.1, each with one canonical wrong/right pair.
2. **Multi-example rule** (§7) rendered as directives, not prose: the axis table plus two
   fully worked specimens (one verb, one noun) that later files copy the *shape* of.
3. **Spelling tiers** (§9.2) as a decision procedure the model can run per token:
   ```
   Is the deviation only ae/oe/ue/ss or punctuation?        → Tier 0, say nothing
   Is the word still unambiguous and the form correct?      → Tier 1, fix inline, count once
   Does the deviation change form, stem, or word identity?  → Tier 2, tag it grammatically
   ```
   Include the asymmetry case explicitly: `Muetter` ✓ Tier 0 vs. `Mutter` for the plural ✗ Tier 2.
4. **Tone rules** — no praise padding, English rule notes ≤2 lines, German for everything the
   user should absorb, "auch möglich" for valid alternatives.
5. **Score and Diagnose format** — `x/y` per section, one-line diagnosis naming the top tag.

**Done when**

- [x] Every one of the nine tags has a worked example — one ✗→✓ pair each in the tag table
- [x] The spelling procedure decides all six test cases, in an explicit table: `Muetter`,
      `Mutter`(pl.), `strasse`, `Termim`, `der termin`, `schon`/`schön` — plus `grosser`/`größer`
- [x] File is 119 lines — under the ~120 budget

**Decided during the stage:** `GEN` now covers wrong **gender or plural form** of a noun.
A missing-Umlaut plural (`Mutter` for `Mütter`) is a morphology error and needed a home in the
nine-tag set; SPEC §9.1 updated to match.

---

## Stage 2a — `references/grammar-a2b1.md` (12 revision topics)

**Goal:** the revision spine for Section 4. Comes before the B2 file because its seed frames
are harvested into S4's A2–B1.5 structure pool, which S6 samples from.

**Entry template** — every topic gets exactly this, ~25 lines:

```markdown
### Wechselpräpositionen                                    [id: wechselpraep]

**Rule (EN):** Nine prepositions take Akkusativ for movement toward a goal (wohin?)
and Dativ for static location (wo?).

**Examples** — contrast axis: Akk vs. Dat, and the legen/liegen verb pair
- Ich lege das Buch **auf den Tisch**.        [Akk — movement] I put the book on the table.
- Das Buch liegt **auf dem Tisch**.           [Dat — location] The book is on the table.
- Wir fahren **in die Stadt**.                [Akk — goal] We drive into town.
- Wir wohnen **in der Stadt**.                [Dat — location] We live in town.
- ✗ Ich lege das Buch auf dem Tisch. — Dativ with a movement verb.

**Drill patterns** (2, for Section 4)
1. Gap-fill: article omitted, verb given, learner supplies case.
2. Pair discrimination: same noun, two sentences, stellen/stehen or legen/liegen.

**Translation seeds** (2 — English frames that *force* this structure; these are harvested
into the §6 sampling pool in S4, not tied to the day this topic comes up in rotation)
- "… puts/hangs X on/in Y" → requires Akk
- "X has been standing/lying in Y for years" → requires Dat + Perfekt or seit

**Typical errors:** KAS, VRB (legen/liegen confusion)
```

**Topics:** the twelve from §4's A2–B1 rotation.

**Done when**

- [x] 12 entries, all with the full template, all with stable `id:` slugs
- [x] Every entry has ≥4 examples (6–7 each) spanning a *named* contrast axis and ≥1 ✗ line
- [x] Every entry has 2 translation seeds that genuinely fail under literal word order
- [x] Ids match the rotation list in SPEC §4 exactly, in the same order — verified by diffing
      the file's index table against the twelve `[id: …]` markers

**Decided during the stage:** the `id`, not the German topic name, is the log key. SPEC §4 now
points at the reference file as the source of ids, and the §9.3 log sample uses them.

---

## Stage 2b — `references/grammar-b2.md` (14 topics)

Same template as 2a, plus one extra field, since these drive Section 2 rather than §6:

```markdown
**Recognition trap:** the sentence pattern where a B2 learner *reads* it fine but
produces the wrong thing — this is what Section 2's harder items should target.
```

Translation seeds here are optional and marked `[--b2 only]`, since at B1 the writing block
does not require these topics (§6.2).

**Done when**

- [x] 14 entries matching the §4 rotation, ids stable — index table diffed against the entry
      markers, identical and in order
- [x] Each has a recognition trap distinct from its drill patterns — the trap names a *production*
      failure, the drills name an *exercise format*
- [x] Konjunktiv II (7), Passiv-Ersatzformen (8) and Nominalisierung (7) have 5+ examples each;
      every other entry has 6–7

---

## Stage 3 — `references/vocab-pools.md`

**Goal:** repeatable word choice, so Section 1 is not "whatever the model thinks of today".

**Structure:** four blocks (Alltag & Gesellschaft · Technik & IT · Beruf & Bewerbung ·
Wissenschaft & Umwelt), ~60 items each. Per item, one line plus one example:

```markdown
- **die Auswirkung**, -en · f. — effect, impact · *Auswirkungen auf + Akk haben*
  Die Entscheidung hat erhebliche Auswirkungen auf den Arbeitsmarkt.
```

Required per item: gender, plural, English gloss, one collocation with its case, one example
sentence. Mark B1-frequency items with `[B1]` — §6.2 needs to know which words are safe as
translation hints.

**Split for sanity:** one domain per sitting. The skill works with one domain present; it just
rotates through fewer.

**Done when**

- [x] 4 domains × 60 items (32 nouns / 16 verbs / 12 adjectives), every item with gender +
      plural + collocation + example — checked by script, no noun left unmarked
- [x] ≥20 items per domain tagged `[B1]`: 26 / 21 / 21 / 21
- [x] No item appears in two domains — 240 unique headwords
- [x] Spot-check found two real errors, both fixed: `der Vorgesetzte` was labelled n-Deklination
      when it is an adjectival noun (ein Vorgesetzt**er**), and `die Belastung der Umwelt` was a
      phrase duplicating `die Belastung` from another domain — replaced with `die Dürre`, -n

---

## Stage 4 — `references/translation-bank.md`

**Goal:** the scaffolding inventory behind §6.1, so the six rhetorical slots are filled from a
fixed stock rather than improvised.

**Per function** (These · Begründung · Beispiel · Einräumung · Folge · Fazit):

- 6–10 **B1** phrases, each annotated with what it does to the verb:
  ```
  Das liegt daran, dass …            → Verb ans Ende
  Deshalb …                          → Inversion: Verb an Position 2, dann Subjekt
  Zwar …, aber …                     → zwei Hauptsätze, beide V2
  ```
- 2–3 **B2 upgrades** of the same function, for the Bonussatz and `--b2` (§6.5).
- 1 typical failure per function (`✗ Deshalb ich denke, dass …`).

**Plus: the A2–B1.5 structure pool** — the sampling inventory Section 6 draws from, since it no
longer follows the day's revision topic. One flat list, ~20 entries:

```markdown
| id | structure | band | seeds | excluded? |
|----|-----------|------|-------|-----------|
| wechselpraep | Wechselpräpositionen Akk/Dat | B1 | 2 | |
| perf-praet   | Perfekt vs. Präteritum       | A2 | 2 | |
| relativ-nomakk | Relativsätze Nom/Akk       | B1.5 | 2 | |
| passiv-praes | Passiv Präsens/Präteritum    | B1.5 | 2 | |
| obwohl-damit | obwohl / damit / sodass      | B1.5 | 2 | |
| gen-attr     | attributiver Genitiv         | B1.5 | 1 | |
| um-zu        | um … zu                      | B1   | 2 | |
| …            |                              |      |   | |
```

- The twelve A2–B1 topics from S2a are harvested in with their seed frames.
- Add the **B1.5 extras** named in §6: Konjunktiv II der Höflichkeit, Passiv Präsens/Präteritum,
  Relativsätze Nom/Akk, obwohl/damit/sodass, attributiver Genitiv, um … zu.
- Record the **excluded** list too, as an explicit do-not-sample row set: Konjunktiv I,
  Partizipialattribute, Nominalisierung, Passiv-Ersatzformen, Futur II, subjektive Modalverben.

**Done when**

- [x] 6 functions covered, 6–7 B1 phrases each, every one verb-position-annotated
- [x] Every function has 3 B2 upgrades, and one typical failure with the correction
- [x] The two daily-drill structures from §6.1 — verb-final after `dass`/`weil`, inversion after
      a fronted adverbial — appear in **6/6** functions
- [x] Structure pool has **22** sampleable entries (5 A2, 11 B1, 6 B1.5), each with 2 seeds
- [x] The six excluded structures are listed explicitly in a table with reasons, and the pool
      shares no id with them
- [x] Ids match S2a's grammar ids where the structures overlap — all 12 A2–B1 ids are in the
      pool, and every id claimed „aus grammar-a2b1.md“ exists in that file

---

## Stage 5 — `SKILL.md` core: drills and log

**Goal:** a complete, runnable session minus the translation block. This is where the design
either holds or does not, so it is worth doing carefully and alone.

**Sections of SKILL.md to write now**

1. **Frontmatter** — name, description with trigger phrases (§8.1).
2. **Data directory resolution** — env var, then `~/.german-daily/`; create if absent; announce
   the path on creation; **hard refusal** to write anything under the repo, stated as a rule
   the model can check ("if the resolved path is inside the skill repo, stop and report").
3. **Startup read** — tail the last 7 blocks of `progress.md`, nothing more. Include the exact
   command to use so it does not read the whole file.
4. **Selection algorithm** — pick B2 topic unused in 7 blocks; next A2–B1 topic in rotation;
   next domain not used in 2 runs; pull `Mitnehmen` into Sections 1 and 5.
5. **Section specs 1–5** — item counts, formats, the carry-forward quota.
6. **Worksheet header** — date, today's grammar focus, revision focus, the ae/oe/ue note.
7. **Correction pass** — quote `correction-style.md`, per-section scores, Diagnose.
8. **Log write** — the exact block format from §9.3, appended, never rewritten.
9. **First-run calibration** — no log → three-difficulty spread, then a normal log entry.

**Reference-loading discipline, stated in SKILL.md:** load only the *two* grammar entries
selected for today and the *one* vocab domain in play. Never load a whole reference file.

**Done when**

- [x] Section spec totals 24 drill items (6/6/4/5/3), matching SPEC §4; the no-answers rule is
      stated as an absolute for Turn 1
- [x] The documented log-read snippet was executed against a 9-block log (returns exactly 7),
      a 2-block log (returns 2) and a missing file (defaults to line 1, no crash)
- [x] The §3 selection rules were **executed as written** over 30 simulated runs: all 14 B2
      topics, all 12 revision topics and all 4 domains are reached, the smallest gap between two
      runs of the same B2 topic is exactly 14, and no domain repeats in any window of three
- [x] All five referenced files exist; frontmatter parses; every override rule present verbatim
- [~] Live behaviour — a real session producing the worksheet, writing to `~/.german-daily/`, and
      calibrating when the log is deleted — is exercised in **S8**, which is what the dry runs are
      for. Nothing here can be confirmed by inspection alone.

**Bugs found and fixed during the stage** (both caught by executing the rules, not by reading
them): B2-topic selection was specified as „first id not seen in the last 7 blocks“, which with a
7-block window cycles only the first **8 of 14** topics and never reaches the rest; domain
selection was „next one not used in the last two blocks“, which cycles only **3 of 4** domains.
Both are now positional rotations, which satisfy the SPEC constraints by construction. SPEC §9.3
updated to match.

---

## Stage 6 — `SKILL.md` §6 generator

**Goal:** the translation block, which carries the most design detail and the most ways to
drift. Written as an explicit generation procedure, not a description.

**Procedure to encode**

```
1. Take today's domain (same as Section 3). Take nothing else from today's run —
   this block is independent of the day's B2 topic and revision topic (§6).
2. Sample 3-4 structures at random from the A2-B1.5 pool in translation-bank.md.
   Preference, not a rule: skip structures targeted in the last 7 log blocks, and
   never repeat a structure that was primary in the immediately previous run.
   Never sample from the excluded list.
3. Choose 6 hint pairs freely across the A2-B1.5 vocabulary range. Carry-forward is
   optional (0-2). At most one B2 word in the whole set.
4. Assign the six rhetorical functions in order (These -> Fazit).
5. Write each English sentence: 8-18 words, <=1 subordinate clause, ramp 1-2 easy /
   3-5 real work / 6 easy. Distribute the sampled structures so >=3 distinct ones appear.
6. Verify before emitting: >=4 sentences fail under a literal word-order rendering;
   >=3 distinct structures present; no hint shows article, case, preposition,
   reflexive pronoun, or separability; no excluded structure needed anywhere.
7. Emit sentences + hints only. No scaffolding, no model answers.
```

Then the correction procedure of §6.4 — Deine Version / Korrektur / Musterübersetzung / Auch
möglich / tagged note — the **Bausteine** recap, and the optional Bonussatz.

**Self-check to embed:** before emitting, the model names the structure each sentence targets
and states which four cannot be translated word-for-word. If it cannot name four, it
regenerates. This is the single most likely failure mode — sentences that sit at the right
level but drill nothing. Note that with random sampling the check no longer has a topic to
lean on, so it is the *only* thing holding difficulty up.

**Done when**

- [x] Six sentences, six functions, hints in bare form only — verified on a generated sample
- [x] Hand-check via validator: 6/6 of the sample's sentences resist a word-for-word rendering
      (needed ≥4)
- [x] ≥3 distinct structures across the six, none from the excluded list — sample had 6
- [x] No hint contains `der/die/das`, a preposition, `sich`, or a case marker
- [x] Musterübersetzungen contain no excluded structure — checked for Ersatzformen, Konjunktiv I
      and Futur II markers
- [x] ≤1 B2 hint word per set — the validator **caught a violation** in the first sample
      (`störanfällig` + `Aktualisierung`); sentence 4 rewritten around a `[B1]` hint
- [~] Two consecutive runs not sharing a primary structure, and a full Section 6 with no
      `progress.md` — both need live runs; exercised in **S8**

**Bug found and fixed during the stage:** SKILL.md §6.1 told the model to use the function names
`Begruendung` / `Einraeumung`, while the headings in `translation-bank.md` are `Begründung` /
`Einräumung` — a lookup miss. The step now says to spell them exactly as the bank's headings.

---

## Stage 7 — Modes and flags

Implement the §10 table. Each flag is a documented deviation from the standard run, not a
separate code path:

| Flag | What changes | Check |
|---|---|---|
| `--focus <topic>` | override B2 topic selection | named topic appears, rotation otherwise intact |
| `--topic <domain>` | override domain | Sections 3 and 6 both follow it |
| `--short` | halve 1/2/4, drop 5, keep 3 + 4 translations | finishes in ≤4 turns |
| `--drills` | Sections 1–5 only | logs as drills-only, no §6 |
| `--translate` | Section 6 only | still logs; runs correctly with no log present at all |
| `--b2` | Section 6 at B2 | B2 scaffolding, B2 structures sampleable, 12–25 word sources |
| `--review` | whole run from Mitnehmen + top error tags | no new vocabulary introduced; the one mode where Section 6 *does* draw on carry-forward |
| `--stats` | log summary only | no exercises emitted, no log entry written |

**Done when**

- [x] All eight are specified as distinct, non-empty deviations — each has a table row *and* a
      detail paragraph, and the flag set matches SPEC §10 exactly (`--essay` stays v2-only)
- [x] Turn budgets per flag are all within the global ≤6: none ≤6, `--short` ≤4, `--drills`
      ≤3, `--translate` ≤3, `--stats` 1
- [x] Contradictions resolved explicitly: `--drills`/`--translate` mutually exclusive with an
      instruction to ask rather than guess; a four-rule precedence order
- [x] `--stats` documented as writing nothing, and as the **only** mode allowed to read
      `progress.md` in full — §2 now names that exception instead of contradicting it
- [~] Live behaviour of each flag — exercised in **S8**

**Inconsistency found and fixed:** §2 said „read only the last 7 blocks, never the whole file“
while §9 requires `--stats` to read the whole log for a trend. §2 now names the exception.

---

## Stage 8 — Dry runs and validation

**Goal:** catch drift that only shows up across sessions.

**Protocol:** three consecutive full runs in one day, answering deliberately — run 1 mostly
correct, run 2 with planted errors of three different tags, run 3 partially skipped.

**Check across the three logs**

Run with simulated answers on 2026-08-22, into an isolated data dir via `GERMAN_DAILY_HOME`
so nothing entered the real learning log.

- [x] No B2 grammar topic repeats; revision topics advance in rotation order — both advanced by
      exactly one index step per run (konj2-irreal→passiv-ersatz→nominalisierung;
      wechselpraep→perf-praet→adj-dekl)
- [x] Domains do not repeat within the three runs — Alltag / Technik / Beruf
- [x] Run 3's Section 1 contains exactly one item from runs 1–2 `Mitnehmen` — `das Gerät /
      die Geräte`, and only that one
- [x] The three runs' Section 6 blocks share no primary structure on consecutive runs
- [x] Run 2's planted errors appear in `Fehler:` with the right tags and counts
- [x] Partial answers in run 3 produce `nicht bearbeitet` (7×), the worksheet is never reprinted,
      and skipped sections are logged as `—`
- [x] 11 `ae/oe/ue` spellings across runs 2–3 were never flagged; `Gerate` — an Umlaut dropped
      rather than transliterated — **was** caught and tagged grammatically
- [x] No Section 6 hint leaked an article, preposition, `sich` or case marker
- [x] `git status` clean; the real `~/.german-daily/` was never created

**Two defects found by running it — neither visible to a static check:**

1. **The correction format had no shape for a correct answer.** Writing run 2 I opened a `✗`
   block for an item that turned out to be right, then contradicted myself mid-block, and the
   section heading said 1/3 while the body said 2/3. `correction-style.md` now states: a correct
   answer gets no `✗` block at all, and the score is resolved before it is written, once.
2. **`Fehler:` had no rule for compound tags.** A single `[ORT/GEN]` error was silently dropped
   from run 2's counts. SKILL.md §7 now says a compound tag is one error counted under its first
   tag, and the counts must sum to the errors marked. Re-checked: 1/6/2 marked, 1/6/2 logged.

Anything failing here is a SKILL.md wording fix, not a redesign — record the fix in the file
rather than remembering it.

---

## Stage 9 — README, example, publish

**Deliverables**

- `README.md` — the nine required sections from §8.4, PowerShell **and** bash install commands,
  an explicit "your data never enters this repo" paragraph naming the data dir and
  `GERMAN_DAILY_HOME`.
- `examples/sample-session.md` — one full run from Stage 8, lightly edited, **anonymised**: no
  real progress data, no personal topics. Include one wrong answer and its correction, since
  the correction style is the thing worth showing.
- Final read-through of SPEC.md: mark anything built differently, so spec and repo agree.
- `git remote add origin …`; push.

**Pre-publish checklist**

- [x] `git ls-files` contains no `progress.md`, no `worksheets/`, no personal content — 15
      tracked files: design docs, the skill, and its references
- [x] `git log --format='%an <%ae>'` shows one non-identifying identity,
      `german-daily <german-daily@users.noreply.github.com>`. To link commits to a GitHub
      profile instead, set the repo-local email to that account's noreply address from
      Settings → Emails **before pushing**
- [x] No name, address, absolute path or username anywhere in tracked files or in `skills/`
- [x] Cloned to a fresh directory: 15 files, no data files travelled, `.gitignore` still blocks
      a `progress.md` created inside the clone, all three README links resolve
- [x] README install steps executed **verbatim** in that clone — the project-scope link was
      created and `.claude/skills/german-daily/SKILL.md` resolved through it
- [x] Simulated data written to `GERMAN_DAILY_HOME` landed outside the clone, which stayed clean
- [x] LICENSE present; README's section table totals 30 items and its flag list matches SKILL.md
- [x] `git remote add origin <url>` and push — pushed 2026-09-05 to
      `github.com/guiqvlaixi2164-max/German-dailydose`, 19 commits under the `german-daily`
      noreply identity

**Defect found by the fresh-clone test:** the README claimed „run Claude Code from the cloned
directory, `.claude/skills` already points at `skills/`“. It does not — `.claude/` is gitignored,
so that junction existed only in the working copy where it was created, and a fresh clone had no
project-scope link at all. README and SPEC §8.3 now give the one-off command for both shells.
      `/Users/` and the current username; the skill must resolve everything at runtime

---

## Progress tracker

| Stage | Deliverable | Kind | Status |
|---|---|---|---|
| S0 | skeleton, LICENSE, .gitignore | setup | ☑ done 2026-08-22 |
| S1 | correction-style.md | logic | ☑ done 2026-08-22 |
| S2a | grammar-a2b1.md (12) | content | ☑ done 2026-08-22 |
| S2b | grammar-b2.md (14) | content | ☑ done 2026-08-22 |
| S3 | vocab-pools.md (4 domains) | content | ☑ done 2026-08-22 |
| S4 | translation-bank.md | content | ☑ done 2026-08-22 |
| S5 | SKILL.md core | logic | ☑ done 2026-08-22 |
| S6 | SKILL.md §6 generator | logic | ☑ done 2026-08-22 |
| S7 | modes and flags | logic | ☑ done 2026-08-22 |
| S8 | dry runs | validation | ☑ done 2026-08-22 |
| S9 | README, example, publish | release | ☑ done 2026-09-05 (pushed) |

---

## Known risks

| Risk | Where it bites | Mitigation |
|---|---|---|
| §6 sentences sit at the right level but drill nothing | S6 | the embedded self-check — name each sentence's structure and the four that resist a literal rendering. Higher risk now that random sampling removed the topic anchor |
| Random sampling degenerates — the same three easy structures every day | S6/S8 | banded pool with ids; no primary structure twice running; last-7-blocks preference; the S8 three-run comparison |
| Reference files get loaded whole, cost balloons | S5 | loading discipline stated in SKILL.md; verify by watching context size across S8 |
| Rotation silently resets because log ids drift | S2a/S2b | stable `id:` slugs, identical in the references and the log |
| Hints leak the construction | S6 | the bare-form rule stated per part of speech, plus the "no der/die/das, no preposition, no sich" check |
| Learner data reaches the repo | S0/S9 | .gitignore, the in-skill refusal rule, and the fresh-clone test |
| Wrong genders/plurals in vocab pools | S3 | spot-check 10 per domain; errors here get memorised, so they are worse than gaps |
