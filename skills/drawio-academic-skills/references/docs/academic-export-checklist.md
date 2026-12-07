# Academic Export Checklist

Use this checklist for `meta.profile: academic-paper`.

## Required

- `meta.figureType` is present and is `architecture`, `roadmap`, or `workflow`.
- `meta.title` is present and suitable for figure captioning.
- Theme is `academic` or `academic-color`.
- Output bundle includes `.drawio`, `.spec.yaml`, `.arch.json`, and a 300dpi `.png` (falls back to `.svg` when draw.io Desktop is unavailable).
- All formulas use the math typesetting guidance.
- Colors are not the only carrier of meaning.
- Visual checks use the exported PNG (or fallback SVG) or Desktop-exported final artifact before any browser/live screenshot.

## Recommended

- `meta.description` explains the figure intent or context.
- `meta.legend` is present when icons or mixed connector styles are used.
- Label font classes stay uniform (module title 22 / node 20 / edge label 18 / text 16 by default); manual `style.fontSize` overrides stay class-consistent and inside their boxes.
- Extra whitespace is cropped before final export.
- Line styles, node sizes, and stroke widths are consistent across the figure.
- The default 300dpi `.png` covers thesis, A4, Word, and raster-first workflows (draw.io Desktop required; falls back to SVG when absent).
- For Word/thesis delivery prefer a Desktop-exported PNG; SVG text needs Times New Roman and SimSun installed on the viewing machine.
- IEEE vector submissions accept PS/EPS/PDF only (no SVG); attach a Desktop-exported PDF when targeting IEEE.

## Print Sizing

Labels print at `fontSize x print-width-pt / canvas-width-px` pt when the figure fills the target width (cn-thesis text block = 440pt, IEEE single column = 252pt, double column = 516pt). Keep the result at 9pt (CN) / 8pt (IEEE) or higher. Minimum label fontSize:

| Canvas width | cn-thesis (440pt/9pt) | Single column (252pt/8pt) | Double column (516pt/8pt) |
| ------------ | --------------------- | ------------------------- | ------------------------- |
| 630px        | 13                    | 20                        | 10                        |
| 1000px       | 21                    | 32                        | 16                        |
| 1200px       | 25                    | 39                        | 19                        |
| 1600px       | 33                    | 51                        | 25                        |

Set `meta.print: { target: cn-thesis | ieee-single | ieee-double }` (or custom `widthPt`/`minPt`) so the validator checks the figure; without it, only canvases wider than 1500px are checked against the IEEE single-column floor. Design the canvas for the target width instead of scaling down a wide drawing.

## Reference Image Replication Acceptance

1. Before drawing, walk the source regions and give each item a stable ID. Record source bounds, the expected visual result, and an observable acceptance criterion. Include labels, formulas, shape boundaries, motifs, connectors, shared stems, junctions, crossings, and arrowheads. Group identical repeated elements only when their count and positions are still checked.
2. Fix the reference canvas and coordinate origin. For rasters, use OpenCV to measure borders, wire centerlines, and gaps, then inspect the detected geometry over the source. Encode confirmed measurements as explicit node bounds and connector attachment points or waypoints. Use a junction or an invisible anchor when the visible fork is on a shared wire. Keep confirmed coordinates unsnapped. Document manual readings, fallback, and uncertainty. Decide which lines connect by tracing the source visually.
3. Render the actual delivery artifact. For vector delivery, rasterize that artifact for pixel measurements or inspect it directly at an equivalent scale. Align using stable landmarks outside the defect, and document any scale, offset, or measurement tolerance. Use one transform per figure, with no local warping. Compare same-scale crops, starting from the source inventory. Record both crop paths and pass, fail, or unverified for each row.
4. Repeat export and comparison after edits. Check touched rows and nearby items that could have moved or been covered. Before delivery, reconcile the full inventory with the last export. A global similarity score or a valid source file cannot clear a missing local check.
5. For formulas, compare exact symbols, superscripts and subscripts, fraction layout, delimiters, baseline, explanatory note, containment, and overlap. For connections, inspect the visible contact points, fork location, shared stem, bends, and arrowhead landing.

### Calibrate samples before full assembly

| Feature | Source record | Sample export check |
| --- | --- | --- |
| Connector | Record the start, bends, fork, arrow tip, target border, and signed gap along the last segment. Mark the source gap unverified if the tip and stroke cannot be distinguished. | Measure the same landmarks and gap. Preserve the observed contact or gap. Use a tolerance tied to resolution and antialiasing, and state it in the ledger. |
| Type | Group repeated labels by script, role, weight, and math style. Record line count, ink bounds, baseline or an observable baseline proxy, and apparent weight. | Try representative CJK, Latin, mixed, and math headings or labels using the delivery renderer. Record resolved font choices and compare ink dimensions, placement, and weight before reuse. A raster match alone does not identify the source font. |
| Fill | Sample clean patches across each flat region or face, including both ends and the center. Keep samples away from strokes, grids, and lettering. | Use a flat fill when distributed samples support it. Use a vector gradient when clean samples show a coherent trend, then check held-out patches. Record corner and face contrast separately. |
| Compound shape | List each visible face, its corners and color, the line count and spacing in each direction, and how the grids meet at shared edges. Check distinct motifs separately, including concatenated blocks. | Export one instance before repeating it. Inspect all visible faces and seams at source scale or magnified at the same scale. Reuse the calibrated prototype and still check each instance in the final export. |

