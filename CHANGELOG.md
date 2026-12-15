# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.3] - 2026-12-15

### Fixed
- Claude Code's runtime folders (`daemon`, `rm-guard`, `state`) were treated
  as shared content: a new account got them as links to the primary account,
  and `ccv doctor` reported an account's own copies as "not shared". They now
  stay per account, like Claude Code creates them.
- A per-account entry that an older `ccv` linked to the primary account loses
  that link on the next launch. Only the link is removed: the primary
  account's data is untouched and Claude Code creates the account's own copy.

## [0.3.2] - 2026-12-15

### Fixed
- Local-scope MCP servers (added with `claude mcp add` inside a project) were
  kept per account, so a project lost them when opened under another account
  and a new account started without any. `ccv` now syncs them for every
  project the same way as user-scope servers (union by name, the primary
  wins), and `ccv doctor` reports the difference.
- `claude mcp remove` removed the server in one account only, and the next
  launch restored it from another. It now runs in every account.

### Security
- The MCP sync passed server definitions to `jq` as a command-line argument,
  where other local processes could read them (`ps`) while it ran. A
  definition can hold credentials in `env` or `headers`. They now go through
  stdin.

## [0.3.1] - Unreleased

### Fixed
- `sessions` counted one Claude Code process twice after `/clear` or
  `/resume` (its session ID changes); it now counts distinct live processes.
- Running the installer from an extra `ccv` account replaced the shared
  `settings.json` link with a private copy and asked about a "different"
  status line that was the same file. It now edits the link target and
  recognizes its own status line through any path.
- `ccv` restores shared files that Claude Code saved as a private copy in an
  extra account (write-then-rename): identical copies are relinked, a newer
  copy becomes the shared file, replaced copies are kept under
  `~/.local/state/cc-vitamins/healed/`. Claude's own bookkeeping files
  (`.last-update-result.json`, `.cc-writes`) stay per account.

## [0.3.0] - 2026-11-03

### Added
- Several Claude accounts in one Claude Code (`ccv`). Every account shares
  skills, plugins, MCP servers, settings, memory and sessions with the primary
  config directory; only the login and organization policy differ.
  `ccv add` creates an account and logs in, `ccv route` / `ccv default` pick
  the account per folder, `claude --account <name>` launches one-off, and
  `! ccv use <name>` inside a session resumes the same session under another
  account. See `docs/ACCOUNTS.md`.
- `account` segment at the start of line 1 (`● personal Pro`), shown only with
  two or more accounts. Never shows email, organization names or IDs.

## [0.2.0] - 2026-10-25

### Added
- `version` segment at the end of line 1: the running Claude Code version
  (`cc v2.1.296`), dim. Remove `version` from `CC_VITAMINS_LINE1` to hide it.

### Project
- Releases are automated: merging a PR that bumps `VERSION` tags and
  publishes the release. Added `SECURITY.md` and Dependabot for Actions.

## [0.1.0] - 2026-10-25

### Added
- Initial release of cc-vitamins, a two-line Claude Code status line.
- Plan-aware output: Pro/Max 5h/7d windows with a reset countdown (`↻2h10m`),
  `≈` on dollar figures for subscribers (API-equivalent estimate, not a bill),
  gateway spend limit with percentage fallback and period.
- Rows wrap between segments to fit `COLUMNS`.
- Locale-independent number formatting (works under de_DE, uk_UA, etc.).
- Line 1 ("where am I"): vim mode, directory, git branch + dirty marker,
  worktree, agent, session name, model, effort, fast mode, duration, +/- lines.
- Line 2 ("what it costs"): context bar with per-turn delta, prompt cache hit
  ratio and warm/cold state with time-to-expiry, active-session count, session
  cost (today vs all-time), today's cost across all sessions via ccusage
  (cached, stale-while-revalidate, opt-in npx fallback), spend limit, and
  5h/7d rate limits.
- Single-pass stdin parsing: one jq invocation emits shell-quoted assignments.
- Configuration via `${XDG_CONFIG_HOME}/cc-vitamins/config` and `CC_VITAMINS_*`
  environment variables, including per-line segment toggles and ordering.
- `install.sh` with `--dry-run`, `--uninstall`, `--force`, and `--help`; backs
  up `settings.json`, preserves all other keys via an atomic jq write, sets
  `refreshInterval: 60`, and keeps the original statusLine across re-installs.
- Portable across macOS (BSD) and Linux (GNU); `#!/bin/sh`, shellcheck-clean.
- `NO_COLOR` support, test suite, and CI on ubuntu-latest and macos-latest.
