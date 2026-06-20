## 2026-06-20 - [Memoization Pattern for Live Data]
**Learning:** Frequent WebSocket updates (100ms debounced) in list components like the Market screen create O(N) re-render cascades. Wrapping individual list items in React.memo prevents these cascades when global state updates contain changes for only a subset of items.
**Action:** Always wrap high-frequency list items in React.memo and assign a displayName to satisfy linting and maintainability.
