---
name: paper-figure-refine
description: Publication-ready paper figure rendering standards and inspection checklist for scientific visualization. Use when creating, editing, reviewing, or regenerating manuscript or supplement figures, plotting scripts, Matplotlib/Seaborn figure code, multi-panel layouts, image grids, heatmaps, scatter plots, legends, labels, combined figure previews, or exported paper-figure PNG/PDF/SVG files. Receives a locked layout from paper-figure-brainstorm, or runs standalone when the layout is already decided.
---

# Paper Figure Refine

## Guiding Principle — Simple and Concise

Prefer the simplest encoding that carries the message. Before adding visual ink, ask what
it tells the reader; if nothing, remove it.

- **No decorative color.** Color must encode a variable. Do not color elements by a
  category that position or axis already identifies (e.g. one color per metric when each
  metric has its own axis adds no information). Reserve a small, consistent palette for the
  comparison the figure is actually about.
- **Distinguish compared groups by the lightest sufficient cue** — fill vs. hatch, open
  vs. filled, solid vs. dashed — not by loud color. A clean default for a two-group
  comparison: baseline = open/white with a black edge, comparison = hatched (grayscale-
  and colorblind-safe).
- **Say each label once.** Shared titles belong on a shared axis (one column/row title),
  not repeated in every sub-panel. Remove redundant subtitles and legends the axis implies.
- **Panel letter case follows the target journal** (e.g. Nature family incl. Nature Communications: bold
  lowercase a, b, c; Cell Press: bold capitals A, B, C), aligned by row and column. If no journal is
  set, match the paper's sibling figures; if none exist, ask.
- Fewer panels, fewer colors, fewer words — but never drop data the deliverable needs.

## Workflow

When working on a paper figure:

1. Locate the plotting code and existing rendered output if present.
2. Identify the target journal/page format: single-column/full-column width, half-column width, double-column width, aspect constraints, and required DPI or vector format.
3. Make layout and styling choices in code, using shared constants for font sizes, line widths, marker sizes, palette, target widths, and output resolution.
4. Render the figure from a single reproducible entry point.
5. Open and inspect the rendered image before calling the work done.
6. If multiple figures belong to the same manuscript or report, create or inspect a combined preview of all figures and check cross-figure consistency.
7. Iterate render -> inspect -> fix until the checklist below holds.

Do not declare a figure complete from code alone.

## Verifying Overlap — Do Not Eyeball It

A glance at a scaled-down render **cannot** confirm the absence of overlap; sub-pixel and
sub-20px collisions (a value label touching a title, two labels touching, a tick label
clipped at the axis edge) are invisible at thumbnail size. "It looks fine" is not a check.
Before claiming no overlap, do one of:

- **Measure it.** Get the drawn bounding boxes (in Matplotlib: `text.get_window_extent(renderer)`,
  `ax.get_tightbbox`) and assert that boxes which must not touch do not intersect. This is
  the only way to *know*.
- **Inspect at full resolution, region by region** — open the actual exported pixels and
  look at each dense area, not the whole figure shrunk to one screen.

Usual offenders, check these first: two value labels in one narrow cell; an on-element
label versus the title above it; the leftmost/rightmost tick label clipping the figure
edge; long category labels under grouped bars.

## Wrong-Direction Signals (change method, don't retry)

Any of these means stop and change method — do not run another nudge-and-rerender round:

- **Two rounds of nudging offsets/padding for the same overlap** and it still touches →
  stop eyeballing; measure the bounding boxes (`get_window_extent`, `get_tightbbox`) and
  compute the required offset from the numbers.
- **Each per-panel fix breaks a different panel** → the fix is at the wrong altitude;
  move the value into a shared constant (font size, gap, cell size) and set it once for
  all panels instead of patching panels individually.
- **You are about to scale an already-rendered image to make it fit** → never; go back
  and re-render at the target size.

## Common Pitfalls (verify, don't assume)

- **No-uncertainty is not zero-uncertainty.** A quantity with no error bar (e.g. a
  distribution-level metric) must be drawn with *no* error bar (`yerr=None`), never
  `yerr=0` — zero draws a degenerate cap that reads as a measured zero spread.
- **Always show the axis that carries the values.** Do not delete the value axis or let
  each small cell autoscale silently; a reader must be able to read magnitudes. When
  comparing several quantities with *different* ranges, put same-range quantities on one
  **shared axis** and any off-range quantity on its **own axis** — never force unlike
  ranges onto one axis, and never drop the axis to hide the mismatch.
