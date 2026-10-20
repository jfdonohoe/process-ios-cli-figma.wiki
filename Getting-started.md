On a new machine, start with [[Fresh setup|Fresh-setup]] (`SETUP.md`). Then clone the repository anywhere and run `./install.sh`. It checks the prerequisites and warns about any that are missing, then symlinks the standard, the example global `CLAUDE.md`, the skills, hooks, tools, global agents, the four built reviewers and the evals into `~/.claude`, backing up any real file it replaces into `~/.claude/.pre-repo-backup/<timestamp>/`. It builds the two Swift tools and creates `~/.claude/ios-setup.local.md` from the template for your own values. Then merge `hooks/settings-hooks.json` into `~/.claude/settings.json` and run `tests/hooks-test.sh`.

`claude/CLAUDE.md` is linked over your global `~/.claude/CLAUDE.md`. It is the reference developer's own rules, in the first person: read it and make it yours, or drop that link from `install.sh`.

Because `~/.claude` points into the repository, an edit made through either path shows in `git status`. Commit changes to the standard in the repository.

**Your setup.** A few values differ per developer: the bundle ID prefix, the projects folder, the apps under the standard, the GitHub owner and the private-wiki location. They live in `~/.claude/ios-setup.local.md`, outside the repository, and the standard reads them from there. Ledger answers you don't want public go in `~/.claude/ios-project-standard.local.ledger`, which the hooks also read.

**How Claude uses the standard:**
1. When a project becomes an iOS app, check it against the Day one items and report what is missing.
2. Ask which items to set up; don't apply them unasked.
3. As the project grows, propose specialist agents when a subsystem with its own failure modes appears.
4. Raise the device-install and release checklists when the project reaches those points.
5. When a new agent, skill, hook or process step appears, ask whether to add it to the standard, and record the answer in the ledger either way.
