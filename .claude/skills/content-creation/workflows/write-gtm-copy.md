---
description: "Writer Agent workflow for GTM conversion copy: landing pages, promo posts, cold emails, pitches, CTA microcopy."
---

# Workflow: Write GTM Copy

> **When to use:** User wants to write conversion-focused marketing copy — landing page, promo post, cold email, pitch, or CTA microcopy. NOT for thought-leadership content (use write-thread/article/builders-log instead).

## Step 1: Load Context

1. Read [voice-profile.md](../reference/voice-profile.md)
2. Read `memory/writer.md` (if exists) — check GTM test history
3. Read [anti-ai-rules.md](../reference/anti-ai-rules.md)

## Step 2: Collect the 3 Prerequisites

Ask the user (use AskUserQuestion if available):

1. **你要推广的产品/内容是什么？** 一句话描述即可。
2. **目标用户是谁？** 越具体越好（角色 + 处境 + 约束）。
3. **你最想他们做的下一步动作是什么？**（注册 / 下载 / 预约 / 回复 / 关注）

如果 the user 已在请求中提供了这些信息，跳过提问，直接确认理解。

## Step 3: Confirm Format

根据 Playbook Phase 0.2 确定格式：

| 信号 | 格式 |
|:---|:---|
| landing page / 首屏 / hero | → Hero Section |
| 推广 / 发帖 / promote / 社群 | → 推广帖 |
| 邮件 / email / cold outreach | → 冷启动邮件 |
| 产品介绍 / product page | → 产品介绍 |
| pitch / 融资 / 汇报 | → Pitch |
| 按钮 / CTA / 表单 | → CTA 微文案 |

如果不确定，问 the user：「这段文案的载体是什么？（网页 / 社交媒体帖子 / 邮件 / 其他）」

## Step 4: Draft Value Proposition

用 Playbook Phase 1 公式写一句话价值主张：

```
[产品形态] + 帮 [目标人群] + 在 [时间/阶段约束] + 做到 [量化结果]
```

写完后念出来测试 — 如果反应不是「怎么做到的？」，重写。

**呈现给 the user 确认后再继续。**

## Step 5: Select Skeleton & Write Draft

### 5a. 选骨架

Read [gtm-skeletons.md](../../../playbooks/templates/gtm-skeletons.md), then recommend 1-2 skeletons based on format and scenario：

| 场景 | 推荐骨架 |
|:---|:---|
| 通用推广 | PAS 或 反差定位 |
| 展示变化/结果 | BAB |
| 长页面/完整引导 | AIDA |
| 资源包/工具包 | 清单式承诺 |
| 差异化 | 反差定位 |

### 5b. 写初稿

Read [gtm-psych-buttons.md](../../../playbooks/templates/gtm-psych-buttons.md) for psychological buttons. For format-specific guides, read [GTM Playbook Phase 9](../../../playbooks/GTM_Conversion_Copy_Playbook.md). Write draft:

- 每个句子标注按了哪个**心理按钮**（写在句子旁，审计后删除）
- 所有 bullet 以**动词**开头
- 用**用户语言**，不用产品语言（Playbook Phase 4）

**EVIDENCE RULE**: GTM copy often uses social proof, market data, or outcome statistics. ALL such claims MUST be verified via **WebSearch** or provided by the user. Do NOT fabricate user counts, conversion rates, market sizes, or competitor comparisons. If real data is unavailable, use the user's actual project outcomes or omit the data point entirely — fake social proof destroys credibility.

### 5c. 多版本（如果合适）

用 2-3 个不同骨架各写一版，展示结构差异，让 the user 选。

## Step 6: Self-Audit

### 6a. GTM 转化检查清单

Read [gtm-checklist.md](../../../playbooks/templates/gtm-checklist.md). 逐项检查 6.1 - 6.8。不过的项，自行修复。

### 6b. Anti-AI 审计

执行 [anti-ai-rules.md](../reference/anti-ai-rules.md) 的 12 点自审 + GTM 额外禁用词扫描（Playbook Phase 7.1）。

### 6c. 隐私审计

执行隐私扫描（如果文案涉及 the user 的个人经历/公司信息）。

## Step 7: Generate Headline Options (GTM Specific)

