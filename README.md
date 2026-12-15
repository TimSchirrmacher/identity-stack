# identity-stack

Login per OpenID Connect (OAuth 2.0) für die selbst gehosteten Anwendungen, zuerst für [immobilien-stack](https://github.com/TimSchirrmacher/immobilien-stack). Identity Provider ist [Pocket ID](https://github.com/pocket-id/pocket-id): Anmeldung nur mit Passkey (Fingerabdruck, Face ID, Sicherheitsschlüssel oder Passwortmanager), ohne Passwörter.

Warum Pocket ID: Ein einziges Go-Programm auf einem Distroless-Image ohne Shell. Es läuft als Nicht-root, schreibgeschützt und ohne Capabilities, braucht etwa 30 MB RAM und keine eigene Datenbank (SQLite im Volume). Benutzer, Gruppen und Anwendungen verwaltet man in der Weboberfläche, Konfigurationsdateien gibt es nicht. Keycloak und Authentik können mehr (Passwörter, LDAP, Föderation), brauchen dafür aber Java bzw. Python, eine eigene Datenbank und ein Vielfaches an Speicher.

## Einrichten

1. DNS: `id.vmtim.uk` muss auf den Server zeigen, wie die übrigen Adressen unter `vmtim.uk`.
2. In Portainer einen neuen Stack `identity` anlegen und den Inhalt von [docker-compose.yml](docker-compose.yml) einfügen.
3. Unter „Environment variables“ `ENCRYPTION_KEY` eintragen, erzeugt mit `openssl rand -base64 32`. **Den Wert gut aufheben und nie ändern**: Ohne ihn sind die gespeicherten Daten unlesbar.
4. „Deploy the stack“.
5. Gleich danach `https://id.vmtim.uk` öffnen. Solange es kein Admin-Konto gibt, kommt „Set up Pocket ID“, und wer die Adresse erreicht, könnte es anlegen. Benutzername und E-Mail eintragen, „Create admin account“, dann „Add passkey“. Einen Passkey braucht man vorher nicht, er entsteht in diesem Schritt: am Handy, im Passwortmanager (z. B. Bitwarden/Vaultwarden), mit Windows Hello, Touch ID oder einem Sicherheitsschlüssel. Danach unter „My account“ → „Passkeys“ einen zweiten als Reserve hinzufügen.

Ein Passkey gilt nur für den Hostnamen in `APP_URL`. Deshalb immer über `https://id.vmtim.uk` arbeiten, nie über IP und Port, und `ID_HOST` später nicht mehr ändern.

## Anwendung anlegen: Immobilienverwaltung

1. In Pocket ID „Administration“ → „Clients“ → „Add client“:
   - **Name**: `Immobilien`
   - **Client type**: `Confidential` lassen
   - **Callback URL**: `https://immobilien.vmtim.uk/auth/callback`, genau so
   - „Create client“
2. Der Tab „General“ zeigt jetzt das **Client secret**, nur dieses eine Mal, und darunter unter „Connection details“ die **Client ID**. Beides kopieren. Ist das Secret verloren: Tab „Credentials“ → „Generate secret“.
3. Optional im Tab „General“ den Schalter **PKCE** einschalten (auth nutzt PKCE immer) und unten „Save“.
4. Tab „Access“: Ein neuer Client lässt **niemanden** hinein. Unter „Who can sign in“ bei „Selected groups“ die Gruppe der berechtigten Benutzer ankreuzen (vorher unter „Administration“ → „User Groups“ anlegen, z. B. `immobilien`, und dich hinzufügen) und unten „Save“.
5. Im Stack `immobilien` die Werte eintragen, siehe [immobilien-stack](https://github.com/TimSchirrmacher/immobilien-stack#anmeldung):

   ```
   OIDC_CLIENT_ID=<Client ID>
   OIDC_CLIENT_SECRET=<Client secret>
   ```

Weitere Benutzer legt der Admin unter „Users“ an und schickt ihnen den Link zum Registrieren ihres Passkeys.

## Kein Zugang mehr

Ist kein Passkey mehr verfügbar, erzeugt Pocket ID einen einmaligen Login-Link. Auf dem Server:

```sh
docker exec identity-pocket-id-1 /app/pocket-id one-time-access-token <benutzername>
```

Den Containernamen zeigt Portainer in der Container-Liste. Das Image hat keine Shell, deshalb funktioniert die Konsole von Portainer hier nicht.

## Sicherung

Alle Daten liegen im Volume `pocket-id-data`. Eine Sicherung als ZIP-Datei erzeugt `/app/pocket-id export` im Container. Für das Zurückspielen braucht man denselben `ENCRYPTION_KEY`.

## Aktualisieren

`POCKET_ID_TAG` setzen, z. B. `v3.2.0`, und den Stack mit „Re-pull image“ aktualisieren. Vorher die [Release Notes](https://github.com/pocket-id/pocket-id/releases) lesen. Die Version ist fest eingetragen, damit ein Update nicht unbemerkt passiert.
