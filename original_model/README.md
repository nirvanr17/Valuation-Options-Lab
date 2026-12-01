# Original model (v1), preserved

This folder keeps the initial Costco model exactly as first run:

- `valuation_option_lab_v1.ipynb`: the instructor template notebook, code unchanged, executed with outputs.
- `data/`: the v1 inputs. They match the main `data/` folder except `exercise_style = european`, the template default.
- `docs/model_results.json`: the v1 dashboard data (CRR European value $40.60).

To re-run v1 without touching the main dashboard, execute it from inside this folder so its relative `data/` and `docs/` paths resolve here:

```bash
cd original_model
python -m jupyter nbconvert --to notebook --execute valuation_option_lab_v1.ipynb --output valuation_option_lab_v1.ipynb
```

The improvement (v2) and the Greeks extension (v3) are in the main notebook. `CHANGELOG.md` lists every change.
