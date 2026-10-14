# Mitwirken

Beiträge jeder Art sind willkommen: Fehlermeldungen, Ideen, Verbesserungen an der Dokumentation
und Code. Die vollständige Anleitung steht in
[CONTRIBUTING.md](https://github.com/listiges-kaenguru/AuslagenVerwaltung/blob/main/CONTRIBUTING.md).

## Fragen und Ideen

- Zuerst in der [Roadmap](Roadmap) und den
  [Issues](https://github.com/listiges-kaenguru/AuslagenVerwaltung/issues) nachsehen – vielleicht
  ist die Idee schon erfasst.
- Neue Funktionen **erst als Issue vorschlagen**, bevor Zeit in Code fließt. So lässt sich klären,
  ob die Idee zum Projekt passt (kleine Vereine, Betrieb per FTP-Upload, keine Abhängigkeiten).

## Fehler melden

Ein gutes [Issue](https://github.com/listiges-kaenguru/AuslagenVerwaltung/issues/new) enthält:

- **Schritte zum Nachstellen**, was erwartet wurde und was stattdessen passiert ist
- App-Version (`sw.js` → `VERSION`), Browser und Gerät
- Server: PHP-Version, MySQL/MariaDB-Version, Apache oder nginx, Hoster
- Fehlermeldungen aus der App, der Browser-Konsole oder dem PHP-Fehlerprotokoll

Bitte **keine echten Daten** posten: keine Passwörter, IBANs, Belege, Datenbank-Zugangsdaten
oder Inhalte von `api/config/config.php`.

## Sicherheitslücken melden

Sicherheitsprobleme **nicht als öffentliches Issue**, sondern vertraulich über GitHub melden:
**Security → [Report a vulnerability](https://github.com/listiges-kaenguru/AuslagenVerwaltung/security/advisories/new)**.
Eine Korrektur wird veröffentlicht, bevor Details öffentlich werden.

## Code beitragen

1. Repository forken, einen Branch vom aktuellen `main` anlegen (z. B. `fehler/beleg-upload`).
2. Änderung klein und auf ein Thema beschränkt umsetzen, Konventionen und Checkliste aus
   [Entwicklung](Entwicklung) beachten.
3. Prüfen: `php -l` bzw. `node --check` auf geänderte Dateien, Abläufe im Browser durchklicken
   (hell/dunkel, schmaler Bildschirm). Lokal genügt `php -S localhost:8000`.
4. Pull Request gegen `main` öffnen, beschreiben **was** und **warum**, Test kurz schildern und
   das Issue verlinken (`Fixes #123`).

Commit-Nachrichten auf Deutsch, gern mit Bereich vorweg, z. B.
`Einreichen: PDF enthält Ort der Stammdaten`. Mit KI-Unterstützung entstandener Code ist
willkommen – wer ihn einreicht, sollte ihn verstanden und geprüft haben.

## Lizenz

Beiträge werden unter der **AGPL-3.0** veröffentlicht, wie das Projekt selbst.
