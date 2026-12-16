# etchedscripture.app

The Etched website: a splash page (`index.html`) and the privacy policy (`privacy/index.html`, served at
`/privacy`). Plain HTML and CSS, hosted on GitHub Pages. The colors come from the app's
`src/constants/theme.ts`; the policy's source is the "Etched Privacy Policy" Claude Doc
(https://claude.ai/artifact/C3FRoFmao3pp9zxNPwMneD). Update the date at the top when it changes.

Preview locally: `python3 -m http.server 4321` in this folder, then open http://localhost:4321.

## Publishing (once)

1. The repository is https://github.com/etched-scripture/etched-site (public, in the `etched-scripture` organization).
2. In the repository: Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
   The `CNAME` file sets the custom domain to `etchedscripture.app`.
3. At Porkbun (DNS for etchedscripture.app), add:
   - `A` records on the root (`@`, empty host) to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
     `185.199.111.153`
   - a `CNAME` on `www` to `etched-scripture.github.io`
   - Remove any Porkbun parking `ALIAS`/`A`/`CNAME` records on the root and `www` first. Leave the Resend email
     records (`send`, `resend._domainkey`, MX/TXT) alone.
4. Back in Settings → Pages, wait for the DNS check to pass, then tick **Enforce HTTPS** (the certificate can take up
   to an hour).

After that, every push to `main` updates the site.
