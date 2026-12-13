# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
(`0.x` = development line).

## [opencode-v2 0.1.0] - 2026-12-13

First publication of `agy-bridge-opencode-v2`, the OpenCode 2 entry of
agy-bridge (`packages/opencode-adapter-v2`). OpenCode 1 keeps using
`agy-bridge-opencode`.

### Added
- **OpenCode 2 plugin**: the same provider, tools and TUI as the v1 server
  plugin, through the v2 plugin contract — `{ id, setup }` with
  `ctx.session.hook("context")` as the session channel, a provider transform
  that registers `agy` and discovers its models from `agy models`, and a tool
  transform adding `open_agy_session`, `agy_open` and
  `agy_cleanup_preview`. The TUI entry (`exports["./tui"]`) offers
  `/agy-open`.
- **Install**: `plugins: ["agy-bridge-opencode-v2"]` in `opencode.json` (and
  in `cli.json` for the TUI), or the package directory from a checkout. With
  `plugins` alone the plugin registers the provider itself.
- Written against `@opencode/plugin` 2.5.1; the peer range is `^2.2.5`.
- Verified on OpenCode 2.2.5 and 2.5.1: plugin, provider, discovered models
  with collapsed effort variants, one real round trip through agy, and the
  TUI dialog.
- The npm install form (`plugins: ["agy-bridge-opencode-v2"]`) was verified
  after publication on OpenCode 2.5.1: the host installs the package itself,
  the plugin is active with server and TUI, the provider is registered from
  the installed copy, and one real round trip through agy succeeded.

## [Unreleased]

### Fixed
- **The v1 integration smoke no longer fails behind a launcher wrapper**:
  when `opencode` on PATH is a script that execs the real binary, the host
  runtime contract check reads `OPENCODE_REAL_BIN` or is skipped with a
  notice instead of searching the marker in the shell script. The
  `>=1.15 <2` version check still runs as its own test.
- **The v2 TUI test no longer fails as the calendar moves**: the
  bound-session fixture pinned `updatedAt` to a fixed date and was pruned by
  the 30-day session-store TTL.
- **Docs**: OpenCode 1 lists a config-declared provider only together with
  at least one config model (verified on 1.19.5) — the install snippets say
  so now — and the troubleshooting guide gains the missing-provider and the
  `XDG_RUNTIME_DIR` discovery entries.
- **Troubleshooting**: the OpenCode 2 symptom of an unwired plugin — every
  `agy/*` turn retries for about 80 seconds and fails with `session
  workdirMode requires an absolute worktree, got "undefined"` — with its fix
  (load `packages/opencode-adapter-v2` through `plugins`).

## [0.7.0] - 2026-11-23

### Added
- **Read-only conversation cleanup preview (`agy_cleanup_preview`)**: inventories
  stale Antigravity conversations with protection checks (active bindings,
  locks, recent activity), estimated bytes, and incomplete-evidence reporting
  (read-only, no delete/apply mode).
- **`-xhigh` effort variant collapse**: `EFFORT_SUFFIXES` now includes `xhigh`
  (`xhigh > high > medium > low`), collapsing `-xhigh` models (such as
  `gemini-4-neon-xhigh` and `gemini-4-hydrogen-xhigh`) into their base model's
  `variants` map and preferring `xhigh` as the collapsed base fallback.

## [pi 0.6.0] - 2026-11-23

### Added
- **Read-only conversation cleanup preview (`agy_cleanup_preview`)**: exposed as
  a read-only pi tool backed by the shared engine inventory.
- **`-xhigh` effort variant collapse**: `EFFORT_SUFFIXES` now includes `xhigh`
  and maps discovered `-xhigh` tiers onto `thinkingLevelMap.xhigh`.

## [0.6.1] - 2026-10-07

