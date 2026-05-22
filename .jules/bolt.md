## 2024-05-22 - Optimizing Frequent WebSocket Update Lists
**Learning:** Frequent state updates from WebSockets (like live price updates) cause O(N) re-render cascades in standard FlatLists when item components aren't memoized.
**Action:** Always wrap frequently-updating list items (PriceCard, TransactionItem) in React.memo and prefer FlashList for better view recycling and memory efficiency in these scenarios.
