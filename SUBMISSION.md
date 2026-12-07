# Canvas Submission Template (draft)

The claim, Greek and reversal condition below are taken from the conclusion of the memo in the notebook.

**GitHub Repository:**
https://github.com/nirvanr17/Valuation-Options-Lab

**Published Dashboard:**
https://nirvanr17.github.io/Valuation-Options-Lab/

**Company and Ticker:**
Costco Wholesale Corporation (COST)

**Selected Option:**
Put, strike $1,000, expiration January 21, 2028, American exercise, multiplier 100 (COST280121P01000000). Bid $55.20 / ask $57.60, quoted Dec 1, 2026.

**Model Improvement:**
I changed the exercise treatment from the template's European default to American, to match the listed contract, and added the required early-exercise comparison. The CRR value rose from $40.60 to $43.19, a $2.58 early-exercise premium, because the 4.57% risk-free rate far exceeds the 0.55% dividend yield.

**Primary Analytical Claim:**
The $13.21 gap between the American CRR value ($43.19) and the market midpoint ($56.40) is highly sensitive to the volatility assumption and should not automatically be interpreted as evidence of mispricing.

**Most Important Greek:**
Vega: $3.69 per share per 1-percentage-point increase in volatility ($368.79 per contract). Under the selected one-day shock assumptions it is the most economically significant sensitivity, closely followed by delta, which is why the volatility input drives most of the gap between model and market.

**Measurable Reversal Condition:**
I would revise my conclusion that the model estimates a value below the observed market midpoint if a reliable volatility estimate, observed at the same time as the stock price, reached approximately 23.75%, holding the remaining inputs and observed midpoint constant.

**AI-Use Disclosure:**
Tool: Claude (Anthropic).
Use: collected the Dec 1, 2026 market data, drafted the input files, wrote the v2 and v3 notebook code, extended the dashboard, drafted the repo documentation, and lightly edited my memo draft (it did not write the memo).
Verification: I checked the option quote and three analyst targets against Yahoo Finance and MarketBeat.
Revisions: I kept Claude's light memo edits and the selected contract, inputs and comps value as built.
