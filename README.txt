NEON DISTRICT — PWA package

This is a Progressive Web App package. It must be hosted on HTTPS to install
as an app. Opening index.html directly from a phone's file manager will run
in a browser/file viewer but will NOT enable PWA installation.

Files:
- index.html: game
- manifest.webmanifest: install metadata
- sw.js: app-shell and Three.js CDN caching
- icon.svg: app icon

Free hosting route:
1. Upload these files to a static HTTPS host (for example, a GitHub Pages site).
2. Open the published HTTPS address in Chrome on Android.
3. Open Chrome's menu (three dots) and choose "Install app" or "Add to Home screen".
4. Launch NEON DISTRICT from the new home-screen icon.

The first launch needs internet to load Three.js from cdnjs. The service worker
caches the game shell and the Three.js script after successful loading. Other
future features/assets may also need internet until cached.
