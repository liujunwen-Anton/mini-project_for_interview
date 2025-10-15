# 🏠 Australian Suburb Investment Attractiveness Metric (IAI)

Compute an investor-friendly metric combining **price growth**, **transport accessibility**, and **land cost efficiency** using teacher-provided data.

## Metric (concept)
IAI = z(PriceGrowth) + z(Accessibility) + z(LandCostEfficiency)

- PriceGrowth: suburb median price growth (YoY/period)
- Accessibility: 1 / distance to nearest major road (higher = closer = better)
- LandCostEfficiency: 1 / price per m² (cheaper land per m² = better)

## Run
1) `pip install -r requirements.txt`
2) Open and run `notebooks/iai_analysis.ipynb`
3) Results in `results/`:
   - suburb_price_growth.csv
   - address_accessibility.csv
   - parcel_landvalue_density.csv
   - iai_by_suburb.csv