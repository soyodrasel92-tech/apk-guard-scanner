# APK Guard Scanner

Android app that deep-scans any APK (manifest, permissions, dex code,
native libraries, network endpoints, hidden payloads) and reports what
it found and what it did not find, with a likely malware-type
classification. Dangerous access paths can be removed and the APK
re-signed. Core rule: remove only dangerous things, make the APK extra
usable, but mod/premium subscription must not be harmed — Premium-safe
clean level (default) keeps code, assets, billing, internet and overlay
untouched and only removes the highest exfiltration permissions, with a
premium-risk analysis (signature/license/billing/server entitlement)
before cleaning.

Scanning is fully offline. Internet is used only for this app's own
update check/download and detection-rules (`rules.json`) updates.

- `version.json` — update manifest checked by the app (apkUrl pinned
  to an exact commit).
- `APKGuardScanner.apk.b64` — base64 of the current release APK.
- `rules.json` — remote-updatable detection patterns (can only add to
  the bundled baseline).
