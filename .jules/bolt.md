## 2025-05-14 - [PriceCard re-render bottleneck]
**Learning:** Frequent WebSocket updates (100ms debounced via useLivePrices) cause all `PriceCard` components in lists to re-render on every tick. In screens like `WalletScreen` and `MarketsScreen`, this creates a significant performance overhead as the number of tracked coins grows.
**Action:** Wrap `PriceCard` in `React.memo` to prevent O(N) re-render cascades. Ensure components have an explicit `displayName` to satisfy linting and debuggability.
