# Requirements traceability — MTL-SOLO-GEO-061

| Requirement | Deliverable | Gate | Test/evidence |
|---|---|---|---|
| R1 — Freeze the scope, source versions, data grain, definitions and eligibility rules; Profile the layers and CRS; select one authority and centroids within it. Filter OS site functions to public parks/gardens and match access points to the eligible sites using documented association rather than inventing IDs. | D1 | AC1 | T1 plus artefact |
| R2 — Reproject all layers to British National Grid (EPSG:27700); include eligible access points in neighbouring areas to avoid boundary bias. Check geometry and missing access points. | D2 | AC2 | T2 plus artefact |
| R3 — Compute nearest straight-line entrance distance in metres per centroid; optionally flag within 500 m using buffers or distance threshold. Treat unlocated entrances as unknown; if search extent is capped label the lower bound or extend search. | D2 | AC2 | T3 plus artefact |
| R4 — Make a map of distance bands, eligible entrances and high-distance centroids. Rank 3 areas; inspect five distances independently and test 400/800 m sensitivity. | D3 | AC3 | T4 plus artefact |
| R5 — Recommend outreach/site validation; centroid distance is not walking distance, individual access, accessibility quality or population coverage. | D5 | AC5 | T5 plus artefact |

D4 includes all tests, D6 evidence index. Record deviations and impacted metrics before final submission.
