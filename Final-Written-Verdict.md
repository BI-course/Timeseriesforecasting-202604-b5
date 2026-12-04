# Written Verdict: JPM Forecasts

**Stock:** JPM (JPMorgan Chase) · **Data:** 2 January 2015 to 9 November 2026, 2,981 trading days · **Testing:** walk-forward validation, 29 folds, with a gap at every horizon

## Does our model beat the naive forecast?

No, at no horizon we tested. Our best next-day model, Ridge regression on 47 lagged predictors, had an RMSE of $2.9594 against $2.9620 for the naive forecast. That is an improvement of 0.09 percent, with an out-of-sample R squared of 0.0007. A Diebold-Mariano test gave a p-value of 0.73, so a gap this small is what chance alone would produce. The classical models agree. ARMAX using all seven predictor markets was worse than naive, and automatic order selection chose ARIMA(0,1,0), which is the random walk itself. The only model significantly different from naive was the 20-day moving average, and it was significantly worse.

Looking further ahead does not help. Out-of-sample R squared falls steadily with the horizon: -0.05 at one day, -0.12 at five days, -0.17 at 21 days and -0.32 at 63 days. The reason is that consecutive 63-day returns overlap by 62 days, so although 1,657 rows were scored at that horizon, only about 26 of them are genuinely independent. We also note that the 53.6 percent directional accuracy is not skill: the model was long on 99 percent of days, so its hit rate simply reflects how often the stock rose.

## How much should the client trust the 63-day forecast?

Not as a direction, and the range we publish is too narrow. The central path ends at $372.79 on 4 February 2027, 9.0 percent above the last close of $342.08, but we do not stand behind that figure: it comes from the horizon at which our model performs worst. What we can defend is that the price will be close to current levels, with no reliable view on direction.

The range is the more useful output, with two warnings. Its accuracy decays with distance, capturing 78.7 percent of outcomes at one day but only 57.2 percent at 63 days, against a target of 80 percent. It also widens too slowly, growing by a factor of 5.5 between one day and 63 days where a random walk implies about 7.9. At 63 days it runs from $333.36 to $414.60, which implies only a 10 percent chance of a fall greater than 2.5 percent. That is not credible for a bank that lost about 16 percent in a single day in March 2020.

**Recommendation.** Use a random-walk range scaled by observed volatility for risk work such as position sizing, stress limits and capital buffers. Do not use the central path to time entries or exits. A model that cannot beat "no change" over one day, and that performs worse the further ahead it looks, gives no basis for a directional view over three months.
