# Roadmap

Geplante Funktionen und offene Punkte. Der verbindliche Stand steht in der
[CHANGELOG.md](https://github.com/listiges-kaenguru/AuslagenVerwaltung/blob/main/CHANGELOG.md#offene-punkte--ideen).

## Geplante Funktionen

### Kommentare

Einfache Kommentarfunktion für Auslagen und Einreichungen, damit Kassenwart oder Vorstand
Rückfragen stellen und der Einreicher antworten kann. Einreichungen werden seit v3.1.1 als eigener
Datensatz gespeichert; der Vorstand soll dann ebenfalls kommentieren dürfen.

## Umgesetzt

- **v3.1.1:** Kassenrollen Kassenwart und Vorstand, Status „Erstattung veranlasst“, Einreichungen
  als feste Gruppen mit gespeichertem PDF (siehe [Kassenwart und Vorstand](Kassenwart-und-Vorstand))

### E-Mail-Benachrichtigungen

Versand über SMTP, z. B. um den Kassenwart auf neue Einreichungen hinzuweisen.

## Qualität

- Automatisierte Tests zumindest für die API-Routen
- Ende-zu-Ende-Test auf echtem Webhosting (Apache mit `.htaccess`, nginx-Regeln)
