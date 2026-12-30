# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Make a map of distance bands, eligible entrances and high-distance centroids. Rank 3 areas; inspect five distances independently and test 400/800 m sensitivity.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — CRS and geometry | Check all distance layers use EPSG:27700 and nonempty geometry. | Metre units; invalid geometries logged. |
| T2 — Edge and scope | Inspect five near-boundary points and search extent. | Outside entrances considered; capped results transparently flagged. |
| T3 — Distance check | Measure five nearest entrance distances independently in QGIS or equivalent. | Agreement within 1 m or documented numeric tolerance. |
| T4 — Threshold | Test illustrative distances 499,500,501 m and actual 400/500/800 counts. | First two flagged at 500; monotonic counts. |
| T5 — Rerun | Re-execute workflow from frozen inputs. | Identical eligible IDs, distances within tolerance and rank. |
