# Request for Independent Review

We invite independent researchers, security analysts, and auditors to review the evidence presented in this repository. Results and figures are repository-reported unless independently reproduced.

## What you can verify

1. **Data integrity:** Check SHA-256 values in `artifacts/sha256/` against the exact committed artifact bytes. Some manifest-listed run artifacts may not be present in the repository; confirm availability before attempting verification.
2. **Run documentation:** Review the RUN007 and RUN008 manifests and reports. The available material does not by itself establish that the engine was independently rerun or that two runs produced identical outputs.
3. **Statistical methods:** Review the tests described in [`VALIDATION.md`](VALIDATION.md), including the reported ransomware randomization result, the separate Spearman comparison, and the synthetic PEATH tests. Keep each analysis and population distinct.
4. **Additional supplied artifacts:** [`black_pearl_v2.csv`](../results/cybersecurity/black_pearl_v2.csv) is a synthetic signal benchmark, and [`incident_response_20261010.log`](../results/cybersecurity/incident_response_20261010.log) is explicitly a simulated kill-switch log. Neither is the missing underlying data for the proposed n=1,808 KEV/ransomware result.
5. **Evidence gaps:** The supplied chart reports `n = 1,709`, `r = +0.077`, and `p = 0.0020`; it differs from the separate 1,766-record summary. The proposed `n = 1,808`, `r = +0.094`, and `p = 0.0010` result lacks its chart and underlying KEV JSON/CSV in this repository and is not presented as verified evidence.

## Scope and limitations

RUN004 compares KEV-listed CVEs with NVD-only CVEs in a particular sample; it does not measure future exploitation. Its 10_EF ransomware flag risks target leakage. PEATH uses synthetic scenarios and does not establish real-world exploit prediction. The engine source code and internal logic are proprietary and are not available for source-level review. Published checksums support file-integrity checks only; they do not prove independent reruns or validate the analysis.

## Feedback

We welcome technical feedback on reproducibility and interpretation. Please open an Issue with the relevant file paths, exact values, and reproduction steps. Do not post sensitive data or proprietary code.
