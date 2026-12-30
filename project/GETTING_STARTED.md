# Getting started — Public Green Space Accessibility Analysis

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. QGIS (free) or Python/GeoPandas/Shapely; QGIS distance-to-nearest-hub tool or spatial nearest join. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://docs.qgis.org/latest/en/docs/training_manual/> · <https://geopandas.org/en/stable/docs/reference/api/geopandas.sjoin_nearest.html>.

## First session (30–90 minutes excluding downloads/install)

1. **[OS Open Greenspace](https://osdatahub.os.uk/downloads/open/OpenGreenspace)** — Select Open Greenspace; download GeoPackage or Shapefile ZIP for Great Britain or relevant tiles if offered; inspect site polygons and access point layers. Read product documentation https://www.ordnancesurvey.co.uk/products/os-open-greenspace.
   - Rights: OGL v3; reproduce OS attribution from download.
2. **[ONS population-weighted centroids](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1)** — Download GeoPackage/GeoJSON/Shapefile using the resources or linked ONS portal; select 2021 LSOA population-weighted centroids for England and Wales.
   - Rights: ONS OGL; check accompanying attribution.
3. **[ONS local authority boundary](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download boundary vector data and select one authority by official code. ONS geography licensing https://www.ons.gov.uk/methodology/geography/licences.
   - Rights: OGL; credit ONS and OS Crown copyright/database right year.

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Open three layers in QGIS; confirm point/polygon geometry and the authority selection on the map.

## Day 1–2 — Discovery

Profile the layers and CRS; select one authority and centroids within it. Filter OS site functions to public parks/gardens and match access points to the eligible sites using documented association rather than inventing IDs.

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze One English local authority (e.g. Doncaster), 2021 LSOA population-weighted centroids within it; use public park/garden sites and associated access points, including points outside the authority within 2 km of its boundary, with a documented fallback to a wider search if needed. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. How many eligible neighbourhood centroids are within 500 m of a mapped public park entrance?
2. Which three have the largest verified straight-line distances?
3. How does the screening list change at 400 m and 800 m?

## Days 2–5 — Build

Reproject all layers to British National Grid (EPSG:27700); include eligible access points in neighbouring areas to avoid boundary bias. Check geometry and missing access points.

Compute nearest straight-line entrance distance in metres per centroid; optionally flag within 500 m using buffers or distance threshold. Treat unlocated entrances as unknown; if search extent is capped label the lower bound or extend search.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: outputs/accessibility_scorecard.csv: lsoa_code, nearest_site_id, distance_m, valid_distance, within_400m, within_500m, within_800m, exclusion_reason. outputs/accessibility.gpkg and outputs/accessibility_map.png; retain CRS and legend.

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
