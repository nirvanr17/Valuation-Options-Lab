# Changelog

## v3 · Module 5 Greeks extension · 2026-12-01
- Added closed-form Black-Scholes-Merton delta, gamma, vega, theta and rho at the reported inputs and valuation date. Units: per share; vega and rho per 1 percentage point; theta per calendar day. Per-contract values use the 100 multiplier.
- Added central finite-difference validation (S ± $1, σ ± 0.25 pt, T ∓ 1 day, r ± 10 bp) and a bump-size stability test (1/10×, 1×, 10×). The maximum relative difference is 2.0e-5 at the base bumps.
- Added an American CRR lattice cross-check at N = 500 (tree-node delta, gamma and theta; central differences for vega and rho). It splits each difference into lattice discretization and early exercise.
- Added delta-only and delta-gamma approximations against full repricing for six stock moves, and small and large multi-factor approximations against full repricing.
- Added Greek curves across stock price and time to expiration, a per-contract delta-hedge illustration and a one-day shock ranking.
- Added the Module 5 required checks: delta range, gamma ≥ 0, units reported, finite-difference agreement, same inputs, per-share and per-contract.
- Extended `docs/model_results.json` with new keys and left the template keys unchanged. Extended `docs/index.html` with six Plotly Greek panels and validation, approximation and check tables. The template panels now show the gap explanation in place of placeholder text.

## v2 · Model improvement · 2026-12-01
- **Exercise treatment: European → American** (`data/company_inputs.csv`, `exercise_style`), matching the listed COST contract.
  - CRR value: $40.60 → $43.19 (early-exercise premium $2.58 per share).
  - The template `crr` function already supported American exercise, so no code in it changed.
- Added the early-exercise comparison (American ≥ European at every convergence step) and American price bounds.
- Added contract metadata to `company_inputs.csv`: contract multiplier, expiration date, symbol, quote time, volume, open interest, vendor IV, and the dates of the DCF and comps values. Maturity is checked against the dates.
- Added the analyst-horizon alignment test (warns if |T − horizon| > 0.25 yr; currently 0.14 yr) and rate/dividend/volatility scaling checks.
- Added analyst diagnostics: dispersion, IQR, clustering, outliers by z-score, publication dates and age.
- Added market diagnostics: spread, liquidity, implied volatility re-solved under the model's r and q (midpoint, bid, ask), the vendor's same-strike call IV, and the parity-implied financing rate.

## v1 · Initial model on Costco inputs · 2026-12-01
- Replaced the template's synthetic "Asteron Systems (ASTR)" inputs with Costco data:
  - DCF $434.33 (Case 3) and comps $535.00 (Case 1)
  - Dec 1 2026 spot and option quote
  - FRED Treasury rate and forward dividend yield
  - 18 post-earnings analyst targets
- Ran the template notebook unchanged with the template's default European exercise. Preserved in `original_model/`.

## v0 · Template upload · 2026-10-26
- Instructor template uploaded with synthetic inputs and the GitHub Pages workflow.
