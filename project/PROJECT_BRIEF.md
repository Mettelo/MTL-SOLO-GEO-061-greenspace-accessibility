# Project brief — MTL-SOLO-GEO-061

**Public Green Space Accessibility Analysis** | Geospatial Analytics | 7–10 days | Beginner–Intermediate | Solo

## Commission
Some neighbourhoods may be far from a recorded entrance to a public park, but the council lacks a consistent screening measure to prioritise field visits.

Stakeholder: Local authority parks and public health planning officer. Decision: Which three neighbourhoods should be reviewed for potential green space access gaps?

## Scope
One English local authority (e.g. Doncaster), 2021 LSOA population-weighted centroids within it; use public park/garden sites and associated pedestrian-compatible access points, including points outside the authority within 2 km of its boundary, with a documented fallback to a wider search if needed.

## Required questions
1. How many eligible neighbourhood centroids are within 500 m of a mapped public park entrance?
2. Which three have the largest verified straight-line distances?
3. How does the screening list change at 400 m and 800 m?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Profile the layers and CRS; select one authority and centroids within it. Filter OS site functions to public parks/gardens and match access points to the eligible sites using documented association rather than inventing IDs.
- R2: Reproject all layers to British National Grid (EPSG:27700); include eligible access points in neighbouring areas to avoid boundary bias. Check geometry and missing access points.
- R3: Compute nearest straight-line entrance distance in metres per centroid; optionally flag within 500 m using buffers or distance threshold. Treat unlocated entrances as unknown; if search extent is capped label the lower bound or extend search.
- R4: Make a map of distance bands, eligible entrances and high-distance centroids. Rank 3 areas; inspect five distances independently and test 400/800 m sensitivity.
- R5: Recommend outreach/site validation; centroid distance is not walking distance, individual access, accessibility quality or population coverage.

## Data
1. **[OS Open Greenspace](https://osdatahub.os.uk/downloads/open/OpenGreenspace)** — Select Open Greenspace; download GeoPackage or Shapefile ZIP for Great Britain or relevant tiles if offered; inspect site polygons and access point layers. Read product documentation https://www.ordnancesurvey.co.uk/products/os-open-greenspace.
   - Rights: OGL v3; reproduce OS attribution from download.
2. **[ONS population-weighted centroids](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1)** — Download GeoPackage/GeoJSON/Shapefile using the resources or linked ONS portal; select 2021 LSOA population-weighted centroids for England and Wales.
   - Rights: ONS OGL; check accompanying attribution.
3. **[ONS local authority boundary](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download boundary vector data and select one authority by official code. ONS geography licensing https://www.ons.gov.uk/methodology/geography/licences.
   - Rights: OGL; credit ONS and OS Crown copyright/database right year.

## Output contract
outputs/accessibility_scorecard.csv: lsoa_code, nearest_site_id, nearest_access_id, distance_m, valid_distance, within_400m, within_500m, within_800m, exclusion_reason. outputs/accessibility.gpkg and outputs/accessibility_map.png; retain CRS and legend.

## Acceptance and handover
- **D1 — Discovery and governance:** config/scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** analysis/greenspace_access.qgz + processing model/steps or analysis/greenspace_access.py
- **D3 — Measured results:** outputs/accessibility_scorecard.csv, outputs/accessibility.gpkg, outputs/accessibility_map.png
- **D4 — Validation:** docs/03-validation/test_results.csv and five measurement checks
- **D5 — Handover:** docs/04-handover/recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Centroid coverage | Matched valid distance rows / eligible LSOAs; report unknowns and reasons; 100% accounted for. |
| K2 | Within 500 m share | Count with distance ≤500 / valid distance rows; report count/denominator; not population share. |
| K3 | Distance distribution | Median and maximum metres; verify five against independent measurement. |
| K4 | Sensitivity | Counts and rank stability at 400, 500, 800 m; reconcile nested counts. |

No routing network, individual addresses, pedestrian accessibility or health effects; no claim a 500 m cutoff is a mandated standard.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
