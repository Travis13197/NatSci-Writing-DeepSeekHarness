# GRP figure production overlay — lessons and mandatory rules

Use with figure-production.md, panel-layout-and-letter-placement.md and figure-colour-audit-contract.md.

## 1. Manuscript figure is the source of truth

The preprint figures (Fig1–4) define the canonical panel inventory and layout unless new content explicitly requires an added figure. Do not replace a manuscript figure with a newly designed figure that covers only part of its content.

## 2. Preserve geometry, scale the canvas

Do not reflow a canonical figure to force a new width. Preserve aspect ratio and scale the whole page. Reflow only after recording the original panel map and obtaining a visual comparison.

## 3. Figure area has priority over annotation text

If text crowds a panel, remove or move the annotation to the caption. Never shrink the data plot to make room for two lines of explanatory text. Fig4d is the reference case: keep the violin/scatter dominant; move statistics to the legend.

## 4. Fig3c must remain a large matrix

The 36×36 coupling matrix must occupy a substantial fraction of its panel. Do not let cards, subtitles or footer text shrink it. The matrix is the evidence.

## 5. Panel spacing for 2×3 layouts

For 2×3 composite figures at 183 mm:
- use wspace/hspace around 0.55 when titles/annotations are retained;
- increase to 0.65–0.8 if panels are crowded;
- if increasing spacing shrinks panels below readability, remove annotations before shrinking the data box.
Fig2 is the reference case: crowded panels were fixed by larger wspace/hspace + removal of redundant in-panel annotation.

## 6. Panel labels follow the manuscript

Use a, b, c, d(i), d(ii), e for Fig1 and Fig2 when the manuscript uses split panels; do not silently convert to a–f. Align legends and body references to the same labels.

## 7. Twin axes are not collisions

When auditing text overlaps, skip axes that occupy the same position (twinx/twiny). Duplicate ticks from twin axes are not visual collisions.

## 8. Do not auto-delete text to make an audit green

Automatic text removal can hide information and produce a figure that passes the audit but is visually wrong. Remove only named redundant annotations; re-inspect at final size.

## 9. Gutter deviation

If the canonical 6-panel layout cannot meet .38–.42 complete-boundary gutter at 183×170 mm with 6–7 pt labels, record a documented deviation. Do not claim strict gutter PASS. The preferred content-first order is: preserve panels → remove redundant text → tune spacing → record deviation.

## 10. Release checks

- canonical PDFs scaled to 183 mm width / <=170 mm height;
- 0 text-text collisions after twin-axis filtering;
- visual inspection of every panel at final size;
- panel labels and legends match the manuscript;
- release SHA and sidecar verified.

## Iteration log (2026-12-08)

1. **Fig2 spacing**: 2×3 panels were crowded; wspace/hspace raised to 0.55, redundant in-panel annotation removed, titles shortened. Result: panels breathe; statistics moved to legend.
2. **Fig1 labels/titles**: long multi-line titles collided with d(i)/d(ii)/e panel letters; titles shortened to Atlas / Atlas counts / Local chart / Eigenvalue spectra / Intrinsic dimensionality / Spectral scaling. Panel labels now follow the manuscript.
3. **Fig3c/Fig4d**: canonical Fig3 restored so the 36×36 matrix stays large; canonical Fig4 kept so the violin panels stay dominant and text does not occupy the figure area.

Lesson: preserving the manuscript panel map and figure area is more important than forcing a generic grid; spacing is tuned after text is moved out, not by shrinking the data plot.

## Iteration log addendum

4. **Panel-label and legend alignment**: Figure1/Figure2 split panels now use d(i)/d(ii)/e in both figure and legend; Figure4 uses c(i)/c(ii)/d/e.
5. **Fig5 layout bug**: the 3x2 network figure used three x positions for a two-column grid, so two axes overlapped and the page had a large blank region. Fixed to two columns x three rows with explicit positions; panel labels/titles no longer collide and panels fill the canvas.

Lesson: always assert that the number of x positions equals the number of grid columns and y positions equals rows; inspect one rendered page before accepting a multi-panel layout.

## Colour source of truth (2026-12-08)

When a manuscript/preprint figure exists, its colours are canonical. Do not remap them to a generic skills palette.

GRP manuscript palette:

- blue #2C7FB8
- teal #1D91C0
- green #31A354
- red #DE2D26
- purple #756BB1
- orange #F16913
- gold #F4A261
- grey #969696
- light grey #C8C8C8
- dark #252525

Fig1-4 use the canonical PDFs; Fig5 uses the same blue/orange/grey/red palette. The earlier #0D5673/#4E8EAD/#16786F/#C77A24/#B8453E/#6C5079 palette is not used for these figures.

## Added-figure density rule (2026-12-09)

A new figure (for example Fig5) must match the manuscript figures in information density, not only in font and palette. Every panel needs: a claim title, labelled axes/units, value labels or a legend, and at least one comparison or annotation that earns the panel. Bare bars with no legend or units are below the manuscript standard.

Fig5 reference: network schematic with conductance labels; fine/coarse capacity; stacked route shares; Q/Q′ entries; A–D endpoint capacity; gap scan with maximum.

## Reference-layout parity (2026-12-09)

The failure mode was not font size; it was treating skills as a style filter instead of a reference-matching problem.

Mandatory checks for an added figure:

1. **Grid parity**: count rows × columns from the manuscript figure. Fig1-4 are 2×3 (two rows, three columns). A 3×2 figure is not interchangeable.
2. **Aspect parity**: match the reference width/height ratio (Fig1-4 are about 183×130 mm).
3. **Colour parity**: sample the actual manuscript colours; do not assign the generic skills palette. For GRP: #225689, #5486B2, #A8CADD, #AA514D, #35975B, #34264C, #9BA0A1.
4. **Chart-type diversity**: one figure must use several evidence forms (schematic, dot/dumbbell, stacked share, slope, lollipop, step/area). All-bar figures fail the density requirement.
5. **Information density**: each panel needs a claim title, units, values and a legend or direct label.
6. **Side-by-side check**: place reference and current figure at the same width; compare grid, palette, panel order and chart type before accepting.
