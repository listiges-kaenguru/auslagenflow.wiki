# Roadmap

Geplante Funktionen und offene Punkte. Der verbindliche Stand steht in der
[CHANGELOG.md](https://github.com/listiges-kaenguru/AuslagenVerwaltung/blob/main/CHANGELOG.md#offene-punkte--ideen).

## Geplante Funktionen

### Weitere Benutzerrollen

Zusätzlich zu Benutzer und Admin:

- **Kassenwart:** sieht eingereichte Auslagen aller Mitglieder als To-do-Liste und kann markieren,
  dass er die Erstattung veranlasst hat. Auf „erstattet“ setzt weiterhin nur der Einreicher selbst,
  sobald das Geld angekommen ist.
- **Vorstand:** sieht eingereichte und erledigte Vorgänge aller Mitglieder nur lesend, ohne
  Änderungen an fremden Auslagen.

Admins sehen weiterhin keine fremden Auslagen.

### Kommentare

Einfache Kommentarfunktion für Auslagen und Einreichungen, damit Kassenwart oder Vorstand
Rückfragen stellen und der Einreicher antworten kann.

### E-Mail-Benachrichtigungen

Versand über SMTP, z. B. um den Kassenwart auf neue Einreichungen hinzuweisen.

## Qualität

- Automatisierte Tests zumindest für die API-Routen
- Ende-zu-Ende-Test auf echtem Webhosting (Apache mit `.htaccess`, nginx-Regeln)
