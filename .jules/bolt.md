## 2025-05-15 - [Optimize Live Price Rendering Pipeline]
**Learning:** Frequent WebSocket updates (100ms debounced via useLivePrices) can trigger O(N) re-render cascades in the dashboard. React.memo for list items and useMemo for derived data (like topPrices and stripCoins) are essential to prevent redundant calculations and DOM/Native-view updates on every price tick.
**Action:** Always wrap high-frequency list items in React.memo and ensure all data processing logic in screens receiving live updates is memoized with useMemo.
