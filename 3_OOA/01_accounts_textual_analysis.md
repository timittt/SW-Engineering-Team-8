# 01 – Textuelle Klassenanalyse: Accounts und Berechtigungen

## 1. Geltungsbereich und Modellierungsniveau

Dieses Dokument enthält eine textuelle OO-Analyse des Account-Bereichs der DHBW Compass App, basierend auf dem SRS v1.0 vom 1. Dezember 2026. Es beschreibt fachliche Analyseklassen, Verantwortlichkeiten, Beziehungen, Multiplizitäten, Constraints und noch zu klärende Schnittstellen. Es ist kein Implementierungsentwurf und enthält bewusst kein Diagramm.

Berücksichtigt werden SRS-Abschnitt 2.3 (User Classes and Characteristics), 2.5 (Constraints), 4.1 (FUN-ACC-01–11a), 5.3 (Security) sowie UC-01–UC-03 und das Glossar. Die aktuelle Profilwahl, Rollen, Zugriffsregeln und das Verhalten bei Sperrung/Löschung sind gegenüber möglichen generischen Annahmen priorisiert.

> **Quellenhinweis:** Eine „bisherige Antwort“ war im verfügbaren Gesprächskontext nicht enthalten. Deshalb werden hier keine unbelegten früheren Klassenbehauptungen übernommen. Die SRS-Anforderungen sind die maßgebliche Grundlage.

## 2. Analyseklassen und Verantwortlichkeiten

| Klasse / Konzept | Typ | Verantwortlichkeiten und wichtige Daten | SRS-Bezug |
|---|---|---|---|
| `Konto` | Entität | Hält Kontenidentität, Vorname, Passwortnachweis, bei Registrierung erforderliches Studienprogramm, gewählten Kurs, Profilstatus und Kontozustand; ist Eigentümer privater Pläne, Noten und Simulationseingaben. Verwaltet keine dieser Studiendaten als bloße Felder. | FUN-ACC-01a/b, -07–11a; UC-01–03 |
| `E-Mail-Adresse` | Wertobjekt oder Entität | Repräsentiert Adresse, Typ (institutionell/sekundär) und Bestätigungszustand; bestätigt wird per jeweiligem Postfach. Nur bestätigte Adressen können unter den übrigen Login-Regeln als Anmeldename dienen. | FUN-ACC-01, -01c, -02, -03, -03a |
| `Sitzung` | Laufzeit-/Sicherheitsobjekt | Repräsentiert authentifizierten Zustand eines Kontos. Wird bei Abmeldung, Zeitablauf, Sperrung, Löschung oder erfolgreichem Passwort-Reset ungültig. Konkrete Token-/Cookie-Technik ist nicht festgelegt. | FUN-ACC-05; NFR-SEC-03b–03g |
| `Rollenbindung` / Rolle | Autorisierungskonzept | Unterscheidet gewöhnliche Nutzer, Moderatoren und Administratoren, um die ausdrücklich genannten Aktionen zu autorisieren. Rollen sind kein Profilstatus. Die konkrete Datenstruktur für Mehrfachrollen ist nicht vorgegeben. | SRS 2.3; NFR-SEC-03a |
| `Kurs` | Referenzierte Domänenklasse | Identifiziert den Kurs, den eine Person in ihrem Profil selbst auswählt. Der Kurs muss durch einen gemeinsamen Studienplan repräsentiert sein; die Auswahl dient als Peer-Mitgliedschaft ohne externe Prüfung. | FUN-ACC-11, -11a; FUN-PEER-01 |
| `Studienprogramm` | Referenzierte Domänenklasse | Bezug für Registrierung und initialen gemeinsamen Plan. Nicht gleichbedeutend mit `Kurs`; genaue fachliche Struktur zwischen Programm und Kurs ist noch zu präzisieren. | FUN-ACC-01b; FUN-MOD-01, -03; Glossar |
| `Profilstatus` | Enum/Wert | Optionaler Status: Erstsemester, fortgeschritten oder Alumni. Höchstens ein Wert; wird neben Kommentaren angezeigt und hat keine Berechtigungswirkung. | FUN-ACC-07, -08, -08a |
| `Beitrag` | externe Entität im Gesamtsystem | Verfasste Kommentare/Tipps sind Autor-Konto zugeordnet, solange dieses existiert; Autorbezug und Inhalt bleiben bei Kontolöschung erhalten. Nicht in `Konto` einbetten. | FUN-ACC-10b; FUN-PEER-14; UC-03 |
| `Bewertung` | externe Entität im Gesamtsystem | Verfasste Ratingdaten bleiben bei Kontolöschung erhalten; bei Sperrung verborgen und nicht in Aggregaten. Nicht mit Beitrag oder Konto verschmelzen. | FUN-ACC-10c; FUN-MDR-07a–07d |
| `Privater Studienplan`, `Note`, `Simulationseingabe` | externe Entitäten im Gesamtsystem | Gehören dem Konto bzw. einem privaten Plan. Werden bei Löschung der privaten Account- und Studiendaten entfernt. Owner-only-Zugriff. | FUN-ACC-09, -10a; FUN-MOD-16d/e; FUN-GRD-09 |
| `Verifikations-/Resetvorgang` | Use-Case-/Schnittstellenkonzept | Registrierungsbestätigung und Passwortwiederherstellung über E-Mail. Persistente Tokenklassen sind nicht durch das SRS festgelegt und daher nicht zwingend Teil des fachlichen Klassenmodells. | FUN-ACC-02, -06; DEP-01; UC-01/02 |

