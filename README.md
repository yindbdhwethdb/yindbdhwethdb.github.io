# Study mirrors — Mona gaze · winc.si

Mirrored 2026-12-15 for studying web animation. Unofficial, non-commercial,
`noindex`. All artwork/content belongs to the original owners.

## Contents (`site/`)

- `index.html` — landing page linking both mirrors.
- `mona/` — GitHub homepage mascot **Mona the Octocat** rebuilt as a cursor-gaze
  page. The model is GitHub's own `mona-smile.glb` (218 KB, mirrored from
  github.githubassets.com); the page code here is an original reimplementation
  (Three.js, vendored under `mona/vendor/` with its MIT license) matching the
  homepage behaviour: yaw ±30°, pitch ±15°, resting pitch −0.2 rad, mirrored
  half-model, five swaying tentacles, blinking, square particles.
- `winc/` — full mirror of https://winc.si/ : all 54 sitemap pages
  (en + zh-cn: home, downloads, sponsor, manual) plus CSS/JS/fonts/images,
  so its animations run offline. Regenerate with `python3 mirror_winc.py`.
  - `robots.txt` disallows `/releases/`, so download binaries are **not**
    mirrored; those links point back to winc.si.
  - Analytics (GTM, Cloudflare beacon) stripped; unofficial-mirror badge and
    `noindex` injected; root-absolute URLs rewritten relative, so it works
    under any subpath.
  - Legacy `.woff` font duplicates removed (woff2 kept) to slim the deploy.

## Deploy

### GitHub Pages (primary)
Push `site/` contents to the root of a public repo and enable
Settings → Pages → Deploy from branch `main` / root.
`.nojekyll` is included (required, otherwise Jekyll drops `winc/_astro/`).
Intended repo: `yindbdhwethdb/yindbdhwethdb.github.io`
→ https://yindbdhwethdb.github.io/ , `/mona/`, `/winc/`.

Note: the Muse GitHub connector cannot create/fork repositories
(`403 Resource not accessible by integration` — the app lacks repo-admin
permission), so the empty repo must be created once in the GitHub web UI
(and selected in the Muse GitHub App installation) before Muse can push,
or the files uploaded via the web UI / git with the owner's credentials.

### Cloudflare Worker (fallback)
`wrangler.toml` at this folder's root serves `site/` as Workers static assets:

```sh
npx wrangler deploy        # -> https://site-mirrors.<account>.workers.dev/
```

Or connect this repo in Cloudflare dashboard → Workers & Pages → Create →
import the GitHub repo with build output directory `site`.
