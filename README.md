# Forecasting the WTI Calendar Spread: Do Crude Inventories Help?

**Can next month's change in the WTI calendar spread be forecast well enough to trade on? And do crude inventory figures add anything the futures curve doesn't already know?**

Group coursework for Financial Econometrics, MSc Financial Technology, Imperial College Business School (autumn 2026). Written as an analyst briefing for an oil trading desk: forecast the spread, test the model properly, and say plainly what a trader can and can't do with it.

**[Report](docs/Report.pdf)** · [Slides](docs/Slides.pdf) · [Notebook](WTISpreadForecast.ipynb)

---

## The short answer

- **Yes, a little.** The spread mean-reverts. A one-variable OLS model beats a no-change forecast out of sample, cutting RMSE by **4.8%** (2015 to 2018) and **5.6%** (2019 to June 2024). Both gains are significant on Clark-West tests (p = 0.041 and 0.029).
- **Inventories add nothing.** Lagged inventory growth is never significant (t = -1.32) and doesn't improve forecasts, so the futures curve already seems to price stock data. **The spread-only model is preferred.**
- **The signal is only worth trading when it's big.** A rule that trades only forecasts above 10 cents made **+$6.16/bbl net** over 114 months (Sharpe 0.40), against **-$12.73/bbl** for always being long the spread. Trading every forecast loses money.

## Why the spread, not the price

The calendar spread, **S = CL2 - CL1**, is what a desk pays or earns each time it rolls a futures position. In contango (S > 0) rolling a long costs money. In backwardation (S < 0) it earns money.

Storage theory (Working, 1949) anchors the spread to the cost of carry: financing and storage, offset by the convenience of holding oil when stocks are low. Those forces change slowly, so a spread far from its usual level should drift back. Outright prices, by contrast, move mostly on news.

The data agrees. Log CL1 and CL2 have unit roots (ADF -1.78 and -2.02), but the spread is stationary (ADF -4.46). The spread's level explains about 10% of its next change, while CL1's last return explains under 2% of its next return.

![WTI calendar spread 1995 to 2024](figures/fig2_spread_history.png)

## The model

Monthly data from December 1994 to June 2024 (351 usable months):

**ΔS(t+1) = α + β·S(t) + γ·IG(t-2) + u(t+1)**

- **ΔS(t+1):** next month's change in the spread, in $/bbl.
- **S(t):** the current spread, which captures mean reversion.
- **IG(t-2):** inventory growth lagged two months, because the EIA's Petroleum Supply Monthly comes out about two months late. Every input is known when the forecast is made, so there is no look-ahead bias.

Four candidate predictors were screened on data to 2014: the spread, inventory growth, last month's change and industrial production growth. BIC picked the spread alone. Inventories were kept in a second model to test storage theory directly.

**Estimates on data to December 2018** (285 months, Newey-West t-ratios):

| | Main model | Spread only |
|---|---|---|
| Spread β | -0.176 (t = -5.10) | -0.184 (t = -5.66) |
| Inventory growth γ | -0.032 (t = -1.32) | |
| R² | 9.7% | 9.2% |

About 18% of the gap to the spread's long-run level (about $0.21) closes each month, a **half-life of 3.6 months**. Because the spread appears on both sides of the equation, its t-ratio is judged against the Dickey-Fuller critical value (-2.86), not -1.96, and it still passes easily.

## Out-of-sample forecasts

The model is refitted every month on an expanding window, using only data available at the time, and forecasts one month ahead. There are 48 validation forecasts (2015 to 2018) and 66 evaluation forecasts (2019 to June 2024).

| | RMSE 2015-18 | RMSE 2019-24 | Direction right 2019-24 |
|---|---|---|---|
| Spread + inventories | 0.4403 | 0.7536 | 53.0% |
| **Spread only** | 0.4418 | 0.7538 | **57.6%** |
| No change (benchmark) | 0.4627 | 0.7985 | |
| Historical mean | 0.4637 | 0.7998 | 34.8% |

![Actual vs forecast spread change](figures/fig3_actual_vs_forecast.png)

The forecasts are small: in 2019 to 2024 the average predicted move was $0.17/bbl, against an average actual move of $0.46/bbl. That fits a model that explains about 10% of the variance.

## Diagnostics

