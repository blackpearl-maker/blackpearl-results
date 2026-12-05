# BlackPearl — GitHub Execution Guide

This guide explains how to inspect repository-published reports and check hashes for exact committed artifacts. It does not rerun the proprietary engine or independently reproduce the experiments.

## Prerequisites

- Git
- `sha256sum` (Linux) or `shasum -a 256` (macOS)
- A PDF reader for PDF reports

## Step 1: Clone the Repository

```bash
git clone https://github.com/blackpearl-maker/blackpearl-results.git
cd blackpearl-results
```

## Step 2: Inspect Run Manifests and Checksum Lists

```bash
cat artifacts/frozen-runs/RUN007/MANIFEST.md
cat artifacts/sha256/RUN007.sha256
cat artifacts/frozen-runs/RUN008/MANIFEST.md
cat artifacts/sha256/RUN008.sha256
```

The manifests and checksum lists name artifacts and provide claimed SHA-256 values. Confirm that each exact named artifact exists in the checkout before trying to verify it:

```bash
git ls-files '*cisa_kev_frozen_copy_20260917T130811Z.json'
git ls-files '*black_pearl_population_20260917T130811Z.csv'
git ls-files '*black_pearl_evidence_20260917T130811Z.json'
git ls-files '*black_pearl_report_20260917T130811Z.md'
```

Repeat with the filenames listed in the RUN008 manifest. Some manifest-listed files may not be committed at the stated paths; a hash cannot be independently checked from this repository if its exact artifact is absent. Do not substitute files from another run.

For each artifact that is present, compute its hash and compare it with the corresponding value in the manifest/checksum list:

```bash
sha256sum path/to/the/exact-artifact
# macOS alternative:
shasum -a 256 path/to/the/exact-artifact
```

A hash match supports byte-integrity checking of that artifact only. It does not show that the engine was independently rerun, nor does it validate the methodology or result.

## Step 3: Inspect Reports

- Executive summary: [`EXECUTIVE_SUMMARY.pdf`](EXECUTIVE_SUMMARY.pdf)
- RUN007 and RUN008 reports: [`RUN007_report.pdf`](RUN007_report.pdf) and [`RUN008_report.pdf`](RUN008_report.pdf)
- RUN004 benchmark, evidence, and caveats: [`results/cybersecurity/`](results/cybersecurity/)
- PEATH reports: [`PEATH validation`](results/cybersecurity/PEATH_validation.md), [`PEATH PDF`](results/cybersecurity/PEATH_report.pdf), and [`hard structural-path report`](results/peath_hard_report_20261103T204349Z.md)
- Honeypot evidence and observation-window caveats: [`HONEYPOT_RESULTS.md`](results/cybersecurity/HONEYPOT_RESULTS.md)

## Step 4: Review Methodology and Caveats

Read [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/VALIDATION.md`](docs/VALIDATION.md), [`docs/RESULTS.md`](docs/RESULTS.md), and [`REVIEW.md`](REVIEW.md). Keep separate analyses and populations distinct. In particular, RUN004's KEV-vs-NVD benchmark is not a future-exploitation prediction test; its 10_EF ransomware flag risks target leakage; PEATH uses synthetic scenarios.

## Troubleshooting

- **Missing artifact:** Check its exact name in the run manifest and use `git ls-files` to see whether it is committed. A checksum entry alone does not provide the artifact bytes.
- **Hash mismatch:** Confirm the exact file, path, run, and bytes. Do not compare files across runs.
- **Questions or discrepancies:** Open an issue with paths, exact values, and reproduction steps. Do not post sensitive data or proprietary code.

## License

The published materials are reserved for review and validation use; redistribution and other uses remain subject to [`LICENSE`](LICENSE).
