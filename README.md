# GEX Dealer Positioning Terminal

A clean, low-noise terminal for visualising **Estimated Options Gamma Exposure (GEX)**, mapping dealer hedging levels (**Call Wall**, **Put Wall**, and **Gamma Flip**), and tracking **Options-Implied Expected Move** across US equities and indices.

![GEX Terminal Main View](preview.png)

## How It Works

Options market makers hedge their books dynamically as underlying prices move. This terminal aggregates open interest and implied volatility across selected expirations to highlight where dealer hedging flows are likely to dampen or amplify price action:

- **Positive Gamma (`Blue`):** Dealers sell into rallies and buy into dips, suppressing volatility and creating range-bound pinning around major Call Walls.
- **Negative Gamma (`Orange`):** Dealers hedge in the direction of price movement, accelerating breakouts and expanding intraday ranges.
- **Gamma Flip (`Purple`):** The estimated price threshold where aggregate dealer positioning shifts between volatility-dampening and volatility-amplifying regimes.
- **Expected Move Band:** Displays the options-implied price range (`±1σ`) through the furthest selected expiration.

## Multi-Ticker Watchlist & Session Replay

![Watchlist Scanner and Replay](watchlist.png)

- **Watchlist Scanner:** Scans `SPY`, `SPX`, `QQQ`, `IWM`, and `NVDA` simultaneously to rank proximity to key walls and flip levels.
- **Unified Price & GEX Profile:** Pairs a 22-day daily price chart (or 5-minute intraday overlay) with a strike-by-strike dealer gamma profile.
- **Automated Session Journaling:** Archives daily sessions and replays historical open interest profiles alongside price action.
- **TradingView Integration:** One-click export of Call Wall, Put Wall, and Gamma Flip levels for TradingView charts.

## Disclaimer

*All Gamma Exposure figures are model estimates assuming dealers are net long calls and net short puts. Open interest updates once daily prior to market open. Provided for informational and educational purposes only—not financial advice.*
