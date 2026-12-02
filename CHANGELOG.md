# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.5.1] - 2026-12-02

Version 0.5.0 was tagged on GitHub and was never published to npm. This
is the first npm release in the 0.5 series. The 0.5.0 notes below describe
the upgrade from 0.4.3.

### Fixed

- Publish to npm from the tag workflow using trusted publishing.

## [0.5.0] - 2026-12-02

Item reads require a user ID. Several previously ungated MCP writes now require
explicit confirmation. Favorite item reads include all item types by default.
The declared Node minimum is 20.18.1, the minimum already required by Undici.

### Added

- `jellyfin_health_brief` and `jellyctrl health-brief` summarize seven daily
  health sections with counts, bounded exceptions, and partial results.
- HTTP bearer tokens can be scoped to read, routine, or high-impact access.
  Each request uses its token's policy for tool discovery and calls, including
  batches. The legacy token still uses `JELLYFIN_MCP_REMOTE_MODE`.
- Library hygiene tools for compact item paging, missing metadata counts, and
  duplicate and multi-version candidates. The read commands are also available
  in the CLI. MCP can queue a confirmed item refresh with explicit replacement
  options.

### Changed

- Updated `@lidless-labs/effect-operator-kit` to v0.3.0. Tool results, including error
  results, are now capped at 90,000 UTF-8 bytes. An oversize result is cut with
  a `[truncated: output was N bytes, limit is M bytes ...]` marker and carries
  `structuredContent: { truncated: true, ... }`. Results under the cap are
  unchanged.
- The three annotation tiers (`READ_ONLY`, `NON_DESTRUCTIVE`, `DESTRUCTIVE`) are
  now built with the kit helper. Their meaning is unchanged; every tool now also
  carries explicit `idempotentHint` and `openWorldHint: false`, and reads carry
  `destructiveHint: false`.

### Fixed

- Continue Watching preview and clear accept up to 125 explicit item IDs.
  Queue scans require a page size of at least 25 and stop after four pages or
  125 items. Results report `truncated` when some entries could remain unread.
  Series scans apply those limits within the selected series. The cleanup
  that keeps the latest episode requires a complete series scan.
- The health brief keeps activity counts already read and reports the source
  as partial if Jellyfin returns a smaller total on a later page. An active
  library scan, including one that is cancelling, reports `inProgress: true`
  and `overdue: false`. An idle scan
  with a missing prior completion status reports `overdue: null`.
- `jellyfin_scan_library` requires confirmation for a full scan and queues a
  scoped refresh when given a valid library ID.
- Missing restart and update flags mean unknown. `jellyfin_get_status` returns
  `null` for these flags, and `jellyctrl status` prints `unknown` in text output.
- Upstream Jellyfin JSON reads are bounded at 2 MiB. Request diagnostics
  omit response bodies and query values.
- `jellyfin_mark_played`, `jellyfin_mark_unplayed`, and `jellyfin_unset_favorite`
  carry destructive annotations because they remove user state.
- `jellyfin_play_on_session` carries a destructive annotation because it can
  interrupt playback.
- Production dependency patches are refreshed, and the audit gate checks high
  and critical advisories in direct and transitive runtime dependencies.
- Continue Watching clears run at most four operations concurrently, preserve
  selection order, and report all successes and failures.
- `JELLYFIN_TIMEOUT` values outside the 1 to 2147483647 millisecond timer range
  warn and use the 30s default. Valid fractional seconds remain supported.

### Security

- `jellyfin_run_scheduled_task` requires `confirm: true` and carries a
  destructive annotation before starting a privileged server task.
- Public parse and transport errors use fixed messages without downstream
  response content, query secrets, or raw causes.
- Client requests reject redirects to prevent forwarding the API token.
  Configure the final Jellyfin server URL.

### Added

- `jellyfin_list_plugins` returns status counts and non-Active plugin summaries,
  with full plugin details available on request. The MCP surface now has 59 tools.

- `jellyfin_get_user` reads one user's password status, login/activity timestamps,
  and selected policy fields. Missing values return `null`. HTTP `observe` mode
  permits this read-only tool. The MCP surface now has 58 tools.
- `jellyfin_list_api_keys` and `jellyfin_list_devices` for read-only access
  inventory, with optional device filtering by user ID. Results include only
  inventory metadata and omit access tokens. Device output defaults to 50 rows.
  Both tools support HTTP observe mode. The MCP surface now has 61 tools.

- `jellyfin_get_favorite_items` — user's favorite items, with optional type
  filtering and pagination.
- Maintainer health files: `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`,
  GitHub issue templates (bug, feature, blank-issues-disabled config), and a
  pull request template with a no-PII / content-guard checklist.

### Changed

