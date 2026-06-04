<div align="center">

# ✍️ Doc-to-XHS

[![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-black?style=flat-square&logo=anthropic)](https://claude.ai/code)
[![Format](https://img.shields.io/badge/MDX_→_XHS-Conversion-orange?style=flat-square)](#output-structure)
[![Lang](https://img.shields.io/badge/Language-中文-red?style=flat-square)](#)

**A Claude Code Skill that converts tool integration documentation into Xiaohongshu (小红书) graphic post copy**

> ⚠️ **Showcase Only** — ~15% skeleton. Full prompt is internal.

</div>

---

## Overview

`doc-to-xhs` is a Claude Code Skill built for a documentation team. Given any MDX tool integration guide, it outputs paginated post copy — one block per slide — ready to hand off to a designer.

The skill rewrites dry technical docs in a conversational, first-person style that fits the Xiaohongshu platform: leading with pain points, keeping steps actionable, and structuring content for visual cards.

---

## Slide Structure

```
【Slide 1 · Cover】
Title: ≤10 chars + 1 emoji
Subtitle: ≤20 chars — "what you'll learn"

【Slide 2 · Hook】
Pain point → content preview → soft follow CTA

【Slide 3–N · Key Points】
01  Title
    (Subtitle: what problem this solves)
    When to use: [relatable scenario]
    Steps: 1. … 2. … 3. …

【Last Slide · Summary】
One-line takeaway
· Point 1
· Point 2
#AI #ToolName #hashtags
```

---

## Usage

Place under `.claude/skills/doc-to-xhs/` in your Claude Code project.

```
# In Claude Code
/doc-to-xhs path/to/integration-guide.mdx
```

---

## Tech

| Component | Detail |
|-----------|--------|
| Runtime | Claude Code Skill (SKILL.md) |
| Input | MDX / Markdown documentation |
| Output | Paginated Chinese XHS post copy |
| Target platform | 小红书 (Xiaohongshu) |

---

MIT © [ofox.ai](https://ofox.ai)
