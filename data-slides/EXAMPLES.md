# Data Slides — Worked Example

## Scenario

User shares a brand guide:
- Primary `#0F172A`, Secondary `#1E3A5F`, Accent `#38BDF8`
- Heading: Inter Bold, Body: Inter Regular, Tone: clear and data-driven
- Logo: top-left, white version on dark backgrounds

User says: *"I need a deck showing results from our recommendation model experiment for the quarterly business review."*

---

## Story interview transcript

**Q1 — Decision**
> What decision does your audience need to make after this deck?

User: *Whether to roll out the new recommendation model to 100% of users.*

Agent: Got it — this is a go/no-go decision deck. Every chart should support or challenge the rollout case.

**Q2 — The one thing**
> If they remember one number, what should it be?

User: *+18% click-through rate vs the control.*

Agent: That's your hero slide. We'll feature it prominently before the supporting evidence.

**Q3 — What changed**
> What made this analysis necessary?

User: *CTR on recommendations has been flat for 6 months, so we ran a 4-week A/B test of a new collaborative filtering model.*

Agent: Good — the 6-month stagnation is the "complication". We'll open with that trend before revealing the experiment outcome.

**Q4 — Available data**

User: *Weekly CTR time series (52 weeks), experiment results by user segment (mobile/desktop, new/returning), model latency distribution, and a confusion matrix for item relevance.*

Agent: That gives us a line chart (trend), bar chart (segment breakdown), box plot (latency), and a heatmap (confusion matrix).

**Q5 — Audience**

User: *Mixed — VP of Product and two engineering leads.*

Agent: I'll put conclusions first and methodology last. I'll keep one technical slide visible but not lead with it.

**Q6 — Sensitive findings**

User: *Latency is 40ms higher on mobile — that could be a problem.*

Agent: We'll give latency its own honest slide with context (still under 200ms threshold) and a mitigation note.

---

## Slide plan (approved before generation)

```
Slide 1 — Title
Type: title
Key message: New recommendation model — Q1 2026 results

Slide 2 — Six months of flat CTR
Type: chart — LINE CHART
Data: weekly CTR time series
Key message: CTR has been flat since July 2025, motivating this experiment

Slide 3 — +18% CTR (hero)
Type: callout / big number
Key message: The model delivered a statistically significant +18% lift

Slide 4 — Results by segment
Type: chart — GROUPED BAR
Data: experiment results by segment (mobile/desktop × new/returning)
Key message: Lift is consistent across segments; strongest among returning desktop users

Slide 5 — Latency trade-off
Type: chart — BOX PLOT
Data: model latency distribution (treatment vs control)
Key message: Latency is 40ms higher on mobile but remains under the 200ms threshold

Slide 6 — Item relevance quality
Type: chart — HEATMAP (confusion matrix)
Data: confusion matrix for item relevance labels
Key message: Precision improved; false-positive rate held steady

Slide 7 — Methodology
Type: narrative
Key message: 4-week A/B test, 50/50 split, 240k users, two-sided t-test p < 0.01

Slide 8 — Recommendation
Type: CTA
Key message: Roll out to 100% with mobile latency monitoring in place
```

---

## Generated `slides.md` (excerpt — slides 2–4)

```markdown
---
marp: true
theme: default
style: |
  :root {
    --primary: #0F172A;
    --secondary: #1E3A5F;
    --accent: #38BDF8;
    --text: #F8FAFC;
  }
  section {
    background: var(--primary);
    color: var(--text);
    font-family: 'Inter', sans-serif;
    padding: 48px 64px;
  }
  h1, h2 { font-family: 'Inter', sans-serif; font-weight: 700; }
  h2 { color: var(--accent); font-size: 1.4em; }
  .hero-number { font-size: 5em; font-weight: 800; color: var(--accent); line-height: 1; }
  .source { font-size: 0.65em; color: #94A3B8; margin-top: 16px; }
  section.title { background: var(--secondary); }
  section.hero { display: flex; flex-direction: column; justify-content: center; }
paginate: true
---

<!-- _class: title -->

![logo w:120](logo-white.png)

# Recommendation Model Experiment
## Q1 2026 Results · Quarterly Business Review

---

## Six months of flat CTR

![chart w:820](charts/ctr_trend.png)

<p class="source">Source: analytics_events · weekly aggregation · Jul 2025–Mar 2026</p>

```python
# charts/ctr_trend.py
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

# Replace with your actual data
weeks = pd.date_range('2025-07-01', periods=52, freq='W')
ctr = np.random.normal(0.082, 0.003, 52)  # placeholder flat trend

fig, ax = plt.subplots(figsize=(12, 4))
ax.plot(weeks, ctr, color='#0F172A', linewidth=2)
ax.fill_between(weeks, ctr, alpha=0.1, color='#38BDF8')
ax.axvline(pd.Timestamp('2026-02-03'), linestyle='--', color='#38BDF8', label='Experiment start')
ax.set_ylabel('Click-Through Rate')
ax.legend()
ax.set_facecolor('#0F172A')
fig.patch.set_facecolor('#0F172A')
ax.tick_params(colors='#F8FAFC')
ax.yaxis.label.set_color('#F8FAFC')
for spine in ax.spines.values():
    spine.set_edgecolor('#1E3A5F')
plt.tight_layout()
plt.savefig('charts/ctr_trend.png', dpi=150, facecolor='#0F172A')
```

---

<!-- _class: hero -->

<div class="hero-number">+18%</div>

**Click-through rate lift vs control**

Statistically significant · p < 0.01 · n = 240,000 users · 4-week experiment

---

## CTR lift by user segment

![chart w:820](charts/ctr_by_segment.png)

<p class="source">Source: experiment_results · treatment vs control · Feb–Mar 2026</p>

```python
# charts/ctr_by_segment.py
import matplotlib.pyplot as plt
import numpy as np

segments = ['Mobile\nNew', 'Mobile\nReturning', 'Desktop\nNew', 'Desktop\nReturning']
control = [0.071, 0.085, 0.079, 0.091]
treatment = [0.082, 0.099, 0.091, 0.110]

x = np.arange(len(segments))
width = 0.35

fig, ax = plt.subplots(figsize=(11, 5))
ax.bar(x - width/2, control, width, label='Control', color='#1E3A5F')
ax.bar(x + width/2, treatment, width, label='Treatment', color='#38BDF8')
ax.set_xticks(x)
ax.set_xticklabels(segments)
ax.set_ylabel('Click-Through Rate')
ax.legend()
ax.set_facecolor('#0F172A')
fig.patch.set_facecolor('#0F172A')
ax.tick_params(colors='#F8FAFC')
ax.yaxis.label.set_color('#F8FAFC')
for spine in ax.spines.values():
    spine.set_edgecolor('#1E3A5F')
plt.tight_layout()
plt.savefig('charts/ctr_by_segment.png', dpi=150, facecolor='#0F172A')
```
```

---

## Render instructions

```bash
# 1. Generate all charts
python charts/ctr_trend.py
python charts/ctr_by_segment.py
# ... repeat for each chart script

# 2. Preview
npx @marp-team/marp-cli slides.md --preview

# 3. Export
npx @marp-team/marp-cli slides.md --pdf -o reco-model-qbr.pdf
npx @marp-team/marp-cli slides.md --pptx -o reco-model-qbr.pptx
```
