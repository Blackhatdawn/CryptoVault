## 2025-05-15 - Memoizing Real-time List Items
**Learning:** In applications with frequent (e.g., 100ms) state updates triggered by WebSockets, list items like `PriceCard` or `TransactionItem` cause O(N) re-render cascades on every tick, even if their individual data hasn't changed. Memoizing these components with `React.memo` is critical to maintaining 60fps.
**Action:** Always wrap frequently updated list item components in `React.memo` and provide a `displayName` for linting and debugging.
