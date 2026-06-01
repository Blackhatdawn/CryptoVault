## 2026-06-01 - [Price Update Memoization]
**Learning:** Frequent WebSocket updates (100ms debounced via useLivePrices) require list items like 'PriceCard' and 'TransactionItem' to be wrapped in React.memo to prevent O(N) re-render cascades. Even small derived state calculations (e.g., .slice, .find) in the parent component can cause significant performance degradation when executed at this frequency.
**Action:** Always wrap price-driven list items in React.memo and useMemo for derived arrays in dashboard components to maintain 60fps on mobile.
