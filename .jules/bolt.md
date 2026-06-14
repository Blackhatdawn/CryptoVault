## 2025-03-24 - [Optimization Pattern] Frequent WebSocket Updates vs Render Cascades
**Learning:** Frequent (100ms) WebSocket updates in `useLivePrices` trigger global state changes that cause O(N) re-renders of all list items in `WalletScreen` and `MarketsScreen`, even if the specific data for an item hasn't changed.
**Action:** Always wrap leaf list items like `PriceCard` and `TransactionItem` in `React.memo` when data is supplied via a high-frequency streaming hook. Assign `displayName` to ensure they pass linting and are identifiable.
