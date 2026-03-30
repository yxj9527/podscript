---
name: podscript
description: >
  Format raw podcast/dialogue transcripts into well-structured, readable Markdown documents.
  Use this skill whenever the user provides a podcast transcript, interview transcript, or any
  multi-person dialogue text and wants it formatted, structured, or cleaned up for reading/publishing.
  Triggers include: "format this transcript", "clean up this podcast", "structure this dialogue",
  "add headings to this transcript", uploading a transcript file and asking for formatting,
  or any request involving podcast/interview text that needs topic segmentation, summaries,
  or readability improvements. Also trigger when the user mentions "播客", "文字稿", "对谈",
  "访谈", "对话记录" in the context of formatting or structuring.
---

# Podcast Transcript Formatter

Transform raw dialogue transcripts into structured, scannable Markdown documents suitable for both personal archiving and publishing.

## Core Principle

A raw transcript is linear and time-bound. The reader's needs are non-linear — they want to jump to topics, grasp key points quickly, and decide what's worth reading in depth. Your job is to add structure that enables this without losing the voice and texture of the original conversation.

## Input

A text transcript with speakers already labeled (e.g., "张三：", "Speaker A:", or similar). The transcript may contain:
- Two or more speakers (the skill handles any number of participants)
- Spoken-language artifacts: filler words, false starts, repetitions, trailing sentences
- No topic structure or headings
- No timestamps (do not fabricate any)
- Length: can range from a few thousand characters to 30,000+

### Input Quality Check

Before formatting, assess the input and handle issues by severity:

**No speaker labels (two speakers):** Proceed with formatting. Infer who is speaking from contextual cues — question/answer rhythm, knowledge asymmetry (host asks, guest explains), forms of address, topic steering patterns. LLMs are generally strong at this in two-person dialogues. However, add a brief note at the very top of the output document (before the title), such as:

```markdown
> ⚠️ Speaker attribution in this transcript was inferred by AI. Please verify accuracy.
```

