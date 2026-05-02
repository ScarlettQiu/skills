# Chart Selection Guide

## Decision tree

```
What does this slide need to show?
│
├── Change over time → LINE CHART (single series) / MULTI-LINE (multiple series)
│     └── Few time points with comparison → GROUPED BAR
│
├── Compare values across categories
│     ├── ≤ 6 categories, vertical → VERTICAL BAR
│     ├── > 6 categories or long labels → HORIZONTAL BAR (ranked)
│     └── Two groups side-by-side → GROUPED BAR or DUMBBELL
│
├── Part-to-whole / composition
│     ├── ≤ 4 parts → DONUT CHART
│     ├── > 4 parts → STACKED BAR or TREEMAP
│     └── Change in composition over time → STACKED AREA
│
├── Relationship between two continuous variables → SCATTER PLOT
│     └── Third dimension (size) → BUBBLE CHART
│
├── Distribution of a single variable
│     ├── Continuous, large n → HISTOGRAM
│     ├── Continuous, compare groups → BOX PLOT / VIOLIN
│     └── Discrete counts → BAR CHART
│
├── Funnel / conversion steps → FUNNEL CHART
│
├── Correlation matrix / feature importance → HEATMAP
│
├── Geo / regional breakdown → CHOROPLETH MAP
│
└── Single KPI highlight → CALLOUT / BIG NUMBER CARD
```

---

## Chart specs per type

### Line chart
- Use: time series, trend, forecast
- X-axis: time (always)
- Max series on one chart: 4 (more → small multiples)
- Annotate key events (product launch, policy change) with vertical dashed lines
- Python: `ax.plot()` with `matplotlib` or `px.line()` with Plotly

### Horizontal bar (ranked)
- Use: comparing categories, leaderboard, feature importance
- Sort bars by value (descending) unless there's a natural order
- Highlight the top bar with accent color, rest in muted primary
- Python: `ax.barh()`, `ax.invert_yaxis()`

### Scatter plot
- Use: correlation, segmentation, model output vs actual
- Color-encode a third categorical variable if present
- Add a regression line with confidence band for correlation emphasis
- Python: `ax.scatter()` + `np.polyfit()` or `sns.regplot()`

### Heatmap
- Use: correlation matrix, cohort retention, confusion matrix
- Annotate cells with values when n ≤ 10×10
- Diverging palette for correlation (negative → positive), sequential for counts
- Python: `sns.heatmap()`

### Funnel chart
- Use: conversion pipeline, experiment funnel, hiring pipeline
- Label each stage with absolute count AND conversion rate from previous stage
- Python: use horizontal bar with decreasing widths or `plotly.graph_objects.Funnel`

### Box / violin plot
- Use: distribution comparison across groups (A/B test, cohorts, time periods)
- Show individual points (jitter) when n < 200
- Python: `ax.boxplot()` or `sns.violinplot()`

### Callout / big number card
- Use: hero metric, executive summary, north star KPI
- Format: giant number (≥ 80pt) + delta vs comparison period + one-sentence context
- No chart library needed — pure CSS/Marp layout

---

## Common DS use cases → chart mapping

| Use case | Recommended chart |
|---|---|
| A/B test results | Bar chart (means ± CI) or box plot |
| Feature importance | Horizontal ranked bar |
| Model accuracy over training | Line chart |
| Confusion matrix | Heatmap |
| Cohort retention | Heatmap (cohort × period) |
| Funnel / conversion | Funnel chart |
| Forecast vs actuals | Line chart with shaded CI band |
| Segment comparison | Grouped bar or small multiples |
| Correlation matrix | Heatmap with diverging palette |
| Geographic performance | Choropleth |
| Single KPI vs target | Callout card with delta |
| Distribution shift | Overlapping histograms or violin |

---

## Color rules for charts

- **One category highlighted**: accent color for hero bar/line, muted primary for rest
- **Sequential data** (low → high): single-hue gradient from light to brand primary
- **Diverging data** (negative ↔ positive): brand secondary → white → accent
- **Categorical series**: use brand palette in order; never more than 6 distinct colors
- **Never use red/green alone** for good/bad — add pattern or label for accessibility
