## 2025-05-14 - [Price Component Re-render Cascade]
**Learning:** In a real-time crypto app where prices update every 100ms, components like `PriceCard` and their parent views (like `WalletScreen`) suffer from significant O(N) re-render cascades if not memoized. Even small list operations like `.slice(0, 5)` or `.map()` trigger new array allocations and child re-renders on every WebSocket tick.
**Action:** Always wrap frequent-update list items in `React.memo` and use `useMemo` for any derived arrays/objects in the parent component to stabilize references.
