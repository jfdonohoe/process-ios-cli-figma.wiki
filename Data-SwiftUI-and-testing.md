**Persistence (SwiftData):**
- `VersionedSchema` and `SchemaMigrationPlan` from day one.
- Never `fatalError` when the store fails to open.
- A migration test against the last released build's store.
- A checked-in fixture store for every schema version, with synthetic rows only, opened through the versioned container on every test run. When versioning is added to an app that already has data, V1 is usually the live model types; a comment beside the models says so, and V1 is frozen into nested copies before the next stored change. [Breathe]
- Recorded history is append-only.
- Backup/export early, with a completeness test.
- No silent `try? context.save()`.
- Seed data kept separate from real data.
- Destructive dev tools debug-only and confirmed.
- Copy the whole store directory, `-wal` included.

**SwiftUI patterns that avoid known bugs:**
- One enum-driven presentation per view.
- `.borderless` buttons in multi-button `List` rows.
- Depend on a bumped scalar for to-many changes.
- No fetches in `body`.
- Split lines on `unicodeScalars`.
- A `safeAreaInset` keyboard Done bar.
- The `.ambient` audio category is muted by the Silent switch.

**Testing:**
- A unit-test target from the first model.
- The full suite plus `regression-reviewer` PASS before anything is called done.
- Check features in the running app.
- Device truth comes from the device.
- Never debug launch artwork by eye.
- A physical-device checklist for hardware behaviour.
- **Cheapest visual check first:** the simulator demo state for a screen, a click-through only for a full flow. Every view has a `#Preview` with sample data, so the developer can check one view in Xcode's canvas. Apple's Xcode MCP (RenderPreview) was removed on 2026-10-20, because Xcode asked for access again every session and it had never been called; the preview tracker (see [[Guardrails and quality gates|Guardrails-and-quality-gates]]) records the simulator runs a preview would have replaced, so the decision can be revisited.
