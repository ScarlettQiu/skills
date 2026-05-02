# Brand Slides — Worked Example

## Scenario

User shares a brand guideline PDF with these rules:
- Primary: `#1A1A2E`, Secondary: `#16213E`, Accent: `#E94560`
- Heading font: Poppins Bold, Body font: Inter Regular
- Logo: top-left corner, 24px safe zone, never on colored bg without white version
- Tone: bold, modern, data-driven

User asks: *"Make a 6-slide investor pitch for our SaaS product, Novu."*

---

## Extracted token summary (Step 1 output)

```
Brand: Novu
Primary: #1A1A2E   Secondary: #16213E   Accent: #E94560
Background: #1A1A2E (dark)   Text: #F5F5F5
Heading font: Poppins, 700
Body font: Inter, 400
Logo: top-left, 24px safe zone, white version on dark bg
Tone: bold, modern, data-driven
Layout: dark bg, accent red for highlights and CTA bars
```

---

## Generated Marp Markdown (Step 3 output)

```markdown
---
marp: true
theme: default
style: |
  :root {
    --primary: #1A1A2E;
    --secondary: #16213E;
    --accent: #E94560;
    --text: #F5F5F5;
  }
  section {
    background: var(--primary);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    padding: 48px 64px;
  }
  h1, h2, h3 {
    font-family: 'Poppins', sans-serif;
    font-weight: 700;
  }
  h1 { color: var(--text); }
  h2 { color: var(--accent); }
  strong { color: var(--accent); }
  section.title {
    background: var(--secondary);
    display: flex;
    flex-direction: column;
    justify-content: center;
  }
  section.title h1 { font-size: 2.6em; }
  section.divider {
    background: var(--accent);
    justify-content: center;
    align-items: center;
    text-align: center;
  }
  section.divider h1 { color: #fff; font-size: 2em; }
  section::after {
    content: '';
    display: block;
    position: absolute;
    bottom: 0; left: 0; right: 0;
    height: 4px;
    background: var(--accent);
  }
paginate: true
---

<!-- _class: title -->

![logo w:120](logo-white.png)

# The Future of Notification Infrastructure
## Novu — Investor Pitch · 2026

---

## The Problem

Developers waste **weeks** building notification systems from scratch.

- Every product needs email, SMS, push, and in-app alerts
- Each channel requires separate vendor integrations
- No unified control layer → inconsistent user experience
- Re-built at every company, every time

---

<!-- _class: divider -->

# Our Solution

---

## Novu: One API. Every Channel.

- **Unified workflow engine** — design once, deliver everywhere
- Drag-and-drop notification designer for non-technical teams
- Real-time delivery analytics and retry logic built in
- **Open-source core** with 40k+ GitHub stars

![diagram w:600](novu-architecture.png)

---

## Traction

| Metric | Value |
|---|---|
| Monthly active developers | **18,000** |
| Notifications delivered / month | **2.4 billion** |
| ARR growth (YoY) | **3.2×** |
| Enterprise customers | 120 |

---

<!-- _class: title -->

# Join Us

**Series A · $12M · Closing Q3 2026**

investors@novu.co
```

---

## Render instructions

```bash
# PDF
npx @marp-team/marp-cli slides.md --pdf -o novu-pitch.pdf

# PowerPoint
npx @marp-team/marp-cli slides.md --pptx -o novu-pitch.pptx
```

Or open in VS Code with the **Marp for VS Code** extension for live preview.
