# Local-timezone calendar boundaries

Part of the app-wide plan in `expense-tracker-fe/progress/ui-polish-and-data-fixes.md` (approved 2026-12-13).

Problem: the container runs in UTC, so `period=today|week|month|year`, `startDate/endDate`,
`year/month` and category `monthlySpent` cut days at 05:30 IST.

- [x] `APP_TIMEZONE` config (default `Asia/Kolkata`), `time/tzdata` embedded for distroless.
- [x] Expense list/export filters compute boundaries in that location; `year/month` uses a range (index-friendly) instead of `EXTRACT` on UTC.
- [x] Category monthly spend uses the same month boundary.
- [x] `currency` query filter on the expense list (app's currency filter was client-side over one page, so totals were wrong).
- [x] Docs: API_EXAMPLES.md, CLAUDE.md env list.
- [ ] Deploy on homeserver (branch `fix/local-timezone-boundaries`), verify totals vs SQL.
- [ ] Commit after user confirmation.

Out of scope (per review): account balance drift — accounts feature is slated for removal.
- [x] Stable paging: `ORDER BY date DESC` alone was non-deterministic (many rows share a timestamp), so OFFSET pages repeated and skipped rows (2026 summed ₹3,66,005 client-side vs ₹3,66,352 actual). Added `created_at, id` tiebreakers; verified 287 unique rows, ₹3,66,352.
