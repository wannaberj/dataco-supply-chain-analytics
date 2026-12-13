# Practitioner Checklist: "Can I do this without a tutorial?"

**Rule:** tick a box only when you've done the **Prove it** task *without looking anything up* (documentation for exact syntax is fine; tutorials and copied solutions are not), and can explain the **why** in 60 seconds. Topic codes (SQL-9, ST-5…) point to `LEARNING_GUIDE.md`.

**Self-rating per skill:**
- **1 Aware:** I know what it is.
- **2 Guided:** I can do it while following a tutorial.
- **3 Practitioner:** I can do it alone on new data and explain when to use it. ← *the target for every skill by 31 Jan*
- **4 Advisor:** I can judge others' work and pick between approaches.

---

## SQL (target: 3)
- [ ] **Model a flat file** (SQL-3). *Prove it:* `02_schema.sql` + ERD; explain the grain and why each column sits in its table.
- [ ] **Load and verify messy CSVs** (SQL-2). *Prove it:* `01_staging_load.sql` runs end to end, and row counts reconcile.
- [ ] **Data-quality checks** (SQL-5). *Prove it:* `04_quality.sql` + report with ≥ 8 checks and a decision for each.
- [ ] **Right JOIN, no fan-out** (SQL-7). *Prove it:* explain a case where a join changed the row count, and fix it.
- [ ] **Conditional aggregation** (SQL-6). *Prove it:* a late rate by 2 dimensions in a single query.
- [ ] **CTEs for multi-step logic** (SQL-8). *Prove it:* segments above the company average, using a CTE.
- [ ] **Window functions** (SQL-9). *Prove it:* top-3 per group, MoM % with `LAG`, cumulative % for Pareto, each written from memory.
- [ ] **Dates** (SQL-10). *Prove it:* a monthly trend that correctly handles years and the incomplete last month.
- [ ] **Views and indexes** (SQL-11). *Prove it:* an enriched view used by Power BI; EXPLAIN before and after an index.
- [ ] **Metric definition** (SQL-12). *Prove it:* 25 KPI questions, each with a written definition (numerator, denominator, filters).

**Interview questions to practise:** WHERE vs HAVING · RANK vs DENSE_RANK vs ROW_NUMBER · LEFT JOIN that returns more rows than the left table, why? · second-highest value per group · running total · delete duplicates keeping one · what is an index and when it hurts.

## Python (target: 3)
- [ ] **Safe connection** (PY-1, PY-2). *Prove it:* `00_setup_check.ipynb` reads the password from `.env`; `git grep password` shows no secrets.
- [ ] **pandas core** (PY-3). *Prove it:* reproduce 3 SQL KPIs in pandas with identical numbers.
- [ ] **Cleaning with reasons** (PY-4). *Prove it:* a decision log for missing values, duplicates and outliers.
- [ ] **Time series** (PY-5). *Prove it:* a monthly resample + rolling average chart.
- [ ] **Structured EDA** (PY-6). *Prove it:* `01_eda.ipynb` with Question → Chart → Finding → So what, plus a top-5 findings summary.
- [ ] **Publication chart** (PY-7). *Prove it:* one polished chart with an insight title, highlight colour and labelled axes.
- [ ] **Reusable code** (PY-8). *Prove it:* `src/helpers.py` imported by ≥ 2 notebooks; notebooks pass Restart → Run All.

**Interview questions:** `loc` vs `iloc` · merge vs join vs concat · how you handle missing data · apply vs vectorisation · how you'd find duplicates.

## Statistics (target: 3)
- [ ] **Describe a distribution** (ST-1). *Prove it:* explain why the median ≠ the mean for DataCo sales, with a histogram.
- [ ] **Confidence intervals** (ST-3). *Prove it:* CIs of the late rate per market; explain why small markets have wide CIs.
- [ ] **Choose the right test** (ST-5). *Prove it:* 4 tests in `02_stats.ipynb`, each with H0, the reason for the test, the result and a plain-English conclusion.
- [ ] **Effect size** (ST-6). *Prove it:* every test also reports effect size + business impact.
- [ ] **Correlation ≠ causation** (ST-7). *Prove it:* one relationship that changes after segmentation, explained.
- [ ] **Regression interpretation** (ST-8). *Prove it:* 2 odds ratios from logistic regression, explained to a non-analyst.
- [ ] **A/B test design** (ST-9). *Prove it:* a one-page pilot design with metric, sample size, duration and success threshold.

