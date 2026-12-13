# Weekly Schedule: Sun 13 Dec 2026 → Sun 31 Jan 2027

**Pace:** about 4 hrs on weekdays and 5 hrs on weekend days, roughly **28–30 hrs/week**.
**Hours are a budget, not a target.** They include reading, doing, fixing problems, the learning log and the commit. **Finish early? Start the next day's task.** Running over? Note what slowed you down; that's useful learning too.
**Each session:** read the guide sections (30–45 min) → do the work → write 3 lines in `docs/learning_log.md` (what I did / what confused me / what I'll explain tomorrow) → **commit + push**.
**Each Sunday:** review with Claude. Paste your work and ask *"Review this against CHECKLIST.md: what would a senior analyst criticise?"*

> If you fall behind: **cut depth, never cut the review day or the commits.** The stretch tasks marked ➕ are optional.

---

## Week 1 · 13–20 Dec · SQL I: setup, loading, modelling
| Day | Hrs | Tasks | Read | Commit |
|---|---|---|---|---|
| **Sun 13 (today)** | 2.5 | Install Git (15 min) + Python 3.12 and requirements (30 min); read Git concepts (20 min); create repo, `.gitignore`, first push (35 min); download dataset (10 min); read the data dictionary, all 53 columns, noting questions (45 min) | GITHUB_GUIDE 0–5, README | `Initial commit: brief, requirements, guides, gitignore` |
| Mon 14 | 4 | Write `00_create_db.sql`; enable `local_infile`; write `01_staging_load.sql` and load the CSV. **Ask Claude for the load-check queries** | SQL-1, SQL-2 | `Add database creation script` · `Load raw DataCo CSV into staging` |
| Tue 15 | 4 | Profile staging: distinct counts, NULL/empty counts, value lists for categorical columns. Spot duplicates and masked columns | SQL-5, SQL-6 | `Add staging profiling queries` |
| Wed 16 | 4 | Design the star schema on paper → dbdiagram.io → `docs/erd.png`. Write `02_schema.sql` | SQL-3 | `Design star schema` |
| Thu 17 | 4 | `03_transform.sql`: populate the dimensions, then the fact table; convert types and dates | SQL-4 | `Populate star schema from staging` |
| Fri 18 | 4 | Reconcile (row counts, sum of sales). `04_quality.sql` + `docs/data_quality_report.md` | SQL-5 | `Add data-quality checks and report` |
| Sat 19 | 5 | **Extra SQL practice** (the day gained by starting early): 20 questions Claude sets on your staging table, timed, from memory. ➕ Start week 2's question list | SQL-6, SQL-7 | `Add SQL practice set` |
| Sun 20 | 5 | **Review day.** Rework from feedback. Tick CHECKLIST SQL boxes 1–3 | CHECKLIST | `Address week-1 review feedback` |

## Week 2 · 21–27 Dec · SQL II: answering business questions
| Day | Hrs | Tasks | Read | Commit |
|---|---|---|---|---|
| Mon 21 | 4 | Write all 25 questions + metric definitions (no SQL yet). Q1–5: service (late rate by mode, market, region) | SQL-12, SQL-6 | `KPI Q1-5: service level` |
| Tue 22 | 4 | JOIN drills; Q6–10: money (sales, margin, discount, fraud/cancelled exposure); anti-join question | SQL-7 | `KPI Q6-10: revenue and margin` |
| Wed 23 | 4 | CTEs; Q11–15: segments vs company average; product questions | SQL-8 | `KPI Q11-15: segment comparisons` |
| Thu 24 | 4 | **Window functions** day: top-N per group, LAG MoM, running totals, Pareto cumulative % | SQL-9 | `KPI Q16-20: rankings, MoM, Pareto` |
| Fri 25 | 2 | 🎄 Light day: practise 5 window-function puzzles from memory | SQL-9 | — |
| Sat 26 | 5 | Q21–25: date and time trends; `vw_order_lines_enriched`; index + EXPLAIN experiment | SQL-10, SQL-11 | `KPI Q21-25 + enriched view + indexes` |
| Sun 27 | 5 | **Review day.** Mock SQL interview: ask Claude for 10 timed questions on DataCo | CHECKLIST | `Address week-2 review feedback` |

## Week 3 · 28 Dec–3 Jan · Python: pandas, cleaning, EDA, charts
| Day | Hrs | Tasks | Read | Commit |
|---|---|---|---|---|
| Mon 28 | 4 | `.venv`, `.env`, `00_setup_check.ipynb` (connection + row count). Verify `git grep password` is clean | PY-1, PY-2 | `Add Python-MySQL connection check` |
| Tue 29 | 4 | pandas core: reproduce 3 SQL KPIs and match the numbers | PY-3 | `pandas KPI reproduction` |
| Wed 30 | 4 | EDA part 1: univariate; cleaning decision log | PY-4, PY-6, ST-1 | `EDA: univariate profile and cleaning log` |
| Thu 31 | 4 | EDA part 2: everything vs late delivery (bivariate, segmented) | PY-6, CHART_GUIDE | `EDA: late-delivery drivers` |
| Fri 1 | 2 | 🎆 Light day: read CHART_GUIDE fully; redo 2 EDA charts better | CHART_GUIDE | `Improve EDA charts` |
| Sat 2 | 5 | EDA part 3: time series (monthly, seasonality, incomplete months); profit and discount views | PY-5 | `EDA: time trends and profitability` |
| Sun 3 | 5 | Publication chart; `src/helpers.py`; top-5 findings + hypotheses. **Review day** | PY-7, PY-8 | `EDA findings summary + helpers module` |

## Week 4 · 4–10 Jan · Statistics + Supply Chain metrics
| Day | Hrs | Tasks | Read | Commit |
|---|---|---|---|---|
| Mon 4 | 4 | Distributions, CLT, CIs; CI of late rate per market | ST-1–ST-3 | `Stats: distributions and confidence intervals` |
| Tue 5 | 4 | Hypothesis-testing logic; tests 1–2 (chi-square mode × late; ANOVA/Kruskal delay × market) | ST-4, ST-5 | `Stats: chi-square and ANOVA tests` |
| Wed 6 | 4 | Tests 3–4 + effect sizes; Simpson's-paradox hunt; logistic regression odds ratios | ST-6–ST-8 | `Stats: effect sizes, confounding, logistic regression` |
| Thu 7 | 4 | SC metrics: on-time % vs target; delay distribution P50/P90 by mode; promise vs performance | SC-1–SC-3, SC-8 | `SC metrics: service level and lead-time variability` |
| Fri 8 | 4 | ABC (revenue + profit), Pareto chart, ABC × XYZ matrix | SC-4 | `SC metrics: ABC-XYZ classification` |
| Sat 9 | 5 | EOQ, safety stock, ROP for 5 A-items; profit waterfall; A/B pilot design (1 page) | SC-5, SC-7, ST-9 | `SC metrics: inventory policy and profit bridge` |
| Sun 10 | 5 | **Review day.** Update your CV with the project (draft bullets) and prepare LinkedIn | CHECKLIST | `Address week-4 review feedback` |

## Week 5 · 11–17 Jan · Power BI 📨 *start applying this week*
**From now on:** first 45 min of each day = job search (5 targeted applications/day, tailored CV bullets).

| Day | Hrs | Tasks | Read | Commit |
|---|---|---|---|---|
| Mon 11 | 4 | Install Power BI Desktop; connect to MySQL views; Power Query cleanup | PBI-1, PBI-2 | `Power BI: data connection and Power Query` |
| Tue 12 | 4 | Model: relationships, Date table; first 4 measures | PBI-3, PBI-4 | `Power BI: star model and core measures` |
| Wed 13 | 4 | DAX deep dive: CALCULATE, % of total, YoY, vs target | PBI-4 | `Power BI: advanced DAX measures` |
| Thu 14 | 4 | Page 1: Executive overview (sketch on paper first) | PBI-6, CHART_GUIDE | `Dashboard page 1: executive overview` |
| Fri 15 | 4 | Page 2: Delivery performance (heatmap, map, delay distribution) | PBI-5 | `Dashboard page 2: delivery performance` |
| Sat 16 | 5 | Page 3: Product & profit + drill-through + tooltip page; 5-second test with a friend | PBI-5, PBI-6 | `Dashboard page 3 + drill-through` |
| Sun 17 | 5 | **Review day.** Screenshots + PDF export + 2-min video. ➕ Rebuild page 1 in Tableau Public | PBI-7 | `Dashboard screenshots and PDF` |

## Week 6 · 18–24 Jan · Machine Learning
| Day | Hrs | Tasks | Read | Commit |
|---|---|---|---|---|
| Mon 18 | 4 | Framing spec + **leakage audit table**; baselines | ML-1, ML-2, ML-4, ML-5 | `ML: problem framing, leakage audit, baselines` |
| Tue 19 | 4 | Features + `Pipeline`; logistic regression with CV; time-based split | ML-3, ML-6 | `ML: pipeline and logistic regression` |
| Wed 20 | 4 | Random forest + XGBoost; comparison table; light tuning | ML-7, ML-9 | `ML: tree models comparison` |
| Thu 21 | 4 | Metrics, cost table, threshold choice, value per 1,000 orders | ML-8 | `ML: cost-based threshold selection` |
| Fri 22 | 4 | SHAP explanations; plain-English write-up | ML-10, ML-12 | `ML: SHAP explainability` |
| Sat 23 | 5 | Forecasting: seasonal naive vs ETS; backtest; 3-month forecast; WAPE and bias | ML-11, SC-6 | `Forecast: baseline vs ETS with backtest` |
| Sun 24 | 5 | **Review day.** Mock ML interview with Claude (leakage, metrics, overfitting) | CHECKLIST | `Address week-6 review feedback` |

## Week 7 · 25–31 Jan · Storytelling, deck, portfolio
| Day | Hrs | Tasks | Read | Commit |
|---|---|---|---|---|
| Mon 25 | 4 | One-sentence answer; SCR storyline; 10 action titles (titles-only test) | PPT-1–PPT-3 | `Deck: storyline and action titles` |
| Tue 26 | 4 | Final explanatory charts (rebuilt, highlighted, insight titles) | PPT-5, CHART_GUIDE | `Deck: final charts` |
| Wed 27 | 4 | AI draft in Gamma/Canva → replace with real charts → manual design pass | PPT-4, PPT-6 | `Deck: first full draft` |
| Thu 28 | 4 | Claude critique of slide screenshots; fix; check every number; recommendations slide with impact | PPT-3, PPT-4 | `Deck: reviewed and number-checked` |
| Fri 29 | 4 | Rewrite README as a case study; repo topics, pin; run all GITHUB_GUIDE Part 8 checks | GITHUB_GUIDE 8, 10 | `Portfolio README case study` |
| Sat 30 | 5 | Record a 5-min deck run-through; LinkedIn post with 1 chart + repo link; final CV update | PPT-7 | `Add final deck PDF` |
| Sun 31 | 5 | **Final review:** go through every CHECKLIST box honestly; list gaps for February; celebrate 🎉 | CHECKLIST | `Final checklist self-assessment` |

---

## After 31 January
- Keep applying. In interviews, walk through **one** decision from each skill ("I chose a Mann-Whitney test because delays are skewed").
- Close the gaps from your final checklist with small, focused exercises.
- Next portfolio idea: an **Indian-context** supply chain project, reusing every skill you built here.
