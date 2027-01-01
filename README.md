# Catalyst Vector Landing

Private source repository for the Catalyst Vector AIA landing page.

- Live: https://catalystvector-bio.vercel.app
- Deployed via Vercel CLI to project `catalystvector-bio` on 2026-12-22, then Git-connected to this repo the same day; production deploys come from pushes to `main`
- Source snapshot: `index.html` exact live source at creation, plus hero assets `blueprint-cecil-wave-hero-silent.mp4` and `hero-suit-poster.webp` (binary assets uploaded separately; GitHub connector snapshot is UTF-8 only)
- Deploy notes: static site, no build step, no secrets. Verify live URL returns 200 and wave/carousel/Spotlight/schema present after any deploy.
- Never-delete: keep/archive all Catalyst Vector business/branding work and variants; do not delete this repo or its assets.

## Recent changes

- **2027-01-01 — Hub copy pass (Lucy):** hero metric corrected 08 → 09 products in the lineup (nine product cards: SecDork, Aegis, ReelMind, VideoSuite, Veloce, MindStudio, AST Forge, PyCLI, ReelSwap); principles renumbered 04 → 03 / VELOCITY (three cards: 01 Purpose, 02 Control, 03 Velocity); AST Forge pricing corrected to the live product's plans — Pro $15/mo · Team $39/mo, Starter free — in both the featured slide and the product modal (Cecil confirmed $15/$39 Jan 1, 2027; the old credit-pack framing 50/$5 was dropped). Verified against the live source at commit 3b8310a. No other copy changed: the VectorHook link, the January launch-run dates (MindStudio Jan 5, ReelMind Jan 12, AST Forge Jan 19, 2027), and the GitHub/contact links were already correct on the live page.
- **Status:** static site, no build step, no secrets. Next: the one open call is Cecil's — whether NanoEdit and VectorOne join the lineup as cards. (Contact is settled: the footer already shows his Gmail.)
