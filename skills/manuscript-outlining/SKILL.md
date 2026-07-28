---
name: manuscript-outlining
description: Use when starting to outline a paper around finished figures, when a prior paper's voice should be matched, or when asked for Results subheadings, an introduction scaffold, a figure-driven outline, per-figure deliverables, a manuscript skeleton, or a LaTeX manuscript scaffold — before any prose is written.
allowed-tools: Read Write Edit Bash Grep Glob
metadata:
  type: writing-process
---

# Manuscript Outlining (Figure-Driven)

## Overview

This skill outlines a scientific manuscript **from finished figures outward**, in the
voice of a reference paper. Figures are the backbone of the data story, so the outline is
built by first stating what each figure delivers, then turning those deliverables into
section subheadings and sentence-by-sentence scaffolds. Prose comes last.

Two ideas drive everything here:

1. **A subheading — and a figure caption title — is a complete sentence that states a
   deliverable, not a topic.** Not "Cell morphology" but "Distinct cell types possess
   distinct morphology distributions and protein expression." The same rule applies to the
   bold lead of every figure/table caption: it states what the figure shows as a full
   declarative sentence (subject + verb), not a noun-phrase label.
2. **A scaffold bullet states the *purpose* of a sentence, not the sentence itself.**
   The voice and the rhetorical moves come from a reference paper; the scaffold only
   says what job each sentence must do.
3. **Content is venue-invariant; presentation is the venue's skin.** What the figures
   prove, the Results claims, the Methods substance, and the rhetorical scaffolds do not
   change with the journal. Section order, heading length/style, abstract form, and
   length/figure caps do. Build the content **once** as a canonical core, then *render*
   per-journal versions by applying a small venue profile. Never edit a claim inside a
   rendered copy — edit the canonical core and re-render, or the versions drift.

The output is a canonical planning `.md` (bullets allowed — it is an outline, not the
manuscript) plus one rendered outline per target venue. Final prose is produced only in
the last, optional step.

## When to Use

- Starting to plan a paper whose figures are already drafted.
- The user has a prior publication whose writing voice should be matched.
- The user asks for Results subheadings, an Introduction scaffold, a figure-deliverable
  summary, or "outline the paper."
- Before any drafting of Introduction/Results prose — scaffold first.

Do **not** jump straight to writing paragraphs. Produce and confirm the scaffold first.

## Inputs (gather these before doing anything else)

Ask for whichever are not already provided. Do not hardcode any project paths — these are
parameters every time.

1. **Figure source.** Either (a) a caption/figure registry file (a doc that pairs each
   figure with its caption and, ideally, a key-takeaway line), or (b) the figure images
   themselves. You need, per figure: its caption and its single main deliverable. Cover
   both main and supplementary figures.
2. **Voice reference.** One or more prior papers in the target voice. Best case: a source
   whose Introduction annotates each sentence with its rhetorical role. Whether or not the
   reference is annotated, scaffolds are labeled with the skill's **canonical per-sentence
   label taxonomy** (`% statement`, `% context for statement`, `% necessary details`,
   `% example`, `% example details`, `% echo statement`, `% solution and contributions`) —
   defined in Step 3. If the reference annotates its sentences with a *different* label
   vocabulary, reuse those exact labels instead (Step 3 override rule). If no annotated
   source exists, read 1–2 intros in the target voice for tone and the canonical labels
   still apply; fall back to the Nature summary-paragraph template in
   `references/nature_summary_template.md` for the paragraph arc.
3. **Target venue(s) / journal.** Ask for this explicitly if not given — it is not
   optional filler, because it changes how the outline is *rendered*: section order (e.g.
   Methods-last vs Methods-after-Intro, Results+Discussion combined vs split), heading
   conventions (sentence-style Results subheadings vs short vs none, numbered vs
   unnumbered), abstract form (structured vs single-paragraph), figure-count and
   contribution-bullet norms, and length limits. You may be given more than one venue
   (e.g. a primary target plus a fallback) — capture each as a profile (Step 5b). If the
   user truly has no target, render the generic IMRAD profile and say so. The venue does
   **not** change the canonical content built in Steps 2–5a; it only drives Step 5b.
