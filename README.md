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

## Face scan CPU fallback (`face-scan-cpu.yml`)

Second workflow in the same public repo, used when the primary Colab T4 GPU is not
available. It runs `face-core/run_face_scan.py` from the private PixVault repo on
the CPU `onnxruntime` provider:

- Triggers: `repository_dispatch` type `face-scan` and manual `workflow_dispatch`
  (optional `input_prefix`, default `input`, and `limit`).
- Secrets: `PV_REPO_TOKEN` (read-only checkout of `face-core/`) and `HF_TOKEN`
  (fine-grained Hugging Face token for the private dataset `San62/pixvault-face`).
- Input images are read from `input/` in the private dataset; results
  (`crops`, `embeddings`, `records`, `progress.json`) are pushed to
  `embeddings/<profile_key>/`. Nothing personal is uploaded as an artifact or
  printed in the public log (aggregate counts only).
- No data source is wired yet: with an empty `input/` the job verifies the
  locked models and provider and exits successfully.

## License

Licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](LICENSE).

- **No commercial use** — you may not use this project, or any fork or derivative of it, for commercial purposes.
- **Credit required** — if you fork, reuse, or redistribute it (or any part of it), you must credit **Sandeep Khadka** ([@Sandeep2062](https://github.com/Sandeep2062)) and link back to this repository.
- **Indicate changes** — note if you modified the original.

See [LICENSE](LICENSE) for the full text.
