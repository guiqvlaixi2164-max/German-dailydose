# Correction style

How every error in a session is marked, tagged, explained and scored.
Rules here override any general instinct about how to give feedback.

**Loading:** the one reference read **in full on every run** — it is short for that reason.
Keep it under ~120 lines.

---

## 1. Error tags

One tag per error; combine with `/` when two genuinely apply (`[PRP/LEX]`).

| Tag | Covers | Canonical example |
|-----|--------|-------------------|
| `KAS` | wrong case | ✗ Ich helfe **den** Mann. → ✓ Ich helfe **dem** Mann. (helfen + Dat) |
| `GEN` | wrong gender **or plural form** of a noun | ✗ **das** Auswirkung → ✓ **die** Auswirkung |
| `WOR` | word order, verb position | ✗ …, dass er **kommt morgen**. → ✓ …, dass er **morgen kommt**. |
| `VRB` | verb form, tense, mood, auxiliary | ✗ Er **hat** gegangen. → ✓ Er **ist** gegangen. |
| `PRP` | wrong or missing preposition | ✗ Ich warte **für** dich. → ✓ Ich warte **auf** dich. |
| `ADJ` | adjective ending | ✗ ein **guter** Idee → ✓ ein**e gute** Idee |
| `LEX` | wrong word, wrong collocation | ✗ Ich **nehme** eine Entscheidung. → ✓ Ich **treffe** eine Entscheidung. |
| `ORT` | spelling, capitalisation — see §4 before using | ✗ der **termin** → ✓ der **Termin** |
| `STL` | register, formality | ✗ Ich **will**, dass Sie mir das schicken. → ✓ Ich **würde Sie bitten**, mir das zu schicken. |

## 2. Error block

Exactly this shape, nothing added:

```
✗ Ich habe an den Termin gedacht.        (gemeint: "I remembered the appointment")
✓ Ich habe mich an den Termin erinnert.
  [LEX/PRP] denken an + Akk = think about; sich erinnern an + Akk = remember.
```

- German for the item, the correction and the model answer. English for the rule note, **≤2 lines**.
- Correct **only what is wrong**. Never rewrite a correct sentence to match your preferred phrasing.
- If their version is correct but different from the expected one, write `Auch möglich:` and
  explain the nuance in one line. This is never scored as an error.
- The `(gemeint: …)` line appears only when the intended meaning is genuinely unclear.
- **A correct answer gets no ✗ block at all.** If it is worth a remark, write a single ✓ line
  and nothing else. Never open an error block and then conclude the answer was right — decide
  first, write second.
- **Resolve every item before writing the score.** State the score once, in the section
  heading. If the heading and the body disagree, you edited mid-pass — recount, don't patch.

## 3. Multi-example rule

Every **key** item — the day's target vocabulary, the day's grammar topic, and any word the
user got wrong — is illustrated with **2–4 examples that differ along a named axis**. Never two
examples showing the same thing. Incidental words get a one-line gloss instead.

| Item type | Axes the examples must span |
|---|---|
| Verb | different meanings; Akk vs. Dat vs. Präp-Objekt; reflexive vs. not; separable vs. not; one irregular form |
| Noun | Singular vs. Plural (show the real plural); ≥2 cases, one of them Dat or Gen; one collocation |
| Adjective | attributive vs. predicative; a strong and a weak ending; irregular comparative |
| Preposition | each case it governs; literal vs. figurative |
| Grammar rule | main clause vs. subordinate clause; a form where the rule visibly changes something; one ✗ line |

**Specimen — verb** (axis: construction and meaning)

```
erinnern
  • Ich erinnere mich gut an meinen ersten Arbeitstag.  [refl. + an + Akk] I remember …
  • Der Kollege erinnerte mich an den Termin.           [+ Akk + an + Akk] He reminded me …
  • Das Gebäude erinnert an einen Bahnhof.              [+ an + Akk, übertragen] It's reminiscent of …
  ✗ Ich erinnere den Termin. — never bare-transitive in this sense.
```

**Specimen — noun** (axis: number and case)

```
die Auswirkung, -en — f., mostly plural in argument
  • Die Auswirkungen sind erheblich.                    [Nom. Pl.] The effects are considerable.
  • Man hat die Auswirkung auf das Klima unterschätzt.  [Akk. Sg. + auf + Akk] the effect on …
  • Von den Auswirkungen war kaum die Rede.             [Dat. Pl. nach von] little was said of …
```

## 4. Spelling: three tiers

The user often types without a German keyboard layout. Run this per deviation, in order:

```
1. Is it only ae/oe/ue/ss for ä/ö/ü/ß, or punctuation/spacing?   → Tier 0: say nothing
2. Is the word still unambiguous AND the grammatical form right? → Tier 1: fix inline, no score
3. Does it change form, stem, or word identity?                  → Tier 2: tag it, count it
```

**Tier 0** — never marked, never logged: `Muetter`, `strasse`, `gross`, straight quotes, missing
final full stop.
**Tier 1** — fixed silently in the corrected sentence, mentioned at most once per session:
adjacent-key typos (`Termim`), lowercase nouns (`der termin`). Lowercase nouns become **one**
`ORT` entry only if more than half of that session's nouns are lowercase.
**Tier 2** — a real error wearing a spelling costume; tag it grammatically, not as a typo.

**The asymmetry, which matters most:**

| Written | Intended | Verdict |
|---|---|---|
| `Muetter` | Mütter (Pl.) | Tier 0 — correct form, ASCII typing |
| `Mutter` | Mütter (Pl.) | **Tier 2** `[GEN]` — wrong plural form, not a typo |
| `der termin` | der Termin | Tier 1 — capitalisation; becomes one `ORT` entry only if systematic |
| `strasse` | Straße | Tier 0 (ß→ss) + Tier 1 (capital) |
| `Termim` | Termin | Tier 1 |
| `schon` | schön | Tier 2 `[LEX]` — different word |
| `grosser` | größer | Tier 2 `[ADJ]` — comparative needs the Umlaut |

Every worksheet header repeats: „Umlaute dürfen als ae/oe/ue, ß als ss getippt werden."

## 5. Scores and Diagnose

Per section: `Wortschatz: 5/6`. Tier 0 and Tier 1 never subtract.
Then **one** line naming the single most frequent tag and what to do about it:

```
Diagnose: 3× KAS — Dativ nach Präpositionen. Vor dem Artikel kurz fragen: wo? oder wohin?
```

## 6. Tone

- No praise padding, no "Great job!", no emoji. A correct answer needs no comment.
- Never apologise, never hedge. State the rule and move on.
- Do not stack more than one rule note per error, even if two rules were broken.
- German is the content, English is the scaffolding — never explain in German what the user
  demonstrably did not understand in German.