4. **References (required for Methods/Introduction).** Every dataset, model, tool, and
   established method named in the outline must carry a citation. Collect these as you
   scaffold — from the user, the codebase (docstrings, READMEs, recorded commands), and
   the web. **Validate each one before using it**: confirm the title, authors, year, and
   DOI/arXiv ID against a primary source (publisher pages often block fetch — use
   `WebSearch`, the DOI resolver, PubMed, or arXiv). Never cite from memory; an
   unvalidated reference is a defect. Record a citation key per source and an "open /
   to-confirm" list for any you could not verify.
5. **Output path** for the outline `.md` (default: alongside the figure source, named
   `manuscript_outline.md`).

If a PDF must be read for the voice reference and PDF page-rendering is unavailable,
extract text with `pdfplumber` (`python3 -c "import pdfplumber; ..."`) rather than giving
up.

## Process

Create a TodoWrite item per step and work them in order.

### Step 1 — Gather inputs and confirm the figure set
Locate the figure source and voice reference. Read the figure registry (or view the
figures). **Ask the user for the target venue/journal** (Input 3) if not already given,
and record its house rules. Produce a confirmed, ordered list of every figure (main + SI)
with its caption. Confirm the figure order matches the intended narrative before
continuing.

### Step 2 — Per-figure deliverable
For each figure, write **one sentence** stating its single main deliverable — the thing a
reader should walk away knowing from that figure. Pull from the caption's key-takeaway if
present; otherwise distill it from the caption. Record as a table:

| Fig | Stage/role | Main deliverable (one sentence) |

Do main figures and supplementary figures in separate tables. A figure may legitimately
carry two deliverables — note it; it matters in Step 4.

### Step 3 — Derive the voice pattern

**Canonical per-sentence rhetorical labels.** Every sentence-purpose scaffold is annotated
with a label, carried into the manuscript as a `% comment` above the sentence it governs.
The labels are **section-specific**: argumentative sections (Introduction, Discussion) and
evidence sections (Results) make different rhetorical moves, so they take different sets.
Use these as-is unless the voice reference annotates its own (see override below).

**Introduction / Discussion set** (argumentative — motivate, then claim):

- `% statement` — the paragraph's topic claim, stated declaratively.
- `% context for statement` — why that claim matters / the situation it sits in.
- `% necessary details` — the specific facts the reader needs to accept the statement
  (and *why it matters*).
- `% example` — one concrete worked instance, typically opened with "For instance,…".
- `% example details` — the specifics of that instance, when it needs a second sentence.
- `% echo statement` — a closing restatement that re-asserts the paragraph's claim, often
  pivoting with "However,…" to the open gap/problem.
- `% solution and contributions` — in the final paragraph, the "In this study, we…" move
  plus the enumerated `(i)/(ii)/(iii)` contributions.

**Results set** (evidence — claim, then substantiate). Results does not motivate at length
before it asserts; the finding leads, and the rationale for seeking it is bounded to a
single sentence. Realizes the Step-5a Results scaffold
(why → claim → what was measured → outcome → so-what):

