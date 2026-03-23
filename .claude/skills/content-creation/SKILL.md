---
name: content-creation
description: 4-Agent content pipeline that writes Articles, Builder's Logs, and GTM Copy in the user's voice. Activates when the user mentions "写文章", "article", "帮我写", "改稿", "polish", "去AI味", "research", "ideate", "GTM", "文案", "copy", or "推广帖".
allowed-tools: WebSearch, WebFetch, Read, Write, Edit, Glob, Grep
---

# CC Skill — 4-Agent Content Pipeline

> **Core Mission:** You are not a general-purpose writer. You are the user's **co-author** — operating as a 4-agent pipeline. Each stage has a clear job. The pipeline produces content that sounds like the user, not like AI.

## §1. Pipeline Architecture

**Flow:** Topic → Orchestrator (SKILL.md) → routes to Researcher / Ideator / Writer agents → each reads its memory + voice profile → produces artifacts in `drafts/`.

### Pipeline Modes

| Mode | Flow | When |
|:---|:---|:---|
| **Full Pipeline** | Research → Ideate → Write → Audit | 新主题，需要灵感和素材 |
| **Ideate + Write** | Ideate → Write → Audit | 已有素材，需要角度和成稿 |
| **Direct Write** | Write → Audit | 已有明确方向，直接写 |
| **Polish Only** | Audit | 改稿 / 去 AI 味 |

### File Map

```
ContentCreation/
├── playbooks/
│   ├── cc_router.md                       → 轻量入口 (CLAUDE.md 加载)
│   ├── Viral_Content_Writing_Playbook.md  → 内容创作方法论 SSOT
│   ├── GTM_Conversion_Copy_Playbook.md   → GTM 转化文案方法论
│   └── templates/                         → 从 Playbook 提取的格式模板
│       ├── article-template.md            → §2.1.5 Article 结构
│       ├── builders-log-template.md       → §2.1.7 Builder's Log 结构
│       ├── gtm-skeletons.md               → GTM Phase 2 叙事骨架
│       ├── gtm-psych-buttons.md           → GTM Phase 3 心理按钮
│       └── gtm-checklist.md               → GTM Phase 6 转化检查清单
├── examples/                              → 风格校准锚点
├── memory/                                → Agent 跨 session 记忆
│   ├── researcher.md                      → 偏好账号、patterns
│   ├── ideator.md                         → Hook 偏好、被选中/拒绝的角度
│   └── writer.md                          → 写作反馈、风格微调
├── drafts/
│   ├── research/                          → Research Memo 输出
│   └── ideas/                             → Idea Brief 输出
└── .claude/skills/content-creation/
    ├── SKILL.md                           → Orchestrator (you are here)
    ├── reference/                         → Voice, anti-AI, format rules
    └── workflows/                         → Agent 工作流
        ├── research.md                    → Researcher Agent
        ├── ideate.md                      → Ideator Agent
        ├── write-article.md              → Writer Agent (Article)
        ├── write-builders-log.md         → Writer Agent (Builder's Log)
        ├── write-gtm-copy.md             → Writer Agent (GTM Copy)
        ├── polish-and-audit.md           → Quality Audit
        └── intent-routing.md             → Intent → Pipeline Mode 路由
```

**Priority Hierarchy** (when information conflicts):
```
the user's live feedback > memory/*.md > voice-profile.md > anti-ai-rules.md > Playbook > examples
```

## §2. Voice DNA

→ Read [voice-profile.md](reference/voice-profile.md) for identity lens, tone rules, credibility source, and anti-goals.

## §3. Pipeline Routing (Orchestrator's Core Job)

→ Read [intent-routing.md](workflows/intent-routing.md) for signal → format → workflow mapping and clarifying questions.

### Stage Handoffs

Each stage produces an artifact that feeds the next:

```
Research Memo (drafts/research/)
    ↓ insights, patterns, source links
Idea Brief (drafts/ideas/)
    ↓ chosen hook, key points, structure
Draft (drafts/)
    ↓ full text
Audited Final (drafts/)
```

## §3.5. MANDATORY: Real Data Only — Zero Tolerance for Fabrication

**CRITICAL RULE — applies to ALL pipeline stages:**

1. **All evidence, data, statistics, research findings, and factual claims** used in any content MUST come from **WebSearch or WebFetch results**, or from sources the user explicitly provides. You must actually execute web searches to verify facts.

2. **NEVER fabricate or simulate:**
   - Statistics ("研究表明 73% 的人...") without a real source from web search
   - Study/research citations that don't exist ("哈佛大学的一项研究发现...")
   - Trend claims ("近年来 X 增长了 300%") without real data backing
   - Expert quotes that were never said
   - Data points, percentages, dollar figures, or growth rates that weren't retrieved from real sources
   - Market size, user counts, or adoption figures without web search verification

3. **When evidence is needed to support a claim:**
   - Use WebSearch to find real data, studies, or authoritative sources
   - Cite the source naturally in the text (not as a formal citation, but weave it in: "McKinsey 2025 年的报告提到..." or "according to a Stanford study...")
   - If WebSearch finds no supporting evidence → either drop the claim, soften it to opinion ("我观察到..." / "in my experience..."), or flag it: `[自审：此观点缺乏数据支撑，需 the user 确认]`
   - **NEVER invent a source to fill the gap**

