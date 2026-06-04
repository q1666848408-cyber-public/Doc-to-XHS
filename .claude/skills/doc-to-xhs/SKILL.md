---
name: doc-to-xhs
description: Convert tool integration documentation (MDX/Markdown) into Xiaohongshu (小红书) style slide-by-slide post copy. Triggers when the user wants to adapt official docs, integration guides, or config tutorials into XHS-style content.
---

# doc-to-xhs: Docs → XHS Post

Converts a tool integration doc into paginated Xiaohongshu graphic post copy.
Each page maps to one slide and is ready to hand off to a designer.

## Input

- MDX file path or pasted doc content
- Optional: target audience (default: developers / PMs interested in AI tools)
- Optional: angle (default: setup tutorial + common pitfalls)

## Output Structure

Pages separated by `---`, each prefixed with【Slide X / Total · Type】.

| Slide | Content |
|-------|---------|
| Cover | Title (≤10 chars + 1 emoji) + subtitle (≤20 chars, "what you'll get") |
| Hook | Pain point (2–3 sentences) + preview + soft follow CTA |
| Key points × N | Number + title + subtitle + "when to use" + "how to do it" (3–6 steps) |
| Summary | One-line takeaway + bullet recap + hashtags (#AI #ToolName …) |

## Writing Style

- First-person, conversational — like sharing with a friend, not writing a manual
- Lead with the pain point, then give the solution
- Steps concrete enough to follow immediately
- 1–2 emoji per slide max
- No phrases like "This article will introduce…" or "As shown in the figure"

## Workflow

1. Extract: tool name, core feature, steps count, common issues
2. Choose angle (default: setup tutorial)
3. Plan slide count: cover + hook + N key-point slides + summary
4. Generate each slide
5. Review: any doc-speak? Steps specific enough? Pain points relatable?
