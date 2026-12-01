# Rock Investment Bank Signal Desk

Live signal desk for stocks, ETFs, FX, commodities and crypto: opportunity map and trade tickets, research pages with charts, valuation, quarterly financials and dividends, paper trading, alerts, backtesting, portfolio risk and monthly inflow rebalancing.

- Front end: a single static `index.html` (no build step), served by GitHub Pages.
- Data: Yahoo Finance, fetched server-side by Postgres functions in Supabase (`public.mkt_search`, `mkt_overview`, `mkt_chart`, `mkt_quotes`) with a shared cache (60 s quotes, 10 min overviews). The page calls them through Supabase's REST API with the project's publishable key, which is designed to be public.
- Saved state (settings, portfolio, alerts, paper account) lives in each visitor's browser.
- Nairobi and Lagos listings are not on Yahoo Finance and show a dated snapshot.

Research prototype. Signals are mechanical readings of public data, not investment advice.
