---
name: brand-slides
description: Generate on-brand slide decks by extracting color palette, typography, logo rules, and layout guidelines from a company's brand guideline or VI (Visual Identity) document. Use when user wants to create slides, a presentation, or a deck and has provided a brand guide, VI doc, style guide, or brand manual.
---

# Brand Slides

## Prerequisites — brand doc required

**Do not proceed without a brand document.** If the user has not shared one, say:

> To generate on-brand slides I need your brand guideline or VI document. Please share it — paste the text, attach the file, or describe the key rules (colors, fonts, logo usage).

Once received, acknowledge and extract the brand tokens before asking about slide content.

## Step 1 — Extract brand tokens

Parse the guideline and produce a compact token summary. Confirm with the user before using it.

```
Brand: <company name>
Primary color: #XXXXXX   Secondary: #XXXXXX   Accent: #XXXXXX
Background: #XXXXXX      Text: #XXXXXX
Heading font: <name>, weight <N>
Body font: <name>, weight <N>
Logo placement: <rules — corner, safe zone, don'ts>
Tone: <formal / conversational / bold / etc.>
Layout notes: <grid, margins, icon style, imagery rules>
```

Ask the user to correct anything wrong before moving on.

## Step 2 — Understand the deck

Ask (or infer from context):

- **Topic / title** of the presentation
- **Audience** (executive, customer, internal team, investor)
- **Number of slides** (or let the model decide)
- **Slide types needed** — e.g. title, agenda, section divider, data/chart, team, closing CTA
- **Content to include** — bullet points, key messages, or raw notes to structure

## Step 3 — Generate slides (Marp Markdown)

Output a single Marp-compatible Markdown file. Embed the brand tokens in the frontmatter theme block.

### Marp output skeleton

```markdown
---
marp: true
theme: default
style: |
  :root {
    --primary: #XXXXXX;
    --secondary: #XXXXXX;
    --accent: #XXXXXX;
    --bg: #XXXXXX;
    --text: #XXXXXX;
  }
  section {
    background: var(--bg);
    color: var(--text);
    font-family: '<Body font>', sans-serif;
    padding: 48px 64px;
  }
  h1, h2 {
    font-family: '<Heading font>', sans-serif;
    color: var(--primary);
  }
  /* title slide */
  section.title { background: var(--primary); color: #fff; }
  section.title h1 { color: #fff; font-size: 2.4em; }
  /* section divider */
  section.divider { background: var(--secondary); }
  /* accent bar */
  section::after { content: ''; display: block; height: 4px; background: var(--accent); }
paginate: true
---

<!-- _class: title -->

# Presentation Title
## Subtitle or tagline

---

<!-- agenda, content, data, team, CTA slides here -->
```

### Slide type conventions

| Slide type   | `_class`   | Notes |
|---|---|---|
| Title        | `title`    | Full-bleed primary color bg, white text |
| Agenda       | _(default)_| Numbered list, heading font for items |
| Section divider | `divider` | Secondary color bg, large section label |
| Content      | _(default)_| Max 5 bullets, 28 pt body |
| Data / chart | _(default)_| Placeholder `![chart](chart.png)` with caption |
| Team         | _(default)_| Grid layout, name + title under each photo |
| Closing CTA  | `title`    | Repeat title-slide treatment, bold CTA line |

## Step 4 — Deliver and iterate

1. Output the full Marp Markdown in a code block.
2. Tell the user how to render it:
   - **VS Code**: install the *Marp for VS Code* extension, open preview.
   - **CLI**: `npx @marp-team/marp-cli slides.md --pdf` (or `--pptx`).
3. Ask what to adjust — layout, wording, number of slides, slide order.

## Guardrails

- Never invent brand colors or fonts; only use what is in the provided document.
- If a rule is ambiguous (e.g. "use brand blue" without a hex), ask for clarification.
- Keep slides text-light: prefer one idea per slide, max 5 bullets, max 10 words per bullet.
- Placeholder images use descriptive alt text matching brand imagery guidelines (e.g. `![diverse team in bright office setting](photo.jpg)`).
- Do not embed base64 images or external URLs — use local file path placeholders.

See [EXAMPLES.md](EXAMPLES.md) for a full worked example.
