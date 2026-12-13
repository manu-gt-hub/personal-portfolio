# Operations

## Set up a machine

Needs git and Node.js 22+. No dependencies to install for the tests.

```bash
git clone https://github.com/manu-gt-hub/personal-portfolio.git && cd personal-portfolio
npm test                                            # offline, node:test only
python -m http.server 8080 --directory public       # preview, offline: http://localhost:8080
npm install && npm run dev                          # as Cloudflare serves it: http://localhost:8787
```

`resources/` (CV, LinkedIn export, photos) is git-ignored: copy it from your own backup; it is
never in the repository.

## Everyday flow

```bash
git switch main && git pull
git switch -c content/<slug>
# edit public/index.html (EN in the markup, ES/IT in data-es / data-it)
npm test
git add <files> && git commit -m "Update ..." && git push -u origin content/<slug>
```

Open the PR: Cloudflare posts a **preview URL**; check it on desktop and phone, wait for `test`
to pass, merge. The merge deploys to production in a minute or two.

## Deploy

Automatic: Cloudflare Workers Builds deploys `main` on every merge (Worker name
`personal-portfolio`; it must stay that name).

By hand, if Workers Builds is broken:

```bash
npx wrangler login          # opens the browser once
npm run deploy              # wrangler deploy: uploads public/
```

Check: https://personal-portfolio.mgutierrezt.workers.dev loads, the language switch works,
the CV downloads.

## Scheduled checks

`.github/workflows/test.yml` runs on every PR, on pushes to `main` and **weekly on Monday
07:00 UTC**: tests + Cloudflare dry run (blocks merging), external links (reports only),
`npm audit` and a gitleaks secret scan.

## Governance (compliance and architecture)

`compliance.yml` and `architecture.yml` describe facts about the site and are evaluated against
manu-gt-hub/governance-hub. This repository is **public** and the hub is private, so GitHub
cannot run the evaluations here: the workflows are kept as `.github/workflows/*.yml.example`.
Run them locally (monthly is enough) from a clone of governance-hub next to this repository:

```bash
cd ../governance-hub
PYTHONPATH=src uv run python -m compliance evaluate --project ../personal-portfolio --out /tmp/portfolio-compliance
PYTHONPATH=src uv run python -m radar evaluate --project ../personal-portfolio --out /tmp/portfolio-architecture
```

Read `report.md` in each folder. If governance-hub becomes public, rename the two `.example`
files and set the repository variables `COMPLIANCE_ENABLED=true` and `ARCHITECTURE_ENABLED=true`.

Update the profiles in the same PR when the site changes: a contact form, analytics, a new
third-party script or font, a custom domain, any AI feature.

`bash scripts/compliance-profile-check.sh` warns when the code seems to contradict
`compliance.yml`. Known false positives here: AI library names in project descriptions, and the
word "Diagnostic" in `.gitignore`.
