# techo-table

CAD models and drawings for a table built for my apartment.

## Layout

| Folder | Contents |
| --- | --- |
| `cad/` | Source CAD models (the editable originals) |
| `drawings/` | 2D drawings: dimensioned views, cut lists, assembly sheets (PDF, DXF, SVG) |
| `exports/` | Neutral-format exports for sharing or fabrication (STEP, STL, 3MF) |
| `reference/` | Room measurements, sketches, photos, and inspiration |

## Conventions

- Units are millimetres unless a drawing says otherwise.
- Regenerate the files in `drawings/` and `exports/` whenever the source model in `cad/` changes, so the three stay in step.
- Name files by part and revision, for example `leg-r2.step` or `top-assembly-r1.pdf`.
