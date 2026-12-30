# Acceptance criteria — MTL-SOLO-GEO-061

Use NOT RUN, PASS, FAIL or BLOCKED. Do not conflate assignment acceptance with a proposed performance target. Critical defects block acceptance.

| Gate | Pass evidence |
|---|---|
| AC1 / D1 | Scope frozen, original source/version/date/hash, rights and attribution, data profile/field mapping, actual exclusions and assumptions recorded. |
| AC2 / D2 | R2–R3 implementation runs locally or refreshes in editable tools; output contract fulfilled; errors visible. |
| AC3 / D3 | All K1–K4 computed correctly or explicitly blocked with evidence; denominators, units, source reconciliation and decision evidence. |
| AC4 / D4 | All T1–T5 executed and recorded; critical integrity issues fixed/retested. |
| AC5 / D5 | Sponsor question answered using at least three measured findings, two next actions and one material limitation; no unsupported outcome claims. |
| AC6 / D6 | Evidence index, actual commands/GUI steps, final tag and reviewer access, assistance disclosure and contributions complete. |

## Required domain tests
| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — CRS and geometry | Check all distance layers use EPSG:27700 and nonempty geometry. | Metre units; invalid geometries logged. |
| T2 — Edge and scope | Inspect five near-boundary points and search extent. | Outside entrances considered; capped results transparently flagged. |
| T3 — Distance check | Measure five nearest entrance distances independently in QGIS or equivalent. | Agreement within 1 m or documented numeric tolerance. |
| T4 — Threshold | Test illustrative distances 499,500,501 m and actual 400/500/800 counts. | First two flagged at 500; monotonic counts. |
| T5 — Rerun | Re-execute workflow from frozen inputs. | Identical eligible IDs, distances within tolerance and rank. |

Record all in [test-results template](../docs/03-validation/test_results.csv). Label self-testing; no imaginary reviewer. If source unavailable, mark blocked with evidence. Use [rubric](ASSESSMENT_RUBRIC.md) for threshold score.
