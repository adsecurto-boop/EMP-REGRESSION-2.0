## 2026-09-01 - Buffer.copy row templating for custom raw PNG generation
**Learning:** Per-pixel array assignments in custom PNG generation loops overhead in Node.js. Pre-allocating row pattern buffers and copying row-by-row via `Buffer.copy()` provided a ~37% performance gain.
**Action:** Use `Buffer.copy()` for row-based or block pixel operations when generating images or manipulating byte arrays.
