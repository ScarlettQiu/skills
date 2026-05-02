---
name: data-slides
description: Generate data analytics or data science presentation decks that are on-brand and chart-driven. Runs a story interview to determine narrative arc and chart types before generating Marp Markdown slides with Python chart code. Use when user wants to create an analytics presentation, DS deck, data story, or insight report and mentions charts, metrics, data, or findings.
---

# Data Slides

## Prerequisites — brand doc required

**Do not proceed without a brand document.** If the user has not shared one, say:

> To generate on-brand slides I need your brand guideline or VI document first. Please share it — paste the text, attach the file, or describe the key rules (colors, fonts, logo usage).

Once received, extract and confirm brand tokens (same as brand-slides skill), then move to the story interview.

## Brand token summary format

```
Brand: <name>
Primary: #XXXXXX   Secondary: #XXXXXX   Accent: #XXXXXX
Background: #XXXXXX   Text: #XXXXXX
Heading font: <name>   Body font: <name>
Tone: <formal / conversational / bold>
Chart style notes: <extracted from Q5 examples, or "none provided">
```

Confirm with user before proceeding.

---

## Story interview (grill-me style)

Ask **one question at a time**. After each answer, provide your recommended interpretation before moving to the next question. Adapt follow-up questions based on prior answers.

**Q1 — Decision**
> What decision does your audience need to make, or what action should they take, after seeing this deck?

*Why it matters: everything — slide count, chart types, level of detail — flows from this.*

**Q2 — The one thing**
> If the audience remembers only one number or finding from this deck, what should it be?

*Why it matters: this becomes the hero slide and the thread that connects all other charts.*

**Q3 — What changed**
> What happened, changed, or was discovered that made this analysis necessary?

*Why it matters: this is the "complication" in the narrative arc — it earns the audience's attention.*

**Q4 — Available data**
> What datasets, metrics, or outputs do you have to work with? List them loosely — tables, model outputs, experiment results, KPI values, anything.

*Why it matters: chart type is constrained by data shape (time series → line, categories → bar, two continuous vars → scatter, etc.)*

**Q5 — Existing examples**
> Do you have any existing charts, screenshots, or past decks you'd like this to match or take inspiration from? If so, please share them.

*Why it matters: existing examples reveal implicit style preferences — gridline density, annotation style, legend placement, whether the user favors minimal or detailed charts — that the brand guide rarely specifies.*

If examples are shared, extract and note:
- Chart library feel (flat / minimal vs detailed / annotated)
- Gridlines: none / light / full
- Annotation style: inline labels vs legend vs both
- Data label placement: on bars / at ends / on hover
- Any recurring layout conventions (e.g. always left-align titles, always show n= in footnote)

Add these as a `Chart style notes` line to the brand token summary and apply them in every generated Python script.

**Q6 — Audience**
> Who is the audience — executive / business stakeholder, cross-functional partner, or technical peer (DS / data engineer)?

*Why it matters: executives want conclusions first with supporting evidence; technical peers want methodology visible.*

**Q7 — Sensitive findings (if needed)**
> Are any findings negative, politically sensitive, or likely to be challenged?

*Why it matters: these need a dedicated "caveats / limitations" slide and careful chart framing.*

**Q8 — Constraints (if needed)**
> Any hard constraints — slide count limit, time to present, required sections from a template?

---

## Step 3 — Slide plan

From the interview answers, produce a slide-by-slide plan. For each slide specify:

```
Slide N — <title>
Type: title | narrative | chart | table | callout | methodology | caveats | CTA
Chart: <chart type> — <why this chart for this data>
Data needed: <which dataset / metric from Q4>
Key message: <one sentence the slide must land>
```

Use the chart selection guide: see [CHART-GUIDE.md](CHART-GUIDE.md).

**Present the plan to the user and get approval before generating slides.**

Narrative arc to follow (adapt as needed):

1. Title
2. Situation / context (1 slide)
3. Complication / what changed (1–2 slides)
4. Hero finding — the one thing (1 slide, large callout number or featured chart)
5. Supporting evidence (2–4 chart slides)
6. Methodology / data quality (1 slide — expand for technical audiences)
7. Caveats / limitations (1 slide if needed)
8. Recommendation / next steps / CTA (1 slide)

---

## Step 4 — Generate slides (Marp Markdown + Python charts)

Output two artifacts:

### A — `slides.md` (Marp Markdown)

Embed brand tokens in CSS. For each chart slide, embed a placeholder image reference and a clearly labeled Python code block immediately below the slide.

````markdown
---

## Conversion Rate by Cohort

**Key finding:** Cohort C outperforms baseline by 2.3×

![chart](charts/conversion_by_cohort.png)

> Source: experiment_results table · n = 48,302 · period: Q1 2026

```python
# charts/conversion_by_cohort.py
import matplotlib.pyplot as plt
import pandas as pd

# Replace with your data
df = pd.DataFrame({
    'Cohort': ['A', 'B', 'C', 'D'],
    'Conversion Rate': [0.12, 0.15, 0.28, 0.11]
})

fig, ax = plt.subplots(figsize=(10, 5))
bars = ax.barh(df['Cohort'], df['Conversion Rate'],
               color=['#ACCENT' if v == df['Conversion Rate'].max() else '#PRIMARY'
                      for v in df['Conversion Rate']])
ax.set_xlabel('Conversion Rate')
ax.axvline(0.12, linestyle='--', color='gray', label='Baseline')
ax.legend()
plt.tight_layout()
plt.savefig('charts/conversion_by_cohort.png', dpi=150)
```
````

Substitute actual brand hex values for `#ACCENT` and `#PRIMARY`.

### B — Delivery instructions

Tell the user:
1. Run each Python script to generate chart PNGs: `python charts/<name>.py`
2. Preview slides: VS Code Marp extension, or `npx @marp-team/marp-cli slides.md --preview`
3. Export: `npx @marp-team/marp-cli slides.md --pdf` or `--pptx`

---

## Guardrails

- Never invent data values — use clearly labeled placeholders (`# Replace with your data`).
- Never choose a pie chart for more than 4 categories — use a ranked horizontal bar instead.
- Callout / big-number slides use a single metric at ≥ 80pt, one sentence of context below.
- Max 5 bullets per text slide; max 10 words per bullet.
- Technical methodology slides go after the main findings, never before.
- Always include a data source / sample size footnote on every chart slide.

See [EXAMPLES.md](EXAMPLES.md) for a full worked example.
