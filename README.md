# sci-paper-skills

Claude Code skills for authoring scientific papers — a small pipeline from figure idea
to manuscript scaffold:

```
paper-figure-brainstorm  →  paper-figure-refine  →  manuscript-outlining
(layout: what & where)      (render & audit)         (outline the paper around
 discovery, HTML mockups,    rendering standards +     finished figures: per-figure
 select, finetune, lock      inspection checklist      deliverables, Results subheads,
                                                       sentence-purpose scaffolds)
```

| Skill | Use it when |
|-------|-------------|
| **paper-figure-brainstorm** | Planning/restructuring a figure — decide panel layout via mockups before any plotting code. |
| **paper-figure-refine** | Rendering/reviewing figure code to publication standards (fonts, spines, multi-panel layout, exports) + final inspection checklist. |
| **manuscript-outlining** | Outlining a paper from finished figures in the voice of a reference paper, before writing prose. |
| **manuscript-writing-style** | Drafting, trimming or reviewing manuscript prose and captions against the author's house style (section recipes + sentence checklist). |

The skills are generic — all project specifics (paths, figures, voice references, target
venue) are parameters you provide each time.

## Maintaining these skills

Agent sessions (any model) that edit files in this repo must follow
[MAINTENANCE.md](MAINTENANCE.md): back up before editing, keep diffs surgical, never
weaken a rule without the user, and log incidents in [LESSONS.md](LESSONS.md) instead of
editing a SKILL.md from a single incident. Frontmatter `description` fields state
*when to use* only — never a workflow summary (agents follow the summary and skip the
skill body).

## Install (Claude Code plugin)

```
/plugin marketplace add pohaoc2/sci-paper-skills
/plugin install sci-paper-skills
```

(For a private repo, the collaborator needs read access; Claude Code uses their `gh`/git
auth to clone it.) Update later with `/plugin marketplace update sci-paper-skills`.

## Install (manual, no plugin)

Copy the skill folders into your skills directory:

```
cp -r skills/* ~/.claude/skills/
```

## License

MIT — see [LICENSE](LICENSE).