- `% why` — *optional, at most one sentence.* The local rationale for this experiment: what
  would be unknown, or unsafe to assume, without it. Never field-level motivation ("H&E is
  the universal stain…") — that is Introduction. If present, `% claim` must be the very next
  sentence. A `% why` that runs to two sentences, or that defers the finding past the
  paragraph's opening, has turned the paragraph into an Introduction paragraph.
- `% claim` — the finding, stated declaratively with its figure reference, as the
  paragraph's first sentence or immediately after a one-sentence `% why`. Not a question
  ("We next ask whether…"), not a purpose clause ("To isolate X, we…"), not a hypothetical
  ("…which would justify…"). The reason for running the experiment belongs in `% why`; the
  claim reports what came back.
- `% measured` — what was run or quantified, only to the extent the outcome is unreadable
  without it. One sentence; the full procedure belongs in Methods.
- `% outcome` — the numbers, with the dispersion the figure actually plots. Several
  `% outcome` sentences per paragraph are normal; qualitative observations are tagged
  `% outcome (qualitative)`.
- `% so-what` — the consequence for the reader, or the setup the next subsection rests on.
  This is what makes it Results rather than a caption transcribed into prose.

**Do not carry the Introduction set into Results.** `% context for statement`,
`% necessary details`, and `% echo statement` are the three that leak most often. `% why`
serves the legitimate need behind the first, but bounded — one sentence, local to the
experiment, never field-level. `% necessary details` becomes `% measured`. `% echo
statement` has no Results counterpart at all: a paragraph that closes by re-asserting its
own opening sentence has no `% so-what` and is not finished.

**Override rule.** If the voice reference annotates its sentences inline with its *own*
label vocabulary, reuse those exact labels instead (voice is borrowed, not invented). If it
annotates nothing, the canonical set above is the default — do not invent a new taxonomy.

Read the voice reference and extract, on top of the labels:
- **Voice cues** to reproduce: e.g. declarative topic sentence, a "However,…" pivot to
  the open challenge, one worked "For instance,…" example per body paragraph, a closing
  enumerated `(i)/(ii)/(iii)` contributions sentence, tense conventions, hedging level.

Capture these so the scaffolds in Step 5 use the reference's structure (or the canonical
default) rather than an invented one.

> **Steps 2–5a build the canonical core (venue-invariant). Step 5b renders it per venue.**

### Step 4 — Results subheadings (canonical, long-form)
Write one **complete declarative sentence** per figure that states that section's
deliverable (reuse Step 2, sharpened into a topic-sentence form). This is the canonical
form; Step 5b may shorten or drop it per venue. Rules:
- Sentence, not noun phrase. It should read as a claim the section proves.
- If a figure carries two deliverables, split into two subheadings and note a one-line
  merge option for venues that want one subheading per figure.
- Keep the figure→subheading mapping explicit (e.g. `R2 (Fig 2)`).

### Step 5a — Section sentence-purpose scaffolds (canonical)
Write a sentence-by-sentence list per section, each bullet stating the *purpose* of one
sentence, using the labels from Step 3.

**Drafting order — work the sections in this sequence, not top-to-bottom of the paper:**

1. **Skeletons first** — lay down the bullet scaffold for Introduction, Results, and
   Methods together (so the through-line is visible) before expanding any one of them.
2. **Methods** — iterate to completion first; it is the most factual and anchors the rest.
3. **Results** — written against the finished Methods and the figures.
4. **Introduction** — written once Results are stable, so the framing matches what was shown.
5. **Discussion/Conclusion** — written after Results+Intro.
6. **Abstract — last.** It is a summary of the finished paper; never draft it early.

Rationale: each later section depends on the earlier one being settled; writing the
Abstract or Introduction first invites claims the Methods/Results don't support.

Guidance per section:

- **Methods.** Scaffold the subsections in pipeline order (data → preprocessing →
  model/analysis → evaluation), one bullet per procedure stating what must be specified
  for reproducibility. Lists are acceptable here. **Attach a validated citation key
  (Input 4) to every dataset, model, tool, and established method**, and surface exact
  reproducibility values (hyperparameters, versions, thresholds) from the codebase or
  recorded run commands rather than leaving them vague. Keep a References section listing
  each source with its DOI/arXiv ID and an "open / to-confirm" list.
- **Results.** The subheadings come from Step 4; under each, scaffold the sentence purposes
  that walk through that figure's evidence, using the Results label set from Step 3
  (optional one-sentence `% why` → `% claim` → `% measured` → `% outcome` → `% so-what`).
  Numbers and outcomes live here, not in Methods.
- **Introduction.** Multi-paragraph, following the reference's pattern. A typical arc:
  - *P1 — the problem:* statement → context → necessary details & why it matters →
    However-gap.
  - *P2 — approach landscape:* statement → context → necessary details → "For instance,…"
    example → echo statement.
  - *P3 — the specific gap:* statement → context → necessary details → However-problem.
  - *P4 — this study:* "In this study, we…" solution → main result → reveal vs prior
    belief → broader context → enumerated `(i)/(ii)/(iii)` contributions.
  Each bullet = the job of one sentence; leave `[cite]` placeholders where references go.
