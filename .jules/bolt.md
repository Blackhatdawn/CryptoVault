## 2025-05-14 - Optimized Market Filter Logic
**Learning:** Found an O(N²) complexity bottleneck in the market list filtering logic. Using `prices.indexOf(p)` inside a `.filter()` callback for the "Top 10" filter causes a redundant array traversal for every item during frequent (100ms) WebSocket price updates.
**Action:** Always prefer using the `index` parameter provided by the array iteration methods (`map`, `filter`, `forEach`) instead of `indexOf` or other manual lookups when the position is already available.
