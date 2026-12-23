# ClearView production deployment

The two reading editions use Cloudflare Pages Direct Upload, projects
`clearview` and `wordsofjesus`, both on branch `main`. The GitHub Actions workflow rebuilds from
the reviewed revision and the pinned GalacticChristianity and WordsOfJesus commits, verifies
that the build matches the committed output, checks its exact output
inventory and hashes, and runs the build and UI regression tests.
PR verification has no Cloudflare credentials. It checks the authenticated
GitHub main-ref lookup used before deployment and verifies that the integrity
gate rejects invalid payloads even with Python optimization enabled. The deployment job
uses standard GitHub-hosted Linux runners and the pinned Wrangler CLI.
It preflights both existing projects and their active custom domains before
any upload; a deployment is successful only when the shared chapbook and
release integrity checks pass on both domains. The two uploads are not atomic.

## Two sites, one release

`clearview.clearforge.dev` and `woj.clearforge.dev` are two views of one
build and always move together. The Words of Jesus page is `site/dist/chapbook.html`
under its own address: it links to all 329 passages on ClearView, and ClearView
serves the same page as its chapbook.

- Publish both from the same commit, one straight after the other. Never publish one alone.
- If either fails its check, roll back both.
- Move, rename or retire one address only together with the other.
- A release is done when the chapbook on both addresses is the same file, and
  every passage link from the Words of Jesus page opens on ClearView.

## Publishing by hand

Automatic publishing is off, so a merge to main does not change either site.
The current edition went live by hand on 2026-12-23, from commit `d8fb34c`.

1. Start from a clean checkout of main, and run `python3 site/verify_dist.py`.
2. Note the live deployment of both projects. Those two are the roll-back pair.
3. Stage the Words of Jesus page as the workflow does: `chapbook.html` as
   `index.html`, with `print.js` and `_headers`.
4. Upload `site/dist` to `clearview`, then the staged folder to `wordsofjesus`,
   both with branch `main` and the full commit hash.
5. Compare every live file on both addresses with the build, and check the
   security headers and the links between the two.

Cloudflare can add its own visitor-counting script to pages it serves. The
security policy blocks that script on purpose, since the north star allows no
trackers (invariant 4). A browser may report that one blocked script.

## One-time setup for automatic publishing

1. Create a distinct Cloudflare API token with Account / Cloudflare
   Pages / Edit, scoped to the account that owns both Pages projects.
   Cloudflare documents this as an account-level permission, not a
   project-only token; review the resulting access before using it.
2. In repository Settings → Environments, create
   `clearview-production` and restrict deployment branches to main.
   Add environment secrets `CLOUDFLARE_API_TOKEN` and
   `CLOUDFLARE_ACCOUNT_ID`. Never commit or paste token values into logs.
3. In Settings → Secrets and variables → Actions → Variables, create
   repository variable `CLEARVIEW_AUTO_DEPLOY` with value `true` only
   once the environment is configured and the workflow reviewed.
4. On main, run the workflow manually once and verify the exact Git
   SHA in both Cloudflare production deployment records and the live
   editions. Subsequent relevant pushes to main deploy automatically.

The activation variable is deliberately off by default. To pause
deployments, set it to false; verification continues. To roll back,
prefer a reviewed Git revert followed by CI; emergency Pages rollbacks
must be reconciled with Git main. Do not widen the token to DNS, Workers
or account administration. Rotate/revoke the dedicated credential when
needed. The workflow will refuse to upload an older commit after a
newer main is visible.

To update the scripture corpus or the essays, review the new WordsOfJesus or
GalacticChristianity commit, update its pinned revision in the workflow, rebuild, and commit the
generated artifacts in the same PR. No daily scheduled deployment.
