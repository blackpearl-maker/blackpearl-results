# Cybersecurity Evidence Index

Evidence is grouped by analysis domain. Claims and checksums are repository-reported; verification requires access to the exact committed bytes and does not by itself reproduce an analysis.

## CISA / KEV and vulnerability validation

- RUN004: [benchmark report](black_pearl_report_20261120T042752Z.md), [evidence JSON](black_pearl_evidence_20261120T042752Z.json), and [artifact manifest/status](RUN004_MANIFEST.md). The RUN004 population CSV remains missing.
- RUN007: [report](black_pearl_report_20260917T130811Z.md) and [evidence](black_pearl_evidence_20260917T130811Z.json).
- [KEV/ransomware validation notes](../../docs/VALIDATION.md); the proposed n=1,808 result remains pending without source data.

## Non-KEV validation

- [Non-KEV package](nonkev/README.md): timestamped reports/evidence, a supplied manifest, and hashes for committed files. The two score CSV contents were not supplied and remain absent.

## Honeypot

- Existing 2026-10 artifacts: [`artifacts/frozen-runs/HONEYPOT/`](../../artifacts/frozen-runs/HONEYPOT/).
- November 2026 evidence supplied in conversation is not complete in this index; add original JSON, CSV, reports, per-run manifests, and hash list before claiming it is archived.
