# AGENTS.md

This file provides guidance to coding agents working in this repository.

## What this repo is

Personal site, an Astro + Tailwind static site served at drvd.nl (custom domain via `public/CNAME`, DNS proxied through Cloudflare) and hosted on GitHub Pages. Deploys via GitHub Actions (`.github/workflows/deploy.yml`, using `withastro/action` + `actions/deploy-pages`) on push to `main` — the repo's Pages source is set to "GitHub Actions", not "Deploy from a branch".

## Working agreements

- Never commit or push, and don't offer to: the repo owner always does both personally. Leave finished changes uncommitted in the working tree and summarise what changed.

## Commands

- `npm run dev` — local dev server with hot reload (default `localhost:4321`)
- `npm run build` — static build to `dist/`
- `npm run preview` — serve the built `dist/` output locally, to sanity-check before pushing

Node is pinned via `.tool-versions` (asdf) — install with `asdf install` if the pinned version isn't already present.

## Dependency upgrades

`package.json` has a temporary `overrides` block (added 2026-12-30). It forces `svgo` (pulled in by Astro) onto `css-select` 7 and `css-what` 8, because svgo 4.1.0 still asks for older majors with known `npm audit` advisories in `css-what` and `domutils`.

At every upgrade round, check whether it can go:

1. `npm pkg delete overrides`
2. `npm update --save`
3. `npm audit`

- No `css-what`/`domutils` advisories left: leave the override out, check `npm run build`, and delete this note.
- Advisories are back: put the `overrides` block back and run `npm install`. Don't use `npm audit fix --force`; it downgrades Astro to an old major.

## Structure

- `src/pages/*.astro` — file-based routing; each file is a route (`src/pages/about.astro` → `/about`)
- `public/` — copied verbatim into the build output, no processing. `CNAME` lives here for this reason.
- `src/styles/global.css` — Tailwind's entrypoint (`@import "tailwindcss"`, Tailwind v4's CSS-first config, no `tailwind.config.js`). Not imported anywhere yet.

## Design conventions

- The landing page (`src/pages/index.astro`) uses its own hand-written, component-scoped `<style>` block rather than Tailwind utility classes — it's a bespoke one-off design, not something a utility framework helps with. Tailwind is available for future pages/content that would actually benefit from it; don't retrofit the landing page onto it without being asked.
- Keep the site's tone deliberately low-key/non-promotional (no resume-style content, no CTAs) — this was a specific choice, not an oversight. Check before adding portfolio/CV-style sections.
