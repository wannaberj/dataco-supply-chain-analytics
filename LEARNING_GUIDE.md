# Learning Guide: the What, Why and When of every skill

**How to use this guide.** Every topic has the same six parts:

- **What:** a plain definition.
- **Why:** the problem it was invented to solve. If you know the problem, you can rebuild the tool in your head.
- **When:** the situations where it's the right choice.
- **When NOT:** where people misuse it. *This is the part that makes you a practitioner.*
- **On DataCo:** where it appears in your project.
- **Exercise:** what you build. Do it yourself, then ask Claude to review.

Read a topic → do the exercise → explain it out loud in 60 seconds as if to an interviewer. If you can't explain the *why* and *when*, re-read before moving on.

**Contents**
1. [SQL](#module-1--sql) · 2. [Python](#module-2--python) · 3. [Statistics](#module-3--statistics) · 4. [Supply Chain Analytics](#module-4--supply-chain-analytics) · 5. [Power BI](#module-5--power-bi) · 6. [Machine Learning](#module-6--machine-learning) · 7. [Storytelling & AI-assisted PPT](#module-7--storytelling--ai-assisted-presentations)

---

# Module 1: SQL

> **Big picture.** SQL is how you *ask questions of data where it lives*. Companies keep their data in databases, not CSVs, so SQL is the first filter in nearly every analyst interview. Python and Power BI often *start* with a SQL query.

### SQL-1 · Databases, schemas and data types
- **What:** A *database* (in MySQL also called a *schema*) is a named container for tables. Each column has a *data type* (INT, DECIMAL, VARCHAR, DATE, DATETIME…), and the database also has a *character set* (how text is encoded).
- **Why:** Types make the database reject garbage (a date column can't hold "abc"), store data compactly and compare correctly (`'10' < '9'` as text but `10 > 9` as numbers). Separate databases keep projects isolated.
- **When:** Always choose the *narrowest correct* type: `INT` for ids and counts, `DECIMAL(10,2)` for money, `DATE`/`DATETIME` for dates, `VARCHAR(n)` for short text, `TINYINT(1)` for 0/1 flags.
- **When NOT:** Don't use `FLOAT`/`DOUBLE` for money (rounding errors: 0.1 + 0.2 ≠ 0.3). Don't store dates as text in final tables. Staging tables (SQL-2) are the one exception.
- **Syntax you need:** `CREATE DATABASE IF NOT EXISTS name CHARACTER SET utf8mb4;` then `USE name;`. Look up why `utf8mb4` (and not MySQL's old `utf8`) is the correct modern choice.
- **On DataCo:** you'll create a `dataco` database.
- **Exercise → `sql/00_create_db.sql`:** Write a script that creates the database safely (it must not error if run twice), selects it, and proves it exists. Add a comment block at the top: what the script does and when to run it.

### SQL-2 · Staging tables and loading CSVs
- **What:** A *staging table* is a landing zone with one column per CSV column, everything stored as text and no constraints. You load raw data there first, then clean it into proper tables with SQL.
- **Why:** Real files are messy. If you load straight into typed tables, one bad date kills the whole import and you can't see *why*. Landing raw first makes problems visible and the cleaning repeatable. This is the **ELT** pattern (Extract → Load → Transform) used by modern data teams.
- **When:** Any time you ingest a file you didn't create.
- **When NOT:** When data already arrives typed and clean from another database. Then you query it directly.
- **Syntax you need:** `LOAD DATA LOCAL INFILE 'path' INTO TABLE t` plus these clauses. Learn what each does:
  - `CHARACTER SET latin1`: **the DataCo file is latin-1, not UTF-8.** Without this, names with accents turn into garbage or the load fails.
  - `FIELDS TERMINATED BY ',' OPTIONALLY ENCLOSED BY '"'`: how columns are separated and quoted.
  - `LINES TERMINATED BY '\n'` and `IGNORE 1 LINES`: row endings, and skipping the header.
  - Optional: a column list ending in a variable such as `@last_col` with `SET last_col = TRIM(TRAILING '\r' FROM @last_col)`. Windows files often end lines with `\r\n`, which leaves an invisible `\r` stuck on the last column.
  - Use forward slashes in Windows paths: `'C:/Users/.../DataCoSupplyChainDataset.csv'`.
- **The `local_infile` trap:** MySQL blocks `LOAD DATA LOCAL` by default for security. You need `SET GLOBAL local_infile = 1;` (as root) **and**, in Workbench, connection settings → Advanced → Others: `OPT_LOCAL_INFILE=1`. Understand *why* it's off by default: a malicious server could otherwise read files from your machine.
- **On DataCo:** the CSV has **53 columns**. Open `DescriptionDataCoSupplyChain.csv` and the header row, and give each a snake_case name (`Days for shipping (real)` → `days_for_shipping_real`).
- **Exercise → `sql/01_staging_load.sql`:** Create `stg_dataco` (53 VARCHAR/TEXT columns, in the same order as the CSV), load the file, then write verification queries: row count, a 5-row preview, `SHOW WARNINGS`, and a `GROUP BY` on the last column to prove no `\r` survived. **Then ask Claude for the load-check queries and compare.**

### SQL-3 · Normalisation vs. star schema
- **What:** *Normalisation* splits data into many tables so each fact is stored once (customers in one table, products in another). A **star schema** is the analytics version: one central **fact table** of events/measurements (order lines: quantity, sales, profit, days) surrounded by **dimension tables** describing them (who, what, where, when, how).
- **Why:** A flat file repeats the customer's city on every one of their orders. That wastes space and causes contradictions when one copy gets updated and another doesn't. Star schemas are what Power BI and Tableau are *designed* for: filters flow from dimensions to facts.
- **Key ideas:**
  - **Grain:** what one fact row represents. *Decide this first.* For DataCo it's **one order item** (one product line within an order).
  - **Primary key (PK):** a unique id per row. **Foreign key (FK):** a fact column pointing to a dimension's PK.
  - **Measures** (numbers you sum or average) go in facts. **Attributes** (things you filter or group by) go in dimensions.
- **When:** Analytics and BI models: star schema. Transactional apps (a shop's checkout system): normalised (3NF).
- **When NOT:** Don't over-normalise for analytics (snowflaking category → department → … adds joins for little gain), and don't keep the flat file for BI.
- **On DataCo:** candidate tables are `fact_order_items`, `dim_customer`, `dim_product` (with category and department), `dim_geography` (order city/state/country/region/market), `dim_shipping_mode`, `dim_date`.
- **Exercise → `sql/02_schema.sql`:** Draw the schema first (pen and paper or the free tool dbdiagram.io), save the image to `docs/erd.png`, then write `CREATE TABLE` statements with PKs, FKs and proper types. Be ready to answer: *"Why is order date a dimension but sales a measure?"*

### SQL-4 · Type conversion and transformation
- **What:** Turning staging text into typed columns: `STR_TO_DATE(text, format)`, `CAST(x AS DECIMAL(10,2))`, `NULLIF(x, '')`, `TRIM`, `UPPER`.
- **Why:** Analytics needs real dates (for month grouping) and real numbers (for sums).
- **When:** In the transform step, once, so every downstream query benefits.
- **When NOT:** Don't convert inside every analysis query. That's slow and inconsistent.
- **On DataCo:** dates look like `1/31/2018 22:56` → format `'%c/%e/%Y %H:%i'` (look up what `%c` and `%e` mean versus `%m` and `%d`). Empty strings should become `NULL` (`NULLIF(col,'')`) before casting.
- **Exercise → `sql/03_transform.sql`:** `INSERT INTO dim_… SELECT DISTINCT …` for each dimension, then the fact table. Reconcile: the fact row count must equal staging, and `SUM(sales)` must match staging's sum.

### SQL-5 · Data-quality checks
- **What:** Queries that prove data is fit for use. They cover **completeness** (NULLs), **uniqueness** (duplicates), **validity** (values in an allowed range or set), **consistency** (two columns that should agree) and **referential integrity** (every FK has a match).
- **Why:** "Garbage in, garbage out." An analyst who finds data issues *before* presenting is trusted; one who doesn't is not.
- **When:** After every load, and before any analysis you'll present.
- **When NOT:** Don't silently "fix" data. Document each issue, your decision and its impact.
- **On DataCo:** find for yourself which columns are (a) duplicates of other columns, (b) masked/useless PII, (c) almost entirely empty, (d) negative or suspicious values (profit can legitimately be negative, but can quantity?).
- **Exercise → `sql/04_quality.sql` + `docs/data_quality_report.md`:** a table of *check → result → decision → impact*.

### SQL-6 · Filtering and aggregation
- **What:** `WHERE` filters rows *before* grouping. `GROUP BY` collapses rows into groups. Aggregates (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) summarise each group. `HAVING` filters groups *after* aggregation.
- **Why:** Almost every business question is "a number, per something, for some subset".
- **Key patterns:**
  - `COUNT(*)` vs `COUNT(col)` (ignores NULLs) vs `COUNT(DISTINCT col)`.
  - **Conditional aggregation:** `AVG(CASE WHEN delivery_status='Late delivery' THEN 1 ELSE 0 END)` gives a *rate* in one pass. This is the most useful SQL trick for KPIs.
  - Ratio of sums ≠ average of ratios: `SUM(profit)/SUM(sales)` is the true margin, while `AVG(profit_ratio)` weights a $1 order the same as a $1,000 one.
- **When NOT:** Don't put aggregate conditions in `WHERE` (error), and don't use `HAVING` for row filters (slow and confusing).
- **Exercise:** late-delivery rate by shipping mode; total sales and true margin by market.

### SQL-7 · JOINs
- **What:** Combining tables on matching keys. `INNER` keeps only matches. `LEFT` keeps all rows from the left table, with NULLs where there's no match. `RIGHT` is the mirror. `FULL` isn't supported in MySQL (emulate it with `UNION`). `CROSS` gives every combination.
- **Why:** A star schema splits data apart; joins put it back together for each question.
- **When:** `INNER` when you only care about matched records. `LEFT` when the left side must be complete ("all products, *including* those never ordered"). **Anti-join** (`LEFT JOIN … WHERE right.id IS NULL`) finds things that are *missing*.
- **When NOT / traps:** **Fan-out:** joining on a non-unique key multiplies rows and inflates sums. *Always compare row counts before and after a join.* And filtering the right table in `WHERE` silently turns a LEFT JOIN into an INNER JOIN. Put that condition in `ON` instead.
- **Exercise:** sales by department name (fact → product → department); find customers with no orders after 2017 (anti-join).

### SQL-8 · Subqueries and CTEs
- **What:** A *subquery* is a query inside another. A **CTE** (`WITH name AS (…)`) is a named temporary result you can reference like a table.
- **Why:** Complex questions are multi-step ("compute each market's rate, *then* compare it to the global rate"). CTEs make each step readable and testable.
- **When:** Prefer CTEs for anything multi-step; you read them top to bottom like a recipe. Use a scalar subquery for a single value (`WHERE sales > (SELECT AVG(sales) …)`).
- **When NOT:** Don't nest subqueries three deep. Don't use a correlated subquery (one that re-runs per row) when a JOIN or window function can do it once.
- **Exercise:** markets whose late rate exceeds the company average, using a CTE.

### SQL-9 · Window functions ⭐ (most-tested in interviews)
- **What:** Calculations *across related rows* that **keep every row**, unlike GROUP BY which collapses them. Syntax: `FUNC() OVER (PARTITION BY … ORDER BY … [frame])`.
- **Why:** Questions like "rank within group", "compare to last month" or "running total" are painful with GROUP BY and easy with windows.
- **The toolkit:**
  | Function | Use for |
  |---|---|
  | `ROW_NUMBER()` | Unique numbering; dedupe; top-N per group |
  | `RANK()` / `DENSE_RANK()` | Rankings with ties (learn the difference) |
  | `LAG()` / `LEAD()` | Previous/next row: MoM growth, time between orders |
  | `SUM() OVER (ORDER BY …)` | Running totals, cumulative % (Pareto!) |
  | `AVG() OVER (… ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)` | Moving averages |
  | `NTILE(n)` | Buckets (quartiles, deciles) |
  | `SUM(x) OVER (PARTITION BY g)` | Share-of-group: row ÷ group total |
- **When:** Rankings, period comparisons, cumulative metrics, percent-of-total.
- **When NOT:** Plain totals per group: just GROUP BY. Note that you can't filter on a window result in `WHERE` (it's computed later); wrap it in a CTE.
- **Exercise:** top 3 products by revenue in each market; monthly sales with MoM % change; cumulative revenue share per product (the base of ABC analysis).

### SQL-10 · Dates and time series
- **What:** `YEAR()`, `MONTH()`, `DATE_FORMAT(d,'%Y-%m')`, `DATEDIFF()`, `TIMESTAMPDIFF()`, `DATE_ADD()`, `WEEKDAY()`.
- **Why:** Supply chains run on time: lead times, monthly demand, seasonality.
- **When NOT:** Don't group by `MONTH()` alone; January 2016 and January 2017 merge. Group by year **and** month.
- **Data trap:** check whether the last months of the data are *complete* before trending them. A partial last month looks like a collapse in demand.
- **Exercise:** monthly order volume; actual vs scheduled shipping days by month.

### SQL-11 · Views, indexes and EXPLAIN
- **What:** A **view** is a saved query used like a table. An **index** is a lookup structure that speeds up filtering and joining on a column. **EXPLAIN** shows how MySQL plans to run a query.
- **Why:** Views give one agreed definition of a metric. Indexes turn full-table scans into fast lookups.
- **When:** Views for logic reused by Power BI or Python (`vw_order_lines_enriched`). Indexes on FK columns and frequent filters (dates).
- **When NOT:** Don't index every column: indexes slow down inserts and use space. Low-variety columns (a 0/1 flag) rarely benefit.
- **Exercise:** create the enriched view; run EXPLAIN on a join before and after adding an index on the FK, and note the change.

### SQL-12 · From vague question to precise metric
- **What:** Turning "are we late a lot?" into a definition: *late rate = order items with delivery_status = 'Late delivery' ÷ all **shipped** order items (excluding cancelled), per month.*
- **Why:** Half of analyst disagreements are really two people using different definitions. Defining the numerator, denominator, filters, grain and time window *before* querying is the real skill.
- **Exercise → `sql/05_kpis.sql`:** 25 business questions. Write each question as a comment with its metric definition, then the query, then a one-line answer. Suggested set: 8 on service (late rate cuts), 7 on money (revenue, profit, margin, discount leakage, fraud/cancellation exposure), 5 on product (top/bottom, Pareto), 5 on time (trends, MoM, seasonality).

---

# Module 2: Python

> **Big picture.** SQL is great for *getting and aggregating* data. Python is where you *explore, test, model and visualise* flexibly. The practitioner rule: **do heavy filtering and aggregation in SQL, then do statistics, ML and custom charts in Python.**

### PY-1 · Environment, notebooks vs. scripts, secrets
- **What:** A *virtual environment* (`python -m venv .venv`) is an isolated set of packages for one project. *Notebooks* (`.ipynb`) mix code, output and text. *Scripts* (`.py`) run top to bottom. A `.env` file holds secrets (passwords), and `python-dotenv` loads them.
- **Why:** Environments stop project A's package versions breaking project B. Notebooks suit exploration and storytelling, scripts suit repeatable pipelines. Secrets in code end up on GitHub.
- **When:** Notebooks for EDA, stats and modelling write-ups. Scripts (in `src/`) for functions you reuse across notebooks.
- **When NOT:** Don't hard-code passwords, ever. Don't let a notebook depend on cells being run out of order (always test with Restart → Run All).
- **Exercise:** create `.venv`, install requirements, create `.env` with `MYSQL_PASSWORD=...` (check that `.gitignore` covers it!).

### PY-2 · Connecting to MySQL
- **What:** `SQLAlchemy` builds a connection "engine" (`mysql+pymysql://user:pass@localhost:3306/dataco`), and `pd.read_sql(query, engine)` returns a DataFrame.
- **Why:** It's how Python analysis gets production data.
- **When NOT:** Don't `SELECT *` 180k rows × 53 columns if you need 3 columns aggregated. Push that work to SQL.
- **Exercise → `notebooks/00_setup_check.ipynb`:** load the password from `.env`, connect, run `SELECT COUNT(*) FROM stg_dataco` (expect ~180,519), and preview 5 rows.

### PY-3 · pandas essentials
- **What:** DataFrame operations: selecting (`df.loc`, `df.query`), `groupby().agg()`, `merge`, `pivot_table`, `melt`, `value_counts`, `assign`, `sort_values`.
- **Why:** These map one-to-one to SQL ideas (groupby = GROUP BY, merge = JOIN), but in memory and composable with stats and charts.
- **When:** `merge` = join (with the same fan-out risk: use `validate='many_to_one'`). `pivot_table` = cross-tab for heatmaps. `melt` = wide to long, which seaborn and Power BI prefer.
- **When NOT:** Don't loop over rows with `for` or `iterrows()`. Vectorised operations are 100× faster.
- **Exercise:** reproduce 3 of your SQL KPIs in pandas and check the numbers match exactly.

### PY-4 · Cleaning: missing values, duplicates, outliers
- **What:** Missing values: drop, impute (median, mode, a constant) or flag. Duplicates: `duplicated()`. Outliers: IQR rule (outside Q1 − 1.5·IQR to Q3 + 1.5·IQR) or z-score.
- **Why:** Models and averages break or mislead with dirty data.
- **When:**
  - **Drop** when missing is rare and random.
  - **Impute** when you need the rows and missingness is random. Use median for skewed data.
  - **Flag** (add an `is_missing` column) when missingness itself may mean something.
  - For outliers, first ask *"error or real?"* A $5,000 order may be real. Cap or transform (log) rather than delete real values.
- **When NOT:** Never delete outliers just to make a chart prettier. Never impute the *target* variable.
- **Exercise:** a cleaning section with a short "decision log" markdown table.

### PY-5 · Working with dates
- **What:** `pd.to_datetime`, the `.dt` accessor (`.dt.month`, `.dt.dayofweek`), `resample('MS')` for monthly series, `rolling(3).mean()`.
- **Why:** Time patterns (trend, seasonality, weekday effects) drive supply chain planning.
- **Exercise:** monthly orders and late rate as a time series; spot seasonality and the incomplete final period.

### PY-6 · Exploratory Data Analysis (EDA): the process
- **What:** A structured first look. **Univariate** (each variable alone) → **bivariate** (pairs, especially versus the target, late delivery) → **segmented** (by market, mode, category) → **hypotheses** to test in Module 3.
- **Why:** EDA finds data problems, generates hypotheses, and tells you which questions are worth deeper work.
- **When NOT:** EDA is not "make 40 charts". Each chart should answer a written question, followed by a one-line finding.
- **Exercise → `notebooks/01_eda.ipynb`:** structure every section as **Question → Code → Chart → Finding → So what**. Finish with "Top 5 findings + hypotheses to test".

### PY-7 · Visualisation in Python
- **What:** `matplotlib` (full control; use the object-oriented `fig, ax = plt.subplots()` style), `seaborn` (fast statistical charts), `plotly` (interactive).
- **Why:** Charts find patterns tables hide, and they communicate.
- **When:** Seaborn for quick EDA (`histplot`, `boxplot`, `barplot`, `heatmap`). Matplotlib to polish final charts (titles that state the insight, labelled axes, highlight colour). Plotly for interactive exploration.
- **When NOT:** see `CHART_GUIDE.md`. No pies with many slices, no 3D, no rainbow palettes.
- **Exercise:** make one "publication" chart: a sorted bar of late rate by shipping mode, the worst bar highlighted, the others grey, and an insight title.

### PY-8 · Functions and reproducibility
- **What:** Wrapping repeated logic (`def late_rate_by(df, col): ...`) and moving it to `src/` files.
- **Why:** Copy-pasted cells drift apart and hide bugs. Functions are tested once and reused.
- **Exercise:** by week 4, have a `src/helpers.py` with your connection, late-rate and plotting-style functions.

---

# Module 3: Statistics

> **Big picture.** Statistics answers: *"Is this pattern real, or could it be luck? And how sure are we?"* Without it, every dashboard difference looks meaningful. With it, you can tell the COO which differences deserve money.

### ST-1 · Describing data: centre, spread, shape
- **What:** Centre: mean, median, mode. Spread: standard deviation, IQR, range. Shape: skew (long tail one side), kurtosis (heavy tails).
- **Why:** One number never describes a dataset. Two markets with the same average delivery time but different spread need different responses.
- **When:** **Median + IQR** for skewed data (sales, profit, lead times, which is most business data). **Mean + SD** for roughly symmetric data. Report spread, not just averages.
- **When NOT:** Don't report a mean for heavily skewed data without the median. A few huge orders drag the mean far from the "typical" order.
- **On DataCo:** compare mean vs median of sales per order; describe actual shipping days.

### ST-2 · Distributions and the Central Limit Theorem
- **What:** *Normal* (bell curve). *Binomial* (count of yes/no outcomes: late or not). *Poisson* (counts of events per period: orders per day). **CLT:** averages of many samples are roughly normal, even when the data isn't.
- **Why:** Tests and confidence intervals rest on these. The CLT is why we can use normal-based methods on means of non-normal business data.
- **When NOT:** Don't assume individual values are normal: sales and profit usually aren't. Check with a histogram or QQ-plot.

### ST-3 · Sampling and confidence intervals
- **What:** A **confidence interval** (CI) is a range likely to contain the true value. A "95% CI for the late rate of 54–56%" means the method captures the truth 95% of the time.
- **Why:** Every metric is an estimate. The CI shows how precise it is. Small segments have wide CIs, and their extreme values are often noise.
- **When:** Report CIs whenever comparing segments, especially small ones.
- **When NOT:** A CI doesn't fix *biased* data: a precise estimate of the wrong population is still wrong.
- **Exercise:** 95% CI of the late rate for each market; notice which small markets have wide intervals.

### ST-4 · Hypothesis testing logic
- **What:** H0 (null: "no difference") vs H1 (alternative). The **p-value** is the probability of seeing data at least this extreme *if H0 were true*. If p < α (usually 0.05), you reject H0.
- **Errors:** Type I = false alarm (rejecting a true H0). Type II = missing a real effect. **Power** = the chance of detecting a real effect, which grows with sample size.
- **Why:** It's a disciplined way to avoid acting on noise.
- **The p-value is NOT:** the probability H0 is true, nor the size or importance of the effect.
- **When NOT:** With 180k rows, *tiny* meaningless differences become "significant". Always pair p-values with effect size (ST-6). Testing 50 things means about 2–3 false alarms at 0.05, so correct for multiple tests (Bonferroni) or treat results as exploratory.

### ST-5 · Choosing the right test
| Question | Data | Test | Non-parametric alternative |
|---|---|---|---|
| Is a group's mean different from a value? | 1 numeric | one-sample t-test | Wilcoxon signed-rank |
| Do 2 groups differ in mean? | numeric × 2 groups | **Welch's t-test** | Mann-Whitney U |
| Do 3+ groups differ in mean? | numeric × 3+ groups | **ANOVA** (+ Tukey post-hoc) | Kruskal-Wallis |
| Are two categories related? | category × category | **Chi-square test of independence** | Fisher's exact (small counts) |
| Do two proportions differ? | yes/no × 2 groups | two-proportion z-test | chi-square |
| Are two numerics related? | numeric × numeric | Pearson correlation | Spearman (monotonic or skewed) |

- **Why non-parametric:** they don't assume normality, so they're safer for skewed business data with outliers.
- **Exercise → `notebooks/02_stats.ipynb`:**
  1. Is late delivery independent of shipping mode? (chi-square, plus Cramér's V)
  2. Do actual shipping days differ across markets? (ANOVA or Kruskal-Wallis)
  3. Do discounted orders have lower profit ratios? (Welch's t-test or Mann-Whitney)
  4. Does the late rate differ between customer segments? (two-proportion or chi-square)

### ST-6 · Effect size and practical significance
- **What:** *How big* a difference is: Cohen's d (means), Cramér's V (categorical association), or simply the absolute difference in business units ("2.3 percentage points").
- **Why:** The COO doesn't care that p = 0.0001; they care whether fixing it is worth ₹/$X.
- **Rule:** report **effect size + CI + business impact**, and the p-value last.

### ST-7 · Correlation, causation, confounders, Simpson's paradox
- **What:** Correlation measures how two variables move together. **Causation** means changing one changes the other. A **confounder** drives both. **Simpson's paradox** is when a trend in every subgroup reverses when the groups are combined.
- **Why:** The most expensive analytics mistakes are acting on correlations as if they were causes.
- **On DataCo:** if "First Class" looks worse than "Standard", is it the mode itself, or the *scheduled days* it promises? Look at how scheduled days differ by mode. Check for confounding by market or category before claiming a cause.
- **When:** Claim causation only with experiments (A/B tests) or strong designs. Otherwise say "associated with".
- **Exercise:** find one relationship in the data that changes or weakens after you segment by a third variable.

### ST-8 · Regression basics
- **What:** **Linear regression** models a numeric outcome as a weighted sum of inputs. A coefficient means "the change in y per unit of x, holding the others constant". **Logistic regression** models the probability of a yes/no outcome. Coefficients are log-odds, and exp(coef) is the odds ratio.
- **Why:** It quantifies relationships while controlling for other variables, which is the first step beyond one-at-a-time comparisons.
- **When:** To explain drivers (statsmodels gives p-values and CIs). It's also the baseline ML model.
- **When NOT:** Don't interpret coefficients causally without a design for it. Watch for multicollinearity (correlated inputs make coefficients unstable).
- **Exercise:** logistic regression of late (0/1) on shipping mode + market + scheduled days; interpret 2 odds ratios in plain English.

### ST-9 · A/B testing
- **What:** Randomly split customers or orders into control and treatment, change one thing, and compare outcomes.
- **Why:** Randomisation removes confounders. It's the gold standard for causal claims.
- **Key steps:** define one primary metric → compute the sample size needed (power analysis) → randomise → run for the full planned duration (no peeking) → test → check practical significance.
- **On DataCo:** you can't run one on historical data, but **design one** for your recommendation: "Pilot carrier X on Standard Class in LATAM for 6 weeks: sample size, metric, success threshold." That's a great final slide.

---

# Module 4: Supply Chain Analytics

> **Big picture.** Supply chain = **Plan → Source → Make → Deliver → Return**. Analytics here is about the trade-off between **service** (on time, in full) and **cost** (inventory, freight, discounts). Every metric you compute should connect to one of those two.

### SC-1 · The order-to-delivery cycle
- **What:** Order placed → processed → shipped → delivered. Each step has a time, and the total is the **order cycle time**.
- **Why:** You can't fix "late" without knowing *which step* is late.
- **On DataCo:** you have the order date, shipping date, scheduled days and actual days. Map which parts of the cycle the data can and can't see, and be explicit about it in your report.

### SC-2 · Service metrics: On-time, OTIF, fill rate, perfect order
- **What:**
  - **On-time %** = orders delivered by the promised date ÷ orders delivered.
  - **In-full %** = orders with the complete quantity ÷ orders.
  - **OTIF** = on time **and** in full. The headline metric at Walmart, Unilever and most FMCG companies.
  - **Fill rate** = units shipped ÷ units ordered.
  - **Perfect order** = on time, in full, undamaged and correctly invoiced.
- **Why:** They measure the customer's experience of the supply chain.
- **When:** OTIF for B2B and retail replenishment. On-time % for parcel and e-commerce.
- **On DataCo:** there's **no "quantity delivered" column**, so true OTIF can't be computed. Say so explicitly and use on-time % (and the late rate). Recognising what the data *can't* tell you is practitioner behaviour.
- **Exercise → `notebooks/03_sc_metrics.ipynb`:** on-time % by mode, market and month, with a target line (say 90%) and the gap to target.

### SC-3 · Lead time and its variability
- **What:** Lead time is the time from order to delivery. **Variability** (standard deviation) often matters more than the average.
- **Why:** Customers and warehouses can plan around a reliable 5 days. They can't plan around "3 to 9 days". Safety stock is driven by variability.
- **On DataCo:** actual − scheduled days = the **delay**. Analyse its distribution by mode: which mode is *least predictable*?
- **When NOT:** Don't summarise lead time by average alone. Show a box plot or percentiles (P50, P90).

### SC-4 · ABC / Pareto analysis (and XYZ)
- **What:** Rank products by revenue or profit. **A** = the top ~80% of value (usually ~20% of items), **B** = the next 15%, **C** = the last 5%. **XYZ** classifies items by demand variability (coefficient of variation = SD ÷ mean): X stable, Y moderate, Z erratic.
- **Why:** You can't manage 100+ products with equal attention. A-items get tight control and frequent review. C-items get simple rules.
- **When:** Prioritising inventory, forecasting effort or service targets. **ABC × XYZ** gives a 9-cell policy matrix (AX = automate the forecast; AZ = hold more buffer and manage closely).
- **When NOT:** Don't do ABC on revenue alone if margins differ wildly. Also do it on profit and compare.
- **Exercise:** ABC on revenue *and* on profit with a Pareto chart (sorted bars + cumulative % line), then the ABC × XYZ matrix using monthly demand per product.

### SC-5 · Inventory fundamentals: EOQ, safety stock, reorder point
- **What:**
  - **EOQ** (Economic Order Quantity) = √(2·D·S / H): the order size that balances ordering cost S against holding cost H for annual demand D.
  - **Safety stock** ≈ z · σ_demand · √(lead time): a buffer against variability. z comes from the target service level (95% → 1.65).
  - **Reorder point** = demand during lead time + safety stock.
- **Why:** Too much inventory ties up cash. Too little causes stockouts and late orders. These formulas make the trade-off explicit.
- **When:** Stable, independent demand items (A/X items). Use them as a *starting point*, then adjust.
- **When NOT:** For highly erratic, lumpy or promotion-driven demand, the formulas' assumptions break down.
- **On DataCo:** there's no inventory table, so **apply the formulas to your top 5 A-items** using monthly demand from the data and stated assumptions for costs and lead time. State the assumptions clearly: this is a "what the policy would be" exercise.

### SC-6 · Demand forecasting and accuracy
- **What:** Predicting future demand. Accuracy metrics: **MAE** (average absolute error, in units), **MAPE** (average % error; breaks at zero demand), **WAPE** (total abs error ÷ total actual; robust, and widely used in industry), **bias** (consistently over- or under-forecasting).
- **Why:** Forecasts drive inventory, staffing and transport capacity. Bias is often worse than random error, because it builds up excess stock or shortages.
- **When:** See ML-11 for methods.
- **When NOT:** Don't judge a forecast without comparing it to a naive baseline ("next month = same month last year").

### SC-7 · Profitability, cost-to-serve and discount leakage
- **What:** Margin = profit ÷ sales. **Discount leakage** is margin given away through discounts that didn't increase volume. **Cost-to-serve** is the true profitability per customer, segment or market after service costs.
- **Why:** Revenue growth can hide margin erosion. Ops decisions (expediting, upgrading the shipping mode) have costs.
- **On DataCo:** profit per order line, discount rate, and loss-making lines. Do discounts correlate with volume, or just lower margin? Which markets and categories lose money?
- **Exercise:** a "profit bridge" or waterfall from gross sales → discounts → profit, by market.

### SC-8 · Logistics mode trade-offs
- **What:** Faster modes (Same Day, First Class) cost more. Slower modes (Standard) are cheaper but promise longer windows.
- **Why:** The right mode depends on the customer's value, urgency and margin.
- **On DataCo:** compare *promise vs. performance* by mode. A mode can be "late" because its promise is unrealistic, not because it's slow. That distinction is often the headline insight. Should the fix be operational, or a better promise?

---

# Module 5: Power BI

> **Big picture.** SQL and Python are for *you*. Power BI is for *your users*: managers who need the same answers every week without asking you. A dashboard is a **product**, so design it for a specific person and decision.

### PBI-1 · Components
- **What:** **Power BI Desktop** (free, Windows) is where you build: Power Query (data prep) → Model (tables and relationships) → DAX (calculations) → Report (visuals). **Power BI Service** is for sharing online (needs a work or school account for free sharing).
- **Portfolio tip:** commit screenshots, a PDF export and a short screen-recorded walkthrough (≤ 2 min). Optionally rebuild one page in **Tableau Public** for a live public link.

### PBI-2 · Power Query: where should transformation happen?
- **What:** Power Query is a step-recorded data-cleaning tool (M language): filter, rename, change type, merge, unpivot.
- **Rule of thumb: transform as far upstream as possible.**
  | Do it in… | When |
  |---|---|
  | **SQL** (views) | Logic shared by many tools; heavy joins/aggregation |
  | **Power Query** | Report-specific shaping; source is a file/API; light cleaning |
  | **DAX** | Calculations that must respond to filters/slicers (ratios, time comparisons) |
- **When NOT:** Don't build heavy business logic in Power Query if Python or another report also needs it. Put it in a SQL view.
- **Exercise:** connect Power BI to MySQL (you may need the MySQL Connector/NET, and Power BI will prompt you) or import your SQL views.

### PBI-3 · The data model
- **What:** Tables + **relationships** (one-to-many from dimension → fact), **cardinality**, **cross-filter direction** (single by default) and a dedicated **Date table** marked as a date table.
- **Why:** The model decides whether numbers are right. Most "wrong total" bugs are model bugs, not DAX bugs.
- **When NOT:** Avoid bi-directional filters unless you understand why you need them (they cause ambiguity and slow reports). Avoid many-to-many relationships.
- **Exercise:** rebuild your star schema in the Model view; create a Date table with DAX `CALENDAR` or in Power Query.

### PBI-4 · DAX essentials
- **What:** DAX is Power BI's formula language.
  - **Measure:** computed at query time and responds to filters (`Late Rate = DIVIDE([Late Orders], [Total Orders])`). **Use measures for anything you aggregate.**
  - **Calculated column:** computed per row at refresh and stored. Use it only for row-level attributes you slice by (for example, a delay bucket).
  - **Filter context:** the filters coming from slicers, rows and columns. **`CALCULATE`** changes the filter context, and it's the most important DAX function.
  - `DIVIDE` (safe division), `SUMX` (row-by-row iteration), `ALL`/`REMOVEFILTERS` (ignore filters, for % of total), time intelligence (`SAMEPERIODLASTYEAR`, `DATESYTD`, `DATEADD`).
- **When NOT:** Don't make a calculated column for something a measure can do. Don't use `/` instead of `DIVIDE`.
- **Exercise:** measures for Total Sales, Profit, Margin %, Late Rate, Late Rate vs Target, Sales YoY %, % of Total Sales.

### PBI-5 · Interactivity
- **What:** **Slicers** (filters), **drill-through** (right-click → details page), **report-page tooltips**, **bookmarks** (saved views or toggles), the drill-down hierarchy (Market → Region → Country).
- **Why:** One dashboard serves many questions without many dashboards.
- **When NOT:** More than ~5 slicers per page confuses users. Use a filter pane or drill-through instead.

### PBI-6 · Dashboard design
- **What:** Layout and visual hierarchy for fast understanding.
- **Principles:**
  - **Audience → decision → metrics → visuals**, in that order.
  - **Z-pattern:** KPI cards across the top (the answer), trends in the middle (why), detail tables at the bottom (where).
  - **The 5-second test:** can a manager tell whether things are good or bad in 5 seconds?
  - Consistent colours: one highlight colour for "bad" (late), neutral greys for the rest. Align everything to a grid.
  - Each page answers **one question**.
- **Exercise → 3 pages:** (1) **Executive overview**: KPIs vs target, trend, top problem areas; (2) **Delivery performance**: mode × market, delay distribution, map; (3) **Product & profit**: ABC, discount leakage, loss-makers, with drill-through to a product.

### PBI-7 · Tableau equivalents (for job ads asking for Tableau)
| Power BI | Tableau |
|---|---|
| Power Query | Tableau Prep / Data Source tab |
| Measure (DAX) | Calculated field (aggregate) |
| CALCULATE / ALL | LOD expressions (`FIXED`, `INCLUDE`, `EXCLUDE`) |
| Report page | Dashboard / Story |
| Slicer | Filter / Parameter |

Once you know one tool well, the concepts transfer. Learn the *names* of the other tool's features for interviews.

---

# Module 6: Machine Learning

> **Big picture.** ML learns patterns from historical examples to make predictions on new cases. It's a tool for **decisions at scale** (flagging thousands of orders automatically), not a replacement for understanding. In interviews, *framing, leakage and metric choice* matter more than fancy algorithms.

### ML-1 · When to use ML at all
- **Use it when:** the decision repeats often, the patterns are too complex for simple rules, there's enough labelled history, and an imperfect prediction still adds value.
- **Don't use it when:** a simple rule or SQL threshold does the job, there's little data, or the decision is one-off. Always ask: *"What would we do differently with the prediction?"* If there's no action, there's no model.

### ML-2 · Framing the problem
- **What:** **Classification** (predict a category: late yes/no), **regression** (predict a number: delay days), **forecasting** (predict future values over time), **clustering** (find groups without labels).
- **On DataCo:** (a) classify `late_delivery_risk` **at order time**; (b) forecast monthly demand. Write down *who* uses the prediction, *when*, and *what action* follows ("ops proactively upgrades shipping mode or alerts the customer").

### ML-3 · Train/test split and cross-validation
- **What:** Train on one part of the data and evaluate on unseen data. **Cross-validation** (k-fold) repeats this to get a stable estimate. For time-dependent data, use a **time-based split** (train on the past, test on the future).
- **Why:** A model scored on its own training data looks great and fails in production.
- **When:** Use a stratified k-fold for imbalanced classes. Use a time split when the future may differ from the past (it usually does).

### ML-4 · Target leakage ⚠️ (the #1 ML mistake)
- **What:** Using information in training that **wouldn't be available at prediction time**.
- **On DataCo:** `days_for_shipping_real`, `delivery_status`, `shipping_date` and possibly `order_status` are known only *after* shipping. `late_delivery_risk` is literally `real days > scheduled days`. If your model hits ~100% accuracy, you've leaked.
- **Exercise:** list every column as *"known at order time? Y/N"* before modelling. This table impresses interviewers.

### ML-5 · Baselines
- **What:** The simplest possible predictor: always predict the majority class, or a one-rule model (by shipping mode).
- **Why:** "85% accuracy" means nothing if predicting "late" for everything already gives 55%. Models must beat the baseline by enough to justify their complexity.

### ML-6 · Feature engineering and encoding
- **What:** Creating useful inputs (order weekday, month, scheduled days, mode × market, customer's past late rate computed **only from earlier orders**). **Encoding:** one-hot for nominal categories, ordinal encoding for ordered ones, and scaling for linear models.
- **Why:** Better features usually beat better algorithms.
- **When NOT:** Never compute features using the whole dataset, including the future, such as a customer's average over all time. That's leakage too. Use scikit-learn `Pipeline`s so preprocessing is fitted on training data only.

### ML-7 · Choosing a model
| Model | Strengths | Use when |
|---|---|---|
| Logistic regression | Interpretable, fast, strong baseline | Need explanation; mostly linear effects |
| Decision tree | Human-readable rules | Explaining logic to ops; not for accuracy |
| Random forest | Robust, little tuning | Good default for tabular data |
| Gradient boosting (XGBoost/LightGBM) | Usually the most accurate on tabular data | Accuracy matters; you'll explain it with SHAP |

- **When NOT:** Deep learning for tabular business data of this size is rarely worth it.

### ML-8 · Evaluation metrics and threshold choice
- **What:** The confusion matrix (TP, FP, TN, FN). **Precision** = of flagged orders, how many were really late. **Recall** = of the late orders, how many we flagged. F1 combines them. **ROC-AUC** = ranking quality across thresholds. **PR-AUC** is better when positives are rare.
- **Why:** Accuracy hides what matters when the costs of errors differ.
- **When:** Choose by **cost**. If a false alarm costs an unnecessary shipping upgrade ($5) and a miss costs an angry customer ($30), favour recall. Then pick the probability threshold that minimises total expected cost, not the default 0.5.
- **Exercise:** a cost table and the chosen threshold, with the expected savings per 1,000 orders.

### ML-9 · Overfitting and tuning
- **What:** Overfitting means the model memorises noise: great on training data, poor on test data. Remedies include simpler models, regularisation, `max_depth` limits, more data and early stopping. Tuning tools: `GridSearchCV` / `RandomizedSearchCV`.
- **When NOT:** Don't tune on the test set. Tune with cross-validation on training data, and touch the test set **once** at the end.

### ML-10 · Explainability
- **What:** **Feature importance** (global: what matters overall). **SHAP values** (how each feature pushed *this* prediction up or down). Partial dependence plots.
- **Why:** Ops managers act on predictions they understand. Explanations also expose leakage and bias.
- **Exercise:** SHAP summary plot + 2 individual order explanations written in plain English.

### ML-11 · Time-series forecasting
- **What:** Components are **trend**, **seasonality** and noise. Methods in order of complexity: **naive** (last value) → **seasonal naive** (same month last year) → **moving average** → **exponential smoothing (ETS/Holt-Winters)** → **SARIMA** → ML with lag features.
- **Why:** Start simple. In practice, simple methods are surprisingly hard to beat on short monthly series.
- **How to evaluate:** a **backtest**: hold out the last 3–6 complete months and compare MAE/WAPE against the seasonal-naive baseline.
- **When NOT:** Don't forecast from a truncated final month. Don't use random train/test splits for time series.
- **Exercise → `notebooks/05_forecast.ipynb`:** monthly demand for the top categories: baseline vs ETS, the backtest table, and a 3-month forecast with intervals.

### ML-12 · Communicating model results
- **What:** Translate the model into business terms: *"Flagging the top 20% riskiest orders catches 45% of late deliveries; at our cost assumptions, that saves ~$X per 1,000 orders."*
- **When NOT:** Never lead with "AUC 0.74" to executives. Lead with the decision and the value; keep AUC for the appendix.

---

# Module 7: Storytelling & AI-assisted presentations

> **Big picture.** Analysis has no value until someone acts on it. The deck is where your work becomes a decision. AI tools can draft slides in minutes, but **the thinking (storyline, message per slide, which chart) is yours**, and that's what employers hire for.

### PPT-1 · Start from the audience and the one-sentence answer
- **What:** Before opening any tool, write: *Audience* (COO + leadership), *what they decide*, and **your answer in one sentence**: "Late deliveries are driven mainly by X in Y; fixing A and B recovers ~Z."
- **Why:** If you can't say it in one sentence, the deck will wander.

### PPT-2 · Structure: SCR and the Pyramid Principle
- **What:** **Situation** (context everyone agrees on) → **Complication** (the problem or tension) → **Resolution** (your recommendation). The **Pyramid Principle** (from consulting firms) puts the answer first, then the supporting arguments, then the evidence.
- **Why:** Executives want the conclusion first, then the detail if they need it.
- **When NOT:** For an audience hostile to your conclusion, build up the evidence first. That's rare for this project.

### PPT-3 · Action titles and slide anatomy
- **What:** Every slide title is a **full-sentence takeaway**: ✅ "Standard Class causes 6 in 10 late deliveries in LATAM" ❌ "Shipping Mode Analysis".
- **Test:** read only the titles from slide 1 to 10. They should tell the whole story.
- **Anatomy:** action title → one chart or visual that proves it → ≤ 3 short annotations → source/footnote.
- **One message per slide.** If you need "and" in a title, split the slide.

### PPT-4 · Visual design principles
- **CRAP:** **Contrast** (important things look different), **Repetition** (consistent fonts, colours, positions), **Alignment** (everything snaps to a grid), **Proximity** (related things sit together).
- **Colour:** neutral greys + **one** accent colour for "look here" + red only for bad news. Check the contrast for readability.
- **Type:** one font family; at most 2–3 sizes (title ~28pt, body ~16–18pt, footnotes ~10pt).
- **Whitespace** is a design element, not wasted space. Fewer, bigger things.
- **When NOT:** No clip art, no stock-photo filler, no slide-transition effects, no paragraphs of text on slides.

### PPT-5 · Charts on slides
- **What:** Slide charts are *explanatory* (one point), not *exploratory* (many points).
- **How:** remove gridlines and borders, label data directly instead of using a legend, grey everything except the highlighted bar or line, and put the takeaway in the title.
- See `CHART_GUIDE.md` for choosing the chart type.

### PPT-6 · Using AI tools well (free options)
| Tool | Free? | Best for |
|---|---|---|
| **Gamma** (gamma.app) | Free credits | Fast first draft of a full deck from an outline |
| **Canva** (Magic Design) | Free tier | Polished templates, good design control |
| **Google Slides** | Free | Final editing, sharing, and "Help me create" features where available |
| **Claude** | — | Storyline critique, action-title rewrites, speaker notes, design critique of screenshots |

**Workflow (AI drafts, you decide):**
1. **You** write the storyline: 10 action titles + the key number for each.
2. Paste the outline into Gamma or Canva to generate a draft layout.
3. **Replace AI charts with your real charts** (exported from Python or Power BI). Never let AI invent numbers.
4. Fix design by hand: alignment, one accent colour, cut the text by half.
5. Ask Claude to critique the slide screenshots against PPT-3 and PPT-4.
6. Check every number against your notebooks and SQL. **You** are accountable for accuracy, not the tool.

- **When NOT:** Don't use AI-generated images of fake data or fake charts. Don't accept generic AI titles ("Overview", "Key Insights"); rewrite them as action titles.

### PPT-7 · The 10-slide skeleton for this project
1. **Title:** the one-sentence answer as the subtitle
2. **Executive summary:** answer + 3 supporting points + the ask
3. **Situation:** scale of the business; the service gap vs target
4. **Where we're late:** mode × market
5. **Why we're late:** promise vs performance (scheduled vs actual)
6. **What it costs:** revenue/profit at risk; discount leakage
7. **Where to focus:** ABC, the vital few products and markets
8. **Predicting risk:** what the model catches and the value per 1,000 orders
9. **Recommendations:** 3–5 actions, each with impact, owner and timeline
10. **Next steps:** pilot / A/B test design and the decision needed today

Appendix: methodology, data-quality notes, model details, assumptions.
