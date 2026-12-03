AUREL — PWA package

Contents:
- index.html: the original AUREL prototype with PWA metadata and service-worker registration
- manifest.webmanifest: app name, display mode, colors, and icon
- service-worker.js: caches the app shell for repeat/offline loading
- icons/aurel-icon.svg: home-screen/app icon
- ORIGINAL_PREVIEW.html: unchanged copy of the supplied preview

IMPORTANT:
1. This package must be hosted from an HTTPS website (or localhost for testing).
2. Upload the CONTENTS of this folder to the same directory on your hosting provider.
3. Open the resulting HTTPS address in Chrome on the Samsung tablet.
4. Use Chrome's Install app / Add to Home screen option if offered.
5. Browser support and install prompts vary by device/version.

This remains a front-end prototype. The chat replies are scripted; there is no live AI, calendar, or email connection yet. The memory/tasks demo uses browser local storage and may not sync between devices.
