# Venue Profiles

A **venue profile** captures only *presentation* — how the canonical core (per-figure
deliverables, Results claims, Methods substance, section scaffolds) is rendered for a
specific journal. The profile changes nothing about what the paper claims; it changes
order, heading style, abstract form, and caps. Use it in Step 5b of the skill.

If the target journal is not one of the presets below, infer a profile by reading 1–2
recent papers from that journal and filling the schema.

## Schema

```
venue:            <journal name>
section_order:    ordered list of top-level sections as the venue prints them
results_subheads: long-declarative | short-declarative(~Nw) | none
abstract:         single-paragraph | structured | none
main_figs_max:    integer or n/a   (soft cap; overflow → SI)
length_cap:       words or n/a      (main text; overflow → Methods/SI)
extras:           author-summary | contribution-bullets | graphical-abstract | none
notes:            anything else that bends the render (e.g. Methods are "Online Methods")
```

### Rendering rules (apply mechanically)
- **Reorder** sections to `section_order`.
- **Transform Results subheadings** from the canonical long-form to the profile style:
  `short-declarative(~Nw)` = compress to ~N words, stay a declarative claim (not a noun
  phrase, not participial); `none` = drop subheadings, fold the claim into the paragraph's
  lead sentence.
- **Pick the abstract form**; if `structured`, split the canonical single-paragraph
  abstract scaffold into the venue's labeled fields (Background/Methods/Results/etc.).
- **Apply caps**: if `main_figs_max` or `length_cap` is exceeded, flag which panels/detail
  move to SI or Methods — do not delete content from the core.
- If a render needs a claim absent from the core, **the core is incomplete** — fix the
  core, not the render.

## Presets

### Nature / Nature Methods family
```
venue:            Nature / Nature Methods
section_order:    [Intro, Results, Discussion, Methods]   # Methods = "Online Methods", at end
results_subheads: short-declarative(~6-9w)
abstract:         single-paragraph         # summary paragraph, no labeled fields
main_figs_max:    ~6
length_cap:       tight (push detail to Methods/SI; check current author guidelines)
extras:           none                     # Nature Methods; some titles want a graphical abstract
notes:            Intro is short; heavy methods detail lives in Online Methods + Supplementary.
```

### PLOS Computational Biology / Frontiers
```
venue:            PLOS Comp Biol / Frontiers
section_order:    [Intro, Results, Discussion, Methods]   # Methods after Discussion (PLOS) / varies
results_subheads: long-declarative          # full-sentence subheadings welcome
abstract:         single-paragraph
main_figs_max:    n/a (generous)
length_cap:       n/a (generous)
extras:           author-summary            # PLOS requires a lay "Author Summary"
notes:            Full-sentence declarative SVO subheadings welcome; natural home when the
                  voice reference is itself a PLOS/Frontiers paper.
```

### Bioinformatics / Nucleic Acids Research (methods/tools)
```
venue:            Bioinformatics / NAR
section_order:    [Intro, Methods, Results, Discussion]   # Methods BEFORE Results
results_subheads: short-declarative(~8w)
abstract:         structured | single-paragraph   # check journal (NAR ~ unstructured; some want structured)
main_figs_max:    ~4-6
length_cap:       moderate
extras:           none
notes:            Tool/method papers; Methods precede Results, often numbered sections.
```

### Generic IMRAD (default / no target chosen)
```
venue:            Generic IMRAD
section_order:    [Intro, Methods, Results, Discussion]
results_subheads: long-declarative
abstract:         single-paragraph
main_figs_max:    n/a
length_cap:       n/a
extras:           none
notes:            Safe default; switch to a real preset once a target is chosen.
```
