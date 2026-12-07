# volshi.com — unified rebuild (Stitch export, hand-cleaned)

Live on `main` since 2026-11-12. The previous site is preserved
whole under `old/`. This root is the new unified site, built from the
Stitch export with every invented number/ID/hash/version stripped by
hand and verified by grep.

- `/` landing page (hero-face splash; click goes to `/home/`).
- `/home/`, `/the-system/`, `/katie/`, `/research/` (research + invest
  sections), `/invest/` redirects to `/research/#invest`.
- `/updates/` — VOLSHi Updates signup page (Buttondown).
- `/reduction/` — Footprint Reduction statement page (measured,
  Dec 7, 2026), with its PDF at `assets/reduction-statement-dec7.pdf`.
- `/mobile/*` mirrors for narrow viewports; desktop pages redirect
  there under 768px.
- French versions sit beside their pages (`home/fr/`, `katie/fr/`,
  `the-system/fr/`, `research/fr/`, `invest/fr/`, `mobile/fr/` and
  the mobile pages' own `fr/`), with `/fr/` as the French landing.
- `stitch-variants/` holds superseded Stitch generations, kept for
  reference. One stale variant (home_1) was excluded: it was the only
  file containing invented research-paper titles.
- All images are self-hosted under `assets/img/` (standing rule: never
  hotlink, never ask). The landing splash is `assets/img/hero-face.jpg`,
  carried over from the old site.
