# identity-stack

Login per OpenID Connect (OAuth 2.0) für die selbst gehosteten Anwendungen, zuerst für [immobilien-stack](https://github.com/TimSchirrmacher/immobilien-stack). Identity Provider ist [Pocket ID](https://github.com/pocket-id/pocket-id): Anmeldung nur mit Passkey (Fingerabdruck, Face ID, Sicherheitsschlüssel oder Passwortmanager), ohne Passwörter.

Warum Pocket ID: Ein einziges Go-Programm auf einem Distroless-Image ohne Shell. Es läuft als Nicht-root, schreibgeschützt und ohne Capabilities, braucht etwa 30 MB RAM und keine eigene Datenbank (SQLite im Volume). Benutzer, Gruppen und Anwendungen verwaltet man in der Weboberfläche, Konfigurationsdateien gibt es nicht. Keycloak und Authentik können mehr (Passwörter, LDAP, Föderation), brauchen dafür aber Java bzw. Python, eine eigene Datenbank und ein Vielfaches an Speicher.

## Einrichten

1. DNS: `id.vmtim.uk` muss auf den Server zeigen, wie die übrigen Adressen unter `vmtim.uk`.
2. In Portainer einen neuen Stack `identity` anlegen und den Inhalt von [docker-compose.yml](docker-compose.yml) einfügen.
3. Unter „Environment variables“ `ENCRYPTION_KEY` eintragen, erzeugt mit `openssl rand -base64 32`. **Den Wert gut aufheben und nie ändern**: Ohne ihn sind die gespeicherten Daten unlesbar.
4. „Deploy the stack“.
5. `https://id.vmtim.uk/setup` öffnen, das Admin-Konto anlegen und einen Passkey registrieren. Danach unter „Mein Konto“ einen zweiten Passkey als Reserve hinzufügen, z. B. am Handy oder im Passwortmanager.

## Anwendung anlegen: Immobilienverwaltung

1. In Pocket ID unter „Administration“ → „OIDC Clients“ → „Add OIDC Client“:
   - Name: `Immobilien`
   - Callback URL: `https://immobilien.vmtim.uk/auth/callback`
   - „Public Client“ aus, „PKCE“ an
2. Speichern. Pocket ID zeigt **Client ID** und **Client Secret** (das Secret nur einmal).
3. Zugriff beschränken: unter „User Groups“ eine Gruppe `immobilien` anlegen, die berechtigten Benutzer hinzufügen und beim Client unter „Allowed User Groups“ nur diese Gruppe auswählen. Ohne Auswahl darf jeder Benutzer von Pocket ID die Anwendung nutzen.
4. Im Stack `immobilien` die Werte eintragen, siehe [immobilien-stack](https://github.com/TimSchirrmacher/immobilien-stack#anmeldung):

   ```
   OIDC_CLIENT_ID=<Client ID>
   OIDC_CLIENT_SECRET=<Client Secret>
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
