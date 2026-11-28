My presentation card, served at https://jvanecek.dev.

## Local build

```bash
docker run --rm -v "$PWD":/site -w /site -p 4000:4000 ruby:3.3 \
  sh -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Then open http://localhost:4000.

## Domain layout

DNS for `jvanecek.dev` is managed in Cloudflare. The apex hosts this site (GitHub Pages);
each other project lives on its own subdomain, wherever it is hosted.

| Name | Type | Target | Cloudflare proxy |
|------|------|--------|------------------|
| `jvanecek.dev` | A | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` | Off |
| `jvanecek.dev` | AAAA | `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` | Off |
| `www` | CNAME | `jvanecek.github.io` | Off |
| `_github-pages-challenge-jvanecek` | TXT | value given by GitHub | — |
| MX / SPF | — | created by Cloudflare Email Routing (`inbox@jvanecek.dev`) | — |

Adding a subdomain:

- **Cloudflare Pages**: add the custom domain in the Pages project; it creates a proxied
  `CNAME <sub> → <project>.pages.dev`.
- **GitHub Pages (another repo)**: `CNAME <sub> → jvanecek.github.io` (proxy off) and a `CNAME`
  file in that repo containing `<sub>.jvanecek.dev`. Repos without their own `CNAME` are served
  under `jvanecek.dev/<repo>` instead.
- **DigitalOcean droplet**: `A <sub> → <reserved IP>`; either proxied with SSL "Full (strict)" and a
  Cloudflare Origin Certificate, or proxy off with Caddy/certbot on the server.

Rules:

- No wildcard (`*`) records: they allow subdomain takeover.
- Keep the domain verified in GitHub (account Settings → Pages); this protects the apex and every
  subdomain from being claimed by another GitHub Pages site.
- Records pointing to GitHub Pages must have the proxy off, or GitHub cannot issue the certificate.
- `.dev` is HSTS-preloaded: every subdomain must serve valid HTTPS.
