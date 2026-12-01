# Costco (COST) Valuation-to-Option Pricing and Greeks Lab

FIN 450 Applied Finance Lab, Cases 4 and 5 · Nirvan Ramnarine · Saint Leo University

**Published dashboard:** https://nirvanr17.github.io/Valuation-Options-Lab/
**Notebook:** [`valuation_option_lab.ipynb`](valuation_option_lab.ipynb) (committed with outputs; GitHub Actions re-executes it on every push)

The project carries my earlier Costco DCF into option pricing and then into risk sensitivity. The option is one listed contract: the **COST Jan 21 2028 $1,000 put (COST280121P01000000)**, American exercise, 100-share multiplier. Market inputs are dated Dec 1 2026.

| Headline (per share unless noted) | Value |
| --- | --- |
| COST spot (Dec 1 2026, 1:05 PM ET) | $1,073.06 |
| My DCF value (Case 3, Oct 16 2026) / comparable value (Case 1, Sep 15 2026) | $434.33 / $535.00 |
| Analyst targets: count, mean, median | 18, $1,092.22, $1,089.50 |
| Analyst-scenario discounted expected payoff | $7.15 |
| CRR value, American (v2) / European (v1) | $43.19 / $40.60 |
| Market bid / midpoint / ask | $55.20 / $56.40 / $57.60 |
| Delta / gamma / vega / theta / rho | −0.2577 / 0.001385 / $3.69 per vol pt / −$0.0544 per day / −$3.61 per pct pt |

## Repository development history

**Initial model (v1).** I ran the instructor's template notebook with its code unchanged on Costco inputs. It builds equity-valuation and analyst-distribution summaries, five analyst-quantile states with 10/20/40/20/10 subjective weights, scenario payoffs, and a 200-step CRR lattice with the template's default European exercise. It also runs the template's bounds, parity, p* and convergence tests and exports the dashboard data. The v1 run is preserved, with its outputs, in [`original_model/`](original_model/). Its CRR value is $40.60.

**Model improvement (v2).** I changed the exercise treatment from European to **American**, because listed COST options are American-style, and added the early-exercise comparison the assignment requires when American exercise is modeled. The change raises the CRR value by the early-exercise premium, from $40.60 to $43.19 (+$2.58, 6.0% of value). The premium is material because the 4.57% risk-free rate is far above the 0.55% dividend yield, so receiving the strike early is worth something. The template's `crr` function and validation tests are unchanged. Parity is still tested on the European benchmark. v2 also adds the following (see [`CHANGELOG.md`](CHANGELOG.md)):
* contract multiplier and quote metadata
* maturity computed from dates
* the analyst-horizon alignment test, scaling checks and analyst clustering/outlier diagnostics
* market diagnostics: implied volatility re-solved under the model's rate and dividend, parity-implied rate, spread and liquidity

**Module 5 Greeks extension (v3).**
* Closed-form delta, gamma, vega, theta and rho at the reported inputs, with units, scaling and sign conventions stated.
* Central finite-difference validation with disclosed bumps, plus a bump-size stability test at 1/10×, 1× and 10×.
* An American-lattice cross-check that splits the difference into lattice discretization and early exercise.
* Delta-only and delta-gamma estimates against full repricing for ±5%, ±10% and ±1-month-s.d. moves.
* Small and large multi-factor approximations against full repricing.
* Sensitivity curves across stock price and time, a per-contract delta-hedge illustration, a one-day shock ranking, and nine Module 5 checks.
* Six new interactive Plotly panels on the dashboard, plus validation, approximation and check tables.

## Files

| Path | Purpose |
| --- | --- |
| `data/company_inputs.csv` | Company, valuation, option, rate, dividend, volatility, contract multiplier and market inputs (decimal form) |
| `data/analyst_targets.csv` | 18 individual analyst targets with publication dates, brokerage, rating and 12-month horizon |
| `data/source_documentation.csv` | Value, observation date, source and method note for every material input |
| `data/option_chain_snapshot_2026-12-01.csv` | Jan 2028 COST chain snapshot near the money (evidence for the quote and the parity diagnostic) |
| `valuation_option_lab.ipynb` | Executed notebook: template sections 1–8 (v1 code), Part B (v2), Part C (v3), memo, AI-use disclosure |
| `executed.ipynb` | Same executed notebook (the CI build regenerates it) |
| `docs/index.html`, `docs/model_results.json` | Plotly dashboard and the JSON the notebook writes for it |
| `original_model/` | Preserved v1 notebook, inputs and results |
| `CHANGELOG.md` | Revision log |
| `SUBMISSION.md` | Canvas submission template |

## Reproduce

```bash
python -m pip install -r requirements.txt
python -m jupyter nbconvert --to notebook --execute valuation_option_lab.ipynb --output executed.ipynb
```

The run regenerates `docs/model_results.json`. Pushing to `main` triggers the same execution in GitHub Actions and redeploys Pages. No package beyond `requirements.txt` is needed; normal CDFs use `math.erf`.

## Conventions

The Greeks are per share. Delta and gamma are per $1.00 move in the stock. Vega is per 1 percentage point of volatility. Theta is per calendar day (annual ÷ 365). Rho is per 1 percentage point of the continuously compounded rate. Per contract = × 100. Rates are continuous: the 1-year and 2-year CMT yields are interpolated to T and converted with r = 2 ln(1 + y/2).

## Main limitations

* The DCF (Oct 16) and comparable value (Sep 15) predate the Dec 1 option quote.
* Option quotes are delayed 15 minutes relative to the stock price.
* Open interest is only 54, so the midpoint is a mechanical reference.
* The vendor implied volatility is not consistent with put-call parity at this strike.
* Analyst horizons (12 months) are shorter than the option's 1.14-year life.
* Costco reports earnings on Dec 10 2026, and special dividends are not modeled.

Educational analysis only; not investment advice. AI-use disclosure: see the final section of the notebook.
