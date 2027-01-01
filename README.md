# GameWeft website source

This repository contains the static project website for GameWeft, a Windows desktop launcher developed by Zynu.

## Pages
- `index.html`: product overview and current development status
- `privacy.html`: privacy policy draft for the current development build
- `terms.html`: terms and conditions draft
- `support.html`: issue reporting and support information
- `404.html`: not-found page
- `assets/gameweft-logo.png`: supplied GameWeft logo
- `assets/favicon-32.png`: favicon made from the supplied logo
- `styles.css`: shared site styles

## Design constraints
The site uses a flat charcoal palette with restrained rose, gold and blue accents. It contains no gradients, pill-shaped controls, testimonials, review scores, fake usage metrics, stock photography, generated illustrations, cursor effects or scroll animations.

## Do not launch yet
Do not enable GitHub Pages or remove the `noindex,nofollow` metadata until every item in `LAUNCH-CHECKLIST.md` is complete. The site must remain unpublished while the custom domain, DNS verification, privacy contact and legal review are incomplete.

## Epic domain verification
Epic's ownership process requires a TXT record under a domain whose DNS records the project owner controls. A `github.io` hostname is controlled by GitHub and cannot be used to publish Epic's unique TXT ownership secret. Use a custom domain or delegated subdomain with DNS access. See `EPIC-DOMAIN-VERIFICATION.md`.

## Before launch
- Obtain and verify a custom domain with Epic.
- Connect the verified domain to GitHub Pages and confirm HTTPS.
- Replace the privacy contact placeholder with a monitored address.
- Review the privacy policy against the exact application build.
- Finalize governing-law and dispute-resolution details in the terms.
- Review all public copy, links and brand assets.
- Remove `noindex,nofollow` only after publication approval.

Never commit EOS client secrets, passwords, access tokens or private keys to this repository.