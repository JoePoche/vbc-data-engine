# VBC Data Engine (prototype)

Static, single-file web app. No server, no external data calls; fonts from Google Fonts.

## Host on GitHub Pages at risecapital.co.za
1. Create a repository (e.g. `vbc-data-engine`) and add `index.html`, `CNAME`, `.nojekyll`.
2. Settings → Pages → Deploy from branch `main`, folder `/ (root)`.
3. At the DNS provider for risecapital.group add: `A records @ → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153; CNAME www → joepoche.github.io`
4. Back in Settings → Pages, tick **Enforce HTTPS** once the certificate is issued.

## Notes
- Country data: IMF WEO (Oct 2026); external debt service via Debt Justice (Jan 2026).
- Deal pipeline, portfolio series and exit signals are anonymised samples.
- `noindex` is set so search engines do not list the page. It is still public to anyone with the link; do not add client names or confidential terms.
