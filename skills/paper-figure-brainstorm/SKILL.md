---
name: paper-figure-brainstorm
description: Use when planning a new manuscript or supplement figure before any plotting code exists, deciding or reworking panel layout or a figure's structure, choosing between layout arrangements, comparing layout options, or when the user is unsure how to arrange panels or asks for a layout mockup. Covers the ideation phase of a publication figure — layout decisions, not rendering.
license: MIT license
metadata:
    skill-author: pohaoc2
---

# Paper Figure Brainstorm

This skill covers the **design / ideation front-half** of building a publication
figure: understanding what the figure must say, proposing layout concepts the user
can see and choose between, and finetuning the chosen layout before any plotting
code is written.

It does **not** cover rendering standards (fonts, spines, consistency, export). When
the layout is locked, hand off to the **paper-figure-refine** skill, which owns the
plotting-code standards and the final inspection checklist.

```
paper-figure-brainstorm  →  paper-figure-refine
(what & where)            (how it's rendered & audited)
discovery, mockups,       layout standards, code
select, finetune, lock    constants, render, checklist
```

## When To Use

- Starting a new main-text or supplement figure from scratch.
- Restructuring an existing figure (moving panels, changing the grid, splitting main vs SI).
- The user is unsure how to arrange panels and would benefit from seeing options.
- The user wants to compare 2–3 layout directions before committing to code.

If the layout is already decided and the task is only to render or fix styling, skip
straight to paper-figure-refine.

## The Pipeline

Run these four phases in order. Do not generate plotting code during this skill — the
deliverable of this skill is a **locked layout spec**, not a rendered figure.

```
1. Discovery   → understand intent, constraints, panel inventory
2. Mockups     → 2–3 layout concepts as a self-contained HTML file; user selects one
3. Finetune    → user adjusts the chosen concept (drag / annotate / grid)
4. Lock        → freeze a layout spec, then hand off to paper-figure-refine
```

## Phase 1 — Discovery

Before drawing anything, ask the discovery questions. Ask them as a short batch (or one
at a time if the user prefers). Lead with the deliverable question — it shapes every
later choice.

Required questions:

1. **Main message** — *In one sentence, what is the single takeaway a reader should get
   from this figure?* If the user lists several, ask which is primary; a figure with no
   primary message usually needs to be split.
2. **Role & venue** — Main-text or SI? Target journal, and which width class
   (single-column / full-column, half-column, or double-column)? Required DPI or vector
   format?
3. **Panel inventory** — What panels go in, how many, what data/plot type each is, and
   how they relate (sequence, comparison, hierarchy)?
4. **Standalone vs supported** — Should the figure be readable on its own, or is it
   carried by caption and body text? This sets how much labeling and annotation the
   layout must hold.
5. **Consistency anchors** — Are there sibling figures, an existing palette, or shared
   style constants this figure must match? Point to them so the design reuses them.
6. **Priority under pressure** — If space is tight, which panels are must-have and which
   can move to SI or be dropped?
7. **Reference** — Is there an existing figure (in this paper or published) whose layout
   the user wants to emulate or avoid?

Optional, when relevant: aspect constraints, number of conditions/categories (affects
legend and color load), whether any panel needs a square plotting area (shared-unit
scatter, correlation heatmap).

Capture the answers as a compact brief before moving on. If the answers reveal the
figure is really two figures, propose splitting before designing.

### Panel–claim audit (before any mockup)

Check every proposed panel against the main message and the paper's storyline. Each item
below came from an author correction; a panel that fails one is redesigned, moved to SI or
dropped before layout work starts.

1. **The comparator is on the axis.** If the claim is "X beats Y", X and Y appear in the same
   panel on the same scale. Prefer absolute values to a difference of differences.
   ❌ Plotting only "patch minus CPM-day-0 distance" for a "CPM is better than patch" claim.
2. **Evidence is not circular.** A statistic the model was fitted to cannot show that the fit
   works; open the objective's term list and check. Use held-out readouts, or label the panel
   as "what the fit matched".
3. **Story order.** A condition, mechanism or term appears (in a panel, legend or caption) only
   from the figure that introduces it. Each figure answers one storyline question; extra
   conditions go to SI.
4. **Area matches content.** A panel that carries one fact gets a small footprint (e.g. a narrow
   panel aligned with existing rows); the full version goes to SI.
