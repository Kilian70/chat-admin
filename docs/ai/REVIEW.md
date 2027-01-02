# Review: aktive Prüfziele – 02.01.2027

Status: am 02.01.2027 nach ausdrücklicher Nutzerfreigabe für Commit und Push auf GitHub übernommen. Kein Release oder Deployment. Die folgenden lokalen Prüfergebnisse stammen aus der Vorbereitung vor der Veröffentlichung.

## Umfang und Quellen

- Ausgangspunkt: [Kilian70/chat-admin / main / 12cbc5da41e9cd342934c1d77b32e796e50b224e](https://github.com/Kilian70/chat-admin/tree/12cbc5da41e9cd342934c1d77b32e796e50b224e).
- Vorab-Nachweis im Chat: Projektanweisungen, vorhandene Zielkonfiguration und betroffene Workflows gelesen; aktive 1.18-Ziele entfernen, 1.19.6 ergänzen, bestehende Daten und Zeitpläne erhalten.
- Gelesen am 02.01.2027: AGENTS.md, CLAUDE.md, docs/ai/REGELN.md, PROJEKT.md und AKTUALISIERUNG.md am obigen Modulstand. Zentrale Versionsvorgabe mit humhub-ai-dev `65f7727d268878e1878d344604fcb6952a25b448` abgeglichen; keine vollständige Regelsynchronisierung beauftragt.
- [HumHub v1.19.6](https://github.com/humhub/humhub/tree/52e49dbab8b0bffd2c32f33b68967f446381e1ee): Tag auf `52e49dbab8b0bffd2c32f33b68967f446381e1ee` verifiziert; Kern-CLAUDE.md, module-development.md, Migration Guide 1.19 und composer.json gelesen. PHP-Anforderung >=8.2; keine neue Laufzeit-API eingeführt. Offizielles Calendar-Beispiel: module.json von `9d2a8b5da62e34a4ca2495edc6b1f6eb40e4a904`, Mindestversion 1.19.

## Vorbereitung

- `.humhub-ai.json`: vorher 1.18.9, 1.19.6; nachher 1.19.6. Vorhandene 1.19-Ziele und Herkunft des Regelpakets bleiben erhalten.
- `.github/workflows/runtime-tests.yml`: 1 1.18-Kombinationen entfernt; 1 1.19.6-Kombinationen am festgelegten Kern-Commit ergänzt. Bestehende nicht betroffene Matrixeinträge und Testschritte erhalten.
- Projekthinweise zum aktiven Umfang klargestellt. Historische Belege, Modulmetadaten und Laufzeitdateien bleiben erhalten.
- DP-01 bis DP-11 und DP-13: kein geänderter Datenfluss, keine geänderten Rechte, Speicherfristen oder Dienste; fachliche Modulprüfungen damit nicht abgeschlossen. DP-12: keine Produktionsdaten, Testkonten oder Zugangsdaten verwendet.

## Prüfstand

Lokale statische Prüfung bestanden: JSON-Ziele und unveränderte übrige Konfiguration; YAML-Struktur und ausschliesslich beauftragte Matrixänderungen; unveränderte Ereignisse, Branchfilter und Zeitpläne in den geänderten Workflows; Quell-Dateien gegen GitHub-Blob-Hashes verifiziert; Patch auf einer frischen Dateikopie erfolgreich angewendet und bytegleich mit der Vorbereitung verglichen. Diese Prüfungen bestätigen die Konfigurationsänderung, keine Laufzeitkompatibilität. Keine manuellen GitHub-Actions-Läufe ausgelöst. Durch die Veröffentlichung automatisch ausgelöste Prüfungen sind gesondert auszuwerten. Neue PHP-/HumHub-Funktionstests, Installation, Migrationen, Browser- und Rollenprüfungen in diesem Auftrag nicht ausgeführt. Frühere grüne Läufe sind keine Prüfung dieser vorbereiteten Konfiguration.

Nach Veröffentlichung die vorhandenen Prüfungen mit ihren unveränderten Zeitplänen auswerten. Ein grüner API- oder Syntaxcheck bestätigt keine vollständige Kompatibilität.

---

# Review zur aktuellen Änderung

Status: noch nicht geprüft. Für jede Änderung neu ausfüllen.

## Vorab gelieferter Quellen- und Verständnisnachweis

Bei beauftragten Codeänderungen den vor der ersten Codeänderung im Chat
gelieferten Nachweis hier festhalten oder auf die Nachricht verweisen:

- Auftrag, Modulstand und HumHub-Zielstände:
- Tatsächlich gelesene Quellen mit Link/Pfad, Ref, Datum und ihrer Bedeutung:
- Verstandener Ablauf, geplante Änderung und genutzte HumHub-Schnittstellen:
- Risiken und vorgesehene Tests:
- Offene Punkte und gegebenenfalls ergänzter Nachweis bei geändertem Umfang:

Ein nachträglicher Eintrag belegt nicht, dass der Nachweis vorab geliefert wurde.
Bei „Nur prüfen“ den Nachweis und Befund im Chat liefern; diese Datei nicht ändern.

## Änderung

- Auftrag und erwartetes Verhalten:
- Betroffene Dateien und Auswirkungen:
- Verwendete HumHub-Klassen und Gründe für etwaige Yii-Basisklassen:
- Gelesene Quellen mit Zielversion, Commit und Datum:
- Zentraler Regel-Commit und bearbeitete Änderungskennungen aus changes.json:
- Status je Kennung, konkreter Modul-Commit und Testbeleg; offene Tests beibehalten:

## Kompatibilitätsbefunde bei Versionsprüfungen

Nach `PRUEFUNG.md` bestätigte Probleme, mögliche Risiken und freiwillige
Verbesserungen getrennt aufführen. Bei einer reinen Prüfung den Bericht in der
Antwort liefern; diese Datei nur im beauftragten Korrekturmodus aktualisieren.

| Einstufung | Zielversion | Datei:Zeile / Modul-Commit | Auswirkung | Offizielle Quelle / Kern-Commit | Beleg oder fehlender Test |
|---|---|---|---|---|---|

- Einschätzung je Zielversion und aktueller Release-Status:
- Bei 1.19: tatsächlicher Patchstand und Kern-Commit; Ergebnis der für das Modul
  relevanten 1.19.6-Prüfungen und früheren Regressionen aus `PRUEFUNG.md`:
- 1.19.6-Advisories: Betroffenheit des tatsächlichen Kerns, modulbezogene
  Fundstellen, nötiges Kernupdate und offene Tests getrennt festhalten:
- Herkunft/Ref der Entwickler-Testquellen, da Release-Pakete keine Kern-Testsuiten enthalten:
- Vue: nötige Anpassungen an Kern-Komponenten versus freiwillige Verbesserungen:
- Getrennte Entwicklungslinie für inkompatible Änderungen, falls erforderlich:

## Prüfergebnisse

| Prüfung | Ergebnis | Beleg / genaue Umgebung |
|---|---|---|
| Basisprüfung und PHP-Syntax | Nicht ausgeführt | |
| Berechtigungen und fremde Objekt-IDs | Nicht ausgeführt | |
| Admin-Routen direkt als Gast/Mitglied/delegierte Rolle/Admin; wirksame ACL und Elternverhalten | Nicht ausgeführt | |
| Fachliche Modellwahl und Content-/Container-Lebenszyklus | Nicht ausgeführt | |
| Webhook-Ausnahmen: Absenderprüfung, ungültige Requests und Wiederholungen | Nicht ausgeführt | |
| Zugriff aus anderem Space / als Gast | Nicht ausgeführt | |
| CSRF, Eingaben, Ausgabe, Uploads | Nicht ausgeführt | |
| Neuinstallation und Update mit Daten | Nicht ausgeführt | |
| HumHub-Runtime je unterstützter Version | Nicht ausgeführt | |
| 1.19.6: Sicherheits-/Datei-/Sichtbarkeits-/Identitäts-/Dialog-Regressionen nach tatsächlicher Nutzung | Nicht ausgeführt | Advisory-Bewertung und konkreten Kernstand angeben |
| 1.19.5-Regressionen (soweit verwendet): Auth, Aktivierungsstatus, Benachrichtigungen, Dateien, Regex-Assertions | Nicht ausgeführt | Tatsächlichen Patchstand, Testfälle und fehlende Dienste angeben |
| Weitere projektspezifische Tests | Nicht ausgeführt | |

## Barrierefreiheit der betroffenen Oberfläche

Ziel: WCAG 2.2 A und AA; Umfang und relevante Kriterien nach `PRUEFUNG.md` nennen.
Bei fehlender eigener Oberfläche „nicht zutreffend“ mit Modulstellen begründen.

- Geprüfte Ansichten, Aufgaben, Rollen und UI-Zustände:
- HumHub-/Modul-Commit, Theme, Browser, Hilfsmittel und deren Versionen:

| Prüfung | Ergebnis | Beleg / UI-Zustand / offene Punkte |
|---|---|---|
| Automatische DOM-/Accessibility-Prüfung | Nicht ausgeführt | |
| Manuelle Tastaturbedienung, Fokus und Dialoge | Nicht ausgeführt | |
| Labels, Formulare und Fehlermeldungen mit Screenreader | Nicht ausgeführt | |
| PJAX-/Vue-Updates, Zustände und Statusmeldungen | Nicht ausgeführt | |
| Kontrast, Textvergrösserung und Reflow | Nicht ausgeführt | |
| Weitere für das Modul relevante WCAG-Kriterien | Nicht ausgeführt | |

Barrieren mit Datei:Zeile, UI-Zustand, blockierter Aufgabe und WCAG-Kriterium
aufführen. Automatische Befunde, manuell bestätigte Barrieren und offene Tests
trennen. Ein grüner Syntax-/Basischeck oder ein Accessibility-Scan bestätigt
keine vollständige Barrierefreiheit oder WCAG-Konformität.

## PHP-Kompatibilität je Kombination

Für jedes tatsächlich geprüfte Paar eine eigene Zeile führen. Die folgende
Zeile ist ein vorgesehenes Prüfziel, kein Testergebnis. Frühere zugesagte
Kombinationen ergänzen; ein Develop-Ergebnis gesondert ausweisen.

| HumHub-Version / Kern-Commit | PHP-Patchversion / SAPI | Datenbank / Modul-Commit | Syntax | Abhängigkeiten / Plattform | Funktionstests inkl. Installation/Update | Warnungen / Deprecations | Datum / Beleg / offene Punkte |
|---|---|---|---|---|---|---|---|
| 1.19.6 / noch nicht verifiziert | 8.5.x / noch nicht ermittelt | Noch nicht ermittelt | Nicht ausgeführt | Nicht ausgeführt | Nicht ausgeführt | Nicht geprüft | |

Web und CLI/Cron/Queue berücksichtigen, soweit genutzt. Nur konfigurierte,
übersprungene oder unter einer anderen PHP-Version ausgeführte Jobs nicht als
bestanden werten. Eine Syntaxprüfung oder ein grüner Gesamtstatus bestätigt
keine PHP-8.5-Funktionstests. Verbleibende Meldungen nach Modul, Kern,
Abhängigkeit und Testwerkzeug einordnen; Umfang einer Freigabe benennen.

„Nicht zutreffend“ begründen. Erfolge nur mit tatsächlicher Ausführung eintragen.

## Testanleitung für den Nutzer

Bei Versionsprüfungen höchstens drei konkrete Schritte, Benutzerrolle und erwartetes Ergebnis nennen, auch für
verbotene Zugriffe. Bekannte Fehler und nicht überprüfte Bereiche aufführen.

## Veröffentlichung

- Backup-/Wiederherstellungsplan bei Datenänderungen:
- Menschliche Prüfung: ausstehend.
- Ausdrückliche Freigabe für Commit/Push/Release/Deployment: ausstehend.

## Datenschutz

| ID | Status | Modulstand, Fundstelle, Rolle und Testbeleg | Offene Entscheidung |
|---|---|---|---|
| DP-01 | offen | | |
| DP-02 | offen | | |
| DP-03 | offen | | |
| DP-04 | offen | | |
| DP-05 | offen | | |
| DP-06 | offen | | |
| DP-07 | offen | | |
| DP-08 | offen | | |
| DP-09 | offen | | |
| DP-10 | offen | | |
| DP-11 | offen | | |
| DP-12 | offen | | |
| DP-13 | offen | | |

## Regelabgleich vom 2026-12-24

Gemeinsame Regeldateien und Prüfwerkzeuge mit [66ad0f4f0582500f9da785080c900864d4aa047a](https://github.com/Kilian70/humhub-ai-dev/tree/66ad0f4f0582500f9da785080c900864d4aa047a) abgeglichen. Vorhandene Projektprüfungen bleiben erhalten. Die aufgeführten bisherigen Belege behalten ihren ursprünglichen Prüfstand. Die offenen Änderungskennungen erfordern eine separate modulbezogene Prüfung.

## API-Prüfer-Korrektur und automatische Stable-Prüfung – 31.12.2026

Quellen- und Verständnisnachweis: Projektstand `3cc9a16f205d5750d2d5218baa68f245ce269894`, Modulversion 0.1.5, vorhandene feste API-Ziele 1.18.9 (6a123e22ebd1316641254c92fdea2a79027954fe), 1.19.6 (52e49dbab8b0bffd2c32f33b68967f446381e1ee). Gelesen: Projektanweisungen, Projektkontext, Prüfkonfiguration, vorhandene Workflows, zentrale gemeinsame Regeldateien (identische Blobs bzw. modulspezifische Ergänzungen: docs/ai/AKTUALISIERUNG.md:ce1c6c919912, docs/ai/DATENSCHUTZ.md:eb8dfb7ec3c6, docs/ai/PRUEFUNG.md:70b2ec84a385, docs/ai/REGELN.md:c2f07fdf9510, docs/ai/changes.json:618ada5e23e0), [Core-Modulanleitung develop](https://github.com/humhub/humhub/blob/develop/docs/develop/module-development.md), [1.19.6](https://github.com/humhub/humhub/blob/52e49dbab8b0bffd2c32f33b68967f446381e1ee/docs/develop/module-development.md), 1.19-Migrationsanleitung und Kernanweisungen. [Zentrale PR 5](https://github.com/Kilian70/humhub-ai-dev/pull/5), Merge `4c12cef7261fa9df39a97194519e4b19286abeca`: Test-Doubles als Fallback statt Vorrang vor Modulklassen. Alte Prüferkopie per Git-Blob und Sync-Hash verifiziert; nur korrigierte Einzeldatei und deren Sync-Hash übernehmen, keine vollständige Regelsynchronisation und keine offene Änderungskennung als erledigt markieren. [Workplan PR 2](https://github.com/Kilian70/workplan/pull/2) belegt Release-Resolver und Regressionstests. Zusätzlich Pilot-Skill, README, SKILL-PILOT und Tests sowie zentrale AGENTS.md, README.md, START.md, docs/REGELN.md, QUELLEN.md und VERSIONEN.md am konfigurierten Commit 353b67e65ad5b8ff1f69e4a91d66463baf51150d gelesen. Messenger-Allowlist unverändert.

Neu: wöchentliche und manuell auslösbare Ermittlung des höchsten veröffentlichten stabilen HumHub-Releases ab 1.19.0 ohne Entwürfe, Beta und RC, Auflösung zum exakten Git-Commit und Protokollierung. API-Ziel nur temporär auf dem GitHub-Runner ändern; bestehende feste API-Ziele bleiben erhalten. Der zusätzliche Runtime-Job übernimmt die vorhandenen Testschritte aus .github/workflows/runtime-tests.yml und verwendet nur den ermittelten neuesten Core-Stand (PHP 8.3). Die bisherige Prüfmatrix, ihre Abhängigkeiten und bisherigen Workflows bleiben unverändert; keine Änderung der zugesagten Kompatibilität. Termin Montag 03:42 UTC. Aktivierung des Wochenplans erst nach freigegebenem Merge. Keine Rückfallprüfung auf alten Release bei Fehler und kein automatisches Zusammenführen, Release oder Deployment.

Lokal geprüft: Python-Syntax, Resolver-Regressionstests, YAML-Verarbeitung, Prüfer-SHA-256 und gemeinsame Commit-Weitergabe. Die reale GitHub-Ausführung und die neuen API-Hinweise sind nach Push anhand des konkreten Runs zu verifizieren; lokale PHP-/MAMP-Runtime nicht verfügbar. Keine Änderungen an Modulcode, Rechte-/Datenflüssen, Modulmetadaten, installierten Instanzen, Mindest-/Maximalversion oder zugesagtem Support. DP-01 bis DP-11 nicht unmittelbar berührt; DP-12/13: isolierte synthetische Testdaten, nachvollziehbare Quellen und keine neuen Schreibrechte. Keine Sicherheits-, Datenschutz- oder Barrierefreiheitsfreigabe.
