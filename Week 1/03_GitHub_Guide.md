# Week 1 · GitHub Guide

**Time:** about 45 min. **You need:** a browser. No installs, no terminal.

By the end you'll have a public GitHub repo called `stock-market-101`, with a README introducing you and your first notebook inside. You'll add to this same repo every week. By Week 5 it holds your final project, and it's the link you put on your resume.

---

## Part A · Why Git and GitHub?

- **Git** keeps a *history* of your files. Every saved version is called a **commit**, so you can always go back.
- **GitHub** is a website that stores Git projects online. It's how programmers share code, and how recruiters look at yours.
- A **repository (repo)** is one project folder on GitHub.

| Word | Meaning |
|---|---|
| repo | a project folder on GitHub |
| commit | a saved snapshot of your changes, with a short message |
| README.md | the front page of a repo |
| clone | download a copy of a repo to your computer |
| push | send your local commits up to GitHub |

---

## Part B · Create your account (5 min)

1. Go to **github.com** → **Sign up**.
2. **Use your personal email** (Gmail etc.). Your institute email stops working after you graduate, and this account should last your whole career. You can add your `@iitb.ac.in` email later as a second email.
3. **Choose a professional username.** It will appear in links on your resume. Good: `firstname-lastname`. Bad: `xXcoderXx99`.
4. Verify your email.

> **Optional:** with your institute email, apply for the free **GitHub Student Developer Pack** (education.github.com/pack). It comes with lots of free tools.

---

## Part C · Create the repo (5 min)

1. Click the **+** in the top right → **New repository**.
2. **Repository name:** `stock-market-101` (exactly this, so mentors can find it).
3. **Description:** `My WiDS 6.0 project: building and testing trading strategies on NSE data with Python`
4. Choose **Public**.
5. Tick **Add a README file**.
6. Click **Create repository**.

You now have a repo with a single file, `README.md`.

---

## Part D · Write your README (15 min)

1. In your repo, click `README.md` → the **pencil icon** (Edit).
2. Delete what's there and paste in the template below (`#` makes a heading, `**text**` makes bold text). **Fill in every `[...]` with your own words.**
3. Click the **Preview** tab to check how it looks.
4. Click **Commit changes…**, write a message like `Add intro to README`, then **Commit changes**.

```markdown
# Stock Market 101 with Python

Hi! I'm **[Your Name]**, a [first-year] student in [Branch] at IIT Bombay.

This repo is my project for **WiDS 6.0 (Winter in Data Science)**, run by the Analytics Club, IIT Bombay.
Over five weeks I'm learning Python and using it to design and test my own trading strategy
on real NSE data.

## About me
- Coding experience before this: [none / a little / ...]
- Why I joined: [one honest line]
- One thing I want to find out about markets: [...]

## Progress
| Week | Topic | Status |
|---|---|---|
| 1 | Python basics, Git, Colab | Done |
| 2 | Pandas, market data, risk | Upcoming |
| 3 | Trading strategies | Upcoming |
| 4 | Backtesting | Upcoming |
| 5 | Final project: skill or luck? | Upcoming |

## Contents
- `week1/`: Python practice notebook
```

> That was your first **commit**. Click the clock icon labelled **"commits"** on the repo page to see your history.

---

## Part E · Upload your notebook (10 min)

When every check in your practice notebook passes:

1. In Colab: **File → Download → Download .ipynb**.
2. **Make a `week1` folder.** GitHub can't hold an empty folder, so create a file inside it: **Add file → Create new file**, type `week1/notes.md` as the name (the `/` turns `week1` into a folder), write one line such as `Week 1 work`, then **Commit changes**.
3. Click into the new `week1` folder → **Add file → Upload files**.
4. Drag in your `.ipynb` file.
5. Commit message: `Add Week 1 practice notebook` → **Commit changes**.

Click the notebook on GitHub. It displays with all its outputs, so make sure your passing checks are visible.

### Shortcut: save straight from Colab to GitHub
Colab can push directly: **File → Save a copy in GitHub**. Authorise it once, pick `stock-market-101`, set the path to `week1/02_Practice_Notebook.ipynb`, and tick *Include a link to Colab*. You'll use this every week.

### Opening notebooks from GitHub in Colab
Course notebooks come with an **Open in Colab** badge. Click it, then do **File → Save a copy in Drive** to keep your own editable version.

---

## Part F · Good habits

- **Commit messages say *what* changed:** good: `Add returns function`, bad: `update`
- **Commit often.** Small commits are easier to understand and undo.
- **Never upload passwords or API keys.** The repo is public.
- **Keep it tidy:** one folder per week, clear file names, and an up-to-date README.

---

## Bonus: Git on your own computer

You don't need this for the course. It's here if you want to work locally (for example in VS Code):

1. Install Git from git-scm.com.
2. On your repo page click **Code** → copy the HTTPS link.
3. In a terminal:

```bash
git clone https://github.com/<your-username>/stock-market-101.git
cd stock-market-101
# ...edit files...
git add .
git commit -m "Describe your change"
git push
```

---

## Checklist
- [ ] GitHub account with a professional username
- [ ] Public repo named exactly `stock-market-101`
- [ ] README filled in (no `[...]` left!)
- [ ] `week1/` folder containing your completed practice notebook
- [ ] At least 2 commits with clear messages
