# Bolt's Performance Journal

## 2025-05-15 - [Initial Entry]
**Learning:** High-frequency WebSocket updates (100ms) for price data can cause significant UI thread pressure if components and derived data aren't properly memoized.
**Action:** Always wrap frequently updated list items (like `PriceCard`) in `React.memo` and memoize derived arrays/objects in screens.
