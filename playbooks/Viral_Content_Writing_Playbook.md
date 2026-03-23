---
type: concept
status: growing
subjective_score: 6
confidence: 80
context_anchor: A reusable content writing pipeline that produces high-quality content in the user's authentic voice.
domain: content_creation
source: X Thread + Article + Builder's Log writing methodology
tags: [content, writing, x-thread, x-article, builders-log, playbook, workflow, audience-profiling, elevator-test, long-form, iteration-narrative]
---

# 病毒级长文写作 Playbook

> 从 X Thread 创作实战中提炼的完整方法论。
> 适用于：X 长文/Thread、LinkedIn 长文、公众号深度贴。

---

## 💎 Core Concept（核心概念）

> **写作不是表达，是工程。** 一篇高质量知识贴的产出质量，取决于三件事：输入上下文的深度、叙事结构的张力、和安全审计的严谨度。本系统让这三件事可标准化。

---

## Phase 0：上下文预加载（写作前必做）

**核心规则：先通读，再动笔。顺序不能反。**

AI 的行为完全由上下文决定。你给它什么，它就成为什么人。

> 身份信息已内置于 `voice-profile.md`，反目标和语气规则已内置于 `anti-ai-rules.md`。Skill 自动加载这些文件。

| 步骤 | 操作 | 原因 |
|:---|:---|:---|
| ① 加载身份层 | AI 读 `voice-profile.md` | 确定语气、价值观、反目标 |
| ② 加载审计规则 | AI 读 `anti-ai-rules.md` | 确保内容通过反 AI 审计 |
| ③ 加载领域知识 | 根据写作主题由用户提供素材或 WebSearch | 提供专业素材和案例 |
| ④ 加载本 Playbook | AI 读本文件 | 执行标准化写作流程 |

**检查点：** 如果 AI 不知道你的反目标（`voice-profile.md §Anti-Goals`），它可能写出你明确反对的内容。

---

## Phase 1：选题与立论

### 1.1 选题三问
- **认知差距：** 读者以为的真相 vs 实际真相是什么？差距越大，传播力越强。
- **实操价值：** 读完后读者能立刻做什么？纯观点不够，要有 actionable takeaway。
- **个人锚点：** 这个话题和我的真实经历有什么交叉？没有一手经验的话题不写。

### 1.2 立论公式
```
[违反直觉的断言] + [一手经验的权威性] + [可验证的框架]
```

范例：「2026 年最大的认知差距不是会不会用 AI，是 AI 能不能用你。」

- 违反直觉：大多数人以为关键是学会用 AI
- 一手经验：我做 AI PM，部署过真实系统
- 可验证框架：有完整的系统架构

### 1.3 反目标检查
> **写之前默念一遍 `User_Profile.md §5` 的反目标清单：**
> - ❌ 不吹嘘、不 AI 味、不可验证的说法
> - ❌ 不空谈理论，必须 grounded in real outcomes
> - ❌ 不违背内心信号去迎合流量

---

## Phase 1.5：受众画像（写之前必须回答）

> **原则：先选人，再选词。** 你的叙事结构、语言密度、举例方式全部由「你在跟谁说话」决定。不做这一步就写结构 = 拿着锤子找钉子。

### 1.5.1 受众三问（每篇必答）

| 问题 | 为什么重要 | 示例回答 |
|:---|:---|:---|
| **① 这篇文章写给谁？** | 决定语言密度和术语使用 | 「有 1-3 年经验的 AI 从业者，对 LLM 有基础了解但没做过企业级部署」 |
| **② 他们现在最痛的点是什么？** | 决定开头的钩子和核心论点 | 「学了很多 AI 技术，但在公司里推不动、落不了地」 |
| **③ 读完后他们能做什么？** | 决定 CTA 和全文的 actionable 程度 | 「拿到一个可复用的企业 AI 落地框架，明天就能用」 |

### 1.5.2 受众类型速查表

