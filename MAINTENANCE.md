# MAINTENANCE.md — How to update these skills safely

Applies to every file in `skills/` plus `README.md`. Written 2026-07-03. The point of
these rules is that weaker models (Sonnet, Haiku) can maintain the skills without
degrading them.

## Change permissions

| Action | Allowed? |
|---|---|
| Append a lesson to LESSONS.md (format below) | Yes, freely |
| Fix a factually wrong path/command/package name in any skill (verify first by running it) | Yes, freely |
| Add a ✅/❌ example to an existing rubric or checklist | Yes, freely |
| Add a venue preset to `references/venue_profiles.md` | Yes, freely |
| **Weaken or delete a rule** (a "do not", a checklist item, a verification requirement) | **Ask the user first, always** |
| Rewrite/restructure a whole SKILL.md | Ask the user first |
| Change a skill's frontmatter `description` | Follow the description rules below; test triggering before and after |

Rationale for the hard line: a session that just hit friction from a rule is the most
biased possible editor of that rule. Friction is often the rule working (e.g. "render
and inspect before done" feels slow precisely when you most want to skip it).

## Before any edit

1. Copy the current file to `backups/{YYYY-MM-DD}/{skill-name}.SKILL.md.bak`
   (skip if today's backup already exists).
2. Make the edit surgical — smallest diff that fixes the problem.
3. Read back the edited section; confirm no rule got accidentally truncated.
4. If the edit adds behavior-shaping guidance (a new rule, not a fact fix), test it:
   run one fresh subagent with the edited skill against a message that tempts the
   failure, and confirm the subagent complies. An edit nobody tested is a guess.

## Frontmatter description rules

The `description:` field decides when the skill triggers. Two rules, both learned from
tested failures (see superpowers:writing-skills):

1. **Triggers only, never workflow.** A description that summarizes the skill's process
   ("drives a discovery → mockup → lock loop") causes agents to follow the summary and
   skip the skill body. Describe only *when to use*: situations, symptoms, requests.
2. **Keep keywords.** Words a user would actually say: "panel layout", "Results
   subheadings", "figure looks off", "overlapping labels". Removing keywords breaks
   triggering even when the prose reads better.

## Where lessons go

After any session where a skill misled you, missed a case, or a user corrected the
workflow, append ONE entry to `LESSONS.md`:

```
## {YYYY-MM-DD} {five-word title}
- What happened: {1–2 sentences, concrete}
- Root cause: {1 sentence}
- Rule that would have prevented it: {1 sentence, imperative}
- Where it belongs: {LESSONS-only | proposed for {skill}/SKILL.md section X}
```

Do NOT edit a SKILL.md directly from a single incident. One incident = one lesson
entry. A lesson graduates into a SKILL.md only when it has recurred (2+ entries
pointing the same way) or the user approves the promotion. This is the guard against
rule inflation: a skill bloated with one-off rules is a skill nobody reads.

## Compaction

When LESSONS.md exceeds ~150 lines: merge duplicates, promote recurring ones (with
user approval), delete entries older than 6 months that never recurred. Back up first.

When a SKILL.md exceeds ~250 lines, prefer moving heavy reference material into that
skill's `references/` directory with a one-line pointer, rather than deleting content.
Propose the split to the user before doing it.

## Consistency check (cheap, do when touching any skill)

- Every cross-skill hand-off name still matches a real skill directory
  (`paper-figure-brainstorm` → `paper-figure-refine` → `manuscript-outlining`).
- Every `references/*.md` file mentioned in a SKILL.md exists.
- `.claude-plugin/marketplace.json` still lists every skill directory.
- README's routing table agrees with the skills' own "When to Use" sections.
