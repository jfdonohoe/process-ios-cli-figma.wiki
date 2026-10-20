Production screens are captured from the real app in the simulator, in every state it can be in, so every app keeps a simulator-only demo mode from day one.
- **Sample-data seeder:** DEBUG simulator builds only, run with `-<App>SampleData`. It covers every entity, status and variant the UI distinguishes, several weeks of history, at least one in-progress or abandoned item, referenced files, and faked hardware and account state.
- **Flow harness:** `-<App>SampleFlow=<screen>` renders screens that need live hardware or a running process from the real views.
- **Clearly marked and safe:** `sample-` ID prefix, a sample version string, idempotent, never compiled for device.
- **Capture:** iPhone 16 (393 pt), `xcrun simctl io <udid> screenshot`. Navigate with XcodeBuildMCP's UI-automation tools: first check that the `ui-automation` workflow is enabled and that `snapshot_ui` returns elements; if not, walk the developer through enabling it (`XCODEBUILDMCP_ENABLED_WORKFLOWS` in the server entry or `.xcodebuildmcp/config.yaml`, then restart); only if that fails, fall back to `tools/sim-drive.py`. Capture the empty states too.
- **Tests run on a clean simulator:** uninstall the app before a test run, because seeded data breaks UI tests that expect empty states.
- **Keep it current,** and record the launch arguments and capture steps in the project CLAUDE.md.
