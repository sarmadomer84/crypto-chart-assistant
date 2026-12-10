# Crypto Chart Assistant

A standalone Sorani Kurdish crypto market dashboard with live charts, heuristic analysis, news headlines, and simulation-only futures trading.

## GitHub Pages

The GitHub Actions workflow deploys `crypto-chart-assistant.html` as the site's `index.html`. After the first push, make sure the repository's **Settings → Pages** source is set to **GitHub Actions**. The Pages URL will appear in the deployment workflow.

## Notes

- Paper trading only; no real orders, wallet, or exchange API key.
- Paper-trade fees are simulated at 0.05% on entry and 0.05% on exit.
- Prices use public Binance market data; headlines come from public RSS feeds.
- Signal ratings are heuristic, not win probabilities or guarantees.