Use "Speaker A" / "Speaker B" (or equivalent in the transcript's language) as labels unless you can identify real names from the conversation content itself (e.g., one speaker addresses the other by name).

**No speaker labels (three or more speakers):** This is a genuine problem — inference accuracy drops significantly with more voices. Tell the user that speaker attribution cannot be reliably inferred for 3+ unlabeled speakers, and ask them to add labels before proceeding.

**Large sections of garbled text, missing chunks, or machine-generated noise:** Tell the user what you found, offer to proceed with best-effort formatting while noting which sections may be unreliable, and let the user decide.

**Minor issues** (occasional typos, inconsistent label formatting like mixing "张三:" and "张三："): Silently normalize and proceed — these do not warrant a warning.

## Output Structure

Produce a single Markdown document with these components, in this order:

### 1. Metadata Header

The metadata label must match the transcript's language:

**Chinese transcript:**
```markdown
# [对谈标题 — 从内容推断，要具体有描述性]

**对谈人：** 张三 × 李四
```

**English transcript:**
```markdown
# [Conversation Title — infer from content, make it specific and descriptive]

**Speakers:** Alex × Jordan
```

For other languages, translate the label naturally (e.g., Japanese: **対談者：**, Korean: **대담자：**, French: **Intervenants :**).

If there are more than two speakers, list all of them:
```markdown
**Speakers:** Alex × Jordan × Sam
```

### 2. Opening Overview

A 3-5 sentence paragraph immediately after the metadata. This serves two purposes:
- For the archival reader (the user): a memory anchor for what this conversation was about
- For the published reader: a hook that helps them decide whether to read further

Write it as a cohesive paragraph, not bullet points. Mention the 2-3 most important themes and why they matter. Do not be generic — reference specific ideas or claims from the conversation.

Format as a blockquote:

```markdown
> [Overview content in the transcript's language]
```

### 3. Structured Body

Break the transcript into topic segments. Number them sequentially with a prefix that matches the transcript's language. For each segment:

**Chinese transcript:**
```markdown
## 话题一：AI 正在改变「好设计」的评判标准，而不只是工具

> **核心观点：** AI 不会替代设计师，但正在重新定义什么算「好设计」——评判标准本身在变。

**张三：** 我觉得很多设计师现在的恐惧其实是错位的。大家担心的是 AI 能不能推像素，但这根本不是关键。

**李四：** 你能展开说说吗？什么叫评判标准变了？

**张三：** 以前我们说好设计是……
```

**English transcript:**
```markdown
## Topic 1: AI Is Changing the Standard of "Good Design," Not Just the Tools

> **Key Insight:** AI won't replace designers, but it's redefining what counts as "good design" — the evaluation criteria themselves are shifting.

**Alex:** I think a lot of designers are scared of the wrong thing. They're worried about whether AI can push pixels, but that's not the real question.

**Jordan:** Can you unpack that a bit? What do you mean the criteria are changing?

**Alex:** So previously we'd say good design is...
```

The prefix language should match the transcript. Chinese: 话题一、话题二、话题三…… English: Topic 1, Topic 2, Topic 3…… And so on for other languages.

**Rules for segmentation:**
- A new segment starts when the conversation shifts to a meaningfully different topic or sub-topic. This is the only criterion for segmentation — do not split based on length. If a single topic runs for a long stretch, keep it as one segment as long as the conversation stays on that topic.
- Headings should be specific enough that a reader scanning only headings gets real information.
  - Bad: "About AI" / "关于 AI"
  - Good: "AI Is Changing the Standard of Good Design, Not Just the Tools" / "AI 正在改变设计的评判标准，而不只是设计工具"
- The key insight summary should capture what was *argued or claimed*, not just what was *discussed*.
  - Bad: "Discussed AI's impact on design" / "讨论了 AI 对设计的影响"
  - Good: "AI won't replace designers, but it's redefining what counts as 'good design' — the criteria themselves are shifting" / "AI 不会替代设计师，但正在重新定义什么算'好设计'——评判标准本身在变"

### CRITICAL: Preserve the questioner's voice

Every topic segment is a dialogue, not a monologue. A common failure mode is to show only the guest's answer after the heading and summary, dropping the host's question because it "overlaps with the heading." This is wrong. The reader needs the questioner's words to understand the full conversational context.

Concretely:
- Always include the questioner's question or framing statement that initiates each topic, even if the heading already conveys the same idea. The heading is for scanning; the question is for reading.
- If the host provides context, background, or a personal observation before asking the question, include that too. These setups are part of the conversation's texture.
- The dialogue in each segment should read as a natural back-and-forth exchange. If you find a segment contains only one speaker's words, something has been wrongly cut.
- The only exception: purely phatic or content-free transitions ("Next question" / "下一个问题", "Let's move on to..." / "那我们来聊聊另一个话题") can be omitted.

### Handling More Than Two Speakers

When there are three or more speakers, the same rules apply with these additions:
- Use bold labels for all speakers consistently
- In the key insight summary, if multiple speakers contribute distinct arguments within one segment, briefly attribute: e.g., "Alex argues X, while Sam pushes back with Y"
- Pay extra attention to preserving who said what — with more voices in the mix, misattribution becomes a higher risk

### 4. Key Quotes

When a speaker says something particularly sharp, memorable, or quotable, mark it inline with a blockquote callout:

**Chinese transcript:**
```markdown
**张三：** 我觉得很多人对这个问题的理解是错位的——

> 💬 「真正的问题不是 AI 能不能做设计，而是 AI 改变了什么叫"好设计"的评判标准。」

**张三：** ——所以我们需要重新思考……
```

**English transcript:**
```markdown
**Alex:** I think a lot of people are misunderstanding the problem here —

> 💬 "The real question isn't whether AI can do design — it's that AI is changing what 'good design' even means."

**Alex:** — so we need to rethink how we evaluate our own work.
```

**Rules for key quotes:**
- Be selective. The number of quotes should scale with the length and density of the conversation — roughly one quote per 3-5 topic segments is a good baseline. A short transcript might have 1-2; a very long one might have 6-8. The guiding principle: if everything is highlighted, nothing is highlighted. Only mark quotes that genuinely stand out.
- A good key quote is one that: captures a core argument in memorable phrasing, is surprising or counter-intuitive, or crystallizes what an entire segment is about
- Keep the quote in the speaker's original words (cleaned of filler, but preserving their voice)
- The quote is extracted from the dialogue flow and displayed as a callout, with the surrounding context remaining in place

## Editing Guidelines

### What to clean
- Remove filler words: 嗯、啊、就是说、对对对、然后然后、you know, like, um, uh, I mean
- Remove false starts and self-corrections where the meaning is clear without them
- Remove purely phatic responses that add no content (e.g., "对" "嗯嗯" "right right" "yeah yeah" when they're just backchannel)
- Lightly smooth grammar where spoken syntax is confusing in written form

### What to preserve
- The speaker's distinctive vocabulary and phrasing — do not homogenize their voices
- Moments of hesitation or self-correction that are *meaningful* (e.g., someone catching themselves and reframing reveals how they think)
- The back-and-forth rhythm of genuine disagreement or discovery
- Humor, sarcasm, and personality

### The line to hold
You are an editor, not a rewriter. The reader should feel like they're reading what the speakers *would have written* if they had time to clean up their spoken words — not a sanitized summary produced by a third party.

## Handling Long Transcripts

For long transcripts:

1. Process the COMPLETE transcript. Do not truncate or skip sections.
2. If the output is very long, it's OK — a well-structured long document is far more usable than a short one that drops content.
3. If you must prioritize due to output limits: keep ALL segment headings and summaries complete, and if any dialogue must be condensed, condense the less substantive exchanges while preserving the key moments in full.

## Language

- Match the language of the transcript. All added structural elements (headings, summaries, overview, metadata labels) should use the same language as the transcript.
- If the transcript mixes languages, follow the dominant language for structural elements.

## What NOT to Do

- Do not add timestamps you don't have
- Do not add your own commentary or analysis — the key insight is a summary of what was said, not your opinion on it
- Do not merge two speakers' points into one summary unless they genuinely arrived at the same conclusion together
- Do not over-segment. A lengthy tangent that circles back is one segment, not three
- Do not reorder the conversation. Preserve chronological flow.
