## 2026-06-30 - [Memoization in Live Price Streams]
**Learning:** In applications using WebSockets for real-time updates (like the 100ms debounced pulses from `useLivePrices`), global state updates trigger O(N) re-render cascades in lists. Even if most list items haven't changed, React still reconciles them.
**Action:** Always wrap list item components (like `PriceCard`) in `React.memo` when they are part of a high-frequency update pipeline to ensure O(1) render cost per item update.
