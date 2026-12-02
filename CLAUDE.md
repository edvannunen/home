# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Context

This is **Home**, the landing page for `bier-en-brood.nl`. It's one of three sibling projects deployed on the same Hetzner + Coolify server — see `../Fietsen/CLAUDE.md` for the full family overview (De Sprong, Fietsen, Home) and shared decisions (path-based routing, local dev conventions, the planned shared-login gate in Part 3), and `../Coolify Hosting Playbook.md` for the full per-project Coolify deployment reference.

## What this is

A single static page, no build step, no framework: `index.html` + `style.css`, plain HTML/CSS. It shows the "Bier & Brood" banner and large tiles (3-column grid) that link out to the other sibling apps, in this order:
- "De Sprong" → `/de-sprong`
- "1001 Albums" → `/1001albums`
- "Fietsen" → `/fietsen`
- "Quiz" → `/quiz/` (image `img/quiz_klein.png`, trimmed + scaled from the gitignored source `img/quiz.png`) — **hidden for now** (commented out in `index.html`; the quizzes are only shared by direct link)
- "Strange Brew" → `/strangebrew/`
- "Brood met Clau" → `/brood/`
- "Snob 2000" → `/snob2000/`

Tile images are shown at most 220px tall (`.tile-art`); make new ones about 440px tall (sharp on phones), transparent PNG.

Design assets live in `img/`. Only `banner.png`, `fietsen_trans.png`, `sprong_klein_trans.png`, and `Strange Brew - logo.png` are used by the page and tracked in git — `img/Backup/`, `img/[Originals]/`, `banner_groot.png`, and the older standalone Strange Brew logo (`Strange Brew Logo - transparant.png`) are working/source files, gitignored.

## Local dev

`npx serve .` from this folder. The tile links point at the **production** relative paths (`/de-sprong`, `/fietsen`, `/strangebrew/`), so they'll 404 locally unless those apps happen to be reachable at those exact paths — same trade-off Fietsen's Part 1 documents. To test a link locally, temporarily point it at whatever port that app's dev server is using (e.g. `http://localhost:5173/de-sprong` for De Sprong's `vite dev`).

## Deploy (Coolify) — done, live at `bier-en-brood.nl`

- Application: Build Pack `Static`, Base/Publish directory `.` (repo root — no subpath, so none of Fietsen's Nginx alias/`<base>` workarounds are needed)
- Repo is public, connected via GitHub App (no deploy key needed, unlike Fietsen's private repo)
- Domain: `https://bier-en-brood.nl` (bare, no path prefix)
- `www.bier-en-brood.nl` is a **separate domain entry** on Home with "www redirect" set to "Redirect to non-www" (fixed 2026-11-12). Before that, DNS pointed `www` at the server but no app claimed it, so Traefik served its self-signed `TRAEFIK DEFAULT CERT` and browsers and virus scanners (e.g. Bitdefender's "Suspicious connection blocked") rejected it. This Coolify version's Domain settings dialog takes one domain per entry; a comma-separated list gives "Invalid URL". Verify with `openssl s_client -connect www.bier-en-brood.nl:443 -servername www.bier-en-brood.nl`: you should see a Let's Encrypt issuer and a 307 redirect to the bare domain.

**Gotcha hit during setup**: the domain root was briefly owned by the De Sprong app (its Domains field had no `/de-sprong` path suffix), so it caught every unmatched request including `/`. Fixed by scoping De Sprong's domain to `https://bier-en-brood.nl/de-sprong` first, freeing the root for Home. See `../Fietsen/CLAUDE.md` for the full story, including the Coolify "Strip Prefixes" bug that briefly broke De Sprong after that change.