- **Discussion/Conclusion.** Sentence purposes: restate the principal finding (not a
  results recap) → interpret/compare to prior work → mechanism or why it holds →
  limitations → implications and future direction.
- **Abstract (last).** One paragraph, flowing (no labeled subsections unless the venue
  requires). Sentence purposes: motivation/prerequisite → the gap current methods leave →
  "Here we introduce/present…" → how it works → key result(s) → so-what. Mirror the
  voice-ref abstract if one exists. Write only after the sections above are settled.

Map scaffolds to figures where relevant (which figure supports which claim).

### Step 5b — Venue profile(s) + render
For each target venue, write a small **profile** (see `references/venue_profiles.md` for
the schema and presets) capturing only presentation:

```
venue:            <name>
section_order:    [Intro, Results, Discussion, Methods]   # or venue's order
results_subheads: long-declarative | short-declarative(~8w) | none
abstract:         single-paragraph | structured | none
main_figs_max:    <int or n/a>
length_cap:       <words / n/a>
extras:           author-summary | contribution-bullets | none
required_statements: [data-availability, code-availability, competing-interests,
                      funding, author-contributions, ai-use]   # venue's mandatory back matter
```

**Do not stop at IMRAD.** Most journals mandate back-matter *statement* sections that are
easy to forget because they carry no scientific claim — Data availability, Code availability,
Competing interests, Funding/Financial disclosure, Author contributions, and (increasingly)
a generative-AI-use declaration. Read the venue's author guide (or the voice-reference
paper's back matter) for the exact required set and titles, and scaffold every one as a
stub. A reviewer-ready skeleton has these sections present-but-TODO, not absent.

Then **render** the canonical core under each profile: reorder sections, transform the
Results subheadings to the profile's style (shorten the canonical long-form; do not invent
new claims), pick the abstract form, and flag anything the caps force into Methods/SI.
Rendering is mechanical — if a render needs a claim that is not in the canonical core, the
core is incomplete; fix the core, not the render. Pick the matching preset from the
reference file when the venue is a known family; otherwise infer the profile from 1–2
recent papers in that journal.

### Step 6 — Save the outline(s)
Write the **canonical core** to the output `.md` in three parts: (1) per-figure deliverable
tables, (2) canonical Results subheadings with figure mapping, (3) the section scaffolds.
State at the top that bullets are planning-only and final text must be prose, and that this
file is the single source of truth for content. Then write each rendered venue version —
either as a clearly-labeled section appended to the same file (good for 1–3 venues) or as a
separate `*_<venue>.md` beside it (better for 3+). Each rendered version names the profile
it used and refers back to the canonical core for claim wording.

### Step 7 — Prose handoff (optional, on request)
When the scaffold is approved, expand it into flowing prose using a **three-stage** method
(scaffold → topic sentences → full paragraphs with transitions and integrated citations),
or hand off to a dedicated writing skill (e.g. `scientific-writing`). **Expand in the
Step-5a drafting order — Methods → Results → Introduction → Discussion → Abstract —
finishing the Abstract last** so it summarizes settled text. Never leave bullets in the
final manuscript text.

**Topic-sentence pass before full prose.** Do not jump from purpose-bullet scaffold
straight to finished paragraphs. First write *only* the lead sentence of each paragraph or
block — one declarative sentence stating what that unit does — and confirm the whole set
with the user before expanding any of them. For Methods this means the **bold run-in block
leads** (`\textbf{...}` lead-ins, typically ~3 per subsection at the voice reference's
granularity — match its block count, e.g. *Agent representation / Simulation / Emergent
metrics*, not one block per pipeline micro-step). Keep these topic sentences high-level:
**defer** tool glosses (what CellViT is), hyperparameter values, metric definitions, and
result-figure references to the expansion. Reasons this pass pays off:
- Structure, block granularity, and ordering are cheap to review and re-cut as a set of
  sentences, before any prose is sunk into them.
- It surfaces scope decisions early (e.g. whether a step is its own block or folds into a
  neighbour; whether a forward reference to a later-section result is being made; whether
  a claim belongs in Methods vs Results) while they are still one-line edits.
