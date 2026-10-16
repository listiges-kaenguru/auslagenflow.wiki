# Installation

## Voraussetzungen

- Webhosting mit **PHP 8.1 oder neuer** und den Erweiterungen `pdo_mysql`, `openssl`, `mbstring`
  (bei praktisch allen Hostern Standard)
- **MySQL 5.7+ / 8.x** oder **MariaDB 10.3+** – eine leere Datenbank genügt; alle Tabellen
  beginnen mit `va_`, die Datenbank kann also mit anderen Anwendungen geteilt werden
- **HTTPS** mit gültigem Zertifikat (für Passkeys zwingend, für Logins dringend empfohlen)

## Schritt für Schritt

1. Das Repository herunterladen (unter [Releases](https://github.com/listiges-kaenguru/auslagenflow/releases) als ZIP oder per `git clone`) und
   den Inhalt per FTP/SFTP auf den Webspace laden (z. B. nach `https://verein.example.org/auslagen/`).
   Die Dokumentationsdateien (`*.md`, `LICENSE`) werden auf dem Server nicht gebraucht.
2. Dem Webserver **Schreibrechte für `api/config/`** geben – dort wird die Konfiguration abgelegt.
3. Die Adresse im Browser öffnen. Die **Ersteinrichtung** fragt die Datenbank-Zugangsdaten und das
   erste Admin-Konto ab, legt die Tabellen an und schreibt `api/config/config.php`.
4. Anmelden, im **Profil → Administration** weitere Benutzer anlegen (siehe
   [Administration](Administration)). Jeder Benutzer erhält ein Startpasswort und muss es beim
   ersten Login ändern.

> **Wichtig:** Solange `api/config/config.php` fehlt, kann **jeder**, der die Adresse kennt, die
> Einrichtung durchführen. Die Einrichtung daher direkt nach dem Hochladen abschließen.

## Webserver-Schutz

- **Apache**: Die mitgelieferten `.htaccess`-Dateien sperren `api/lib`, `api/routen` und
  `api/config` und erlauben nur `api/index.php`.
- **nginx**: `.htaccess` wird ignoriert – bitte ergänzen (Pfad anpassen):

  ```nginx
  location ~ ^/auslagen/api/(lib|routen|config)/ { deny all; }
  location ~ ^/auslagen/api/\.   { deny all; }
  ```

- `config.php` ist eine PHP-Datei und liefert selbst bei fehlendem Schutz nur leere Ausgabe.
- Die App-Symbole liegen bewusst in `app-icons/` statt `icons/`: Viele Apache-Server leiten
  `/icons/` serverweit auf ihre eigenen Verzeichnis-Symbole um. Ordner daher nicht umbenennen.

## Upload-Grenzen

Belege dürfen bis 15 MB groß sein. Tatsächlich begrenzen `post_max_size` (PHP) und
`max_allowed_packet` (MySQL). `api/.user.ini` bzw. `api/.htaccess` setzen die PHP-Werte auf 24 MB,
falls der Hoster das zulässt. Die wirksame Grenze steht im Admin-Bereich unter
„Datenbank-Verbindung → Max. Beleggröße“.

## Update auf eine neue Version

Ob eine neue Version erschienen ist, zeigt seit v3.4.0 das Profil unter „App-Version“. Dazu fragt der
Server höchstens alle 12 Stunden das neueste Release bei der GitHub-API (`api.github.com`) ab – über
cURL oder `allow_url_fopen`; ist beides gesperrt, steht dort nur, dass die Prüfung nicht möglich war.
Dabei werden keine Daten des Vereins oder der Mitglieder übertragen.

Die neuen Dateien per FTP über die alten laden, `api/config/config.php` dabei **nicht**
überschreiben oder löschen. Datenbank-Änderungen werden bei der nächsten Anfrage automatisch
nachgezogen. Die installierten Apps zeigen den Hinweis „Aktualisierung verfügbar“.

## Umstieg von der Einzelplatz-Version

Frühere Versionen der App (damals noch „VereinsAuslagen“) liefen ohne Server und speicherten alles im Browser.
Jedes Mitglied übernimmt seine Daten selbst:

Dafür vorübergehend die Datensicherung einschalten (`'datensicherung' => true` in
`api/config/config.php`, siehe [Betrieb und Sicherheit](Betrieb-und-Sicherheit)) und danach wieder entfernen.

1. In der bisherigen App: Export → Datensicherung → **Backup speichern** (ZIP).
2. In der Mehrbenutzer-App anmelden: Export → **Backup einspielen** und die ZIP-Datei wählen.

Auslagen, Status, Belege und – falls im Profil noch leer – die Stammdaten werden übernommen.
Bereits vorhandene Auslagen (gleiche ID) werden übersprungen.
