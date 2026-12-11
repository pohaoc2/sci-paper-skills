# LaTeX manuscript scaffold — full recipe (Step 7)

Read this whole file before creating any `.tex`. It is the how-to for the LaTeX branch
of Step 7 in SKILL.md; the outline `.md` remains the single source of truth for content.

## Project layout (single root)

Scaffold a **single-root** project that mirrors the canonical core's sections, so prose
is filled in place and the file layout matches the outline:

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

## Preamble

**Copy the voice reference's actual preamble — do not hand-roll a bare `article`.** A generic
`\documentclass{article}` with the default `abstract` environment looks visibly wrong (narrow
small-font abstract, Computer-Modern type) and is the first thing a user notices. Instead lift
the preamble from the voice-reference `.tex` project (fonts, bibliography engine and style,
geometry, author-block macros) and adapt it. Mirror its section *commands* too: e.g. a
full-width `\section{Abstract}` rather than the narrow `abstract` environment, and **numbered**
`\section`/`\subsection` if the reference numbers them (a starred `\section*`/`\subsection*`
prints no number — a common cause of "why are my Methods subsections unnumbered?").

## Figures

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

## Tables

Size tables to the text block: a table must neither overflow `\linewidth` nor be stretched to a
full width it does not need (a narrow table forced full-width looks as wrong as one that runs off
the page). When a table *should* span the text width, use `tabularx` + `booktabs` with
**ragged-right** `X` columns — the default justified `X` stretches interword spacing into ugly
gaps — and weight the columns (`\hsize`) so cells stay on one line; otherwise let a natural
`tabular` size to its content.

## Captions describe; the main text interprets (preference)

A caption objectively states what the figure shows — the bold title line, what each
panel/axis/bar/column is, units, *n*, error-bar meaning, and a one-line gloss of each metric or
symbol so the panel is readable standalone. It avoids drawing the conclusion where possible:
comparative claims, effect sizes, trends ("X increases ~5-fold", "A > B"), and "indicating
that…" interpretation preferably go in Results (or Discussion for portability/limitation reads).
This is a preference, not a ban: author practice varies, so when transcribing a registry caption
that bundles an interpretive sentence, propose moving it to the body section and keep it if the
author prefers (see manuscript-writing-style, Captions). Mirror the
voice reference's column/panel phrasing — e.g. parenthetical position labels ("the ground truth
(top) and predicted (middle) labels") and plain left-to-right column lists.

## Conventions

One root `main.tex` (not separate main/supplement roots) — append the SI in the same document
after the bibliography, resetting figure/table counters to an `S`-prefix. Use a
leading-underscore prefix on every `\input`-ed body file so the section parts sort together and
read as fragments, not standalone documents. Seed each file with its scaffold bullets as
`% comments` and stub prose as `% TODO`, then fill in the Step-5a drafting order. Keep
`main.tex`'s section `\input` order aligned with the chosen venue profile's `section_order`
(Step 5b). The outline `.md` stays the single source of truth for content.

## Repository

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

## Verification gate 1 — the skeleton compiles

**Verify the skeleton compiles before calling it done.** A scaffold that does not build is not
a deliverable. Run the real build (`latexmk -pdf main.tex`; a `biber`/`biblatex` project needs
`biber` + the font packages the preamble pulls in — on Ubuntu/WSL, `texlive-latex-extra`,
`texlive-bibtex-extra`, `texlive-fonts-extra`, `biber`) and confirm a PDF is produced. Two
benign warnings are expected at the stub stage and are *not* failures: `'h' float specifier
changed to 'ht'`, and `biber: ...bcf does not contain any citations!` (no `\cite` yet). Keep
build artifacts (`*.aux *.bcf *.run.xml *.bbl *.fdb_latexmk` …) and the compiled PDF out of
git. If LaTeX is not installed and cannot be (e.g. `sudo` needs a password), hand the user the
exact install + build commands rather than silently skipping verification.

## Verification gate 2 — look at the rendered floats

**Compiling is necessary but not sufficient — look at the rendered floats.** A build can succeed
while a figure or table looks wrong. After it compiles, render the page(s) carrying each figure
and table to an image (e.g. `pdftoppm -png -f N -l N main.pdf`) and actually view them. This is
the only way to catch a table that overflows or under-fills the text block, justified columns with
stretched word spacing, cells wrapping awkwardly, a caption colliding with the float, or a missing
panel — none of which raise a build error.
