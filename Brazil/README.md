# Buenos Aires Apartment Price Prediction

An end-to-end machine learning project that predicts apartment prices in Capital Federal from size and location.

## Research questions
**Main:** How accurately can apartment prices (under USD 400,000) be predicted from size and location?

1. What do the cleaned data look like, and how complete is the raw data?
2. How much better than a mean-price baseline is a size-only model?
3. Does adding location (coordinates and neighborhood) improve predictions?
4. Do Ridge or Lasso penalties improve on plain linear regression?
5. Which features are most strongly associated with price?

## Method
- Combine the raw CSV files and filter to Capital Federal apartments under USD 400,000.
- Trim the smallest and largest 10% by area, then drop incomplete rows.
- Exclude price-derived columns to prevent target leakage.
- Compare a baseline, linear, Ridge and Lasso models using 5-fold cross-validation and a 20% test set.

## Initial findings
| Model | Test RMSE (USD) |
|---|---|
| Baseline (mean price) | 57,576 |
| Linear, size only | 41,814 |
| Linear, size and location | about 33,100 |
| Ridge and Lasso | about 33,100 |

Size alone lowers error substantially, adding location lowers it further, and regularisation makes little difference.

## Run it
Place `buenos-aires-real-estate-*.csv` in `data/`, then:
```bash
pip install -r requirements.txt
python buenos_aires_price_prediction.py
```
Charts and `results.md` are written to `outputs/`.

## Limitations
- Results apply only to the filtered market: mid-sized apartments under USD 400,000.
- Building age, condition and floor are not used.
- The area trim is applied before the train-test split, so test scores describe this trimmed market.
- Coefficients show associations, not causes.
