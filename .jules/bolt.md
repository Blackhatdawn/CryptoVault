## 2026-07-01 - Optimizing Market Filter Complexity
**Learning:** Using `prices.indexOf(p)` inside a `filter` callback on the `prices` array created an O(N²) bottleneck in the `Markets` screen. Even with relatively small lists, this pattern can cause dropped frames during frequent WebSocket updates if the filtering logic is complex or the list grows.
**Action:** Always prefer using the `index` argument of array methods like `filter`, `map`, and `forEach` when the position of the element is needed, reducing complexity to O(N).
