# AuslagenFlow

**Von der Auslage bis zur Erstattung.** Bis v3.2.1 hieß die App „VereinsAuslagen“.

Web-App (PWA) für kleine Vereine: Mitglieder erfassen ihre Auslagen mit Belegfoto oder PDF,
reichen sie gesammelt als PDF bei der Kasse ein und sehen jederzeit, was offen, eingereicht oder
erstattet ist. Die Daten liegen zentral in MySQL/MariaDB, jede Person hat ein eigenes Konto.
Läuft auf normalem Shared-Webhosting mit PHP – ohne Build-Schritt, ohne npm oder Composer.

Aktuelle Version: **v3.3.0** · Lizenz: **AGPL-3.0** · Quellcode: [Repository](https://github.com/listiges-kaenguru/auslagenflow)
· Projektseite mit Anleitung und Demo: [auslagenflow.schmaralde.de](https://auslagenflow.schmaralde.de/)

## Für Vereinsmitglieder

- [Erste Schritte](Erste-Schritte) – Anmeldung, App installieren, Überblick
- [Auslagen erfassen und einreichen](Auslagen-erfassen-und-einreichen)
- [Export und Datensicherung](Export-und-Datensicherung)
- [Profil und Anmeldesicherheit](Profil-und-Anmeldesicherheit) – Stammdaten, Passwort, 2FA, Passkeys
- [Häufige Fragen](Haeufige-Fragen)
- [Kassenwart und Vorstand](Kassenwart-und-Vorstand) – eingereichte Auslagen aller Mitglieder

## Für Administratoren und Betreiber

- [Installation](Installation)
- [Administration](Administration) – Benutzer verwalten, Datenbank wechseln
- [Betrieb und Sicherheit](Betrieb-und-Sicherheit)

## Für Entwickler

- [Entwicklung](Entwicklung) – Aufbau, Konventionen, Checkliste, API-Routen
- [Mitwirken](Mitwirken) – Fehler melden, Ideen einbringen, Code beitragen
- [Roadmap](Roadmap) – geplante Funktionen und offene Punkte

## Funktionen auf einen Blick

- Auslagen erfassen (Datum, Händler, Betrag, Notiz, Beleg als Foto oder PDF), Status
  offen → eingereicht → Erstattung veranlasst → erstattet
- Einreichungs-PDF mit Übersicht, Stammdaten und allen Belegen
- Export als CSV, PDF oder ZIP
- Installierbar als App (PWA) mit Update-Hinweis und Versionsanzeige, Hell-/Dunkel-Modus
- Benutzerkonten mit Rollen **Admin** und **Benutzer**, Zwei-Faktor-Anmeldung (TOTP) und Passkeys
- Kassenrollen **Kassenwart** (sieht eingereichte Auslagen aller Mitglieder, setzt „Erstattung
  veranlasst“) und **Vorstand** (liest mit, kann ablehnen)
- Verlauf je Einreichung mit Rückfragen und Protokoll aller Statusänderungen
- Admin-Bereich: Benutzer anlegen, sperren, zurücksetzen, löschen; Datenbank-Verbindung wechseln

> Die ausführliche Bedienungsanleitung steht auch als eine Datei im Repository:
> [BENUTZERHANDBUCH.md](https://github.com/listiges-kaenguru/auslagenflow/blob/main/BENUTZERHANDBUCH.md).
