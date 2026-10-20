- `swift-reviewer` after edits; `regression-reviewer` after revisions.
- **`splitaudit`** runs one auditor per kind of problem (history and data integrity, user flows and state, performance, config and build) with `dead-code-finder` alongside, then a boundary run, a merge with verified P0/P1 items, and a report in `_reports/`. One round by default (about 1.2M tokens); `splitaudit 3` before migrations, releases or big refactors.

**Before first device install:**
- Final bundle ID.
- A versioned schema with a safe store-open failure path.
- Export with its completeness test.
- Gated dev tools.
- Usage strings.

**Before first release:**
- A green suite and `regression-reviewer` PASS.
- `splitaudit 3` with its P0/P1 items resolved.
- Production matching the build.
- The wiki stamped with the release.
- The version approved.
- A privacy manifest.
- An accessibility pass, for full releases only: `accessibility-reviewer` PASS, then VoiceOver and the largest text size on a device. Point and dot releases skip it.
- A fresh `.fig` export.
