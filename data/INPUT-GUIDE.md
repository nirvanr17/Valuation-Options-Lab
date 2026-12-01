# Student Input Guide

Students edit CSV values only. Do not edit the GitHub Actions workflow, dashboard JavaScript, CRR function, or validation assertions.

## `company_inputs.csv`

The file must contain exactly one firm row.

- `spot`: current stock price in dollars per share.
- `strike`: selected option strike in dollars per share.
- `maturity_years`: calendar days to expiration divided by 365.
- `risk_free_rate`: decimal form. Enter 4.5% as `0.045`, not `4.5`.
- `dividend_yield`: annual decimal form. Enter 1.2% as `0.012`.
- `volatility`: annualized decimal form. Enter 28% as `0.28`.
- `volatility_type`: enter `implied` or `historical`. Implied is preferred for the primary lattice when available.
- `option_type`: exactly `call` or `put`.
- `exercise_style`: exactly `european` or `american`.
- `lattice_steps`: use at least `100`; the template uses `200`.
- `market_bid` and `market_ask`: same contract, date, strike, and expiration.
- `dcf_value` and `comps_value`: equity value per diluted share.

### Columns added in v2 (read by Part B of the notebook)

- `contract_multiplier`: shares per contract (100 for listed U.S. equity options).
- `expiration_date`: ISO date. The notebook checks that `maturity_years` equals (expiration − valuation date) / 365.
- `option_symbol`: OCC-style symbol, used to find the same-strike call or put in the chain snapshot.
- `quote_time`, `option_volume`, `open_interest`, `vendor_implied_volatility`: quote metadata used in the liquidity and volatility diagnostics.
- `dcf_valuation_date`, `comps_valuation_date`: dates of the per-share values carried forward from earlier cases.

## `analyst_targets.csv`

- Enter at least five observations.
- Use one row per analyst report.
- All observations must use the same horizon.
- Do not enter a consensus figure as if it were an individual analyst.
- Do not enter the same report twice.
- Preserve publication date and source name.
- v2 adds optional `brokerage`, `action` and `rating` columns.

## `source_documentation.csv`

Every material input must have a date, source, and method note. A number without a documented source is incomplete.

## `option_chain_snapshot_2026-12-01.csv` (v2)

A snapshot of the selected expiration near the money, saved as evidence. The notebook reads it for the parity-implied rate and the same-strike vendor IV.
