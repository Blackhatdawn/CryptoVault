## 2025-05-15 - Memoizing Frequent WebSocket Updates
**Learning:** Frequent (100ms) WebSocket updates cause O(N) re-render cascades in lists. Memoizing individual list items like `PriceCard` is essential to isolate updates to only the items with actual data changes.
**Action:** Always wrap list items in `React.memo` when they are part of a high-frequency data stream.
