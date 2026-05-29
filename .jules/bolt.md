## 2025-05-15 - [Price Update Optimization]
**Learning:** Frequent WebSocket updates (every 100ms) in high-frequency trading apps cause O(N) re-render cascades if list items are not memoized. Even small component trees can block the JS thread when many updates arrive simultaneously.
**Action:** Always wrap high-frequency list items (PriceCard, TransactionItem) in `React.memo` and use `FlashList` for heavy lists to maintain 60fps during price volatility.

## 2025-05-15 - [Derived Data Memoization]
**Learning:** Common patterns like `prices.slice(0, 5)` or `.map()` inside the render body create new object references on every render, which breaks memoization of child components even if the data hasn't changed.
**Action:** Use `useMemo` for any array transformations or filtering logic that depends on frequently updating state.
