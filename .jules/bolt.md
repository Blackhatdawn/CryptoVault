## 2025-05-15 - Frequent WebSocket updates vs List Performance
**Learning:** Frequent WebSocket updates (100ms debounced) in this codebase trigger O(N) re-render cascades in large lists. Even with debouncing, rendering dozens of unmemoized items simultaneously causes noticeable UI lag during scrolling.
**Action:** Always wrap list items (like `PriceCard`) in `React.memo` and prioritize `@shopify/flash-list` over `FlatList` for screens that handle real-time data streaming.
