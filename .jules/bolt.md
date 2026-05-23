## 2026-05-23 - Memoizing List Items for WebSocket Updates
**Learning:** Frequent WebSocket updates (debounced at 100ms) can trigger expensive O(N) re-render cascades in list components like Markets and Wallet.
**Action:** Always wrap high-frequency list items like `PriceCard` and `TransactionItem` in `React.memo` and provide a `displayName` for better debuggability and lint compliance.
