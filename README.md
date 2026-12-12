# Crypto Chart Assistant

A standalone Sorani Kurdish crypto market dashboard with live charts, heuristic analysis, news headlines, and simulation-only futures trading.

## GitHub Pages

The GitHub Actions workflow deploys `crypto-chart-assistant.html` as the site's `index.html`. After the first push, make sure the repository's **Settings → Pages** source is set to **GitHub Actions**. The Pages URL will appear in the deployment workflow.

## Notes

- Paper trading only; no real orders, wallet, or exchange API key.
- Paper-trade fees are simulated at 0.05% on entry and 0.05% on exit.
- Prices use public Binance market data; headlines come from public RSS feeds.
- Signal ratings are heuristic, not win probabilities or guarantees.
- Directional news contributes one weighted vote at the default setting, with an adjustable weight; news alone cannot create a trade. Strong opposing news and high-risk headlines can still block entries.
- Range entries now need at least 3 of 4 setup checks, including a directionally confirming rejection candle. The 60% win-rate goal is not guaranteed; historical backtests do not include archived news and cannot validate the combined chart-and-news strategy.
