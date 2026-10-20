Every app has one wiki describing what is on `main`, for a reader who wasn't in the conversations.
- **Public repository:** the GitHub wiki, one Markdown file per page, `Home.md` first and a `_Sidebar.md` for navigation.
- **Private repository:** a Google Doc named `<App> Wiki`, one H2 per page, its location recorded in the project's reference notes.
- **Every merge to main updates the wiki**, automatically and as part of the merge, whatever the merge shape.
- **Re-derive, never invent:** pages are rewritten from the repository's own documents and code; if those are wrong, fix them first.
- **Change only the pages the merge touched**, keep the heading structure, stamp the version or commit, and report changes page by page. A restructure needs approval first.
- **Log it in the changelog:** each merge adds its entry to the repository's `CHANGELOG.md` first, then the wiki's Changelog page is re-derived from it, newest first.
- **No names:** the wiki calls the person running the process "the developer" and the standard's owner "the author", and rewords a sentence rather than use a name.
