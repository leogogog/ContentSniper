# Builder's Log Structure Template

> Extracted from Viral_Content_Writing_Playbook.md §2.1.7
> **Canonical source:** [Viral_Content_Writing_Playbook.md](../Viral_Content_Writing_Playbook.md) §2.1.7

Suitable for iteration retrospectives sharing lessons with peers. Typical word count: 1500-3000.
Reference: Iteration retrospective / engineering blog style.

## Core Writing Principles

| Principle | Do | Don't |
|:---|:---|:---|
| **Show iteration, not the finished product** | Attempt #1 failed → #2 failed → #3 worked. Process > result | Don't only show the final solution as if you got it right first try |
| **Question-Driven transitions** | Use genuine questions to bridge paragraphs ("But how do you know what those abilities are?") | No AI transition words ("Furthermore", "Therefore", "It's worth noting that") |
| **Empathy Framing** | Force reader into the system's perspective ("To put myself in the mind of the model I like to imagine...") | No dry objective description ("The system is designed to...") |
| **Absolute Specificity** | Name real internal tools/variables/files ("`AskUserQuestion` tool") | No vague abstractions ("a feedback mechanism" / "our internal tool") |
| **Analogy first** | Use everyday experience to explain abstract concepts ("Imagine you get a hard math problem...") | Don't lead with jargon and definitions |
| **"We found that..." language** | Observational: we noticed, we found, we saw, it turned out | Not prescriptive: "you should", "best practice is", "the right way" |
| **Name your discoveries** | Give patterns names ("Progressive Disclosure", "Context Rot") | Don't use generic words for unique findings. Naming = memorable |
| **Flawed Victory** | Proactively show edge cases and imperfections ("While this isn't perfect...") | Don't pretend the problem is 100% solved |
| **Anti-guru ending** | "This is not a set of rules. It's a craft." Deliberately refuse to give a silver bullet | Don't end with "5 key takeaways" |
| **Use "We" not "I"** | Team retrospective tone, not individual heroism | Don't say "I built this great system" |

## Article Skeleton

```
Title: "Lessons from [building/doing X]" or "What we learned [doing X]"
├── Opening — Framework analogy (1-2 paragraphs)
│   Use an everyday analogy to help reader understand the problem space
│   "To put myself in the mind of [X], I imagine..."
│
├── Experience declaration (1 sentence)
│   "Here are some lessons we learned from..."
│
├── Lesson 1 — Iteration narrative (core pattern, repeatable)
│   ├── Problem: what we wanted to solve
│   ├── Attempt #1: simplest approach → why it failed
│   ├── Attempt #2: different angle → why it still failed
│   ├── Attempt #3: final approach → why it worked
│   └── Reflection: what this taught us about something bigger
│
├── Lesson 2 — Capability migration narrative
│   What used to be needed → model/person/system improved → that thing now constrains
│   "What tools once needed might now be constraining"
│
├── Lesson 3 — Progressive discovery
│   V1 did A → V2 did B → V3 did C
│   Not three independent features — one capability evolution line
│
├── Flawed Victory — Honest imperfections
│   Acknowledge current shortcomings, don't aim for 100% perfect
│   "While this isn't perfect, Claude can still get confused..."
│
└── Ending — Anti-guru statement
    "If you were hoping for rigid rules... this is not that guide."
    "Experiment often. Read your outputs. See like [an agent]."
```

## Iteration Narrative Sentence Templates

| Stage | Template |
|:---|:---|
| **Problem definition** | "When building [X], our goal was to [improve Y]." |
| **Attempt failed** | "The first thing we tried was [A]. This [worked partially] but [created problem B]." |
| **Attempt failed 2** | "Next we tried [C]. While Claude seemed okay at [D], it was not guaranteed." |
| **Final approach** | "Finally, we landed on [E]. This allowed us to [F] and it helped us ensure [G]." |
| **Key judgment** | "Most importantly, [the model seemed to like / users responded well / it turned out that]..." |
| **Elevate to principle** | "As [X] improves, the tools that once helped might now be constraining. It's important to constantly revisit previous assumptions." |

## Language Density Rules (Builder's Log-specific)

| Element | Rule |
|:---|:---|
| **Paragraphs** | 2-4 sentences. Slightly denser than Article — readers are peers |
| **Tone** | Engineers chatting, not marketing copy. ✅ "it confused Claude" ❌ "it presented challenges" |
| **"We" vs "I"** | Team projects use "we"; solo projects can use "I" but keep observational tone |
| **Technical terms** | OK to use, but first occurrence gets a one-line explanation or analogy |
| **Code/architecture** | Only when explaining structure, not decoration. Inline code uses `monospace` |
| **Prohibited words** | All Phase 3 prohibited words + revolutionary, game-changing, powerful, incredible, amazing |
| **Naming** | Give discoveries/patterns/principles Capital Letter Names so readers can remember and reference them |
