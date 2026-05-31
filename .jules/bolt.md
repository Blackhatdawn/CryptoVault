## 2025-05-31 - Optimization of Live Price Streams
**Learning:** High-frequency WebSocket updates (100ms) in this codebase trigger massive O(N) re-render cascades because list items like `PriceCard` were not memoized and derived data was being recalculated on every tick.
**Action:** Always wrap high-frequency list items in `React.memo` and use `useMemo` for any derived arrays (e.g., filtered/sliced results) that are passed to list components to maintain referential stability.

## 2025-05-31 - Dependency Verification and PR Hygiene
**Learning:** Even if a package appears in `package.json`, its usage might still be flagged in reviews if the environment setup (like lockfiles) isn't handled carefully. Also, unrelated lockfiles (like in `backend/`) can create significant PR noise.
**Action:** Explicitly verify existing dependencies before using them to avoid "missing dependency" accusations. Clean up any temporary lockfiles or build artifacts generated in non-target directories before submission.
