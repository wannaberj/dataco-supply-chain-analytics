# Chart Guide: which chart for which question

**Start from the question, never from the chart.** First say what you're trying to show (compare? trend? share? spread?), then pick the chart. A chart's job is to make **one** comparison obvious.

---

## 1. The decision table

| Your question is about… | Use | Why it works | DataCo example | Avoid |
|---|---|---|---|---|
| **Comparing categories** | **Bar chart** (horizontal if labels are long), sorted | Eyes compare lengths from a common baseline very accurately | Late rate by shipping mode | Pie, unsorted bars, 3D bars |
| **Ranking** | **Sorted horizontal bar** (top N) | Order *is* the message | Top 10 products by profit | Tables of 50 rows |
| **Change over time** | **Line chart** | Lines show direction and slope; time runs left to right | Monthly orders 2015–2018 | Bars for long series, pies over time |
| **Few time points, compare periods** | **Column chart** or **slope chart** | Discrete periods, clear before/after | Late rate 2016 vs 2017 by market | A line with only 2 points and no labels |
| **Part of a whole (≤ 3 parts)** | **Pie/donut** (only then) or **100% stacked bar** | Simple shares are fine as slices | Share of orders by customer segment (3) | Pies with 4+ slices or similar-sized slices |
| **Part of a whole (many parts / across groups)** | **Stacked bar** (100% for shares) or **treemap** | Compares compositions side by side | Delivery-status mix by market | Multiple pies side by side |
| **Distribution of one variable** | **Histogram** (shape), **box plot** (compare groups) | Shows centre, spread, skew and outliers, not just an average | Distribution of shipping delay | Showing only the average |
| **Distribution across groups** | **Box plot** or **violin**; **strip/jitter** for few points | Many distributions compared at once | Delay days by shipping mode | Bars of averages (hide the spread) |
| **Relationship between 2 numbers** | **Scatter plot** (+ trend line) | Shows correlation, clusters and outliers | Discount rate vs profit ratio | A line chart (implies time order) |
| **Relationship + a 3rd variable** | **Bubble** (size) or **colour-coded scatter** | Adds a dimension sparingly | Market: sales vs margin, bubble = orders | More than 3 encodings in one chart |
| **Two categories crossed** | **Heatmap** (colour intensity) | Reveals hotspots in a grid | Late rate: mode × market | A clustered bar with 20+ bars |
| **Geography** | **Filled map** (rates) or **bubble map** (volumes) | Location matters to the question | Late rate by order country | Maps when location isn't the point |
| **80/20 concentration** | **Pareto chart** (sorted bars + cumulative % line) | Shows the "vital few" | ABC: products by revenue | A plain bar without the cumulative line |
| **Actual vs target** | **Bullet chart**, **KPI card with delta**, bar + target line | Gap to goal at a glance | On-time % vs 90% target | Gauges/speedometers (lots of ink, little info) |
| **How a total builds up/down** | **Waterfall** | Shows each component's contribution | Gross sales → discounts → profit | Stacked bars for sequential steps |
| **Flow between stages** | **Sankey** or **funnel** | Shows volumes moving through steps | Orders → shipped → on time/late | Sankeys with too many nodes |
| **Exact values for lookup** | **Table** (with conditional formatting) | People need to find specific numbers | Product drill-through detail | Tables as the main "insight" |
| **A single headline number** | **Big number / KPI card** | Fastest possible read | Overall late rate 5x% | A chart for one number |

---

## 2. Quick decision path

```
What do you want the viewer to see?
├── How items COMPARE ............. bar (sorted)  → many items? top-N horizontal bar
├── How something CHANGES over time  line  → few periods? columns / slope chart
├── What something is MADE OF ...... ≤3 parts: pie/100% bar · more: stacked bar / treemap
├── How values are SPREAD .......... histogram (one) · box plot (groups)
├── How two things RELATE .......... scatter (+ colour/size for a 3rd variable)
├── WHERE something happens ........ map (only if location is the point)
├── Which few MATTER MOST .......... Pareto
├── Are we ON TARGET ............... KPI card / bullet / bar + target line
└── How we got FROM A TO B ......... waterfall
```

---

## 3. Making any chart better (in order of impact)

1. **Title = the insight.** "First Class is late 95% of the time because its promise is 1 day" beats "Late Rate by Mode".
2. **Sort** bars by value (unless the categories have a natural order, like months).
3. **Highlight one thing:** one accent colour, everything else grey.
4. **Label directly** (values on the bars, series names at line ends) and drop the legend where you can.
5. **Remove clutter:** heavy gridlines, borders, background colours, unnecessary decimals.
6. **Start bar axes at zero.** Line charts may zoom in, but say so.
7. **Consistent colours across the project:** for example, red = late/bad always, one brand colour for "us", grey for context.
8. **Colour-blind safe:** avoid red/green as the only distinction; use blue/orange, or add labels.

## 4. Charts to avoid, and why

| Avoid | Why | Use instead |
|---|---|---|
| 3D anything | Distorts sizes; the back hides the front | The 2D version |
| Pie with 4+ slices | Humans judge angles poorly | Sorted bar |
| Dual y-axes | Scales can be manipulated to fake correlations | Two charts stacked, or index both to 100 |
| Rainbow colour scales | No natural order; misleading for ranges | Single-hue sequential (light → dark) or diverging (for ± values) |
| Gauges / speedometers | A lot of space for one number | KPI card with delta, bullet chart |
| Stacked lines/areas with many series | Only the bottom series has a flat baseline, so the others are hard to read | Small multiples (one small chart per series) |
| Word clouds | Size ≠ importance; no comparison possible | Sorted bar of counts |

## 5. Exploratory vs. explanatory
- **Exploratory** (for you, in EDA): quick, many charts, defaults are fine; the aim is to *find* the story.
- **Explanatory** (for others, in the dashboard and deck): few charts, polished, one message each; the aim is to *tell* the story.

Most bad business charts are exploratory charts pasted into presentations. Rebuild them.
