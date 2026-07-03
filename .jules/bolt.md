# Bolt's Performance Journal
## 2026-07-03 - [Optimized History Screen Derived Data]
**Learning:** The History screen was performing multiple O(N) operations (filtering and two separate reductions) on every render, even when the underlying transaction data hadn't changed. Combining these into a single pass with `reduce` and wrapping them in `useMemo` significantly reduces CPU cycles during frequent re-renders.
**Action:** Always look for multiple array traversals in render functions and consolidate them into a single memoized pass when possible.
