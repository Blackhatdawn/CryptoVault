## 2026-06-04 - [Memoization Strategy for Live Lists]
**Learning:** In screens with frequent WebSocket updates (like live prices), memoizing derived arrays (e.g., `prices.slice(0, 5)`) using `useMemo` is as critical as memoizing the child components themselves. Without `useMemo` on the array, the reference changes every tick, forcing children (even if memoized) to re-evaluate or the list to re-render.
**Action:** Always wrap filtered or sliced results from a high-frequency state (like live prices) in `useMemo` before passing them to list components or mapping over them.
