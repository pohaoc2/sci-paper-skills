---
name: manuscript-outlining
description: Turn a set of figures (plus their captions) and a voice-reference paper into a manuscript scaffold — per-figure deliverables, Results subheadings as complete sentences, and sentence-by-sentence purpose scaffolds for Abstract/Introduction/Methods/Discussion — before writing any prose. Use when starting to outline a paper around finished figures, when you have a prior paper whose voice should be matched, or when asked for Results subheadings, an intro scaffold, or a figure-driven outline.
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

**Canonical per-sentence rhetorical labels (the skill's default taxonomy).** Every
sentence-purpose scaffold in this skill is annotated with one of these labels, carried into
the manuscript as a `% comment` above the sentence it governs. This is the default set —
use it as-is unless the voice reference annotates its own (see override below):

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
- **Results.** The subheadings come from Step 4; under each, scaffold the sentence
  purposes that walk through that figure's evidence (claim → what was measured → outcome →
  so-what). Numbers and outcomes live here, not in Methods.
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

If the manuscript is written in LaTeX, scaffold a **single-root** project that mirrors the
canonical core's sections, so prose is filled in place and the file layout matches the
outline:

```
manuscript/
  main.tex              root: preamble + \input of each body file, then SI appended
  references.bib        built from the outline's validated reference list (Step 5a)
  figures/              figure assets copied in (see below)
  body/
    _front_matter.tex   title, authors, affiliations, abstract
    _introduction.tex   P1–Pn purpose scaffold carried over as % comments
    _results.tex        canonical Results subheadings as \subsection + each figure
    _discussion.tex     discussion (its own file; order it per the venue profile)
    _methods.tex        Methods subsections in pipeline order
    _back_matter.tex    required statement sections + \printbibliography
    _si.tex             supplementary figures/tables
```

**Copy the voice reference's actual preamble — do not hand-roll a bare `article`.** A generic
`\documentclass{article}` with the default `abstract` environment looks visibly wrong (narrow
small-font abstract, Computer-Modern type) and is the first thing a user notices. Instead lift
the preamble from the voice-reference `.tex` project (fonts, bibliography engine and style,
geometry, author-block macros) and adapt it. Mirror its section *commands* too: e.g. a
full-width `\section{Abstract}` rather than the narrow `abstract` environment, and **numbered**
`\section`/`\subsection` if the reference numbers them (a starred `\section*`/`\subsection*`
prints no number — a common cause of "why are my Methods subsections unnumbered?").

**Figures must live in the repo.** Copy the final rendered figure files into `figures/` (an
Overleaf/standalone build cannot reach the source repo), wire each `\includegraphics` with
`\graphicspath{{figures/}}`, and transcribe the **real caption text** from the figure caption
registry — escaping math/symbols for LaTeX (`±`→`$\pm$`, `→`→`$\rightarrow$`, `µm²`→`$\mu$m$^2$`,
`ΔE`→`$\Delta E$`). The bold caption title (`\textbf{...}` lead) must read as a **complete
declarative sentence** stating the figure's deliverable (same rule as Results subheadings),
not a noun-phrase label; if the registry caption is a fragment, rewrite the title into a
sentence while preserving its meaning. A caption never names an internal asset file (e.g.
`SI_metrics.png`) or points at data living outside the document: every artifact a caption refers
to must be a numbered float (`Fig N` / `Table N`) or a validated citation. An asset referenced
but not actually copied into `figures/` is a dangling reference and a defect — either promote it
to a numbered float or drop the reference. Figures are *copies*; note that they must be re-copied
when regenerated.

Size tables to the text block: a table must neither overflow `\linewidth` nor be stretched to a
full width it does not need (a narrow table forced full-width looks as wrong as one that runs off
the page). When a table *should* span the text width, use `tabularx` + `booktabs` with
**ragged-right** `X` columns — the default justified `X` stretches interword spacing into ugly
gaps — and weight the columns (`\hsize`) so cells stay on one line; otherwise let a natural
`tabular` size to its content.

