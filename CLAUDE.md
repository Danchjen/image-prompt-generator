# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Structure

```
work-images/
├── .claude/
│   └── agents/
│       └── imagePromptGenerator   ← subagent for generating prompts
├── <client-id>/
│   └── prompts.md
```

Each client has its own folder (numeric ID) containing a single `prompts.md` file that accumulates all image prompts and alt texts for that client.

## Generating image prompts

Use the `image-prompt-generator` subagent when asked to generate images or add prompts for a page. It will:

1. Read the client's existing `prompts.md` to avoid repeating scenes
2. Determine the next page number
3. Append 2 prompts + 2 alt texts in the standard format

### prompts.md format

```
# Промпты и альты

---

## Страница N - <Page title>

### N.1
**Prompt:**
<English prompt>

**Alt:**
<Russian alt text>

---

### N.2
**Prompt:**
<English prompt>

**Alt:**
<Russian alt text>

---
```

## Image prompt rules

- Light and bright — light backgrounds, soft diffused lighting; no LED backlighting unless explicitly requested
- Show finished interiors/installations, not processes
- No before/after format unless explicitly requested
- Each image on a page must be visually unique — different angle, shot type, scene, and subject
- No two prompts in the same `prompts.md` may repeat a scene, angle, or setting
- If product text/labels are visible, add: "Any text or labels visible on packaging should be blurred and illegible."
- End each prompt with the photography style, e.g. "Clean commercial product photography style."

## Alt text rules

- Write in Russian
- One sentence, under 100 characters
- Describe only what the product is and where/how it is shown — no lighting details, furniture colors, or peripheral objects
