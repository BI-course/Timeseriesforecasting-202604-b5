# The data folder

| `target_JPM.csv` | Daily Open, High, Low, Close and Volume of JPMorgan Chase (JPM), the stock this team forecasts. Prices are adjusted for splits and dividends. |
| `predictors.csv` | The daily closing level of the seven predictor markets: S&P 500 (`SP500`), a technology sector fund (`TECH`), the VIX (`VIX`), the 10-year US Treasury yield (`US10Y`), the US dollar index (`USD`), Brent crude oil (`BRENT`) and gold (`GOLD`). |
| `forecast_basic.csv` | The 63-business-day forecast produced by Notebook 7, with the columns `date`, `forecast`, `lower` and `upper`. This is the file imported into Power BI. |
| `forecast_backtest.csv` | The out-of-sample one-day-ahead walk-forward record, with the actual close, the naive forecast, the model forecast and the 10%-90% range. |
| `target_NVDA.csv`, `target_GOOGL.csv` | The original sample files supplied with the lab. They are not used in this submission. |
| `Download Data - STOCK_KE_XNAI_SCOM.csv` | A small example of a price file downloaded by hand (Safaricom, from MarketWatch). It shows what such a file looks like before it is cleaned. |

## Where the data comes from

The market data was downloaded from Yahoo Finance with the `yfinance` Python package
on **27 November 2026**, for the period **2 January 2015 to 9 November 2026**, using
`python download_data.py --target JPM`. This gives 2,981 trading days. The snapshot is
committed to the repository so that every member of the team works from identical data.

The data is provided for teaching and for your own learning only. It remains subject to
the terms of the data provider. Do not redistribute it, and do not use it for trading
decisions.

## Why JPM

We chose JPMorgan Chase because it has been listed and liquid across the whole
2015-2026 window, giving a complete history of 2,981 trading days with no duplicate
dates, no missing values, no non-positive prices and no zero-volume days. As a bank it
is exposed to several of the seven predictor markets in the feature set, in particular
the 10-year Treasury yield, the S&P 500 and the VIX, which makes a multi-predictor model
worth testing rather than arbitrary. We deliberately did not use NVDA, the stock supplied
with the lab.

## Why a fixed snapshot?

1. **Everyone gets the same numbers.** If your RMSE differs from a classmate's, you can look for a mistake in the code.
2. **Adjusted prices change over time.** Each time a company pays a dividend, the adjusted history is rewritten. Downloading on a different day can give slightly different numbers.
3. **A classroom of laptops should not all ask Yahoo Finance for the same data at the same moment.** Doing so can cause requests to be refused for the whole network.

## Using your own stock (for the submission)

```shell
python download_data.py --target MSFT
```

This downloads the new stock and the seven predictors, and replaces the two files above, so **copy this folder somewhere safe first** if you want to keep the originals. Then set `TARGET_TICKER = "MSFT"` in `tslab/config.py`.

If your stock is not available on Yahoo Finance (for example, many Nairobi Securities Exchange shares), download its daily prices by hand as a CSV file from another site, and let the script clean the file:

```shell
python download_data.py --target SCOM --from-csv "path/to/your/file.csv"
```

The file needs the columns Date, Open, High, Low, Close and Volume.
