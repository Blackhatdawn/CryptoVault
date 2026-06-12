## 2026-06-12 - [FlashList and Memoization Optimization]
**Learning:** Combining FlashList with React.memo is essential for screens receiving high-frequency WebSocket updates (100ms debounces). Without memoization, FlashList still triggers re-renders for every item on every update, negating virtualization gains.
**Action:** Always pair virtualization (FlashList) with component memoization (React.memo) when handling live data streams to ensure O(1) instead of O(N) re-render cost per tick.