| 受众类型 | 他们关心什么 | 你应该怎么说 | 典型平台 |
|:---|:---|:---|:---|
| **技术同行** | 怎么实现的、架构细节、性能指标 | 可以讲技术，但结尾加业务影响 | GitHub, 技术博客, X (tech thread) |
| **业务决策者** | ROI、风险、竞争优势、时间线 | 永远先说结果，被问到才讲技术 | LinkedIn, 汇报场景 |
| **外行/公众** | 这对我有什么用、有趣吗、值得分享吗 | 用类比和故事，禁用术语 | X (大众), 公众号, 朋友圈 |

> **默认陷阱：** the user 的默认模式是对技术同行说话。每次写之前强制确认：这次的受众真的是技术同行吗？

### 1.5.3 语言密度校准

根据受众类型调整语言密度：

| 密度级别 | 适用受众 | 特征 | 示例 |
|:---|:---|:---|:---|
| **高密度** | 技术同行 | 术语直接用，不解释；数据密集；引用论文/文档 | 「用 FAISS 做 ANN 检索，top-k=5，reranker 用 cross-encoder」 |
| **中密度** | 业务决策者 | 术语首次出现时一句话解释；用指标而非技术细节 | 「AI 搜索的核心是让系统理解语义而非关键词 —— 准确率从 60% 提升到 92%」 |
| **低密度** | 外行/公众 | 零术语；用类比和日常经验；讲故事 | 「想象你有一个读过所有医学论文的助手，你问它问题，它 3 秒给你答案」 |

---

## Phase 1.6：电梯测试（30 秒检验）

> **规则：如果你不能用一句话说清楚这篇文章的核心价值，那你还没想清楚。不要急着写结构。**

### 1.6.1 电梯测试公式

```
[目标受众] 通常面临 [具体痛点]。
这篇文章告诉你 [一句话方案]，
结果是 [可量化/可感知的改善]。
```

### 1.6.2 执行方式

1. 写完 Phase 1 的选题和立论后，用上面的公式写一句话
2. 大声念出来（或默念时想象你在跟一个不懂技术的朋友说）
3. 如果念完后觉得「太抽象」或者「需要补充说明」→ 回到 Phase 1 重新打磨论点
4. 通过测试的标志：**听众会追问「怎么做到的？」**

### 1.6.3 实战练习

❌ **没通过电梯测试的版本：**
「这篇文章讲 context engineering 的概念，分析了为什么它比 prompt engineering 更重要，以及如何在企业里实践。」

✅ **通过电梯测试的版本：**
「大多数人以为用好 AI 的关键是写好 prompt。错了 —— 关键是让 AI 拥有你的记忆、你的原则、你的知识体系。这篇文章给你一个已经跑通的系统。」

**差异分析：**
- ❌ 版告诉你「文章讲什么」（主语是文章）
- ✅ 版告诉你「你能得到什么」（主语是读者）→ 感知价值放大

> **关联知识：** 感知价值工程（§2 感知价值的四个放大器 → 结果框架）

---

## Phase 2：叙事结构

### 2.1 X Thread 结构模板（适合 15 条以内的系列推文）