- **On-element value labels need axis headroom.** Add ~15–20% headroom above the tallest
  bar/point (plus its error bar) so labels do not collide with the frame or the title.
- **Any non-obvious encoding needs a key.** If groups are distinguished by fill/hatch,
  open/closed markers, or line style, include a legend stating the mapping — position or
  hatch alone is not self-explanatory.
- **Example/qualitative panels must show every input the result depends on.** If an output
  is produced from some input (a reference image, a conditioning map, a paired sample),
  show that input in the panel; do not show only the output and assert the relationship.

## Layout

- Keep figures compact: minimize whitespace, keep related panels close, and avoid empty bands between panels.
- Size final figures to a journal-appropriate width, such as single-column/full-column, half-column, or double-column width. Use one width class consistently for figures that should align in the manuscript.
- Use square plotting areas when both axes share units, such as scatter plots with equal ranges or correlation heatmaps.
- Keep equal-status panels physically equal: panels in the same row share height, and the same kind of plotting area has the same physical size across panels.
- Build panel-size relationships into the layout. For example, make a stacked panel width equal to the combined width of panels above it by construction.
- Never distort a rendered image. Re-render panels at the target size, or scale proportionally with the same factor on both axes.
- Align panels by data region, not outer figure box. Use the axes box, plotted marks, image tiles, heatmap cells, or schematic content plus the labels that should read across panels.
- Show all four axis spines in black unless the target journal style explicitly requires another axis style.

## Absolute-Inch Layouts

Use absolute inches when equal physical gaps or square cells matter.

- For equal-status image tiles or sub-panels, define one square cell size and one gap constant in inches, then place each cell with `fig.add_axes([x/fig_w, y/fig_h, cell/fig_w, cell/fig_h])`.
- Do not rely on `GridSpec(wspace=..., hspace=...)` for equal physical gaps. Those values are fractions of average cell width or height and diverge when figure width and height differ.
- For heatmaps that need square cells, size the host axes to `n_cols * CELL_IN` by `n_rows * CELL_IN`; then let the image fill that axes.
- Place repeated headers, indicators, and column labels using a figure-wide overlay axis in inch coordinates. Move these elements by editing inch offsets, not axis fractions.

Useful implementation patterns:

- Define `FIG_W_IN`, `DPI`, `FONT_*`, `PANEL_*`, `CELL_IN`, and `GAP_IN` constants in one shared module or near the figure entry point.
- Use `fig.add_axes` with inch-derived normalized coordinates when cell size, gutter size, or panel alignment must be exact.
- Measure rendered axes extents when aligning plots to adjacent schematics, images, or panels with different label lengths.

## Image Grids

- Make row and column gaps visually equal.
- Avoid solid frames unless the border encodes meaning, such as a dashed reference tile.
- Keep tile aspect ratios intact; crop only when the crop itself is meaningful and applied consistently.

## Panel Labels

- Put a bold letter on every panel, in the target journal's case (see Guiding Principle).
- Align labels in the same row to a shared top baseline.
- Align labels in the same column to a shared left edge.
- Render labels at the figure resolution. Do not resize rendered labels afterward.

## Text

- Prevent all text overlap and clipping, including panel labels, axis labels, tick labels, legends, colorbars, annotations, and labels near figure borders.
- Prefer compact layout with readable text over sparse layout with tiny text.
- Use one font family across the whole figure.
- Use leader lines for crowded direct labels.
- Axis labels must name the metric and units when units exist.
- Tick labels on x and y axes for the same quantity must use the same decimal precision. Shared axes across panels must also share precision.

## Cross-Figure Consistency

- Keep the same kind of text the same physical size across every panel and every figure: axis labels match axis labels, ticks match ticks, panel letters match panel letters.
- Use one source of truth for sizes, line widths, marker sizes, color mappings, category ordering, target widths, and DPI.
- Keep figures that play the same manuscript role on the same export width unless the journal layout requires a deliberate half-width or double-column figure.
- Do not rescale an already-rendered panel or figure to make it fit; rescaling changes text size relative to other figures.

## Combined Figure Preview

For a manuscript or figure set, create a single preview image that stacks all exported figures vertically in manuscript order.