## 3. Verantwortlichkeiten nach Analyseobjekt

### `Konto`

- Initiale Registrierung mit institutioneller Adresse, Vorname und Studienprogramm; keine Matrikelnummer erfassen.
- Bestätigte institutionelle oder sekundäre E-Mail-Adresse als Login-ID in Kombination mit Passwort zulassen, vorbehaltlich Sperrstatus.
- Optionale sekundäre E-Mail-Adresse hinzufügen und deren unabhängige Bestätigung verwalten.
- Kurs und optionalen Profilstatus im Profil speichern.
- Besitzbeziehungen zu privaten Daten ausdrücken und Eigentümerzugriff begrenzen.
- Kontolöschung einleiten bzw. durch Administratoraktion zulassen; private Account-/Studiendaten löschen, Beiträge und Bewertungen erhalten.

### `Sitzung` / Authentifizierungsverantwortung

- Nur bei gültigen Zugangsdaten und zulässigem Kontostatus eine Sitzung herstellen.
- Aktuelle Sitzung bei Abmeldung beenden.
- Sitzungen nach 30 Minuten Inaktivität und spätestens 8 Stunden nach erfolgreicher Anmeldung invalidieren.
- Sämtliche Sitzungen eines Kontos bei Sperrung, Löschung oder erfolgreich abgeschlossenem Passwort-Reset invalidieren.
- E-Mail-Zustellung, Passwort-Hashverfahren und Sessionmechanismus sind externe bzw. technische Realisierungsentscheidungen, soweit das SRS diese nicht näher spezifiziert.

### `Rollenbindung` / Autorisierungsverantwortung

- Die Aktionsrechte aus Abschnitt 2.3 / FUN-MDR / FUN-MOD gewähren.
- Admin- und Moderatorstatus nicht als allgemeine Einsicht in private Daten auslegen.
- Konto- und Rollenaktionen serverseitig prüfen; direkte Datenbank-, Export- und Backuprechte sind davon getrennt.

### `Kurs` und `Studienprogramm`

- `Kurs` ist die selbst deklarierte Mitgliedschaft für Peer-Zugriff; keine externe Immatrikulationsprüfung.
- `Studienprogramm` ist Registrierungsangabe und Einheit des gemeinsamen Studienplans.
- Die SRS-Verknüpfung zwischen Programm, Kurs und möglicherweise mehreren Kursangeboten ist nicht vollständig festgelegt; siehe offene Punkte.

## 4. Beziehungen und Multiplizitäten

