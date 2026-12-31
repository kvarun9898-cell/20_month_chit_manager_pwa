# 20-Month Chit Manager PWA — PIN prompt update

The PIN fields now use numeric text input with visual masking and autocomplete disabled to reduce Chrome password-manager save prompts. This is a browser UX workaround; Chrome may still display its own prompts depending on device settings.

Deploy all files to the root of the existing GitHub Pages repository, replacing the old files. Keep `index.html`, `manifest.json`, and `sw.js` together. Then open the GitHub Pages URL in Chrome and refresh. If an old cached page remains, clear the site's cache or unregister its service worker, then reload.

This remains a local-device prototype. The PIN is not strong authentication and the data is stored in browser local storage. Do not use it for real chit financial records until cloud authentication, database access policies, backups and legal compliance are implemented.
