# AGENTS.md — OpenCode global config directory

This is the user's **global OpenCode configuration** (`~/.config/opencode`), not a project
repository. OpenCode merges settings from here into every project it works in. There is no
git repo, no source code, no build/test/lint scripts.

## Active vs inactive config files

- **`opencode.json`** — the only file OpenCode reads at startup. Edit this.
- `opencode.jsonc` / `opencode.json.txt` — dormant variants (JSONC version, plain-text
  backup). OpenCode ignores them. Do not edit unless switching active config.

## Custom LLM provider: `9router`

`opencode.json` defines a provider `9router` that routes all model calls to a local service:

```
provider.9router.options.baseURL = "http://127.0.0.1:20128/v1"
model = "9router/CEO.LAGUNA_Group"
```

**That local service must be running** (at `127.0.0.1:20128` or `localhost:20128`).
If `opencode.jsonc` is made active, the baseURL is `http://localhost:20128/v1` instead.
Before troubleshooting "model not found" or connection errors, verify the local API server is up.

## Global subagent: `explorer`

`opencode.json` registers an `explorer` subagent (mode: `subagent`, model:
`9router/CEO.LAGUNA_Group`). This subagent is available in every project. It accepts
image input per the model's modality config.

## Package manager: Bun (not npm)

OpenCode runs `bun install` at startup to resolve local plugin dependencies from this
directory's `package.json`. Do **not** run `npm install` — the `.gitignore`
here is deliberately non-standard (see below).

## `.gitignore` is intentionally odd

`.gitignore` ignores: `node_modules`, `package.json`, `package-lock.json`, `bun.lock`,
`.gitignore`.

- **Editing `package.json` will not be tracked by any VCS.** There is no git repo here at
  all, so changes to `package.json` are only persisted as regular files.
- The `package.json` exists solely so OpenCode can run `bun install` for plugin deps.
- If you add a dependency, run `bun install` (or let OpenCode do it on next startup).

## Plugin development SDK

`@opencode-ai/plugin` 1.18.9 is installed in `node_modules/`. It provides three API tiers:

| Import path | API style | Use when |
|---|---|---|
| `@opencode-ai/plugin` + `@opencode-ai/plugin/tool` | v1 callback | Simple tools/hooks; `Plugin` type, `tool()` helper |
| `@opencode-ai/plugin/v2/promise` | v2 promise | Typed hooks with promise callbacks; no extra deps beyond `zod` |
| `@opencode-ai/plugin/v2/effect` | v2 Effect | Full effect-based hooks (requires `effect` library fluency) |
| `@opencode-ai/plugin/tui` | TUI plugin | Custom TUI rendering (requires `@opentui/*` peer deps) |

V2 promise and v2 effect APIs are structurally identical (same `PluginContext`, same hooks)
— the only difference is `Effect<...>` vs `Promise<...>` return types. Prefer the promise
API unless you need effect-specific features.

### Local plugin autoload

OpenCode autoloads `.js`/`.ts` files from `plugins/` in this directory. The `plugins/`
folder does **not** exist yet — create it to add local plugins. No entry in `opencode.json`
required for local file plugins.

### NPM plugins

List npm plugin package names in `opencode.json`:

```json
{ "plugin": ["opencode-helicone-session", "@my-org/custom-plugin"] }
```

OpenCode installs these automatically into `~/.cache/opencode/node_modules/`, separate
from this directory's `node_modules/`.

### Plugin hook summary (v1 API)

```
Hook                          Input                       Output (mutable)
event                         { event }                   —
config                        config                      —
tool                          { tool, sessionID, ... }    args
shell.env                     { cwd, ... }                env
chat.message                  { sessionID, ... }          message, parts
chat.params                   { sessionID, ... }          temperature, topP, topK, maxOutputTokens, options
chat.headers                  { sessionID, ... }          headers
permission.ask                permission                  status
experimental.session.compacting  { sessionID }           context, prompt
```

## No typecheck / build setup

There is no `tsconfig.json` in this directory. The plugin SDK's own `package.json` uses
`tsgo --noEmit` (typecheck) and `tsc` (build), but those tooling packages are **not**
installed here — they are devDependencies of the SDK, not runtime deps. If you write TypeScript
plugins and want type safety, install `typescript` and `@types/node` into this directory first.

## Environment

- Platform: Windows (`pwsh` is OpenCode's default shell on this machine).
- OpenCode reads `~/.config/opencode/opencode.json` as the global config.
