# Product Roadmap — Croydon Chicken Mile

The entire site is currently one page — a Leaflet map and a list of shops in `index.astro`. The
biggest lever is giving each shop its own shareable, crawlable page, the same way the site's
map already treats each one as a distinct point. Everything below is scored against four jobs:

- **Acquisition** — brings new visitors in
- **Engagement** — deepens a single visit
- **Retention** — earns a repeat visit
- **Fun** — no metric, just delight

Every feature is broken into a **PR sequence** — each step small enough for a human to review in
about 15 minutes. Genuinely atomic changes are left as one PR. Tick a step off once its PR merges.

## Now (ship in weeks — reuses existing infra)

### 1. Individual shop pages — *Acquisition, Fun*
Each chicken shop gets its own URL, not just a map marker and a list entry.

- [x] **One PR.** Static per-shop pages under `chicken-shop/[slug].astro`, built from whatever shop
  data already backs `index.astro`'s list/map — self-contained, reuses existing content.

### 2. Share button — *Acquisition, Fun*
A one-tap share link on each shop page (depends on feature 1 existing first).

- [x] **One PR.** A share component using the Web Share API with a URL/text fallback, added to the
  shop page template from feature 1.

### 3. Shop structured data — *SEO, Acquisition*
LocalBusiness/Restaurant structured data on each shop page so it can surface directly in search.

- [ ] **One PR.** A single JSON-LD block added to the shop page template — no new logic.

## Next (this quarter — more content, needs more shops written up first)

### 4. More shops — *Acquisition, Fun*
The roadmap's biggest lever beyond structure is simply more content — more shops written up in
the site's tongue-in-cheek voice.

- [ ] **Not a PR — a content task.** Write up any chicken shops on the mile not yet covered, in the
  existing voice. Raise as a GitHub issue rather than a PR, since it's editorial writing, not
  code.

### 5. "Tourist board crossover" link — *Acquisition*
A simple outbound link/mention connecting to the standalone `croydon-tourist-board` site, if the
user wants the two connected.

- [x] **One PR, only once confirmed with the user** — don't assume the two sites should cross-link
  without asking first, since they're separate repos with no shared infra today.

## Yarn 4 migration — *Tech debt*

Yarn 1 is frozen (security fixes only), and Cloudflare Workers Builds defaults to Yarn 4. Until this
is done, a Cloudflare build needs `"packageManager": "yarn@1.22.22"` to stay on Yarn 1. Migrate the repo.
**This repo is the trial run.** Do it first; the other repos wait until it has landed cleanly.

- [ ] Switch to Yarn 4 in one PR: `corepack enable` + `yarn set version stable`; add `.yarnrc.yml` with
  `nodeLinker: node-modules` (not Plug'n'Play); set `packageManager` to the exact Yarn 4 version; replace
  glob `resolutions` keys (`**/pkg` → `pkg`); regenerate `yarn.lock`; in CI run `corepack enable`
  before install and change `--frozen-lockfile` to `--immutable`. The lockfile diff is big but mechanical,
  so keep everything else out of this PR. Check that install, build, lint and tests pass locally and on the
  hosting build.
- [ ] Update docs and scripts for Yarn 4 commands (`yarn upgrade` → `yarn up`, README setup steps).

---
*Croydon Chicken Mile — product roadmap, 2 September 2026*
