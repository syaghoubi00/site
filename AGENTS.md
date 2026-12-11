# Repository instructions

This repository serves `https://zags.dev`. `MIGRATION_PLAN.md` records the Hugo baseline, public routes, and proposed Astro and Cloudflare Workers migration.

## Branch and deployment safety

- Use a separate branch for migration work. Keep `main`, production deployments, DNS, and Cloudflare custom domains and routes untouched unless the owner explicitly authorizes a separate cutover.
- Verify external build and deployment triggers before publishing a migration branch or Worker preview. Use an isolated Worker name for an authorized preview.
- Keep the Hugo baseline reproducible until migration parity is verified. Keep binaries, build outputs, caches and credentials out of Git.

## Content and URLs

- Preserve every published article, paper, standalone page and the Quotes section with its original text, metadata, dates, images, citations and code examples.
- Use the audited sitemap and build output to verify canonical paths, legacy aliases, heading fragments, image URLs, RSS feeds, the search JSON contract and 404 behavior. Preserve trailing slash behavior and confirm HTTP status and redirects in the hosting environment.
- Preserve case and spelling in displayed tags while keeping existing lowercase term URLs. Retain per-page cover, navigation and noindex behavior.
- Review rendered output after any Markdown conversion. Pay particular attention to the collapse shortcodes, the internal link to the binary download heading, and escaped currency. Keep comments inactive unless explicitly requested.

## Verification

- For Hugo, initialize `themes/PaperMod` with `git submodule update --init`. Use Hugo Extended 0.145.0 for baseline generation and follow the command in `MIGRATION_PLAN.md`.
- For Astro, once implemented, use the checked-in lockfile, run the production build and compare it against the baseline before reviewing any Worker preview.
- Check direct requests to routes and assets along with browser interactions. Record any deliberate parity exception with the affected URL and supporting evidence.
