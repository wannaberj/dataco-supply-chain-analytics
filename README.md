# DataCo Late Delivery & Margin Recovery: an end-to-end supply chain analytics project

> A portfolio project that teaches **SQL, Python, Statistics, Machine Learning, Power BI, chart selection, AI-assisted presentation design and Supply Chain Analytics** by solving one realistic business problem from raw data to boardroom recommendation.

---

## 1. The client brief

**From:** Chief Operating Officer, DataCo Global
**To:** You, the newly hired Supply Chain Analyst
**Subject:** Late deliveries and shrinking margins: I need answers

> "More than half of our orders arrive late. Customers are complaining, and margins are slipping in some markets. Before the leadership meeting I need to know:
>
> 1. **Where and why are we late?** By shipping mode, market, region, product category.
> 2. **What is it costing us?** Revenue and profit at risk from late, cancelled and suspected-fraud orders, and how much margin our discounts are eating.
> 3. **Which products actually matter?** I suspect we spend effort on items that barely move the needle.
> 4. **What will demand look like next quarter?** So the warehouses can plan.
> 5. **Can we flag at-risk orders when they're placed,** before they ship late?
>
> Give me **a dashboard my regional managers can use every week** and **a 10-slide recommendation** with 3 to 5 actions and their expected impact."

Every task in this project serves one of these five questions. When a task feels random, come back here and ask: *which question does this answer?*

---

## 2. The data

**DataCo Smart Supply Chain for Big Data Analysis** (real company data, anonymised).

| | |
|---|---|
| Download (no login) | Mendeley Data: <https://data.mendeley.com/datasets/8gx2fvg2k6/5> |
| Mirror | Kaggle: search "DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS" |
| File you need | `DataCoSupplyChainDataset.csv` (~95 MB, ~180,519 rows, 53 columns) |
| Also useful | `DescriptionDataCoSupplyChain.csv` (the data dictionary, so read it first) |
| Encoding | **latin-1** (not UTF-8: this alone breaks many first attempts) |
| Period | 2015 to early 2018 |

Put the CSVs in `data/raw/`. **Never edit raw files**; all cleaning happens in SQL or Python so it can be repeated.

What's inside: order lines with customer, product, category, department, market/region, shipping mode, **scheduled vs. actual shipping days**, delivery status, late-delivery flag, sales, discount, profit, order status (including `SUSPECTED_FRAUD`) and latitude/longitude.

Traps to find for yourself (that's the point): duplicate columns under different names, masked PII columns, columns that are almost entirely empty, dates stored as text, and columns that **leak the answer** if used for prediction.

---

## 3. Project structure

Everything marked **YOU** is written by you, by hand, then reviewed with Claude. That's how the learning sticks.

```
.
├── README.md               ← you are here: the brief
├── .gitignore              ← YOU: keeps data & passwords out of GitHub (day 1)
├── GITHUB_GUIDE.md         ← how to set up the repo and when to commit what
├── LEARNING_GUIDE.md       ← WHAT / WHY / WHEN for every topic, with exercises
├── CHECKLIST.md            ← "Am I a practitioner yet?": tick-boxes + proof tasks
├── CHART_GUIDE.md          ← which chart for which question
├── WEEKLY_SCHEDULE.md      ← day-by-day plan, 13 Dec → 31 Jan
├── requirements.txt        ← Python packages
├── data/                   ← on your laptop ONLY, never pushed to GitHub
│   ├── raw/                ← original CSVs (never edited)
│   └── processed/          ← your cleaned exports
├── sql/
│   ├── 00_create_db.sql    ← YOU create the database (week 1)
│   ├── 01_staging_load.sql ← YOU load the raw CSV into a staging table (week 1)
│   ├── 02_schema.sql       ← YOU design the star schema (week 1)
│   ├── 03_transform.sql    ← YOU populate it from staging (week 1)
│   ├── 04_quality.sql      ← YOU write data-quality checks (week 1)
│   └── 05_kpis.sql         ← YOU answer the business questions (week 2)
├── notebooks/
│   ├── 00_setup_check.ipynb← YOU connect Python ↔ MySQL (week 3, day 1)
│   ├── 01_eda.ipynb        ← week 3
│   ├── 02_stats.ipynb      ← week 4
│   ├── 03_sc_metrics.ipynb ← week 4
│   ├── 04_late_model.ipynb ← week 6
│   └── 05_forecast.ipynb   ← week 6
├── powerbi/                ← week 5: DataCo_Ops.pbix + screenshots
└── deck/                   ← week 7: final 10-slide recommendation
```

---

## 4. Setup (do this first, about 1.5 hours)

1. **Git + GitHub:** follow `GITHUB_GUIDE.md` Parts 1–4: install Git, create the repo, clone it to your laptop and make your first commit (this README, `requirements.txt`, `.gitignore`).
2. **Python:** you have Python 3.9, which no longer gets updates. Install **Python 3.12** from python.org (tick "Add python.exe to PATH"), then in a terminal inside your repo folder run:
   ```powershell
   python -m pip install -r requirements.txt
   ```
3. **Data:** download the dataset into `data/raw/` inside your repo folder. `.gitignore` keeps it out of GitHub.
4. **Database:** write `sql/00_create_db.sql` and `sql/01_staging_load.sql` yourself, using LEARNING_GUIDE.md sections SQL-1 and SQL-2, and load the CSV. Then ask Claude for the **load-check queries** to confirm the load is correct.
5. Install the free tools you'll need later: **Power BI Desktop** (Microsoft Store), a **Tableau Public** account (optional, gives a public link) and **Gamma** or **Canva** (free) for decks.

---

## 5. Deliverables (what an interviewer will see)

| # | Deliverable | Answers brief Q | Week |
|---|---|---|---|
| 1 | Star-schema MySQL database + data-quality report | foundation | 1 |
| 2 | 25 business questions answered in SQL | 1, 2, 3 | 2 |
| 3 | EDA notebook with clear findings | 1, 2, 3 | 3 |
| 4 | Statistical tests + SC metrics notebook (OTIF, ABC, lead-time variability) | 1, 2, 3 | 4 |
| 5 | 3-page Power BI dashboard | all | 5 |
| 6 | Late-delivery prediction model + demand forecast | 4, 5 | 6 |
| 7 | 10-slide recommendation deck + GitHub README + LinkedIn post | all | 7 |

## 6. How to work with Claude on this

- **Ask for explanations, not answers.** "Explain why my LEFT JOIN returned more rows than expected" teaches you; "write the query" doesn't.
- **Submit your work for review** at the end of each week: paste your SQL, notebook findings or slide outline and ask for a critique against `CHECKLIST.md`.
- **Ask for quizzes**: "Quiz me on window functions using DataCo examples."
