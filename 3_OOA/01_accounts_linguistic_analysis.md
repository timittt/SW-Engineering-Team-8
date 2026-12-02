# 01 – Linguistische Analyse: Accounts und Berechtigungen

## Zweck und Abgrenzung

Diese Analyse leitet Kandidaten für das fachliche Account-Objektmodell aus dem freigegebenen SRS „DHBW Compass App“, Version 1.0, ab. Schwerpunkt ist Abschnitt 4.1 (Accounts and Permissions); Rollen und Zugriffsregeln werden mit den Abschnitten 2.3, 2.5, 5.3 sowie UC-01 bis UC-03 abgeglichen. Die Ergebnisse sind textuelle Analyse, kein Entwurfs- oder Implementierungsmodell.

> **Quellenhinweis:** Eine frühere Antwort war im verfügbaren Gesprächskontext nicht enthalten. Daher wurde kein Inhalt daraus vorausgesetzt; Widersprüche wurden anhand des SRS v1.0 korrigiert bzw. vermieden.

## 1. Nomen und fachliche Kandidaten

| Nomen / Begriff im SRS | Fachliche Einordnung | Analyseentscheidung |
|---|---|---|
| Konto / Account | Identität und Eigentümer privater Account- und Studiendaten | Zentrale Entitätsklasse `Konto`. Eigentümerbezug für private Daten; Status wie gesperrt muss nachvollziehbar sein. (FUN-ACC-09, FUN-ACC-10a, FUN-MDR-06b) |
| Nutzer / User | Person, die Funktionen ausführt; im System durch ein Konto repräsentiert | Kein zusätzliches `Nutzer`-Objekt neben `Konto` erforderlich, solange keine eigenständigen Personendaten oder Mehrfachkonten gefordert sind. Fachtexte verwenden „Account-Inhaber“ bzw. „Konto“. |
| institutionelle E-Mail-Adresse | verpflichtende, bestätigte Anmeldeadresse | Als E-Mail-Adresse mit Typ/Verwendungszweck und Bestätigungszustand modellieren; Bestätigung erfolgt über das zugehörige Postfach. (FUN-ACC-01, -02) |
| sekundäre E-Mail-Adresse | optionale zusätzliche Anmeldeadresse | Ebenfalls E-Mail-Adresse, aber optional und erst nach eigener Bestätigung für den Login zulässig. Nicht als bloßes Freitext-Attribut ohne Bestätigungszustand behandeln. (FUN-ACC-03, -03a) |
| Vorname / Account-Name | einziger bei Registrierung verlangter Kontoname; für Autorenanzeige | Attribut von `Konto`; kein Benutzername für den Login. Der Login erfolgt über bestätigte E-Mail-Adresse plus Passwort. (FUN-ACC-01a, FUN-ACC-01c, Glossar) |
| Passwort | Zugangsdaten | Als sicher gespeicherter Passwortnachweis (Hash mit eigenem zufälligem Salt) interpretieren, niemals als Klartextattribut. (NFR-SEC-02a) |
| Studienprogramm | Auswahl bei Registrierung und Bezugsgröße eines gemeinsamen Plans | Fachliche Zuordnung/Referenz, nicht mit `Kurs` gleichsetzen: Das SRS definiert Studienprogramm als Einheit für den initialen gemeinsamen Plan, Kurs als Profilwahl unter FUN-ACC-11. (FUN-ACC-01b, Glossar) |
| Kurs | selbst deklarierte Mitgliedschaftsauswahl im Profil | Referenz aus den Kursen, die durch gemeinsame Studienpläne repräsentiert werden. Sie begründet Peer-Zugriff ohne unabhängige Immatrikulationsprüfung. (FUN-ACC-11, -11a; DEP-02) |
| Profilstatus: Erstsemester, fortgeschritten, Alumni | freiwillige Statusangabe | Aufzählungswert, höchstens einer je Konto; keine Unterklassen oder Berechtigungsrollen. Der Status wird bei Kommentaren angezeigt, ändert aber nicht die Berechtigungen gewöhnlicher Nutzer. (FUN-ACC-07, -08, -08a) |
| Sitzung / Session | zeitlich begrenzter authentifizierter Zustand | Eigenständiger Laufzeit-/Persistenzkandidat mit Ablauf und Invalidierung; nicht mit Konto oder Passwort zusammenlegen. (FUN-ACC-05, NFR-SEC-03b–03g) |
| Rolle: gewöhnlicher Nutzer, Moderator, Administrator | Berechtigungsprofil | Autorisierungsmerkmal bzw. Rollenbindung, nicht Subklasse von Konto. Admin-/Moderatorrechte werden aktionsbezogen vergeben; beide Rollen unterliegen weiterhin der Owner-only-Regel für private Daten. (Abschnitt 2.3, NFR-SEC-03a, -03h) |
| Bericht / Meldung | von Nutzern gemeldeter Inhalt bzw. Fehler, den Moderatoren prüfen | In der Account-Analyse nur als Auslöser eines Moderatorzugriffs relevant; bei vollständigem Systemmodell eigener fachlicher Kandidat. (FUN-MDR-04–04c) |
| Beitrag / Bewertung | vom Konto verfasste bzw. abgegebene Inhalte | Kein Bestandteil des Kontos. Separate Objekte mit Autorbezug; Beiträge und Bewertungen bleiben bei Kontolöschung erhalten. (FUN-ACC-10b, -10c; FUN-PEER-14) |
| private Pläne, Noten, Simulationen | persönliche Studiendaten | Keine Attribute von `Konto`; separat modellierte Datenobjekte, die dem Konto gehören und dessen Zugriffsbeschränkung unterliegen. (FUN-ACC-09; UC-03) |