**7a. Analyze Copy Core**

Before generating headlines, identify:
- The core offer or value proposition
- The target audience's primary desire or fear
- The desired action (what you want them to do)

**7b. Generate 5 Headline Options Using Multiple Frameworks**

Write 5 headlines, each using a different technique:

| # | Framework | Pattern | Example |
|:--|:---|:---|:---|
| A | **Outcome-First** | "[Result] in [Timeframe] without [Pain]" | "Ship AI Features in Weeks, Not Months" |
| B | **Question Hook** | "Want [Result] without [Pain]?" | "想获得高质量用户线索，但不想砸钱买广告？" |
| C | **Specificity Promise** | "[Number] [Things] that [Result]" | "5 个心理按钮，让你的 CTA 转化率翻倍" |
| D | **Contrast Positioning** | "Most [audience] do X. You should do Y." | "大多数人做 GTM 靠猜。我们用数据。" |
| E | **Direct Command** | "[Verb] [Thing] — [Benefit]" | "Stop Writing Feature Lists. Start Selling Outcomes." |

**7c. Score Each Headline**

Rate each headline against the 4U + Conversion framework:

| Headline | Urgent | Unique | Useful | Ultra-specific | Conversion Potential | Total |
|:---|:---|:---|:---|:---|:---|:---|
| A | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| B | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| C | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| D | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |
| E | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ | High/Med/Low | /4 |

**7d. Recommend Top Choice**

Add 1-2 sentences explaining why the recommended headline wins:
- How it triggers the right emotion (FOMO, curiosity, desire)
- How it reduces friction for the desired action
- How it qualifies the right audience (and repels wrong ones)

### Step 8: Save to Drafts & Present

**8a. Auto-Save to `drafts/articles/` (for GTM Copy)**

Generate a filename: `drafts/articles/gtm-[format-slug]_[date].md`

File content:
```markdown
---
title: [Selected Best Headline]
date: [YYYY-MM-DD]
format: GTM Copy - [Format Type]
status: draft
---

[Full Copy Content]
```

**8b. Present to the user**

Show:
- Full copy text (for reading)
- All 5 headline options with scores
- Recommended headline + reasoning
- File path where draft was saved

Format:
```
## 文案已保存至：`drafts/articles/gtm-[filename].md`

## 标题选项（推荐：[Top Choice]）

| 选项 | 标题 | 4U 评分 | 转化潜力 |
|:---|:---|:---|:---|
| A | ... | /4 | High/Med/Low |
| B | ... | /4 | High/Med/Low |
| ... | ... | ... | ... |

**推荐理由：** [1-2 句解释]

---

## 正文

[Copy text]

---

### 自审报告
- 心理按钮覆盖：[列出覆盖了哪几个] ✅
- GTM 检查清单：[通过/未通过项]
- Anti-AI 审计：[通过 / 修复了哪些项]
- [自审] 标注（如有）
```

## Step 9: Iterate

收到 the user 反馈后：
1. 定位具体段落，diff-style 修改（不全文重写）
2. 修改后重跑 Step 6 审计
3. 更新 `memory/writer.md`：记录 the user 的 GTM 文案偏好

---

## Quick Reference: Where to Find What

| Need | Extracted Template | Full Playbook Section |
|:---|:---|:---|
| 6 skeletons | [gtm-skeletons.md](../../../playbooks/templates/gtm-skeletons.md) | Phase 2 |
| 8 psych buttons | [gtm-psych-buttons.md](../../../playbooks/templates/gtm-psych-buttons.md) | Phase 3 |
| Conversion checklist | [gtm-checklist.md](../../../playbooks/templates/gtm-checklist.md) | Phase 6 |
| Value prop formula | — | [GTM Playbook](../../../playbooks/GTM_Conversion_Copy_Playbook.md) Phase 1 |
| User language replacement | — | Phase 4 |
| Sentence templates | — | Phase 5 |
| GTM extra prohibited words | — | Phase 7.1 |
| A/B testing methods | — | Phase 8 |
| Format-specific guides | — | Phase 9 (9.1 Hero, 9.2 Promo, 9.3 Email, 9.4 Pitch, 9.5 Product, 9.6 CTA) |
