# Sample session

An abridged real run, so you can see the shape before installing. Item counts are cut down
here; a full session has 24 drill items plus 6 translation sentences. No learner data from any
real log appears in this file.

---

## Turn 1 — the worksheet

```
# Deutsch — 2026-08-21
Grammatik heute: Passiv & Passiv-Ersatzformen · Wiederholung: Perfekt vs. Präteritum · Thema: Technik & IT
Umlaute dürfen als ae/oe/ue, ß als ss getippt werden.
```

**1. Wortschatz** (6 — hier 2 gezeigt)
1.1 etwas, das nicht öffentlich werden darf → __________
1.2 einen Fehler wieder in Ordnung bringen → __________

**2. Grammatik — Passiv & Passiv-Ersatzformen** (6 — hier 2 gezeigt)
2.2 Aktiv → Passiv mit richtiger Präposition: „Der Sturm verursachte das Problem.“
2.4 Ersatzform mit *sein + zu + Infinitiv*: „Die Frist muss unbedingt eingehalten werden.“

**3. Lesen** (Text 180–250 Wörter + 4 Fragen)
> Elektronische Geräte werden heute selten repariert. Der Grund ist nicht allein der Preis:
> Viele Hersteller liefern Sicherheitsaktualisierungen nur für eine begrenzte Zeit, danach gilt
> ein Gerät als unsicher, auch wenn es technisch einwandfrei funktioniert. […]

3.1 Warum werden Geräte oft ersetzt, obwohl sie funktionieren?

**4. Wiederholung — Perfekt vs. Präteritum** (5 — hier 1 gezeigt)
4.4 Wir __________ den Termin verschieben. (müssen, Vergangenheit)

**5. Rektion** (3 — hier 1 gezeigt)
5.1 Wir warten __________ die Entscheidung.

No answers are shown at this point — not even collapsed.

## Turn 2 — you answer, in one message

```
1.1 vertraulich · 1.2 beheben
2.2 Das Problem wurde von dem Sturm verursacht.
2.4 Die Frist ist unbedingt einzuhalten.
3.1 Weil die Hersteller keine Aktualisierungen mehr liefern und das Gerat dann unsicher gilt.
4.4 mussten
5.1 auf der Entscheidung
```

Note the typing: `ae/oe/ue` for umlauts is fine everywhere and is never counted as an error.

## Turn 3 — corrections, scores, then the writing block

**2. Grammatik — 5/6.**

✗ 2.2 Das Problem wurde **von dem** Sturm verursacht.
✓ Das Problem wurde **durch den** Sturm verursacht.
  [PRP] von = the acting agent, durch = the cause or means. A storm does not act, it causes.

**3. Lesen — 3/4.**

✗ 3.1 … und das **Gerat** dann unsicher **gilt**.
✓ … und das **Gerät** dann **als** unsicher gilt.
  [ORT/GEN] `Geraet` would have been fine — `Gerat` drops the Umlaut without replacing it,
  which changes the word. And gelten needs `als`: etwas gilt **als** unsicher.

**5. Rektion — 2/3.**

✗ 5.1 Wir warten auf **der** Entscheidung.
✓ Wir warten auf **die** Entscheidung.
  [KAS] warten auf + **Akkusativ**, always — the preposition is fixed, and so is the case.

Diagnose: 2× rund um feste Präpositionen — bei jedem Präpositionalverb den Kasus mitlernen.

That is the whole spelling policy in two corrections: `Geraet` would have passed silently,
`Gerat` did not, because it is a different form rather than a different way of typing one.

**6. Schreibtraining — Übersetzung** (6 — hier 2 gezeigt)

6.4 (Einräumung) Although the network is fast, many users complain about the app.
    *(Hinweis: Netzwerk, beschweren)*
6.5 (Folge) Therefore the company hired two colleagues to monitor the system.
    *(Hinweis: einstellen, überwachen)*

The hint names the word and withholds the construction: you get `beschweren`, never
`sich beschweren über + Akk`. Recalling that is the exercise.

## Turn 4 — your translations

```
6.4 Obwohl das Netzwerk schnell ist, beschweren sich viele Nutzer auf die App.
6.5 Deshalb die Firma hat zwei Kollegen eingestellt, um das System zu ueberwachen.
```

## Turn 5 — correction, model versions, building blocks

✗ 6.4 … beschweren sich viele Nutzer **auf** die App.
✓ … beschweren sich viele Nutzer **über** die App.
  [PRP] sich beschweren **über** + Akk. `auf` belongs to warten, not to beschweren.

✗ 6.5 Deshalb **die Firma hat** zwei Kollegen eingestellt, …
✓ Deshalb **hat die Firma** zwei Kollegen eingestellt, um das System zu überwachen.
  [WOR] Deshalb occupies position 1, so the finite verb comes second and the subject third.

**Bausteine**
- **sich beschweren über** + Akk — Er beschwert sich über den Lärm. · Sie hat sich beim Chef
  über die Frist beschwert. · ✗ sich beschweren auf.
- **Deshalb** + Verb an Position 2 — Deshalb fahre ich mit dem Zug. · ✗ Deshalb ich fahre.

**Bonussatz** — B1: *Der Grund ist, dass eine Reparatur oft mehr kostet.*
→ B2: *Dies liegt vor allem daran, dass eine Reparatur oft teurer ist als ein Neugerät.*

Then one line is appended to your log, outside this repository:

```markdown
## 2026-08-21
- Grammatik: passiv-ersatz — 5/6
- Wiederholung: perf-praet — 5/5
- Lesen: Technik & IT — 3/4 | Wortschatz: 6/6 | Rektion: 2/3 | Übersetzung: 3/6
- Neu: die Störung (fault), der Zugriff (access), beheben (fix), vertraulich (confidential)
- Fehler: PRP×2, ORT×1, KAS×1, GEN×1, WOR×1
- Mitnehmen: sich beschweren über + Akk, durch vs. von im Passiv, das Gerät / die Geräte
```

Tomorrow, one of those `Mitnehmen` items comes back in Section 1 — exactly one, so most of each
session is new ground.
