**Describes:** [process-ios-cli-figma](https://github.com/jfdonohoe/process-ios-cli-figma), branch `main` @ `b06cb12` (2026-10-20). The repository is authoritative; this wiki is a synthesis of it. Use the sidebar to navigate.

A working process for designing and building iOS apps with Claude Code from the terminal, with Figma as the design source: Figma-driven design, Xcode builds and tests through XcodeBuildMCP and `xcodebuild`, simulator demo state for accurate screenshots, specialist reviewer agents with measured benchmarks, hooks for the rules that must always hold, and the practices that keep token cost down.

It applies to every iOS app the developer builds, including an existing project that becomes one. It is a recommended default: Claude proposes it and the developer picks what to adopt for each app. It was proven on three projects, cited as case studies: **Sets** (a workout tracker), **Breathe** (a meditation app) and **RingKit** (a Bluetooth wearable SDK with signal processing and on-device ML).

The two practices to replicate first are Figma-driven development and the agent setup. Everything else supports them.

Every practice is tagged with its origin:
- **[Sets]** learned on Sets, with the evidence named.
- **[Breathe]** learned on Breathe.
- **[RingKit]** from RingKit's agent setup.
- **[general]** standard practice, not yet tested on one of these apps.
- **[suggested]** an idea not yet built or benchmarked.