Multiplizitäten kennzeichnen den fachlich aus den Regeln abgeleiteten Stand. Bei nicht festgelegten Details steht ausdrücklich „offen“.

| Beziehung | Multiplizität (Analyse) | Begründung / Einschränkung |
|---|---|---|
| `Konto` — `E-Mail-Adresse` | Ein Konto besitzt 1 institutionelle Adresse und 0..1 sekundäre Adresse; jede Adresse gehört höchstens 1 Konto. | Registrierung verlangt institutionelle Adresse, sekundäre ist optional. Ob dieselbe Adresse global kontoübergreifend eindeutig sein muss, steht nicht explizit im SRS. (FUN-ACC-01, -03) |
| `Konto` — `Sitzung` | Konto 1 — 0..* Sitzungen; jede Sitzung gehört genau 1 Konto. | Session-Invalidierung wird kontoübergreifend ausgelöst; gleichzeitige Sessions sind nicht untersagt. (NFR-SEC-03b–03g) |
| `Konto` — `Rollenbindung` | Konto 1 — 1 Standardrolle „gewöhnlicher Nutzer“ und 0..* zusätzliche privilegierte Rollen/Aktionszuweisungen; genaue Mehrfachrollen-Semantik offen. | Gewöhnliche Nutzer haben gleiche Rechte; Moderator und Administrator werden als getrennte Akteurs-/Berechtigungsklassen beschrieben. Nicht geregelt ist, ob ein Konto beide privilegierten Rollen zugleich innehaben kann. (Abschnitt 2.3, FUN-MDR-03) |
| `Konto` — `Profilstatus` | Konto 1 — 0..1 Profilstatus; jeder Statuswert ist einer zulässigen Enum-Ausprägung zugeordnet. | Höchstens ein freiwillig ausgewählter Wert. (FUN-ACC-08) |
| `Konto` — `Kurs` (Profilwahl) | Konto 1 — 1 ausgewählter Kurs ab Nutzung des Peer-Zugriffs; Kurs 0..* auswählende Konten. | Registrierung erfordert Studienprogramm, Auswahl des Kurses erfolgt im Profil; UC-09 setzt Kurswahl zum Lesen voraus. Für Konten, die keine Peer-Funktion nutzen, ist Zeitpunkt/Pflicht zur Kurswahl offen. (FUN-ACC-11; UC-09) |
| `Konto` — `Studienprogramm` (Registrierungsangabe) | Jedes neu registrierte Konto muss bei Registrierung genau 1 Studienprogramm angeben; spätere Änderung/Mehrfachzuordnung ist offen. | Erforderliche Registrierungsangabe; nicht automatisch mit der Profilwahl `Kurs` gleichsetzen. (FUN-ACC-01b, UC-01) |
| `Studienprogramm` — `gemeinsamer Studienplan` | Studienprogramm 0..1 initialer gemeinsamer Plan; jeder Plan gehört genau 1 Studienprogramm. | SRS beschreibt „a shared plan per study programme“ und Erweiterbarkeit für neue Programme. Die Kardinalität folgt diesem Wortlaut. (Abschnitt 4.2, FUN-MOD-01, -03) |
| `Studienprogramm` — `Kurs` | Offen; mindestens die für Kurswahl verfügbaren Kurse müssen durch gemeinsame Pläne repräsentiert sein. | Das SRS sagt, verfügbare Kursoptionen kommen aus gemeinsamen Studienplänen, spezifiziert aber nicht, ob ein Programm genau einen oder mehrere Kurse umfasst. (DEP-02, FUN-ACC-11) |
| `Konto` — private Studienpläne | Konto 1 — 0..2 private Pläne; jeder private Plan gehört genau 1 Konto. | Höchstens zwei Planobjekte pro Konto, unabhängig davon, ob manuell, aus Shared Plan kopiert oder per PDF/CSV importiert. (FUN-MOD-16a) |
| `Konto` — `Beitrag` | Konto 1 — 0..* Beiträge während Kontobestehen; Beitrag 0..1 aktuelles Autor-Konto. | FUN-PEER-14 verknüpft Beitrag mit Konto, solange das Konto existiert; nach Löschung bleibt Beitrag erhalten, ohne dass ein lebendes Konto erforderlich ist. Originale Kurs-/Beitragskontexte bleiben bei Kurswechsel erhalten. (FUN-ACC-10b, FUN-MOD-16c) |
| `Konto` — `Bewertung` | Konto 1 — 0..* Bewertungen während Kontobestehen; Bewertung 0..1 aktuelles Autor-Konto. | Bewertungen werden bei Löschung erhalten; während Sperrung verborgen und aus Aggregaten ausgeschlossen. (FUN-ACC-10c, FUN-MDR-07a/b) |
| `Konto` — `Bericht` | Konto 1 — 0..* eingereichte Berichte; Bericht genau 1 meldender Urheber, nach dem vorliegenden SRS. | Nutzer können Beiträge, Plan- und Handbuchfehler melden; Meldungen werden Moderatoren verfügbar. Berichts-Löschung/Aufbewahrung nicht beschrieben. (FUN-MDR-04–04c) |
| `Moderator` — `Bericht` (Prüfung) | Moderator 0..* — 0..* Berichte; Prüfbeziehung mit Rolle/Aktion. | Keine Vorgabe zu exklusiver Zuweisung oder Anzahl prüfender Moderatoren. Ein Moderator kann Berichte prüfen. (FUN-MDR-05, UC-11) |
| `Moderator` — `Konto` (Sperraktion) | 0..* Moderatoren können 0..* Konten sperren/wiederherstellen; jede Aktion muss berechtigt sein. | Kein fester Eigentümer/einzelner Moderator pro gesperrtem Konto spezifiziert. (FUN-MDR-06, -06a) |
| `Administrator` — `Konto` / Moderatorenrolle | Administrator kann 0..* Kontenaktionen ausführen und 0..* Moderatorrollen zuweisen. | Aktionsbezogene Administration; keine pauschale Privateinsicht. (Abschnitt 2.3, FUN-MDR-03, -08, -08a) |

