# Business case study — Public Green Space Accessibility Analysis

## Client and situation
Local authority parks and public health planning officer is the simulated commissioner, not a real engagement or endorsement. Some neighbourhoods may be far from a recorded entrance to a public park, but the council lacks a consistent screening measure to prioritise field visits.

## Objective and decision
Which three neighbourhoods should be reviewed for potential green space access gaps?

## Scope and assumptions
One English local authority (e.g. Doncaster), 2021 LSOA population-weighted centroids within it; use public park/garden sites and associated pedestrian-compatible access points, including points outside the authority within 2 km of its boundary, with a documented fallback to a wider search if needed. Data represent their documented release and coverage; verify actual schema and values. Timebox 7–10 days, one participant, no paid service.

## Questions
1. How many eligible neighbourhood centroids are within 500 m of a mapped public park entrance?
2. Which three have the largest verified straight-line distances?
3. How does the screening list change at 400 m and 800 m?

## Intended value
A traceable result helps the sponsor prioritise further review, understand uncertainty and avoid decisions based on unverified inputs. No benefits are claimed before evaluation.

## Success and trade-offs
| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Centroid coverage | Matched valid distance rows / eligible LSOAs; report unknowns and reasons; 100% accounted for. |
| K2 | Within 500 m share | Count with distance ≤500 / valid distance rows; report count/denominator; not population share. |
| K3 | Distance distribution | Median and maximum metres; verify five against independent measurement. |
| K4 | Sensitivity | Counts and rank stability at 400, 500, 800 m; reconcile nested counts. |

## Limitations
No routing network, individual addresses, pedestrian accessibility or health effects; no claim a 500 m cutoff is a mandated standard.

## Handover
One-page decision briefing with three measured findings, two next actions and one significant uncertainty. Distinguish evidence from assumptions or proposed thresholds.
