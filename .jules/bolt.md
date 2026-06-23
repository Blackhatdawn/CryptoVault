## 2026-06-23 - [Memoization Strategy for WebSocket Updates]
**Learning:** The 'useLivePrices' hook in this codebase implements an immutable update pattern that preserves reference equality for unchanged symbols. This makes 'React.memo' on list items (like PriceCard) extremely effective, as they will skip re-rendering entirely during high-frequency (100ms) updates unless their specific symbol was updated.
**Action:** Always wrap high-frequency list items in 'React.memo' when the parent state update pattern preserves item reference equality.
