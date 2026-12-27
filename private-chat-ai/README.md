# Private Chat AI — update files

Automated in-app update files for Private Chat AI (offline on-device
chatbot). Hosted in this folder because the GitHub integration could
not create a dedicated `private-chat-ai` repository (403 on
2026-12-28); migrate later if a dedicated repo is created.

- `version.json` — update manifest the app checks (versionCode,
  commit-pinned apkUrl, SHA-256, size, notes).
- `PrivateChatAI.apk.b64` — base64 of the signed APK. The app verifies
  package, versionCode, SHA-256 and signing certificate before install.
