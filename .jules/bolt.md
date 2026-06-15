## 2025-05-15 - [O(N^2) Filter and Frequent Re-renders]
**Learning:** Found that 'MarketsScreen' used 'prices.indexOf(p)' within a filter loop, creating O(N^2) complexity on every render. Additionally, the 100ms WebSocket price updates caused massive re-render cascades in the price list because 'PriceCard' was not memoized.
**Action:** Always check for 'indexOf' or similar O(N) operations inside loops/filters. Wrap list items in 'React.memo' when dealing with high-frequency state updates to ensure only items with changed data re-render.
