# REVIEW.md — Read This First

Use this sequence before drawing conclusions or reporting a discrepancy.

1. **Read scope notes** — review [docs/VALIDATION.md](docs/VALIDATION.md), [docs/RESULTS.md](docs/RESULTS.md), and task-specific caveats.
2. **Check checksums** — verify the relevant files against [artifacts/sha256/](artifacts/sha256/) and the named frozen manifests; distinguish claimed hashes from independently verified hashes.
3. **Compare CSV to PDF** — when both exist, compare the source CSV and report values, units, sample definitions, timestamps, and table names.
4. **Note caveats** — record missing inputs, truncated fingerprints, target leakage, synthetic/controlled scope, observation limits, and lack of independent reruns.
5. **Report discrepancy** — open an issue with file paths, line/table locations, exact values, the expected source, and reproduction steps.

## In scope

This repository can support review of repository-published reports, frozen manifests, declared hashes, CSV tables, and evidence JSON. It cannot replace independent source-code access or an independent rerun.

## Out of scope

Do not infer general exploitability, operational accuracy, production thresholds, or reproducibility beyond the stated datasets and conditions. Do not merge separate RUN004, RUN007, RUN008, PEATH, and honeypot populations.

## Existing review guides

- [GITHUB_EXECUTION_GUIDE.md](GITHUB_EXECUTION_GUIDE.md)
- [docs/REVIEW_REQUEST.md](docs/REVIEW_REQUEST.md)
- [docs/VALIDATION.md](docs/VALIDATION.md)
- [docs/RESULTS.md](docs/RESULTS.md)
