# Kancha Android app build notes

This folder is the Android/PWA entry point. The main website at / remains unchanged.

## Hosted entry point
- App page: https://kancha-game.onrender.com/android/
- Web manifest: https://kancha-game.onrender.com/android/manifest.json
- Service worker: https://kancha-game.onrender.com/android/service-worker.js

The app uses the existing Flask APIs and Socket.IO endpoint on the same HTTPS origin. Online play therefore requires an internet connection. The service worker caches only the app shell; it deliberately does not cache game APIs or multiplayer traffic.

## Generate the Android Trusted Web Activity project

After the hosted Android entry point is live and verified:

1. Install Node.js LTS and Android Studio on a Windows development computer.
2. Open PowerShell.
3. Install Bubblewrap:
   `npm install -g @bubblewrap/cli`
4. Initialize from the hosted manifest:
   `bubblewrap init --manifest https://kancha-game.onrender.com/android/manifest.json`
5. During setup, choose and confirm the final unique Android application ID/package name. Do not change it after publishing.
6. Build:
   `bubblewrap build`

Use the generated signed Android App Bundle (.aab) for Play Console. Prefer Play App Signing when prompted. Keep the upload keystore and passwords private and backed up; never commit them to GitHub.

## Required before release

- Confirm the app page and manifest load over HTTPS after Render deploys.
- Replace/confirm launcher artwork in PNG sizes suitable for Android (at least 512 x 512).
- Complete Digital Asset Links verification by publishing the exact `.well-known/assetlinks.json` generated from the final package ID and signing certificate SHA-256 fingerprint at the domain root.
- Test offline/local modes, computer mode, online rooms, restart, back navigation, screen sizes, and network loss on a real Android device.
- Complete Play Console app content, privacy policy, data safety, store listing, target API, and testing requirements.

Do not upload signing keys, passwords, private credentials, or identity documents to this repository.
