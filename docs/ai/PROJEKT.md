# Aktive Prüfziele – 02.01.2027

Am 02.01.2027 nach ausdrücklicher Nutzerfreigabe für Commit und Push auf GitHub übernommen. Kein Release oder Deployment.

- Repository: Kilian70/chat-admin, Standardbranch `main`, Ausgangscommit `12cbc5da41e9cd342934c1d77b32e796e50b224e`.
- Aktive konfigurierte API-Ziele nach Freigabe: 1.19.6. Die übrige PHP-Konfiguration bleibt unverändert.
- [HumHub v1.19.6](https://github.com/humhub/humhub/tree/52e49dbab8b0bffd2c32f33b68967f446381e1ee), offizieller Tag am 02.01.2027 verifiziert: `52e49dbab8b0bffd2c32f33b68967f446381e1ee`.
- Keine weitere aktive 1.18-Pflege oder -Prüfung. Ältere Angaben und Testergebnisse unten sind historische Dokumentation; sie reaktivieren keine 1.18-Ziele.
- In `.github/workflows/runtime-tests.yml` 1 1.18-Matrixeinträge entfernt und 1 feste 1.19.6-Kombinationen ergänzt.
- Modulversion, Mindestversion, Abhängigkeiten, bestehende Daten und Zeitpläne bleiben unverändert. Keine neue Kompatibilitätszusage; Funktionstests auf dem geänderten Prüfstand stehen aus.

Quellen- und Verständnisnachweis vor der Änderung im Chat geliefert. Details und Prüfgrenzen siehe REVIEW.md.

---

# Chat-Teilnehmerverwaltung – Projektkontext

Modul-ID: chat-admin. Systemadministratoren verwalten Teilnehmer ihrer eigenen Messenger-Unterhaltungen.

Aktuelle HumHub-/PHP-Installation, Datenbank, Rollen und konkrete Testumgebung vor einem Modultest ermitteln. Relevante Laufzeit-Workflows und vorhandene Tests im Repository prüfen. Lokale Testumgebung gemäss TESTUMGEBUNG.txt verwenden.

## Regelabgleich vom 2026-12-24

- Repository: Kilian70/chat-admin. Modulversion laut module.json: 0.1.5, Mindestversion: 1.18.1.
- Zentraler Regelstand: [66ad0f4f0582500f9da785080c900864d4aa047a](https://github.com/Kilian70/humhub-ai-dev/tree/66ad0f4f0582500f9da785080c900864d4aa047a).
- Bestehende konfigurierte HumHub-Ziele: 1.18.9, 1.19.6. PHP-Syntaxmatrix: 8.2, 8.3.
- Der gemeinsame aktive Prüfstand ist HumHub 1.19.6, PHP 8.5 ist ein zusätzliches vorgesehenes Prüfziel. Abweichende bisherige Prüfziele und modulspezifische Vorgaben bleiben erhalten. Die konkrete Runtime-Matrix wird bei einem beauftragten Modultest anhand der verfügbaren Umgebung ermittelt.
- Der Regelabgleich dokumentiert die übernommenen gemeinsamen Regeln und Prüfwerkzeuge. Die tatsächlichen Modulprüfungen und offenen Änderungskennungen werden mit gesonderten Belegen dokumentiert.
