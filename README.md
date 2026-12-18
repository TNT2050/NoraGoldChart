# Youssef.Trader

Independent live gold chart page for Youssef.Trader.

## Current MVP
- TradingView Gold widget using `TVC:GOLD`
- 1-minute default interval
- Local overlay tools for drawing lines, rectangles and points; drawings autosave in this browser on this device
- Move and delete saved drawings; chart gestures are available again via the “حرکت چارت” control
- TradingView widget retains its own symbol and save-image controls
- Dark black-and-gold Youssef.Trader frame
- Tehran timezone
- No external watchlist configured

## Data and feature scope
This version embeds TradingView's chart widget. It does not extract the cross-origin iframe feed as an API and does not yet include a separate OHLC backend or custom cloud-synced drawing storage. Those require an authorized market-data source and a persistence layer.

## Publish
Enable GitHub Pages in repository Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
