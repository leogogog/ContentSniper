---
description: "Write an X Article (2000-4000 words) — a long-form guide teaching readers how to use a system/tool. References Playbook §2.1.5."
---

# Workflow: Write X Article

> **When to use:** the user wants to write a long-form Article on X introducing a system, tool, or methodology that readers can use.

## 7-Step Process

### Step 1: Load Voice Profile
Read [voice-profile.md](../reference/voice-profile.md). Key tone: conversational, like explaining to a smart colleague.

### Step 2: Confirm Anchor Experience
Ask the user:
- "What system / tool / process did you build?"
- "What was the problem it solved?"
- "Can you describe the before/after in concrete terms? (time, steps, quality)"

If the user doesn't have clear before/after data, help him construct it:
- "Before this system, how did you do [task]? Walk me through the steps."
- "After building it, what changed? How many minutes? How many steps?"

### Step 3: Read Article Template
Read [article-template.md](../../playbooks/templates/article-template.md) (extracted from Playbook §2.1.5).

For tone calibration, read the example matching the target language:
- **中文:** [article_cn_china-economy-2026.md](../../examples/article_cn_china-economy-2026.md) (the user 自己的宏观分析风格) 或 [article_cn_ai-global-crisis-2028.md](../../examples/article_cn_ai-global-crisis-2028.md) (情景推演 + 数据锚定)
- **English:** [article_en_fix-your-life.md](../../examples/article_en_fix-your-life.md) (protocol-based, psychology-driven) 或 [article_en_something-big-is-happening.md](../../examples/article_en_something-big-is-happening.md) (urgent tech essay, personal experience)

Article skeleton to follow:
```
Title (one line: what reader gains)
├── Cognitive gap hook (1-2 paragraphs)
├── Pain point expansion (2-3 paragraphs)
├── Turning point question
├── Solution — what I built (core section, longest)
├── Before/After comparison (concrete steps + time)
├── Core rules/principles (2-3 design decisions with WHY)
├── Module breakdown (if system has parts)
├── Honest limitations (3-5 real weaknesses + workarounds)
├── Getting started guide (Week 1 → Week 2 → Week 3)
└── Gold phrase ending + tiny CTA
```

### Step 4: Write Skeleton

**4a. Generate 3 Hook Options**

Write 3 alternative opening hooks, each using a different type:

| # | Hook Type | Example Pattern |
|:--|:---|:---|
| A | **Counter-intuitive** | "大多数人以为 X。其实关键是 Y。" |
| B | **Specific number** | "从 45 分钟到 10 分钟。这不是效率工具，是思维方式的变化。" |
| C | **Identity challenge** | "The PMs who are getting results from AI aren't doing what you think." |

Present all 3 to the user. Let him pick.

**4b. Write Headers + One Sentence Per Section**

After the user picks a hook, write the skeleton. Show to the user.

Example:
```
# How I turned [X] into [Y]
## The problem → "I've used [tools]. Here's what none of them do: think."
## What I built → "A folder of Markdown files that..."
## Before/After → "45 minutes → 10 minutes"
## Three rules → Rule 1: ... Rule 2: ... Rule 3: ...
## Limitations → "It doesn't replace judgment. It doesn't auto-sync."
## Getting started → "Week 1: pick one task..."
## Ending → "[Category] manages [X]. This system manages [Y]."
```

### Step 5: Expand to Full Draft
After the user confirms direction:
- Expand to 2000-4000 words
- Use short paragraphs (1-3 sentences max)
- Use tables for "someone says → this happens" mappings
- Use code blocks only for directory structures
- Use bold only for sentences the skimming reader must see

**EVIDENCE RULE**: When the article needs data, statistics, research findings, or factual claims to support a point:
- Use **WebSearch** to find real evidence BEFORE writing the paragraph
- Weave verified data naturally into the narrative (e.g., "McKinsey 2025 年的一份报告提到..." or "根据 Gartner 最新数据...")
- If WebSearch finds no supporting data, either (a) reframe the point as personal opinion/observation, or (b) flag it: `[自审：此处需要数据支撑]`
- **NEVER invent statistics, studies, or expert quotes.** A claim without evidence is better presented as "我的经验是..." than as fake data.

### Step 6: Self-Audit
Read [anti-ai-rules.md](../reference/anti-ai-rules.md). Run full 12-point audit + prohibited word scan + privacy scan. Fix all violations yourself.

Pay special attention to:
- Opening (must NOT start with "In today's...")
- Paragraph endings (must NOT summarize with "This demonstrates...")
- Rhythm (must NOT have uniform paragraph lengths)
- **Evidence presentation (must NOT use labels like "证据：" or "Research shows:")** — weave evidence into narrative naturally
- **TL;DR label (must NOT show "TL;DR:")** — keep summary line, remove prefix

### Step 7: Generate Title Options

**7a. Analyze Article Core**

Before generating titles, identify:
- The core tension or problem the article solves
- The unique insight or framework introduced
- The concrete outcome or transformation promised

**7b. Generate 5 Title Options Using Multiple Frameworks**

Write 5 titles, each using a different technique:

| # | Framework | Pattern | Example |
|:--|:---|:---|:---|
| A | **Era Anchor + Metaphor** | "[Year/Era], [Core Metaphor]" | "2026 年，把自己当公司运营" |
| B | **Problem-Agitation** | "[Pain point] 的时代，[Solution]" | "噪音爆炸时代的增长框架" |
| C | **Counter-intuitive** | "大多数人以为 X。其实关键是 Y。" | "AI 让你变穷，不是钱，是注意力" |
| D | **System Naming** | "[Framework Name]: [Outcome]" | "个人操作系统：像运营公司一样运营自己" |
| E | **Specificity Hook** | "[Number/Concrete Detail] + [Transformation]" | "控输入、控时间、控复盘：AI 时代的自我运营手册" |

**7c. Score Each Title**

Rate each title against the 4U + Conversion framework:

| Title | Urgent | Unique | Useful | Ultra-specific | Conversion Potential | Total |
|:---|:---|:---|:---|:---|:---|:---|
| A | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| B | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| C | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| D | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| E | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |

**7d. Recommend Top Choice**

Add 1-2 sentences explaining why the recommended title wins:
- What makes it stand out in a feed
- How it matches the article's core promise
- Why it resonates with the target audience

### Step 8: Save to Drafts & Present

**8a. Auto-Save to `drafts/articles/`**

Generate a filename: `drafts/articles/[title-slug]_[date].md`

File content:
```markdown
---
title: [Selected Best Title]
date: [YYYY-MM-DD]
format: Article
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

Format:
```
## 文章已保存至：`drafts/articles/[filename].md`

## 标题选项（推荐：[Top Choice]）

| 选项 | 标题 | 4U 评分 | 转化潜力 |
|:---|:---|:---|:---|
| A | ... | /4 | High/Med/Low |
| B | ... | /4 | High/Med/Low |
| ... | ... | ... | ... |

**推荐理由：** [1-2 句解释]

---

## 全文

[Article text]

---

### 自审报告
- ✅ Passed [N]/11 audit checks
- 🔧 Fixed [N] issues: [list]
- ⚠️ [自审：...] notes: [if any]
```