## 5. Fachliche Constraints und Invarianten

### Identität und Anmeldung

1. Institutionelle E-Mail-Adresse, Vorname und Studienprogramm sind Registrierungsangaben; Matrikelnummer wird nicht erhoben. (FUN-ACC-01, -01a, -01b, -01e)
2. Für Anmeldung wird ein bestätigtes E-Mail-Postfach plus Kontopasswort benötigt. Institutionelle und sekundäre Adresse bestätigen sich jeweils über ihr eigenes Postfach. (FUN-ACC-01c, -02, -03a)
3. Sekundäre E-Mail-Adresse optional; Sign-in über sie erst nach eigener Bestätigung.
4. Gesperrtes Konto kann sich auch mit bestätigter Adresse nicht anmelden; Passwort-Reset hebt Sperrung nicht auf. (FUN-MDR-06b/c; UC-02)
5. Passwörter dürfen nur als Passwort-Hash mit gesondertem zufälligem Salt gespeichert sein. (NFR-SEC-02a)

### Profil und Zugriff

6. Gewöhnliche Berechtigungen hängen nicht vom Status Erstsemester/fortgeschritten/Alumni ab; maximal ein Profilstatus. (FUN-ACC-07/-08)
7. Kursmitgliedschaft ist selbst deklariert und ohne unabhängige Einschreibungsprüfung. (FUN-ACC-11a)
8. Private Accountdaten, Noten, Simulationen und private Pläne sind ausschließlich dem Eigentümerkonto zugänglich – auch gegenüber Administratoren und Moderatoren. (FUN-ACC-09, CON-02, NFR-SEC-03h)
9. Peer-Zugriff folgt einer gesonderten Kursregel. Das Recht, Inhalte zu moderieren oder Berichte zu prüfen, darf nicht als Recht zum Lesen privater Kontodaten interpretiert werden. (FUN-PEER-01, Abschnitt 2.3)
10. Admin-/Moderatorrechte sind auf die in Abschnitt 2.3 und den zugehörigen Anforderungen benannten Aktionen begrenzt; diese Rollen vermitteln keine direkten Datenbank-, Export- oder Backuprechte. (NFR-SEC-02/-03a)

