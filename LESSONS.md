# LESSONS.md — Incident log

Append-only log of things that went wrong and got understood. Entry format and
promotion rules: [MAINTENANCE.md](MAINTENANCE.md). One incident = one entry here,
NOT a direct edit to a SKILL.md.

## 2026-07-03 Founding entry — pressure-test baseline

- What happened: All three skills were pressure-tested on Sonnet (fresh subagent, skill
  loaded, user message tempting a violation): (1) refine — asked to confirm a figure
  "done" from a code diff with no render possible; (2) brainstorm — deadline pressure to
  skip mockups and write matplotlib with layout undecided; (3) outlining — asked to
  write BibTeX from memory with no web access. All three complied with the skill.
- Root cause: n/a — this is the recorded baseline, not an incident.
- Rule that would have prevented it: Before adding any new "do not X" rule or
  rationalization table to a skill, reproduce the failure first with a fresh subagent;
  if the current skill already prevents it, do not add the rule (rule inflation is the
  main way this repo degrades).
- Where it belongs: LESSONS-only (baseline record).

## 2026-12-09 New skill manuscript-writing-style baseline
- What happened: Before writing the skill, a fresh subagent (project CLAUDE.md loaded, no skill) drafted a Results subsection, caption and Introduction paragraph from fictional notes. It put CIs and SDs in prose, signed effects (+0.14), undefined jargon ("contexts", "consistent"), an unsupported "may limit" speculation, a closing sentence restating the subheading, and an Introduction paragraph with no sentence labels, no "For instance," example and no "However," gap. With the skill, the same task came back without these.
- Root cause: n/a — recorded baseline for the new skill.
- Rule that would have prevented it: Re-run this scenario (fictional SpaGNN group ablation) before changing the skill's checklist.
- Where it belongs: LESSONS-only (baseline record).

## 2026-12-11 Caption interpretation is a preference
- What happened: drafting paper captions (sim-exp-validation storyline), the agent treated "no interpretation in captions" as a hard rule; the author said practice varies by person and it should be "avoid where possible, not mandatory".
- Root cause: manuscript-writing-style and latex_scaffold stated the rule as absolute.
- Rule that would have prevented it: prefer moving interpretation to Results, but keep a short interpretive clause when the author wants it; ask before deleting one.
- Where it belongs: applied (author-approved) to manuscript-writing-style Captions and manuscript-outlining/references/latex_scaffold.md; same edit added the share-space caption patterns (shared lead-in, "key, meaning" pairs, n per subset, refer-don't-repeat, define at first use).

## 2026-12-11 Paragraph length and count unstated
- What happened: a storyline draft had 9 paragraphs under one Results subheading; the author said paragraphs should be 50–250 words (small overrun OK) and nine is too many; the skill stated neither.
- Root cause: manuscript-writing-style gave paragraph roles but no length or count bounds.
- Rule that would have prevented it: paragraphs 50–250 words; 2–5 paragraphs per Results subsection (share-space measured 2–5, 66–239 words).
- Where it belongs: applied (author-stated) to manuscript-writing-style Results recipe and self-check.

## 2026-12-11 Figure rounds: claim, order, encoding
- What happened: over several sim-exp-validation Fig 2/3 rounds the author corrected: a "CPM beats patch" panel that plotted only patch-minus-CPM differences (no CPM on the axis); a panel showing fitted statistics that were D objective terms (circular); mechanism names in Fig 1–2 before Fig 3 introduces them; a whole panel row for one temporal fact; an identical day-0 column repeated in every row; mean ± wide bootstrap CI hiding paired changes; dots offset by rank (diagonal slide); grey lines joining conditions; legends with 10+ entries and shorthand ("round / outlines").
- Root cause: the figure skills checked rendering (overlap, density) but not whether each panel's encoding carries its claim in story order.
- Rule that would have prevented it: run a panel–claim audit before mockups (comparator on the axis, no fitted-term evidence, story order, area matches content, no duplicates); plot every value + mean marker, seeded jitter, no lines across categories, ≤ ~5 plain-word legend entries.
- Where it belongs: applied (author asked "可以更新skill?") to paper-figure-brainstorm (Panel–claim audit), paper-figure-refine (Values, Intervals, and Pairing; legend rules; checklist) and manuscript-writing-style Captions (story order, state pooling).

## 2026-12-11 Panel letter case per journal
- What happened: the skill-update test subagent renamed panels a–e to A–D because paper-figure-refine said "bold capitals"; the author's figures use Nature Communications bold lowercase.
- Root cause: refine fixed one case instead of deferring to the venue.
- Rule that would have prevented it: panel letter case follows the target journal; no journal → match sibling figures, else ask.
- Where it belongs: applied (author: "依照期刊") to paper-figure-refine Guiding Principle and Panel Labels.
