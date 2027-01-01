# etchedscripture.app

The Etched website: a splash page (`index.html`) and the privacy policy (`privacy/index.html`, served at
`/privacy`). Plain HTML and CSS, hosted on GitHub Pages; every push to `main` updates the site.

`share/index.html` is where shared links land (`/share?u=<handle>`, a friend request) for people without the app.
With Etched installed, iOS opens every `/share` link in the app instead, because of
`.well-known/apple-app-site-association` (the app's side is `ios.associatedDomains` in bible-memory's `app.json`).
Android does the same because of `.well-known/assetlinks.json` (the app's side is `android.intentFilters`). It lists the
SHA-256 fingerprint of each key the app is signed with: the upload key now, and Google Play's app signing key once
the app is in Play Console.
Keep `.nojekyll`: without it GitHub Pages leaves `.well-known` out.

The colors match the app's palette. When the privacy policy changes, update the date at the top of the page.

Preview locally: `python3 -m http.server 4321` in this folder, then open http://localhost:4321.