### Fixed
- **Model text can no longer trigger the auth gate**: the auth/captcha check
  ran over the whole combined log, which includes the NDJSON stream (model
  output and tool results). Words such as "authentication", "401" or
  "Forbidden" written by the model turned recoverable failures (quota,
  transient, plain task failure) into `auth_captcha`, the only outcome with no
  fallback, and told the user to re-authenticate. The gate now matches only the
  typed envelope error (`status: ERROR`) and non-JSON diagnostic lines
  (stderr/plain text); NDJSON events and json envelopes are never scanned. A
  real unauthenticated agy 1.3.0 run (exit 1, `result` event with error
  "authentication failed or timed out", stderr "Authentication required") is
  pinned as a test and still classifies as `auth_captcha`. `quota` and
  `transient` patterns are unchanged (no captured real signatures yet).

## [pi 0.5.1] - 2026-10-07

### Fixed
- Inherits the engine fix above (scoped auth gate); republished because the
  engine is bundled into the package.

## [pi 0.5.0] - 2026-10-07

### Fixed
- **Package not installable from npm**: `agy-bridge-pi@0.4.0` declared
  `agy-bridge-engine` as `workspace:*` (the engine is private and not on npm)
  and shipped raw `src`, so `npm install` failed with `EUNSUPPORTEDPROTOCOL`.
  The package now ships a self-contained `dist/index.js` bundle built on
  `prepack`, with the engine inlined; only `typebox` and the pi host packages
  remain external peers. `pi.extensions` points at the bundle and `files` ships
  only `dist` and the README. For development, load the source with
  `pi -e ./packages/pi-adapter/extensions/index.ts`.
- **False `auth_captcha` on successful runs**: inherited from the engine fix
  in 0.6.0 (word-bounded `sign in` pattern).
- **Unconfirmed terminations are never replayed**: `termination_unconfirmed`
  maps to a non-retryable, non-resumable error (pi's host auto-retries on the
  retryable marker, so the mapping must forbid it).
- **Resume no longer erases evidence**: the shared per-turn `run.log` became
  per-attempt `attempt-N.log`, so the resume attempt keeps the initial
  attempt's log.

### Added
- **`/agy open`**: opens the active agy conversation in an interactive popup or
  terminal (tmux popup when available).
- **Conversation lock** guarding resumed conversations, released on every exit
  path; the abort signal and internal termination seams are forwarded to the
  engine.

## [0.6.0] - 2026-10-06

### Added
- **In-TUI modal dialog for OpenCode (`/agy-open`, `Alt+A`)**: Added a rich
  modal dialog rendered over the OpenCode interface via `api.ui.dialog.replace`
  and `@opentui/solid` components. Triggers via slash command `/agy-open` (aliases
  `/agy:open`, `/agy`), keybindings `Alt+A` / `Ctrl+Alt+A`, or Ex command
  `:agy-open`. Provides actions to split adjacent terminal panes (Herdr/Tmux),
  launch external terminals, view recent transcript turns from `transcript.jsonl`,
  copy CLI resume command or conversation ID to clipboard, and browse historical
  sessions.
- **WSL & host terminal emulator support**: In `packages/engine`, added WSL2
  detection preferring host terminal emulators (WezTerm, Windows Terminal `wt.exe`)
  and filtering out broken emulators like `zutty`.

### Fixed
- **False `auth_captcha` on successful runs**: the auth gate regex matched
  `sign.?in` inside ordinary words such as "assigning" or "designing", so a
  delivered response mentioning them was reported as "agy needs
  re-authentication". The pattern now requires a word-bounded
  `sign in` / `sign-in` / `signin`. Additionally, artifact-less hosts
  (`expectArtifact: false`) now accept a `SUCCESS` envelope with a non-empty
  response when `exitCode` is `null` (the stream runner settles on the
  envelope before the child's exit event) instead of falling through to the
  log-pattern gates. Stall, timeout and unconfirmed-termination rules still
  take precedence.

## [0.5.1] - 2026-09-16

### Fixed
- **`EACCES //run.log` in non-git directories**: opencode assigns the
  "global" project (worktree `"/"`) when the session directory is not
  inside a git worktree; session mode accepted `/` as a valid worktree
  (absolute and existing) and tried to open `//run.log` at the filesystem
  root → `EACCES`. The plugin now forwards the session directory
  (`input.directory`) when the worktree is `/` or empty, and
  `prepareWorkdir` rejects the filesystem root with a typed
  `AgyConfigError` before any spawn.

### Changed
- Attachment staging internals were promoted to the engine package; the
  adapter's attachment modules are now re-export shims (no behavior
  change, dist bundles stay self-contained).

