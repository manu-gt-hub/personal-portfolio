# personal-portfolio

Personal portfolio of **Manuel Gutiérrez Torrero**: Data & AI Architect · Tech Lead Data & AI Engineer at Mercedes-Benz.

**Live:** https://personal-portfolio.mgutierrezt.workers.dev

A static, trilingual (EN/ES/IT) single page: plain HTML, CSS and vanilla JS with no build step and no runtime dependencies. It is served from `public/` by Cloudflare Workers static assets.

## Sections

| Section | Content |
|---|---|
| Hero | Focus areas, summary, key figures, CV download |
| About | Profile and four focus areas |
| Experience | Mercedes-Benz roles in detail; earlier career as expandable rows |
| Impact | Selected achievements: GenAI, data volumes, lakehouse, team leadership |
| Skills | Current stack, certifications, education, languages |
| My personal projects | Carousel of GitHub projects, each with repository and docs links: RAG System (live demo on Cloudflare's free tier), LLMOps Platform (live demo on Cloudflare) and Trading Advisor (live, runs daily) |
| Beyond work | Photo carousel (no captions) and volunteering |
| Contact | Email, LinkedIn, GitHub, Malt, CV |

## Structure

```
public/                 # everything here is deployed
  index.html            # all content; English in the markup, Spanish and Italian in data-es / data-it
  styles.css            # light/dark theme tokens and layout
  main.js               # theme and language toggles, scroll reveal, hero graph, expand-all
  404.html
  _headers              # security and cache headers (Cloudflare)
  robots.txt, sitemap.xml # point search engines to the canonical URL
  assets/               # optimised images and the redacted CV
tests/                  # node:test suite, no dependencies
.github/
  workflows/test.yml    # tests + Cloudflare dry run on every PR; weekly external link check
  CODEOWNERS
resources/              # source material (CV, LinkedIn export, slides, photos); git-ignored
wrangler.jsonc          # Cloudflare Worker config (name must stay "personal-portfolio")
AGENTS.md               # content rules and context for AI agents
```

## Local preview

Any static server pointed at `public/` works:

```bash
python -m http.server 8080 --directory public   # http://localhost:8080
```

To run it exactly as Cloudflare does, with `_headers` and the 404 page:

```bash
npm install
npm run dev        # http://localhost:8787
```

## Tests

```bash
npm test
```

Requires Node 22+ and has no dependencies.

### In CI

The `test` workflow runs on every pull request, on pushes to `main`, and weekly:

| Job | What it does | Blocks merging |
|---|---|---|
| `test` | `npm test`, then `wrangler deploy --dry-run`, which builds the deployment Cloudflare would run without uploading it (catches a broken `wrangler.jsonc` or assets directory) | Yes: required by the `main` ruleset |
| `external-links` | `node tests/external-links.mjs`: every external link on the page answers (GitHub repos and live demos). The private `trading_advisor` repo is skipped too (it answers 404 to anonymous requests). LinkedIn, Malt and Instagram are skipped because they refuse automated requests | No: it depends on third-party sites, so it reports without blocking |

### Test files

| File | What it checks |
|---|---|
| `structure.test.mjs` | Required files exist; `wrangler.jsonc` serves `public/` with a 404 page; the canonical link, `og:url`, `sitemap.xml` and `robots.txt` agree on the URL; `main.js` parses; security headers; `resources/` is ignored and untracked; CODEOWNERS |
| `links.test.mjs` | Every local `href`/`src`/`srcset` and CSS `url()` resolves; in-page anchors have targets; external links are HTTPS with `rel="noopener"`; profile links are present |
| `content.test.mjs` | Title, description and `lang`; every `data-es` and `data-it` translation is filled in; the language switcher offers EN, ES and IT; elements used by `main.js` exist; images have `alt` and dimensions; no internal project names; team size wording |
| `sensitive.test.mjs` | No phone numbers, unexpected emails, API keys, tokens or credentials in tracked files; no `.env`/`.dev.vars`; only web file types and no source documents in `public/`; the published CV matches the verified redacted version; asset size budget |
| `markup.test.mjs` | Both pages are well-formed (every tag closed in order), ids are unique, no link or button nested inside a link, buttons declare a `type`; `styles.css` has balanced braces |
| `rules.test.mjs` | Rules from `AGENTS.md`: Trading Advisor last, with its out-of-sample backtest figure and limitations; harness engineering and agentic ops explained in plain words where they first appear and in the current role; projects in a fold that names every project; volume figures not repeated across sections; each card's `aria-label` matches its position; every card has status, description, facts and technologies; every card links to its repo and docs, and the live demos to the demo; the "Work in progress" tag goes with the amber status dot; roles in the timeline fold and only the current one starts open (on phones it starts folded too); older technology only inside *Earlier career*; link previews use the portfolio title, an absolute URL and no photo |

## Deployment

Cloudflare **Workers Builds** is connected to this repo:

- A merge to `main` deploys to production.
- Every other branch and every PR gets a preview URL.
- Build command: *(empty)*. Deploy command: `npx wrangler deploy`.

To deploy by hand instead: `npx wrangler login`, then `npm run deploy`.

**Custom domain:** if you add one, update the canonical link, `og:url`, `sitemap.xml` and `robots.txt` to it. In the Worker, go to *Settings → Domains & Routes → Add → Custom domain*. The domain must be on Cloudflare; the Free plan is enough.

## Governance and runbooks

- `compliance.yml` and `architecture.yml`: facts about the site, evaluated against `manu-gt-hub/governance-hub`. The repository is public and the hub private, so the workflows stay as `.github/workflows/*.yml.example` and the evaluation runs locally ([docs/runbooks/operations.md](docs/runbooks/operations.md#governance-compliance-and-architecture)).
- [docs/runbooks/](docs/runbooks/README.md): step-by-step operations, troubleshooting and recovery, usable without AI.

## Workflow

`main` is protected and owned via CODEOWNERS. Work on a branch, open a PR, let the `test` check pass, then merge.

## Editing content

- **Text** lives in `public/index.html`. Every visible string has its Spanish and Italian versions in `data-es` and `data-it` attributes on the same element. English is the default. Keep the three languages in sync; the tests fail on an empty `data-es` or a missing `data-it`.
- **Images:** keep the originals in `resources/` and export web versions to `public/assets/`. Each asset must stay under 300 KB:
  ```bash
  ffmpeg -i resources/photo.png -vf scale=640:-1 -quality 78 public/assets/photo.webp
  ```
  Give every `<img>` an `alt`, `width` and `height`.
- **Beyond work photos:** each photo is an `<img>` inside `#photosTrack`, shown at a shared height and its own aspect ratio. Add or remove one by editing that list; dots are generated by `main.js`. Keep `alt` text even though there are no visible captions.
- **Volunteering logos:** save them to `public/assets/` and replace the placeholder `<svg>` inside each `.volunteer__logo` with an `<img>`.
- **Projects carousel:** each project is one `<div class="project">` inside `#carouselTrack`, with a `.project__links` row: the repository, its docs folder and, if there is one, the live demo. A planned one is a `<div class="project is-soon">`. `main.js` turns the track into a 3D reel (the active card in front, the others turned away on either side; arrows, dots, keys, swipe or a click on a side card move it) and generates the dots and counter, so adding or removing a card needs no JS changes; update the `aria-label` "n of N" on each card.

### Replacing the CV

The CV in `public/assets/` must not contain the phone number, and its text has to be *removed*, not just covered. The PDF's text is glyph-encoded and can't be scanned reliably in CI, so the tests pin its SHA-256 instead.

1. Redact the new CV, for example with PyMuPDF `add_redact_annot` and `apply_redactions`.
2. Check that the phone number is gone from the extracted text.
3. Replace `public/assets/Manuel-Gutierrez-Torrero-CV.pdf`.
4. Update `CV_SHA256` in `tests/sensitive.test.mjs`.