**Captions describe; the main text interprets.** A caption objectively states what the figure
shows — the bold title line, what each panel/axis/bar/column is, units, *n*, error-bar meaning,
and a one-line gloss of each metric or symbol so the panel is readable standalone. It does **not**
draw the conclusion: comparative claims, effect sizes, trends ("X increases ~5-fold", "A > B"),
and any "indicating that…" interpretation belong in Results (or Discussion for portability/
limitation reads), not the caption. When transcribing a registry caption that bundles an
interpretive sentence, move that sentence into the relevant body section and leave the caption
purely descriptive. Mirror the voice reference's column/panel phrasing — e.g. parenthetical
position labels ("the ground truth (top) and predicted (middle) labels") and plain left-to-right
column lists.

Conventions: one root `main.tex` (not separate main/supplement roots) — append the SI in
the same document after the bibliography, resetting figure/table counters to an `S`-prefix.
Use a leading-underscore prefix on every `\input`-ed body file so the section parts sort
together and read as fragments, not standalone documents. Seed each file with its scaffold
bullets as `% comments` and stub prose as `% TODO`, then fill in the Step-5a drafting
order. Keep `main.tex`'s section `\input` order aligned with the chosen venue profile's
`section_order` (Step 5b). The outline `.md` stays the single source of truth for content.

**Give the manuscript its own repository, separate from any source-code repo.** Mixing prose
with code couples reviewers, history, and ignore rules that do not belong together, and a
standalone repo is what Overleaf's GitHub sync links to. Move only manuscript materials
(the `manuscript/` tree, the outline `.md`, venue analysis, planning archive); leave assets
the code depends on — e.g. a figure caption registry imported by figure-build scripts — in
the source repo, referenced by path. Give the new repo its own `.gitignore` that ignores
LaTeX build artifacts and the compiled PDF but **tracks** reference PDFs under `voice_refs/`.
Confirm the repo name and visibility (default private until preprint/submission) with the
user, then create and push it — e.g. `gh repo create <owner>/<name> --private --source=. --push`
(this needs a token with repo-creation rights; if it fails with "Resource not accessible by
personal access token", have the user create the empty repo in the browser and push to it).
The journal's code/data-sharing requirement is satisfied later by the *source* repo, not this
manuscript repo.

**Verify the skeleton compiles before calling it done.** A scaffold that does not build is not
a deliverable. Run the real build (`latexmk -pdf main.tex`; a `biber`/`biblatex` project needs
`biber` + the font packages the preamble pulls in — on Ubuntu/WSL, `texlive-latex-extra`,
`texlive-bibtex-extra`, `texlive-fonts-extra`, `biber`) and confirm a PDF is produced. Two
benign warnings are expected at the stub stage and are *not* failures: `'h' float specifier
changed to 'ht'`, and `biber: ...bcf does not contain any citations!` (no `\cite` yet). Keep
build artifacts (`*.aux *.bcf *.run.xml *.bbl *.fdb_latexmk` …) and the compiled PDF out of
git. If LaTeX is not installed and cannot be (e.g. `sudo` needs a password), hand the user the
exact install + build commands rather than silently skipping verification.

**Compiling is necessary but not sufficient — look at the rendered floats.** A build can succeed
while a figure or table looks wrong. After it compiles, render the page(s) carrying each figure
and table to an image (e.g. `pdftoppm -png -f N -l N main.pdf`) and actually view them. This is
the only way to catch a table that overflows or under-fills the text block, justified columns with
stretched word spacing, cells wrapping awkwardly, a caption colliding with the float, or a missing
panel — none of which raise a build error.

## Principles

- **Figures first.** The outline is derived from what the figures prove, in figure order.
- **Subheadings — and caption titles — are sentences.** Each states a deliverable a reader
  can verify; the bold lead of every figure/table caption is a full declarative sentence,
  not a noun-phrase label.
- **Scaffold bullets are purposes, not prose.** They say what a sentence must accomplish.
- **Sentences carry canonical rhetorical labels.** Every scaffold sentence is tagged with
  the skill's default per-sentence taxonomy (`% statement`, `% context for statement`,
  `% necessary details`, `% example`, `% example details`, `% echo statement`,
  `% solution and contributions`; defined in Step 3) and that label rides into the `.tex`
  as a comment. This is the default, not merely a voice-ref example.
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