## [pi 0.4.0] - 2026-09-15

### Added
- **Image input (opt-in) — capability phase**: new `imageInput` flag on the
  layered config (default `false`): explicit factory options >
  project `.pi/agy-bridge.json` > global `~/.pi/agent/agy-bridge.json`,
  with a single `AgyConfigError` boolean gate before any spawn (non-boolean
  values, JSON `null` included, are rejected). While disabled every
  registered agy model stays text-only (`input: ["text"]`, zero behavior
  change); when enabled models advertise `input: ["text", "image"]`, so
  `pi list-models` shows `images: yes` and the built-in `read` tool treats
  agy models as vision-capable. Turn wiring (extraction, staging,
  inspection directive, notices) lands with this same version.

## [0.5.0] - 2026-09-14

### Added
- **Image input (opt-in)**: an `imageInput` adapter flag bridges pasted
  images to the agy agent — image parts are extracted all-or-nothing from
  the last user turn, staged as content-addressed files under
  `<workdir>/.agy-attachments/<sha16>.<ext>` (png/jpeg/gif/webp, 20 MB cap,
  symlink refusal), and a per-turn directive tells the agent to inspect
  them with `view_file`; uninspected staging surfaces a notice, re-seeded
  history renders a compact placeholder, and stale attachments ride the
  existing 7-day prune. Declare `modalities.input: ["text","image"]` on
  every model to unlock the client paperclip.
- **Prompt transport via stdin**: large prompts ride stdin as stream-json
  NDJSON instead of argv `--print`, eliminating `E2BIG` on big system
  prompts (`promptViaStdin` seam, default on).

### Fixed
- **AI SDK V3 file-part shape**: pasted images arrive as
  `LanguageModelV3FilePart` (`type: 'file'`, `data`,
  `mediaType: 'image/*'`), not the `type: 'image'` shape the extraction
  matched — images were silently dropped, never staged. Extraction,
  `promptHasImage`, and the strip path now recognize the file-part shape
  (bytes / base64 / data-URL / URL payloads).

### Documentation
- Root README "Hard limits discovered about agy" extended with the verified
  stream-json stdin contract (bare `--print` rejected, raw stdin ignored,
  output shape identical to `--print --output-format stream-json`), the
  graceful SIGTERM mid-run partial flush, `result.response` as the
  concatenation of all `agent_response` `text_delta` chunks across steps,
  plan-mode headless write/command blocking (plan file + link output), and
  the `--sandbox` / `--dangerously-skip-permissions` incompatibility.
- Adapter README "Image input (opt-in)" section: enable step
  (`imageInput` + per-model `modalities`) and E2E checklist.

## [0.4.1] - 2026-09-13

### Changed
- **Docs-only release** (opencode adapter): the package README and the
  troubleshooting guide now document the 0.4.0 behavior — effort variants
  (collapse of `-high/-medium/-low` ids, loud V3-warning fallback,
  `scripts/export-config-models.ts` because the plugin `provider.models`
  hook does not fire for npm providers), session store v2 (multi-binding
  per sessionID, cap 3, longest-prefix routing, v1 auto-migration,
  divergence appends a new binding) and the wired 30-day prune — and fix
  the stale "discovery runs at plugin init" claim (discovery is lazy and
  memoized on first `provider.models` use). No code changes; published so
  npm serves the updated README for the 0.4.x line.

