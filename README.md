# Omar's Apps (ওমরের অ্যাপ) — website

Static website showcasing Omar's eight Android apps (developer: Omor Faruk), with direct APK
downloads for seven of them. Nurul Quran downloads via APKPure because of
its large file size.

- `index.html` — the whole site in one self-contained file (inline CSS/JS,
  no external dependencies). Bangla by default, with a বাংলা/EN toggle and
  a category filter.
- `downloads/` — the APK files the download buttons link to.
- `.nojekyll` — tells GitHub Pages to serve the files as-is.

## Publishing (GitHub Pages)

Push this folder as the `apps` repository, then in the repo settings set
Pages source to the `main` branch, root folder. The site will be at
`https://bewithanik.github.io/apps/`.

## Updating an app

1. Replace the APK in `downloads/` with the new build (keep the same
   filename, or update the link in `index.html` if the name changes).
2. In `index.html`, update that app's version and size text — both the
   `data-bn` value (Bangla digits, e.g. `সংস্করণ ১.২.৩` · `৩.৫ এমবি`)
   and the `data-en` value (e.g. `Version 1.2.3` · `3.5 MB`), plus the
   visible text between the tags.
3. Commit and push; GitHub Pages redeploys automatically.