## 2. „Bad Classes“ – verworfene oder anders modellierte Kandidaten

- **`Nutzer` zusätzlich zu `Konto`:** im SRS ist das Konto die persistente Identität und Eigentümerreferenz. Ein separates Personenobjekt wäre derzeit redundant. Nur bei späteren Anforderungen zu mehreren Konten je Person oder externen Identitäten neu bewerten.
- **`Erstsemester`, `Fortgeschritten`, `Alumni` als Klassen/Subklassen:** das SRS verlangt maximal einen freiwilligen Profilstatus und gleiche gewöhnliche Berechtigungen. Daher Enum/Wert, keine Vererbung und keine Autorisierungslogik daraus ableiten.
- **`Administrator` und `Moderator` als Kontotypen/Subklassen:** beide sind Konten mit zusätzlichen, jeweils begrenzten Aktionen. Rollenbindung bzw. Autorisierungsregeln modellieren; der SRS nennt keine abweichende Identität oder Datenstruktur, die Vererbung rechtfertigt.
- **`Berechtigung` als allgemeines Domain-Objekt:** Berechtigungen sind im SRS konkrete Zugriffsregeln/Aktionen. Keine frei konfigurierbare Rechteverwaltung gefordert; daher zunächst Autorisierungsregeln bzw. Rollen-Enum statt generischem Permission-Management.
- **`Anmeldung`, `Registrierung`, `Passwort-Reset` als dauerhafte Fachklassen:** dies sind Abläufe/Use Cases (UC-01, UC-02), nicht notwendigerweise dauerhafte Entitäten. Kurzlebige Verifikations- oder Reset-Tokens wären Implementierungsobjekte, die der SRS nicht spezifiziert.
- **`E-Mail` als Versanddienst im Domänenmodell:** E-Mail-Adresse ist fachlicher Wert; Mailzustellung ist externe Schnittstelle/Abhängigkeit (DEP-01), kein Account-Unterobjekt.
- **`Datenbank`, `Website`, `API`, `System` als Fachklassen:** Infrastruktur bzw. Systemgrenze, nicht fachliche Account-Begriffe.
- **`Studienprogramm` und `Kurs` als Synonyme:** vermeiden. Registrierung erfordert ein Studienprogramm; Peer-Mitgliedschaft wird über die im Profil gewählte Kurszuordnung bestimmt.
- **`Beitrag`, `Bewertung`, `Plan`, `Note` als Account-Attribute:** vermeiden. Diese Objekte haben eigene Lebenszyklen und Beziehungen. Insbesondere Beiträge und Bewertungen überleben eine Kontolöschung, private Account- und Studiendaten dagegen nicht.

## 3. Verben und daraus abgeleitete Verantwortlichkeiten