## [0.4.0] - 2026-09-12

### Added
- **Effort variants**: effort-suffixed agy ids (`-high/-medium/-low`)
  collapse into base models with variants; opencode delivers the selection
  as a merged payload (`agyModelId`) and the adapter resolves `--model`
  per turn. Falls back LOUDLY (V3 warning) instead of silently picking the
  highest effort. `scripts/export-config-models.ts` materializes the live
  catalog into opencode config (the plugin `provider.models` hook does not
  fire for npm providers).
- **Session store v2**: one sessionID now holds a LIST of conversation
  bindings (cap 3) with prefix-based routing, so side agents and
  compaction under the same sessionID no longer overwrite the main
  thread's baseline. v1 stores migrate automatically; divergence appends
  a new binding; `rebind` drops only the failed binding.
- **store.prune() wired** (30-day retention, fire-and-forget per turn).

### Fixed
- chat.params fixtures now mirror the real host request shape; the hook
  tolerates opencode's null second invocation per turn.
- prune() count bug (re-loaded through the implicit-prune path, always 0).

### Removed
- Temporary session-context diagnostic probes (both transport questions
  closed with production evidence).

## [pi 0.3.0] - 2026-09-13

First published `agy-bridge-pi` release — 0.1.0 and 0.2.0 were never
published, so `pi install npm:agy-bridge-pi` delivers both blocks below in
one version.

### Added
- **pi extension**: live token
  streaming with strict envelope reconciliation (streamed text is checked
  against agy's final response; on mismatch the envelope wins and the
  first-divergence offset is logged), `AskAgy` execution modes (`read`
  default → agy plan mode, `none` → plan mode in a forced fresh scratch dir,
  `full` → accept-edits, hideable via `allowFullMode: false`), layered file
  config (`~/.pi/agent/agy-bridge.json` then project `.pi/agy-bridge.json`,
  per-section merge, project wins per key; factory options > project >
  global > env), opt-in `AskAgy` registration (`askAgy.enabled`, one-time
  startup notice when unset) with name/label/description overrides, and an
  opt-in unified debug log (`AGY_BRIDGE_DEBUG=1` →
  `<stateDir>/agy-bridge/debug.log`, `AGY_BRIDGE_DEBUG_PATH` override,
  prompt bodies never logged). Behavior changes vs 0.1.0: `AskAgy` is now
  opt-in, and its default mode is `read` instead of always-full
  (`askAgy.enabled: true` + `defaultMode: "full"` restores v0.1 delegation).

### Changed
- **pi extension**: `AskAgy` non-isolated calls now have **thread memory**
  — successive DISTINCT
  prompts in the same pi session continue ONE agy conversation (keyed
  `<sessionKey>:ask` in pi-sessions.json, resumed with `--conversation`
  every call; the divergence re-seed table no longer applies because the
  tool prompt is the whole input). pi `/new` starts a fresh thread,
  `/resume` restores it, `isolated: true` stays a one-shot, and
  `/agy clear` clears the session and thread rows together (`/agy status`
  reports the thread binding). This is a clean break vs 0.2.0 with **no
  opt-out**: v0.2's fresh-conversation-per-distinct-prompt behavior is
  gone. Provider turns are unchanged (hashes + divergence byte-identical).
  Note: provider turns already see pi skills through the system prompt —
  no skills-forwarding seam exists or is needed.

## [Unreleased]

Nothing yet.

## [0.3.0] — 2026-09-11

