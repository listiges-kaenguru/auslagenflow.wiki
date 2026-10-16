# Entwicklung

Kein Build, keine Abhängigkeiten per npm/composer: reines ES-Module-JavaScript, CSS und PHP 8.1+.
Bibliotheken (jszip, pdf-lib, qrcode) liegen fertig in `vendor/` und werden erst bei Bedarf geladen.
Die verbindlichen Konventionen stehen in [CLAUDE.md](https://github.com/listiges-kaenguru/auslagenflow/blob/main/CLAUDE.md), der technische Stand
in [docs/ENTWICKLUNG.md](https://github.com/listiges-kaenguru/auslagenflow/blob/main/docs/ENTWICKLUNG.md), die Änderungen in
[CHANGELOG.md](https://github.com/listiges-kaenguru/auslagenflow/blob/main/CHANGELOG.md).
Wie du Fehler meldest und Änderungen einreichst, steht unter [Mitwirken](Mitwirken).

## Aufbau

```
index.html, manifest.webmanifest, sw.js   PWA-Hülle (API-Anfragen werden nie gecacht)
css/, fonts/, app-icons/   Gestaltung, Schrift, App-Symbole
vendor/                   Fremdbibliotheken (jszip, pdf-lib, qrcode)
js/main.js                Einstieg, Hash-Routing (#neu, #uebersicht, #export, #kasse, #profil)
js/ansicht-*.js           Ansichten, rendern per innerHTML in #hauptInhalt
js/api.js                 fetch-Wrapper (CSRF-Header, Fehler, 401 → Anmeldung)
js/sitzung.js             Serverstatus, angemeldeter Benutzer
js/speicher.js            In-Memory-Cache der eigenen Auslagen über die API
js/hilfen.js              Hilfsfunktionen, registriereAktionen, zeigeToast
js/detail.js              Detail-Bottom-Sheet
js/einreichen.js, export.js, pdf.js   Einreichungs-PDF, Export, ZIP
js/ansicht-kasse.js       Kasse: Einreichungen aller Mitglieder (Kassenwart/Vorstand)
js/kommentare.js          Rückfragen: Verlauf, Formular, Gelesen-Stand
js/klappen.js             einklappbare Bereiche (<details>), Zustand je Sitzung
js/webauthn.js            Passkeys im Browser
api/index.php             einziger öffentlicher PHP-Einstieg (Router: api/?r=…)
api/lib/                  HTTP, Konfiguration, DB/Schema, Sitzung, TOTP, WebAuthn
api/routen/               Einrichtung, Anmeldung, Profil, Auslagen/Einreichungen/Belege, Kasse, Admin
api/config/config.php     wird bei der Einrichtung erzeugt (DB-Zugang + Schlüssel)
```

## Backend

- Routen werden mit `route('METHODE', 'pfad', fn)` in `api/routen/*.php` registriert.
- Antwort immer über `antworte([...])` → `{ok:true,…}`; fachliche Fehler als
  `throw new ApiFehler('Text für Nutzer', status)` → `{ok:false, fehler}`.
- `declare(strict_types=1);`, nur Prepared Statements über `abfrage()`.
- Jede Route prüft zuerst `erfordereLogin()`, `erfordereAdmin()` bzw. `erfordereKassenrolle()`;
  Auslagen-Zugriffe immer mit `benutzer_id = ?` einschränken.
- Einzige Ausnahme sind die Routen in `routen/kasse.php`: fremde Auslagen nur mit Kassenrolle und
  nur ab Status „eingereicht“; der Kassenwart schaltet nur eingereicht ↔ veranlasst, Kassenwart und
  Vorstand können eine Einreichung ablehnen. `rolle` (admin/user) und `kassenrolle` sind unabhängig.
- Einreichungen sind feste Gruppen: jede nicht offene Auslage gehört zu genau einer, Status ändert
  sich nur für die ganze Gruppe; einzeln sind eingereichte Auslagen nicht änderbar oder löschbar.
  Ist `veranlasst_am` gesetzt, lässt sich die Gruppe nicht mehr zurückziehen oder ablehnen.
- Zurückziehen/Ablehnen schließen die Einreichung ab (`zustand`), statt sie zu löschen: PDF und
  Kommentare bleiben erhalten. Kommentare schreiben nur bei aktiven Einreichungen.

### API-Routen (`api/?r=…`)

| Datei | Routen |
|---|---|
| `einrichtung.php` | `GET status`, `POST einrichtung` |
| `anmeldung.php` | `POST anmeldung/passwort`, `anmeldung/mfa`, `anmeldung/passkey-optionen`, `anmeldung/passkey`, `abmeldung` |
| `profil.php` | `GET profil`, `GET profil/version` (installierte Version + neuestes GitHub-Release), `PUT profil/stammdaten`, `POST profil/passwort`, `profil/totp/{start,bestaetigen,deaktivieren,neue-codes}`, `POST/DELETE profil/passkey`, `POST profil/passkey-optionen` |
| `auslagen.php` | `GET/POST/PUT/DELETE auslagen`, `GET/PUT/DELETE beleg` |
| `einreichungen.php` | `GET/POST/DELETE einreichungen`, `POST einreichungen/{status,zurueckziehen,uebernahme}`, `GET/PUT einreichungen/pdf` |
| `kommentare.php` | `GET/POST/DELETE kommentare`, `POST kommentare/gelesen`, `GET kommentare/ungelesen` |
| `kasse.php` | `GET kasse/auslagen`, `GET kasse/beleg`, `GET kasse/einreichung/pdf`, `POST kasse/einreichung/status`, `POST kasse/einreichung/ablehnen` (Kassenwart/Vorstand) |
| `admin.php` | `GET/POST/PUT admin/benutzer`, `POST admin/benutzer/{passwort,mfa-zuruecksetzen,loeschen}`, `GET/POST admin/db`, `POST admin/db/test` |

### Datenbank (Schema 6)

`va_meta`, `va_benutzer` (mit `kassenrolle`), `va_wiederherstellung`, `va_passkeys`,
`va_einreichungen` (mit `art`: einreichung/uebernahme, `zustand`: aktiv/abgelehnt/zurueckgezogen, `erstattet_am`, Eckdaten), `va_auslagen` (mit `einreichung_id`, `veranlasst_am`, `veranlasst_von`),
`va_belege` (Belege als LONGBLOB), `va_einreichung_pdfs` (PDF als LONGBLOB), `va_kommentare`,
`va_kommentar_gelesen`, `va_anmeldeversuche`.

## Frontend

- **Strikte CSP:** keine Inline-Skripte, keine Inline-Styles, keine `on…`-Attribute.
  Klicks über `data-aktion="name"` + `registriereAktionen({ name: (el, e) => … })`,
  Formulare über `data-formular="x"` → Handler `formular:x`.
- Nutzerdaten in Templates immer durch `escapeHtml()`.
- Module sprechen über DOM-Events miteinander (`daten-geaendert`, `benutzer-geaendert`,
  `angemeldet`, `abgemeldet`, `nicht-angemeldet`, `ansicht-rendern`, `design-geaendert`,
  `version-geaendert`).

## Konventionen

- Bezeichner, Kommentare, UI-Texte und Fehlermeldungen auf **Deutsch**; Umlaute in Bezeichnern
  ausschreiben (`ae`, `oe`, `ue`, `ss`), in Texten echte Umlaute und Anführungszeichen „…“.
- Jede Datei beginnt mit einem `// ====`-Kommentarblock zu Zweck und Besonderheiten.

## Checkliste bei Änderungen

1. **Frontend geändert?** → `VERSION` in `sw.js` erhöhen, neue Dateien in `APP_SHELL` eintragen.
2. **Schema geändert?** → `SCHEMA_VERSION` in `api/lib/db.php` erhöhen, in `migriere()` einen
   Block `if ($version < N) { … }` ergänzen, neue Tabellen in `TABELLEN` aufnehmen.
3. **Neue API-Route?** → in passender `api/routen/*.php` registrieren.
4. **Backup-Format berührt?** → Kompatibilität mit Backups der Einzelplatz-Version erhalten.
5. **Dokumentation** aktualisieren: CHANGELOG, bei sichtbaren Änderungen Benutzerhandbuch und
   dieses Wiki.

## Testen

Keine automatisierten Tests. Zum Ausprobieren genügt ein lokaler Webserver mit PHP 8.1+ und
MySQL/MariaDB (Passkeys nur über HTTPS oder `localhost`). Vor dem Commit `php -l` auf geänderte
PHP-Dateien und `node --check` auf geänderte JS-Dateien.

## Entstehung

Die App ist per **Vibecoding** mit [Claude](https://claude.ai) (Anthropic) entstanden.
Fehlermeldungen und Verbesserungsvorschläge sind willkommen – gern als [Issue](https://github.com/listiges-kaenguru/auslagenflow/issues), siehe [Mitwirken](Mitwirken).
