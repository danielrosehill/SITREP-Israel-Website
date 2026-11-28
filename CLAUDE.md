# SITREP-Israel-Website: agent notes

- Do not hand-edit generated files (`index.html`, `reports/*/index.html`, `rss.xml`, `feed.json`, `style.css`, `assets/`). Change `sitrep/site.py` or `STYLE.md` in SITREP-Israel-Daily, then rebuild: `uv run python -m sitrep site-build <path to this checkout>` from that repo, commit, push.
- Source of truth per report: `reports/<date>/report.json` (newsletter subject, preheader, markdown body) plus the PDF.
- Hosting: GitHub Pages, branch `main`, root. Domain sitrepisr.com, DNS on Cloudflare (zone 14f88c2828812fb0e311adfac90cd9fe). `CNAME` is written from `SITE_DOMAIN`.
- Written by the residencehome stack `sitrep-israel-daily` (`SITE_REPO`, `SITE_TOKEN` in its `.env`). Pulls before each run, so manual commits are safe.
- Consumer: the SITREP Israel Android index app reads `/rss.xml`.
- Replaces the Next.js + Neon site (repo SITREP_ISR, last post 2026-10-07), retired because the database was queried on every page view.
