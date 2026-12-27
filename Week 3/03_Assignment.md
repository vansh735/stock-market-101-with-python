# Week 3 · Assignment

**This assignment is for self practice.** Nothing is graded and there's nothing to submit. Do it to get comfortable turning trading ideas into code before Week 4.

## Mini-task: "Strategy lab"

In a new Colab notebook named `week3_strategy_lab.ipynb`:

1. **Pick one NSE stock** you find interesting (not the Nifty). Download it with `get_prices` (default dates) and compute daily returns.
2. Implement all three strategies from the lesson on that stock:
   - **MA crossover** (50/200)
   - **Momentum** (126-day lookback)
   - **Mean reversion** (20-day z-score, enter below −1.5, exit above 0)
3. Write **one function** that takes a position Series and returns the growth of ₹100, and use it for all three. Remember the `shift(1)`.
4. Plot the three equity curves together with **buy and hold** on one chart.
5. Plot the stock's price with **buy and sell markers** for the MA crossover strategy.
6. Build a comparison table with: final value of ₹100, max drawdown %, % of days invested, and number of trades.
7. In a text cell at the end, answer in **3 to 5 sentences**:
   - Which strategy did best on your stock, and did it beat buy and hold?
   - Did the results look the same as for the Nifty in the lesson? Why might a single stock behave differently?
   - Which result would you trust least, and why?

Save it to a `week3/` folder in your repo, next to your practice notebook.

## Start thinking about your final project
In Week 5 you'll design **your own** strategy and test it against the Nifty 50. Add a short "Ideas" section at the bottom of your notebook with one or two rules you'd like to try, for example combining momentum with a moving-average filter, or using a different lookback for a reason you can explain.

## Check yourself
You're ready for Week 4 if:
- your practice notebook has Q1 to Q11 all passing
- your strategy lab runs top to bottom (**Runtime → Restart and run all**) without errors
- you can explain to someone else why every strategy uses `position.shift(1)`

## Tips
- Choose parameters for a reason, not because they scored best. Write down everything you try.
- Discussing ideas with others is encouraged, but **write your own code**.
- AI tools are fine **as a tutor**, not a ghostwriter. If you can't explain a line, you haven't learned it yet.

## Optional extras
- Q12 challenge in the practice notebook
- Run all three strategies on 4 or 5 different stocks in a loop and see whether any strategy wins consistently
