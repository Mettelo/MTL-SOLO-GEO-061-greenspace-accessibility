# Public Green Space Accessibility Analysis

**MTL-SOLO-GEO-061 · Mettelo Solo Project · Geospatial Analytics · Beginner–Intermediate · 7–10 days · One participant**

## 1. What you are building

Some neighbourhoods may be far from a recorded entrance to a public park, but the council lacks a consistent screening measure to prioritise field visits.

**Stakeholder:** Local authority parks and public health planning officer (simulated professional assignment).

**Business decision:** Which three neighbourhoods should be reviewed for potential green space access gaps?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check. For a first-time QGIS user, follow the [beginner walkthrough](data/DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis).

- [OS Open Greenspace interactive vector download](https://osdatahub.os.uk/downloads/open/OpenGreenspace)
- [OS OpenData API download list (JSON; select GeoPackage)](https://api.os.uk/downloads/v1/products/OpenGreenspace/downloads)



1. **[OS Open Greenspace](https://osdatahub.os.uk/downloads/open/OpenGreenspace)** — Select Open Greenspace; download GeoPackage or Shapefile ZIP for Great Britain or relevant tiles if offered; inspect site polygons and access point layers. Read product documentation https://www.ordnancesurvey.co.uk/products/os-open-greenspace.
   - Rights: OGL v3; reproduce OS attribution from download.
2. **[ONS population-weighted centroids](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1)** — Download GeoPackage/GeoJSON/Shapefile using the resources or linked ONS portal; select 2021 LSOA population-weighted centroids for England and Wales.
   - Rights: ONS OGL; check accompanying attribution.
3. **[ONS local authority boundary](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download boundary vector data and select one authority by official code. ONS geography licensing https://www.ons.gov.uk/methodology/geography/licences.
   - Rights: OGL; credit ONS and OS Crown copyright/database right year.

### Direct access and exact file selection

- **[OS Greenspace download (GeoPackage)](https://osdatahub.os.uk/downloads/open/OpenGreenspace)** — Select a vector GeoPackage, not vector tiles. Download/extract both site and access layers; OS product download is interactive.
- **[ONS centroid catalogue](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1)** — Select GeoPackage under Data links. If the catalogue fails, search the ONS portal for exact title Lower layer Super Output Areas (December 2021) EW Population Weighted Centroids.
- **[ONS LAD 2025 GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Publisher-listed direct download; use the LAD catalogue if it does not resolve.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

**What to look for:** LSOA21 code, point geometry, LAD code/name, park site ID and function, access point geometry and site association (verify actual attribute names in product schema).

**Scope:** One English local authority (e.g. Doncaster), 2021 LSOA population-weighted centroids within it; use public park/garden sites and associated pedestrian-compatible access points, including points outside the authority within 2 km of its boundary, with a documented fallback to a wider search if needed.

**First checkpoint:** Open three layers in QGIS; confirm point/polygon geometry and the authority selection on the map.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. How many eligible neighbourhood centroids are within 500 m of a mapped public park entrance?
2. Which three have the largest verified straight-line distances?
3. How does the screening list change at 400 m and 800 m?

## 4. How to complete the project

1. **Explore and scope:** Profile the layers and CRS; select one authority and centroids within it. Filter OS site functions to public parks/gardens and match access points to the eligible sites using documented association rather than inventing IDs.
2. **Prepare data:** Reproject all layers to British National Grid (EPSG:27700); include eligible access points in neighbouring areas to avoid boundary bias. Check geometry and missing access points.
3. **Build and analyse:** Compute nearest straight-line entrance distance in metres per centroid; optionally flag within 500 m using buffers or distance threshold. Treat unlocated entrances as unknown; if search extent is capped label the lower bound or extend search.
4. **Evaluate and validate:** Make a map of distance bands, eligible entrances and high-distance centroids. Rank 3 areas; inspect five distances independently and test 400/800 m sensitivity.
5. **Recommend and hand over:** Recommend outreach/site validation; centroid distance is not walking distance, individual access, accessibility quality or population coverage.

**Recommended path:** Default: City of Doncaster; LAD code E08000017 (confirm in downloaded boundary). You can choose another English LAD but do not expand to national analysis.

For exact software actions and first working example, follow the [Practical implementation walkthrough](project/PRACTICAL_WALKTHROUGH.md). **First successful checkpoint:** One centroid is inside the selected LAD; one pedestrian-compatible entrance has a verified site ID; test distance is numeric metres (not degrees).

**Tools:** QGIS (free) or Python/GeoPandas/Shapely; QGIS distance-to-nearest-hub tool or spatial nearest join.

**Learning resources:** <https://docs.qgis.org/latest/en/docs/training_manual/> · <https://geopandas.org/en/stable/docs/reference/api/geopandas.sjoin_nearest.html>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** config/scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** analysis/greenspace_access.qgz + processing model/steps or analysis/greenspace_access.py
- **D3 — Measured results:** outputs/accessibility_scorecard.csv, outputs/accessibility.gpkg, outputs/accessibility_map.png
- **D4 — Validation:** docs/03-validation/test_results.csv and five measurement checks
- **D5 — Handover:** docs/04-handover/recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Centroid coverage | Matched valid distance rows / eligible LSOAs; report unknowns and reasons; 100% accounted for. |
| K2 | Within 500 m share | Count with distance ≤500 / valid distance rows; report count/denominator; not population share. |
| K3 | Distance distribution | Median and maximum metres; verify five against independent measurement. |
| K4 | Sensitivity | Counts and rank stability at 400, 500, 800 m; reconcile nested counts. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: a centroid is 480 m from an eligible entrance; it meets the 500 m threshold but not 400 m. It does not prove residents can walk there.

## 7. Detailed instructions

| When | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Plan and build | [Requirements](project/REQUIREMENTS_TRACEABILITY.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) · [Local build](project/LOCAL_BUILD_GUIDE.md) |
| Validate | [Success metrics](project/SUCCESS_METRICS.md) · [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [100-point rubric](project/ASSESSMENT_RUBRIC.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final submission](submission/FINAL_SUBMISSION.md) · [Contribution policy](CONTRIBUTIONS.md) |

## 8. Submit your own work

Create your own delivery repository named `MTL-SOLO-GEO-061-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, use the specified structure, record the reviewed master commit, tag `v1.0-mettelo-submission`, and submit the repository URL. Work independently and disclose assistance. Do not commit large raw datasets, confidential data or credentials.

**Scope boundary:** No routing network, individual addresses, pedestrian accessibility or health effects; no claim a 500 m cutoff is a mandated standard.

---
**Mettelo — Built for What’s Next**
