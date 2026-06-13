## 2024-06-13 - [Live Price Rendering Pipeline Optimization]
**Learning:** Frequent (100ms) WebSocket updates cause O(N) re-render cascades in lists. Memoizing individual items (`PriceCard`) and derived data arrays (`topPrices`, `stripCoins`) is essential to break the cascade. `FlashList` provides superior recycling performance over `FlatList` for these high-frequency updates.
**Action:** Always wrap WebSocket-driven list items in `React.memo` and use `useMemo` for any transformation of the live data stream before it reaches the component tree.
