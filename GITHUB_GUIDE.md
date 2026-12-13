# GitHub Guide: from zero to a portfolio repo

Written for someone who has a GitHub account and nothing else. Do Parts 1–4 once (about 45 minutes). After that you only need Part 5 every day.

---

## Part 0: What these things are, and why you need them

| Term | What it is | Why it exists | Everyday analogy |
|---|---|---|---|
| **Git** | A program on your laptop that records snapshots of a folder | So you can see every change, undo mistakes and never lose work | "Track changes" + "Save version" for a whole folder |
| **GitHub** | A website that stores a copy of your Git folder online | Backup, sharing, and **your public portfolio**: recruiters look at it | Google Drive for Git folders, with a public profile |
| **Repository (repo)** | One project folder tracked by Git | One project = one repo = one link on your CV | A project binder |
| **Commit** | A saved snapshot with a message describing what changed | Creates a history you can read and roll back to | A dated diary entry: "Added late-delivery KPIs" |
| **Stage (`git add`)** | Choosing which changed files go into the next commit | Lets you commit related changes together, and leave half-done ones out | Putting items in a box before sealing it |
| **Push** | Sending your commits from laptop → GitHub | Until you push, GitHub doesn't have your work | Uploading |
| **Clone** | Downloading a repo from GitHub → laptop, already linked | Sets up the connection once | Downloading and syncing a shared folder |
| **`.gitignore`** | A file listing things Git must never track | Keeps big data files and passwords off the internet | A "do not pack" list |

**Why recruiters care:** a repo with steady, well-described commits over 7 weeks shows you can work like an analyst on a team: versioned, documented and reproducible. One giant "final upload" commit shows much less.

---

## Part 1: Install Git (about 10 minutes)

1. Go to **https://git-scm.com/download/win** and download "64-bit Git for Windows Setup".
2. Run the installer. Keep the defaults, **except** these two screens:
   - *"Choosing the default editor used by Git"*: pick **Use Visual Studio Code as Git's default editor**.
   - *"Adjusting the name of the initial branch"*: pick **Override… → `main`**.
