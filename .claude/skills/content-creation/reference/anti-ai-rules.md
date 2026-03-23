# Anti-AI Self-Audit Rulebook

> **Purpose:** Run this audit on EVERY draft before showing to the user. Fix all ❌ yourself first. This is the difference between "AI-assisted writing" and "writing that happens to use AI."

## The 12-Point Audit

| # | Check | AI Writes ❌ | Human Writes ✅ |
|:--|:------|:------------|:----------------|
| 1 | **Opening** | "In today's rapidly evolving landscape..." | Start with a situation, a frustration, or a provocation |
| 2 | **Transitions** | "It's worth noting that..." / "Furthermore" / "Therefore" | 🔗 **Question-Driven Transitions:** Use genuine rhetorical questions to bridge concepts (e.g., "But how do you know...?"). |
| 3 | **Paragraph endings** | "This demonstrates the power of..." | Stay at the fact level. Don't summarize the paragraph. |
| 4 | **Enthusiasm** | "incredible, powerful, amazing" in every section | At most 1-2 emotion words in the whole article. Use verbs and facts. |
| 5 | **List introductions** | "Here are the key benefits:" | Start the list directly. No introduction needed. |
| 6 | **Conclusions** | "In conclusion, we can see that..." | One-sentence ending — gold phrase, anti-guru, or tiny CTA |
| 7 | **Pronouns** | "One might consider..." / "Users can..." | "I tried..." / "We found..." / "You'll hit this..." |
| 8 | **Rhythm** | Every paragraph 5-7 sentences, uniform length | Mix. One-sentence paragraph. Then a three-sentence one. Then two. |
| 9 | **Specificity** | "a feedback mechanism" / "internal tools" | 🔗 **Absolute Specificity:** Name exact files, tools, or variables (e.g., `ExitPlanTool`, `AskUserQuestion`). |
| 10| **Perfection** | "The system perfectly solves the problem of..." | 🔗 **Flawed Victory:** Openly admit edge cases or what still doesn't work. Never claim 100% perfection. |
| 11| **Evidence** | States claims as facts without backing | 🔗 **Authoritative Grounding:** Find industry-authoritative evidence for every viewpoint to ensure traceability. If a viewpoint contradicts authoritative info, stop and warn the user that it's incorrect. |
| 12| **Evidence Presentation** | "证据：" / "Evidence:" / "Research shows:" as section labels | 🔗 **Weave evidence into narrative naturally.** Never use labels like "证据：" or "Research:". Say "I read a study that…" or "There's a number from [source] I keep in mind…" |

## Execution Protocol

### During Self-Audit (Step 6 of every writing workflow)

1. Read the draft paragraph by paragraph
2. For each paragraph, run checks 1-12
3. If a check fails:
   - Rewrite the offending sentence(s) yourself
   - Do NOT flag it and ask the user to fix it (unless it's an evidence contradiction)
   - Keep your best attempt
   - Add inline note: `[自审: 这句可能有 AI 味，但我不确定更好的写法]`
4. **Evidence Violation (Check #11)**: If a viewpoint contradicts authoritative information, do NOT guess. Flag it immediately: `[警告: 此观点与权威信息相悖，建议修改或删除]`
5. After fixing all violations, do one final read-through for rhythm (Check #8)

### Prohibited Word Scan

After the 12-point audit, scan for these words and replace immediately:

**Chinese prohibited:**
| 禁用 | 替代 |
|:---|:---|
| 赋能 | 帮助 / 加速 / 让...能够 |
| 范式转移 | 变化 / 转变 |
| 颠覆性 | 不同的 / 新的做法 |
| 非常/极其 | 删掉，或用数据代替 |
| 值得注意的是 | 删掉，直接说 |
| 众所周知 | 删掉，直接说 |
| 证据：| 融入叙述，如"有个数据我记到现在" |
| Research shows: | 融入叙述，如"I read a study that…" |
| TL;DR: | 直接写摘要，不加标签 |
| **证据：** | 融入叙述，如"有个数据我记到现在" |

**English prohibited:**
| Prohibited | Replace with |
|:---|:---|
| comprehensive | specific / detailed / thorough |
| robust | solid / reliable |
| seamless | smooth / clean |
| leverage | use / apply |
| empower | help / enable |
| streamline | simplify / speed up |
| revolutionary | new / different |
| game-changing | useful / effective |
| incredible / amazing | it worked / it turned out |
| powerful | effective / useful |
| harness / unlock | use / build / apply |

### Privacy Scan (final step)

Check for and anonymize:
- Real company names → use generic descriptions (e.g., "a tech company")
- Colleague names → remove or use initials
- Exact city names → use region-level references (e.g., "in Asia")
- Exact tenure → "many years" / "over X years"
- Specific product names → "an internal product" / "a tool we built"
