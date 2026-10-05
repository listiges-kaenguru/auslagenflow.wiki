# Betrieb und Sicherheit

## Datensicherung

Regelmäßig die **Datenbank sichern** (z. B. `mysqldump` oder Backup-Funktion des Hosters) – sie
enthält auch alle Belege und Einreichungs-PDFs. Zusätzlich die Datei `api/config/config.php` sichern: Sie enthält den
Schlüssel für die TOTP-Geheimnisse.

Jedes Mitglied kann außerdem unter **Export → Datensicherung** ein ZIP seiner eigenen Daten
speichern (siehe [Export und Datensicherung](Export-und-Datensicherung)).

## Datenbank wechseln

Profil → Administration → Datenbank-Verbindung: neue Zugangsdaten eintragen, **Verbindung testen**,
mit dem eigenen Admin-Passwort bestätigen.

- **Leere Ziel-Datenbank**: wahlweise *alle Daten übernehmen* (Benutzer, Auslagen, Belege,
  Passkeys) oder nur das eigene Admin-Konto mitnehmen.
- **Ziel enthält bereits VereinsAuslagen-Daten**: Der Wechsel klappt nur, wenn dort ein aktives
  Admin-Konto mit gleichem Benutzernamen existiert (Schutz vor Aussperren).
- **Gleiche Datenbank**: Es werden nur die Zugangsdaten (z. B. ein neues DB-Passwort) aktualisiert.

Nach einem Wechsel müssen sich alle neu anmelden.

## Sicherheitsmerkmale

- Passwörter mit `password_hash` (bcrypt/argon2), mindestens 10 Zeichen
- TOTP-Geheimnisse AES-256-GCM-verschlüsselt (Schlüssel in `config.php`, **nicht** in der DB).
  Wird `config.php` gelöscht und neu eingerichtet, müssen alle Benutzer TOTP neu einrichten.
- Brute-Force-Schutz: 5 Fehlversuche pro Benutzername bzw. 20 pro IP in 15 Minuten
- Sitzungs-Cookie `HttpOnly`, `SameSite=Strict`, bei HTTPS `Secure`; Ablauf nach 12 h Inaktivität
- Passwortwechsel, Sperren oder MFA-Reset beenden alle anderen Sitzungen des Benutzers
- CSRF-Schutz über eigenen Anfrage-Header und Origin-Prüfung
- Strikte Content-Security-Policy: keine Inline-Skripte oder -Styles
- Jeder Benutzer sieht ausschließlich seine eigenen Auslagen; Admins verwalten Konten, sehen aber
  keine fremden Auslagen. Einzige Ausnahme: Kassenwart und Vorstand sehen fremde Auslagen ab Status
  „eingereicht“ (offene nie). Inhalte ändern können sie nicht: Der Kassenwart setzt nur
  „Erstattung veranlasst“, Kassenwart und Vorstand können eine Einreichung als Ganzes ablehnen.
  Die IBAN der Mitglieder sieht nur der Kassenwart
- Eingereichte Auslagen sind einzeln nicht mehr änderbar oder löschbar; nach veranlasster Erstattung
  lässt sich auch die Einreichung nicht mehr zurückziehen. Konten mit solchen Auslagen kann der Admin
  nur sperren, nicht löschen
- Der letzte aktive Admin kann nicht gesperrt, herabgestuft oder gelöscht werden

## Bekannte Eigenheiten

- **Firefox für Android:** In der installierten App ist bei PDFs nur „PDF öffnen“ verfügbar
  (dort über ⬇ speichern), weil Firefox PDFs in installierten Web-Apps nicht per Download-Link
  speichert.
- **Passkeys** funktionieren nur über HTTPS (oder `localhost`) und sind an die Domain gebunden.
  Zieht die App auf eine andere Adresse um, müssen alle Passkeys neu eingerichtet werden.
