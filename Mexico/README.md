# Mexico Real Estate: Does Size or Location Drive Price?

An end-to-end Python analysis of residential property listings in Mexico, from three raw CSV files to charts and a written results report.

## Research questions
**Main:** Are property prices in Mexico more influenced by size or by location?

1. How are property prices and sizes distributed?
2. How do prices differ by property type and by state?
3. How strong is the area–price relationship, nationally, by state and by type?
4. How does price per m² vary by state and property type, and with property size?
5. How much price variation is explained by size, by location, and by both?

## Method
- **Cleaning:** unify three layouts (currency text, MXN prices, combined coordinate and location fields) and drop incomplete rows.
- **Exploration:** distributions, group comparisons, correlations and price per m².
- **Modelling:** compare adjusted R² of least-squares models using size, state and property type.

## Initial findings
- 1,736 clean listings; median price about $99,000 and median size 156 m².
- Area and price are moderately correlated (r ≈ 0.59), so size alone accounts for about 34% of price variation.
- Median price per m² is higher for apartments (about $959) than for houses (about $571).
- Distrito Federal has the highest median price per m² among states (about $959).

The size-versus-location comparison is written to `outputs/results.md`.

## Project structure
```
├── mexico_housing_analysis.py
├── requirements.txt
├── data/        # mexico-real-estate-1.csv, -2.csv, -3.csv (not committed)
└── outputs/     # clean data, charts, results.md
```

## Run it
```bash
pip install -r requirements.txt
python mexico_housing_analysis.py
```

## Limitations
- MXN prices are converted at a fixed rate of 19 per USD.
- Location is measured only by state; neighbourhood effects are not captured.
- Building age and condition are not in the data, and listing prices may differ from sale prices.
- Results are associations, not causal effects.