| Verb / Vorgang aus dem SRS | Verantwortlicher fachlicher Kandidat | Bedeutung für die Analyse |
|---|---|---|
| registrieren, bestätigen | `Konto` und E-Mail-Verifikationsablauf | Pflichtadresse und Vorname erfassen; institutionelles Postfach bestätigen, bevor diese Adresse zum Login berechtigt. |
| anmelden / abmelden | Authentifizierungsdienst + `Sitzung` | Bestätigte Adresse und Passwort prüfen; bei Abmeldung aktuelle Sitzung invalidieren. Suspendierte Konten dürfen sich nicht anmelden. |
| sekundäre Adresse hinzufügen / bestätigen | `Konto` / E-Mail-Adresse | Nur der Inhaber fügt hinzu; eigene Postfachbestätigung vor Login-Nutzung. |
| Passwort zurücksetzen | Kontozugriffsablauf | E-Mail-basierter Reset; nach erfolgreichem Reset alle Sitzungen des Kontos invalidieren. (FUN-ACC-06, NFR-SEC-03g) |
| auswählen (Kurs, Status) | `Konto` bzw. Profil | Kurs ist selbst deklariert; Status höchstens ein Wert und ohne Rechteauswirkung. |
| zugreifen / verweigern | Autorisierungsprüfung | Private Daten immer nur für Eigentümer, auch wenn die anfragende Person Moderator oder Administrator ist. Peer-Zugriff folgt gesondert der Kurswahl. |
| sperren / wiederherstellen | Moderatoraktion auf `Konto` | Sperre verhindert Login, invalidiert alle Sitzungen, blendet Beiträge/Bewertungen aus und entfernt Bewertungen aus Aggregaten; Wiederherstellung hebt nur Sperrwirkungen auf. |
| löschen | Kontoinhaber oder Administrator nach Aktionsrecht | Private Konten- und Studiendaten löschen, Beiträge und Bewertungen erhalten; Sitzungen invalidieren. |
| zuordnen / prüfen / administrieren | Administrator | Moderatorrolle vergeben, Shared-Plan-Import/-Prüfung und Accountadministration nach konkreten Aktionen; keine pauschale Einsicht in private Daten. |

## 4. Attribute-/Rollenentscheidung

### `Konto` – fachlich naheliegende Attribute

- `kontoId` – technische Identität, im SRS nicht als Feld festgelegt; als Modellierungsbedarf gekennzeichnet.
- `vorname` – Pflicht bei Registrierung und Autorenanzeige (FUN-ACC-01a, FUN-PEER-02).
- `passwortHash` und `salt` – konzeptionell erforderlich; die konkrete Speicherstruktur ist Entwurfsfrage (NFR-SEC-02a).
- `status` – z. B. aktiv/gesperrt; Sperrung bleibt bis zur Aufhebung bestehen (FUN-MDR-06b). Gelöschte Konten sind nicht als normaler Status fortzuführen, soweit die Aufbewahrung von Beiträgen davon getrennt wird.
- `profilStatus` – optional, höchstens ein Wert aus Erstsemester/fortgeschritten/Alumni (FUN-ACC-08).
- `gesperrt` bzw. Zustandswert – darf nicht mit Profilstatus oder Rolle verwechselt werden.

### Beziehungen statt verschachtelter Attribute

- Bestätigte E-Mail-Adressen gehören dem Konto zu; die institutionelle Adresse ist Pflicht, die sekundäre optional. Adresse, Adresstyp und Bestätigungszustand sind Kandidaten für eine `E-Mail-Adresse`-Wert-/Entitätsklasse.
- Kursauswahl ist eine Referenz im Profil/Konto, nicht bloßer frei eingegebener Text.
- Private Pläne, Noten, Simulationen, Beiträge und Bewertungen sind referenzierte Objekte mit eigener Verantwortlichkeit.

### Rollenentscheidung

1. **Gewöhnliches Konto:** Standardberechtigungen; der freiwillige Profilstatus verändert sie nicht.
2. **Moderator:** zusätzliche Moderationsaktionen (Berichte prüfen, bestätigte Verstöße entfernen, Konten sperren/wiederherstellen, gemeldete gemeinsame Plandaten korrigieren).
3. **Administrator:** zusätzliche administrative Aktionen (initiale gemeinsame Pläne importieren und prüfen, Moderatoren zuweisen, Konten löschen, Passwort-Reset veranlassen).
4. **Keine implizite Rollenvererbung:** Admin- und Moderatoraktionen sind laut Abschnitt 2.3 explizit aufgelistet; die Rollen erteilen keine direkte Datenbank-/Backup-Berechtigung (NFR-SEC-02) und heben das Eigentümerprinzip nicht auf (NFR-SEC-03h).

## 5. SRS-Stellen für die Weiterarbeit

- Kontoregistrierung und Authentifizierung: FUN-ACC-01 bis FUN-ACC-06, UC-01/UC-02.
- Profil und Besitz: FUN-ACC-07 bis FUN-ACC-11a, UC-03.
- Admin-/Moderationsgrenzen: Abschnitt 2.3, FUN-MDR-03 bis FUN-MDR-08a, FUN-MOD-15.
- Zugriffs- und Sitzungsregeln: CON-01/02, FUN-ACC-09/10a–10c, NFR-SEC-03 bis 03h.
- Fachliche Definitionen: Glossar in Appendix A.
