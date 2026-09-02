## 2026-09-02 - Pre-computing Derived Items in React List Views
**Learning:** Computing string operations (such as `.toLowerCase()`, `.endsWith()`, `.includes()`, and `encodeURIComponent()`) inside React list render loops (`.map()`) or repeated filtering callbacks creates measurable rendering overhead as list size grows.
**Action:** Always pre-compute derived metadata (e.g. `isImg`, `isEV`, `fileUrl`, `fnLower`) in a single `useMemo` wrapper (`processedFiles`) before passing items to filter or rendering loops.
