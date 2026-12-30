# Delivery repository structure

```
README.md
CONTRIBUTIONS.md
project/                 # specification and rubric
config/                  # scope and settings/splits
analysis/                # notebooks, QGIS/BI projects, SQL or scripts
src/                     # reusable code if applicable
data/raw/                # original data kept locally (ignored)
data/processed/          # generated data kept locally (ignored)
data/metadata/            # source manifest and dictionaries
docs/01-discovery/       # requirements, profile, scope
docs/02-implementation/  # methods and decisions
docs/03-validation/      # tests and evidence
docs/04-handover/        # recommendation and runbook
outputs/                 # required shareable outputs
evaluation/              # model evidence where applicable
tests/                   # executable or manual checks
submission/              # completed evidence index
```

- **D1 — Discovery and governance:** config/scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** analysis/greenspace_access.qgz + processing model/steps or analysis/greenspace_access.py
- **D3 — Measured results:** outputs/accessibility_scorecard.csv, outputs/accessibility.gpkg, outputs/accessibility_map.png
- **D4 — Validation:** docs/03-validation/test_results.csv and five measurement checks
- **D5 — Handover:** docs/04-handover/recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

outputs/accessibility_scorecard.csv: lsoa_code, nearest_site_id, nearest_access_id, distance_m, valid_distance, within_400m, within_500m, within_800m, exclusion_reason. outputs/accessibility.gpkg and outputs/accessibility_map.png; retain CRS and legend.

Use clear relative paths and preserve data licensing. Add files as you implement; placeholders are not completed work.


The master also contains `project/PRACTICAL_WALKTHROUGH.md`, the recommended implementation pathway.