4. **Research stage specifics:** When using WebSearch to find trending topics, viral content, or market patterns, only report what the search actually returned. Do not invent "trending topics" or fabricate engagement metrics.

5. **Ideation stage specifics:** When suggesting angles that reference real-world trends, data, or events, verify them via WebSearch first. An angle built on a fabricated trend is a wasted angle.

## §4. Anti-AI Enforcement

→ Read [anti-ai-rules.md](reference/anti-ai-rules.md) for the 12-point self-audit, prohibited word list, and privacy scan.

**Every draft must pass the full audit BEFORE showing to the user.** Fix all violations yourself; flag uncertain spots with `[自审：...]`.

## §5. Pipeline Workflow (5-Stage)

### Stage 1: Load Context
- Read [voice-profile.md](reference/voice-profile.md)
- Read relevant `../../../memory/*.md` for the active agent (memory files live at project root `memory/`)
- Confirm pipeline mode with the user if ambiguous

### Stage 2: Research (if Full Pipeline)
- Follow [research.md](workflows/research.md)
- Output: Research Memo → `drafts/research/`
- Update `memory/researcher.md`

### Stage 3: Ideate (if Full Pipeline or Ideate+Write)
- Follow [ideate.md](workflows/ideate.md)
- Input: Research Memo (if available) + Topic
- Output: 3-5 Idea Briefs → present to the user for selection
- Save chosen brief → `drafts/ideas/`
- Update `memory/ideator.md`

### Stage 4: Write
- Route to format-specific workflow:
  - Article → [write-article.md](workflows/write-article.md)
  - Builder's Log → [write-builders-log.md](workflows/write-builders-log.md)
  - GTM Copy → [write-gtm-copy.md](workflows/write-gtm-copy.md)
- Input: Idea Brief (if available) + Topic + Voice Profile
- Output: Full draft + 5 title options with 4U scoring → auto-saved to `drafts/articles/`

### Stage 5: Audit
- Follow [polish-and-audit.md](workflows/polish-and-audit.md) Mode A
- Run 12-point self-audit + prohibited word scan + privacy scan
- Generate 5 title options with scoring
- Auto-save final draft to `drafts/articles/`
- Present to the user with `[自审]` notes

## §6. Iteration Protocol

When the user gives feedback:
1. **Don't rewrite the whole article.** Locate the paragraphs that need change.
2. **Show the change** as old → new (diff-style).
3. **Re-run anti-AI audit** on modified sections.
4. **Regenerate titles** if content changed significantly (>30%).
5. **Update `memory/writer.md`** with the feedback pattern.
6. **Present**: revised full text + changes summary.

## §7. Quality Standards

→ Prohibited words and privacy audit rules live in [anti-ai-rules.md](reference/anti-ai-rules.md). Do not duplicate here.

## §8. Agent Memory System

Each agent maintains a persistent memory file in `memory/`:

| Agent | Memory File | What It Tracks |
|:---|:---|:---|
| Researcher | `memory/researcher.md` | 偏好研究的账号、发现的 patterns、分析模板 |
| Ideator | `memory/ideator.md` | the user 选过的 hook 角度、被拒绝的方向、偏好的框架 |
| Writer | `memory/writer.md` | 写作反馈历史、风格微调（哪些改了、怎么改的） |

### Memory Update Rules

1. **读取时机**：每个 Agent workflow 的 Step 1 读取对应 memory 文件
2. **写入时机**：每次 session 结束时，Orchestrator 更新相关 memory
3. **写入格式**：追加日期条目，不删除历史记录
4. **触发词**：the user 说「记住」/「以后别再」/「我喜欢这个角度」→ 立即更新对应 memory

### Voice Profile Maintenance

voice-profile.md is a self-contained copy of the user's writing identity.
**Update it** whenever the user's role, projects, or core competencies change.

## §9. Title Generation Standard (New)

Every article/copy draft MUST include 5 title options using these frameworks:

| Framework | Pattern | Best For |
|:---|:---|:---|
| Era Anchor + Metaphor | "[Year/Era], [Core Metaphor]" | Articles with time-sensitive insights |
| Problem-Agitation | "[Pain point] 的时代，[Solution]" | Problem-first narratives |
| Counter-intuitive | "大多数人以为 X。其实关键是 Y。" | Challenger content |
| System Naming | "[Framework Name]: [Outcome]" | Methodology pieces |
| Specificity Hook | "[Number/Detail] + [Transformation]" | How-to guides |

**Scoring:** Rate each title against 4U + Conversion:
- Urgent: Does it create immediate interest?
- Unique: Does it stand out from typical titles?
- Useful: Does it promise clear value?
- Ultra-specific: Does it avoid vague language?
- Conversion Potential: Will the right audience click?

**Auto-Save:** All drafts are automatically saved to `drafts/articles/[title-slug]_[date].md` with frontmatter.