### Confirm sample settings before reuse

1. Lock the renderer, scale, reference crops, and landmark definitions before comparing candidates. Check that the rendered glyphs have the expected serif form, weight and italic treatment. Compare a second string per reusable font class where possible. Group labels only when the same settings work for both. Otherwise record separate styles. Inspect final glyph silhouettes for weight, clipping, and horizontal or vertical displacement, even if an aggregate score improves.
2. Record gridline positions relative to each face and the projected lines on its adjoining faces. For composite tensors, measure each seam and its top-face continuation explicitly. Check the sample export at the same scale and measure line placement as well as line count. Preserve irregular spacing when confirmed by the reference.
3. Compare arrow tips in the rendered sample against the source using the same tip and border definitions. Adjust the vector endpoint based on where the renderer places the visible tip. Check both centerline gap and flank placement if the arrow shape is visible. Freeze sampled palettes using separate check patches, covering every distinct face and box style.
4. Retain the source crops, sample settings and pass, fail or unverified status. If a sample remains unresolved, keep that limitation open on the final ledger. Freeze the first full export after preflight and compare it before making full-figure revisions.

### Specialized type, fill, and compound shape checks

- Record the actual available font family before rendering. For mixed text and math, inspect the body and script independently. Measure ink bounds on source crops isolated from borders and grid lines. Fit size and weight to the body, then fit script size, vertical offset and spacing. Keep full expressions as editable text where the delivery format supports it. Compare body and script bounding boxes and ink coverage on delivery renders. A matching bounding box alone leaves glyph shape and weight open.
- Treat each visible face and material segment as its own color sample region. Use polygon interiors and exclude labels, intersections and projected grid lines from both calibration and validation patches. Reserve separate patches before fitting flat colors or gradients. Inspect residuals across the face and introduce a gradient only when multiple clean samples support a spatial trend. Flag patches that land on strokes in either image and record why a replacement was used.
- Check a compound prototype with every seam, face color and label in place. Measure front-to-back projection, front and side boundaries, seam continuation on the top face, and intersections with the shared edges. Sample grid lines against the local face fill to match their contrast. Distinguish seams, outlines and ordinary grid lines. Verify both the assembled prototype and the corresponding crop in the first full export, including the most complex composite shape.

### Repeat verification on the complete export

1. Give each open issue a source crop, measurable criterion, affected regions, current result and proposed change. Set the tolerance before the comparison and retain it across revisions. Record resolved font names, and consider registered ink profiles or contours when labels share a bounding box but have different strokes.
2. Extract clean face samples separately from edge profiles. Fit a projected edge using multiple cross-sections and compare its endpoints and centerline in the rendered crop. Use the original and rendered images at the same scale. If independent interior patches disagree, inspect whether a line crosses the patch or whether the source needs a spatial fill model.
3. After a revision, retain its complete rendered artifact, recompute the affected rows and recheck previously passing groups. Compare per-region errors alongside qualitative checks. A lower full-image score cannot clear an individual failing row.
4. Repeat while a remaining difference has a concrete correction. Keep the first full export and its result separate from the final passing revision. If source resolution or font availability prevents an open row from being established, document the observed limit and leave the row unverified.

### Preflight before the first complete export

- Treat dimension strings, variable labels, and captions as separate text roles. Measure rendered bounds and ink on the same-size sample, including at least one repeat at its actual destination. Check width, height, baseline and stroke weight. Apply a local correction where a repeated setting fails. Inspect the formula's symbols and weight separately from its bounds.
- Render the highest-risk assembled sample with text, fills, grid intersections and strokes. Check both clean face colors and line cross-sections on the same exported sample. Correct the source settings and re-render that sample before copying them into the full page. Carry unresolved rows forward with evidence.
- Freeze and retain the first full export after sample calibration. When evaluating whether the procedure transfers, use a different reference with thresholds set before full export. Reuse the verification method and recompute the reference-specific geometry, palette and label settings.

When evaluating first-pass performance, keep the first complete export and its ledger. Calibration samples precede that export. Label subsequent full renders as revisions and retain the original result for comparison.

A residual MLP regression can use two exports with the same main input and output. In the passing export, one wire leaves the tensor and enters the MLP frame before a fork leads upward from the main wire ahead of the first Linear. In the failing export, the bypass starts on the tensor face. Hide the labels identifying the variants during review. Require the reviewer to identify the wrong takeoff point and the missing internal fork from the exported image, even though both variants reach the addition node.

## Review Questions

- Is the figure still readable when inserted into an A4 thesis or paper page at normal zoom?
- Would this still be readable when printed in grayscale?
- Does the figure still make sense if the reader cannot distinguish red vs green?
- Are caption, legend, and abbreviations clear without the surrounding paragraph?
- For journal / IEEE submission, did you export vector (PDF/EPS) **explicitly** rather than relying on the default raster PNG?
