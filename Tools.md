- **`sim-drive.py`:** fallback only, when XcodeBuildMCP's UI automation can't be enabled: tap, drag-scroll and screenshot the Simulator by posting mouse events on its window. It finds the Simulator window itself.
- **`sf-symbol-match`:** finds an SF Symbol's private-use code point by rendering it and matching it against every glyph in `SFSymbolsFallback.otf`, because the SF Symbols app ships no name table.
- **`sf-symbol-export`:** exports glyph outlines by code point as SVG, at weight 400 (590 for tab icons).
- **`sf-symbolset-extract.py`:** pulls one weight layer out of a custom `.symbolset` SVG.
- **`figma-frame-spec.js`:** a read-only `use_figma` script that exports a section's frames as JSON (copy, order, fills with variable bindings or hex, type sizes, component variants and props, with system chrome collapsed) to `_reports/design-sync/`, for `design-sync-reviewer`.
- **`contrast-ratio.sh`:** WCAG contrast between a foreground and a background colour, given as `#RRGGBB` or as colorset components, with an optional foreground opacity. It prints the ratio and pass or fail at 4.5:1 and 3:1, writes nothing, and is used by `accessibility-reviewer`.
- **`preview-candidates-report.sh`:** totals the preview tracker's log (`~/.claude/preview-candidates.jsonl`): the simulator runs logged, and the ones a SwiftUI preview would have replaced, with reasons. It writes nothing and is used in the monthly review.
- **`tool-usage-report.py`:** counts the tool calls in the Claude Code session transcripts per MCP server, skill, plugin and process tool (calls, sessions, last used), to see what a setup actually uses. It writes nothing.

Upload SVGs to Figma with `upload_assets` rather than pasting them into scripts, then move each vector into its icon component.
