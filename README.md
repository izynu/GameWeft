# GameWeft

Official project website for GameWeft, a Windows game launcher developed by Zynu.

## Website

This repository hosts the static GameWeft project website. It is built with plain HTML and CSS and does not require a package manager or build step.

After the files are pushed, enable GitHub Pages from **Settings → Pages → Deploy from a branch → `main` → `/(root)`**.

The project website should be available at `https://izynu.github.io/GameWeft/` after GitHub Pages finishes publishing.

## Pages

- `index.html` — project overview
- `privacy.html` — privacy policy for the development build
- `support.html` — support and issue reporting
- `assets/gameweft-logo.png` — GameWeft logo

## Before Epic brand review

Replace the privacy contact placeholder in `site-config.js` with a monitored email address, confirm the privacy policy accurately describes the current launcher build, and publish the required DNS TXT record for a custom domain you control. GitHub Pages hosting on `github.io` does not itself give you DNS control over `github.io`.

Do not commit EOS client secrets, access tokens, passwords, or private configuration to this repository.
