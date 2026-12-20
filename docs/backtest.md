# Backtest summary

Generated 2026-12-20 from `outputs/forecasts.csv` by `scripts/write_backtest_doc.py`.

**8 of 33 commodities** have a model that beat a simple "price stays the same" forecast in backtesting. Commodities that don't are capped at a YELLOW watch signal on the dashboard and can never trigger a RED buy alert.

## Method

- Each model (Baseline linear, SARIMA, LSTM) is fit walk-forward on 3 historical windows and scored on data it never saw (no lookahead). The best model's average RMSE is the **typical error** shown on each card.
- The **no-change baseline** forecasts that today's price holds; its RMSE is scored on the final holdout window. Caveat: that is one window vs. the model's three, so the comparison is close but not perfectly like-for-like.
- **Skill** = 1 - model RMSE / no-change RMSE. Positive = better than no-change.
- **Not yet available:** MAE, directional accuracy, and calibration of stated ranges on *real* out-of-sample outcomes. Those come from `src/models/track_record.py`, which scores every logged forecast once it comes due (first ones due 2026-11-06).

## Per commodity

| Commodity | Source | Horizon | Typical error | No-change error | Skill | Beats no-change |
|---|---|---|---|---|---|---|
| Oats | USDA | 8 weeks | ±5.8% | ±11.8% | +0.51 | Yes |
| Eggs | FRED | 8 months | ±42.1% | ±76.2% | +0.45 | Yes |
| Live Cattle | USDA | 8 weeks | ±4.8% | ±7.5% | +0.37 | Yes |
| Oranges | FRED | 8 months | ±6.8% | ±10.1% | +0.32 | Yes |
| Pork Chops | FRED | 8 months | ±2.1% | ±2.9% | +0.26 | Yes |
| Heating Oil | FRED | 8 weeks | ±20.2% | ±26.5% | +0.24 | Yes |
| Soybean Oil | USDA | 8 weeks | ±7.2% | ±8.6% | +0.15 | Yes |
| Chicken | FRED | 8 months | ±2.7% | ±3.2% | +0.15 | Yes |
| Coffee (Retail) | FRED | 8 months | ±8.6% | ±8.2% | -0.04 | No |
| Potatoes | FRED | 8 months | ±5.3% | ±5.1% | -0.05 | No |
| Natural Gas | FRED | 8 weeks | ±11.3% | ±10.6% | -0.07 | No |
| Cream (USDA) | USDA | 8 weeks | ±12.2% | ±10.3% | -0.18 | No |
| Pork / Bacon | FRED | 8 months | ±3.2% | ±2.6% | -0.25 | No |
| Gasoline (Wholesale) | FRED | 8 weeks | ±15.5% | ±12.2% | -0.27 | No |
| Crude Oil (WTI) | FRED | 8 weeks | ±12.5% | ±9.8% | -0.28 | No |
| Wheat (USDA Cash) | USDA | 8 weeks | ±11.2% | ±8.6% | -0.30 | No |
| Cheese | FRED | 8 months | ±2.6% | ±1.9% | -0.38 | No |
| Bananas | FRED | 8 months | ±2.4% | ±1.7% | -0.40 | No |
| Corn | USDA | 8 weeks | ±8.6% | ±6.1% | -0.41 | No |
| Flour | FRED | 8 months | ±4.3% | ±3.0% | -0.45 | No |
| Ham | FRED | 8 months | ±3.1% | ±2.1% | -0.45 | No |
| Soybeans | USDA | 8 weeks | ±9.5% | ±6.3% | -0.51 | No |
| Diesel / Freight | FRED | 8 weeks | ±9.6% | ±5.9% | -0.63 | No |
| Crude Oil (Brent) | FRED | 8 weeks | ±23.7% | ±14.4% | -0.64 | No |
| Lean Hogs | USDA | 8 weeks | ±8.8% | ±5.3% | -0.67 | No |
| Gasoline | FRED | 8 weeks | ±8.1% | ±4.5% | -0.78 | No |
| Tomatoes | FRED | 8 months | ±8.3% | ±4.6% | -0.82 | No |
| White Bread | FRED | 8 months | ±4.2% | ±2.0% | -1.07 | No |
| Ground Beef | FRED | 8 months | ±3.7% | ±1.7% | -1.10 | No |
| Milk | FRED | 8 months | ±2.3% | ±1.0% | -1.24 | No |
| Sugar (Retail) | FRED | 8 months | ±2.9% | ±1.0% | -1.90 | No |
| Butter | FRED | 8 months | ±8.9% | ±2.8% | -2.18 | No |
| Rice (Milled) | USDA | 8 weeks | ±6.3% | ±0.3% | -20.76 | No |
