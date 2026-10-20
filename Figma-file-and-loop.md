Figma is where a screen is decided. Code builds what was approved, and Figma is then synced to match what was built. One file per app, named `<App> – App Screens`, with five pages:
- **🛳️ Production:** the screens as currently built. Changed only in the sync step.
- **✅ Approved:** designs signed off and waiting to be built, in sections named `Approved - <topic> (YYYY-MM-DD)`.
- **🚧 WIP:** all exploration, one dated section per piece of work. Claude works here unless told otherwise.
- **🗄️ Archive:** sections after they are built and synced. Never deleted.
- **🧱 Components:** the component library, bound to variables that mirror `Theme.swift`.

**The loop:**
1. **Explore** on WIP.
2. **Approve:** the section moves to Approved. **Approval is visual only and is not an instruction to code.** Approved sections may stack up.
3. **Build** in SwiftUI, only when the developer explicitly says to code it. That covers everything on Approved unless they name sections.
4. **Verify** in the running app, not just in tests. Before syncing, export the Approved section with `tools/figma-frame-spec.js` and run `design-sync-reviewer` on it. Sync only on its PASS, which on an Approved spec means no finding at all.
5. **Sync** the matching Production frames to the built design.
6. **Archive** the Approved section.

**Accessibility fixes:** a fix that changes how a screen looks (a new colour or token value, a visibly bigger control, a text-style change or a layout that reflows at large sizes, a label or symbol beside a colour-only state, the reduced form of an animation) goes through this loop too, whether or not `accessibility-reviewer` found it. Step 1 is a WIP section named `Accessibility - <screen> (<YYYY-MM-DD>)`, with frames `<screen> - Before` and `<screen> - After (accessibility)`, and a note beside each After frame saying what changed, why, and the measurement against the rule (a contrast ratio from `tools/contrast-ratio.sh` against 4.5:1 or 3:1, or a target size against 44 pt). Spoken-only fixes (labels, traits, values, grouping, hiding decorative images, an invisible larger hit area) go straight to code.

**Conventions:** stack sections at x = 0 with a 200 px gap; frames at device width (393 for iPhone); Inter for text; list pages through `use_figma`; revise WIP frames in place; base Production edits on clones; after a section grows, re-check the whole page by comparing node bounds.
