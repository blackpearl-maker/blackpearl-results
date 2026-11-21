# BlackPearl — Public Validation Results

This repository publishes selected validation reports and reproducibility evidence for the BlackPearl deterministic engine. It is an evidence repository; it does **not** contain the engine source code.

## Read this first

For a standardized review procedure, start with [REVIEW.md](REVIEW.md). Also read the [GITHUB_EXECUTION_GUIDE.md](GITHUB_EXECUTION_GUIDE.md).

## Start here

1. Read the [validation overview](docs/VALIDATION.md) for task-scoped metrics, baselines, and caveats.
2. Follow the [results review guide](docs/RESULTS.md) for the recommended review sequence and interpretation boundaries.
3. Review [methodology and provenance](docs/METHODOLOGY.md) and the [independent review request](docs/REVIEW_REQUEST.md).
4. Browse the [cybersecurity results index](results/cybersecurity/README.md).

## Published runs and reports

- [Executive summary](EXECUTIVE_SUMMARY.pdf)
- [RUN007 execution report](RUN007_report.pdf), [frozen manifest](artifacts/frozen-runs/RUN007/MANIFEST.md), and [SHA-256 list](artifacts/sha256/RUN007.sha256)
- [RUN008 execution report](RUN008_report.pdf), [frozen manifest](artifacts/frozen-runs/RUN008/MANIFEST.md), and [SHA-256 list](artifacts/sha256/RUN008.sha256)
- RUN004 (V3.4): [benchmark report](results/cybersecurity/black_pearl_report_20261120T042752Z.md), [matching evidence JSON](results/cybersecurity/black_pearl_evidence_20261120T042752Z.json), and [review](results/cybersecurity/RUN004_REVIEW.md)
- [PEATH synthetic structural-path validation](results/cybersecurity/PEATH_validation.md) and [report](results/cybersecurity/PEATH_report.pdf)
- [Honeypot reports, artifacts, and observation-window caveat](results/cybersecurity/HONEYPOT_RESULTS.md)
- [Additional validation tables and supporting results](results/cybersecurity/)

## How to read the baseline comparisons

EPSS, CVSS, and Coherence are different scoring approaches and are not interchangeable measures of the engine's full capabilities.

RUN004's specific task distinguishes 299 CISA KEV-listed CVEs from 381 NVD-only CVEs. The report lists EPSS-only AUC 0.9825, CVSS-only AUC 0.7626, 9_EF Coherence AUC 0.6919, and 10_EF Coherence AUC 0.7051. These values are repository-reported for this sample and label definition; they are not general accuracy claims.

A separate 3,000-record non-KEV analysis reports Spearman correlation with EPSS of +0.5580 for 9_EF and +0.3661 for CVSS (difference +0.1919). This is rank association in a separate, non-KEV population, not a detection or operational performance estimate.

No external CISA/MISP accuracy percentage is claimed in this repository.

## Structural validation and reproducibility

PEATH reports AUC 1.0000 on 300 synthetic scenarios whose declared chain structure defines ground truth. Its reported retrieval metrics are R@3/R@5/R@10 = 0.0200/0.0333/0.0667. This is controlled structural validation, not real-world exploitation prediction.

The PEATH report marks two **truncated** fingerprints as matching. RUN007/RUN008 manifests and checksum lists identify frozen artifacts, but artifact hashes alone do not prove that the proprietary engine was rerun independently.

## Limitations & Known Gaps

- **No peer review:** the published materials have not yet undergone formal peer review.
- **No independent rerun:** no external party has independently rerun the repository-reported experiments or reproduced the results end to end.
- **Small team and limited resources:** the work is produced and maintained by a small team, and independent validation capacity is limited.
- **Task thresholds exist:** the repository may include or refer to internal cutoffs and decision thresholds. These thresholds are not published or validated here as universal production settings.
- **Restricted implementation:** the engine implementation and internal logic are proprietary and are not included here, so full black-box or source-level verification is not possible.
- **Incomplete publication:** the RUN004 population CSV is not yet committed, and verified report/evidence/CSV SHA-256 values are still outstanding.
- **Limited evidence for some claims:** two honeypot reports state 600-second durations, but their supplied timelines contain only short polling observations and do not independently verify the claimed full duration.
- **Scope and sampling:** published metrics describe repository-reported results for stated datasets and conditions. Publication windows, NVD coverage, sample design, and feature leakage can affect interpretation.
- **No production guarantee:** these results are preliminary evidence, not a guarantee of future performance or operational effectiveness.

## Artifact completeness and status

- RUN004's report and evidence JSON are published, but the population CSV (`black_pearl_population_20261120T042752Z.csv`) has not yet been committed.
- RUN004's links intentionally use the matching `...20261120T042752Z...` report and evidence files. The similarly named `...20261120T001020Z...` files belong to RUN007 and must not be substituted for RUN004.
- All SHA-256 values should be checked against exact committed bytes. Existing values are claims in manifests/checksums until independently verified.
- The engine implementation and internal logic remain proprietary and are not included here.

See the [upload checklist](UPLOAD_CHECKLIST.md) for outstanding publication and verification items. Review the [LICENSE](LICENSE): published materials are reserved for review and validation use; redistribution and other uses remain subject to the license terms.
