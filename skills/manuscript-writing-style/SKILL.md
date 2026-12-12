---
name: manuscript-writing-style
description: Use when drafting, rewriting, trimming or reviewing manuscript prose or captions — Introduction, Results, Discussion, Methods paragraphs, figure or table captions, subheadings, title, abstract — or when asked to tighten (精簡) text, fix unclear, vague, wordy or negative sentences, or check a paragraph against the author's house style.
allowed-tools: Read Write Edit Bash Grep Glob
metadata:
  type: writing-style
---

# Manuscript Writing Style (author's house style)

## Overview

The author's sentence-level and section-level rules, distilled from many review rounds. Each
rule below is one the author corrected at least once. `manuscript-outlining` decides structure
(figures → deliverables → subheadings → scaffolds); this skill decides what each section's
sentences must be and how they read. Where the two disagree on how a Results paragraph opens,
this skill wins (author decision: Results follow the lab's prior-paper format, below).

**Core principle:** every printed sentence gives the reader a fact or a step of logic, in
specific words, about our own work, stated objectively. Detail that supports a number lives in
the caption, Methods or SI, not in the prose.

## Section recipes

Each recipe states what the section IS, in order. Draft to the recipe; then run the sentence
checklist.

### Introduction

Every body paragraph answers the same six questions, in order, one or two sentences each:

1. Why does this matter? (`% statement`)
2. Where is the literature now? (`% context for statement`, `% necessary details`)
3. A concrete prior work: what it did **and what it found or enabled** (`% example`, opened
   "For instance,…"; `% example details` gives its result, with numbers when they exist).
4. What is the gap? (`% echo statement`, a "However,…" sentence naming what remains unmeasured)

The last paragraph answers the rest:

5. How do we solve it? ("In this study, we…")
6. What do we contribute, and how does it answer question 1? (main result first, then
   supporting results, then a closing sentence that ties back to paragraph 1)

Format: one sentence per line, each preceded by its own `% label` comment line, paragraphs
headed by a `% --- Paragraph N — topic ---` comment. Draft from those comments: when the author
has written the labels, fill each with exactly one sentence that does that job.

- The paper's main contribution (the thing only this work shows) is the subject of the "In this
  study" paragraph's main-result sentence and of the title. A title that only says what the
  model can do ("generates realistic X") is too generic.
- Every cited work gets its contribution stated, not just its existence ("ROSIE predicts 50
  markers, such as A, B and C" then what those predictions revealed).
- Each factual sentence about the field carries citations; reuse the author's earlier papers'
  references where they fit.
- The broad class comes first, the specific model after as the example ("deep learning
  models…; for instance, PixCell, a diffusion model…").

### Results

- **Opening overview paragraph** before the first subheading: the pipeline stages and what is
  evaluated, one sentence each, each with its figure reference.
- **Subheading** = the section's claim as a complete declarative sentence.
- **First sentence** states what the section tests or why it follows from the previous one
  ("We test whether…", "To identify…, we…", "X motivates…"). It never restates the subheading.
- **Measurement in brief:** one or two sentences, only what the outcome is unreadable without.
  The procedure belongs in Methods.
- **Outcomes with numbers**, active voice, present tense, "we". Point values only.
- **Ending:** what the result enables, or the hand-off ("We next test whether…"). A closing
  sentence that repeats the subheading is not an ending.
- **Paragraph length 50–250 words** (author, 2026-12-11); a small overrun is acceptable. Applies to
  every section's paragraphs, not only Results. Share-space Results measure 66–239.
- **2–5 paragraphs per Results subsection** (share-space: 2, 4, 4, 5). More than five means
  outcome groups should be merged, or the subsection split under its own subheading.
- One LaTeX paragraph per step (design, outcome group, hand-off). No `% label` comments in
  Results; no sentence exists only to carry a claim.
- A comparison that matches known biology says so and cites it ("consistent with the enlarged
  nuclei of carcinoma cells [cite]"); state when the measurements used for it are independent
  of the ones that defined the groups.

### Methods

- Subsections in pipeline order; within a subsection, bold run-in heads (`\textbf{Cell
  state.}`) instead of italic paragraph openers or extra paragraphs.
- Each block opens with its purpose ("To assign a cell state to each nucleus, we…"), then the
  procedure. Do not open with a detail ("A cell is dead when…").
- Cite every dataset, model and tool at first use; give the exact values (thresholds, steps,
  guidance scale) and the equation when a reader needs it to reproduce the step.
- Define a symbol once here and reuse the same symbol in Results and captions.
- Cite schematic figures only (pipeline, stages), never result figures.
- Drop sentences that only reassure ("all edits are repeated with a second seed to check…")
  unless a result in the paper uses them; then point to that result.

### Discussion

- One paragraph per figure deliverable, most important first (not a Results recap in figure
  order by default). Each paragraph: the deliverable → what it means against prior work →
  what it enables.
- Limitations are stated as facts. A "future work could test…" sentence earns its place only if
  it cannot be done now; otherwise drop it.
- Speculative outlook (e.g. simulation, other cohorts) lives only here.

### Captions

Model: the author's share-space paper (main captions 100–320 words, SI 30–170).

- **Title:** one declarative sentence stating the figure's deliverable; two clauses joined by
  "and" or "but" may carry two findings.
- **Shared lead-in (optional):** after the title, one sentence with what every panel shares —
  data set, n, rendering or inference setting — so panels do not repeat it.
  ✅ "Edits on 300 held-out CRC36 tiles, each rendered with the tile's own UNI-2h reference and
  starting noise; H and E z-scored within each tile."
- **Panels describe:** for each panel, what is drawn — axes and units, marks, colors, symbols
  (†, *), what the error bar is (SD/SE/CI, over what, n), the data source. Text printed inside the
  figure that explains (annotations, marker keys, notes beside a colorbar) moves to the caption.
- **Key, meaning:** give encodings as "key, meaning" pairs separated by semicolons, not full
  sentences.
  ✅ "dashed, mean; dotted, the difference in real H&E; filled, CI excludes zero; blue, favorable."
  ❌ "The dashed line indicates the mean and the dotted line shows the difference in real H&E."
- **n per subset:** when a metric or panel uses a subset, give its n there.
  ✅ "PQ and DICE: the 298 with a non-empty target mask"; "n = 203 (type swap), 212 (state swap)".
- **Refer, don't repeat:** a panel encoded like an earlier one says so ("As B, unpaired
  inference"; "Units and shading as Fig. 5D").
- **Define at first use:** every abbreviation and symbol on the figure is defined in its own
  caption ("Params, trainable parameters"), so each caption reads on its own. Say where a
  quantity is absent ("FUD has no SD").
- **Interpretation: avoid where possible, not forbidden.** Prefer moving "because", "so",
  "indicating", "which means" clauses and stated results to Results. A short interpretive clause may
  stay when the author wants the figure readable on its own; keep it out of the panel entries,
  which only describe. Author preference varies: keep the sentence in the draft and propose the move; remove it only after
  the author agrees.
- Define a quantity once in the caption instead of repeating it in every row or label.
- **Introduce in story order:** do not name a condition, mechanism or model variant in a caption
  before the figure that introduces it; describe the panel generically ("CPM simulation of the
  window at day 14") and keep the run details in Methods.
- **State pooling:** when a value pools time points, windows or seeds, say so where it is given
  ("pooled over days 14–28; n = 14 windows (CRC16), 13 (CRC34)").
- Short: if a caption needs a paragraph to explain a panel, the panel or the term is unclear —
  say so to the author.

### Abstract

Written last, after every other section is settled.

## Sentence checklist

Run on every sentence you write or edit. Each line: the rule, then the author's correction it
comes from.

| # | Rule | Before → after |
|---|---|---|
| 1 | Every sentence carries a fact or a logic step. Delete it if the reader loses nothing. | "…while the TME input decides where its nuclei sit." → deleted (no new information) |
| 2 | Name the thing. No "spatial maps", "the input", "a label-free image", "the attribute" without saying what. | "from spatial input maps" → "from maps of where each nucleus lies" |
| 3 | Every pronoun has one clear antecedent; "they/these models" must not read as other authors' work when it is ours. | "they change one channel group…" → "we change one channel group…" |
| 4 | Active voice, "we", for our actions. | "Each change can be attributed…" → "we attribute each change…" |
| 5 | Objective, not negative. No "loses", "only", "cannot", "fails", "ignores"; do not disparage other models. | "A keeps its gain and B again reaches most of it" → "A and B reach similar performance" |
| 6 | Direction lives in the verb; numbers unsigned. "Raise/gain" only for a favorable change. | "cell state raises FUD by 3.0" (FUD lower = better) → "cell state worsens FUD by 3.0" |
| 7 | Give before and after, and say compared to what. No chains of differences of differences. | "moves the difference by 0.10, so pixels end 0.05 lighter" → "the region goes from *a* darker to *b* lighter than the rest of the tile" |
| 8 | No undefined jargon or loaded words ("background", "regime", "orthogonal", "dose", "contexts"). Define a recurring quantity once, then use its symbol. | "beyond its background spread" → "a mean larger than its SD over the seven combinations" |
| 9 | Prose gives point values. CIs, SDs and n go to the caption; a number shown in a figure or table is not repeated in prose. Exception: a number in no figure keeps its CI. | "0.045 (95% CI 0.042–0.049)" → "0.045" |
| 10 | Summarize, then point. Long lists of per-condition numbers become "improves A and B (Fig X)". | "(FUD 368 with neither, 171 with…, LPIPS…)" → "realism is best with both (Fig 3B)" |
| 11 | No unsupported speculation ("may be because"). Give the evidence and citation, or drop it. | — |
| 12 | One comparison per sentence; use "respectively" for paired lists; split long sentences. | "rounder in 68.3% and 61.2% against cancer and healthy nuclei, respectively" as its own sentence |
| 13 | Reference the panel at the granularity of the claim: the whole figure when the claim spans it. | "(Fig 4A,C)" for a whole-figure claim → "(Fig 4)" |
| 14 | One term per concept, everywhere (prose, captions, figure labels); keep the project's terminology table. | "population" / "class" / "cell type" → "cell type" |
| 15 | No arrows (→, ↔) in prose, titles or captions; write the words. | "cancer↔immune" → "cancer and immune labels swapped" |
| 16 | Italics only for model names, conventional Latin (*in silico*) and math. | — |
| 17 | No colon-description sentences ("X: description") except one per paragraph for a needed enumeration. | — |
| 18 | No file paths, script or data-file names in printed text; provenance goes in `%` comments. | — |
| 19 | Precision follows the uncertainty; one decimal count per column; consistent significant figures. | "0.0436" with SD 0.02 → "0.04" |

## Working rules

- **Propose before editing:** show each changed sentence as old → new with a one-line reason;
  apply only after approval, all at once.
- **Verify before asserting:** a claim about a panel, metric, probe or model matches the
  figure-generation code and data, not memory or planning notes.
- **Record the decision:** when the author settles a wording question, add a row to the
  project's terminology file so the rule holds in the next session.
- **Rebuild** the document after edits and check the changed pages.

## Self-check before handing back

- [ ] Introduction: six questions answered; one `% label` per sentence; every cited work has
      its contribution; gap opens with "However,"; contribution ties back to paragraph 1.
- [ ] Results: first sentence tests/motivates without restating the subheading; measurement ≤ 2
      sentences; no CI/SD/n in prose; ends on what it enables or a hand-off.
- [ ] Captions: title is a sentence; panel entries describe in "key, meaning" form; interpretation
      kept to a minimum; every error bar says what and over what; every abbreviation defined.
- [ ] Every paragraph 50–250 words (small overrun OK); Results subsections have 2–5 paragraphs.
- [ ] Every sentence passes checklist rows 1–8.
