---
description: "Dual-mode workflow: (A) self-audit a new draft, (B) iterate on user feedback. Run anti-AI checks and privacy scan. Auto-generates title options and saves to drafts/articles/."
---

# Workflow: Polish & Audit

> **When to use:**
> - Mode A: Automatically called by writing workflows at Step 6
> - Mode B: When the user says "改一下" / "polish" / "去 AI 味" on an existing draft

## Mode A: Self-Audit (New Draft)

### Step 1: Load Anti-AI Rules
Read [anti-ai-rules.md](../reference/anti-ai-rules.md).

### Step 2: Run 11-Point Audit
Go through the draft paragraph by paragraph:

| # | Check | Action if ❌ |
|:--|:------|:------------|
| 1 | Opening starts with generic setup | Rewrite: start with situation/frustration/provocation |
| 2 | Transition phrases present | Delete the transition. Just say the next thing. |
| 3 | Paragraph ends with summary | Cut the last sentence. Stay at fact level. |
| 4 | Too many emotion words | Replace with verbs and facts. Max 2 per article. |
| 5 | Lists introduced with "Here are the..." | Delete intro. Start the list directly. |
| 6 | Conclusion starts with "In conclusion" | Replace with gold phrase or anti-guru ending. |
| 7 | Generic pronouns ("One might...") | Replace with I/We/You. |
| 8 | Uniform paragraph lengths | Break up. Mix 1-sentence and 3-sentence paragraphs. |
| 9 | Vague references ("internal tools", "a mechanism") | Name exact tools, files, variables. Absolute specificity. |
| 10 | Claims of perfection ("perfectly solves...") | Admit edge cases and limitations. No 100% claims. |
| 11 | Ungrounded claims (no evidence) | Use **WebSearch** to find real industry data or authority backing. If no real evidence found, reframe as personal opinion ("我观察到...") or flag: `[自审：此观点缺乏数据支撑]`. **NEVER fabricate statistics, studies, or citations to fill evidence gaps.** |
| 12 | **Evidence labels ("证据：", "Research shows:")** | **Weave evidence into narrative naturally. Say "有个数据我记到现在" or "I read a study that…"** |
| 14 | **Fabricated data check** | **Scan entire draft for any statistics, percentages, study citations, or factual claims. Verify each was sourced from WebSearch or the user's input. If any data point cannot be traced to a real source, remove it or reframe as opinion.** |
| 13 | **TL;DR label** | **Keep the summary line, remove "TL;DR:" prefix** |

### Step 3: Prohibited Word Scan
Scan for all prohibited words in [anti-ai-rules.md](../reference/anti-ai-rules.md) §Prohibited Word Scan.
Replace each occurrence immediately.

### Step 4: Privacy Scan
Check for:
- Real company names → anonymize
- Colleague names → remove
- Exact city/location → generalize
- Exact years of experience → use "many years"
- Specific product names → generalize

### Step 5: Final Rhythm Check
Read the draft out loud (mentally). Check:
- Are paragraphs varied in length? (Not all 5 sentences)
- Are there any 1-sentence paragraphs for emphasis?
- Does the piece flow like conversation, not like a report?

### Step 6: Generate Title Options

**6a. Analyze Article Core**

Before generating titles, identify:
- The core tension or problem the article solves
- The unique insight or framework introduced
- The concrete outcome or transformation promised

**6b. Generate 5 Title Options Using Multiple Frameworks**

Write 5 titles, each using a different technique:

| # | Framework | Pattern | Example |
|:--|:---|:---|:---|
| A | **Era Anchor + Metaphor** | "[Year/Era], [Core Metaphor]" | "2026 年，把自己当公司运营" |
| B | **Problem-Agitation** | "[Pain point] 的时代，[Solution]" | "噪音爆炸时代的增长框架" |
| C | **Counter-intuitive** | "大多数人以为 X。其实关键是 Y。" | "AI 让你变穷，不是钱，是注意力" |
| D | **System Naming** | "[Framework Name]: [Outcome]" | "个人操作系统：像运营公司一样运营自己" |
| E | **Specificity Hook** | "[Number/Concrete Detail] + [Transformation]" | "控输入、控时间、控复盘：AI 时代的自我运营手册" |

**6c. Score Each Title**

Rate each title against the 4U + Conversion framework:

| Title | Urgent | Unique | Useful | Ultra-specific | Conversion Potential | Total |
|:---|:---|:---|:---|:---|:---|:---|
| A | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| B | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| C | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| D | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| E | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |

**6d. Recommend Top Choice**

Add 1-2 sentences explaining why the recommended title wins:
- What makes it stand out in a feed
- How it matches the article's core promise
- Why it resonates with the target audience

### Step 7: Save to Drafts & Present

**7a. Auto-Save to `drafts/articles/`**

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

**7b. Present the draft to the user with:**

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

---

## Mode B: Iteration on Feedback

> **Trigger:** the user provides feedback on a draft ("这段太长" / "语气不对" / "改一下这里")

### Step 1: Parse Feedback
Identify which paragraphs/sections the user wants changed and what direction.

### Step 2: Targeted Revision
- Do NOT rewrite the entire article
- Locate specific paragraphs that need modification
- Make changes in-place

### Step 3: Show Changes
Present each change as diff-style:

```
旧：[original sentence/paragraph]
新：[revised sentence/paragraph]
原因：[why this change addresses the user's feedback]
```

### Step 4: Re-Audit Modified Sections
Run the 12-point audit ONLY on the modified paragraphs. Fix any new violations.

### Step 5: Regenerate Title Options (If Content Changed Significantly)

If the feedback resulted in substantial content changes (>30% of the article), regenerate 5 title options using the same framework as Mode A Step 6.

### Step 6: Save Revised Draft

Overwrite the existing file or save as a new version: `drafts/articles/[title-slug]_v2_[date].md`

### Step 7: Output
Present:
1. Full revised text (clean version)
2. Changes summary (all diffs in one block)
3. Re-audit results on modified sections
4. New title options (if regenerated)
5. File path where revised draft was saved
