# GEX Dashboard

A clean, low-noise dashboard for visualising **Estimated Options Gamma Exposure (GEX)**, mapping dealer hedging levels (**Call Wall**, **Put Wall**, and **Gamma Flip**), and tracking **Options-Implied Expected Move** across US equities and indices.

![GEX Dashboard Main View](a.png)

## How It Works

Options market makers hedge their books dynamically as underlying prices move. This dashboard aggregates open interest and implied volatility across selected expiries to highlight where dealer hedging flows are likely to dampen or amplify price action:

- **Positive Gamma (`Blue`):** Dealers sell into rallies and buy into dips, suppressing volatility and creating range-bound pinning around major Call Walls.
- **Negative Gamma (`Orange`):** Dealers hedge in the direction of price movement, accelerating breakouts and expanding intraday ranges.
- **Gamma Flip (`Purple`):** The estimated price threshold where aggregate dealer positioning shifts between volatility-dampening and volatility-amplifying regimes.
- **Expected Move Band:** Displays the options-implied price range (`±1σ`) through the furthest selected expiry.

## Key Features

![GEX Dashboard Watchlist and Replay](b.png)

- **Unified Price & GEX Profile:** Pairs a 22-day daily price chart (or 5-minute intraday overlay) with a strike-by-strike dealer gamma profile.
- **Multi-Ticker Watchlist Scanner:** Scans `SPY`, `SPX`, `QQQ`, `IWM`, and `NVDA` simultaneously to rank proximity to key walls and flip levels.
- **Session Replay & Automated Journalling:** Archives daily sessions and replays historical open interest profiles alongside price action.
- **TradingView Integration:** One-click export of Call Wall, Put Wall, and Gamma Flip levels for TradingView charts.
