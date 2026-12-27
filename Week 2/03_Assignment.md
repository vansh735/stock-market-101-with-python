# Week 2 · Assignment

**This assignment is for self practice.** Nothing is graded and there's nothing to submit. Do it to check that you can work with real market data on your own before Week 3.

## Mini-task: "Stock report card"

In a new Colab notebook named `week2_report_card.ipynb`:

1. **Pick 3 NSE stocks from 3 different sectors** (for example one IT, one bank, one FMCG or pharma company), plus the **Nifty 50** (`^NSEI`). Copy the `get_prices` helper from the lesson's setup cell and use the default dates (Jan 2015 to Dec 2024).
2. Put the four closing-price series into **one DataFrame** and drop missing rows.
3. Plot the **growth of ₹100** for all four on one chart.
4. Build a **report-card table** with one row per ticker and these columns:
   - Total return %
   - CAGR %
   - Annual volatility %
   - Max drawdown %
5. Plot the **drawdown** of your best-performing stock against the Nifty's drawdown.
6. Find the **single worst day** for each of your stocks. Google one of those dates and write one line on what happened.
7. In a text cell at the end, write **3 to 4 sentences** answering:
   - Which stock beat the Nifty, and was it worth the extra risk?
   - Which stock had the deepest drawdown, and when?
   - Would you have been comfortable holding it through that drawdown?

Save it to the `week2/` folder in your repo, next to your practice notebook.

## Check yourself
You're ready for Week 3 if:
- your practice notebook has Q1 to Q13 all passing
- your report card runs top to bottom (**Runtime → Restart and run all**) without errors
- you can explain the difference between CAGR and total return, and between volatility and drawdown, in your own words

## Tips
- If a ticker gives "No data", check the spelling and the `.NS` ending on Yahoo Finance.
- Discussing ideas with others is encouraged, but **write your own code**.
- AI tools are fine **as a tutor**, not a ghostwriter. If you can't explain a line, you haven't learned it yet.

## Optional extras
- Q14 challenge in the practice notebook
- Add a risk vs return scatter plot (Part 8 of the lesson) for all your stocks
- Look up the P/E ratio of your three stocks on screener.in and note whether the highest-P/E stock also grew the fastest
