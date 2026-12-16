# AGENTS.md

Static archive of the discontinued Loupedeck marketplace, plus a static `loupedeck.com` replacement. Hosted on GitHub Pages and GitHub Releases. No backend. No build step for the pages.

## Layout

- `index.html`: legacy listing (software 5.8 and older). Hand-maintained, not generated.
- `notice.html`, `account-notice.html`, `signin/`: discontinuation notices.
- `marketplaces/v59/index.html`: v5.9 listing. Generated.
- `marketplaces/v59/notice.html`: hand-written, not generated.
- `data/`: `marketplaces.json` registry. Per marketplace: `manifest.json`, `file-hashes.csv`, `validation-report.md`.
- `website/`: standalone `loupedeck.com` replacement. Excluded from Pages by `_config.yml`.
- `tools/marketplace/`, `tools/website/`: Node scripts (Node 20+, no dependencies).
- Gitignored local folders: `working/`, `docs/`, `.claude/`, `CLAUDE.md`.

## Assets are not in this repo

- Packages (`.lplug4`, `.licons`, etc.) live in GitHub Releases: `https://github.com/Logitech/Loupedeck-Marketplace-Legacy/releases/download/<tag>/<file>`.
  - Legacy listing: tag `v1.0`.
  - v5.9: tag `marketplace-v59`.
- Software installers are listed in `tools/website/installers.json`. They are hosted on `support.loupedeck.com`.
- Never commit binaries.

## v5.9 pipeline

Run from the repo root. Every script takes an optional marketplace id as its first argument. It defaults to `v59`.

1. `node tools/marketplace/fetch-source-data.mjs`: fetches source JSON into `working/source/`. Needs network access.
2. `node tools/marketplace/normalize-marketplace.mjs`: reads `working/source/`. Writes `data/v59/manifest.json`.
3. `node tools/marketplace/download-packages.mjs [--force] [--timeout-ms N]`: downloads to `working/packages/v59/`. Updates the manifest and `file-hashes.csv`.
4. `node tools/marketplace/validate-marketplace.mjs`: writes `validation-report.md`. A report only. Generate does not depend on it.
5. `node tools/marketplace/generate-static-page.mjs [--registry P] [--manifest P] [--output P]`: reads `marketplaces.json` and `manifest.json`. Writes `marketplaces/v59/index.html`.

`working/` is gitignored and absent on a fresh clone. Step 2 fails without step 1. Step 5 needs only the committed data.

Rules:
- Do not hand-edit `marketplaces/v59/index.html`, `manifest.json` or `file-hashes.csv`. Change the data or the generator, then regenerate.
- The source APIs may be offline. Do not re-run step 1 over existing data without asking.

## Checks

- `node tools/website/check-site.mjs`: local links, anchors, fonts. Add `--online` for public URLs.
- Preview: `python -m http.server 4173 --bind 127.0.0.1`, then open `/website/`.
- CI (`website-preview.yml`) runs the local check and packages `website/`. It does not deploy.

## Conventions

- Local images and fonts only. No tracking or third-party scripts.
  - Exception: `index.html` loads `marked` from jsDelivr.
- HTTPS links only in `website/` and hand-written pages.
  - Generated listings may contain `http://` from plugin descriptions.
- Favicon set lives in `assets/favicon/` (SVG, 32 px PNG, apple-touch icon). Use relative `<link>` tags. The site is served under a project-page prefix. The generator head template adds them to `marketplaces/v59/index.html`. `website/` and `signin/` keep their own icon.
- Do not upload `tools/`, `working/` or installer binaries as website assets.
- Details: `README.md`, `tools/website/README.md`.
