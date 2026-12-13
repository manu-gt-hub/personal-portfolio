# Troubleshooting

## The live site

| Symptom | Check | Fix |
|---|---|---|
| Site down / Cloudflare error page | cloudflarestatus.com; Cloudflare dashboard › Workers › `personal-portfolio` › Deployments | if Cloudflare is fine, redeploy (operations.md › Deploy) or roll back (recovery.md) |
| Old version after merging | dashboard › Workers Builds: is the last build red? | open the build log; fix and merge again, or deploy by hand |
| Build red in Workers Builds | build log | `npx wrangler deploy --dry-run` locally reproduces it; usually `wrangler.jsonc` or a missing file in `public/` |
| Page looks unstyled / wrong fonts | browser dev tools › Network | `styles.css` or `assets/fonts/*.woff2` not found (404); fonts are self-hosted, the `@font-face` rules are at the top of `styles.css` |
| 404 for a section link | `npm test` (links test) | fix the `href` / anchor |
| Browser shows an old copy | assets under `/assets/*` are cached 30 days (`public/_headers`) | change the file name of the asset you replaced (e.g. `cv-2026-12.pdf`) and update the links |

## Checks

| Job / test | Meaning | Fix |
|---|---|---|
| `test` › `npm test` | a test in `tests/` failed; the output names the file and assertion | run `npm test` locally; README › Test files says what each file checks |
| `test` › Cloudflare dry run | the deployment would fail | `npx --yes wrangler@4 deploy --dry-run` locally |
| `external-links` | an external page did not answer | open it; if it moved, update the link; if it is down, ignore (it does not block) |
| `security` › npm audit | a vulnerable wrangler version | `npm install wrangler@latest --save-dev` (dev tool only, not served) |
| `security` › gitleaks | something looks like a secret in the **history** | see recovery.md › Something private was published |
| `sensitive.test.mjs` | phone, unexpected email, token or a source document would be published | remove it; never weaken the test to make it pass |

## Governance warnings

| Warning | Fix |
|---|---|
| "Code uses an AI/LLM library" | false positive: names of projects' technologies in the text |
| "Code mentions health or biometric data (seen in: .gitignore)" | false positive: the word "Diagnostic" |
| Compliance report: transfers outside the EEA | Cloudflare (US company) serves the site. Fonts are self-hosted on purpose: never add Google Fonts, analytics or other third-party scripts without updating `compliance.yml` and a privacy notice |
| Compliance report: no privacy notice / legal notice | real for a site with personal data on it: consider a short privacy and legal notice page (owner, contact, hosting, no cookies) |
