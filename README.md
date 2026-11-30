# Cosmetics Demand Forecasting and Inventory Optimization

**Forecast demand for top makeup products, find what drives it, and choose the most profitable stock mix within a fixed budget.**

Team project for MGT 219. Built in Excel (regression, ETS forecasting, Solver optimization and Monte Carlo simulation).

---

## Business question

A beauty retailer has a monthly inventory budget and ten best-selling makeup products. Which products should it stock, and how many, to maximize profit without overstocking?

## Data

Kaggle, *Cosmetics & Beauty Product Reviews: Top Brands*. The analysis uses the 10 most-reviewed makeup products (ratings, review counts, prices and other attributes).

## Approach

| Step | Method | Purpose |
|---|---|---|
| 1. Demand drivers | Multiple regression | Measure how rating and price affect demand |
| 2. Forecast | Exponential smoothing (ETS), one model per product | Expected demand per product |
| 3. Optimize | Linear programming with Excel Solver | Most profitable units per product within a ₹50,000 budget, capped at forecast demand |
| 4. Stress test | Monte Carlo simulation (demand varied ±20%) | Range of profit outcomes and stockout risk |

## Key findings

- **Rating drives demand, price barely does.** Rating coefficient 20.57 (p < 0.001); price coefficient 0.012 (p = 0.017). Demand is price-inelastic.
- **Forecasts ranged from 2 to 26 units per product.** Nykaa Matte to Last Liquid Lipstick had the strongest demand (26 units).
- **Optimal stock mix:** the Solver model gave the most units to Nykaa Matte to Last Liquid Lipstick (21), then Kay Beauty Kajal (13) and Nykaa So Matte! Mini Lipstick (10).
- **The plan holds up under uncertainty.** Simulated profit averaged ₹7,801.71 (standard deviation ₹245.07), between ₹6,989.68 and ₹8,763.18.

**Recommendations:** prioritize high-rating products, keep the monthly inventory budget at ₹40,000 to ₹50,000, and invest in ratings and reviews rather than price cuts.

## Files

| File | What it is |
|---|---|
| `MGT 219 Report.pdf` | Full report: method, results and recommendations |
| `Project.xlsx` | Regression, forecasts, Solver model and simulation |
| `MGT 219 Final Project Instructions - Fall 2025.docx` | Assignment brief |

## Skills

Regression analysis · Time-series forecasting (ETS) · Linear programming (Excel Solver) · Monte Carlo simulation · Inventory optimization
