# Practical implementation walkthrough — Public Green Space Accessibility Analysis

One recommended route that a recent bootcamp graduate can follow. The snippets are setup/inspection hints, not a finished analysis. The required deliverables and acceptance gates in the specification remain authoritative.

## 1. Confirm scope
Default: City of Doncaster; LAD code E08000017 (confirm in downloaded boundary). You can choose another English LAD but do not expand to national analysis.

## 2. Acquire actual data
- **[OS Greenspace download (GeoPackage)](https://osdatahub.os.uk/downloads/open/OpenGreenspace)** — Select a vector GeoPackage, not vector tiles. Download/extract both site and access layers; OS product download is interactive.
- **[ONS centroid catalogue](https://www.data.gov.uk/dataset/e3e903a6-1864-4083-8837-017b6bdf8cc5/lower-layer-super-output-areas-december-2021-ew-population-weighted-centroids1)** — Select GeoPackage under Data links. If the catalogue fails, search the ONS portal for exact title Lower layer Super Output Areas (December 2021) EW Population Weighted Centroids.
- **[ONS LAD 2025 GeoPackage](https://open-geography-portalx-ons.hub.arcgis.com/api/download/v1/items/54b2a8f849f743aea669488cab415c8f/geoPackage?layers=0)** — Publisher-listed direct download; use the LAD catalogue if it does not resolve.

Use the original official landing pages in [data acquisition guide](../data/README.md) as fallbacks. Retain raw files in data/raw, record exact URL and SHA-256 and observed schema in [source manifest](../data/metadata/SOURCE_MANIFEST.md). Publisher listings have been checked; the downloads and workflows have not been executed here. Report any blocker; never make up missing data.

## 3. Build in this sequence

### Step 1
Install [QGIS LTR](https://qgis.org/download/) and open QGIS > Layer > Add Layer > Add Vector Layer. Add the OS GeoPackage layers `greenspace_site` and `access_point`, the ONS centroid layer and LAD boundary. Open each attribute table. Save your QGIS project into `analysis/greenspace_access.qgz`.

### Step 2
Create a local working layer for the chosen LAD (Select by expression on observed LAD name/code, export selected features into a GeoPackage). Reproject each analytical vector with Processing Toolbox > Reproject layer to EPSG:27700; setting just the project display CRS does not reproject stored data. Extract centroids by location (within selected LAD); reconcile count.

### Step 3
Use Select by Expression in `greenspace_site` for function Public Park Or Garden (case/spelling as observed); join eligible site `id` to `access_point.ref_to_greenspace_site` using Join attributes by field value. Keep access_type Pedestrian or Motor Vehicle and Pedestrian; exclude motor-vehicle-only. OS identifiers are release-specific, so both layers must come from the same download. [Official field mapping](https://docs.os.uk/os-downloads/products/land-and-terrain-portfolio/os-open-greenspace/os-open-greenspace-technical-specification/geopackage-overview).

### Step 4
Use Buffer (2,000 m) on the LAD and Extract by Location for candidate entrance points. Use Join attributes by nearest on centroids and eligible points (k=1). Check any distance above 2,000 m or with no result against a wider search; ties choose smallest access ID, log tie. Preserve both nearest access and site IDs. Do not substitute polygon centroids for unknown entrances.

### Step 5
Create distance band field (≤400, 401–500, 501–800, >800 or unknown, using precise cutoff not integer rounding), export scorecard and GeoPackage, style graduated/category symbols and Layout Manager print layout. Use QGIS measure tool on five pairs in metres. Include scale bar, legend, title, source date and 'straight-line distance' note.


## 4. Completion checkpoint

One centroid is inside the selected LAD; one pedestrian-compatible entrance has a verified site ID; test distance is numeric metres (not degrees).

## 5. Before handing over

- Work through [required acceptance tests](ACCEPTANCE_CRITERIA.md) and record actual outcomes in [test outcomes CSV](../docs/03-validation/test_results.csv).
- Produce each [deliverable](DELIVERABLES.md), report all [metrics](SUCCESS_METRICS.md), and show conclusions with measured evidence. No synthetic numbers are dataset findings.
- Save reproducible steps, editable code/report/project, versions, exact commands or GUI actions, evidence paths and validation. Any blocked data, licence, runtime, or calculation must be labelled visibly.
- Complete [final submission](../submission/FINAL_SUBMISSION.md) with tag and reviewer access.
