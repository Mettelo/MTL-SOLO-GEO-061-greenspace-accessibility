# Data acquisition — MTL-SOLO-GEO-061

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate. **New to geospatial data?** Follow the [beginner walkthrough](DOWNLOAD_GUIDE.md#beginner-walkthrough--get-the-exact-data-into-qgis) in order: required files, publisher download actions, extraction, QGIS import and checks.


1. **[OS Open Greenspace](https://osdatahub.os.uk/downloads/open/OpenGreenspace)** — Select Open Greenspace; download GeoPackage or Shapefile ZIP for Great Britain or relevant tiles if offered; inspect site polygons and access point layers. Read product documentation https://www.ordnancesurvey.co.uk/products/os-open-greenspace.
   - Rights: OGL v3; reproduce OS attribution from download.
2. **[ONS population-weighted centroids](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1)** — Download GeoPackage/GeoJSON/Shapefile using the resources or linked ONS portal; select 2021 LSOA population-weighted centroids for England and Wales.
   - Rights: ONS OGL; check accompanying attribution.
3. **[ONS local authority boundary](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc)** — Download boundary vector data and select one authority by official code. ONS geography licensing https://www.ons.gov.uk/methodology/geography/licences.
   - Rights: OGL; credit ONS and OS Crown copyright/database right year.

## Data grain and expected fields
LSOA21 code, point geometry, LAD code/name, park site ID and function, access point geometry and site association (verify actual attribute names in product schema).

One English local authority (e.g. Doncaster), 2021 LSOA population-weighted centroids within it; use public park/garden sites and associated pedestrian-compatible access points, including points outside the authority within 2 km of its boundary, with a documented fallback to a wider search if needed.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).


### Direct access and exact file selection

- **[OS Greenspace download (GeoPackage)](https://osdatahub.os.uk/downloads/open/OpenGreenspace)** — Select a vector GeoPackage, not vector tiles. Download/extract both site and access layers; OS product download is interactive.
- **[ONS centroid catalogue](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1)** — Select GeoPackage under Data links. If the catalogue fails, search the ONS portal for exact title Lower layer Super Output Areas (December 2021) EW Population Weighted Centroids.
- **[ONS LAD 2025 GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Publisher-listed direct download; use the LAD catalogue if it does not resolve.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.
