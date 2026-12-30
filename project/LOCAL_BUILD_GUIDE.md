# Local build and reproducibility

QGIS (free) or Python/GeoPandas/Shapely; QGIS distance-to-nearest-hub tool or spatial nearest join.

1. **Explore and scope:** Profile the layers and CRS; select one authority and centroids within it. Filter OS site functions to public parks/gardens and match access points to the eligible sites using documented association rather than inventing IDs.
2. **Prepare data:** Reproject all layers to British National Grid (EPSG:27700); include eligible access points in neighbouring areas to avoid boundary bias. Check geometry and missing access points.
3. **Build and analyse:** Compute nearest straight-line entrance distance in metres per centroid; optionally flag within 500 m using buffers or distance threshold. Treat unlocated entrances as unknown; if search extent is capped label the lower bound or extend search.
4. **Evaluate and validate:** Make a map of distance bands, eligible entrances and high-distance centroids. Rank 3 areas; inspect five distances independently and test 400/800 m sensitivity.
5. **Recommend and hand over:** Recommend outreach/site validation; centroid distance is not walking distance, individual access, accessibility quality or population coverage.

## Local setup
Record OS, software version, packages tested, input file locators and paths. Python: isolated virtual environment, tested requirements, run commands and separate evaluation/check command. GUI: save editable file and document menu actions/processing model, refresh settings and exports. No paid dependencies required. Store raw data ignored, preserve input hashes.

## Output contract
outputs/accessibility_scorecard.csv: lsoa_code, nearest_site_id, nearest_access_id, distance_m, valid_distance, within_400m, within_500m, within_800m, exclusion_reason. outputs/accessibility.gpkg and outputs/accessibility_map.png; retain CRS and legend.

## Clean rerun and recovery
Re-run from frozen input using documented commands. Missing inputs or schema changes must fail visibly; log exception, fix and retest. Never silently replace data or tune on final test labels. Record actual execution time and any blockers.


## Recommended actual implementation route

Follow [practical walkthrough](PRACTICAL_WALKTHROUGH.md) for precise tool steps, inspection commands and checkpoints.
