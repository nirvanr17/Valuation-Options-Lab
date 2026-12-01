# Canvas Submission Template (draft)

Fields marked **[Nirvan]** are judgments the memo has to support. Write them yourself. The numbers in brackets are only there for reference.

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
**[Nirvan]** One sentence.

**Most Important Greek:**
**[Nirvan]** Greek, value, units, and a one-sentence interpretation. Reference values:
* delta −0.2577 per $1 per share (−25.8 share-equivalents per contract)
* vega $3.69 per vol point per share ($368.79 per contract)

The one-day shock ranking puts vega and delta close together; which ranks first depends on the shock sizes assumed.

**Measurable Reversal Condition:**
**[Nirvan]** An observable change that would make you revise the conclusion.

**AI-Use Disclosure:**
**[Nirvan]** Tool, use, verification and revisions. Start from the draft at the end of the notebook and add your own verification steps.
