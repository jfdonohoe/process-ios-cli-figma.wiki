What changed on `main`, newest first, derived from `CHANGELOG.md`. Every merge adds its entry there first, then here.

### 2026-10-20
- **Added:** standard §4, a checked-in fixture store for every schema version, opened through the versioned container on every test run, and a comment beside the models when V1 points at the live model types. (b06cb12)
- **Added:** `tools/tool-usage-report.py`, which counts what a Claude Code setup actually uses, from its session transcripts. (ecec461)
- **Added:** `SETUP.md`, everything a fresh Mac needs for the process (accounts, apps, command-line tools, MCP servers, claude.ai connectors, plugins, hooks, permissions), each marked required, situational or optional from transcript usage; see [[Fresh setup|Fresh-setup]]. (7495f4d)
- **Added:** `install.sh` checks the prerequisites and warns about missing ones, and links the four built reviewers into `~/.claude/agents`, which had been linked by hand. (7495f4d)
- **Added:** `CHANGELOG.md` and this page; standard §11 now gives every app's wiki a Changelog page.
- **Added:** the preview tracker (`hooks/preview-candidate.sh`, §13.6) and `tools/preview-candidates-report.sh` for the monthly review; `tests/hooks-test.sh` now has 18 checks. (38b799c, ba9b48d)
- **Added:** `release-readiness-checker` (4-case benchmark), a static release gate, and `accessibility-reviewer` (6-case benchmark), with `tools/contrast-ratio.sh`; visual accessibility fixes go through a Figma before/after WIP section first. (4c77595)
- **Added:** `design-sync-reviewer` (6-case benchmark), which compares built SwiftUI with a Figma frame spec, and `tools/figma-frame-spec.js`, the export it reads. (d8f6575)
- **Changed:** made public as `process-ios-cli-figma` (renamed from `ios-best-practices`). Every file speaks of "the developer"; per-developer values move to a Your setup block kept in `~/.claude/ios-setup.local.md`; the case-study apps are Sets, Breathe and RingKit. (ecec461)
- **Changed:** this wiki moved from a Google Doc to the GitHub wiki, because the repository is public (§11.1).
- **Changed:** `SETUP.md` describes a generic fresh setup with the reference setup's usage figures, and a procedure for auditing an existing machine. (ecec461)
- **Changed:** `hooks/settings-hooks.json` uses `$HOME` paths; the benchmark builders find their own folder; the ledger hooks also read a private local ledger. (ecec461)
- **Changed:** the wiki uses no names: "the developer" for the person running the process, "the author" for the standard's owner. (ffb1fcf)
- **Changed:** `README.md` and `tools/README.md` list the preview-tracker report and all four hook events. (ba9b48d)
- **Changed:** simulator UI automation checks XcodeBuildMCP's `ui-automation` workflow first; `tools/sim-drive.py` is only a fallback. (d4e070d)
- **Changed:** accessibility reviews run only before a full (major) release, including the first; point and dot releases and new screens skip them. (2741807)
- **Changed:** `accessibility-reviewer` checks dark appearance only when the project states it supports dark mode. (7d63bd4)
- **Removed:** unused MCP servers and plugins from the reference setup (Playwright, Chrome DevTools, the Figma desktop server, a broken placeholder entry, `swift-lsp`) and stale allow rules. (7495f4d)
- **Removed:** Apple's Xcode MCP (`xcrun mcpbridge`, RenderPreview), because Xcode re-asked for access every session and it had never been called; the cheapest-visual-check rule no longer names it. (38b799c)

### 2026-10-19
- **Added:** `schema-migration-reviewer` (5-case benchmark) for SwiftData model, schema, migration, container and export changes. (b4a1b68)
- **Added:** the one-shot next-session hand-off hook. (c872f89)
- **Added:** §13 guardrails as hooks, spec before code, modern Swift preferences, §14 evaluating the process and `tests/hooks-test.sh` (16 checks); also §2.4 semantic colours, §3.2 finding triage, §6 cheapest visual check, §12 MCP builds and parallel sessions. (fa86dd7)
- **Added:** the project wiki link in the README. (6a85509)
- **Added:** the initial import: the standard, skills, hooks, tools, agents and evals, with `install.sh` linking them into `~/.claude`. (5c7bb8c)
