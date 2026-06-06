## 2026-06-06 - [WebSocket Re-render Cascade]
**Learning:** Frequent WebSocket updates (100ms debounced) in `useLivePrices` cause O(N) re-render cascades in parent components (`WalletScreen`, `MarketsScreen`), even if individual price data for a specific card hasn't changed.
**Action:** Wrap price-related list items like `PriceCard` in `React.memo` to bail out of re-renders when props are shallowly equal.
