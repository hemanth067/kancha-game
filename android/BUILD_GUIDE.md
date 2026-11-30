# Kancha installable web app and Android notes

## Free installable web app (PWA)

No Google Play Developer account or registration fee is needed to install this version.

1. Open Chrome on your Android phone.
2. Visit https://kancha-game.onrender.com/android/
3. Wait for the page to finish loading.
4. Open Chrome's three-dot menu.
5. Tap **Install app** or **Add to Home screen** (the wording depends on Chrome).
6. Confirm. Kancha should appear on your home screen and open in its own app-style window.

If Chrome does not show the install option:
- Confirm the page is using HTTPS and has finished loading.
- Refresh the page once.
- Check that the Android app manifest and service worker load:
  - https://kancha-game.onrender.com/android/manifest.json
  - https://kancha-game.onrender.com/android/service-worker.js
- Try again in Chrome on Android. Some browsers show different install options.

## What works offline / online

The service worker caches the Android app page shell after it has loaded successfully once. Game APIs and Socket.IO multiplayer traffic are intentionally not cached. Therefore online multiplayer and server-backed features need internet access. Test local two-player and computer play in airplane mode before relying on them offline; this initial cache is not a guarantee that every feature works offline.

## Hosted app entry points

- App page: https://kancha-game.onrender.com/android/
- Web manifest: https://kancha-game.onrender.com/android/manifest.json
- Service worker: https://kancha-game.onrender.com/android/service-worker.js

## Optional future Android package

If you later want a standalone APK or Play Store AAB, the same hosted PWA can be packaged as a Trusted Web Activity after domain verification. Google Play publishing still requires a Play Console developer account and its registration fee; installing this PWA does not.

Do not upload signing keys, passwords, private credentials, or identity documents to this repository.
