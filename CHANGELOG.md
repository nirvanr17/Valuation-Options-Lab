# Changelog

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
