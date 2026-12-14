# Crypto Chart Assistant

A standalone Sorani Kurdish crypto market dashboard with live charts, heuristic analysis, news headlines, and simulation-only futures trading.

## GitHub Pages

The GitHub Actions workflow deploys `crypto-chart-assistant.html` as the site's `index.html`. It also publishes the chess game at `/chess/`. After the first push, make sure the repository's **Settings → Pages** source is set to **GitHub Actions**. The Pages URL will appear in the deployment workflow.

## Chess

Play the chess bot at `/chess/`. You play White; drag a piece or click it and its destination. Use the move-history controls to step through, autoplay, or jump to any move. Checkmate and stalemate are highlighted on the board. Use the **+** and **−** buttons to choose an estimated bot strength from 300 to 2000 Elo in 100-point steps. Every move is given a rating inspired by the common Brilliant, Best Move, Excellent, Good, Book Move, Inaccuracy, Mistake, Blunder, and Missed Win labels; the latest rating is marked on the moved piece. Sound is on by default and can be toggled. Ratings are approximate, not official or calibrated Elo scores. The game uses chess.js for legal moves and an in-browser search with alpha-beta pruning, a transposition table, and capture quiescence. Piece artwork is from the chessboard.js Wikipedia theme (MIT).

## Notes

- Paper trading only; no real orders, wallet, or exchange API key.
- Paper-trade fees are simulated at 0.05% on entry and 0.05% on exit.
- Prices use public Binance market data; headlines come from public RSS feeds.
- Signal ratings are heuristic, not win probabilities or guarantees.
- News is scored from 0–3 and weighted at 0, 0.5, or 1; news alone cannot create a trade. Opposing score 2+ blocks a signal, optional veto requires aligned score 2+, and high-risk headlines pause new entries for 30 minutes.
- Strategy defaults are strict: ranging entries require 4/4 checks, and confidence must be greater than its threshold. The live risk settings and backtest settings can independently opt into 3/4 range checks (with a rejection candle) and an inclusive confidence comparison (>=); these switches do not alter numeric thresholds.
- The pooled backtest can exclude ranging entries and reports pooled breakdowns by regime, direction, coin, and exit reason. Live paper entries require a connected WebSocket and candle data no older than two intervals.
- Pooled results compare net and pre-cost gross profit factor/expectancy, report total costs as a share of gross winning profit, and include per-coin coverage, net PF, and quarterly PF. The seeded random-entry baseline runs 200 iterations with each coin's strategy trade count and the same ATR exits, costs, and cooldown; results are marked not meaningful below 30 real trades.
- The pooled backtest also has a separate fixed-rule Donchian trend option; it does not affect the live bot or existing strategy. It uses a 55-candle breakout, 20-candle close exit, ATR(14) × 3 initial/trailing stop, 1% equity risk, and 1× leverage. Its dedicated run is 4h-only, uses up to 20,000 latest closed candles plus indicator warm-up per coin, and reports a fixed 2023-01-01 UTC development/OOS split plus a seeded 200-iteration random-entry baseline. Fees, slippage, and funding use the app defaults.
- The 60% win-rate goal is not guaranteed; historical backtests do not include archived news and cannot validate the combined chart-and-news strategy.
