# GameWeft website source

This repository contains the static project website for GameWeft, a Windows desktop launcher developed by Zynu.

## Pages

- `index.html` - product overview and current development status
- `privacy.html` - privacy policy draft for the current development build
- `terms.html` - terms and conditions draft
- `support.html` - issue reporting and support information
- `404.html` - not-found page
- `assets/gameweft-logo.png` - supplied GameWeft logo
- `assets/favicon-32.png` - favicon made from the supplied logo
- `styles.css` - shared site styles

## Design constraints

The site uses a flat charcoal palette with restrained rose, gold and blue accents. It contains no gradients, pill-shaped controls, customer testimonials, review scores, fake usage metrics, stock photography, generated illustrations, cursor effects or scroll animations. All visual branding uses the supplied GameWeft logo.

## Do not launch yet

GitHub Pages must remain disabled until all items in `LAUNCH-CHECKLIST.md` are complete. The pages currently carry `noindex,nofollow` metadata. Do not remove it until the custom domain is connected and verified, the content is reviewed, and the owner approves publication.

## Epic domain verification

A GitHub Pages address under `github.io` is hosted by GitHub, and the project owner cannot add records to GitHub's DNS zone. Epic's domain verification requires a TXT record under a domain whose DNS records the project owner controls. Use a custom domain or a delegated subdomain for which the owner has DNS access. See `EPIC-DOMAIN-VERIFICATION.md`.

## Before launch

- Add and verify the custom domain with Epic.
- Connect that domain to GitHub Pages and test HTTPS.
- Replace the privacy contact placeholder with a monitored address.
- Review the privacy policy against the exact application build.
- Finalize the governing-law and dispute-resolution language in the terms.
- Review all public copy, links and branding.
- Remove `noindex,nofollow` from every page only after launch approval.
- Remove the pre-launch lock files only after the checklist is complete.

Do not commit EOS client secrets, passwords, access tokens, private keys or other credentials to this repository.

## Local preview

Open `index.html` directly in a browser or serve the folder with any static HTTP server. The site has no package manager or build step.
