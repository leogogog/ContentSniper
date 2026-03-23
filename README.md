# ContentCreation Skill for Claude Code

**AI co-author that writes in *your* voice, not AI's.**

A 4-agent pipeline skill for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) that produces Articles, Builder's Logs, GTM Copy, and Threads — with a built-in 12-point anti-AI audit.

**用你自己的声音写作，而不是 AI 的。**

一个基于 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 的 4-Agent 写作流水线 Skill，支持长文、Builder's Log、GTM 文案和推文 — 内置 12 项"去 AI 味"审查。

---

[English](#why-this-exists) | [中文](#为什么做这个-skill)

---

## Why This Exists

Most AI writing sounds like AI. This skill fixes that. It uses your voice profile, writing examples, and a 12-point audit system to produce content that reads like *you* wrote it — not ChatGPT.

## What It Produces

| Format | Best For | Length |
|:-------|:---------|:-------|
| **Article** | Teaching a system or tool guide | 2000-4000 words |
| **Builder's Log** | Sharing iteration lessons with peers | 1500-3000 words |
| **GTM Copy** | Landing pages, social posts, emails, pitches | 50-1500 words |
| **Thread** | Spreading an observation on X/Twitter | 5-15 tweets |

## Quick Start

1. **Install** — Clone or copy this folder into your project directory
2. **Customize your voice** — Edit `.claude/skills/content-creation/reference/voice-profile.md` with your identity, tone, and anti-goals. This is the most important step.
3. **Add examples** — Drop 2-3 of your published articles into `examples/` as style anchors
4. **Open this folder in Claude Code**
5. **Say what you want to write:** `help me write an article about XX`
6. AI asks format + audience + anchor experience → shows skeleton → drafts → audits → delivers

## The 4-Agent Pipeline

```
Topic → Researcher → Ideator → Writer → Auditor → Draft
           ↓              ↓          ↓          ↓
     Real web data    3-5 angles   Your voice  12-point
     & trend scan     ranked by    profile +   anti-AI
                      hook power   templates   audit
```

| Agent | Job |
|:------|:----|
| **Researcher** | WebSearch for real data, trends, competing content |
| **Ideator** | Generate 3-5 hook angles, rank by viral potential |
| **Writer** | Draft using your voice profile + format template |
| **Auditor** | 12-point anti-AI check + prohibited word scan + privacy scan |

Each agent learns from your feedback across sessions via memory files.

## Pipeline Modes

Not every piece needs the full pipeline:

| Mode | Flow | When to use |
|:-----|:-----|:------------|
| Full Pipeline | Research → Ideate → Write → Audit | New topic, need inspiration + data |
| Ideate + Write | Ideate → Write → Audit | Have material, need angles + draft |
| Direct Write | Write → Audit | Clear direction, just write it |
| Polish Only | Audit | Rewrite existing draft to remove AI smell |

## The 12-Point Anti-AI Audit

Every draft is audited before delivery. The AI fixes violations itself — you get clean output.

| # | Check | AI Writes | Human Writes |
|:--|:------|:----------|:-------------|
| 1 | Opening | "In today's rapidly evolving..." | Start with a situation or frustration |
| 2 | Transitions | "Furthermore" / "It's worth noting" | Rhetorical questions as bridges |
| 3 | Paragraph endings | "This demonstrates the power of..." | Stay at fact level, don't summarize |
| 4 | Enthusiasm | "incredible, powerful, amazing" | 1-2 emotion words max. Use verbs. |
| 5 | Lists | "Here are the key benefits:" | Start the list directly |
| 6 | Conclusions | "In conclusion, we can see..." | One sentence — gold phrase or tiny CTA |
| 7 | Pronouns | "One might consider..." | "I tried..." / "You'll hit this..." |
| 8 | Rhythm | Every paragraph 5-7 sentences | Mix: one sentence. Then three. Then two. |
| 9 | Specificity | "a feedback mechanism" | Name exact files, tools, variables |
| 10 | Perfection | "perfectly solves the problem" | Admit edge cases and limitations |
| 11 | Evidence | Claims without backing | Real data from WebSearch, woven into narrative |
| 12 | Evidence labels | "Research shows:" as a header | "I read a study that..." (natural) |

## Project Structure

```
ContentCreation/
├── CLAUDE.md                           ← Auto-loaded project instructions
├── playbooks/
│   ├── cc_router.md                    ← Lightweight format router
│   ├── Viral_Content_Writing_Playbook.md ← Content methodology (SSOT)
│   ├── GTM_Conversion_Copy_Playbook.md   ← GTM conversion methodology
│   └── templates/                      ← Format-specific templates
├── examples/                           ← Add your published articles here
├── memory/                             ← Agent memory (auto-populated)
├── drafts/                             ← WIP articles
└── .claude/skills/content-creation/
    ├── SKILL.md                        ← Orchestrator (pipeline brain)
    ├── reference/
    │   ├── voice-profile.md            ← YOUR voice (customize this!)
    │   ├── anti-ai-rules.md            ← 12-point audit + prohibited words
    │   └── format-index.md             ← Format selection guide
    └── workflows/                      ← Agent workflows
        ├── research.md
        ├── ideate.md
        ├── write-article.md
        ├── write-builders-log.md
        ├── write-gtm-copy.md
        ├── write-thread.md
        └── polish-and-audit.md
```

## Customization Checklist

Before first use:

- [ ] `reference/voice-profile.md` — **Required.** Your identity, tone, credibility source, and anti-goals
- [ ] `examples/` — Add 2-3 published articles as style calibration anchors
- [ ] `reference/anti-ai-rules.md` — Review the privacy scan section for your context

## Zero Fabrication Policy

All evidence, statistics, and data claims must come from real WebSearch results. The skill will never invent a study, fabricate a number, or simulate trends. Missing data = flagged gap, not invented filler.

## Contributing

Issues and PRs are welcome. If you build a new format template or improve the audit rules, please share!

## License

MIT License. See [LICENSE](LICENSE) for details.

---

# 中文文档

## 为什么做这个 Skill

大部分 AI 写出来的东西一看就是 AI 写的。这个 Skill 就是为了解决这个问题：通过你的声音档案、写作示例和 12 项审查机制，让产出的内容读起来像**你**写的，而不是 ChatGPT。

## 能产出什么

| 格式 | 适用场景 | 篇幅 |
|:-----|:---------|:-----|
| **Article（长文）** | 体系化教程、工具指南 | 2000-4000 词 |
| **Builder's Log（复盘）** | 给同行分享迭代经验 | 1500-3000 词 |
| **GTM Copy（文案）** | 落地页、社交帖、邮件、Pitch | 50-1500 词 |
| **Thread（推文串）** | 在 X/Twitter 发布观察 | 5-15 条推 |

## 快速上手

1. **安装** — 克隆或复制本文件夹到你的项目目录
2. **定制你的声音** — 编辑 `.claude/skills/content-creation/reference/voice-profile.md`，填入你的身份、语气和写作禁区。这是最重要的一步。
3. **添加示例** — 把 2-3 篇你发表过的文章放到 `examples/` 目录，作为风格校准锚点
4. **用 Claude Code 打开本文件夹**
5. **告诉它你想写什么：** `帮我写一篇关于 XX 的文章`
6. AI 会确认格式 + 受众 + 核心经历 → 展示骨架 → 起草 → 审查 → 交付

## 4-Agent 流水线

```
主题 → 研究员 → 构思者 → 写手 → 审查员 → 成稿
         ↓          ↓        ↓        ↓
     真实网络数据  3-5 个角度  你的声音  12 项
     与趋势扫描   按传播力排序  档案+模板  去 AI 味审查
```

| Agent | 职责 |
|:------|:-----|
| **Researcher（研究员）** | 通过 WebSearch 获取真实数据、趋势和竞品内容 |
| **Ideator（构思者）** | 生成 3-5 个切入角度，按传播潜力排序 |
| **Writer（写手）** | 基于你的声音档案和格式模板起草 |
| **Auditor（审查员）** | 12 项去 AI 味检查 + 禁用词扫描 + 隐私扫描 |

每个 Agent 通过 memory 文件跨会话学习你的反馈。

## 流水线模式

不是每篇都需要跑全流程：

| 模式 | 流程 | 适用场景 |
|:-----|:-----|:---------|
| 全流程 | 研究 → 构思 → 写作 → 审查 | 新选题，需要灵感和数据 |
| 构思+写作 | 构思 → 写作 → 审查 | 有素材，需要角度和初稿 |
| 直接写作 | 写作 → 审查 | 方向明确，直接写 |
| 仅打磨 | 审查 | 已有初稿，去 AI 味 |

## 12 项去 AI 味审查

每篇稿件交付前都会经过审查。AI 自动修正违规项 — 你拿到的是干净的产出。

| # | 检查项 | AI 会写 | 人会写 |
|:--|:-------|:--------|:-------|
| 1 | 开头 | "在当今快速发展的..." | 从一个场景或痛点切入 |
| 2 | 过渡 | "此外" / "值得注意的是" | 用反问句做桥接 |
| 3 | 段尾 | "这展示了...的力量" | 停在事实层，不做总结 |
| 4 | 情绪 | "令人难以置信、强大、惊人" | 最多 1-2 个情绪词，多用动词 |
| 5 | 列表 | "以下是关键优势：" | 直接开始列 |
| 6 | 结尾 | "总之，我们可以看到..." | 一句话 — 金句或小 CTA |
| 7 | 人称 | "人们可能会考虑..." | "我试了..." / "你会遇到..." |
| 8 | 节奏 | 每段都是 5-7 句 | 混搭：一句。然后三句。再两句。 |
| 9 | 具体性 | "一个反馈机制" | 点名具体文件、工具、变量 |
| 10 | 完美主义 | "完美地解决了问题" | 承认边界情况和局限 |
| 11 | 证据 | 无来源的断言 | 来自 WebSearch 的真实数据，融入叙事 |
| 12 | 证据标签 | "研究表明：" 作为标题 | "我读到一个研究说..." (自然) |

## 定制清单

首次使用前：

- [ ] `reference/voice-profile.md` — **必填。** 你的身份、语气、可信度来源和写作禁区
- [ ] `examples/` — 添加 2-3 篇你发表过的文章作为风格校准锚点
- [ ] `reference/anti-ai-rules.md` — 根据你的情况检查隐私扫描部分

## 零编造政策

所有证据、统计数据和数据引用必须来自真实的 WebSearch 结果。本 Skill 绝不会编造研究、伪造数字或模拟趋势。缺少数据 = 标记缺口，而不是凭空捏造。

## 参与贡献

欢迎提 Issue 和 PR。如果你开发了新的格式模板或改进了审查规则，请分享！

## 许可

MIT License. 详见 [LICENSE](LICENSE)。
