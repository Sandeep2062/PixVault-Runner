# PixVault-Runner

Empty, secret-free public repository used only so the PixVault rustdesk worker can
dispatch a GitHub-hosted Actions runner for media batches (vault drain, proxy conversion).

- **Nothing sensitive lives here**: no tokens, no credentials, no media, no user data.
- All credentials are provided at run time from GitHub Actions **Secrets** (masked).
- All code is fetched at run time from the private PixVault repo with a read-only token.
- Workflow logs are public and intentionally print only aggregate counts, never record
  ids, filenames, chat ids, URLs or tokens.
- No artifacts are uploaded; the runner filesystem is ephemeral and wiped after each job.
- Triggers are limited to `repository_dispatch` (worker-dispatched) and manual
  `workflow_dispatch` — no pull requests, no forks with secrets.

Workflow: `.github/workflows/runner.yml` (concurrency group keeps one media job at a time).
