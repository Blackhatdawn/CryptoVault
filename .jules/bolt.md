## 2026-06-19 - Memoization of high-frequency list items
**Learning:** Frequent WebSocket updates (100ms debounced) in this codebase trigger O(N) re-render cascades in lists (Markets, Wallet) because the global state change causes all children to re-evaluate. React.memo is critical for these high-frequency items to keep the Main Thread idle.
**Action:** Always wrap frequently updating list items (like PriceCard or TransactionItem) in React.memo and ensure they have a displayName for devtool clarity.
