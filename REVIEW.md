# BlackPearl — Review Guide

A practical route through the repository's published evidence. Metrics and hashes are repository-reported claims unless independently reproduced against the underlying artifacts.

## Recommended Review Sequence

1. Read [this guide](REVIEW.md), then the [validation overview](docs/VALIDATION.md) and [results review guide](docs/RESULTS.md) for scope and interpretation boundaries.
2. Read the [executive summary](EXECUTIVE_SUMMARY.pdf), treating its figures as reported results rather than an independent audit.
3. Review the [RUN004 benchmark report](results/cybersecurity/black_pearl_report_20261120T042752Z.md) and its [interpretation and reproducibility review](results/cybersecurity/RUN004_REVIEW.md). RUN004 is a KEV-vs-NVD sample, not a future-exploitation prediction test.
4. Review the [non-KEV validation](results/cybersecurity/NONKEV_validation.md) for the separate 3,000-record Spearman comparison. Do not combine it with RUN004 metrics.
5. Review [PEATH validation](results/cybersecurity/PEATH_validation.md), the [PEATH report](results/cybersecurity/PEATH_report.pdf), and the [hard structural-path report](results/peath_hard_report_20261103T204349Z.md). These are synthetic structural tests, not real-world exploit-prediction evaluations.
6. Inspect the [RUN007 manifest](artifacts/frozen-runs/RUN007/MANIFEST.md) and [checksum list](artifacts/sha256/RUN007.sha256), then the corresponding [RUN008 manifest](artifacts/frozen-runs/RUN008/MANIFEST.md) and [checksum list](artifacts/sha256/RUN008.sha256).
7. Browse the [cybersecurity results index](results/cybersecurity/README.md), supporting CSV/JSON evidence, and the [methodology](docs/METHODOLOGY.md).
8. Record missing artifacts, mismatched hashes, sampling limitations, potential feature leakage, synthetic scope, truncated fingerprints, and any limits on independent reruns before drawing conclusions.

## How to Verify Checksums

The checksum lists are at `artifacts/sha256/`; the run manifests identify the corresponding artifact names, sizes, and claimed hashes. First confirm that a named artifact is actually committed and locate its path:

```bash
git ls-files '*black_pearl_population_20260917T130811Z.csv'
cat artifacts/frozen-runs/RUN007/MANIFEST.md
cat artifacts/sha256/RUN007.sha256
```

If the exact artifact is present, calculate its hash and compare it with the manifest/checksum list:

```bash
sha256sum path/to/the/exact-artifact
# macOS alternative:
shasum -a 256 path/to/the/exact-artifact
```

Do not substitute similarly named files from another run. If `git ls-files` finds no matching file, the checksum cannot be independently checked from the repository's committed contents. A matching artifact hash establishes byte integrity for that file; by itself, it does not establish that the engine was independently rerun or that a result is valid.

## Metric Interpretation

- **Precision@K:** fraction of relevant records among the top K in the specified sample. It is not a calibrated probability or a general accuracy guarantee.
- **Spearman correlation:** rank association in the stated population and comparison; it is not an AUC or proof of universal prioritization superiority.
- **AUC:** discrimination for the labels and test design used. PEATH's labels are synthetic and defined by the declared structural scenarios.

## Scope and Limitations

Results are repository-reported, not an independent audit. RUN004's KEV-vs-NVD task does not test future exploitation, and the 10_EF ransomware flag risks target leakage. PEATH does not establish real-world exploit prediction. The engine is proprietary, so source-level verification is unavailable. The RUN004 population CSV and verified report/evidence/CSV checksums are outstanding. No external party has independently rerun the experiments end to end.

For technical feedback, use the [independent review request](docs/REVIEW_REQUEST.md). Do not post sensitive data or proprietary code.
