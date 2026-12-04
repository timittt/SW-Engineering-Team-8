# 03 – OOA Teilbereich 3: Noten, Simulation, Prognose und Zielplanung

Grundlage: SRS DHBW Compass App v1.0 (1. Dezember 2026), Kap. 2.7 (DEP-04), 4.3 (FUN-GRD-01 bis FUN-GRD-13), 5.4.1 (GR-1 bis GR-9), 5.5 sowie UC-06 bis UC-08.

Diagramme:
- `diagrams/03_domain_class_grades.drawio` (+ `.svg`, `.png`)
- `diagrams/03_use_case_grades.drawio` (+ `.svg`, `.png`)

Das Klassendiagramm zeigt nur die Problemdomäne. Es enthält keine Methoden und nur die wichtigsten Attribute. Externe Klassen aus anderen Teilbereichen sind gestrichelt und mit «external» markiert.

## 1. Annahmen

| ID | Annahme | Grund |
|---|---|---|
| A-GRD-1 | „Personal plan“ ist der Plan, mit dem gerechnet wird: der gewählte geteilte Plan oder ein privater Plan. `StudyProgress` verbindet genau einen Account mit genau einem Plan. | FUN-GRD-04, FUN-MOD-16e; Klärung in Issue #19 |
| A-GRD-2 | Die Reihenfolge der Versuche eines Moduls ergibt sich aus `attemptNumber`. Der „most recent attempt“ ist der mit der höchsten Nummer. | FUN-GRD-03, GR-5 |
| A-GRD-3 | Je `StudyProgress` und Modul gibt es höchstens eine erwartete Note und eine Prognose. | FUN-GRD-09 (nur der aktuelle Satz an Simulationseingaben) |
| A-GRD-4 | Modulnote, Durchschnitte, Prognosenote und Zielwerte werden nicht gespeichert, sondern berechnet (abgeleitete Attribute mit `/`). | FUN-GRD-02b, -04, -10d, -11a |
| A-GRD-5 | Je `StudyProgress` gibt es höchstens ein aktuelles Ziel. | SRS sagt nichts zur Speicherung des Ziels |

## 2. Klassenliste