5. **No duplicates.** Do not draw the same content twice (e.g. an identical day-0 column in
   every row, or a panel repeating another panel's tile).

### Ask vs default

Block on the user only for answers that change the deliverable and cannot be inferred:
main message, main-text vs SI, venue/width class, panel inventory, must-have panels.
For everything else, pick a default, state it, and continue:

- **Consistency anchors:** if sibling figures exist in the project, reuse their
  constants without asking; if none exist, note "no anchors found" and proceed.
- **DPI/format:** default 300 dpi PNG plus vector PDF when the venue doesn't specify.
- **Aspect constraints:** default to the width class's natural proportions.

✅ "No sibling figures found, so no anchors; defaulting to 300 dpi + PDF. Two things I
do need from you: main-text or SI, and the one-sentence takeaway."
❌ Asking "should the mockup boxes be gray or white?" — mockup styling never changes
the deliverable; it burns the user's attention budget.

## Phase 2 — Concept Mockups

Propose **2–3 distinct layout concepts** and present them as a **single self-contained
HTML file** the user opens in a browser. Concepts should differ in arrangement, not just
spacing — e.g. "A across the top, B–D as a row beneath" vs "A and B stacked left, C–D
stacked right".

Mockup rules:

- One self-contained `.html` file (inline CSS/JS, no external assets) so any agent
  reproduces it identically and the user opens a single local URL.
- Each panel is a **labeled box** (bold A, B, C…) sized to its real relative footprint —
  use the actual width class and panel proportions, not arbitrary boxes. Use placeholder
  content (a sketch of the plot type, axis stubs, a caption stub), never real data.
- Render all concepts at the **same target width class** so the user compares like with
  like.
- Provide a **select-one UI**: each concept has a clearly labeled "Choose this layout"
  control, and the page reports the current selection back in plain text the user can
  copy (e.g. a textbox that prints `SELECTED: Concept B`).
- Keep boxes honest about constraints from Phase 1: square panels stay square, equal-
  status panels stay equal size, the double-column concept is actually double-column.

Tell the user to open the file, compare, and pick. Record the selected concept.

## Phase 3 — Finetune

After a concept is selected, offer the three finetune mechanisms and let the user pick
one for this session (their fidelity/effort trade-off differs):

1. **Draggable mockup + coordinate export (highest fidelity).** Make the selected
   concept's panels draggable and resizable boxes. A **"Copy layout"** button serializes
   every panel's position and size — in **inches and as fractions of figure width/height**
   — into a textbox the user copies and pastes back. This lets the user place blocks
   exactly where they want and zoom panels in/out, and the result round-trips into code
   cleanly. Prefer this when the layout needs precise placement.
2. **Annotation overlay (quick, approximate).** Render the selected concept as a static
   image with a transparent canvas on top; the user draws rectangles/arrows ("move this
   block here", "make this bigger") and screenshots it back. The agent infers intent from
   the sketch. Good for fast, rough direction.
3. **Numbered coordinate grid (no drawing).** Overlay a labeled grid (rows × columns)
   on the concept; the user references cells in text — "move C to row 2, col 1",
   "let A span cols 1–3". Simple and precise enough when the layout is grid-like.

When using mechanism 1, the exported coordinates ARE the layout spec — carry them
verbatim into Phase 4. For 2 and 3, translate the user's edits into explicit panel
coordinates and read them back for confirmation before locking.

Iterate finetune → re-show → adjust until the user approves the arrangement.

## Phase 4 — Lock & Hand Off

Freeze the approved layout into a compact **layout spec** and confirm it with the user.
The spec is the contract the rendering skill consumes:

- **Width class** and figure dimensions (inches) + DPI/vector target.
- **Panel inventory**: for each panel — letter, plot type, and its box as inch
  coordinates AND figure-fraction coordinates `[x, y, w, h]`.
- **Equal-status groups**: which panels must share height/width, which cells must be
  square, which gaps must be equal (in inches).
- **Style anchors**: palette, marker mapping, font family, and any shared constants from
  the consistency anchors in Phase 1.
- **Main vs SI** placement and filename mapped to the figure number.

A spec is locked only if **every field above is present**. A spec missing a field is
not locked — fill it, or mark that field explicitly `TBD: <who decides>` so the gap is
visible. Do not hand off a prose description in place of the field list; refine
consumes fields, not paragraphs.

Then invoke **paper-figure-refine** to implement the layout in plotting code, render
it, and run the inspection checklist. Do not write plotting code in this skill — the
hand-off is the terminal step.

## Output Of This Skill

A locked layout spec (text + the chosen HTML mockup file) and an explicit hand-off to
paper-figure-refine. No rendered figure, no plotting code — those belong to the
rendering skill.

## Notes

- Keep mockups cheap: boxes and labels, not real plots. The point is arrangement, not
  data.
- If the user already knows the layout, say so and skip to the hand-off — don't force the
  mockup loop.
- Reuse existing project style constants whenever consistency anchors exist; the design
  phase should not invent a new palette or font when sibling figures define one.
