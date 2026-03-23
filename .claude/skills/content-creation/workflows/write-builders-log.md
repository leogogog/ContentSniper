---
description: "Write a Builder's Log (1500-3000 words) — an iteration retrospective sharing lessons with peers. References Playbook §2.1.7."
---

# Workflow: Write Builder's Log

> **When to use:** the user wants to share lessons from building a system, with the iteration journey (failures → successes) as the narrative spine.

## 8-Step Process

### Step 1: Load Voice Profile
Read [voice-profile.md](../reference/voice-profile.md). Key tone: observational, team retrospective. Use "we" for team projects, "I" for solo. Either way, humble — not heroic.

### Step 2: Confirm Iteration Story
Ask the user:
- "What did you build?"
- "What was the first thing you tried, and why didn't it work?"
- "What did you try after that?"
- "What eventually worked, and what made it different?"

The iteration story IS the article. If the user only has the final solution without failures, this might be an Article instead of a Builder's Log. Suggest switching format.

### Step 3: Read Builder's Log Template
Read [builders-log-template.md](../../playbooks/templates/builders-log-template.md) (extracted from Playbook §2.1.7).

For tone calibration, no dedicated Builder's Log examples yet. Use Article examples as general voice reference:
- **中文:** [article_cn_china-economy-2026.md](../../examples/article_cn_china-economy-2026.md)
- **English:** [article_en_something-big-is-happening.md](../../examples/article_en_something-big-is-happening.md)

Builder's Log skeleton:
```
Title: "Lessons from [building/doing X]" or "What we learned [doing X]"
├── Framework analogy (1-2 paragraphs)
│   "To put myself in the mind of [X], I imagine..."
├── Experience declaration (1 sentence)
│   "Here are some lessons we learned from..."
├── Lesson 1 — Iteration narrative (repeat pattern)
│   ├── Problem: what we wanted to solve
│   ├── Attempt #1: simplest approach → why it failed
│   ├── Attempt #2: different angle → why it still failed
│   ├── Attempt #3: final approach → why it worked
│   └── Reflection: what this taught us
├── Lesson 2 — Capability migration narrative
│   "What once helped might now be constraining"
├── Lesson 3 — Progressive discovery
│   V1 → V2 → V3 evolution line
└── Anti-guru ending
    "If you were hoping for rigid rules... this is not that guide."
```

### Step 4: Write Skeleton
Write ONLY the lesson titles + one-sentence summaries. Show to the user.

Example:
```
# Lessons from building [X]
## Opening analogy: "Imagine you're given [everyday scenario]..."
## Lesson 1: [Name] — "We tried A, it failed because B. Then tried C..."
## Lesson 2: [Name] — "As [X] improved, [Y] became a constraint..."
## Lesson 3: [Name] — "V1 did A → V2 did B → V3 did C"
## Ending: "An art, not a science. Experiment. See like [X]."
```

### Step 5: Expand to Full Draft
After the user confirms direction:
- Expand to 1500-3000 words
- Use "We found that..." / "We noticed..." / "It turned out..." language
- Name your discoveries (Capital Letter Names: "Progressive Disclosure", "Context Rot")
- Keep paragraphs 2-4 sentences (slightly denser than Article — readers are peers)
- No marketing language — engineering log tone

**EVIDENCE RULE**: If referencing industry benchmarks, technical comparisons, or performance data to contextualize the iteration story, use **WebSearch** to verify. Do NOT invent benchmark numbers or industry statistics. Builder's Logs primarily draw from the user's own experience data — when external data is needed, search for it.

### Step 6: Self-Audit
Read [anti-ai-rules.md](../reference/anti-ai-rules.md). Run full 12-point audit + prohibited word scan + privacy scan. Fix all violations yourself.

Pay special attention to:
- Tone: must be observational ("We found that..."), NOT prescriptive ("You should...")
- Endings: must be Anti-guru, NOT "5 key takeaways"
- Named concepts: every major discovery should have a name

### Step 7: Generate Title Options

**7a. Analyze Article Core**

Before generating titles, identify:
- The core system or problem space
- The key iteration insight (what you learned from failing)
- The peer audience (who this is written for)

**7b. Generate 5 Title Options Using Multiple Frameworks**

Write 5 titles, each using a different technique:

| # | Framework | Pattern | Example |
|:--|:---|:---|:---|
| A | **Classic Lessons** | "Lessons from [building/doing X]" | "Lessons from Building an AI Agent System" |
| B | **Question-Driven** | "What we learned [doing X]" | "What We Learned Shipping AI Features for 6 Months" |
| C | **Insight-First** | "[Counter-intuitive finding]" | "The Model Didn't Need More Data. It Needed Context." |
| D | **Iteration Hook** | "Attempt #1 failed. Attempt #2 failed. Attempt #3 worked." | "三次失败后，我们找到了让 AI 理解用户的方式" |
| E | **Peer Signal** | "For [audience] who [struggle]" | "给被 RAG 折磨的工程师：一些可能有帮助的教训" |

**7c. Score Each Title**

Rate each title against the 4U + Peer Resonance framework:

| Title | Urgent | Unique | Useful | Ultra-specific | Peer Resonance | Total |
|:---|:---|:---|:---|:---|:---|:---|
| A | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| B | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| C | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| D | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| E | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |

**7d. Recommend Top Choice**

Add 1-2 sentences explaining why the recommended title wins:
- Why peers would click on this
- How it signals honest iteration (not success porn)
- How it matches the article's tone

### Step 8: Save to Drafts & Present

**8a. Auto-Save to `drafts/articles/`**

Generate a filename: `drafts/articles/[title-slug]_[date].md`

File content:
```markdown
---
title: [Selected Best Title]
date: [YYYY-MM-DD]
format: Builder's Log
status: draft
---

[Full Article Content]
```

**8b. Present to the user**

Show:
- Full article text (for reading)
- All 5 title options with scores
- Recommended title + reasoning
- File path where draft was saved
- Named concepts list (for the user to review naming choices)

Format:
```
## 文章已保存至：`drafts/articles/[filename].md`

## 标题选项（推荐：[Top Choice]）

| 选项 | 标题 | 4U 评分 | Peer Resonance |
|:---|:---|:---|:---|
| A | ... | /4 | High/Med/Low |
| B | ... | /4 | High/Med/Low |
| ... | ... | ... | ... |

**推荐理由：** [1-2 句解释]

## 命名概念列表
- [Concept 1]: [description]
- [Concept 2]: [description]

---

## 全文

[Article text]

---

### 自审报告
- ✅ Passed [N]/11 audit checks
- 🔧 Fixed [N] issues: [list]
- ⚠️ [自审：...] notes: [if any]
```
