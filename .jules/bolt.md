## 2024-05-22 - [Optimized Price List Rendering]
**Learning:** Frequent WebSocket updates (100ms debounced via useLivePrices) create a significant re-render bottleneck when multiple price cards are visible.Standard FlatList re-renders items aggressively on array reference changes.
**Action:** Use React.memo on PriceCard to prevent unnecessary re-renders of items whose data hasn't changed. Upgrade to FlashList for better view recycling and memoize derived arrays (like topPrices) in parent components to prevent cascading re-renders.
