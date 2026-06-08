## 2024-05-23 - [Crypto Price List Optimization]
**Learning:** Frequent WebSocket updates (100ms) cause massive re-render cascades in lists using FlatList. Replacing FlatList with FlashList and memoizing item components significantly reduces main thread pressure.
**Action:** Always wrap list items in React.memo when data updates are frequent. Use FlashList for any list that might grow beyond 20 items for better memory recycling.
