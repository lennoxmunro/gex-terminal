# GEX Dashboard

A desktop dashboard for tracking estimated options gamma exposure (GEX), key dealer hedging levels (Call Wall, Put Wall, and Gamma Flip), and options-implied expected moves across US equities and indices.

![GEX Dashboard Main View](a.png)

## Overview

Options market makers dynamically hedge their exposure as underlying prices move. By aggregating open interest and implied volatility across selected expiries, this dashboard highlights where dealer hedging flows are likely to dampen or amplify price movement:

- **Positive Gamma (Blue):** Dealers sell into rallies and buy into dips, which tends to suppress volatility and pin price near major Call Walls.
- **Negative Gamma (Orange):** Dealers hedge in the direction of the move, often accelerating breakouts and widening intraday ranges.
- **Gamma Flip (Purple):** The estimated price level where aggregate dealer positioning shifts between positive and negative gamma regimes.
- **Expected Move Band:** Shows the options-implied price range through the furthest selected expiry.

## Features

![GEX Dashboard Watchlist and Replay](b.png)

- **Price and GEX Profile:** Displays a 22-day daily price chart (or 5-minute intraday chart) alongside a strike-by-strike dealer gamma profile.
- **Watchlist Scanner:** Scans SPY, SPX, QQQ, IWM, and NVDA simultaneously to compare proximity to walls and flip levels.
- **Session Replay and Journalling:** Automatically saves daily snapshots so past open interest profiles can be reviewed alongside price action.
- **TradingView Export:** Copies Call Wall, Put Wall, and Gamma Flip levels directly as a Pine Script overlay.
