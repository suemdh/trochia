# Backtest summary

Generated 2026-12-14 from `outputs/forecasts.csv` by `scripts/write_backtest_doc.py`.

**9 of 33 commodities** have a model that beat a simple "price stays the same" forecast in backtesting. Commodities that don't are capped at a YELLOW watch signal on the dashboard and can never trigger a RED buy alert.

## Method

- Each model (Baseline linear, SARIMA, LSTM) is fit walk-forward on 3 historical windows and scored on data it never saw (no lookahead). The best model's average RMSE is the **typical error** shown on each card.
- The **no-change baseline** forecasts that today's price holds; its RMSE is scored on the final holdout window. Caveat: that is one window vs. the model's three, so the comparison is close but not perfectly like-for-like.
- **Skill** = 1 - model RMSE / no-change RMSE. Positive = better than no-change.
- **Not yet available:** MAE, directional accuracy, and calibration of stated ranges on *real* out-of-sample outcomes. Those come from `src/models/track_record.py`, which scores every logged forecast once it comes due (first ones due 2026-11-06).

## Per commodity

| Commodity | Source | Horizon | Typical error | No-change error | Skill | Beats no-change |
|---|---|---|---|---|---|---|
| Oats | USDA | 8 weeks | ±6.6% | ±12.3% | +0.46 | Yes |
| Live Cattle | USDA | 8 weeks | ±3.9% | ±6.6% | +0.40 | Yes |
| Eggs | FRED | 8 months | ±47.0% | ±76.2% | +0.38 | Yes |
| Oranges | FRED | 8 months | ±6.8% | ±10.1% | +0.32 | Yes |
| Pork Chops | FRED | 8 months | ±2.1% | ±2.9% | +0.27 | Yes |
| Soybean Oil | USDA | 8 weeks | ±8.2% | ±10.4% | +0.21 | Yes |
| Chicken | FRED | 8 months | ±2.7% | ±3.2% | +0.15 | Yes |
| Crude Oil (WTI) | FRED | 8 weeks | ±13.3% | ±14.2% | +0.06 | Yes |
| Natural Gas | FRED | 8 weeks | ±10.1% | ±10.4% | +0.03 | Yes |
| Coffee (Retail) | FRED | 8 months | ±8.6% | ±8.2% | -0.04 | No |
| Potatoes | FRED | 8 months | ±5.3% | ±5.1% | -0.05 | No |
| Pork / Bacon | FRED | 8 months | ±2.7% | ±2.6% | -0.05 | No |
| Heating Oil | FRED | 8 weeks | ±17.3% | ±15.4% | -0.13 | No |
| Diesel / Freight | FRED | 8 weeks | ±7.9% | ±6.9% | -0.15 | No |
| Gasoline | FRED | 8 weeks | ±7.5% | ±6.2% | -0.21 | No |
| Cheese | FRED | 8 months | ±2.6% | ±1.9% | -0.38 | No |
| Bananas | FRED | 8 months | ±2.4% | ±1.7% | -0.40 | No |
| Corn | USDA | 8 weeks | ±8.9% | ±6.3% | -0.41 | No |
| Soybeans | USDA | 8 weeks | ±9.5% | ±6.7% | -0.43 | No |
| Wheat (USDA Cash) | USDA | 8 weeks | ±12.0% | ±8.4% | -0.44 | No |
| Flour | FRED | 8 months | ±4.3% | ±3.0% | -0.45 | No |
| Ham | FRED | 8 months | ±3.1% | ±2.1% | -0.45 | No |
| Cream (USDA) | USDA | 8 weeks | ±11.6% | ±7.9% | -0.47 | No |
| Lean Hogs | USDA | 8 weeks | ±9.0% | ±5.5% | -0.63 | No |
| Crude Oil (Brent) | FRED | 8 weeks | ±21.5% | ±12.2% | -0.75 | No |
| Tomatoes | FRED | 8 months | ±8.3% | ±4.6% | -0.82 | No |
| White Bread | FRED | 8 months | ±4.2% | ±2.0% | -1.07 | No |
| Ground Beef | FRED | 8 months | ±3.7% | ±1.7% | -1.10 | No |
| Gasoline (Wholesale) | FRED | 8 weeks | ±20.7% | ±9.5% | -1.19 | No |
| Milk | FRED | 8 months | ±2.3% | ±1.0% | -1.24 | No |
| Sugar (Retail) | FRED | 8 months | ±2.9% | ±1.0% | -1.90 | No |
| Butter | FRED | 8 months | ±8.9% | ±2.8% | -2.18 | No |
| Rice (Milled) | USDA | 8 weeks | ±5.5% | ±0.3% | -20.02 | No |
