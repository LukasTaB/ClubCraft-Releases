# ClubCraft – Roadmap

**Statusstand:** Release [v0.5.1](https://github.com/LukasTaB/ClubCraft-Releases/releases/tag/v0.5.1), 30.11.2026.

Die Status beziehen sich auf Funktionen im veröffentlichten Programm. „Teilweise“ bedeutet, dass ein Teil des genannten Umfangs verfügbar ist. Diese Roadmap enthält nur die vorgegebenen Entwicklungsziele; neue Funktionen oder Ziele werden nur nach Freigabe ergänzt. Der Stand wird bei jedem Release abgeglichen.

## Phase 1 – Grundfunktionen

**Höchste Priorität**

- Mandantenfähigkeit — **Umgesetzt:** Mehrere getrennte, verschlüsselte Vereinsbestände pro Profil verwalten und wechseln.
- Mitgliederverwaltung — **Teilweise:** Mitgliederakte, Mitgliedschaftszeiträume, Stichtagsansichten, Beiträge und BLSV-Export sind vorhanden; die PC-VAB-Funktionsabdeckung ist noch nicht vollständig.
- Vereinsstammdaten — **Umgesetzt:** Vereins- und Kontaktdaten, SEPA-Gläubigerdaten sowie Vereinsfarben und Logo pflegen.
- SEPA-Mandatsverwaltung mit optionaler Ablage eingescannter Mitgliedsanträge — **Teilweise:** Mandats- und Zahlungsdaten lassen sich pflegen, importieren und für Einzüge prüfen. Eine Ablage eingescannter Anträge ist offen.
- Mitgliedskonten inklusive Rücklastschriften — **Teilweise:** Konten führen Beiträge, Zahlungen, Korrekturen und begründete Stornos. Ein eigener Rücklastschriftablauf ist offen.
- Zuverlässige und jederzeit mögliche SEPA-Dateierstellung — **Umgesetzt:** Vereinslastschriften werden als `pain.008.001.08` gespeichert; frühere Dateien lassen sich unverändert erneut speichern. Bankeinreichung und Bankannahme sind damit nicht bestätigt.
- Erweiterte Sponsorenverwaltung inklusive SEPA — **Teilweise:** Sponsorenkonten, Abrechnungen, Zahlungen, Stornos, Import und eigene SEPA-Dateien sind vorhanden; die Funktionsabdeckung ist noch nicht vollständig.
- Sortierungen, Filter und Selektionen — **Teilweise:** Mitglieder lassen sich suchen und nach Status und Sparte filtern; Mehrfachauswahl und Sammelaktionen sind verfügbar. Der vollständige PC-VAB-Umfang ist offen.
- Import, Export und Massenänderungen — **Teilweise:** Unterstützte CSV-/SST-Importe, CSV- und Excel-Exporte sowie ausgewählte Sammeländerungen sind vorhanden; der Funktionsumfang ist begrenzt.
- Datensicherung und Wiederherstellung über Exportdateien — **Umgesetzt:** Versionierte `.clubcraft`-Dateien lassen sich exportieren und wiederherstellen; Dateiverschlüsselung ist optional.

## Phase 2 – Automatisierung und Kommunikation

**Hohe Priorität**

- Formular- und Vorlagengenerator — **Offen.**
- Rechnungserstellung inklusive ZUGFeRD-E-Rechnungen — **Teilweise:** Rechnungsbeiträge lassen sich als CSV exportieren; Rechnungserstellung und ZUGFeRD sind offen.
- E-Mail-Versand inklusive Rechnungsversand — **Offen.**
- MCP-Server zur Anbindung von KI-Assistenten an ClubCraft — **Offen.**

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
