1. **One session per piece of work:** `/clear` once the memory note is written, or `/compact` mid-task. Every turn resends the whole conversation.
2. **Figma from Components only, checked by measurement;** screenshot one screen at half scale only to confirm.
3. **Quiet builds:** fix warnings when they appear, read output through a filter, run tests into a result bundle and read only its summary, and run long builds in the background. Use XcodeBuildMCP's structured tools for builds and targeted tests, and the result-bundle summary for full runs.
4. **Reuse the tools** instead of re-deriving them.
5. **Read only what's needed:** the skill reads only the sections its argument names; always-loaded CLAUDE.md files hold rules and pointers, and procedures live in referenced files.
6. **Match the model to the work:** Sonnet or lower effort for mechanical work; Opus for design, diagnosis and data-safety calls.
7. **Approvals don't trigger builds,** which avoids build-and-revert cycles.
8. **`splitaudit`:** one round by default.
9. **Subagents only for parallel or isolated work,** with a narrow brief and a short table back.
10. **Upload large assets** to Figma instead of pasting them into scripts.
11. **Accessibility reviews only for full releases:** `accessibility-reviewer` and the device VoiceOver and large-text pass run before a major release, not for point or dot releases or on each new screen.
12. **Parallel sessions for independent work:** separate sessions on separate git worktrees, each with a small context, named with `/rename`.
