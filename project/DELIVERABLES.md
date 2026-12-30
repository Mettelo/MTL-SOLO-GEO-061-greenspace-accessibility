# Deliverables — MTL-SOLO-GEO-061

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


- **D1 — Discovery and governance:** config/scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** analysis/greenspace_access.qgz + processing model/steps or analysis/greenspace_access.py
- **D3 — Measured results:** outputs/accessibility_scorecard.csv, outputs/accessibility.gpkg, outputs/accessibility_map.png
- **D4 — Validation:** docs/03-validation/test_results.csv and five measurement checks
- **D5 — Handover:** docs/04-handover/recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Minimum evidence |
|---|---|
| D1 | Actual source links/version/date/hash/licence; scope, stakeholder, grain, field mapping, actual input counts and assumptions; predeclared sample/splits/thresholds where relevant. |
| D2 | Runnable implementation or editable project; reproducible configuration, input/output paths, transformation decisions and clear failure messages. Implement the specific contract below. |
| D3 | Actual measured K1–K4, numerator/denominator/units and quality exceptions; editable table and labelled visual(s), no invented values. |
| D4 | Executed T1–T5, expected vs observed evidence, independently recomputed checks, defects and retest. |
| D5 | One-page sponsor decision, 3 measured findings, 2 next actions, one uncertainty, scope boundary, runbook with instructions for source acquisition, setup, run/refresh and checks. |
| D6 | Evidence index D1–D6, AC1–AC6, T1–T5, K1–K4; review access, exact commit/tag, assistance attribution. |

## Contract
outputs/accessibility_scorecard.csv: lsoa_code, nearest_site_id, nearest_access_id, distance_m, valid_distance, within_400m, within_500m, within_800m, exclusion_reason. outputs/accessibility.gpkg and outputs/accessibility_map.png; retain CRS and legend.

Equivalent paths/tools allowed only if evidence map and contract are preserved. Use labelled fixtures only for testing. Output should not contain unrestricted redistribution of data contrary to licence.
