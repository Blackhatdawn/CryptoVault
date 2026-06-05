# Bolt's Performance Journal

## 2026-06-05 - High-frequency WebSocket optimization
**Learning:** High-frequency WebSocket updates (100ms debounced via useLivePrices) trigger full screen re-renders. Without memoization of child components (like PriceCard) and derived data (like topPrices), React performs O(N) re-render cascades and object allocations on every tick.
**Action:** Always wrap derived list data in `useMemo` and memoize individual list item components with `React.memo` when dealing with live streaming data.
