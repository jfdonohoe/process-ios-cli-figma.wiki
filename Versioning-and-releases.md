Semantic Versioning, MAJOR.MINOR.PATCH, mapped to these names: **full release** (major), **point release** (minor), **dot release** (patch), and build-only bumps.
- **Full:** a redesign of the core flow, removing a feature, an irreversible data change, dropping devices, or a change to a core product rule.
- **Point:** a new feature or screen, a visible change to a flow that keeps its shape, an additive schema change, or a one-version iOS bump.
- **Dot:** bug fixes, performance, polish within the approved design, accessibility fixes. Internal-only changes are a dot release at most.

`MARKETING_VERSION` is always X.Y.Z. `CURRENT_PROJECT_VERSION` goes up for every installed or uploaded build and is never reused. Both are set in every configuration. The app shows its own version and build in Settings, read from `Bundle.main`. Before any release, TestFlight or App Store build, `/ios-version` proposes the number with reasons; the developer approves it before anything changes, then it goes into `CHANGELOG.md` and an annotated `vX.Y.Z` tag.