**Interview questions:** what a p-value is (and isn't) · Type I vs II errors · when to use a t-test vs chi-square · how big a sample you need · how you'd test whether a new carrier is better.

## Supply chain analytics (target: 3)
- [ ] **Service metrics** (SC-2). *Prove it:* on-time % by mode, market and month vs target; explain why true OTIF isn't possible with this data.
- [ ] **Lead-time variability** (SC-3). *Prove it:* a delay distribution by mode with P50/P90; name the least predictable mode.
- [ ] **ABC/XYZ** (SC-4). *Prove it:* ABC on revenue *and* profit + a Pareto chart + the ABC × XYZ matrix with a policy per cell.
- [ ] **Inventory formulas** (SC-5). *Prove it:* EOQ, safety stock and reorder point for 5 A-items with stated assumptions; explain the service-level trade-off.
- [ ] **Forecast accuracy** (SC-6). *Prove it:* WAPE and bias vs a naive baseline.
- [ ] **Profit and discount leakage** (SC-7). *Prove it:* a waterfall/bridge from sales → discount → profit by market.
- [ ] **Promise vs performance** (SC-8). *Prove it:* show whether lateness comes from slow execution or unrealistic promises, by mode.

**Interview questions:** OTIF vs fill rate · why lead-time variability matters more than the average · ABC analysis and what you'd do with each class · bullwhip effect · safety stock formula intuition · how you'd reduce late deliveries.

## Power BI (target: 3)
- [ ] **Star model** (PBI-3). *Prove it:* a model view screenshot: single-direction 1:* relationships and a marked Date table.
- [ ] **Where to transform** (PBI-2). *Prove it:* explain why each transformation sits in SQL, Power Query or DAX.
- [ ] **DAX measures** (PBI-4). *Prove it:* ≥ 7 measures including `CALCULATE`, `DIVIDE`, % of total with `ALL`, and YoY.
- [ ] **Interactivity** (PBI-5). *Prove it:* a working drill-through page + a tooltip page + slicers synced across pages.
- [ ] **Design** (PBI-6). *Prove it:* a 3-page dashboard that passes the 5-second test with a friend who's never seen it.

**Interview questions:** measure vs calculated column · what is filter context · what CALCULATE does · star vs snowflake · how you'd speed up a slow report.

## Machine learning (target: 3 for classification, 2–3 for forecasting)
- [ ] **Framing** (ML-1, ML-2). *Prove it:* a one-paragraph spec: user, timing, action, success metric.
- [ ] **Leakage audit** (ML-4). *Prove it:* a column table "known at order time? Y/N" with the reasons.
- [ ] **Baseline first** (ML-5). *Prove it:* majority-class and rule-based baselines reported first.
- [ ] **Pipeline + CV** (ML-3, ML-6). *Prove it:* a scikit-learn `Pipeline` with encoding, cross-validated, plus a time-based test.
- [ ] **Model comparison** (ML-7). *Prove it:* logistic vs random forest vs XGBoost in one comparison table.
- [ ] **Cost-based threshold** (ML-8). *Prove it:* a cost table and the chosen threshold with the expected value per 1,000 orders.
- [ ] **Explainability** (ML-10). *Prove it:* a SHAP summary + 2 single-order explanations in plain English.
- [ ] **Forecast with backtest** (ML-11). *Prove it:* seasonal naive vs ETS on the last 3–6 months, with WAPE.

**Interview questions:** precision vs recall, and when each matters · what is overfitting and how to detect it · what data leakage is, with an example · why not just use accuracy · random forest vs gradient boosting.

## Charts (target: 3)
- [ ] *Prove it:* for 10 business questions, name the chart **and** the reason without looking at `CHART_GUIDE.md`.
- [ ] *Prove it:* take one cluttered default chart and improve it (before/after images in the repo).

## Storytelling & AI-assisted PPT (target: 3)
- [ ] **One-sentence answer** (PPT-1). *Prove it:* written at the top of your deck outline.
- [ ] **SCR structure + action titles** (PPT-2, PPT-3). *Prove it:* the 10 titles alone tell the story (a friend can summarise it from titles only).
- [ ] **Design principles** (PPT-4, PPT-5). *Prove it:* one accent colour, aligned grid, no slide with more than ~40 words.
- [ ] **AI workflow** (PPT-6). *Prove it:* a draft made in Gamma or Canva, then a final version you fixed; keep both and note what you changed and why.
- [ ] **Presenting:** *Prove it:* a 5-minute recorded run-through; answer 3 tough questions a friend or Claude asks.

## Git & portfolio
- [ ] Repo has ≥ 25 meaningful commits spread over the 7 weeks.
- [ ] All 7 checks in `GITHUB_GUIDE.md` Part 8 pass.
- [ ] README rewritten as a case study with charts, findings and how to reproduce.
- [ ] Repo pinned on your profile and linked on your CV and LinkedIn.
