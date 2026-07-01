# station-manager.org

Marketing site for **[Station Manager](https://github.com/ColonelBlimp/station-manager)** —
free, open-source Linux station-management software for amateur radio. A static
[Hugo](https://gohugo.io) site, deployed to <https://station-manager.org>.

It is deliberately a single landing **page**, not a documentation site — the
operator manual ships with the app itself.

## Develop

```sh
hugo server    # live preview at http://localhost:1313
hugo           # build the static site into ./public
```

Requires Hugo **extended** (0.16x+).

## Structure

- `hugo.toml` — site config.
- `content/_index.md` — home page front matter (title / description).
- `layouts/index.html` — the landing page (self-contained, zero-JS, inline CSS).
- `static/` — static assets (logo, screenshots, `CNAME` once the host is chosen).

## Deploy

Static output in `public/` is served by a Pages host (TBD — GitHub / Cloudflare /
Netlify) at the custom domain `station-manager.org`.

## Licensing

Site templates and CSS, like the Station Manager software, are **GPL-3.0-only**.
Prose and screenshots are © the author; reuse under CC-BY-4.0 unless noted otherwise.