| Klasse | Art | Beschreibung | Kernattribute | SRS |
|---|---|---|---|---|
| `StudyProgress` | eigene | Persönliche Notenübersicht eines Accounts für einen Plan („personal study-progress overview“) | `/currentAverage`, `/simulatedAverage`, `/projectedAverage` | FUN-GRD-04, -07a, -08, -13 |
| `ExamAttempt` | eigene | Ein Prüfungsversuch in einem Modul | `attemptNumber`, `/achievedModuleGrade` | FUN-GRD-02b, -02c, -03, -03a |
| `GradeComponent` | eigene | Eingegebene (Teil-)Note eines Versuchs mit Gewicht („actual grade“) | `grade` 1.0–5.0, `weightPercent` 1–100 (Standard 100) | FUN-GRD-01 bis -02a, -03b |
| `SimulationInput` | eigene, abstrakt | Gespeicherte Simulationseingabe zu einem offenen Modul (Glossar „Simulation inputs“) | `enteredGrade` 1.0–4.0 | FUN-GRD-03b, -09 |
| `ExpectedGrade` | eigene | Erwartete Note für ein offenes Modul | geerbt: `enteredGrade` | FUN-GRD-07, -07a |
| `ModuleForecast` | eigene | Automatische Prognose. `enteredGrade` ist hier die Startnote. | `/forecastGrade` 1.0–4.0 | FUN-GRD-10 bis -10e, -13 |
| `TargetPlan` | eigene | Zieldurchschnitt und Ergebnis der Zielplanung | `targetAverage` 1.0–4.0, `/requiredAverage`, `/reachable` | FUN-GRD-11 bis -12a |
| `Account` | extern (#16) | Eigentümer der Notendaten | – | FUN-ACC-09, -10a |
| `ModulePlan` | extern (#17) | Plan, auf den sich die Berechnung bezieht | – | FUN-GRD-04, FUN-MOD-16e |
| `Module` | extern (#17) | Modul im Plan | `ectsCredits` [0..1] | FUN-GRD-04, -05a |
| `DifficultyRating` | extern (#18) | Schwierigkeitsbewertung 1–10 eines anderen Nutzers | `ratingValue` 1–10 | FUN-GRD-10a, FUN-PEER-07, FUN-MDR-07a |

Bewusst keine eigene Klasse:
- **Durchschnitt** (`GradeAverage`): Er ist ein berechneter Wert und steht deshalb als abgeleitetes Attribut in `StudyProgress`.
- **Kennzeichnung** (z. B. „actual“, „simulated“, „projected“): Sie gehört zur Darstellung (FUN-GRD-08a) und braucht kein Enum. Die Art einer Note ergibt sich aus ihrer Klasse.
- **Rechenfehler, Rundungsregel und Notenkombination**: Sie sind Verantwortlichkeiten von `StudyProgress` bzw. `TargetPlan`, keine eigenständigen Objekte.

## 3. Verantwortlichkeiten

**`StudyProgress`**
- Berechnet den aktuellen Durchschnitt aus den gültigen erreichten Modulnoten, ECTS-gewichtet, jedes Modul höchstens einmal (FUN-GRD-04, -04a, -05).
- Meldet einen Rechenfehler, wenn einer sonst gültigen Note die ECTS fehlen (FUN-GRD-05a).
- Berechnet den simulierten Durchschnitt aus den erwarteten Noten und den gültigen erreichten Noten. Gespeicherte erreichte Noten bleiben unverändert (FUN-GRD-07a, -07b).
- Berechnet den prognosebasierten Durchschnitt aus Prognosen und erreichten Noten (FUN-GRD-13).
- Rundet jedes Endergebnis auf eine Nachkommastelle, halbe Werte nach oben (FUN-GRD-06).
- Ist nur für den Eigentümer sichtbar und wird mit dem Account gelöscht (FUN-ACC-09, -10a).

**`ExamAttempt`**
- Berechnet die Modulnote als Σ(Note × Gewicht) / 100, aber nur wenn die Gewichte genau 100 % ergeben, sonst gibt es keine Modulnote (FUN-GRD-02b, -02c).
- Nur der neueste Versuch eines Moduls zählt (FUN-GRD-03).
- Liegt seine Modulnote über 4.0, wird er nicht in den Durchschnitt eingerechnet (FUN-GRD-03a).

**`GradeComponent`**
- Nimmt nur Noten von 1.0 bis 5.0 an (FUN-GRD-03b).
- Nimmt nur Gewichte von 1 bis 100 % an, Standard 100 % (FUN-GRD-02, -02a).
- Das Gewicht ist eine eigene Eingabe des Nutzers und nicht das Handbuch-Gewicht des Moduls aus #17 (DEP-04).
- Kann vom Eigentümer angelegt, korrigiert und gelöscht werden (FUN-GRD-01, -01a, -01b).

**`SimulationInput`** (mit `ExpectedGrade` und `ModuleForecast`)
- Nimmt nur Noten von 1.0 bis 4.0 an (FUN-GRD-03b).
- Gilt nur für offene Module (FUN-GRD-07).
- Nur der aktuelle Satz bleibt zwischen Sitzungen erhalten, frühere Sätze nicht (FUN-GRD-09).

**`ModuleForecast`**
- Verwendet nur gültige Schwierigkeitsbewertungen desselben Moduls von anderen, nicht gesperrten Nutzern. Jede Bewertung zählt einmal, auch bei mehreren Dozenten (FUN-GRD-10a, FUN-MDR-07a, -07b).
- Bei weniger als 10 Bewertungen ist die Prognose gleich der Startnote (FUN-GRD-10b).
- Ab 10 Bewertungen kommt ein Offset hinzu: 0.375(d − 5) für d ≤ 5 und 0.3(d − 5) für d > 5 (FUN-GRD-10d).
- Begrenzt das Ergebnis auf 1.0 bis 4.0 (FUN-GRD-10e).
- Nutzt die eigenen erreichten Noten des Nutzers nicht (FUN-GRD-10c).

**`TargetPlan`**
- Nimmt nur Ziele von 1.0 bis 4.0 an (FUN-GRD-11).
- Ist das Ziel erreichbar, liefert es den nötigen Durchschnitt der offenen Module (1.0 bis 4.0) und eine passende Notenkombination (FUN-GRD-11a, -11b).
- Ist das Ziel nicht erreichbar, liefert es eine Fehlermeldung sowie den besten und den schlechtesten erreichbaren Durchschnitt (FUN-GRD-12, -12a).

## 4. Beziehungen

| Quelle | Ziel | Art | Name | Mult. Quelle | Mult. Ziel |
|---|---|---|---|---|---|
| `Account` | `StudyProgress` | Komposition | owns | 1 | 0..* |
| `StudyProgress` | `ModulePlan` | Assoziation | refers to | 0..* | 1 |
| `StudyProgress` | `ExamAttempt` | Komposition | records | 1 | 0..* |
| `ExamAttempt` | `GradeComponent` | Komposition | consists of | 1 | 1..* |
| `ExamAttempt` | `Module` | Assoziation | for | 0..* | 1 |
| `StudyProgress` | `SimulationInput` | Komposition | keeps | 1 | 0..* |
| `SimulationInput` | `Module` | Assoziation | for | 0..* | 1 |
| `ExpectedGrade`, `ModuleForecast` | `SimulationInput` | Generalisierung | – | – | – |
| `ModuleForecast` | `DifficultyRating` | Assoziation | based on | 0..* | 0..* |
| `StudyProgress` | `TargetPlan` | Komposition | has target | 1 | 0..1 |
| `ModulePlan` | `Module` | Komposition (aus #17) | contains | 1 | 0..* |

Bei jeder Komposition ist die Quelle das Ganze (Raute an der Quelle).

## 5. Access-Path-Check (GR-1 bis GR-9)

| Fall | Benötigte Daten | Pfad im Modell |
|---|---|---|
| GR-1, GR-2 | Teilnoten und Gewichte eines Versuchs | `StudyProgress` → `ExamAttempt` → `GradeComponent` |
| GR-3, GR-4 | Modulnote und ECTS | `ExamAttempt` → `Module.ectsCredits` |
| GR-5 | Reihenfolge der Versuche | `ExamAttempt.attemptNumber` je `Module` |
| GR-6 | Fehlende ECTS | `Module.ectsCredits` [0..1] |
| GR-7 | Erwartete Note eines offenen Moduls | `StudyProgress` → `ExpectedGrade` → `Module` |
| GR-8 | Startnote und Bewertungen des Moduls | `ModuleForecast` → `DifficultyRating` (Autor und Sperre über #16/#18) |
| GR-9 | Erreichte und offene Module mit ECTS | `StudyProgress` → `ModulePlan` → `Module`, dazu `ExamAttempt` |

Alle Referenzfälle sind über das Modell erreichbar (NFR-SQA-08).

## 6. Bewusst nicht im Domänenmodell

| Anforderung | Grund |
|---|---|
| NFR-PRF-01a, -02a, -03, -03a, -03b, -03c | Antwortzeiten, keine Fachdaten |
| FUN-GRD-08a, NFR-SQA-07, -07a | Kennzeichnung in der Anzeige (Art der Note, „unofficial“). Die Art ergibt sich aus der Klasse bzw. dem abgeleiteten Attribut. |
| NFR-SQA-05a | Usability-Test |

## 7. Offene Punkte für Issue #19

1. Was genau ist der „personal plan“ (A-GRD-1)? Hängen Noten auch am gewählten geteilten Plan oder nur an privaten Plänen?
2. Wie wird die Reihenfolge der Versuche festgelegt (A-GRD-2)? Nummer, Prüfungsdatum oder Eingabezeitpunkt?
3. Ist ein Modul, dessen neuester Versuch über 4.0 liegt, wieder „offen“ für Simulation und Zielplanung?
4. Gilt für die Prognose die Kurs-Sichtbarkeit aus FUN-PEER-01, oder zählen alle Bewertungen des Moduls?
5. Soll das Ziel der Zielplanung zwischen Sitzungen gespeichert werden (A-GRD-5)?