| Test | Result | What it means |
|---|---|---|
| ADF, spread | -5.35 (5% critical -2.87) | No unit root |
| Breusch-Godfrey, 12 lags | p = 0.76 | No residual autocorrelation |
| White / ARCH-LM | p < 0.001 / p = 0.003 | Heteroskedastic, volatility clusters, so Newey-West errors used |
| Jarque-Bera | p < 0.001 (kurtosis 8.8) | Fat tails |
| RESET | p = 0.03 | Mild non-linearity (contango vs backwardation slopes do not differ, p = 0.42) |
| Month dummies | p = 0.38 | No seasonality |
| Chow: July 2008 / Nov 2014 / March 2020 | p = 0.36 / 0.85 / 0.003 | Stable until the March 2020 break |
| CUSUM | p = 0.08 | Stable at 5% |

The spread coefficient is negative and significant in every decade (-0.34, -0.21 and -0.23), so the mean-reversion signal is robust. How strong it is after March 2020 is less certain.

## Trading the signal

**Rule:** long the spread if the forecast is above +10 cents, short below -10 cents, flat otherwise. Costs are 2.5 cents per leg each way. The test runs out of sample from January 2015 to June 2024.

![Cumulative net result of the trading rule](figures/fig1_strategy_performance.png)

| | Model rule | Always long |
|---|---|---|
| Months traded | 49 of 114 | 114 |
| Hit rate | 65% | 46% |
| Net result | **+$6.16/bbl** | -$12.73/bbl |
| Sharpe (annualised) | 0.40 | -0.57 |
| Worst month | -$1.56 | -$2.76 |
| Max drawdown | -$2.28 | -$14.67 |

**What a trader should take from this:**

- **Trade only the big signals.** Trading every forecast nets -$0.97. Widening the band to 20 or 30 cents raises the Sharpe to 0.57 and 0.71, but on fewer trades, so treat those as sensitivity checks, not an optimised rule.
- **Costs are the swing factor.** Doubling costs to 5 cents per leg cuts the result to +$1.26, and the rule breaks even at about 5.6 cents per leg.
- **2020 matters.** Without March to June 2020, the net result falls to +$2.50 and the Sharpe halves. The rule still made money in 8 of 10 years.
- **Size by the forecast range, not stop-losses.** The typical error is about 3 times the typical forecast. A stop-loss would close positions just as the expected reversion is largest.
- **Roll timing.** Much of the reversion happens in the last two trading days before front-month expiry (slope -0.27, t = -3.0). Contango above 50 cents at month-end narrowed over those two days 59% of the time.

**Desk recommendation:** use it as a supplementary signal, not a standalone strategy. Before going live, re-test on dated contracts with daily prices and realistic costs, and keep an untouched holdout period.

## Limitations

- **Generic futures series.** CL1 and CL2 switch to the next contracts every month, so payoffs include the roll and are not the profit on a position you could actually hold.
- **The inventory series includes the Strategic Petroleum Reserve.** In 2022, total stocks fell by about 218 million barrels while commercial stocks were flat, so some moves reflect government policy rather than market supply and demand.
- **No release-date vintages.** The workbook has no original data vintages, so the two-month lag approximates real availability.
- **The 2019 to 2024 period was looked at during development**, so it is not a fully untouched holdout.
- **Execution isn't modelled:** bid-ask, slippage, margin, delivery risk and position limits are all left out.

## Run it

The course dataset is not included (see [`data/README.md`](data/README.md)). With the file in place:

```bash
pip install -r requirements.txt
jupyter notebook WTISpreadForecast.ipynb
```

The notebook runs end to end in about 20 seconds. It writes every chart to `figures/` and every table to `outputs/`, and the results here are taken from those files. A clean re-run in December 2026 reproduced every number in the submitted version.

## Repository layout

```
├── WTISpreadForecast.ipynb   Full analysis: data checks, tests, model, forecasts, diagnostics, trading simulation
├── figures/                  Charts produced by the notebook
├── outputs/                  Result tables (CSV) and report_numbers.json, the source for every number in the report
├── docs/
│   ├── Report.pdf            16-page report with appendices
│   └── Slides.pdf            5-minute desk briefing
├── data/README.md            The data the notebook expects
└── requirements.txt
```

## Team

Group 14: **Mohamad Sawas**, Seif Zogheibi, Advait Vashi, Neel Patkar and Haoyang Wang.

**Built with** Python, pandas, NumPy, statsmodels, SciPy and Matplotlib.

## References

Clark, T. and West, K. (2007) Approximately normal tests for equal predictive accuracy in nested models. *Journal of Econometrics*, 138(1).
Gorton, G., Hayashi, F. and Rouwenhorst, K.G. (2013) The fundamentals of commodity futures returns. *Review of Finance*, 17(1).
Newey, W. and West, K. (1987) A simple, positive semi-definite, heteroskedasticity and autocorrelation consistent covariance matrix. *Econometrica*, 55(3).
Working, H. (1949) The theory of price of storage. *American Economic Review*, 39(6).
