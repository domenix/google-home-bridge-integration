# Google Home Bridge — cloud shim integration

Self-hosted replacement for the **Google Assistant part of Home Assistant
Cloud (Nabu Casa)**. This custom integration shadows the built-in `cloud`
integration so the native experience keeps working without a subscription:

- Per-entity Google Assistant expose toggles in **Settings → Voice
  assistants**, exactly like subscribed mode (same settings registry —
  migration in both directions is automatic)
- Fulfillment served on `/api/google_assistant` by the core google_assistant
  engine, with OAuth account linking against your own Home Assistant login
- Live state reporting + entity sync via the Google HomeGraph API using your
  own service account
- 2FA/PIN settings and the "Synchronize entities" button

Alexa, Remote UI, cloud TTS/STT and cloudhooks are **not** provided — those
report "cloud not available" so integrations fall back to local paths.

## Recommended install: the add-on

If you run Home Assistant OS or Supervised, use the
[Google Home Bridge add-on](https://github.com/domenix/google-home-bridge)
instead of installing this manually — it bundles this integration, installs
it for you, publishes the three required endpoints (Cloudflare Tunnel or
direct TLS) and walks you through the Google project setup with a wizard.

## Manual install (Container/Core installs)

1. Copy `custom_components/cloud` into your config directory:
   `<config>/custom_components/cloud`
2. Restart Home Assistant. `cloud:` must be configured (it is, by
   `default_config:`).
3. Make these paths publicly reachable over HTTPS (reverse proxy allowlist):
   - `POST /api/google_assistant`
   - `/auth/*`, `/frontend_latest/*`, `/frontend_es5/*`, `/static/*`,
     `GET /api/onboarding`, `GET /manifest.json`
4. Create a **Cloud-to-cloud** integration in the
   [Google Home Developer Console](https://console.home.google.com/):
   - Fulfillment URL: `https://YOUR_HOST/api/google_assistant`
   - Authorization URL: `https://YOUR_HOST/auth/authorize`
   - Token URL: `https://YOUR_HOST/auth/token`
   - Client ID: `https://oauth-redirect.googleusercontent.com/r/YOUR_PROJECT_ID`
   - Client secret: anything
5. Enable the **HomeGraph API** for the project, create a service account
   key (JSON), then store it via the websocket command
   `cloud/bridge/update_config` (the add-on wizard does this for you), e.g.
   from the browser dev-tools console on your HA tab:

   ```js
   await hassConnection.then(({conn}) => conn.sendMessagePromise({
     type: "cloud/bridge/update_config",
     project_id: "your-project-id",
     service_account: {client_email: "...", private_key: "-----BEGIN PRIVATE KEY-----\n..."},
   }));
   ```

6. Google Home app → **+ Add device → Works with Google Home** →
   `[test] your project` → log in with your HA account.

## Notes

- Installing this shadows the real cloud integration. To return to Nabu
  Casa: delete `custom_components/cloud` and restart.
- Remove any manual `google_assistant:` YAML section — the shim replaces it.
- Tests live in the [add-on repository](https://github.com/domenix/google-home-bridge/tree/main/tests).
