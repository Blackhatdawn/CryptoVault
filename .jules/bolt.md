## 2026-07-05 - Optimized Markets Filter
**Learning:** Using `Array.indexOf(item)` inside a `.filter()` callback creates an O(N²) complexity bottleneck as it performs a linear search for every element.
**Action:** Always use the second argument (index) of the `.filter((item, index) => ...)` callback for position-based filtering to maintain O(N) complexity.
