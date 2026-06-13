# ETF Holdings Watchlist Analyzer

This project analyzes what happens inside an Emerging Markets ETF. The focus is not only on the overall ETF performance, but on the individual stocks inside the ETF: which holdings are rising strongly, which ones stand out, which ones matter most because of their ETF weight, and which stocks could become useful watchlist candidates.

The example universe is the iShares MSCI EM IMI ETF. Its holdings are mapped to stable security identifiers, enriched with price data, and prepared for Tableau dashboards and analytical control plots.

## Project Idea

The main question is: which stocks inside the ETF are moving in a noticeable way, even if they are not stocks you would normally watch individually?

The project combines three layers:

- ETF holdings from iShares/BlackRock
- stable security identification through ISIN and OpenFIGI
- price and feature data from yfinance

A key design choice is the separation between identity and price source. `figi` is used as the stable join key, while `yfinance_ticker` is only the address used to retrieve Yahoo Finance price data. This makes the analysis more robust because local tickers can differ by exchange, country, and data provider.

## Notebook Structure

### `notebooks/01_data_collection.ipynb`

The first notebook collects and inspects the original ETF holdings. It shows why the raw data needs to be understood and cleaned before features or dashboards can be built. It also creates the first yfinance ticker candidates from the BlackRock holdings.

### `notebooks/02_openfigi_yfinance_mapping.ipynb`

This notebook builds the foundation for clean security mapping. Local tickers alone are not reliable enough, so OpenFIGI is used. The result is split into:

- `security_master`: a stable security identity per FIGI
- `listing_map`: the connection between BlackRock ticker, OpenFIGI, exchange, currency, and yfinance symbol

### `notebooks/03_full_etf_holdings_openfigi.ipynb`

This notebook processes the full ETF universe with ISINs. ISIN-based mapping is much more reliable than ticker-only logic. The notebook creates the full OpenFIGI mapping for the ETF holdings.

### `notebooks/04_yfinance_prices_and_features.ipynb`

This notebook loads the price data and calculates the most important features per holding:

- 30-day performance
- 1-year performance
- distance from the 52-week high
- distance from the 52-week low
- 30-day volatility
- weighted performance contribution based on ETF weight

The analysis contains 3,051 holding rows, of which 2,659 were successfully linked to yfinance price data.

### `notebooks/05_tableau_and_matplotlib_analysis.ipynb`

The final notebook prepares the output tables for Tableau and creates Matplotlib control plots. It builds three ranking variants:

- **Variant A:** short-term winners by `return_30d_pct`
- **Variant B:** strong 1-year winners by `return_1y_pct`
- **Variant C:** ETF-relevant winners by `weighted_return_30d_pct_points`

Variant C is especially useful because it does not only show which stock rose strongly, but also how much that move matters after considering the stock's ETF weight.

## Data and Exports

The main Tableau files are stored in `data/tableau/`:

- `tableau_holdings_features.csv`: one row per holding with mapping, weight, price features, and status information
- `tableau_ranking_variants.csv`: ranking table for variants A, B, and C
- `tableau_price_series.csv`: daily price series for the successfully loaded yfinance tickers
- `tableau_variant_price_series_topn.csv`: reduced time series for the top-N holdings per ranking variant

The Tableau dashboard mainly uses the time series file `data/tableau/tableau_price_series.csv`. This CSV contains daily prices, normalized price series, yfinance tickers, holding names, countries, exchanges, ETF weights, and performance features.

## Key Findings

The analysis shows that an ETF can contain very different movements internally. While the average 30-day performance of the successfully mapped holdings was slightly negative, some individual stocks showed very strong positive moves.

Examples from the ranking variants:

- **Short-term winners:** Walsin Technology, LG Innotek, and Yageo are among the strongest 30-day winners.
- **1-year winners:** NKGen Biotech Korea, Katilimevim Tasarruf Finansman, and Yangtze Optical Fibre and Cable show very high 1-year returns.
- **ETF-relevant winners:** SK Hynix, Samsung Electronics, and Taiwan Semiconductor Manufacturing stand out because their moves matter more after ETF weight is considered.

This highlights an important distinction: a stock can rise sharply but have little impact on the portfolio if its ETF weight is small. At the same time, large ETF positions can contribute much more even with more moderate price moves.

## Tableau Dashboard

The Tableau dashboard visualizes the performance and contribution logic of the Emerging Markets ETF. It combines ranking views, price paths, and weighted contributions so that unusual holdings can be identified quickly.

![MSCI EM ETF Performance and Contribution Insights](tableau/MSCI%20EM%20ETF%20Performance%20and%20Contribution%20Insights.png)

The dashboard time series are based on `data/tableau/tableau_price_series.csv`. The ranking and variant views also use `data/tableau/tableau_ranking_variants.csv` and `data/tableau/tableau_variant_price_series_topn.csv`.

## Matplotlib Control Plots

In addition to Tableau, the project includes control charts in `reports/figures/`. These plots are used to check whether the ranking logic and price paths are plausible. They are not meant to be the final dashboard, but an analytical validation step before the Tableau visualization.

Included plots cover:

- top-10 ranking bar charts for each variant
- normalized top-5 price paths for each variant
- comparison of short-term, long-term, and weighted ranking logic

## Interpretation

This project is designed as a watchlist and analysis tool. It does not provide investment recommendations. Instead, it makes unusual movements inside an ETF visible and helps observe individual stocks, countries, exchanges, and weighted contribution effects more clearly than looking only at the aggregated ETF performance.
