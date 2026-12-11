# Hugo to Astro migration plan

## Audit baseline

Audited `syaghoubi00/site` main at `d9ed1b5e8303886bff48e1f9fa25343e16d430fc` with PaperMod at `3e5362100777a9426e05ef30e972800cabb54f21`. On 2026-12-11, the canonical path set from a clean Hugo production build matched [the live sitemap](https://zags.dev/sitemap.xml) exactly (54 paths). The live home stylesheet and search script fingerprints also matched the build. The remaining inventory comes from the repository and generated output, with selected live status checks. It does not establish all dashboard settings or every historical redirect.

Baseline reproduction from the audited checkout:

```sh
git submodule update --init
hugo version
```

Use Hugo Extended **0.145.0** for the baseline. The pinned theme built at that version. Extended 0.146.7 and 0.147.9 failed resolving PaperMod's social metadata image partial under Hugo's newer template lookup rules. PaperMod declares a minimum of 0.125.7. The repository does not pin the deployed Hugo version.

## Content and public routes

There are 15 Markdown sources. Retain the original body, front matter semantics, images, and public paths.

| Source | Canonical public paths |
| --- | --- |
| Site configuration | `/` (profile, biography lines, social links, Blog and Papers buttons) |
| Root Markdown | `/about-me/`, `/archive/`, `/contact/`, `/search/` |
| Section index with body and no front matter | `/quotes/` from `content/quotes/_index.md` |
| Blog section | `/posts/` |
| Four posts | `/posts/a-wild-blog-appeared/`, `/posts/ansible-as-root-or-user/`, `/posts/ansible-dependency-problems/`, `/posts/improving-git-commits/` |
| Paper section | `/papers/` |
| Six papers | `/papers/addiction-behavioral-and-neural-predispositions/`, `/papers/foundations-of-reality/`, `/papers/insider-trading/`, `/papers/open-vs-closed-source/`, `/papers/strategic-cloud-adoption/`, `/papers/verbal-nonverbal-decision-influence/` |
| Taxonomy indexes | `/tags/` and the empty `/categories/` |
| Tag terms | 34 canonical paths listed below |

Each term uses `/tags/{slug}/`. The terms are:

```text
academic addiction ansible automation behavior cli closed-source
cloud-computing communication compliance corporate-governance data-management
development devops git homelab hugo infrastructure-as-code insider-trading
it-infrastructure it-strategy legal-frameworks licensing-models neuroscience
ontology open-source philosophy reality regulatory-mechanisms research school
securities-regulation security terraform
```

| Other public surface | Observed behavior or artifact |
| --- | --- |
| RSS, 40 feeds | `/index.xml`, plus `index.xml` under `/categories/`, `/posts/`, `/papers/`, `/quotes/`, `/tags/`, and all 34 tag terms. Preserve feed paths, item URLs/GUIDs, chronology, dates, and payload semantics. |
| Search index | `/index.json` has 12 entries and fields `title`, `content` (plain text), `permalink`, and `summary`. It includes About and Contact despite their noindex metadata. Archive, Search and the Quotes section are absent. |
| Pagination, 37 aliases | `page/1/` under Posts, Papers, Quotes and the 34 term lists. Hugo emits a noindex HTML meta refresh, with a 200 observed for `/posts/page/1/`. No page 2 was built. Preserve the aliases and destinations. |
| Sitemap, robots and errors | `/sitemap.xml`. Hugo builds `404.html`. Live `/404.html` redirects with 308 to `/404`, which returned 200 directly. An unknown path returned 404. Live `/robots.txt` returns 200 with Cloudflare-managed content signals commentary, while Hugo did not emit a robots file. Preserve actual crawler directives and check the preview and custom domain separately. |
| URL normalization | Live `/about-me`, `/index.html`, and `/posts/index.html` returned 308 to their trailing-slash canonical equivalents. Test direct requests and query-string retention at the Workers layer. |
| Static media | `/assets/favicon.ico`, `/pfp.jpg`; `one-does-not-simply.jpg` and `wild-pokemon-appears.jpg` under `/posts/a-wild-blog-appeared/images/`. Keep the two generated cover image URLs in the same directory, `wild-pokemon-appears_hu_ab2a746399c4cdff.jpg` and `wild-pokemon-appears_hu_c55be8b8d0355a6e.jpg`. About uses a Squarespace CDN image with alt text and photographer attribution. |
| Theme assets | The baseline emitted one fingerprinted stylesheet and one fingerprinted search script under `/assets/css/` and `/assets/js/`. Capture those URLs from the live markup and retain the old assets during cutover for cached Hugo pages. |

## Features, dependencies and deployment

- **Hugo configuration.** `config/_default/` defines en-us, Git metadata, emoji, Chroma line numbering and CSS classes, menu order (Archive, Search, Tags, About, Contact), and home HTML/RSS/JSON outputs. `config/production/` sets `https://zags.dev`, production metadata and share buttons. The archetypes and Prettier YAML support authorship. No JavaScript package manifest or lockfile exists.
- **PaperMod.** MIT-licensed Git submodule supplies layouts and CSS, light/dark theme, profile page, section and taxonomy lists, chronological archive, heading anchors, table of contents, breadcrumbs, reading time, code copy, adjacent entry links, RSS links, social/share icons, and SEO metadata (including canonical, Open Graph and structured data). Site CSS extends syntax highlighting. Preserve per-page cover and metadata flags. About and Contact hide metadata, share and breadcrumbs and specify noindex. The edit link points to `tree/master/content` although the default branch is `main`; verify its destination and treat any link correction as an explicit change.
- **Search.** PaperMod bundles Fuse.js 7.0.0. Match the title, permalink, summary and content keys, threshold 0.4 and limit 10, including keyboard navigation and empty-query behavior.
- **Markdown.** Preserve citations, fenced code, footnotes, punctuation, case and order of labels, and section heading IDs. The Git commits post has five Hugo `collapse` shortcodes and a `ref` to `/posts/a-wild-blog-appeared/#streamlining-the-binary-download`. Preserve rendered summaries and disclosure contents. Date fields include quoted strings and bare YAML dates. Several papers escape currency dollar signs.
- **Optional integrations.** Local partials reference jsDelivr KaTeX 0.16.21 and Mermaid 11, with a Mermaid render hook. The pinned theme has no calls to those partials and the current corpus has no Mermaid fences. Confirm rendered behavior before introducing either library, and keep literal currency. Production sets `comments: true`, but the Disqus shortname is commented out. Leave comments inactive.
- **Hosting.** Live responses have Cloudflare headers. Repository configuration identifies the canonical domain and Hugo output conventions (`public/` ignored), but contains no checked-in GitHub Actions, Cloudflare Workers/Pages manifest, or deployment scripts. The host product, connected branch, build command/version, preview rules, DNS/routes, dashboard headers/redirects and deployment credentials remain unverified. Obtain those settings from the site owner before any remote deploy or cutover.

## Proposed Astro and Cloudflare Workers architecture

Use Astro static output with directory-format pages and explicit trailing-slash canonical URLs. Define build-time content collections for posts, papers and standalone content, including the front-matter-free Quotes body with explicit route metadata. Keep source identity separate from the canonical slug and use a shared list of route records to generate lists, archive, tags, feeds, sitemap and search. Normalize supported dates consistently and source revision dates from full Git history or a frozen baseline. Use explicit overrides for any Hugo heading ID that differs from Astro. Keep the Markdown bodies as Markdown, with a small converter or remark plugin for the two Hugo shortcode forms. Keep compatibility media paths in Astro's `public/`.

Use shared Astro components for profile, navigation, articles, SEO, footer, lists and archive. Recreate the existing Fuse index and page interaction with pinned Fuse.js. Use Shiki or equivalent build-time highlighting, verifying line numbers, copy behavior and raw code. No database, SSR, or Cloudflare bindings are needed for current features.

Deploy Astro's `dist/` as **Workers Static Assets** using a checked-in `wrangler.jsonc`, a pinned Wrangler dependency and a pinned compatibility date. Use an asset-only Worker with `assets.directory` set to `./dist`, `html_handling` set to `force-trailing-slash`, and `not_found_handling` set to `404-page`. Use an isolated preview Worker name and no custom domain/routes during migration. Verify the asset handler against the route matrix, including explicit `index.html`, missing files, the direct `/404` behavior, and slash handling for XML/JSON. Add narrow redirect rules or a small Worker front controller only for observed behavior the asset handler cannot reproduce. Keep canonical metadata on `https://zags.dev` and prevent preview indexing. Keep the existing production host and domain association in place until a separately authorized cutover. [Astro on Cloudflare](https://docs.astro.build/en/guides/deploy/cloudflare/) · [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) · [HTML handling](https://developers.cloudflare.com/workers/static-assets/routing/advanced/html-handling/)

## Implementation and acceptance

1. Capture the Hugo build and a read-only live status/header baseline. Freeze the 54 URL paths, 40 feeds, 37 aliases, search index membership, and public assets as migration fixtures. Extract heading IDs, canonical and robots metadata, internal links, normalized article text, and representative mobile and desktop screenshots. Record existing discrepancies separately before changing them.
2. On a separate implementation branch, scaffold Astro, pin Node and package versions, commit the lockfile, and add clean-install/build checks. Import all 15 sources and preserve path and metadata contracts. Build the static views, taxonomy pages, feeds and assets before adding interaction.
3. Implement search, shortcode rendering and presentation parity. Test all feeds as XML, compare item IDs and links, confirm search includes the same content and returns relevant results, and exercise theme switching, keyboard search, collapsibles, code copy, TOC, breadcrumbs, share and next/previous links.
4. Run CI on the branch without publishing production. Fail on a missing canonical path, unexpected redirect, changed article body, broken internal fragment, changed robots policy, broken asset, feed or index output, or a missing-page response other than 404. Check status, Location, MIME type, canonical and cache headers under Wrangler and again on an isolated Worker preview, if authorized. Verify the live Cloudflare rules before selecting any compatibility overrides.
5. Prepare an owner-approved cutover runbook with the existing host configuration, DNS/route ownership, last good deployment ID and a rollback rehearsal on the preview. A future cutover should smoke-test canonical HTML, slash redirects, RSS, search, static assets and 404 immediately after routing changes. If parity checks fail, restore the previous domain association or routing configuration and verify the Hugo site is serving again. Production deployment and merging into main are outside this audit.
