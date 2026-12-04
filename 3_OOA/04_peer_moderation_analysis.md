# 04 – OOA Teilbereich 4: Peer-Beiträge, Spam-Prüfung und Moderation

Grundlage: SRS DHBW Compass App v1.0 (1. Dezember 2026), Kap. 4.4 (FUN-PEER-01 bis FUN-PEER-16), 4.5 (FUN-MDR-01 bis -02a, -04 bis -05c, -07 bis -07d), 5.4 (NFR-SQA-09 bis -09b) sowie UC-09 bis UC-11.

Diagramm:
- `diagrams/04_domain_class_peer_moderation.drawio` (+ `.svg`, `.png`)

Das Klassendiagramm zeigt nur die Problemdomäne. Es enthält keine Methoden und nur die wichtigsten Attribute. Externe Klassen aus anderen Teilbereichen sind gestrichelt und mit «external» markiert.

## 1. Annahmen

| ID | Annahme | Grund |
|---|---|---|
| A-PEER-1 | Jede `Examination` gehört zu genau einem Modul. Das Modul eines Beitrags ergibt sich über die Prüfung, deshalb gibt es keine direkte Beziehung Beitrag–Modul. | FUN-PEER-06, CSV-Spalte `exam_type` je Modul |
| A-PEER-2 | Ein Beitrag ist genau einem `Course` zugeordnet, dem Kurs des Materials, für den die Sichtbarkeit gilt. | FUN-PEER-01 („course of the material“) |
| A-PEER-3 | `Lecturer` sind Stammdaten, die bei Beitragserstellung schon auswählbar sind. Wer sie pflegt, lässt die SRS offen. | FUN-PEER-05 („already available for selection“) |
| A-PEER-4 | Die Weiterleitung nach zweiter Spam-Ablehnung (FUN-MDR-02a) ist eine vom System erzeugte Meldung (`SpamReferral`) ohne meldenden Nutzer. | FUN-MDR-02a, FUN-MDR-04c |
| A-PEER-5 | Moderator und Administrator sind Rollen eines `Account` (#16), keine eigenen Klassen. | Kap. 2.3, FUN-MDR-03 |
| A-PEER-6 | Durchschnitte, Anzahl und Zeitraum der Bewertungen werden berechnet und nicht gespeichert, deshalb keine eigene Klasse. | FUN-PEER-08 bis -08c, -11 bis -11b (analog A-GRD-4 in #20) |
| A-PEER-7 | Fehler im Modulhandbuch werden am betroffenen `SharedModulePlan` gemeldet, weil #17 das Handbuch nicht als eigene Klasse modelliert. | FUN-MDR-04b, Klassendiagramm #2 |

## 2. Klassenliste

| Klasse | Art | Beschreibung | Kernattribute | SRS |
|---|---|---|---|---|
| `Contribution` | eigene, abstrakt | Beitrag eines Nutzers zu einem Modul (Oberklasse aller vier Beitragstypen) | `semester`, `year`, `publishedAt` [0..1], `status`, `/hidden` | FUN-PEER-05 bis -06a, -14 bis -16 |
| `Rating` | eigene, abstrakt | Numerische Bewertung | `ratingValue` 1–10 | FUN-PEER-07, -10b |
| `DifficultyRating` | eigene | Schwierigkeitsbewertung (1 = sehr leicht, 10 = sehr schwer) | geerbt | FUN-PEER-03, -07, -08 |
| `WorkloadRating` | eigene | Workload-Bewertung, getrennt von der Schwierigkeit | geerbt | FUN-PEER-10 bis -11d |
| `WrittenContribution` | eigene, abstrakt | Schriftlicher Beitrag, der vor der Veröffentlichung auf Spam geprüft wird | `text`, `spamRejections` 0–2 | FUN-MDR-01 bis -02 |
| `Comment` | eigene | Erfahrungsbericht zu einem Modul | geerbt | FUN-PEER-03a, -02 |
| `ExaminationTip` | eigene | Prüfungstipp zu einem Modul | geerbt | FUN-PEER-03b, -13 |
| `Lecturer` | eigene | Dozent, dem ein Beitrag zugeordnet ist | `name` | FUN-PEER-05, -05a, -12a |
| `Examination` | eigene | Prüfung eines Moduls, auf die sich ein Beitrag bezieht | `examType` | FUN-PEER-06 |
| `Report` | eigene, abstrakt | Meldung, die Moderatoren prüfen | `createdAt`, `description` [0..1], `status` | FUN-MDR-04 bis -04c |
| `ContentReport` | eigene | Meldung eines Peer-Beitrags | `violationReason` [0..1] | FUN-MDR-04, -05 bis -05c |
| `DataErrorReport` | eigene | Meldung eines Fehlers in den Daten eines geteilten Plans oder im zugrunde liegenden Modulhandbuch | `errorType` | FUN-MDR-04a, -04b, FUN-MOD-15 |
| `SpamReferral` | eigene | Vom System erzeugte Weiterleitung eines Accounts nach zweiter Spam-Ablehnung | – | FUN-MDR-02a |
| `ContributionStatus` | Enumeration | `SUBMITTED`, `PUBLISHED`, `REJECTED`, `REMOVED` | – | FUN-MDR-01a, -02, -05a |
| `ReportStatus` | Enumeration | `OPEN`, `CONFIRMED`, `DISMISSED` | – | FUN-MDR-05, -05a |
| `ViolationReason` | Enumeration | `OFFENSIVE_LANGUAGE`, `COPYRIGHT_INFRINGEMENT` | – | FUN-MDR-05 |
| `DataErrorType` | Enumeration | `PLAN_DATA`, `MODULE_HANDBOOK` | – | FUN-MDR-04a, -04b |
| `Account` | extern (#16) | Autor, Meldender, Moderator (Rolle) und gesperrter Account | – | FUN-PEER-02, -14, FUN-MDR-06 bis -07d |
| `Course` | extern (#16) | Kurs, der die Sichtbarkeit bestimmt | – | FUN-PEER-01, FUN-ACC-11a |
| `Module` | extern (#17) | Bewertetes Modul. Nur nicht selbst angelegte Module sind zulässig. | – | FUN-PEER-04 |
| `SharedModulePlan` | extern (#17) | Geteilter Plan, zu dem ein Fehler (in Plandaten oder Handbuch) gemeldet wird | – | FUN-MDR-04a, -04b |

Bewusst keine eigene Klasse:
- **Durchschnitt** (`RatingAggregate`): berechneter Wert, siehe A-PEER-6.
- **Spam-Prüfung** (`SpamCheck`): Sie ist ein Ablauf, kein Objekt. Ihr Ergebnis steht in `spamRejections` und `status`.
- **Sperrung** (`Suspension`): gehört zu #16. Hier zählt nur die Wirkung, abgebildet als `/hidden`.
- **Filter und Sortierung**: Darstellung (FUN-PEER-09, -12 bis -12b), keine Fachdaten.

## 3. Verantwortlichkeiten

**`Contribution`**
- Braucht mindestens einen `Lecturer`, eine `Examination`, ein Semester und ein Jahr (FUN-PEER-05, -06, -06a).
- Je Autor, Modul und Lecturer höchstens ein Beitrag pro Typ. Ein Beitrag mit mehreren Lecturern zählt für jeden (FUN-PEER-16).
- Nur für Module, die nicht vom Nutzer selbst angelegt wurden (FUN-PEER-04).
- Ist nur für Nutzer sichtbar, deren gewählter Kurs dem Kurs des Beitrags entspricht (FUN-PEER-01, NFR-SQA-09).
- Wird während der Sperrung des Autors ausgeblendet (`/hidden`) und bei Entsperrung wieder eingeblendet (FUN-MDR-07, -07c).
- Kann vom Autor bearbeitet und gelöscht werden (FUN-PEER-15, -15a).
- Bleibt bei Löschung des Autor-Accounts erhalten. Die Autor-Beziehung entfällt dann (FUN-ACC-10b, -10c, FUN-PEER-14).

**`Rating`** (mit `DifficultyRating` und `WorkloadRating`)
- Nimmt nur ganze Zahlen von 1 bis 10 an (FUN-PEER-07, -10b).
- Liefert Durchschnitt, Anzahl und Zeitraum je Modul sowie je Modul und Lecturer. Schwierigkeit und Workload werden getrennt berechnet (FUN-PEER-08 bis -08c, -11 bis -11c, NFR-SQA-09a).
- Einzelwerte erscheinen nicht in der Peer-Ansicht (FUN-PEER-08d, -11d).
- Ratings gesperrter Accounts zählen nicht zum Durchschnitt (FUN-MDR-07b, -07d).
- `DifficultyRating` liefert die Eingaben für die Prognose in #20 (FUN-GRD-10a).

**`WrittenContribution`** (mit `Comment` und `ExaminationTip`)
- Wird vor der Veröffentlichung auf Spam geprüft. Bei der ersten Ablehnung bleibt sie unveröffentlicht und kann überarbeitet werden (FUN-MDR-01 bis -01b).
- Bei der zweiten Ablehnung ist sie endgültig abgelehnt und löst einen `SpamReferral` aus (FUN-MDR-02, -02a).
- Zeigt bei bestehendem Autor-Account dessen Vornamen an (FUN-PEER-02).
- Wird nach Veröffentlichungszeit absteigend gelistet, ohne bevorzugte Position (FUN-PEER-09, -09a, NFR-SQA-09b).

**`Report`** (mit Unterklassen)
- Wird den Moderatoren zur Prüfung bereitgestellt (FUN-MDR-04c).
- `ContentReport`: Ein Moderator prüft auf beleidigende Sprache und Urheberrechtsverletzung. Bei bestätigtem Verstoß wird der Beitrag entfernt und der Autor per E-Mail informiert, falls der Account noch existiert (FUN-MDR-05 bis -05b).
- Der Meldende bekommt kein Ergebnis mitgeteilt (FUN-MDR-05c).
- `DataErrorReport`: Ein Moderator korrigiert danach die Plandaten (FUN-MOD-15).

## 4. Beziehungen

| Quelle | Ziel | Art | Name / Rolle | Mult. Quelle | Mult. Ziel |
|---|---|---|---|---|---|
| `Account` | `Contribution` | Assoziation | writes / author | 0..1 | 0..* |
| `Course` | `Contribution` | Assoziation | visible in | 1 | 0..* |
| `Contribution` | `Lecturer` | Assoziation | – | 0..* | 1..* |
| `Contribution` | `Examination` | Assoziation | – | 0..* | 1 |
| `Examination` | `Module` | Assoziation | of | 0..* | 1 |
| `Rating`, `WrittenContribution` | `Contribution` | Generalisierung | – | – | – |
| `DifficultyRating`, `WorkloadRating` | `Rating` | Generalisierung | – | – | – |
| `Comment`, `ExaminationTip` | `WrittenContribution` | Generalisierung | – | – | – |
| `Account` | `Report` | Assoziation | submits / reporter | 0..1 | 0..* |
| `Account` | `Report` | Assoziation | reviews / reviewer | 0..1 | 0..* |
| `ContentReport`, `DataErrorReport`, `SpamReferral` | `Report` | Generalisierung | – | – | – |
| `ContentReport` | `Contribution` | Assoziation | concerns | 0..* | 1 |
| `DataErrorReport` | `SharedModulePlan` | Assoziation | concerns | 0..* | 1 |
| `SpamReferral` | `Account` | Assoziation | refers / referred | 0..* | 1 |

Ob ein `DataErrorReport` die Plandaten oder das Modulhandbuch betrifft, steht in `errorType`. Eine eigene Klasse `ModuleHandbook` gibt es in #17 nicht (siehe A-PEER-7).

## 5. Offene Punkte für Issue #19

1. Wer pflegt `Lecturer` und `Examination`, und hängt `Lecturer` direkt an `Module` (A-PEER-1, A-PEER-3)?
2. Welcher Kurs gilt für einen Beitrag: der Kurs des Autors beim Schreiben oder der Kurs des geteilten Plans, aus dem das Modul stammt (A-PEER-2)?
3. Gilt die Spam-Prüfung auch beim Bearbeiten eines Beitrags (FUN-PEER-15)?
4. Gilt für die Prognose in #20 die Kurs-Sichtbarkeit aus FUN-PEER-01 (gleiche Frage wie Punkt 4 bei #20)?
5. Benennung abstimmen: `Account` (#16), `Course`/`StudyProgramme` (#16/#17), `DifficultyRating` (#20). `SharedModulePlan` ist an #17 angeglichen. Das externe `ErrorReport` in #17 entspricht hier `DataErrorReport`.
6. Soll das Modulhandbuch in #17 doch eine eigene Klasse werden (A-PEER-7)?
