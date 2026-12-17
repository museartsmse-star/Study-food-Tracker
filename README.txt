WEEKLY STUDY + CALORIE TRACKER

Files:
- index.html: the app
- manifest.json and sw.js: install/offline support

Important:
This is a small Progressive Web App (PWA). For a true Android "Add to Home screen" install,
the files need to be served from an HTTPS website (or localhost). Opening index.html directly
from Downloads may let you use it in a browser, but usually will not provide a proper install option.

Quick route:
1. Upload the three files to a static HTTPS host (for example, a GitHub Pages site).
2. Open the resulting HTTPS address in Chrome on Android.
3. Open Chrome menu (⋮) and choose "Install app" or "Add to Home screen".

Entries are stored in browser local storage on that device. Clearing site data can erase them.
The calorie tracker only totals estimates you enter; it does not prescribe a calorie target.
