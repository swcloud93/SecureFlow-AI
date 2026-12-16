# Architecture v2 - Diagram validation

**Document version:** 2.0 (16 December 2026)

## Change history

- v2.0: New editable draw.io sources and corresponding rendered PNGs; records validation scope for all v2 diagrams, without claiming native editor compatibility.

**Status:** Owner-approved design baseline; not implemented, deployed or security-tested. Project 1 only.

## Validation record

All images generated from the same classified graph specification used to produce editable draw.io geometry. PNG previews rendered with Graphviz; visual review of all ten previews and automated checks of node/edge-label geometry. XML is uncompressed mxGraph with editable vertices and edges. Native diagrams.net rendering/import was not available in the execution environment and remains an explicit follow-up; PNGs are not native draw.io exports. The two largest DFDs are intended to be zoomed at full resolution.

| Diagram | Nodes | Classified flows | PNG dimensions | Node / label geometry collisions |
| --- | --- | --- | --- | --- |
| DFD-V2-001 | 6 | 9 | 1717 × 1015 | 0 |
| DFD-V2-002 | 13 | 24 | 4585 × 1561 | 0 |
| DFD-V2-003 | 7 | 12 | 1253 × 1543 | 0 |
| DFD-V2-004 | 8 | 13 | 1607 × 1529 | 0 |
| DFD-V2-005 | 11 | 14 | 2469 × 2099 | 0 |
| DFD-V2-006 | 13 | 27 | 4599 × 2427 | 0 |
| DFD-V2-007 | 8 | 12 | 4005 × 1147 | 0 |
| DFD-V2-008 | 9 | 10 | 1587 × 2061 | 0 |
| HLD-V2-001 | 14 | 21 | 3493 × 2395 | 0 |
| HLD-V2-002 | 9 | 10 | 2589 × 1309 | 0 |

No cloud deployment, code execution tests, security tests or native diagram renderer checks are represented by this report. The three existing README Mermaid sequences are retained unchanged; their new light/dark mode rendering was not repeated for this architecture update.
