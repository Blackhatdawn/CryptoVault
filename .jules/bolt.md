## 2026-06-21 - Memoization of PriceCard for WebSocket updates
**Learning:** In applications with high-frequency state updates (like 100ms debounced price streams), O(N) re-render cascades in lists can significantly impact main thread performance. Memoizing individual list items (`React.memo`) is only effective if the data source preserves reference equality for unchanged items.
**Action:** Always verify that state update logic (e.g., in hooks like `useLivePrices`) avoids unnecessary object cloning for items that haven't changed, then apply `React.memo` to the consumer components.