| 位置 | 功能 | 字数 | 技巧 |
|:---|:---|:---|:---|
| **1/** | 钩子 + 核心论点 | ≤280字 | 用认知差距开场，制造张力。结尾放 🧵👇 |
| **2-3/** | 个人权威 + 痛点展开 | 各≤280字 | 亮出一手经历（不说公司名），让读者代入 |
| **4-5/** | 方案展示 | 各≤280字 | 展示系统/框架，用代码块增加可信度 |
| **6/** | 外部验证 + 趋势锚定 | ≤280字 | 引用行业趋势/公司动态，证明不是个人臆想 |
| **7-9/** | 深度论证（3个子论点） | 各≤280字 | 每个子论点独立成立，用粗体标题分隔 |
| **10-13/** | 操作方法论 | 各≤280字 | 步骤化、可执行、有 before/after 对比 |
| **14/** | 风险/反面 | ≤280字 | 平衡乐观叙事，加 ⚠️ 标记 |
| **15/** | 总结 + CTA | ≤280字 | 给一个极小的行动门槛 + 互动引导（Reply/RT） |

### 2.1.5 X Article 长文结构模板（适合知识传递型深度文章）

> **适用场景：** 介绍一个系统/工具/方法论的完整指南。不是碎片化 thread，是一篇完整的文章。读者看完后能立刻上手。
> **典型字数：** 2000-4000 字。
> **参考范本：** [reference author] 的 Claude Cowork 设置指南 — 长文 Article 格式。

#### 核心写作原则

| 原则 | 做法 | 反面（禁止） |
|:---|:---|:---|
| **像聊天一样写** | 第一人称，口语化，像给朋友讲你做了什么 | 不写说明书、不用第三人称、不像产品文档 |
| **先讲痛，再讲药** | 花 20% 篇幅让读者感同身受：这件事为什么烦人 | 不上来就夸自己的方案多好 |
| **Before/After 定价值** | 用具体流程对比（步骤数、时间、质量）证明改变 | 不说「大幅提升效率」这种空话 |
| **我的经历 > 行业趋势** | 用「我做了 → 发生了什么 → 我学到什么」叙事 | 不引用 Gartner 报告当论据 |
| **诚实 > 推销** | 专门写一节「局限性」，主动暴露缺点 | 不回避问题，不只讲好的 |
| **给行动，不给感慨** | 结尾给极小的第一步（"pick one task, document it"） | 不以「AI 将改变一切」做结尾 |

#### 文章骨架

```
标题（一句话说清读完能得到什么）
├── 开头 — 认知差距钩子（1-2段）
│   "大多数人以为 X。其实关键是 Y。"
│
├── 痛点展开 — 现状为什么烦人（2-3段）
│   用具体场景描述，读者能代入日常痛苦
│
├── 转折 — 我问了自己一个问题
│   一个问题引出整篇文章的核心方案
│
├── 方案 — 我建了什么 / 做了什么（核心 section，最长）
│   这是什么 → 怎么工作 → 结构展示（代码块/表格）
│
├── Before/After — 用一个场景对比
│   步骤 1-7（旧流程）vs 步骤 1-4（新流程）
│   时间对比："45 minutes → 10 minutes"
│
├── 核心规则/原则 — 为什么这样设计（2-3条铁律）
│   不只展示系统，讲设计决策背后的原因
│
├── 功能/模块分解 — 逐个讲解（如果系统有多个部分）
│   每个用 "Someone says X → This happens" 映射
│
├── 局限性 — 诚实的不足（必须有）
│   3-5 个真实缺点 + 你的 workaround
│   这一节建立信任，比所有优点加起来都重要
│
├── 操作指南 — 读者怎么开始（渐进式）
│   Week 1 做一件事 → Week 2 加一件 → Week 3 连起来
│   门槛极低，不要求读者一步到位
│
└── 结尾 — 一句话升华 + 极小 CTA
    金句公式："A does X. B does Y. One depreciates. The other compounds."
    CTA："send this to someone who..."
```

#### 语言密度规则（Article 专用）

| 元素 | 规则 |
|:---|:---|
| **段落** | 1-3 句一段。绝不超过 4 句。大量留白。 |
| **标题** | 说人话，不学术。✅ "How the routing works" ❌ "Intent Classification System Architecture" |
| **粗体** | 只加在读者扫读时必须看到的关键句上，不用 all bold |
| **表格** | 用来做映射（"someone says → this happens"），不做功能列表 |
| **代码块** | 仅用于展示结构/目录树，不用于装饰 |
| **数字** | 具体 > 模糊。"45 minutes → 10 minutes" > "大幅提升" |
| **禁用词** | 所有 Phase 3 禁用词 + 额外禁用：comprehensive, robust, seamless, leverage, empower, streamline |

### 2.1.7 Builder's Log 迭代叙事模板（适合技术/系统构建复盘）

> **适用场景：** 你构建了一个系统、工具或流程，想分享设计决策和迭代过程。读者是同行（工程师/PM/设计师），关心的不是「怎么用」，而是「你怎么想的、踩了什么坑」。
> **典型字数：** 1500-3000 字。
> **参考范本：** [reference author] 的 "Lessons from Building Claude Code: Seeing like an Agent" — Anthropic 工程 blog 风格。

#### 核心写作原则

| 原则 | 做法 | 反面（禁止） |
|:---|:---|:---|
| **展示迭代，不展示成品** | Attempt #1 失败 → #2 失败 → #3 Work。过程比结果重要 | 不只展示最终方案，好像你一步到位 |
| **问题驱动过渡 (Question-Driven)** | 🔗 **重点**：用真实的疑问句自然过渡段落（"But how do you know what those abilities are?"）| 不用 AI 味过渡词（"Furthermore", "Therefore", "It's worth noting that"） |
| **共情代入 (Empathy Framing)** | 🔗 **重点**：强迫读者代入系统/视角（"To put myself in the mind of the model I like to imagine..."）| 不用干瘪的客观描述（"The system is designed to..."） |
| **绝对具象化 (Absolute Specificity)** | 🔗 **重点**：直接报出内部工具/变量/文件的真名（"the `AskUserQuestion` tool"）| 禁用笼统的抽象描述（"a feedback mechanism" / "our internal tool"） |
| **类比开路** | 用日常经验类比抽象概念（"想象你拿到一道难的数学题..."） | 不直接丢术语和定义 |
| **"We found that..." language** | 用观察性语言：we noticed, we found, we saw, it turned out | 不用 "you should", "best practice is", "the right way" |
| **命名你的发现** | 给模式起名字（"Progressive Disclosure"、"Context Rot"） | 不用通用词描述独特发现。命名 = 可记忆 |
| **有瑕疵的胜利 (Flawed Victory)** | 🔗 **重点**：主动展示最终方案的边缘 case 或不完美之处（"While this isn't perfect..."）| 假装问题得到了 100% 完美的解决 |
| **Anti-guru 结尾** | "这不是一套规则。这是一门手艺。" 故意拒绝给出银弹 | 不以 "总结 5 条铁律" 结尾 |
| **用 "We" 不用 "I"** | 这是团队工作的复盘语气，不是个人英雄主义 | 不说 "我建了这个伟大的系统" |

#### 文章骨架

```
标题："Lessons from [building/doing X]" 或 "What we learned [doing X]"
├── 开头 — 框架类比（1-2段）
│   用一个日常类比让读者理解核心问题空间
│   "To put myself in the mind of [X], I imagine..."
│
├── 经验总结宣言（1句）
│   "Here are some lessons we learned from..."
│
├── Lesson 1 — 迭代叙事（核心模式，可重复多次）
│   ├── 问题：我们想解决什么
│   ├── Attempt #1：最简单的做法 → 为什么不行
│   ├── Attempt #2：换个思路 → 为什么还是不行
│   ├── Attempt #3：最终方案 → 为什么这个 work
│   └── 反思：这说明了什么更大的道理
│
├── Lesson 2 — 能力迁移叙事
│   过去需要 X → 模型/人/系统变强后 → X 反而成了约束
│   "What tools once needed might now be constraining"
│
├── Lesson 3 — 渐进式发现叙事
│   V1 做了 A → V2 做了 B → V3 做了 C
│   不是三个独立功能，是一条能力进化线
│
├── 局部局限性 — 有瑕疵的胜利 (Flawed Victory)
│   诚实指出当前方案的不足，不追求 100% 完美
│   "While this isn't perfect, Claude can still get confused..."
│
└── 结尾 — Anti-guru 声明
    "If you were hoping for rigid rules... this is not that guide."
    "Experiment often. Read your outputs. See like [an agent]."
```

#### 迭代叙事的句式模板

| 阶段 | 句式 |
|:---|:---|
| **问题定义** | "When building [X], our goal was to [improve Y]." |
| **Attempt 失败** | "The first thing we tried was [A]. This [worked partially] but [created problem B]." |
| **Attempt 失败 2** | "Next we tried [C]. While Claude seemed okay at [D], it was not guaranteed." |
| **最终方案** | "Finally, we landed on [E]. This allowed us to [F] and it helped us ensure [G]." |
| **关键判断** | "Most importantly, [the model seemed to like / users responded well / it turned out that]..." |
| **提升到原则** | "As [X] improves, the tools that once helped might now be constraining. It's important to constantly revisit previous assumptions." |

#### 语言密度规则（Builder's Log 专用）

| 元素 | 规则 |
|:---|:---|
| **段落** | 2-4 句一段。比 Article 稍密，因为读者是同行 |
| **语气** | 工程师聊天，不是 marketing copy。✅ "it confused Claude" ❌ "it presented challenges" |
| **"We" vs "I"** | 团队项目用 we，个人项目可用 I，但保持 observational 语气 |
| **技术术语** | 可以用，但首次出现时用一句话解释或给类比 |
| **代码/架构** | 只在解释结构时用，不做装饰。行内代码用 `monospace` |
| **禁用词** | 所有 Phase 3 禁用词 + 额外禁用：revolutionary, game-changing, powerful, incredible, amazing |
| **命名** | 给你的发现/模式/原则命名（大写开头），让读者能记住和引用 |

#### 格式选择指南（三种格式对比）

| 维度 | Thread | Article 长文 | Builder's Log |
|:---|:---|:---|:---|
| **目的** | 传播一个观点 | 教读者上手一个系统 | 分享构建过程中的教训 |
| **受众** | 泛受众 | 有需求的目标用户 | 同行 / 从业者 |
| **核心叙事** | 论点 → 论据 → CTA | 痛点 → 方案 → 操作指南 | 问题 → 失败 → 迭代 → 领悟 |
| **关键元素** | 认知差距钩子 | Before/After 对比 | Attempt #1→#2→#3 迭代 |
| **语气** | 锐利、断言 | 对话、坦诚 | 观察、反思、Anti-guru |
| **信任建立方式** | 经历 + 趋势验证 | 诚实的局限性 section | 展示失败过程 |
| **结尾** | 极小 CTA | 金句对仗句 | "这不是规则。去实验。" |
| **典型字数** | ≤4200字(15×280) | 2000-4000字 | 1500-3000字 |
| **适用场景** | 新观点、方法论推广 | 工具/系统使用指南 | 技术复盘、设计决策分享 |

### 2.2 张力引擎（全文必须包含的元素）

- **认知钩子**（开头）：一句话打破常识，或一个让人想类比的框架
- **权威锚**（第 2 段）：用经历而非头衔建立信任
- **互动问题**（至少 2 处）：让读者停下来想，如「你是 stateful 还是 stateless？」
- **Before/After 对比 或 迭代叙事**：Article 用具体数字和步骤；Builder's Log 用 Attempt #N 序列
- **情感深度**（至少 1 处）：不只讲方法，讲这件事的人文意义
- **局限性段**：打破信息茧房（Article = 独立 section，Builder's Log = Anti-guru 结尾）
- **极低门槛 CTA**：不要求读者做大事，只要求一个极小动作
- **结尾**：Article 用金句对仗；Builder's Log 用 Anti-guru 声明；Thread 用互动引导

---

## Phase 3：语言标准

### 3.1 禁用词库
| 类型 | 禁用词 | 替代方案 |
|:---|:---|:---|
| AI 味 | 赋能、范式转移、颠覆性、revolutionize | 用具体动词：放大、加速、替代 |
| 空洞修饰 | 非常、很好、极其出色 | 用数据或对比代替：25 个笔记 vs「大量笔记」 |
| 吹嘘 | 首创、独家、突破性 | 用"我的经验是..."、"我发现..." |
| 填充词 | 值得注意的是、众所周知 | 直接删除，进入正题 |
| 虚浮动词 | leverage, harness, unlock | use, build, apply |
| 过度修饰（EN） | comprehensive, robust, seamless, streamline, empower | specific, solid, smooth, simplify, help |
| 过度兴奋（EN） | revolutionary, game-changing, incredible, powerful, amazing | useful, effective, it worked, it turned out |

### 3.2 语气校准
- **中文版**：直白 + 略带锐利。用「」而非""。短句为主，长句控制在一行内。
- **英文版**：conversational + punchy。用 dashes (—) 制造节奏感。偏口语化而非学术化。
- **双语共通**：结论前置。先给断言，再给论据。不铺垫。

### 3.4 去 AI 味自检清单（发布前过一遍）

| 检查项 | AI 写的 ❌ | 人写的 ✅ |
|:---|:---|:---|
| 开头 | "In today's rapidly evolving landscape..." | "Last Tuesday I broke the build." |
| 过渡句 | "It's worth noting that..." / "It's important to understand..." | 直接说下一件事，不用过渡 |
| 段落结尾 | "This demonstrates the power of..." | 留在事实层面，不做总结 |
| 列表引入 | "Here are the key benefits:" | 直接开始列 |
| 总结 | "In conclusion, we can see that..." | 用金句或 anti-guru 一句话收尾 |
| 人称 | "One might consider..." / "Users can..." | "I tried..." / "We found..." / "You'll hit this..." |
| 情感词频 | 每段都有 excited/powerful/incredible | 全文最多 1-2 个情感词，其余用动词和事实 |
| 节奏 | 每段 5-7 句，均匀长度 | 长短交替。一句话成段。然后跟一个 3 句段。 |

### 3.3 数据与权威背书规则 (Evidence Rule)
- **寻找权威支撑**：AI 在表达每个观点时，必须主动寻找业内权威的 evidence 作为支撑，让文章的所有的观点都有据可循，增强权威性。
- **矛盾预警机制**：如果在寻找 evidence 时发现文章观点与相关的权威信息相悖，AI 必须立刻停止顺着错误逻辑生成，并明确提示作者：「该观点与权威信息相悖，需要修改或不正确」。
- **数据引用规范**：有确切来源的数据直接引用（如「Anthropic 将 context engineering 定义为...」）。无确切来源但合理的推断，用模糊量词（如「5-10x amplification」而非精确数字）。
- **绝不编造**：宁可用类比，不可捏造统计数据。

---

## Phase 4：隐私安全审计（发布前必做）

### 4.1 扫描清单

| 检查项 | 扫描方式 |
|:---|:---|
| 真实姓名 | 搜索全文是否出现 `User_Profile.md` 中的姓名 |
| 雇主/公司名 | 搜索公司名及其缩写 |
| 具体项目名 | 搜索内部项目代号或产品名 |
| 精确年限 | "三年""十年"等可推断入职时间的描述 → 改为"几年""多年" |
| 行业交叉定位 | 检查职能+行业+技术的组合是否过于唯一 |
| 个人决策内容 | 确保原则/决策日志的**具体内容**未被引用，只引用结构 |
| 联系方式 | 搜索邮箱、手机、社交账号 |
| 地理位置 | 城市名、办公地点 |

### 4.2 模糊化手法

| 原始表述 | 模糊化后 |
|:---|:---|
| 医药 AI | 高监管行业 / regulated industry |
| 从靶点发现到上市审批 | 覆盖完整价值链 / full value chain |
| 三年 | 几年 / a few years |
| 十年 | 多年 / years of experience |
| 合规风险（如果太具体） | 保持，因为这是通用行业立场 |

### 4.3 发布前最终检查
- [ ] 全文无真名、公司名、项目名
- [ ] 职能+行业+年限组合不足以唯一定位
- [ ] 决策原则只展示「结构」，不展示「内容」
- [ ] 让 AI 以「想 dox 这个作者」的视角审核一遍

---

## Phase 5：发布与迭代

### 5.1 发布策略
- **时间**：工作日 8-9am 或 9-10pm（目标读者活跃时段）
- **首条配图**：必须有视觉锚点（目录树截图、框架图、before/after 对比）
- **self-RT**：发布 2 小时后，引用转发补充一个没写进 thread 的洞察

### 5.2 反馈吸收
> 发布后 48 小时内的高质量评论处理：
- 有价值的反对意见 → 记录为写作改进点
- 读者提出的好问题 → 可能成为下一篇选题
- 自己发现的表述缺陷 → 更新本 Playbook

---

## ⚡ Connection（连接）

- 与 `voice-profile.md` 的关系：Phase 0 的身份预加载和 Phase 1 的反目标检查直接依赖此文件
- 与 `anti-ai-rules.md` 的关系：Phase 4 隐私审计和 12 点审计规则来自此处

---

## 🚀 The "So What?"（这对我意味着什么？）

> 这份 Playbook 让内容写作从「每次从零开始」变成「有标准流程的可复用系统」。
> 当你把一个模糊的能力（写作）变成结构化的文档，AI 就能以你的标准执行它。
> 下次写文章时，只需要让 AI 读 `voice-profile.md` + 本 Playbook + 对应领域知识 → 产出就不再是泛泛的模板，而是「你的方式」。
