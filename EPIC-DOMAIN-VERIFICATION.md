# Epic domain verification checklist

Official Epic documentation: https://dev.epicgames.com/docs/epic-online-services/accounts-and-social/eos-epic-account-services/brand-review/domain-verification

## Before starting
- Choose a custom domain or delegated subdomain whose DNS records you can edit.
- A github.io address is controlled by GitHub. You cannot publish Epic's unique TXT ownership record in that DNS zone.
- Do not enable GitHub Pages or launch this website before the domain and legal pages are ready.

## Verification
1. In Epic Developer Portal, select the Zynu organization.
2. Open Organization Settings, then Domains.
3. Add the exact custom domain or delegated subdomain you control.
4. Copy the TXT record host/name and value supplied by Epic.
5. Open the DNS manager at the domain registrar or DNS provider.
6. Add the TXT record exactly as Epic specifies.
7. Save the record and allow DNS propagation.
8. Return to Epic and run the TXT verification check.
9. After verification, connect the same domain to GitHub Pages and test HTTPS.
10. Use the exact verified hostname in Epic Brand Settings. Do not mix the apex domain and www hostname.

## Website requirements before brand review
- Public product overview that accurately describes GameWeft.
- Public privacy policy at the final custom-domain URL.
- Public terms and conditions page.
- A monitored privacy contact address.
- Favicon and consistent project identity.
- Final manual review of copy, links and disclosures.

Do not publish the site or submit brand review while LAUNCH-CHECKLIST.md contains incomplete owner actions.