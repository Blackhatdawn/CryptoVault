## 2026-07-04 - [Optimizing Live Price Rendering Pipeline]
**Learning:** In a high-frequency update environment (WebSocket prices every 100ms), frequent global state updates trigger O(N) re-render cascades. Even with debouncing, the lack of memoization on list items and derived data leads to significant UI thread pressure.
**Action:** Always wrap high-frequency list items (like `PriceCard`) in `React.memo` and ensure derived data (like `topPrices` or `filteredPrices`) are wrapped in `useMemo` to prevent redundant allocations and re-render cycles.