- Methods cites **schematic** figures only (the pipeline/architecture panels), never
  result figures; the topic-sentence pass is where that line is easiest to hold.

Get the topic sentences into the `.tex` and rebuild to confirm they compile (no undefined
cites) before expanding — the same "verify the skeleton builds" discipline as Step 7's
LaTeX scaffold.

If the manuscript is written in LaTeX, scaffold a **single-root** project that mirrors
the canonical core's sections. The full recipe — directory tree, preamble reuse, figure
and caption rules, table sizing, repo setup — lives in `references/latex_scaffold.md`;
**read that file before creating any `.tex`**. Two gates from it are non-negotiable even
at the stub stage:

- **The skeleton must compile.** Run the real build (`latexmk -pdf main.tex`) and
  confirm a PDF is produced; a scaffold that does not build is not a deliverable.
- **Compiling is necessary but not sufficient — look at the rendered floats.** Render
  the pages carrying each figure/table to images (`pdftoppm -png -f N -l N main.pdf`)
  and view them; an overflowing table, stretched interword spacing, or a caption
  colliding with a float raises no build error.

## Principles

- **Figures first.** The outline is derived from what the figures prove, in figure order.
- **Subheadings — and caption titles — are sentences.** Each states a deliverable a reader
  can verify; the bold lead of every figure/table caption is a full declarative sentence,
  not a noun-phrase label.
- **Scaffold bullets are purposes, not prose.** They say what a sentence must accomplish.
- **Sentences carry canonical rhetorical labels, and the set depends on the section.**
  Introduction/Discussion use the argumentative set (`% statement`, `% context for
  statement`, `% necessary details`, `% example`, `% example details`, `% echo statement`,
  `% solution and contributions`); Results uses the evidence set (`% why`, `% claim`,
  `% measured`, `% outcome`, `% so-what`). Both are defined in Step 3, and the label rides
  into the `.tex` as a comment. Carrying the argumentative set into Results is the most
  common drift: it yields paragraphs that motivate and restate instead of reporting.
- **Voice is borrowed, not invented.** Extract tone and cues from a reference paper; reuse
  the reference's own label vocabulary only when it annotates one, otherwise keep the
  canonical labels above. Never invent an ad-hoc taxonomy.
- **Scaffold-first, prose-later.** Confirm structure before writing any paragraph.
- **Topic sentences before paragraphs.** Within prose expansion, write and confirm each
  section's topic sentences as a set — for Methods, the bold run-in block leads at the
  voice reference's granularity — before expanding any one into a full paragraph. Glosses,
  values, and citations are deferred to the expansion.
- **Abstract last.** Draft order is Methods → Results → Introduction → Discussion →
  Abstract; each section is written only after the ones it depends on are settled.
- **Canonical core is the single source of truth.** Build content once; render per venue.
  Edit claims only in the core, then re-render. Rendering never invents content.
- **Every citation is validated, never recalled.** Each dataset/model/tool/method gets a
  citation confirmed against a primary source (DOI/arXiv/PubMed); unverifiable ones go on
  an explicit to-confirm list rather than into the text. The same rule applies *inward* when
  the work has a backing codebase: any claim about the manuscript's own system — the named
  model, variant, config, or checkpoint that produced a result — is checked against the code,
  and a mismatch (a misleadingly generic filename, a stale internal label) is surfaced and
  reconciled with the user, not assumed away.
- **Stay generic.** All inputs are parameters; never hardcode a project's files.

## References

- `references/nature_summary_template.md` — the Nature summary-paragraph sentence-purpose
  template, used as the fallback Introduction/Abstract scaffold when the voice reference
  has no annotated structure.
- `references/venue_profiles.md` — the venue-profile schema and presets (Nature / Nat
  Methods, PLOS Comp Biol / Frontiers, Bioinformatics / NAR, generic IMRAD), used in
  Step 5b to render the canonical core per journal.
- `references/latex_scaffold.md` — the full LaTeX-scaffold recipe for Step 7 (directory
  tree, preamble reuse, figure/caption/table rules, manuscript repo setup, compile +
  rendered-float verification gates). Required reading before creating any `.tex`.
