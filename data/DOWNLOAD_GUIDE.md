# Download and access guide — MTL-SOLO-GEO-061-greenspace-accessibility

Reviewed 30 December 2026. Start here **before writing any analysis or modelling code**. Use the approved dataset/edition and complete the main README's scope and deliverables; these are acquisition options, not new projects.

## Recommended approach

OS must include both site and access-point vector layers; use interactive Download or open JSON list via OS Downloads API, select matching product format/coverage and follow returned URL (not a guessed release-specific ZIP). For centroid and boundary download use GPKG links, or QGIS Add ArcGIS Feature Server Layer with official service and save filtered features locally. ArcGIS export URLs are derived from verified item IDs and the published export pattern, binary response not tested. Load geometry in QGIS, select one LAD, clip bounding region with a 2 km buffer; transform to British National Grid EPSG:27700 before measurement. Check 5 LSOA point IDs and park/access attributes.

## Download options

| Option | Clickable download or source | Type |
|---|---|---|
| 1 | [OS Open Greenspace interactive vector download](https://osdatahub.os.uk/downloads/open/OpenGreenspace) | File, export or API endpoint |
| 2 | [OS OpenData API download list (JSON; select GeoPackage)](https://api.os.uk/downloads/v1/products/OpenGreenspace/downloads) | File, export or API endpoint |
| 3 | [OS API instructions](https://docs.os.uk/os-apis/accessing-os-apis/os-downloads-api/getting-started/automating-os-opendata-downloads) | Navigation / alternative |
| 4 | [ONS centroid GeoPackage export (item 32729e42)](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/32729e42d05e4e23bc7e43a36aa4ae8b/geoPackage?layers=0) | File, export or API endpoint |
| 5 | [Official centroid ArcGIS feature service](https://services1.arcgis.com/ESMARspQHYMw9BZ9/arcgis/rest/services/LSOA_PopCentroids_EW_2021_V4/FeatureServer) | File, export or API endpoint |
| 6 | [LAD boundaries GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0) | File, export or API endpoint |

Use the file links rather than downloading the entire source repository. Alternatives are publisher sources or official catalogue routes for the **same data** unless the project already states a bounded fallback. They are not interchangeable editions. Do not obtain an unrelated dataset from an unverified repost. Source links/metadata were identified in the publisher listing or prior project source register; constructed ArcGIS exports and binary endpoints have not been end-to-end downloaded in this review. If a link fails, follow its publisher page, record the exact actual file and report unresolved failures. A web crawler being unable to read a binary is not proof it is unavailable in a browser.

## Beginner walkthrough — get the exact data into QGIS

### Common download and opening steps (no coding required)

1. Install [QGIS LTR](https://qgis.org/download/) if not already installed. On your computer, open your project folder and create `data/raw/` and `data/processed/` if they do not exist. The filenames below are suggested local names, not guaranteed publisher filenames; record original name and edition in the [source manifest](metadata/SOURCE_MANIFEST.md).
2. Click the first route for **each required input**. When it opens a ZIP, save it, then right-click → Extract All (Windows) or double-click the ZIP (macOS). For a Shapefile, keep the .shp, .shx, .dbf and .prj files together in the extracted folder. Never try to open a ZIP as a CSV.
3. QGIS → Layer → Add Layer → Add Vector Layer → File → Browse to the .gpkg (or .shp) → Add. Where a GeoPackage contains several layers, choose those identified below. Right-click a layer → Open Attribute Table to confirm it has records.
4. For a feature-service fallback: QGIS → Data Source Manager → ArcGIS REST Server (called ArcGIS Feature Server in some versions) → New → paste the service URL → OK → Connect → choose the listed feature layer → Add. Right-click layer → Export → Save Features As → GeoPackage. Select or filter study-area features before exporting where feasible; tick Save only selected features if you made a selection. If the service is inaccessible, return to the catalogue route; do not use a map screenshot or tile as analytical geometry.
5. If the direct file opens an HTML error or is empty, use the alternative route beside it. For a CSV that opens as text in the browser, save the actual CSV, not a web page. If national files are large, use offered local-area downloads, or filter and save a local subset in QGIS; national downloads may still be necessary depending on the source. Do not upload bulk source data to GitHub unless the licence allows it and Mettelo has approved redistribution.

**Required inputs (three downloads, four vector layers):**

| Input | Exact route and file choice | Suggested local name |
|---|---|---|
| Greenspace sites and entrances | [OS download page](https://osdatahub.os.uk/downloads/open/OpenGreenspace): choose Open Greenspace, vector GeoPackage; select the coverage containing Doncaster and its 2 km surrounding area, or GB if only national coverage is offered. Download once, extract it and keep both site and access-point layers. If the interactive page fails, open [OS download list](https://api.os.uk/downloads/v1/products/OpenGreenspace/downloads), find an entry with matching area and format, copy its `url` to a browser tab and save the returned archive. The [OS API instructions](https://docs.os.uk/os-apis/accessing-os-apis/os-downloads-api/getting-started/automating-os-opendata-downloads) explain that response. Shapefile is acceptable if GeoPackage is unavailable. | `data/raw/os_greenspace/` |
| 2021 LSOA population-weighted centroids | [GeoPackage export](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/32729e42d05e4e23bc7e43a36aa4ae8b/geoPackage?layers=0). If it fails use [ONS centroid catalogue](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1), open the resource, choose GeoPackage. A third route is the [official feature service](https://services1.arcgis.com/ESMARspQHYMw9BZ9/arcgis/rest/services/LSOA_PopCentroids_EW_2021_V4/FeatureServer). Do not select a polygon or geometric-centroid product. | `data/raw/lsoa_centroids.gpkg` |
| Local authority polygon | [LAD 2025 GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0) → if unavailable, open the [ONS LAD catalogue](https://www.data.gov.uk/dataset/e2f256dc-9313-487b-8190-46b0da8c2798/local-authority-districts-december-2025-boundaries-uk-bgc), follow the ONS portal resource, choose Download → GeoPackage (or Shapefile as a ZIP). Keep the December 2025 BGC edition, unless an official matching geography vintage is required. | `data/raw/lad_2025.gpkg` |

**What to do in QGIS before analysis**

1. Open the boundary and select the Doncaster LAD (expected code E08000017; check the actual field); export selected features as `data/processed/study_lad.gpkg`.
2. Load the centroid points, site polygons and access points. Confirm the latter two come from the same OS release. Filter centroids to the study LAD. Keep greenspace coverage extending at least 2 km beyond the LAD boundary; do not clip to the LAD before retaining external access points. If candidate coverage is inadequate, follow the scope's wider-search rule.
3. Use Processing Toolbox → Reproject layer to save working layers in EPSG:27700 for distances in metres. Confirm the map shows four appropriate layers, the selected authority and at least five valid LSOA codes. Compare OS site identifiers with entrance association fields as described in the product notes.
4. Proceed to the practical analysis only when this data check passes: one chosen LAD, nonempty centroid/site/access layers and the coordinate system confirmed. Follow the [getting-started instructions](../project/GETTING_STARTED.md) for eligible site filtering and distance analysis.

**Before moving on:** check off every required input in the [source manifest](metadata/SOURCE_MANIFEST.md), including acquisition route, source vintage, file size, attribution and the first successful data check. For menu help see the [QGIS training manual](https://docs.qgis.org/latest/en/docs/training_manual/) and [join tool reference](https://doc.qgis.org/3.44/en/docs/user_manual/processing_algs/qgis/vectorgeneral.html). These routes are publisher-listed or official export/service routes; this guide does not claim that each binary download has been tested. If all official routes fail, stop and report the exact link, error and file needed to Mettelo rather than choosing unrelated data.

## How to save a file (Windows, macOS, Linux)

1. Make `data/raw/` in your local project. Click a direct file link; if it opens a CSV/JSON in the browser, use Save As (not Save Webpage HTML). On GitHub file view use Download raw file; on Hugging Face use a /resolve/ link instead of the preview.
2. If the browser is unreliable, use terminal in repository root. Example (replace URL and extension with the required file; on Windows use curl.exe):

```sh
curl -L --fail --retry 3 -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"
```

For a partial **large** transfer, when server supports byte ranges, use the same URL and destination with `curl -L --fail --retry 3 -C - -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"`. If the server declines Range, retry from scratch; do not append mismatched editions. Check disk space before downloading or unzipping. Streaming/chunking is not a guarantee of reduced network traffic.
3. Confirm the file is not a login page or error HTML. A ZIP should open in an archive utility, ODS/XLSX in Calc/Excel, Parquet with DuckDB/pandas, CSV/JSON with a preview/parser. Record filename, observed size, acquisition date, source revision, hash and actual fields in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
4. Complete the **data readiness gate**: open at least five records or source cells; document grain, actual fields and units, scope, duplicate/missing/suppression checks and counts after filtering. If lookup or join needed, prove the actual key and compare row counts. Do not proceed or hand in a blank dashboard if required data cannot be acquired; inform the reviewer with URL/error and use only a documented equivalent alternative.

## Rights and access

Use [data guidance](README.md) and [source register](SOURCE_REGISTER.md) for licence/attribution. Keep raw source files in local working storage unless redistribution is permitted and approved. The acquisition guide is not a blanket licence or a promise every server is always online. Existing locally bundled archives should be checked against upstream licence and file contents before use. Do not claim a dataset was downloaded or validated until evidence exists.
