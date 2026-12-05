# Changelog

### Fixed
- Scanner now shows file names with `/` on every OS (Windows showed `\`).
- Updated `pin-project-lite` from a yanked version.

All notable changes to this project are listed here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-05

### Added
- MCP server (`kavachkit mcp`) with `memory_search` and `memory_read` tools.
- The plugin now starts the MCP server through `.mcp.json`.
- Test that our own `.mcp.json` stays clean in the scanner.

### Security
- `memory_read` accepts only safe note names (letters, digits, `-`, `_`, `.md`),
  skips symlinks and large files, and hides secrets.
- The same reply for a refused name and a missing note, so files can't be probed.

### Changed
- First stable release: commands and config formats are now stable.
- README updated for v1.0.0, with the MCP tools and `cargo install kavachkit`.

## [0.6.0] - 2026-11-21

### Added
- Scanner flags MCP servers that download and run code (npx, bunx, uvx, pnpm dlx,
  yarn dlx, pipx run) without an exact version. Version ranges like `^1.4`, `~1.4`,
  `1.x` and `latest` count as not pinned, because they can pull new code at any time.
- Scanner reports MCP files it can't read as JSON (a low finding), instead of
  silently skipping them.

## [0.5.0] - 2026-11-06


First public release.

### Added
- **Guard hook**: blocks reading or changing `.env` secrets and changing Claude's own
  `.claude/` config, across Bash, Read, Edit, Write, MultiEdit, NotebookEdit, Grep and Glob.
- **Warn hook**: points out leftover debug lines after edits.
- **Memory**: a short note after each reply, loaded at session start, with secrets hidden;
  plus `/kavachkit:save-session` for richer summaries.
- **Scanner** (`kavachkit scan`): finds secrets, risky hooks, over-wide permissions,
  risky MCP servers, prompt-injection phrases, invisible characters and hidden comments.
- **Installer**: `install`, `uninstall` and `doctor`, with `--dry-run`.
- **Claude Code plugin** with a marketplace, and fail-closed hooks.
- Rules, the `kavachkit-tdd` and `kavachkit-review` skills, and a read-only reviewer agent.
