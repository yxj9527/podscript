# podscript

A [Claude Code](https://claude.ai/claude-code) skill that transforms raw podcast/dialogue transcripts into well-structured, scannable Markdown documents.

## Features

- Automatic speaker identification and label normalization
- Topic-based segmentation with specific, descriptive headings and key insight summaries
- Filler word cleanup while preserving each speaker's distinctive voice
- Inline key quote callouts (💬)
- Opening overview paragraph for quick context
- Supports Chinese, English, and mixed-language transcripts
- Handles transcripts from a few thousand characters to 30,000+

## Installation

Copy `SKILL.md` to your Claude Code global skills directory:

```bash
mkdir -p ~/.claude/skills/podscript
cp SKILL.md ~/.claude/skills/podscript/SKILL.md
```

Restart Claude Code and the skill will be available.

## Usage

**Slash command:**

```
/podscript
```

**Natural language triggers:**

- "format this transcript"
- "clean up this podcast"
- "structure this dialogue"
- "格式化这个文字稿"
- "帮我整理这个播客文字稿"

**Typical workflow:**

Pass a transcript file path to Claude Code with a formatting instruction:

```
/Users/me/Desktop/transcript.md format this transcript
```

## Input Handling

The skill assesses input quality before formatting and handles issues by severity:

| Scenario | Behavior |
|----------|----------|
| **Two speakers, no labels** | Proceeds with formatting. Infers speaker roles from contextual cues (Q&A rhythm, knowledge asymmetry, forms of address). Adds a `⚠️ Speaker attribution inferred by AI` warning at the top of the output. |
| **Three+ speakers, no labels** | Stops and asks you to add speaker labels before proceeding — inference accuracy drops significantly with more voices. |
| **Garbled text or missing chunks** | Reports what it found, offers to proceed with best-effort formatting while flagging unreliable sections. You decide whether to continue. |
| **Minor issues** (typos, inconsistent label formatting like mixing `张三:` and `张三：`) | Silently normalizes and proceeds. |

## Output Structure

The skill produces a single Markdown document with these components, in order:

1. **Metadata header** — Inferred title + speaker names (e.g., `**Speakers:** Alex × Jordan`)
2. **Opening overview** — A 3–5 sentence paragraph summarizing the key themes, formatted as a blockquote
3. **Structured body** — The transcript broken into numbered topic segments. Each segment includes:
   - A specific, descriptive heading (not "About AI" but "AI Is Changing the Standard of Good Design, Not Just the Tools")
   - A key insight summary capturing what was *argued*, not just *discussed*
   - The cleaned dialogue preserving both speakers' voices
4. **Key quotes** — Selectively highlighted inline with `> 💬` callouts. Roughly one quote per 3–5 segments — if everything is highlighted, nothing stands out.

All structural elements (headings, labels, summaries) match the transcript's language automatically.

## Editing Philosophy

**What gets cleaned:**
- Filler words (`um`, `uh`, `you know`, `嗯`, `啊`, `就是说`)
- False starts and self-corrections where the meaning is clear without them
- Content-free backchannel responses (`right right`, `yeah yeah`, `对对对`)
- Minor grammar smoothing where spoken syntax is confusing in written form

**What gets preserved:**
- Each speaker's distinctive vocabulary and phrasing
- Meaningful hesitation or self-correction (reveals how someone thinks)
- The back-and-forth rhythm of disagreement or discovery
- Humor, sarcasm, and personality

**The line:** The reader should feel like they're reading what the speakers *would have written* if they had time to clean up — not a sanitized summary by a third party.

## Long Transcripts

For transcripts over 30,000 characters:
- The **complete** transcript is processed — no sections are skipped or truncated
- All segment headings and key insight summaries are kept in full
- If output limits are hit, less substantive exchanges may be condensed while key moments are preserved in full

## Example

See the [`example/`](./example) directory for a before/after comparison:

- [`example/input.md`](./example/input.md) — Raw transcript
- [`example/output.md`](./example/output.md) — Formatted document

## License

[MIT](./LICENSE)
