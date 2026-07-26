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
- `layouts/index.html` — the landing page (one file, zero-JS).
- `layouts/_partials/screenshot.html` — renders one app screenshot: dark bezel,
  1x/2x WebP `srcset`, intrinsic `width`/`height` so nothing reflows on load.
- `assets/screenshots/` — screenshot **sources**; Hugo resizes and converts these
  at build time, so they are never served as-is.
- `static/` — files served verbatim (`logo.svg`, `CNAME`).

## Screenshots

Drop a PNG into `assets/screenshots/` and reference it from a `screenshot.html`
partial call in `layouts/index.html`. Sources should be at least **2304 px** wide
— twice the 1152 px display width — and cropped to the app viewport, with no
browser chrome. Hide the bookmarks bar (`Ctrl+Shift+B`) before capturing; it is
easy to leak personal bookmarks into a marketing shot.

The app's operate and map views are dark-only, so screenshots are dark by
design and the bezel is dark to match. Don't mix in light-theme shots.

A figure whose source PNG is absent is **skipped at build time** with a warning,
so a slot can be wired up before the screenshot exists. `operate-phone.png` (the
phone/CW tile board) is currently such a slot.

## Deploy

Static output in `public/` is served by a Pages host (TBD — GitHub / Cloudflare /
Netlify) at the custom domain `station-manager.org`.

## Licensing

Site templates and CSS, like the Station Manager software, are **GPL-3.0-only**.
Prose and screenshots are © the author; reuse under CC-BY-4.0 unless noted otherwise.
