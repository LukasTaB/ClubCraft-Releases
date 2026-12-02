# ClubCraft – Roadmap

**Statusstand:** Release [v0.5.6](https://github.com/LukasTaB/ClubCraft-Releases/releases/tag/v0.5.6), 02.12.2026.

Die Status beziehen sich auf Funktionen im veröffentlichten Programm. „Teilweise“ bedeutet, dass ein Teil des genannten Umfangs verfügbar ist. Diese Roadmap enthält nur die vorgegebenen Entwicklungsziele; neue Funktionen oder Ziele werden nur nach Freigabe ergänzt. Der Stand wird bei jedem Release abgeglichen.

## Phase 1 – Grundfunktionen

**Höchste Priorität**

- Mandantenfähigkeit — **Umgesetzt:** Mehrere getrennte, verschlüsselte Vereinsbestände pro Profil verwalten und wechseln.
- Mitgliederverwaltung — **Teilweise:** Mitgliederakte, Mitgliedschaftszeiträume, Stichtagsansichten, Beiträge und BLSV-Export sind vorhanden; die PC-VAB-Funktionsabdeckung ist noch nicht vollständig.
- Vereinsstammdaten — **Umgesetzt:** Vereins- und Kontaktdaten, SEPA-Gläubigerdaten sowie Vereinsfarben und Logo pflegen.
- SEPA-Mandatsverwaltung mit optionaler Ablage eingescannter Mitgliedsanträge — **Umgesetzt:** Mandats- und Zahlungsdaten lassen sich pflegen, importieren und für Einzüge prüfen. Gescannte Mitgliedsanträge und Mandate können verschlüsselt in der Mitgliederakte abgelegt werden.
- Mitgliedskonten inklusive Rücklastschriften — **Umgesetzt:** Teil- und Sammelzahlungen lassen sich auf Forderungen eines Mitglieds verteilen. Offene Einzelbeträge und Aufhebungen bleiben zum Stichtag nachvollziehbar. Rücklastschriften sind mit dem exportierten Mitgliedseinzug und gegebenenfalls Gegenbuchungen verknüpft.
- Beitragslauf — **Umgesetzt:** Gebuchte Beiträge für Mitglieder und Sponsoren nach Monat nachsehen und die zugehörigen Sollstellungen und Stornos öffnen.
- Zuverlässige und jederzeit mögliche SEPA-Dateierstellung — **Umgesetzt:** Vereinslastschriften werden als `pain.008.001.08` gespeichert; frühere Dateien lassen sich unverändert erneut speichern. Bankeinreichung und Bankannahme sind damit nicht bestätigt.
- Erweiterte Sponsorenverwaltung inklusive SEPA — **Teilweise:** Sponsorenkonten, Abrechnungen, Zahlungen, Stornos, eigene SEPA-Dateien und die zugehörigen Rücklastschriften sind vorhanden. Beitragslauf und SEPA-Lastschrift bieten eine Auswahl für Mitglieder und Sponsoren.
- Sortierungen, Filter und Selektionen — **Teilweise:** Mitglieder und Sponsoren lassen sich suchen und filtern. Mehrfachauswahl und Sammelaktionen mit Vorschau sind in beiden Listen verfügbar. Der vollständige PC-VAB-Umfang ist offen.
- Import, Export und Massenänderungen — **Teilweise:** CSV-/SST-Importe für Mitglieder und Sponsoren nutzen dieselbe Ansicht. CSV- und Excel-Exporte sowie ausgewählte Sammeländerungen sind vorhanden.
- Datensicherung und Wiederherstellung über Exportdateien — **Umgesetzt:** Versionierte `.clubcraft`-Dateien lassen sich exportieren und wiederherstellen; Dateiverschlüsselung ist optional.

## Phase 2 – Automatisierung und Kommunikation

**Hohe Priorität**

- Formular- und Vorlagengenerator — **Teilweise:** Acht vorhandene LibreOffice- und Fakturama-Layouts lassen sich je Verwendungszweck zuordnen und als Muster-PDF prüfen. Ein allgemeiner Formulargenerator bleibt offen.
- Rechnungserstellung inklusive ZUGFeRD-E-Rechnungen — **Umgesetzt:** Gebuchte Mitglieds- und Sponsorenbeiträge lassen sich mit PDF-Entwurf ausstellen. Mit einem OTT-Layout und lokalem LibreOffice unterstützt der Rechnungslauf außerdem Hybrid-PDFs im Profil ZUGFeRD EN 16931. Die ausgestellten PDF-Dateien aus OTT-Layouts bleiben im Archiv unverändert verfügbar.
- E-Mail-Versand inklusive Rechnungsversand — **Teilweise:** Rechnungs-E-Mails mit PDF-Anhang lassen sich nach Einzel- oder Sammelvorschau und Freigabe per SMTP senden. Sammelversand lässt sich anhalten und fortsetzen. Der Versandverlauf steht bei jeder Rechnung im Archiv. E-Mails für weitere Vereinsabläufe stehen noch aus.
- MCP-Server zur Anbindung von KI-Assistenten an ClubCraft — **Umgesetzt:** Lokalen MCP-Zugriff in ClubCraft ein- und ausschalten. Werkzeuge einzeln oder nach Bereichen freigeben, vollständig aktivieren und für den geöffneten Verein ausführen. Die Freigabe deckt 121 registrierte Anwendungsaktionen von Vereinsverwaltung, Mitgliedern, Sponsoren, Finanzen, Rechnungen, SEPA und Datenverwaltung bis zu Updates ab. Vereinswechsel und Abmeldung beenden den Zugang. Anmelden und Berechtigungen verwalten erfolgt in ClubCraft.

## Phase 3 – Komfort und Sicherheit

- Grafische Statistiken und Auswertungen — **Teilweise:** Spartenstatistiken und offene Kontosalden sind vorhanden; grafische Auswertungen sind offen.
- Mehrbenutzerverwaltung — **Offen:** Es gibt eine lokale Anmeldung, aber noch keine Verwaltung mehrerer Benutzer.
- Benutzerbezogene Änderungsprotokolle — **Teilweise:** Kontobewegungen und Stornos bleiben nachvollziehbar; ein benutzerbezogenes Änderungsprotokoll ist offen.
- Konfigurierbare automatische Datensicherung, beispielsweise auf einem NAS — **Teilweise:** Lokale Rückfallsicherungen vor Updates und Wiederherstellungen sind vorhanden; konfigurierbare Ziele und NAS-Sicherungen sind offen.
- Erweiterung der öffentlichen GitHub-Präsenz mit Screenshots der Software — **Offen.**

## Phase 4 – Spätere Erweiterungen

- Kassenbuch und Umsatzsteuervoranmeldung — **Offen.**
- Druckauswertungen — **Offen.**
- Spendenquittungen — **Offen.**
- Kontakt-, Kurs- und Terminverwaltung — **Offen.**
- Weitere Funktionen aus dem PC-VAB-Leistungsumfang nach Bedarf — **Zurückgestellt:** Aufnahme und Priorisierung erfolgen bei Bedarf.

## Fortlaufend

- Fehlerbehebung und Stabilität — **Laufend.**
- Datenschutz und Datensicherheit — **Laufend:** Die Vereinsdatenbank ist verschlüsselt; Schutz und Datenschutz werden weiter gepflegt.
- Verbesserung der Benutzerfreundlichkeit — **Laufend.**
- Pflege des bestehenden automatischen Update-Systems — **Umgesetzt und laufend gepflegt:** Updates werden signiert und vor der Installation wird eine Datenbanksicherung erstellt.
