## 2026-06-18 - Optimized Price List Rendering
**Learning:** Frequent WebSocket updates (100ms debounced) in the `useLivePrices` hook trigger global state updates that cause O(N) re-render cascades in lists (Home and Markets screens). Memoizing the item components (`PriceCard`) is critical to isolate these updates.
**Action:** Always wrap high-frequency list items in `React.memo` and ensure they are identifiable with `displayName` for performance profiling.