### Sitzungen und Lebenszyklus

11. Abmeldung invalidiert aktuelle Sitzung; 30 Minuten ohne authentifizierte Anfrage und 8 Stunden absolute Laufzeit beenden eine Sitzung. (NFR-SEC-03b–03d)
12. Sperrung, Löschung und erfolgreich abgeschlossener Passwort-Reset invalidieren alle Sitzungen des betroffenen Kontos. (NFR-SEC-03e–03g)
13. Sperrung bleibt bestehen bis Moderator sie aufhebt. Währenddessen Beiträge und Bewertungen verstecken und Bewertungen aus Aggregaten ausschließen; Wiederherstellung hebt nur diese Sperrwirkung auf. (FUN-MDR-06b, -07–07d)
14. Kontolöschung entfernt private Account- und Studiendaten, lässt aber geschriebene Beiträge und abgegebene Bewertungen bestehen. Eine lebende Autor-Konto-Beziehung kann danach nicht vorausgesetzt werden. (FUN-ACC-10a–10c)
15. Der Accountbesitzer kann bei Änderung der Profilkurswahl seinen Kurs ersetzen; Beiträge behalten ursprünglichen Kurs-/Beitragskontext, private Pläne und bereits gespeicherte Noten bleiben mit ihren bisherigen Planbeziehungen erhalten. (FUN-MOD-16b–16e)

## 6. Offene Schnittstellen und Klärungspunkte

1. **Eindeutigkeit der E-Mail-Adressen:** Ist jede institutionelle und sekundäre Adresse global eindeutig, und darf dieselbe Adresse nicht in mehreren Konten vorkommen? SRS legt das nicht ausdrücklich fest.
2. **Adresswechsel und Entfernen:** Wie werden institutionelle oder sekundäre Adresse geändert/entfernt? Gibt es mehr als eine sekundäre Adresse? Der derzeitige Scope nennt eine optionale sekundäre Adresse, aber keine Änderungs-/Entfernungsregeln.
3. **Kurs-/Programmstruktur:** Kann ein Studienprogramm mehrere Kurse repräsentieren? Welche genaue Verknüpfung ermöglicht die Kursoptionen aus Shared Plans? SRS differenziert Kurs und Studienprogramm, definiert ihre Kardinalität jedoch nicht.
4. **Kurswahl-Zeitpunkt:** FUN-ACC-11 ermöglicht die Profilwahl, während UC-09 sie als Vorbedingung für Peer-Zugriff aufführt. Ist die Wahl bei Registrierung erforderlich oder erst vor Peer-Nutzung?
5. **Rollenmodell:** Kann ein Konto Moderator und Administrator zugleich sein? Gibt es mehrere Administratoren bzw. Rollenentzug? SRS spezifiziert Zuweisung von Moderatoren, aber nicht den vollständigen Lebenszyklus der Rollen.
6. **Suspendierungsakteur/Begründung:** Sind Moderatoren befugt, eigene Konten bzw. Administratoren zu sperren? Werden Grund, Zeitpunkt und ausführender Moderator protokolliert? Nicht spezifiziert.
7. **Soft-/Hard-Delete und Anonymisierung:** Wie werden erhaltene Beiträge/Bewertungen nach Kontolöschung dem Autor zugeordnet oder anonymisiert? SRS sagt, Inhalte bleiben erhalten und FUN-PEER-14 gilt, solange das Konto existiert, spezifiziert aber die Anzeige nach Löschung nicht.
8. **Meldungs- und Audit-Aufbewahrung:** Aufbewahrungsdauer und Zugriff auf Moderationsmeldungen, Sperrhistorie sowie Adminaktionen fehlen.
9. **Registrierungskollisionen/Fehlerfälle:** Verhalten bei doppelten Adressen, abgelaufenen/mehrfach verwendeten Verifikationslinks, nicht zugestellter Mail oder konkurrierenden Änderungen ist offen; E-Mail-Zustellung ist Abhängigkeit DEP-01.
10. **Externe Schnittstellen:** E-Mail-Anbieter, API-Vertrag für Authentifizierung, Token-/Sessiontransport, Sperr- und Rollenprüfung bei API-Aufrufen sowie konkrete Fehlercodes sind nicht spezifiziert. Die Website und API müssen dieselben Berechtigungen anwenden (NFR-SEC-03, NFR-SQA-10–10b).
11. **Datenschutz / Datenaufbewahrung:** Export, Auskunft, Aufbewahrung/Entfernung sonstiger personenbezogener Daten und Behandlung nicht mehr zuordenbarer Altbeiträge sind im Account-Scope nicht ausformuliert.
12. **Passwort-Policy und Wiederherstellungsdetails:** Länge/Komplexität, Rate-Limiting, Ablauf von Reset-Links und ob eine sekundäre Adresse als Wiederherstellungsziel zulässig ist, bleiben offen.

