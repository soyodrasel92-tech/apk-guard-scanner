# Messenger Chat (Girl Messenger) — automated update files

Update payload for the Messenger Chat Android app (com.rasel.girlmessenger), hosted here because a dedicated repo could not be created through the GitHub integration. `version.json` is the update manifest the app checks; its `apkUrl` is pinned to an exact commit. The APK is base64-encoded and split into 5 parts (`GirlMessenger.apk.b64.part01` … `.part05`) because of push size limits; the app concatenates, decodes, and verifies package, versionCode, size, SHA-256 and signing certificate before offering install.
