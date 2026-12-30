# Getting started — Public Green Space Accessibility Analysis

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. QGIS (free) or Python/GeoPandas/Shapely; QGIS distance-to-nearest-hub tool or spatial nearest join. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://docs.qgis.org/latest/en/docs/training_manual/> · <https://geopandas.org/en/stable/docs/reference/api/geopandas.sjoin_nearest.html>.

## First session (30–90 minutes excluding downloads/install)

**Before downloading:** use the [beginner data-to-QGIS walkthrough](../data/DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis) for exact required datasets, fallback routes, formats, file locations and opening steps.

1. **[OS Open Greenspace](https://osdatahub.os.uk/downloads/open/OpenGreenspace)** — Select Open Greenspace; download GeoPackage or Shapefile ZIP for Great Britain or relevant tiles if offered; inspect site polygons and access point layers. Read product documentation https://www.ordnancesurvey.co.uk/products/os-open-greenspace.
   - Rights: OGL v3; reproduce OS attribution from download.
2. **[ONS population-weighted centroids](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1)** — Download GeoPackage/GeoJSON/Shapefile using the resources or linked ONS portal; select 2021 LSOA population-weighted centroids for England and Wales.
   - Rights: ONS OGL; check accompanying attribution.
3. **[ONS local authority boundary](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download boundary vector data and select one authority by official code. ONS geography licensing https://www.ons.gov.uk/methodology/geography/licences.
   - Rights: OGL; credit ONS and OS Crown copyright/database right year.

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Open three layers in QGIS; confirm point/polygon geometry and the authority selection on the map.

### Direct access and exact file selection

- **[OS Greenspace download (GeoPackage)](https://osdatahub.os.uk/downloads/open/OpenGreenspace)** — Select a vector GeoPackage, not vector tiles. Download/extract both site and access layers; OS product download is interactive.
- **[ONS centroid catalogue](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1)** — Select GeoPackage under Data links. If the catalogue fails, search the ONS portal for exact title Lower layer Super Output Areas (December 2021) EW Population Weighted Centroids.
- **[ONS LAD 2025 GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Publisher-listed direct download; use the LAD catalogue if it does not resolve.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

## Practical tool instructions

### Recommended starting choice
Default: City of Doncaster; LAD code E08000017 (confirm in downloaded boundary). You can choose another English LAD but do not expand to national analysis.

### First five practical steps
1. Install [QGIS LTR](https://qgis.org/download/) and open QGIS > Layer > Add Layer > Add Vector Layer. Add the OS GeoPackage layers `greenspace_site` and `access_point`, the ONS centroid layer and LAD boundary. Open each attribute table. Save your QGIS project into `analysis/greenspace_access.qgz`.
2. Create a local working layer for the chosen LAD (Select by expression on observed LAD name/code, export selected features into a GeoPackage). Reproject each analytical vector with Processing Toolbox > Reproject layer to EPSG:27700; setting just the project display CRS does not reproject stored data. Extract centroids by location (within selected LAD); reconcile count.
3. Use Select by Expression in `greenspace_site` for function Public Park Or Garden (case/spelling as observed); join eligible site `id` to `access_point.ref_to_greenspace_site` using Join attributes by field value. Keep access_type Pedestrian or Motor Vehicle and Pedestrian; exclude motor-vehicle-only. OS identifiers are release-specific, so both layers must come from the same download. [Official field mapping](https://docs.os.uk/os-downloads/products/land-and-terrain-portfolio/os-open-greenspace/os-open-greenspace-technical-specification/geopackage-overview).
4. Use Buffer (2,000 m) on the LAD and Extract by Location for candidate entrance points. Use Join attributes by nearest on centroids and eligible points (k=1). Check any distance above 2,000 m or with no result against a wider search; ties choose smallest access ID, log tie. Preserve both nearest access and site IDs. Do not substitute polygon centroids for unknown entrances.
5. Create distance band field (≤400, 401–500, 501–800, >800 or unknown, using precise cutoff not integer rounding), export scorecard and GeoPackage, style graduated/category symbols and Layout Manager print layout. Use QGIS measure tool on five pairs in metres. Include scale bar, legend, title, source date and 'straight-line distance' note.

**Stop-and-check:** One centroid is inside the selected LAD; one pedestrian-compatible entrance has a verified site ID; test distance is numeric metres (not degrees).

[Dedicated walkthrough](PRACTICAL_WALKTHROUGH.md).

## Day 1–2 — Discovery

Profile the layers and CRS; select one authority and centroids within it. Filter OS site functions to public parks/gardens and match access points to the eligible sites using documented association rather than inventing IDs.

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze One English local authority (e.g. Doncaster), 2021 LSOA population-weighted centroids within it; use public park/garden sites and associated pedestrian-compatible access points, including points outside the authority within 2 km of its boundary, with a documented fallback to a wider search if needed. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. How many eligible neighbourhood centroids are within 500 m of a mapped public park entrance?
2. Which three have the largest verified straight-line distances?
3. How does the screening list change at 400 m and 800 m?

## Days 2–5 — Build

Reproject all layers to British National Grid (EPSG:27700); include eligible access points in neighbouring areas to avoid boundary bias. Check geometry and missing access points.

Compute nearest straight-line entrance distance in metres per centroid; optionally flag within 500 m using buffers or distance threshold. Treat unlocated entrances as unknown; if search extent is capped label the lower bound or extend search.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: outputs/accessibility_scorecard.csv: lsoa_code, nearest_site_id, nearest_access_id, distance_m, valid_distance, within_400m, within_500m, within_800m, exclusion_reason. outputs/accessibility.gpkg and outputs/accessibility_map.png; retain CRS and legend.

## Days 5–8 — Validate

Make a map of distance bands, eligible entrances and high-distance centroids. Rank 3 areas; inspect five distances independently and test 400/800 m sensitivity.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — CRS and geometry | Check all distance layers use EPSG:27700 and nonempty geometry. | Metre units; invalid geometries logged. |
| T2 — Edge and scope | Inspect five near-boundary points and search extent. | Outside entrances considered; capped results transparently flagged. |
| T3 — Distance check | Measure five nearest entrance distances independently in QGIS or equivalent. | Agreement within 1 m or documented numeric tolerance. |
| T4 — Threshold | Test illustrative distances 499,500,501 m and actual 400/500/800 counts. | First two flagged at 500; monotonic counts. |
| T5 — Rerun | Re-execute workflow from frozen inputs. | Identical eligible IDs, distances within tolerance and rank. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Centroid coverage | Matched valid distance rows / eligible LSOAs; report unknowns and reasons; 100% accounted for. |
| K2 | Within 500 m share | Count with distance ≤500 / valid distance rows; report count/denominator; not population share. |
| K3 | Distance distribution | Median and maximum metres; verify five against independent measurement. |
| K4 | Sensitivity | Counts and rank stability at 400, 500, 800 m; reconcile nested counts. |

## Final days — Handover

Recommend outreach/site validation; centroid distance is not walking distance, individual access, accessibility quality or population coverage.

- **D1 — Discovery and governance:** config/scope.md and data/metadata/SOURCE_MANIFEST.md
- **D2 — Implementation:** analysis/greenspace_access.qgz + processing model/steps or analysis/greenspace_access.py
- **D3 — Measured results:** outputs/accessibility_scorecard.csv, outputs/accessibility.gpkg, outputs/accessibility_map.png
- **D4 — Validation:** docs/03-validation/test_results.csv and five measurement checks
- **D5 — Handover:** docs/04-handover/recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 7–10 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. No routing network, individual addresses, pedestrian accessibility or health effects; no claim a 500 m cutoff is a mandated standard.

**Interpretation example (not project results):** Illustrative: a centroid is 480 m from an eligible entrance; it meets the 500 m threshold but not 400 m. It does not prove residents can walk there.