### Changed
- **Enriched reasoning progress** (opencode adapter): `formatStepUpdate`
  now renders tool lines with the extracted parameter —
  `▸ tool view_file (path: src/index.ts)…`,
  `✓ view_file (path: src/index.ts) (0.3s)`,
  `✗ view_file (path: src/index.ts) failed` — and response lines with a live
  preview from `text_delta` (`▸ response: <sanitized preview>`,
  `● response (10.0s)` on done) instead of the blind placeholders the
  `formatStepUpdate` rewrite had introduced (static `▸ response…` per delta,
  tools without arguments). New exported helpers: `sanitizePreview` (newlines
  collapsed, trimmed, 60-char truncation with `…`) and `extractToolParam`
  (key precedence: `path`, `AbsolutePath`, `command`, `pattern`, `query`,
  `url`, …). Rendering is strictly non-throwing: hostile getters, circular
  structures, and unexpected `tool_info` shapes degrade through a
  compact-JSON fallback and a final `(step update)` line. 38 adapter unit
  tests; workspace suite 482 green; 100% line/function coverage of
  `language-model.ts`.

## [0.2.0] — 2026-09-09

### Added
- **Dynamic model discovery** (opencode adapter): the plugin registers every
  model `agy models` reports (24h cache in the state dir; stale cache beats an
  empty refresh; config `models` overrides/extends). New agy models appear
  without an adapter release.
- **Divergence detection with history re-seeding**: per-message hash baselines
  detect edited/regenerated/deleted threads. On divergence the adapter starts
  a fresh agy conversation seeded with the visible thread (last 20
  text-bearing messages, 4000 chars/message) and emits a
  `⟲ history diverged` reasoning line. Unknown baselines (pre-feature
  sessions) are adopted once.
- **Readable agent progress**: agy `step_update` events map to human-readable
  reasoning lines (`▸ tool view_file…`, `✓ view_file (0.3s)`,
  `✗ view_file failed`, `● response (1.7s)`) instead of raw JSON.
- **CRLF normalization** of model responses before they reach opencode.

### Fixed
- **Self-contained distribution**: `dist/` bundles the engine and runtime
  dependencies (zero externals), and `exports` point at the bundle. Local
  directory/registry-name provider specs fail to initialize in opencode
  1.18.29 (verified with a minimal trivial provider — the loader imports the
  `npm` field directly when it starts with `file://` and treats everything
  else as an npm registry coordinate). The supported local form is a `file://`
  URL to the dist entry file; models self-reference their transport the same
  way.
- **Bare model keys**: opencode indexes `provider.<id>.models` by bare model
  id; full `agy/<id>` config keys caused `ProviderModelNotFoundError` with a
  "Did you mean" suggestion of the same id.

### Documentation
- Install section rewritten around the verified contract (`file://` entry
  file, bare model keys, rebuild/restart note); root roadmap refreshed (v0
  engine and v1 opencode adapter shipped).

## [0.1.0] — 2026-09-09

### Added
- **Monorepo scaffold** (bun workspaces) and **agy-bridge-engine**: the
  host-agnostic agy runtime ported from the dotfiles router — async
  `stream-json` NDJSON runner (`init`/`step_update`/`result` events, stall
  watchdog, hard cap, progressive `run.log`), failure classification covering
  agy's three timeout exit signatures, resume via conversation ids captured
  from the `init` event, quota snapshot preflight. 83 tests at port.
- **Engine seams**: `expectArtifact` (artifact-less success for chat turns)
  and `logPath` (run.log destination), both backward-compatible.
- **opencode adapter** (`agy-bridge-opencode`): LanguageModelV3 provider +
  plugin — session↔conversation persistence (atomic state file, mutexes,
  30-day prune, resume via `--conversation`), message reduction to the last
  user turn (agy owns history), typed error taxonomy mapping
  (retryable/fatal + resume-once on mid-turn timeouts), workdir modes
  (`scratch`/`session`), quota preflight, `small_model` guidance, and a
  smoke suite against the installed opencode contracts.

### Verified
- End-to-end: real opencode loads the provider; a real chat turn completes
  through provider → engine → agy (Gemini); mid-turn cut resumes with full
  conversation memory; divergence re-seeds; 177 tests green at the archive
  point (208 by v0.2.0).
