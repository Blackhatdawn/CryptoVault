## 2025-05-13 - [O(N²) Filter Bottleneck]
**Learning:** Found an $O(N^2)$ bottleneck in the Markets screen where a list filter used `prices.indexOf(p)` to determine the top 10 items. This triggered a linear scan for every item during every render/filter cycle, which is particularly expensive during live WebSocket price updates.
**Action:** Utilize the built-in index parameter in array method callbacks (e.g., `.filter((item, index) => ... )`) instead of searching for the index manually. Reduced complexity from $O(N^2)$ to $O(N)$.
