# Codemode for Claude Code

A Claude Code plugin/mod that gives Claude a Pi-style JavaScript orchestration tool: batch native and MCP calls, chain their results, and return only the output the script selects.

**Requires Claude Code 2.1.289+, Node.js 22+, and macOS or Linux.** Tested against Claude Code 2.1.289. This uses the native mods API, not a second agent or an MCP proxy with its own credentials.

## Install

```sh
claude plugin marketplace add juhas96/claude-codemode
claude plugin install codemode@codemode
```

Or inside a session: `/plugin marketplace add juhas96/claude-codemode`, then `/plugin install codemode@codemode`. Start a new session or run `/reload-plugins`. No `npm install` is needed: the QuickJS runtime ships prebuilt in `dist/`.

### Recommended setup

1. **Start a new session** after installing or updating. The tool and its description are set when a session starts.
2. **Optional: use `mode: only`** if Claude still prefers its native tools. See [Mode](#mode).
3. **Check the setup with `/codemode-status`.** It reports the runtime, the mode, whether the system-prompt pointer was applied, and an auto-mode note. See [Auto mode](#auto-mode) if script calls are denied there.

Claude gets the agent-only tool **`mcp__codemode__execute`** automatically and chooses when to use it. You give normal requests; Claude writes and executes the scripts. No user-facing run command is needed.

The plugin steers Claude toward scripts the way pi's built-in codemode does:

- The execute tool is always loaded, never deferred behind ToolSearch.
- The execute description carries the guidance: use a script for any step that needs more than one tool call, emit only what is needed, and how failures behave. It stays under the 4,096 characters Claude sends of a tool description.
- A one-line system-prompt section points at it. A plugin in a higher tier (an organization's managed plugin, for example) can bypass the `prompt.compose` hook, which is why the guidance lives in the description; `/codemode-status` says when the pointer was not applied, and `claude --debug` logs `prompt.compose bypassed by <plugin>`.
- The execute description declares the core native tools (`Read`, `Edit`, `Write`, `Bash`, plus `Grep`, `Glob` and `WebFetch` when the session has them) with their exact arguments and result shapes, so no `describeTool()` round trip is needed.
- Every other tool's description ends with how to call it from a script and what it resolves to. User-interaction and plan tools are left alone.

### Mode

Set the plugin option `mode` in `/config` or in settings (`"pluginConfigs": {"codemode": {"options": {"mode": "only"}}}`):

- `on` (default): native tools stay visible, and Claude is steered to batch them in scripts.
- `only`: the core native tools are also deferred behind ToolSearch, so scripts become the normal way to call them. Claude can still load one with ToolSearch, for example after a script call of it was denied.


Ask Claude to use codemode to batch or filter tool calls. Its input is `{ "code": "JavaScript source", "timeout_ms": 60000, "max_output_tokens": 10000 }`; the last two fields are optional.

### Update an existing installation

```sh
claude plugin marketplace update codemode
claude plugin update codemode@codemode
```

Restart Claude Code or run `/reload-plugins` to load the new version.

### Run from source

```sh
npm ci
npm run build
claude --plugin-dir "$PWD"
```

To use it from another project, pass this plugin's **absolute directory** to `--plugin-dir` instead. Your working directory remains that project's directory. Re-run `npm run build` after changing `runtime/` and commit the updated `dist/`.

## Scripts

The examples below show the scripts **Claude writes inside the execute tool**, not commands you need to type. The code is an async function body: top-level `await` and `return` work. Do not wrap it in a Markdown fence or an extra function.

```js
const results = await Promise.allSettled([
  tools.Read({ file_path: '/absolute/path/package.json' }),
  tools.Bash({ command: 'git status --short' }),
]);
text(results.map(r => r.status === 'fulfilled' ? r.value : r.reason.message));
```

Native tools return Claude Code's structured result. For example, `Read` exposes `result.file.content`, and `Bash` exposes `result.stdout`. Native tool output limits still apply.

### Connected MCP tools

Existing connections and authentication are reused. No duplicate MCP configuration is needed.

```js
text(await searchTools('issue search', { limit: 3 }));
```

Learn an unfamiliar tool's input before calling it:

```js
text(await describeTool('mcp__your_server__search'));
```

Then chain or parallelize calls using the exact name:

```js
const first = await tools.mcp__your_server__search({ query: 'example' });
text(first);
```

MCP tools return the structured value Claude Code exposes. When the engine returns an object or array as JSON text, codemode decodes it so cached and fresh calls behave consistently; non-JSON text stays text. This is **not guaranteed to be the original MCP `CallToolResult` envelope**.

**Schema limitation:** Claude's mods API exposes tool names/descriptions, not input schemas. `describeTool()` uses live generated TypeScript input declarations where available, with a bundled native-tool fallback from 2.1.289. If an MCP declaration is missing, it calls native `ToolSearch` to load that schema for Claude's **next model turn** and explains the limitation. Return that description, then let Claude write the following script; don't guess arguments. Marketplace installations need not have generated MCP declarations.

### Available globals

| Global | Purpose |
| --- | --- |
| `tools.<name>(args)` | Call a native or MCP tool. Tool errors and denials reject, and so does Bash on a non-zero exit (append `\|\| true` to a grep that may find nothing). A name outside `ALL_TOOLS`, such as a subagent's own `WebFetch`, still goes to Claude Code, which checks the calling agent's tools. |
| `tools[exactName](args)` / `callTool(name, args)` | Call a tool whose name is not a JavaScript identifier. |
| `ALL_TOOLS` | Initial catalog: `{name, description, mcp, method}`. |
| `searchTools(query, {limit?, namespace?})` | Refresh the catalog and rank with BM25, identifier boosts and prefix matching; default limit 8, maximum 100. |
| `describeTool(name)` | Description and input declaration when available. |
| `describeNamespace(name)` | Tools under an MCP namespace, e.g. `your_server`, or undefined if unknown. Host namespace instructions are not exposed. |
| `text(value)` / `console.log(...)` | Emit text or JSON. Other console levels work too. |
| `return value` | Emit the final value, unless undefined. |
| `image(data)` | Emit and save a base64 data URL, `{image_url}` object, or `{type:'image', data, mimeType}` block; **no await needed**. Returns undefined; validation errors throw synchronously. Remote URLs are rejected. |
| `store(key, value)` / `load(key)` | Transactional JSON state per agent; storing undefined deletes a key. |
| `exit()` | Finish successfully without running the rest of the script. |

Names with punctuation get an underscore alias when unambiguous (`method` is null for a conflicting alias). Exact bracket names always work. `ALL_TOOLS` is a snapshot; use discovery plus `callTool()` for tools that appear after the script starts.

Only `text`, console output, images, and the top-level return are sent back to the model. Intermediate tool responses stay inside the execution. Full text output is saved privately when the selected output budget is exceeded, and its path is included in the result. Images emitted before a failure or `exit()` are saved too. Failed calls return their image paths rather than inline image blocks: Claude's custom-tool error path only accepts text; the agent can read those files afterward.

An optional first line sets defaults for that script:

```js
// @options: {"timeout_ms":120000,"max_output_tokens":2000}
```

Explicit tool input options take precedence.

## Permissions and sandbox

- **All native and MCP calls go through `$.tool.call()`**, keeping Claude Code's hooks, permission mode, allow/deny rules, and approval dialogs. The plugin deliberately does **not** use `$.mcp.call()`, whose API skips permission dialogs.
- Scripts run in a separate **QuickJS/WASM VM** with no Node APIs, filesystem, networking, timers, or module loader. A guest `Function` constructor cannot escape into Node. The VM runs on a worker thread so the bridge stays responsive; a shared atomic cancellation flag preempts CPU-bound scripts.
- The mod and a short-lived Node worker communicate over an authenticated Unix socket in a fresh `0700` directory; the socket is `0600`. The worker cleans up the bridge on normal completion, errors, and cooperative cancellation.
- Scripts cannot spoof the engine's `tool`, `tool_use_id`, `agentId`, or `consent` fields, and cannot recursively execute codemode. Tools requiring those as input fields cannot be called through this flat mods API.
- The Node worker is trusted plugin code running as your user; the **generated script** is isolated. Installing this plugin still means trusting its code and QuickJS dependency. Native `Bash` is as powerful as it normally is, subject to your permissions.
- Interruptions stop the worker and propagate through Claude's tool-call lifecycle. A scoped hook also cancels running native/MCP child dispatches on timeout, failure, or normal completion with outstanding calls. Real integration tests keep the session/server alive afterward to verify cancellation—not merely CLI shutdown. MCP servers must honor cancellation, and explicitly detached/background jobs may outlive their launching tool. Calls already started can have irreversible side effects. **Neither failure nor cancellation rolls back tool side effects.** Always await tool calls.

### Auto mode

Auto mode's classifier reviews the model's own tool calls. A call issued from a script is not one. Claude Code 2.1.292 with server-side classifier review denied script `Edit`, `Write` and state-changing Bash (`auto mode classifier gave no verdict`). Claude Code 2.1.325 runs them: a live check in auto mode edited a file and ran `rm` from a script, and 167 of 172 logged scripts with `Edit` or `Write` calls succeeded in auto-mode sessions.

If your version or setup still denies a script call with no verdict, codemode turns the error into a hint to make that call directly. To let scripts run state-changing shell commands without review, turn on [Claude Code's Bash sandbox](https://code.claude.com/docs/en/sandboxing) with auto-allow:

```json
{ "sandbox": { "enabled": true, "autoAllowBashIfSandboxed": true } }
```

Sandboxed commands can write only inside the sandbox's allowed directories and reach only allowed hosts. `/codemode-status` prints this note when the default permission mode is auto. Codemode does not work around review, and scripts cannot supply approval themselves (see `consent` above).

## Limits and state

| Limit | Value |
| --- | --- |
| Script source | 256 Ki characters |
| Execution time | 60 seconds default; 100 ms–5 minutes. A timeout names the calls still running |
| QuickJS heap / stack | 256 MiB / 1 MiB |
| Node VM-thread old-generation heap | 128 MiB |
| Concurrent bridge operations / total | 16 / 1024 per script |
| One RPC request/result | 4 MiB |
| Captured text | 4 Mi characters / 10000 items |
| Returned text | Approximate 10000 tokens by default; maximum 16000, estimated at four characters/token |
| Images | 16; 2 MiB base64 in total |
| One store value / total per agent | 256 KiB / 1 MiB |

Store writes commit **only if the script succeeds**. State persists under the Claude session ID (plus the agent ID for a subagent), survives resuming that session, and does not automatically copy to a newly forked session. Scripts run one at a time per agent: a second script from the same agent waits for the first, while parallel subagents each run their own scripts and keep separate stores. Claude's own plugin store has a shared 4 MiB limit. When a write would exceed it, codemode deletes empty stores, then the longest unsaved ones, until half the limit is free. A deleted store loads as empty with no notice, including that of a session or subagent that is still running. Stores saved before eviction was added carry no timestamp and are deleted first. Output/image files are retained under the OS temporary directory; remove them when no longer needed.

This implements the useful codemode orchestration features, not full codemode parity: `models` helpers, branch-history state restoration, raw-JavaScript tool input, and configurable inline declaration budgets are not implemented. `mode: only` defers native tools behind ToolSearch rather than hiding them as pi does, and managed policies can disable mods/process/network APIs. Windows, cloud-only runtimes, and non-CLI surfaces are not supported by this implementation.

## Verification

Node 22+ is required. Run `npm ci` first. The stages below are distinct: a
passing unit test does not prove the committed `dist/` is current, and neither
proves the plugin loads in a real Claude Code session. CI
([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) runs the unit tests,
the distribution-consistency check, strict validation, and the plugin tests
on every push and pull request. It does **not** run `test:integration` or
`test:all`.

### 1. Local tests

```sh
npm test                 # QuickJS isolation, limits, concurrency, store, private socket
```

For one behavior, run its test file directly, e.g.
`node --test tests/sandbox.test.mjs`. These tests use the test-only probe
plugin and a local fixture MCP server: **no model requests, external
services, or API charges**.

### 2. Regenerated distribution consistency

Installed plugins run `dist/` as committed, so `dist/` must be rebuilt and
committed whenever `runtime/` changes:

```sh
npm run build
git diff --exit-code -- dist
```

CI runs the same pair. Stale generated output is detected when a rebuild
changes `dist/` against the committed tree: the `git diff --exit-code` step
fails. A build that only succeeds locally is not proof — the check is the
rebuild followed by the diff.

### 3. Validation

```sh
npm run validate        # claude plugin validate --strict .
```

Requires the Claude Code CLI (`npm install -g @anthropic-ai/claude-code@2.1.325`
in CI). Passing validation does not prove the plugin loads or behaves in a
session; it checks manifest and plugin shape only.

### 4. Plugin integration

```sh
npm run test:plugin      # Native mod test kit: registration, RPC, permissions, output shapes
npm run test:integration # Real native/MCP calls, cancellation, deny rules, images, resumed state
```

`test:plugin` is in CI (with the pinned CLI above). `test:integration` is
local-only: it drives real `claude -p` sessions, so it needs a logged-in
Claude Code session and is not a CI gate. `npm run test:all` runs the build,
unit tests, plugin tests, integration tests, and validation together.

Escalate from `npm test` when a change touches `dist/`, `runtime/`, `hooks/`,
or `.claude-plugin/` — run the full `test:all` locally before relying on it.
A separate live-model smoke check was also performed during development to
verify that Claude can call the registered tool and receives only the selected
output; that is not part of the automated stages above.

## Implementation

- `hooks/register.js`: registration, the execute description and its system-prompt pointer, tool placement, discovery, permission-aware/cancellable tool bridge, session state.
- `hooks/declarations.js`: inline core-tool signatures and result shapes; extraction of generated input declarations.
- `runtime/worker.mjs`: private socket RPC, thread interruption and cleanup.
- `dist/`: `npm run build` output (bundled worker + QuickJS WASM) that installed plugins run.
- `runtime/sandbox.mjs`: QuickJS VM, BM25 discovery, synchronous image capture, limits and output artifacts.

References: [Claude Code mods API](https://code.claude.com/docs/en/plugins/mods/api), [mods reference](https://code.claude.com/docs/en/plugins/mods/reference), [plugin dependency loading](https://code.claude.com/docs/en/plugins/loading#node-js-package-dependencies), [QuickJS bindings](https://github.com/justjake/quickjs-emscripten).
