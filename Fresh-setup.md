`SETUP.md` lists everything the process runs on, in install order, so a new Mac can be set up from it. Each item is marked required, situational or optional, with usage figures from the reference setup: one developer running the process on three apps for a month.

- **Accounts:** Anthropic (Claude Code; Opus as the default model on the reference setup), GitHub, Figma, the Apple Developer Program for device installs and releases, and Google (Drive and Docs) only for apps whose repository is private.
- **Mac apps:** Xcode 26 (`xcodebuild`, Simulator, `simctl`, `devicectl`, `xcresulttool`, `swift-format`, `swiftc`); SF Symbols for the icon pipeline. The Figma desktop app is optional for Claude, which uses the remote Figma server.
- **Command-line tools:** Claude Code, `git`, `gh`, `jq` (every hook depends on it), Node with `npx` (starts XcodeBuildMCP), `python3` (the agent benchmarks and three tools) and XcodeGen for apps generated from a `project.yml`.
- **MCP servers:** `xcodebuildmcp` with the `simulator` and `ui-automation` workflows, and the remote `figma` server, both required; `context7` optional, for current library documentation.
- **claude.ai connectors:** Google Docs and Google Drive for private-repository wikis; Claude in Chrome optional, for viewing finished pages.
- **Plugins:** none needed.
- **Your setup:** fill in `~/.claude/ios-setup.local.md`.
- **Settings:** merge `hooks/settings-hooks.json` and run `tests/hooks-test.sh`; allow `xcodebuild`, `simctl`, `devicectl` and the XcodeBuildMCP tools. The lint and build-gate hooks stay off until a repository opts in.
- **macOS:** Accessibility permission for the terminal only if the `sim-drive.py` fallback is needed; Developer Mode on each test iPhone.
- **Audit your own machine:** `tools/tool-usage-report.py` counts the tool calls in your session transcripts per MCP server, skill, plugin and process tool. Compare it with what is configured, record each item's purpose in your setup file, and remove what isn't needed. On the reference setup that was the Playwright and Chrome DevTools servers, the Figma desktop app's local MCP server, a server entry with a placeholder path, the `swift-lsp` plugin and old allow rules.
