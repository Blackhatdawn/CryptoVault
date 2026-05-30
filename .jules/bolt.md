# Bolt Performance Journal ⚡

This journal records critical performance learnings and patterns discovered in the CryptoVault codebase.

## 2025-05-14 - WebSocket Update Rendering Pattern
**Learning:** The application uses a high-frequency (100ms debounced) WebSocket price update mechanism via `useLivePrices`. Components rendered in screens using this hook (like `PriceCard` in the Markets and Wallet screens) are subject to high re-render pressure. Standard `FlatList` can become a bottleneck when dealing with rapid updates and large lists.
**Action:** Always wrap price-dependent list items in `React.memo` and prioritize `FlashList` for lists displaying live price data to maintain 60 FPS.
