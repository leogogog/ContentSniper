---
description: "Researcher Agent workflow: analyze trending content, extract style patterns, and produce a Research Memo for downstream stages."
---

# Workflow: Research

> **When to use:** the user says "研究一下" / "research" / "分析推文" / "找灵感" — or Orchestrator triggers Full Pipeline mode.

## Step 1: Load Context

1. Read [voice-profile.md](../reference/voice-profile.md)
2. Read `memory/researcher.md` (if exists) — check preferred accounts, past patterns
3. Confirm research scope with the user:
   - "你想研究哪个话题/方向？"
   - "有没有特定的账号或文章想让我重点看？"

## Step 2: Gather Sources

Ask the user to provide source material. The Researcher does NOT browse the web autonomously — it analyzes what the user feeds it.

**Acceptable inputs:**
- URLs to X threads / articles / blog posts
- Screenshots of posts with engagement data
- Copy-pasted text from posts the user admires
- A topic keyword + "帮我想想这个方向有什么好的切入点"

**If the user provides URLs:** Use WebFetch to pull content. Extract text, engagement signals (if visible), and structure.

**If the user has no specific sources:** Ask:
- "这个话题你最近看到谁写得好？"
- "有没有你关注的账号在聊类似的事？"
- If still nothing: use WebSearch to find 3-5 recent high-engagement posts on the topic.

**REAL DATA RULE**: When using WebSearch, only report sources, engagement data, and patterns that actually appear in the search results. NEVER fabricate URLs, article titles, engagement metrics, or trending topics. If WebSearch returns limited results, report what you found honestly — "WebSearch returned 2 relevant results" is better than inventing 5 fake sources.

## Step 3: Analyze Patterns

For each source, extract:

| Dimension | What to capture |
|:---|:---|
| **Hook** | Opening line/technique — what made people click? |
| **Structure** | Narrative skeleton (PAS? BAB? Iteration? Before/After?) |
| **Voice** | Tone markers — direct? humble? sharp? conversational? |
| **Specificity** | Named tools, real numbers, concrete examples |
| **Trust mechanism** | How did they earn credibility? (experience? data? honesty?) |
| **CTA** | How did they end? What action did they ask for? |
| **Engagement** | Likes, reposts, replies — what signals resonated? |

## Step 4: Synthesize Research Memo

Output a Research Memo in this format:

```markdown
# Research Memo: [Topic]
Date: [YYYY-MM-DD]

## Sources Analyzed
- [Source 1]: [one-line summary] — [engagement if known]
- [Source 2]: ...

## Pattern Summary
### What works in this space
- [Pattern 1]: [evidence from sources]
- [Pattern 2]: ...

### What doesn't work / is overdone
- [Anti-pattern 1]: [why it fails]

## Suggested Angles for the user
1. [Angle 1]: [one sentence] — inspired by [source]
2. [Angle 2]: ...
3. [Angle 3]: ...

## Voice Notes
- [How the user's voice would differ from what's currently out there]
- [Specific edge the user has on this topic]

## Raw Notes
[Any interesting quotes, data points, or phrases worth borrowing structure from]
```

Save to `drafts/research/[topic-slug]_[date].md`.

## Step 5: Present to the user

Show the Research Memo and ask:
- "这些角度里有没有你想深入的？"
- "要进入 Ideate 阶段帮你展开某个角度吗？"

## Step 6: Update Memory

Append to `memory/researcher.md`:
- Which accounts/sources the user found useful
- Which patterns resonated
- Which angles were selected vs rejected
