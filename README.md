# gatecrestlabs.com

Source for the Gatecrest Labs marketing site. Plain HTML/CSS, no build
step. Deployed via Cloudflare Pages from `main`.

## Checks

`.github/workflows/security-checks.yml` runs the Gatecrest Labs shared security workflow (kept
in `gatecrest-labs/.github`) on pull requests, pushes to `main` and every Monday. With no
application code here, CodeQL looks only at the workflow file; the gitleaks secret scan covers
the whole site. The checks warn instead of failing for now.