## 7. Kurzer Access-Path-Check

Beispielhafte Zugriffspfade zur Überprüfung der Objektbeziehungen und Autorisierung:

- **Privater Notenzugriff:** `Anfrage → authentifizierte Sitzung → Konto → privater Studienplan → Note`. Jede Anfrage muss die Gleichheit `Sitzung.Konto = Eigentümerkonto des privaten Plans/der Note` serverseitig prüfen. Ein Moderator oder Administrator erhält hier keine Ausnahme (FUN-ACC-09, NFR-SEC-03h).
- **Peer-Lesen:** `Anfrage → Sitzung → Konto → gewählter Kurs → Kurskontext des Beitrags/der Aggregate`. Zulässig nur bei passender Kurszuordnung und sonstigen Sichtbarkeitsregeln; Status/Profilrolle ersetzt Kursprüfung nicht (FUN-ACC-11a, FUN-PEER-01, FUN-MDR-07).
- **Moderation:** `Sitzung → Konto mit Moderatorrolle → Bericht → gemeldeter Beitrag`. Moderationspfad berechtigt zur Prüfung bzw. Entfernung bestätigter Verstöße; er darf nicht über `Beitrag.Autor → Konto` in private Pläne/Noten navigieren. (Abschnitt 2.3, FUN-MDR-04c/-05a, NFR-SEC-03h)
- **Admin-Aktion:** `Sitzung → Konto mit Administratorrolle → konkrete autorisierte Aktion` wie Moderatorzuweisung, Kontolöschung, Resetinitiierung oder Shared-Plan-Prüfung. Aktion wird einzeln geprüft; direkte Speicherzugriffe und private Studiendaten bleiben gesperrt. (Abschnitt 2.3, NFR-SEC-02/-03a/-03h)
- **Beitrag nach Kontolöschung:** `Beitrag` bleibt bestehen, aber sein Autor-Konto kann fehlen. Jeder Zugriff/Anzeige darf daher nicht die Existenz eines Kontos voraussetzen; die erforderliche Darstellungsform ist offen. (FUN-ACC-10b, FUN-PEER-14)

**Kurzbefund:** Die zentralen Zugriffspfade sind mit einer Konto-gebundenen Sitzung und expliziten Eigentümer-/Kurs-/Rollenprüfungen konsistent. Kritischer Modellierungsfehler wäre ein allgemeiner „Admin darf alles“-Pfad oder die Verwendung des Profilstatus als Rolle. Owner-only-Zugriff und Peer-Kurszugriff sind voneinander unabhängige Prüfungen.

## 8. Quellenbasis

- *Software Requirements Specification for DHBW Compass App*, Version 1.0 – Approved, 1. Dezember 2026: Abschnitte 2.3, 2.5, 2.7, 4.1, 4.4, 4.5, 5.3, Appendix A und Appendix B (UC-01 bis UC-03, UC-09, UC-11 bis UC-13).
- *Software Engineering – Program Design Part I*, Abschnitt 2.8: Object-Oriented Analysis – erwartete Analyseartefakte umfassen Klassenlisten, Verantwortlichkeiten und Beziehungen.
