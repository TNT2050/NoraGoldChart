# NORA GOLD Chart

Independent live gold chart page for Nora Gold.

## Current MVP
- TradingView Gold widget using `TVC:GOLD`
- 1-minute default interval
- Drawing toolbar, symbol change and save-image controls enabled in the embedded widget
- Dark black-and-gold Nora Gold frame
- Tehran timezone
- No external watchlist configured

## Data and feature scope
This version embeds TradingView's chart widget. It does not extract the cross-origin iframe feed as an API and does not yet include a separate OHLC backend or custom cloud-synced drawing storage. Those require an authorized market-data source and a persistence layer.

## Publish
Enable GitHub Pages in repository Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
