# Recovery

## Roll back a bad deploy

Fastest: Cloudflare dashboard › Workers › `personal-portfolio` › Deployments › previous
version › **Rollback**. Then fix `main` with a revert so the next merge does not bring it back:

```bash
git switch main && git pull
git switch -c revert/<slug>
git revert -m 1 <merge-sha>          # the merge commit of the bad PR
npm test && git push -u origin revert/<slug>   # PR, merge
```

## Something private was published

(A phone number, a private document, an unredacted CV, a token.)

1. **Remove it from the live site now**: revert or fix in a PR and merge, or roll back in
   Cloudflare (above). The site is public and may be cached by search engines.
2. If it was a token or key: **rotate it** at its provider. Removing it from git does not help.
3. The repository is public: the file stays in the git history. Deleting it from history
   requires rewriting `main` (force-push) and does not remove forks or clones; decide
   deliberately, and ask GitHub Support to purge cached views if needed.
4. Search engines: Google Search Console › Removals for the URL.
5. Add a check to `tests/sensitive.test.mjs` so it cannot happen again.

## Lost access

| Lost | Recovery |
|---|---|
| GitHub repository | any clone is a full copy: recreate it and `git push --all`; reconnect Workers Builds in Cloudflare |
| Cloudflare account | the site is plain files in `public/`: any static host can serve them (update the canonical URL, `og:url`, `sitemap.xml`, `robots.txt`) |
| `resources/` folder | it is only on your machine: keep a backup (it is git-ignored on purpose) |
