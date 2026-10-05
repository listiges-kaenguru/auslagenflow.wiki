# Roadmap

Geplante Funktionen und offene Punkte. Der verbindliche Stand steht in der
[CHANGELOG.md](https://github.com/listiges-kaenguru/AuslagenVerwaltung/blob/main/CHANGELOG.md#offene-punkte--ideen).

## Geplante Funktionen

### E-Mail-Benachrichtigungen

Versand über SMTP, z. B. um den Kassenwart auf neue Einreichungen und Mitglieder auf Rückfragen
hinzuweisen.

## Umgesetzt

- **v3.2.0:** Verlauf je Einreichung mit Rückfragen und Protokoll aller Statusänderungen,
  Ungelesen-Hinweise, einklappbare Einreichungen, Bereiche „Abgeschlossen“ und „Abgebrochen“,
  Ablehnung mit Begründung, breitere Darstellung am Laptop
- **v3.1.1:** Kassenrollen Kassenwart und Vorstand, Status „Erstattung veranlasst“, Einreichungen
  als feste Gruppen mit gespeichertem PDF (siehe [Kassenwart und Vorstand](Kassenwart-und-Vorstand))

## Qualität

- Automatisierte Tests zumindest für die API-Routen
- Ende-zu-Ende-Test auf echtem Webhosting (Apache mit `.htaccess`, nginx-Regeln)
