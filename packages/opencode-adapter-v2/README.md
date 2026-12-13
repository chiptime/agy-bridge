# agy-bridge-opencode-v2

OpenCode 2 entry for agy-bridge, written against `@opencode/plugin` and
verified on opencode 2.2.5 and 2.5.1. It ships the same behavior as the v1
server plugin in `packages/opencode-adapter`, through the v2 plugin contract:

```ts
export default { id: "agy-bridge", setup: async (ctx) => { ... } }
```

Use this package with opencode v2 only. opencode v1 keeps loading
`packages/opencode-adapter` unchanged.

## Configure opencode v2

From npm, add the package to `plugins` in the opencode `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["agy-bridge-opencode-v2"]
}
```

From a checkout, build the package first:

```bash
bun install
cd packages/opencode-adapter-v2 && bun run build
```

and use the package directory instead of the package name. opencode resolves
`exports["."]` to `dist/index.js`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["/absolute/path/to/agy-bridge/packages/opencode-adapter-v2"]
}
```

`plugin` (singular) is the V1 key: the published V2 schema marks it
deprecated, and opencode 2.5.1 still loads this package through it.

If opencode 2 also reads a config written for opencode 1 that lists the v1
plugin as a `file://` path, the host skips that entry with `configured plugin
path must be a directory`: the `agy` provider still loads, but no plugin
does, and every `agy/*` turn fails with `session workdirMode requires an
absolute worktree`. Add this package to `plugins` in the same file; opencode
1 ignores that key with a compatibility diagnostic (verified on 1.19.5).

Do not list the v1 package (`packages/opencode-adapter`) in a v2 config. v2
rejects it with `Plugin must export a default definition with an id and an
effect or setup function.`

### Provider entry

With `plugins` alone the plugin registers the provider itself and points it
at this package's `dist/provider.js`; nothing else is required. To declare it
explicitly, the V2 key is `providers` with `package`:

```json
{ "providers": { "agy": { "package": "aisdk:file:///absolute/path/to/agy-bridge/packages/opencode-adapter-v2/dist/provider.js" } } }
```

`provider.<id>.npm` is the deprecated V1 form. opencode 2.5.1 still accepts
it (verified with the v1 package's `dist/provider.js`), because both
packages export the same `createAgyProvider` factory.

## How the v1 hooks map to v2

| v1 hook | v2 registration | Notes |
| --- | --- | --- |
| `chat.params` | `ctx.session.hook("context", ...)`, scoped to provider `agy` | Sets `options.sessionId`, `options.worktree` and `options.agy = { sessionId, worktree }`. opencode sends keys that are not generation settings to the provider as `providerOptions`. |
| `provider.models` | `ctx.provider.transform(...)` | v2 transform callbacks are synchronous. The first callback starts model discovery (cache first, 24 h TTL) and reloads providers when it finishes. The next callback publishes the models. Nothing runs at `setup`. |
| `tool.{open_agy_session, agy_open, agy_cleanup_preview}` | `ctx.tool.transform(...)` adds the same three tools | Inputs use JSON Schema. Each tool returns `{ content }`. |

Worktree: v2 has no `input.worktree`. The plugin uses
`ctx.location.project.directory`, which is the git root opencode resolved. For
the `global` project (a directory outside git, reported as `/`), it uses
`ctx.location.directory`. v1 falls back the same way.

Plugin options (`ctx.options`) take the same keys as the v1 server options:
`bin`, `env`, `stateDir`, `models`, `imageInput`.

## TUI plugin

The package also ships a v2 TUI plugin (`exports["./tui"]`, `dist/tui.js`). It
has the same commands and dialogs as the v1 TUI.

The v2 TUI reads its plugins from `cli.json` in the config directory, not from
`tui.json`. opencode copies `tui.json` into `cli.json` only once, the first
time it migrates. Add the package to `plugins` in `cli.json` — the package
name, or the package directory from a checkout. opencode resolves
`exports["./tui"]` from it:

```json
{
  "$schema": "https://opencode.ai/v2/cli.json",
  "plugins": ["agy-bridge-opencode-v2"]
}
```

| Trigger | Action |
| --- | --- |
| `/agy-open` (aliases `/agy:open`, `/agy`), command palette, `alt+a`, `ctrl+alt+a` | Open the agy dialog for the current session. Outside a session, list the saved sessions. |

Differences from v1:

- The commands are registered with `mode: "global"`. On 2.2.5, a layer in
  the default mode shows up in neither the palette nor slash completion. On
  2.5.1 the command was verified with this registration only.
- v2 `dialog.select` hides disabled options. The informational rows (session
  details and empty states) are selectable instead. Selecting one shows the
  same dialog again.
- The worktree is the git root of the session's project. For the `global`
  project, it is the session directory.

## Verified hosts

| opencode | Date | What was verified |
| --- | --- | --- |
| 2.5.1 | 2026-12-13 | Plugin loaded through `plugins` and through the deprecated `plugin` key. Provider registered by the plugin alone, through `providers.agy.package` and through `provider.agy.npm`. 9 discovered models with collapsed effort variants (`-xhigh` included). One real round trip through agy with the session binding written. TUI plugin loaded from `cli.json`: `/agy-open` in slash completion, dialog opens and closes. |
| 2.2.5 | 2026-11-07 | Plugin, provider, discovered models, one real round trip through agy. |

Models arrive asynchronously: the first provider transform starts `agy models`
(cache first) and reloads providers, and the next transform publishes them.
Until then only the static fallback (`default`, `gemini-3.8-flash`) is listed,
and it also stays when discovery fails. The usual cause of a failed discovery
is an opencode process whose `XDG_RUNTIME_DIR` is overridden, which makes
`agy` answer "Please sign in" — see
[troubleshooting](../../docs/troubleshooting.md).

## Test

```bash
cd packages/opencode-adapter-v2 && bun test
```
