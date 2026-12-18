# Deploy BloxWeb on Wasmer

The site asks for two passcodes. The server checks them. They are not printed by the PC and they are not stored in this repository as plain text.

This folder is one Node.js application. It serves the website and the HTTPS signaling API. It does not use WebSockets. Wasmer Edge does not keep process memory between requests, so production uses Wasmer managed Postgres.

## Before the first deploy

1. Install the Wasmer CLI and log in.
2. Edit `app.yaml` and replace `owner: CHANGE_ME` with your Wasmer username.
3. Leave `locality.regions` as `fr-roub1`. That is the database region this app is set up for.
4. Do not put TURN passwords in `app.yaml`.

## Deploy

From this directory:

```powershell
npm install
wasmer deploy
```

Wasmer creates the Postgres database from `capabilities.database` and injects `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, and `DB_PASSWORD`. `REQUIRE_SHARED_STORE=1` makes the app refuse to start on the in-memory store, because that store is not shared across Edge instances.

Signaling HTTPS checks public certificates. The database connection stays encrypted. Wasmer's database certificate is signed by a private CA, so Node is configured with `rejectUnauthorized: false` for that database socket only. Health reports `databaseTls` as `encrypted-private-ca` unless you set `DB_CA_CERT` or `DB_SSL_CA` to the CA file. Do not turn database TLS off.

## TURN relay configuration

TURN is a separate relay service; Wasmer hosting does not provide TURN. The application already reads TURN settings from its runtime environment and passes the resulting ICE server configuration to the browser and paired Windows agent.

If direct ICE connections fail, obtain a TURN service or operate your own TURN server. Prefer a provider that supports TURN over TLS on port 443 for networks that permit that traffic. Use the exact URL and credentials supplied by the provider. A typical TLS URL looks like:

```text
turns:turn.example.com:443?transport=tcp
```

A regular UDP endpoint may also be configured when the provider supplies one:

```text
turn:turn.example.com:3478?transport=udp
```

### 1. Set private Wasmer secrets

In the Wasmer dashboard's secret/environment-variable settings for this app, add:

```text
TURN_URLS=turns:turn.example.com:443?transport=tcp
TURN_USERNAME=provider-generated-username
TURN_PASSWORD=provider-generated-password
```

If the provider gives multiple compatible URLs that use the same credentials, put them in `TURN_URLS` separated by commas. Replace every example value with the real values from your TURN provider.

**Do not commit TURN usernames or passwords to GitHub, put them in `app.yaml`, or place them in frontend JavaScript.** They must remain Wasmer runtime secrets. The `/healthz` response reports whether TURN is configured and whether credentials are present, but does not return the password.

### 2. Configure the Windows streaming agent

On the Windows PC, merge the matching settings into:

```text
%LOCALAPPDATA%\RobloxWindowStreamer\config.json
```

Use the same URL, username, and credential:

```json
{
  "turn": {
    "urls": ["turns:turn.example.com:443?transport=tcp"],
    "username": "provider-generated-username",
    "credential": "provider-generated-password"
  }
}
```

If the file already contains other settings, add or replace only the `turn` object; do not overwrite the rest of the configuration. Protect this file because it contains a TURN credential. Restart the Windows streaming agent after changing it.

### 3. Verify the relay

1. Open `/healthz`. Confirm `turnConfigured` is `true` and the ICE summary contains a TURN URL with `hasCredential: true`.
2. Open `/diagnostics` and confirm the browser checks still pass.
3. Start a real stream session. A successful relay path must produce an ICE candidate of type `relay` / a selected candidate pair using a relay candidate. The diagnostics page cannot prove that a relay path works just from the presence of credentials.

A configured TURN service does not guarantee a working relay: the provider, TLS certificate, URL, credentials, firewall, and both client configurations must all be valid. If the browser is on a managed school network, follow that network's usage rules; port 443 support is not a guarantee that the network permits the connection.

## Check the deploy

```text
GET /healthz
```

The response must include:

- `Cross-Origin-Opener-Policy: same-origin`
- `Cross-Origin-Embedder-Policy: require-corp`
- `Cross-Origin-Resource-Policy: same-origin`

Open `/diagnostics` in Chrome. That page is the browser half of the checks, including `crossOriginIsolated` and `SharedArrayBuffer`. The Windows agent cannot see those browser flags.

## Local run

```powershell
$env:HOST = "127.0.0.1"
$env:PORT = "8080"
$env:REQUIRE_SHARED_STORE = "0"
npm start
```

Leave `REQUIRE_SHARED_STORE` unset or `0` only on your own machine. A Wasmer deploy must keep it at `1`.
