# neurips2025-data

Public data release for `neurips2025-v1.1.0`.

## Release Facts

- Bundle ID: `neurips2025-v1.1.0`
- Source SHA: `7a00e2cb9d7d`
- Licenses by family: CC-BY-4.0 (reader_catalog); CC-BY-NC-ND-4.0 (transcripts); MIT (presentation_manifest, presentation_markdown, reader_text).
- Repository policy: read-only public data mirror.
- Live publication: operator-gated after dry-run receipts and staged public-tree safety checks pass.

## Public Identifiers

- Public repository: https://github.com/vasiloglou/neurips2025-data
- Static site: https://neurips2025-data.pages.dev
- CDN base URL: https://pub-0c8355dc0a634ac6985680523ed7f40f.r2.dev/conferences/neurips2025
- Zenodo DOI: not published
- Zenodo record: not published
- Hugging Face dataset: https://huggingface.co/datasets/vasiloglou/neurips2025-data

## Contents

- `RELEASE.json` and `CHECKSUMS.json` describe the exported bundle.
- The search index, chunk texts and embeddings are in the Hugging Face dataset, and the reading site is the static site, both above.
- `public_repo_manifest.json` lists staged files and checksums.
- `.github/workflows/public-url-liveness.yml` runs public URL checks in CI.
