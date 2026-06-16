## 2025-05-14 - [Markets Screen Optimization]
**Learning:** Found an $O(N^2)$ bottleneck in the Markets screen filtering logic. Using `prices.indexOf(p)` inside a `.filter()` loop causes redundant scans of the array for every item. This is particularly impactful for live data feeds (WebSockets) that trigger frequent re-renders.
**Action:** Always use the `index` parameter provided by array methods like `.filter()`, `.map()`, and `.forEach()` instead of calling `.indexOf()` on the parent array. This ensures $O(N)$ complexity for list processing.