3. **Close and reopen** VS Code (so it notices Git), then open a terminal in VS Code (`Ctrl + ``) and check:
   ```powershell
   git --version
   ```
   ✅ You should see something like `git version 2.4x.x.windows.1`.

---

## Part 2: Tell Git who you are (2 minutes, once per laptop)

Every commit is stamped with a name and email. Use GitHub's **private "noreply" email** so your real email is never public:

1. On github.com: your picture (top right) → **Settings** → **Emails** → tick **"Keep my email addresses private"**. Copy the address shown, like `12345678+yourusername@users.noreply.github.com`.
2. In the terminal:
   ```powershell
   git config --global user.name "Your Name"
   ```
   ```powershell
   git config --global user.email "12345678+yourusername@users.noreply.github.com"
   ```
3. Check:
   ```powershell
   git config --global --list
   ```
   ✅ You should see your `user.name` and `user.email`.

---

## Part 3: Create the repo on GitHub and clone it (10 minutes)

**On github.com:**
1. Click **+** (top right) → **New repository**.
2. Repository name: `dataco-supply-chain-analytics` (lowercase with hyphens is the convention).
3. Description: *End-to-end supply chain analytics: SQL, Python, statistics, ML, Power BI*.
4. **Public** (recruiters must be able to see it).
5. **Leave all three boxes unticked** (README, .gitignore, license). You already have a README, and an empty repo avoids conflicts.
6. Click **Create repository**. Copy the HTTPS URL shown, like `https://github.com/yourusername/dataco-supply-chain-analytics.git`.

**On your laptop** (VS Code terminal):
```powershell
New-Item -ItemType Directory -Force "$HOME\Documents\GitHub"
```
```powershell
cd "$HOME\Documents\GitHub"
```
```powershell
git clone https://github.com/yourusername/dataco-supply-chain-analytics.git
```
The message "You appear to have cloned an empty repository" is expected. Then open the folder in VS Code: **File → Open Folder → Documents\GitHub\dataco-supply-chain-analytics**.

> **Why `Documents\GitHub`?** Keep the repo in a normal, permanent folder you own, not inside OneDrive (sync tools fight with Git) and not in a temporary folder.

---

## Part 4: First commit: README, requirements, .gitignore (15 minutes)

### 4a. Copy in the starting files
Copy `README.md`, `requirements.txt` and the four guide files (`GITHUB_GUIDE.md`, `LEARNING_GUIDE.md`, `CHECKLIST.md`, `CHART_GUIDE.md`, `WEEKLY_SCHEDULE.md`) into the repo folder. Create empty folders `sql`, `notebooks`, `powerbi`, `deck`, `data\raw`, `data\processed`.

> **Note:** Git ignores empty folders. They'll appear on GitHub once they contain a file. That's normal.

### 4b. Write `.gitignore` yourself
Create a file named exactly `.gitignore` (with the dot, no extension) in the repo root. It needs to cover:

| What to ignore | Pattern | Why |
|---|---|---|
| The whole data folder | `data/` | The CSV is ~95 MB (GitHub warns above 50 MB and blocks above 100 MB), and raw data shouldn't live in code repos anyway: you link to the source instead |
| Any CSV/Excel anywhere | `*.csv` and `*.xlsx` | A safety net if you save an export somewhere else by accident |
| Your passwords file | `.env` | Your MySQL password will live here (week 3), and it must **never** reach GitHub |
| Python clutter | `__pycache__/` and `.ipynb_checkpoints/` | Auto-generated files: noise, not work |
| Virtual environments | `.venv/` and `venv/` | Thousands of library files anyone can reinstall from `requirements.txt` |
| VS Code personal settings | `.vscode/` | Your editor preferences, not project content |

Write one pattern per line. Lines starting with `#` are comments: add a comment above each group explaining *why*, because that practice makes your repo look professional.

### 4c. Commit and push
```powershell
git status
```
You'll see your files listed in red as "Untracked". **Check that no `.csv` appears.** If one does, fix `.gitignore` first.

```powershell
git add .
```
```powershell
git status
```
Now they're green ("Changes to be committed").
```powershell
git commit -m "Initial commit: project brief, requirements, learning guides, gitignore"
```
```powershell
git push -u origin main
```
**The first push opens a browser window asking you to sign in to GitHub.** Sign in and authorise "Git Credential Manager". This happens once. `-u origin main` links your local `main` to GitHub's, so from now on plain `git push` works.

✅ Refresh your repo page on github.com: your README is now shown as the project's front page.

---

## Part 5: The daily routine (every work session)

```
edit files  →  git status  →  git add <files>  →  git commit -m "..."  →  git push
   (work)      (what changed?)  (choose)           (snapshot + message)    (upload)
```

**Terminal version:**
```powershell
git status
```
```powershell
git add sql/05_kpis.sql
```
```powershell
git commit -m "Add late-delivery rate by shipping mode and market"
```
```powershell
git push
```

**Button version (VS Code):** click the **Source Control** icon in the left bar (it looks like a branch, with a number badge) → hover over a file → **+** to stage → type the message in the box → **✓ Commit** → **Sync Changes / Push**.

Use whichever you like, but **learn the terminal version too**: interviewers sometimes ask, and it works everywhere.

**Golden rules:**
- **Commit when one logical piece works:** a query that runs, a notebook section that's finished, a dashboard page. Not "end of day, everything".
- **Push at least once per session**, so your laptop isn't the only copy.
- **Run `git status` before every `git add`**, to look at what you're about to upload.

---

## Part 6: When to upload what (stage by stage)

| When | What to commit | Example commit message |
|---|---|---|
| **Day 1** (Sun 13 Dec) | README, requirements, guides, `.gitignore` | `Initial commit: project brief, requirements, guides, gitignore` |
| Week 1, after the DB is created | `sql/00_create_db.sql` | `Add database creation script` |
| Week 1, after the CSV is loaded **and the load checks pass** | `sql/01_staging_load.sql` | `Load raw DataCo CSV into staging table` |
| Week 1, schema designed | `sql/02_schema.sql` (+ an ERD image in `docs/`) | `Design star schema: fact_order_items + 5 dimensions` |
| Week 1, tables populated | `sql/03_transform.sql` | `Populate star schema from staging with type conversion` |
| Week 1, end | `sql/04_quality.sql` + `docs/data_quality_report.md` | `Add data-quality checks and findings report` |
| Week 2, every 5 questions | `sql/05_kpis.sql` | `Add KPI queries Q1-Q5: service level by mode and market` |
| Week 3, day 1 | `notebooks/00_setup_check.ipynb` (password read from `.env`, **not** typed in the notebook) | `Add Python-MySQL connection check` |
| Week 3, each finished section | `notebooks/01_eda.ipynb` + chart PNGs in `images/` | `EDA: late-delivery patterns by region and category` |
| Week 4 | `02_stats.ipynb`, `03_sc_metrics.ipynb` | `Add chi-square test: shipping mode vs late delivery` |
| Week 5, each finished page | `powerbi/` screenshots + `.pbix` **if under 50 MB** (otherwise a PDF export) | `Dashboard page 1: executive overview` |
| Week 6 | `04_late_model.ipynb`, `05_forecast.ipynb` | `Late-delivery classifier: XGBoost, ROC-AUC 0.xx` |
| Week 7 | `deck/` PDF of the final slides, README rewritten as a portfolio page | `Final recommendation deck and portfolio README` |

> **Notebooks tip:** before committing a notebook, run **Restart → Run All** so the saved outputs come from a clean, top-to-bottom run. A notebook that only works if cells are run in a special order is a red flag to reviewers.

---

## Part 7: Writing good commit messages

- **Start with a verb, present tense:** "Add", "Fix", "Update", "Remove", "Refactor".
- **Say what and where, not "stuff":** ✅ `Fix date parsing for shipping_date in transform` ❌ `changes`, `final`, `final2`
- **Keep it under about 70 characters.** If you need more, the reason belongs in the README or a comment.

---

## Part 8: Check that your upload worked

Run these in the repo folder after pushing. Each one shows what "good" looks like.

**1. Is everything committed?**
```powershell
git status
```
✅ `nothing to commit, working tree clean`
❌ Red or green files listed means something isn't committed yet.

**2. Is everything pushed to GitHub?**
```powershell
git status -sb
```
✅ First line is `## main...origin/main` with nothing after it.
❌ `[ahead 2]` means 2 commits are still only on your laptop. Run `git push`.

**3. Is the data safely ignored?** (should print the `.gitignore` rule that protects it)
```powershell
git check-ignore -v data/raw/DataCoSupplyChainDataset.csv
```
✅ Prints something like `.gitignore:2:data/    data/raw/DataCoSupplyChainDataset.csv`
❌ Prints nothing: the file is NOT ignored. Fix `.gitignore` before your next commit.

**4. Did any data file or secret sneak into the repo?**
```powershell
git ls-files | Select-String -Pattern '\.csv$|\.xlsx$|\.env$'
```
✅ Prints nothing.
❌ Any line printed is a file on GitHub that shouldn't be. See Part 9.

**5. Is any password typed into tracked files?**
```powershell
git grep -n -i "password"
```
✅ Only mentions in docs/comments, or `os.getenv("MYSQL_PASSWORD")`-style lines.
❌ Anything like `password = "MyRealPass123"`. Remove it, change your MySQL password, and ask Claude for help cleaning the history.

**6. What's my history?**
```powershell
git log --oneline -10
```
✅ A readable list of your last 10 commits, newest first.

**7. Final eyeball:** open your repo on github.com, click through the folders, and check that the README renders properly and the notebooks show their charts.

Paste the output of 1–6 to Claude any time you want a second pair of eyes.

---

## Part 9: Common mistakes and fixes

| Problem | Fix |
|---|---|
| **Committed a CSV by accident (not pushed yet)** | `git rm --cached path/to/file.csv`, add the pattern to `.gitignore`, then `git commit -m "Stop tracking data file"` |
| **Committed and pushed a CSV** | Same as above, then push. It's still in history: fine for a public dataset, but **ask Claude** if it was large or private |
| **Pushed a password** | Change the password immediately (it's compromised), then ask Claude about cleaning history |
| **Typo in the last commit message, not pushed** | `git commit --amend -m "Correct message"` (never amend after pushing) |
| **`git push` rejected: "fetch first"** | Someone (probably you, editing on github.com) changed GitHub. Run `git pull`, then `git push` |
| **"not a git repository"** | You're in the wrong folder. `cd "$HOME\Documents\GitHub\dataco-supply-chain-analytics"` |
| **Want to see what changed before staging** | `git diff` (press `q` to exit) |

---

## Part 10: Making it portfolio-ready (week 7)

- Rewrite the README as a **case study**: problem → approach → 3 key findings (with charts) → recommendations → tech used → how to reproduce.
- Pin the repo on your GitHub profile (profile → **Customize your pins**).
- Add **topics** (gear icon next to "About"): `supply-chain`, `sql`, `python`, `power-bi`, `machine-learning`, `data-analytics`.
- Put the repo link on your CV and LinkedIn **Featured** section.
