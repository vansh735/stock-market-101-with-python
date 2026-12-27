# Week 1 · Assignment

**This assignment is for self practice.** Nothing is graded and there's nothing to submit. Do it to check that you're comfortable with Python and GitHub before Week 2.

## 1. Set up your GitHub repo
Follow the **GitHub Guide**. By the end, your repo `stock-market-101` should have:
- a **public** repo with exactly that name
- a **README** introducing you (template in the guide, with every `[...]` filled in)
- a **`week1/` folder** containing your practice notebook with **Q1–Q11 all passing** and the outputs visible

## 2. Mini-task: "My first market script" (about 30 min)
In a new Colab notebook named `week1_my_script.ipynb`, write a short program that:

1. Stores a **watchlist** of 5 NSE stocks you find interesting in **two dicts** (ticker → price): `price_today` and `price_month_ago`. Read both prices off the 1-month chart on Google Finance or Moneycontrol, and use `.NS` tickers (e.g. `RELIANCE.NS`). Typing them in by hand is fine for now; from Week 2 you'll download real data with code.
2. Has a **function** `pct_change(old, new)` that you use to compute each stock's **% change** over the month.
3. Uses a **loop** with **if/else** to print one line per stock, for example:
   `RELIANCE.NS  ₹1,290.00  +4.2%  UP`
4. Prints which stock performed **best** and which **worst**.
5. Has a **comment** on every function explaining what it does.

Upload it to `week1/` in your repo.

## Check yourself
You're ready for Week 2 if:
- your practice notebook has Q1–Q11 all passing
- your mini-task runs top to bottom (**Runtime → Restart and run all**) without errors
- you can explain every line of your code to someone else

## Tips
- Discussing ideas with others is encouraged, but **write your own code**.
- AI tools are fine **as a tutor**, not a ghostwriter. If you can't explain a line, you haven't learned it yet.

## Optional extras
- Q12 challenge in the practice notebook
- Add a badge or a neat table to your README
