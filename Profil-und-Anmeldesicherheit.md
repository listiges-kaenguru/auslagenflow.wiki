# Profil und Anmeldesicherheit

## Dein Profil

### Stammdaten für Einreichungen

**Vorname**, **Nachname**, **IBAN** und **Ort** werden in dein Einreichungs-PDF übernommen.
Die App prüft die IBAN und speichert sie nur, wenn sie gültig ist.

### Passwort ändern

Gib dein aktuelles Passwort und zweimal das neue Passwort ein (mindestens 10 Zeichen).
Auf allen **anderen** Geräten wirst du dabei abgemeldet.

### Zwei-Faktor-Anmeldung (empfohlen)

Mit der Zwei-Faktor-Anmeldung fragt die App nach dem Passwort zusätzlich einen 6-stelligen Code ab.
Den Code erzeugt eine Authenticator-App auf deinem Smartphone, z. B. Aegis, 2FAS,
Google Authenticator oder Microsoft Authenticator.

1. **🛡 Authenticator-App einrichten** antippen.
2. Den QR-Code mit der Authenticator-App scannen. Lässt er sich nicht scannen, kannst du unter
   „QR-Code lässt sich nicht scannen?“ den Schlüssel von Hand eingeben.
3. Den angezeigten 6-stelligen Code eintippen und **Aktivieren** antippen.
4. Die App zeigt dir jetzt **10 Wiederherstellungscodes**. Jeder Code funktioniert einmal, falls
   du keinen Zugriff auf die Authenticator-App hast. **Speichere sie sicher**, z. B. mit
   „⬇ Als Datei“ oder im Passwort-Manager. Sie werden nur dieses eine Mal angezeigt.

Bei der Anmeldung gibst du nach dem Passwort den aktuellen Code aus der Authenticator-App ein, oder
einen deiner Wiederherstellungscodes. Neue Wiederherstellungscodes bekommst du über
**🔁 Neue Wiederherstellungscodes**. Die alten werden dabei ungültig. Zum Abschalten dient
**Deaktivieren**. Beides fragt zur Sicherheit dein Passwort ab.

### Passkeys

Mit einem Passkey meldest du dich ohne Passwort an, per Fingerabdruck, Gesichtserkennung oder
Geräte-PIN. Ein Passkey ersetzt Passwort **und** Zwei-Faktor-Code.

- **Einrichten:** Eine Bezeichnung für das Gerät eingeben, **➕ Passkey hinzufügen** antippen und
  die Abfrage deines Geräts bestätigen.
- **Anmelden:** Auf der Anmeldeseite **🔑 Mit Passkey anmelden** antippen.
- **Entfernen:** In der Liste auf **Entfernen** tippen. Lösche den Eintrag zusätzlich im
  Passwort-Manager des Geräts.

Passkeys funktionieren nur, wenn die App über eine sichere Verbindung (`https://`) aufgerufen wird.

### Abmelden

Oben im Profil auf **↩ Abmelden** tippen. Tu das vor allem an Computern, die auch andere nutzen.

### App-Version

Ganz unten im Profil steht unter **App-Version**, welche Version der App gerade läuft. Wurde auf dem
Server bereits eine neuere Version eingespielt, erscheint dort der Hinweis **Aktualisierung verfügbar**
mit der neuen Versionsnummer. Tippe auf **🔄 Jetzt aktualisieren**, die App lädt dann neu. Deine Daten
bleiben dabei erhalten.

Außerdem prüft die App, ob auf GitHub eine neuere Version von AuslagenFlow erschienen ist. Ist das
der Fall, steht dort **Neue Version auf GitHub**. Einspielen kann sie nur dein Administrator; als
Admin findest du im Hinweis den Link **Zum Release auf GitHub**. Sonst steht dort „Die App ist auf dem
neuesten Stand“.

Darunter (und auf der Anmeldeseite) steht, dass AuslagenFlow freie Software unter der GNU AGPL v3
ist. Über **Quelltext** kommst du zum Programmcode der App.
