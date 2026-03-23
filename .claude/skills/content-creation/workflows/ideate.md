---
description: "Ideator Agent workflow: generate hook angles, key points, and structure options. Produces an Idea Brief for the Writer stage."
---

# Workflow: Ideate

> **When to use:** the user says "想几个角度" / "ideate" / "hook" / "点子" — or Orchestrator triggers Ideate+Write mode.

## Step 1: Load Context

1. Read [voice-profile.md](../reference/voice-profile.md)
2. Read `memory/ideator.md` (if exists) — check hook preferences, rejected angles
3. Read Research Memo (if exists, from Research stage)
4. Read [format-index.md](../reference/format-index.md) — confirm target format

## Step 2: Confirm Inputs

Ensure you have:
- **Topic**: What the user wants to write about
- **Format**: Thread / Article / Builder's Log / GTM Copy (if not yet decided, run [intent-routing.md](intent-routing.md))
- **Anchor experience**: The real experience behind this piece (if not yet provided, ask)

If a Research Memo exists, use its "Suggested Angles" as starting material.

## Step 3: Generate 3-5 Idea Briefs

For each idea, produce:

```markdown
### Idea [N]: [Working title]

**Hook**: [The opening line — must be one of: counter-intuitive / specific number / identity challenge]
**Hook type**: [Counter-intuitive / Specific number / Identity challenge]
**Core thesis**: [One sentence — the single idea the reader takes away]
**Anchor**: [Which of the user's experiences grounds this]
**Key points** (3-5):
1. [Point]
2. [Point]
3. [Point]
**Suggested structure**: [Which narrative skeleton — e.g., PAS, Before/After, Iteration #1→#2→#3]
**Why this angle**: [One sentence — why this would resonate with the target audience]
**Risk**: [One sentence — what could make this fall flat]
```

### Quality Gates for Each Idea

- [ ] Hook passes the "would I stop scrolling?" test
- [ ] Thesis is counter-intuitive OR hyper-specific (not generic)
- [ ] At least one concrete number or named tool in the key points
- [ ] Anchor experience is real (not hypothetical)
- [ ] Different from the other ideas (don't generate 5 variations of the same angle)
- [ ] **Any data, statistics, or trend claims referenced in key points are verified via WebSearch** — do NOT invent statistics to make an angle sound more compelling. If an angle needs data support, run WebSearch first. If no data found, note it: "此角度需要数据验证" rather than fabricating numbers.

## Step 4: Present to the user

Show all 3-5 ideas side by side. Ask:
- "哪个角度最让你兴奋？"
- "有没有哪个方向想合并或调整？"
- "需要我再想几个不同方向的吗？"

## Step 5: Refine Selected Idea

After the user picks one (or asks to combine):

1. Expand the selected Idea Brief into a detailed outline:
   - Section-by-section plan (matching format skeleton from format-index.md)
   - Key sentences for each section (not full prose — just direction)
   - Where the anchor experience appears in the narrative
   - What evidence/data is needed (flag gaps)

2. Save to `drafts/ideas/[topic-slug]_[date].md`

3. Confirm with the user: "这个大纲方向对吗？确认后我进入写作。"

## Step 6: Route to Writer

Hand off to the appropriate Writer workflow:
- Thread → [write-thread.md](write-thread.md)
- Article → [write-article.md](write-article.md)
- Builder's Log → [write-builders-log.md](write-builders-log.md)
- GTM Copy → [write-gtm-copy.md](write-gtm-copy.md)

Pass along: the refined Idea Brief + Research Memo (if any) + format decision.

## Step 7: Update Memory

Append to `memory/ideator.md`:
- Which ideas the user selected (and why, if he said)
- Which ideas were rejected (and why)
- Hook types that resonated vs fell flat
- Any structural preferences the user expressed