- `jellyfin_get_activity_log` supports pagination, date and user filters, severity,
  type, name, and sorting, and returns page offsets and item IDs. Client activity
  requests are capped at 200 entries.
- Routine playback commands, messages, account creation, played/favorite
  changes, and additive playlist or collection updates now require `confirm: true`.
- Playlist item reads return one page per call. Optional `limit` defaults to 100
  (maximum 100), and `startIndex` defaults to 0. MCP results include `startIndex`,
  `totalCount`, and per-item `playlistEntryId`. CLI `playlist` accepts `--limit`
  and `--start-index` for later pages.
- `jellyfin_get_item` requires `userId`, and CLI `jellyctrl item <itemId>`
  requires `--user <id>` for user-scoped item visibility and state.
- README rewritten to the adoption-upgrade standard: a what / why / how-it-differs
  lead, an npm version and CI badge, a prominent Website link, a copyable
  `npx -y jellyfin-mcp` MCP client config, a keyword-rich "What it does" section,
  and "Why not alternatives?" and "What jellyfin-mcp is not" sections.

## [0.4.0] - 2026-06-10

### Added

- 10 new tools since the v0.3.0 npm publish (46 to 56 total):
  - Continue Watching management: `jellyfin_preview_continue_watching_clear`,
    `jellyfin_clear_continue_watching`, `jellyfin_clear_series_continue_watching`,
    `jellyfin_clear_episode_continue_watching_except_latest`
  - Resume state and history: `jellyfin_set_resume_position`,
    `jellyfin_get_watch_history`, `jellyfin_get_user_item_data`
  - Bulk session control: `jellyfin_pause_all_sessions`,
    `jellyfin_stop_all_sessions`, `jellyfin_message_all_active_sessions`
- MCP tool annotations on all 56 tools: `readOnlyHint: true` on read-only
  tools, `destructiveHint: true` on destructive ones (user deletion, password
  reset, shutdown/restart, stopping sessions, resume-state clears, Quick
  Connect authorization), so MCP clients can route destructive calls to human
  approval. The `confirm: true` gate remains as a second layer.

### Fixed

- Strip the draft-07 `$schema` the MCP SDK stamps on tool schemas; Anthropic
  rejects it when the full tool set is sent (e.g. on subagent spawns).
- `JELLYFIN_TIMEOUT` is validated: non-numeric, zero, or negative values now
  warn on stderr and fall back to the 30s default instead of producing a NaN
  that aborted every request after ~1ms.
- Server name and version are derived from `package.json` instead of
  duplicated literals, so the advertised MCP version can no longer drift from
  the published package version.

### Security

- `JELLYFIN_VERIFY_SSL=false` now relaxes TLS certificate validation for the
  Jellyfin connection only, via a per-request undici dispatcher, instead of
  the process-global `NODE_TLS_REJECT_UNAUTHORIZED` which disabled validation
  for every outbound TLS connection.
- Upstream Jellyfin error response bodies are no longer returned to the MCP
  client; results carry the status summary only and the full body is logged
  to stderr for operators.
- `jellyfin_set_user_password` now warns (tool description and README) that
  the plaintext password transits the LLM conversation and provider logs.

### Changed

- CI: the test step no longer uses `continue-on-error`, so test failures fail
  the build and gate the publish job.

## [0.3.0] - 2026-04-22

### Added

- Discovery tools: `jellyfin_get_resume_items`, `jellyfin_get_next_up`,
  `jellyfin_get_similar_items`
- Quick Connect tools: `jellyfin_quick_connect_status`,
  `jellyfin_quick_connect_authorize` (confirm-gated)

### Fixed

- Reject blank IDs in tool arguments; redact Quick Connect codes from
  authorize error messages in every encoding.

### Changed

- Toolchain and SDK major upgrades (TypeScript 6, MCP SDK, vitest, tsup).

## [0.2.0] - 2026-04-20

### Added

- Deeper playback control: seek, next/previous track, volume, mute,
  audio/subtitle stream selection, cast/remote-play, send message
- User data writes: mark played/unplayed, set/unset favorite
- Playlists: list, create, get items, add, remove entries
- Collections: create, add, remove
- `confirm: true` gates on destructive and privileged operations

## [0.1.0] - 2026-04-19

### Added

- Initial scaffold: 20 MCP tools for Jellyfin covering system info,
  libraries, users, sessions, items, scheduled tasks, and activity log.

[Unreleased]: https://github.com/lidless-labs/jellyctrl/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/lidless-labs/jellyctrl/compare/v0.4.3...v0.5.0
[0.4.0]: https://github.com/lidless-labs/jellyctrl/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/lidless-labs/jellyctrl/releases/tag/v0.3.0
[0.2.0]: https://github.com/lidless-labs/jellyctrl/commits/9ea3acd
[0.1.0]: https://github.com/lidless-labs/jellyctrl/commits/4f62caa
