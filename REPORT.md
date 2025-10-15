# REPORT: Investment Attractiveness Index (IAI)

## Executive Summary
IAI helps investors shortlist suburbs that balance **price momentum**, **transport convenience**, and **land value for money**. Use it as a first-pass filter before deeper due diligence (rents, vacancy, amenities, flood/fire risk).

## Formula
IAI = z(PriceGrowth) + z(Accessibility) + z(LandCostEfficiency)

- PriceGrowth: median sale price growth by suburb.
- Accessibility: inverse of median distance to a major road.
- LandCostEfficiency: inverse of median sale price per m² of land.

## Data & Method
We join transactions with GNAF to locate each sale and assign a suburb, compute year-on-year median price growth, compute address-to-road distances (major roads only), spatially join sales to cadastre parcels to derive land area and compute price per m². We standardize components and sum to form IAI.

## Outputs
- `iai_by_suburb.csv` (core metric)
- `suburb_price_growth.csv` (component)
- `address_accessibility.csv` (component)
- `parcel_landvalue_density.csv` (component)

## Limitations
- Road class heuristics may need refinement.
- Missing coords/parcel matches are dropped from spatial steps.
- Growth uses last available year; multi-year robustness can be added.

## Next Steps
Add rental yield, amenities accessibility, and multi-period stability tests.