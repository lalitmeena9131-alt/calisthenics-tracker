CALISTHENICS TRACKER — PWA PACKAGE

Files:
- index.html: tracker app
- manifest.webmanifest: installable app metadata
- sw.js: offline caching service worker
- icons/: app icons

IMPORTANT:
A Progressive Web App must be served from HTTPS (or localhost) for installation
and service-worker offline support. Opening index.html directly from Downloads
(file://) will not enable PWA installation.

EASY DEPLOYMENT:
1. Upload the contents of this folder to a static HTTPS host.
2. Open the hosted site in Chrome on Android.
3. Wait for the page to load once while online.
4. Open Chrome menu (three dots) > Install app or Add to Home screen.
5. Confirm. The app icon will appear on your home screen.
6. Open it once online; after its files are cached, the app shell works offline.

DATA:
Workout records are stored in browser localStorage for that site origin/device.
Use Export backup in the app before clearing browser data or changing browsers.