- Normalize each figure to the intended manuscript width class before combining. Most main figures should share the same single-column/full-column or double-column pixel width; deliberately half-width figures should use a documented half-width class.
- Use the combined preview to inspect consistency across figures: font size, panel-label size, line weight, marker size, legend style, color palette, caption proximity if included, and overall visual density.
- Preserve each figure's aspect ratio in the preview. If a preview compositor scales images to a common display width, scale proportionally and use the preview only for inspection; do not overwrite final figure exports with stretched composites.
- Include enough vertical padding between figures to separate them, but avoid so much padding that cross-figure comparison becomes difficult.
- Label or order the preview so the source filename or figure number is clear.
- Treat a combined preview as a required final audit when editing more than one figure or changing shared style constants.

If the project already has a combined preview artifact, open it directly and check that all figures have the expected common width and consistent typography. If it does not exist, create one from the exported figures using a simple image compositor or the project's existing figure build script.

## Markers, Legends, and Color

- Prefer marker styles that remain distinguishable in grayscale and colorblind-safe viewing.
- Use one marker shape per category when categories recur, and keep the mapping consistent across figures.
- Define color palettes and marker shapes once in code and reuse them.
- Use colorblind-safe palettes. Shape, line style, label, or position should carry categorical distinction, not color alone.
- Put legends below or beside the plot when practical, with no frame and no title unless the title disambiguates.
- Keep background fills or region shading subtle. Annotation text should be black unless color encodes meaning.
- Legend entries are plain words a reader understands without the rest of the figure
  ("cells at random positions in each patch", not "jittered" or another panel's shorthand
  such as "round / outlines"). Aim for at most about five entries plus reference lines; more
  means the panel compares too much.
- A panel letter sits above its own legend, never below a legend shared with other panels.

## Values, Intervals, and Pairing

- With up to a few dozen units per group, plot every value (dots) plus a large marker or short
  tick for the mean/median. Do not plot only mean ± a wide interval when the claim is a paired
  (within-unit) change: an interval of absolute levels shows between-unit spread and hides the
  pairing.
- Jitter with a seeded random offset or a beeswarm. Never offset dots by their rank or value:
  that draws a diagonal slope the reader reads as a trend.
- Do not join categorical conditions with lines (one line per unit across conditions reads as
  a zigzag). Give the pairing as paired-difference numbers in the caption, or as a separate
  paired-difference panel.

## Reference Lines and Error Bars

- Make reference lines visually distinct from data and from each other.
- Keep error bars thin and unobtrusive.
- Ensure the caption or nearby manuscript text states what error bars represent, such as standard deviation, standard error, or confidence interval.

## Outputs

- Export high-resolution raster output or publication-suitable vector output as required by the venue.
- Use a white or transparent background according to journal requirements; use white when unspecified.
- Match the filename to the paper figure number when applicable.
- Keep output regenerable from a single function or clearly named command.
- Keep combined previews regenerable from the final exported figures.

## Inspection Checklist

Before finishing, open the rendered image and check:

- No text overlaps, clips, or crosses into neighboring panels.
- Panel labels align by row and column.
- Equal-status plot areas are physically equal.
- Square cells and equal gaps are actually square/equal by visual inspection or inch construction.
- No rendered image has been stretched in only one dimension.
- Axis labels include metric and units where applicable.
- Shared tick precision is consistent.
- Marker, legend, and color mappings match related figures.
- Dots are not offset by rank; no lines join categorical conditions; every legend entry is in
  plain words.
- Export widths match the intended single-column/full-column, half-column, or double-column classes.
- The combined preview, when relevant, shows consistent font sizes, line weights, marker sizes, and visual density across all figures.

## Done — What the Final Report Contains

"Done" is a report with these parts, in order:

1. The exact render command run (copy-pasteable) and the output file path(s).
2. What was inspected: which full-resolution regions were checked, or which bounding
   boxes were measured — named specifically, not "looks good".
3. Checklist verdict: which items pass; any item not checked, listed as unchecked with
   the reason.
4. Combined-preview status, whenever more than one figure exists or a shared constant
   changed.

✅ "Rendered with `python fig3_plot.py` → `figs/fig3.png`. Inspected at full res: title
row, x-tick edges, legend block. Measured bboxes of value labels vs panel title: no
intersection. Checklist passes except combined preview — not run, fig3 is currently the
only figure."
❌ "Updated the constants and re-rendered; everything looks good now." — no command, no
named inspection, no unchecked-items list.
