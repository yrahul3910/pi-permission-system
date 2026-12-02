# pi-permission-system

## Important: read this

This is a fork of the pi-permission-system extension available on npm. This fork is distributed through Git, not npm; the npm package installs upstream.

Current release: **0.9.0+upstream.0.8.0**, based on upstream **0.8.0**. The version before `+` tracks this fork's releases; the build metadata identifies the upstream base.

### Fork changes

The fork adds shell analysis, protected-path checks, and background-command enforcement, alongside permission UI and configuration changes. The dates below distinguish earlier work from the changes in 0.9.0; see [CHANGELOG.md](CHANGELOG.md) for release notes.

| Introduced | Differences from upstream |
|---|---|
| May 21, 2026 | Initial per-command pipeline checks, later replaced by the July shell parser. A special approval path for file-tool paths ending in `.env`, replaced by shared protected-path enforcement in 0.9.0. |
| June 13–July 10, 2026 | Node.js 24 requirement, completed tsx test migration, artifact-validation fixes, CI, desktop notifications with terminal/tmux focus tracking, and formatting configuration. |
| July 22, 2026 | Grammar-based shell decomposition, normalized argument-prefix rules, protected paths, an argument-aware safe-command registry, write-redirection checks, configurable shell-syntax policy, and eligible per-command-family session approvals. Runtime YOLO toggles stopped syncing between separate Pi processes. Added working/thinking-time displays and automated code review. |
| August-September 2026, released in 0.9.0 | Revised denial messages, expanded policy documentation, terminal-sized permission dialogs, in-process subagent forwarding, auto-reviewing using an LLM or Jev, `bg_start` command/directory enforcement, and the session-only `/yolo` command. |

The shell checks evaluate each command and redirection separately and take the most restrictive result. Protected-path denies outrank allow rules; YOLO bypasses that guard only when `yoloBypassProtectedPaths` is enabled. A safe-command registry decline can still fall through to an `allow` bash default, and static shell analysis does not sandbox the files a program can access. See [Bash Defaults](#bash-defaults) and [Threat Model](#threat-model).

Changes in 0.9.0+upstream.0.8.0:

- Added `yoloBypassProtectedPaths` (default `false`). Protected file paths now deny like bash; enabling this option with YOLO bypasses the shared protected-path guard for both. Explicit policy denies still apply.

- **Upgrade action required:** move settings from the extension-local `config.json` into `~/.pi/agent/pi-permissions.jsonc`, alongside your global permission rules. The old file is no longer read. There is no migration or fallback; missing settings use defaults.
- Added **Subagent prompt timeout** to `/permission-system`. The default is **600 seconds (10 minutes)**. Set `"forwardedPromptTimeoutSeconds": null` in the global permission file, or choose **off** in the modal, for no limit.
- Removed the separate hardcoded forwarding deadline. The configured timeout covers the whole request, including time waiting for display. Each request keeps the deadline selected at creation, and the prompt shows its remaining time. No-limit requests wait until answered.
- Fixed in-process subagents resetting the parent's YOLO state or replacing its runtime API. The parent auto-approves forwarded `ask` requests while YOLO is on. YOLO does not override a `deny` returned by policy evaluation; see the file-tool exceptions below. YOLO toggles remain session-local.
- Settings saves preserve permission rules, JSONC comments, and symlinks. `PI_PERMISSION_SYSTEM_CONFIG_PATH`, when set, selects the file for both global rules and settings.

For example, add this top-level setting alongside your permission rules to disable the timeout:

```jsonc
{
  "forwardedPromptTimeoutSeconds": null
}
```

Other optional settings default to `enabled: true`, `debug: false`, `permissionMode: "ask"`, `autoReviewer: "luna"`, `yoloMode: false`, and `desktopNotifications: true`. Permission mode in the file sets the startup default; runtime mode changes are never saved.

#### File-tool policy exceptions

Tool filtering still determines which tools the agent can see. Protected-path checks apply to `read`, `write`, `edit`, `find`, `grep`, and `ls`, as well as `bash` and `bg_start`. File tools use the same built-in and configured patterns as bash, including `.env`, `.env.local`, `production.env`, SSH keys, and credential directories. A match denies the call, even with YOLO enabled, unless `yoloBypassProtectedPaths` is also enabled. The former `.env` approval path no longer skips normal file rules.

Recognized skill-file reads still take a separate skill approval path after protected-path enforcement and before external-directory and normal read policy checks. Their outcome comes from the skill policy, approval of the current request (including YOLO auto-approval), or an explicit user `/skill:<name>` request; they do not also apply ordinary `tools.read` or `external_directory` rules. This branch does not save a reusable session approval when `Allow Always` is selected. See [skills](#skills).

The remaining sections document this fork's current behavior.

Permission enforcement extension for the Pi coding agent that provides centralized, deterministic permission gates for tool, bash, MCP, skill, and special operations.

## Table of Contents

- [Important: read this](#important-read-this)
- [Coming from OpenCode?](#coming-from-opencode)
  - [Start here](#start-here)
  - [Important compatibility notes](#important-compatibility-notes)
  - [Minimal Pi agent example](#minimal-pi-agent-example)
  - [Compatibility matrix](#compatibility-matrix)
  - [Most important difference](#most-important-difference)
  - [Fast porting guide](#fast-porting-guide)
  - [Practical takeaway](#practical-takeaway)
- [Features](#features)
- [Installation](#installation)
  - [Git package](#git-package)
  - [Local extension folder](#local-extension-folder)
- [Usage](#usage)
  - [Quick Start](#quick-start)
  - [Permission States](#permission-states)
  - [Pi Integration Hooks](#pi-integration-hooks)
- [Configuration](#configuration)
  - [Settings in pi-permissions.jsonc](#settings-in-pi-permissionsjsonc)
  - [Desktop Notifications](#desktop-notifications)
  - [Auto Permission Mode](#auto-permission-mode)
  - [Runtime YOLO Control](#runtime-yolo-control)
  - [Code mode](#code-mode)
  - [Global Policy File](#global-policy-file)
  - [Global Per-Agent Overrides](#global-per-agent-overrides)
  - [Project-Level Policy Files](#project-level-policy-files)
- [Policy Reference](#policy-reference)
  - [`defaultPolicy`](#defaultpolicy)
  - [`tools`](#tools)
  - [`bash`](#bash)
    - [The safe-command registry](#the-safe-command-registry)
    - [Configuring `registryOverrides`](#configuring-registryoverrides)
    - [Write redirections](#write-redirections)
  - [`protectedPaths`](#protectedpaths)
  - [Bash Defaults](#bash-defaults)
  - [`mcp`](#mcp)
    - [MCP Tool Fallback via `tools.mcp`](#mcp-tool-fallback-via-toolsmcp)
  - [`skills`](#skills)
  - [`special`](#special)
- [Common Recipes](#common-recipes)
  - [Restricting write and edit tools](#restricting-write-and-edit-tools)
  - [Typical Developer Policy](#typical-developer-policy)
  - [Restricted Bash Surface](#restricted-bash-surface)
  - [MCP Discovery Only](#mcp-discovery-only)
  - [Per-Agent Lockdown](#per-agent-lockdown)
- [Technical Details](#technical-details)
  - [Permission Prompt Summaries](#permission-prompt-summaries)
  - [Subagent Permission Forwarding](#subagent-permission-forwarding)
  - [Logging](#logging)
  - [Architecture](#architecture)
    - [Module Organization](#module-organization)
    - [Performance Optimizations](#performance-optimizations)
  - [Threat Model](#threat-model)
  - [Schema Validation](#schema-validation)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Related Pi Extensions](#related-pi-extensions)
- [License](#license)

## Coming from OpenCode?

Yes — this extension was designed so OpenCode-style agent permission policies can be ported into Pi with minimal friction.

### Start here

| If you have this in OpenCode | In Pi, use this |
|---|---|
| Agent markdown file | `~/.pi/agent/agents/<agent-name>.md` (respects `PI_CODING_AGENT_DIR`) |
| YAML frontmatter | Same place: top of the markdown file |
| Agent instructions / system prompt body | Same file, below frontmatter |
| Agent permission rules | `permission:` inside that same frontmatter |

### Important compatibility notes

- **Agents are still markdown files with YAML frontmatter.**
- **Wildcard permissions still use last-match-wins ordering.**
- **Resource-qualified path rules are supported for path-bearing tools.** Use action-scoped `tools` keys like `read:/home/alice/project/generated/*` and scoped special keys like `external_directory:/home/alice/shared/*` when you need OpenCode-style directory rules.
- **Keep frontmatter simple when porting.** This extension intentionally supports `key: value` scalars and nested maps, not full YAML features like arrays, anchors, or multiline scalars.

### Minimal Pi agent example

```md
---
name: my-agent
mode: primary
description: My ported agent
permission:
  tools:
    read: allow
    grep: allow
  defaultPolicy:
    bash: ask
  mcp:
    "*": ask
---

Your agent instructions go here.
```

### Compatibility matrix

| OpenCode concept | Pi equivalent with this extension | Compatibility | Porting notes |
|---|---|---:|---|
| Agent markdown files with YAML frontmatter | `~/.pi/agent/agents/<agent-name>.md` | High | Your agent-local `permission:` frontmatter pattern carries over cleanly. |
| Wildcard precedence | Same last-declared-match-wins behavior | High | Broad rules first, specific overrides later. |
| `bash` permission rules | `permission.bash` | Medium | Convert command glob maps to word-prefix `allow`, `ask`, and `deny` rules. |
| Per-tool permission rules like `read`, `grep`, `list`, `task`, or arbitrary extension tool names | `permission.tools` | Medium-High | Pi groups registered tool names under `tools`, including built-ins and extension tools. |
| `external_directory` | `permission.special.external_directory` or `permission.special.external_directory:<path>/*` | Medium-High | Coarse fallback stays supported; add resource-qualified rules for specific outside-worktree directories. |
| `doom_loop` | `permission.special.doom_loop` | Reserved | Accepted policy key; this extension does not implement a doom-loop detector. |
| `skill` permission rules | `permission.skills` | Medium | Same purpose, but Pi uses a dedicated plural `skills` section. |
| MCP-related access | `permission.mcp` for proxy targets, `permission.tools` for direct registered tools | Medium | This is the biggest Pi-specific difference: proxy MCP targets and direct tool names are intentionally split. |
| OpenCode-specific permissions like `webfetch`, `websearch`, `question`, `lsp`, `todowrite` | Usually extension-specific Pi tool names under `permission.tools` | Low-Medium | These do not have universal built-in one-to-one Pi names; map them to the actual registered tools available in your Pi setup. |

### Most important difference

In OpenCode, many permission names live in one broad permission namespace. In Pi with this extension, there is a deliberate split:

| Use this when... | Put the rule here |
|---|---|
| You are targeting the registered **`mcp` proxy tool** and its internal server/tool targets | `permission.mcp` |
| You are targeting an actual registered tool name, including direct extension tools like `context7_*`, `github_*`, or `exa_*` | `permission.tools` |

### Fast porting guide

| If your OpenCode agent has... | In Pi, do this |
|---|---|
| `permission.bash` rules | Convert glob maps to word-prefix rules in `permission.bash`; use `permission.defaultPolicy.bash` for the fallback |
| `permission.external_directory` | Move it to `permission.special.external_directory` |
| `permission.doom_loop` | Move it to `permission.special.doom_loop` |
| `permission.skill` rules | Move them to `permission.skills` |
| Tool-ish permissions like `read`, `grep`, `list`, `task`, or third-party tool names | Put them in `permission.tools` |
| MCP server/tool target logic | Put proxy-target rules in `permission.mcp` |

### Practical takeaway

If you are coming from OpenCode, you usually do **not** need to rewrite your whole agent. In most cases, porting is just:

1. Keep the agent markdown/frontmatter structure.
2. Move OpenCode-style tool permissions into Pi's `tools` section.
3. Move `external_directory` and `doom_loop` into `special`.
4. Convert bash glob maps to word-prefix `allow`, `ask`, and `deny` rules. JSONC accepts arrays; agent frontmatter accepts comma-separated strings.
5. Split MCP proxy target rules into `mcp` and direct registered tool rules into `tools`.

## Features

- **Tool Filtering** — Hides disallowed tools from the agent before it starts (reduces "try another tool" behavior)
- **System Prompt Sanitization** — Removes denied tool entries from the `Available tools:` system prompt section so the agent only sees tools it can actually call
- **Runtime Enforcement** — Blocks/asks/allows at tool call time with UI confirmation dialogs and readable approval summaries
- **Bash Command Decomposition** — Every bash invocation is parsed with the canonical bash grammar (mvdan-sh) and decomposed into the commands it actually executes (including inside `$(...)`, backticks, `bash -c` strings, and wrappers like `timeout`/`env`/`xargs`) and the files it reads and writes; each piece is evaluated on its own, so pipes and `&&` chains of allowed commands never prompt
- **Safe-Command Registry** — Read-only commands (`rg`, `cat`, `git log`, ...) are allowed out of the box by a declarative, overridable registry, so most agent traffic needs zero config; unsafe forms (`fd -x`, `sed -i`, `rg --pre`) lose registry approval and use the prefix-rule checks or effective bash default
- **Protected Paths** — Secrets like `.env`, `.ssh/`, and `id_rsa*` are denied to file tools and shell commands by default — including via input redirection and `git show HEAD:.env` — outranking every allow rule
- **Session Family Approvals** — Local bash approval prompts summarize up to four blocking pieces plus an omitted count and offer `Allow for this session: <families>` when eligible; approved families silence matching pieces of later compounds while everything else still gets checked
- **MCP Access Control** — Server and tool-level permissions for MCP operations
- **Skill Protection** — Controls which skills can be loaded or read from disk, including multi-block prompt sanitization and path-inferred reads under Pi skill directories
- **Per-Agent Overrides** — Agent-specific permission policies via YAML frontmatter
- **Subagent Permission Forwarding** — Forwards `ask` confirmations from non-UI subagents back to the main interactive session
- **Runtime YOLO Control** — Lets users toggle yolo mode from the settings modal and lets other extensions toggle it through the runtime API
- **Turn Runtime Indicator** — Adds active agent-run runtime to Pi's `Working...` spinner through tool calls, excluding time spent waiting for permission decisions
- **Thought Duration Annotation** — Adds a gray `Thought for <time>` line immediately before the final assistant response
- **File-Based Debug Logging** — Writes verbose diagnostics and permission request/denial review entries to one debug file when enabled in `pi-permissions.jsonc`, including the responsible agent and raw tool-call input
- **JSON Schema Validation** — Full schema for editor autocomplete and config validation
- **External Directory Guard** — Enforces `special.external_directory` for ordinary path-bearing file calls outside the working directory; recognized skill reads use their separate skill approval path

## Installation

### Git package

Install this fork from Git:

```bash
pi install git:github.com/yrahul3910/pi-permission-system
```

The npm package `pi-permission-system` is upstream, not this fork.

### Local extension folder

Place this folder in one of the following locations:

| Scope   | Path |
|---------|------|
| Global default | `~/.pi/agent/extensions/pi-permission-system` (respects `PI_CODING_AGENT_DIR`) |
| Project | `.pi/extensions/pi-permission-system` |

Pi auto-discovers extensions in these paths.

> **Tip:** All `~/.pi/agent` paths shown in this document are defaults. If the `PI_CODING_AGENT_DIR` environment variable is set, pi uses that directory instead. The extension follows pi's `getAgentDir()` helper for the global permission file and session directories. Log paths are based on the installed extension's source directory. If you need policy lookup to come from a different global agent root, set `PI_PERMISSION_SYSTEM_POLICY_AGENT_DIR`.

## Usage

### Quick Start

1. Create the global policy file at the Pi agent runtime root (default: `~/.pi/agent/pi-permissions.jsonc`, respects `PI_CODING_AGENT_DIR`):

```jsonc
{
  "defaultPolicy": {
    "tools": "ask",
    "bash": "ask",
    "mcp": "ask",
    "skills": "ask",
    "special": "ask"
  },
  "tools": {
    "read": "allow",
    "write": "deny"
  }
}
```

2. Start Pi — the extension automatically loads and enforces your policy.

### Permission States

All permissions use one of three states:

| State   | Behavior                                    |
|---------|---------------------------------------------|
| `allow` | Permits the action silently                 |
| `deny`  | Blocks the action with an error message     |
| `ask`   | Prompts the user for confirmation via UI    |

When an `ask` permission prompts, the confirmation UI offers `Allow Once`, `Allow Always`, `Reject`, and `Reject with Reason`. `Allow Once` approves only the current request. For ordinary tool and external-directory prompts, `Allow Always` records an explicit matching approval for the current session only (in-memory, not persisted to disk), while plain `Reject` and `Reject with Reason` deny only the current request and do not silently become future defaults. YOLO/auto-response approvals also do not create saved approval rules; after YOLO mode is disabled, matching `ask` requests require approval again. When normal policy evaluation returns `deny`, saved approvals and YOLO do not relax it. The [file-tool exceptions](#file-tool-policy-exceptions) can skip normal tool/path evaluation.

For a local bash prompt, the dialog additionally offers `Allow for this session: <families>` when all blocking pieces are eligible ordinary commands, such as `git push origin main` under the default ask policy. A family is the command word, extended to `<cmd> <subcommand>` for subcommand-structured tools (`git`, `gh`, `cargo`, `npm`, `uv`, ...). Choosing it records session-only allow prefixes; later invocations still evaluate every piece, including substitutions, write targets, and protected paths. Families are re-derived from the command evaluation before saving. A matching explicit `bash.ask` rule does not offer a family approval. Neither do denied pieces, writes, syntax findings, opaque executables (`sudo`, `eval`, shells), or commands without a literal executable word. Forwarded dialogs do not currently offer family approval options.

### Pi Integration Hooks

The extension integrates via Pi's lifecycle hooks:

| Hook                 | Behavior                                                                                  |
|----------------------|-------------------------------------------------------------------------------------------|
| `before_agent_start` | Filters active tools, removes denied tool entries from the system prompt, and hides denied skills |
| `tool_call`          | Enforces permissions for every tool invocation                                            |
| `agent_start` / `agent_end` | Shows active runtime in Pi's `Working...` spinner until the final response is sent     |
| `message_end`        | Inserts the gray thought-duration annotation before a final assistant response            |
| `input`              | Tracks explicit `/skill:<name>` requests so user-invoked skill loads can proceed while agent-initiated reads remain policy-gated |

**Additional behaviors:**
- Unknown/unregistered tools are blocked before permission checks (prevents bypass attempts)
- The `Available tools:` system prompt section is rewritten to match the filtered active tool set
- Extension-provided tools like `task`, `mcp`, and third-party tools are handled through the same registered-tool permission layer instead of private built-in hardcodes
- When a subagent hits an `ask` permission without direct UI access, the request can be forwarded to the main interactive session for confirmation
- Generic extension-tool approval prompts include a bounded input preview; built-in file tools use concise human-readable summaries instead of raw multiline JSON
- Debug review entries include the responsible agent, raw prompt, raw tool-call input, command, target, and decision metadata for auditing.
- Ordinary path-bearing file calls (`read`, `write`, `edit`, `find`, `grep`, `ls`) evaluate `special.external_directory` before normal tool permission when an explicit path points outside `ctx.cwd`; recognized skill reads take the separate skill approval path first
- `read` calls under global and project Pi skill directories are checked against `skills` policy even when the skill entry is inferred from the path rather than an active prompt block.
- Structured edit payloads are summarized by operation and line count in prompts so permission decisions do not require raw multiline JSON.
- The runtime spans tool-call turns and freezes while any local or forwarded permission decision is awaiting a response, so approval wait time is not counted.
- On Pi versions with entry-renderer support, a gray `Thought for <time>` annotation is inserted immediately before the final response without adding anything to LLM context.

## Configuration

### Settings in pi-permissions.jsonc

**Location:** `~/.pi/agent/pi-permissions.jsonc`, the same file that contains permission rules. Respects `PI_CODING_AGENT_DIR` and the router policy directory.

Set `PI_PERMISSION_SYSTEM_CONFIG_PATH` to override the path for both settings and global permission rules.

All settings are optional. Missing keys use the defaults below; permission rules default to `ask`. The extension creates this file when it is missing. These fields belong at the top level alongside `tools`, `bash`, and `defaultPolicy`:

```json
{
  "enabled": true,
  "debug": false,
  "permissionMode": "ask",
  "autoReviewer": "luna",
  "yoloMode": false,
  "yoloBypassProtectedPaths": false,
  "desktopNotifications": true,
  "forwardedPromptTimeoutSeconds": 600
}
```

| Key | Default | Description |
|-----|---------|-------------|
| `enabled` | `true` | Master switch. When `false`, the extension skips all registrations and startup work (permission hooks, commands, runtime API, forwarding). |
| `debug` | `false` | Enables verbose diagnostics and permission review entries in `logs/pi-permission-system-debug.jsonl` |
| `permissionMode` | `"ask"` | Startup mode: `ask`, `auto`, or `yolo`. Runtime mode changes are session-local and are not saved. |
| `autoReviewer` | `"luna"` | Auto reviewer: `luna`, `jev`, or a `provider/model-id` from Pi's model registry. Saved by the settings modal. See authentication below. |
| `yoloMode` | `false` | Legacy startup default for yolo mode in new sessions. Runtime toggles (settings modal or runtime API) are session-scoped: they are never written back to this file and never propagate to other running sessions |
| `yoloBypassProtectedPaths` | `false` | With YOLO on, bypass the protected-path guard for file tools, bash, and background commands. Explicit denies remain enforced. |
| `desktopNotifications` | `true` | Sends a native desktop notification when a permission prompt is waiting and this terminal tab is not focused |
| `forwardedPromptTimeoutSeconds` | `600` | Countdown in seconds before an unanswered subagent prompt is denied. A positive number enables it; `null` disables it. Change it in the settings modal under **Subagent prompt timeout**. |

The modal saves to this same file and preserves permission rules and JSONC comments. There is no separate extension config or migration. Extension settings are read from the global file; project policy files continue to control project permission rules.

Debug output writes only under the extension directory by default. Set `PI_PERMISSION_SYSTEM_LOGS_DIR` to redirect the debug file to a specific directory. No debug output is printed to the terminal.

### Background shell commands

The `bg_start` tool uses the same command parser, protected-path rules, redirection checks, and session-approved command families as `bash`. Setting `tools.bg_start` to `allow` enables the tool but does not bypass bash policy. The matching tool rule, or `defaultPolicy.tools` when no rule matches, also applies. A tool-level `ask` requires approval even for a command bash policy allows, and a tool-level `deny` blocks the invocation.

The background tool's `working_dir` is resolved against the session directory before checking commands. Both directories are then resolved to their real filesystem paths for containment checks and relative command-path evaluation. Calls with a missing or unresolvable directory are blocked; neither the process directory nor a caller-supplied `cwd` can substitute for the session directory. A directory outside the session, including the target of an in-project symlink, must also pass `special.external_directory`.

Permission prompts identify `bg_start`, the command, and its working directory, including when a tool-level policy requires approval. "Allow Always" approves that exact background command in that resolved working directory for the session, including when only the tool policy required approval. A different directory requires its own approval; symlink aliases of the approved directory share the approval. It does not approve every background command in the directory, and wildcard characters in the command remain literal approval text. Session-approved command families are intentionally shared between `bash` and `bg_start`; both use the same bash policy, while background tool and protected-path restrictions still apply.

### Desktop Notifications

When a tool call needs approval, the extension can pop a native desktop notification so you are not left waiting on a tab you are not looking at. Toggle it from the `/permission-system` settings modal or the `desktopNotifications` config key.

Notifications are delivered with the platform-native notifier and therefore do not depend on your terminal or multiplexer:

- **macOS** — [`terminal-notifier`](https://github.com/julienXX/terminal-notifier) if installed (recommended), otherwise `osascript` (Notification Center)
- **Linux/BSD** — `notify-send` (install `libnotify` if missing)
- **Windows** — PowerShell toast notification

> **Recommended on macOS: install `terminal-notifier`** (`brew install terminal-notifier`). When present, the extension uses it automatically. It is preferred over the `osascript` fallback because `osascript` posts notifications as "Script Editor": clicking one launches Script Editor's open-file dialog, and Script Editor must be granted notification permission in **System Settings → Notifications** or the notification is silently dropped. `terminal-notifier` has its own notification identity, and clicking a notification reactivates your terminal (e.g. Ghostty) instead of opening a file dialog.

**Focus detection.** To avoid notifying you when you *are* looking at the tab, the extension enables terminal focus reporting (DEC private mode `1004`) and watches for focus-in/out events. Terminals send these events only when focus changes, so the extension assumes the tab is focused until it sees a focus-out; it notifies only while the tab is known to be unfocused.

> **tmux users (e.g. tmux inside Ghostty):** tmux only forwards focus events to pi when focus reporting is enabled in your tmux config. Add this to `~/.tmux.conf`:
>
> ```tmux
> set -g focus-events on
> ```
>
> Ghostty supports focus reporting natively, so with that option set the full chain (Ghostty -> tmux -> pi) works and off-tab detection is accurate. Without it, tmux swallows the focus events and the extension never sees a focus-out, so it sends no notifications.

### Auto Permission Mode

Use `/permissions auto` to enable automatic review for the current session. Use `/permissions ask` for manual approval or `/permissions yolo` for YOLO. `/permission-system` offers the same **Permission mode** selector and an **Auto-mode reviewer** selector. The status indicator shows the reviewer, such as `auto (luna)` or `auto (anthropic/claude-sonnet-5-5)`.

To start new sessions in auto mode, add these top-level settings to `~/.pi/agent/pi-permissions.jsonc`:

```json
{
  "permissionMode": "auto",
  "autoReviewer": "luna",
  "yoloMode": false
}
```

`autoReviewer` defaults to `luna`. Set it to `jev` to use Jev, or to any `provider/model-id` Pi knows, such as `anthropic/claude-sonnet-5-5`, to review with that model. The settings modal cycles between `luna`, `jev`, and the model set in the file. Legacy `yoloMode: true` takes precedence over `permissionMode`; set it to `false` when switching a startup configuration to auto.

| Reviewer | Model | Authentication |
|----------|-------|----------------|
| Luna with a Codex main model | `gpt-6-luna` | Uses Pi's `openai-codex` provider and its authenticated credentials, including OAuth. No `OPENAI_API_KEY` required. |
| Luna with any other main model | `gpt-6-luna` | Requires `OPENAI_API_KEY` in the Pi process environment; calls the OpenAI Responses API. |
| Jev | `jev-1.13.0` | Requires `TYPESAFE_API_KEY` in the Pi process environment; calls TypeSafe's System One API. |
| `provider/model-id` | The named model | Uses Pi's credentials for that provider, including keyless ambient credentials such as AWS profiles, like switching the main model to it. The model must be in Pi's registry. Structured output is not enforced, so decision objects are read even inside prose or code fences. If they disagree, you are asked. |

Review uses the main model's **provider**, not its name: an OpenAI API model still uses `OPENAI_API_KEY`. Codex review runs Luna through Pi's provider; it does not invoke Codex's internal auto-reviewer. Missing credentials, unavailable models, invalid responses, and the 20-second reviewer timeout all fall back to a user prompt. Providers are never silently switched.

Auto review applies to actions whose policy result is `ask`. Existing allow rules continue to allow; explicit denies and protected-path checks remain enforced. A reviewer approval applies once and creates no lasting permission rule. On Pi versions with entry-renderer support, each reviewer approval adds a green `Auto-review approved: <tool> (<reviewer>)` transcript line without adding model context. This reports the reviewer's decision, not the final tool outcome: other permission checks can still block the action. Forwarded reviews appear in the parent's transcript. A reviewer denial opens the normal approval dialog, where the user can approve or reject. Without an interactive UI or a forwarding parent, an unresolved request is denied. Cancelling a turn or changing modes cancels pending reviews.

The reviewer receives the proposed tool arguments, working directory, latest assistant text, and user messages from the active branch before the action. User instructions and the proposed action are never shortened. Tool calls and results retain the newest whole records within an 80,000-character serialized budget, including forwarded parent and child context. The largest remaining history list loses its oldest half on each pass until the input fits. Each context includes `omitted_tool_history` counts when records were removed; counts accumulate through forwarding. This budget leaves headroom under Jev's 32k-token state-and-question limit, but character counts are only an estimate. If user instructions, action arguments, or other retained context alone exceed the budget, review still falls back to manual approval.

Older omitted tool evidence may contain relevant risk information. The reviewer is told about omissions and must request approval when missing evidence matters to a potentially high-risk effect. Branch summaries, compaction, images, and other unsupported context messages or content parts still require manual approval because this serializer cannot reconstruct their evidence. This also applies to parent context and older forwarded snapshots marked as truncated. Hidden reasoning is excluded. Review context is sent to the selected provider, including when the acting model uses a different provider. The reviewer has no execution tools. Low-risk and bounded reversible work, including ordinary temporary-file work, can be approved automatically.

Subagents forward their action and context to the interactive parent. The parent uses its mode, selected reviewer, model provider, and credentials, while retaining the child's working directory and adding parent user instructions and tool evidence with the parent's working directory. This works across worktrees without loading API keys in each child. Existing forwarding setup still applies: separate-process routers must supply the parent session ID and a shared forwarding directory; in-process children use the discovered interactive parent. A different working directory alone does not prevent forwarding. Older children without an action snapshot fall back to a manual parent prompt.

**Authentication follow-up:** add a managed credential source for Luna when the main model is not Codex, so `OPENAI_API_KEY` is no longer required. This remains unimplemented; the future change should preserve explicit provider selection and parent-owned subagent credentials.

### Runtime YOLO Control

Use `/yolo` to toggle YOLO mode on or off for the current session. The command reports the new state and updates the status bar. Use `/permission-system` to open the settings modal and select Ask, Auto, or YOLO interactively. In interactive TUI mode, the settings modal uses Pi's renderer-provided theme and does not require a separate global `initTheme()` call before opening.

To let YOLO access protected paths through both file and shell tools, set this top-level field in `~/.pi/agent/pi-permissions.jsonc`:

```jsonc
{
  "yoloBypassProtectedPaths": true
}
```

Then enable YOLO with `/yolo`. The same setting is available as **YOLO bypasses protected paths** in `/permission-system` and is saved to the global file. With the setting off, protected paths deny rather than prompt. With YOLO off, the setting has no effect. This bypass covers built-in patterns and additions in `protectedPaths`; command, file, external-directory, and shell-syntax deny rules remain enforced. It does not enable a tool hidden by policy.

Other extensions can toggle yolo mode immediately through the shared runtime API:

```ts
type PermissionSystemGlobal = typeof globalThis & {
  __piPermissionSystem?: {
    toggleYoloMode(options?: { source?: string }): { error?: string };
  };
};

pi.registerShortcut("f8", {
  description: "Toggle pi-permission-system YOLO mode",
  handler: () => {
    const permissionSystem = (globalThis as PermissionSystemGlobal).__piPermissionSystem;
    const result = permissionSystem?.toggleYoloMode({ source: "my-extension" });
    if (result?.error) {
      // Notify or log the error in your extension.
    }
  },
});
```

The runtime API exposes `getYoloMode()`, `setYoloMode(enabled, options?)`, and `toggleYoloMode(options?)`. The shared global API controls its registered owner, ordinarily the interactive parent; it is not a per-caller API for arbitrary in-process children. Runtime updates change that owner's in-memory YOLO state and are never saved. Each newly loaded extension instance takes its startup YOLO value from `pi-permissions.jsonc`; lifecycle refreshes preserve its current toggle.

### Code mode

Pi 0.99.0 introduced code mode, which lets models orchestrate tool calls with JavaScript. Pi exposes each nested tool call to permission extensions with its actual arguments, so the usual checks still apply. Add `codemode` to your existing `tools` section to skip the outer script approval:

```json
{
  "tools": {
    "codemode": "allow"
  }
}
```

This permits the script to run, not every tool it calls. Nested calls still follow their own allow, ask, and deny rules. Without an allow rule, the outer call also prompts when its effective tool policy is `ask`.

Native MCP tools named `mcp__<server>__<tool>` use `tools` rules, not the dedicated `mcp` section, which applies only to the registered `mcp` proxy tool. Codemode's `models.classify()` helper is not a tool call and does not receive a separate permission check.

### Global Policy File

**Location:** global Pi policy file (default: `~/.pi/agent/pi-permissions.jsonc`, respects `PI_PERMISSION_SYSTEM_POLICY_AGENT_DIR` when set and otherwise follows `PI_CODING_AGENT_DIR`)

The policy file is a JSON object with these sections:

| Section         | Description                                         |
|-----------------|-----------------------------------------------------|
| `defaultPolicy` | Fallback permissions per category                   |
| `tools`         | Pattern-based tool permissions for registered tools |
| `bash`          | Prefix rule lists (`allow`/`ask`/`deny`), syntax policy, and registry overrides |
| `protectedPaths` | Additional protected path patterns denied to every bash command |
| `mcp`           | MCP server/tool permissions for calls routed through a registered `mcp` tool |
| `skills`        | Skill name pattern permissions                      |
| `special`       | Reserved permission checks such as external directory access |

> **Note:** JSONC comments and trailing commas are supported. If parsing still fails, the extension falls back to the default global policy and shows a warning in the TUI when available. Category defaults become `ask`, but the bash registry can still allow commands and other policy layers still apply.

### Global Per-Agent Overrides

Override global permissions for specific agents via YAML frontmatter in the global Pi agents directory (default: `~/.pi/agent/agents/<agent-name>.md`, respects `PI_PERMISSION_SYSTEM_POLICY_AGENT_DIR` when set and otherwise follows `PI_CODING_AGENT_DIR`):

```yaml
---
name: my-agent
permission:
  tools:
    read: allow
    write: deny
    mcp: allow
  bash:
    allow: "cargo test, bun test"
    deny: "git push --force"
  mcp:
    chrome_devtools_*: deny
    exa_*: allow
  skills:
    "*": ask
---
```

**MCP behavior:** `permission.tools.mcp` is the coarse entry/fallback permission for a registered `mcp` tool when one is available. More specific `permission.mcp` target rules override that fallback when they match.

**Limitations:** The frontmatter parser is intentionally minimal. Use only `key: value` scalars and nested maps. Avoid arrays, multi-line scalars, and YAML anchors. If you are porting from OpenCode, simplify richer YAML frontmatter before expecting a clean migration.

### Project-Level Policy Files

The extension can also layer project-local permission files relative to the active session working directory:

| Scope | Path |
|-------|------|
| Project policy | `<cwd>/.pi/agent/pi-permissions.jsonc` |
| Project agent override | `<cwd>/.pi/agent/agents/<agent-name>.md` |

Project-local files use the same formats as the global policy file and global agent frontmatter. These project files are resolved from Pi's current session `cwd`, so they are workspace-specific and do **not** move under `PI_CODING_AGENT_DIR`.

**Precedence order:**
1. Global policy file
2. Project policy file
3. Global agent frontmatter
4. Project agent frontmatter

Later trusted layers override earlier layers within the same permission category, and project-local layers can tighten policy by adding `deny` rules. Project-local policy cannot relax a `deny` from the global policy file or global agent frontmatter: an `allow` or `ask` in a project policy is ignored when the latest matching trusted layer is `deny`. For wildcard-based sections like `tools`, `mcp`, `skills`, and `special`, matching still follows **last matching rule wins** within the applicable trust boundary, with global/system `deny` rules acting as floors for project-local overrides. Bash rule lists concatenate across layers and combine by rule type (`deny` > protected paths > `ask` > `allow`), so a project layer can add rules but a `deny` from any layer always wins.

---

## Policy Reference

### `defaultPolicy`

Sets fallback permissions when no specific rule matches:

```jsonc
{
  "defaultPolicy": {
    "tools": "ask",
    "bash": "ask",
    "mcp": "ask",
    "skills": "ask",
    "special": "ask"
  }
}
```

### `tools`

Controls tools by registered name pattern. This is the recommended standalone format for **all** tool entries, including Pi built-ins and arbitrary third-party extension tools. Patterns use `*` wildcards and follow last-declared-match semantics, so put broad fallbacks first and specific overrides later.

| Tool name example     | Description |
|-----------------------|-------------|
| `bash`                | Shell command execution (tool-level fallback before `bash` pattern rules) |
| `read` / `write`      | Canonical Pi built-in file tools |
| `mcp`                 | Registered MCP proxy tool entry/fallback when available |
| `task`                | Delegation tool handled like any other registered extension tool |
| `third_party_tool`    | Arbitrary registered extension tool |
| `context7_*`          | Wildcard for direct tools registered by another extension |
| `*`                   | Fallback for every registered tool not matched by a later rule |

```jsonc
{
  "tools": {
    "*": "ask",
    "context7_*": "ask",
    "third_party_tool": "ask",
    "mcp": "allow",
    "read": "allow",
    "write": "deny"
  }
}
```

Unknown or absent tools are not required in the config. If another extension is not installed, its tool simply will not be registered at runtime, and this extension will block attempts to call that missing tool before permission checks run. Wildcard `tools` rules apply to direct tools from any extension; no adapter-specific naming is required.

Path-bearing built-ins (`read`, `write`, `edit`, `find`, `grep`, `ls`) can also use action/resource keys in `tools` with normalized absolute paths. Use this when a tool should be allowed or denied only for a specific directory resource:

```jsonc
{
  "tools": {
    "read": "ask",
    "read:/home/alice/project/generated/*": "allow",
    "write": "deny"
  }
}
```

Action-scoped resource rules use the same wildcard/last-match behavior as other tool rules. Ordinary outside-worktree file calls must also satisfy `special.external_directory`. Recognized skill reads use the separate [skill policy path](#file-tool-policy-exceptions), after protected-path enforcement.

> **Note:** At command-evaluation time, `tools.bash` supplies a fallback after prefix rules, the registry, and protected paths. Tool exposure is checked earlier: if the matching `tools.bash` rule or effective `defaultPolicy.bash` is `deny`, Pi removes `bash` from the active tools. Command-prefix and registry allowances do not restore that tool.
>
> **Note:** Setting `tools.mcp` controls coarse access to a registered `mcp` proxy tool when one is available. Specific `mcp` rules still override it when a proxy target pattern matches. Direct MCP tools registered by extensions are regular registered tools and should be controlled with `tools` patterns such as `context7_*` or `github_*`.
>
> **Note:** Top-level shorthand is only supported for the canonical Pi built-ins (`bash`, `read`, `write`, `edit`, `grep`, `find`, `ls`) in agent frontmatter. Use `permission.tools.<name>` for `mcp`, `task`, and any third-party tool.

### `bash`

Bash permissions were redesigned around one idea: **a command is judged by what it actually does, not by what its string looks like.** Every invocation is parsed with the canonical bash grammar (via `mvdan-sh`) and decomposed into:

- the simple commands it executes — on either side of pipes and `&&`/`||`/`;` chains, inside `$(...)`/backtick/process substitutions, in loop and conditional bodies, inside `bash -c "..."` strings, and behind unwrapped wrappers (`env`, `timeout`, `nice`, `xargs`, `stdbuf`, `nohup`, `setsid`, `time`, `command`, and leading `VAR=x` assignments);
- the files it reads and writes through redirections (heredoc bodies are data, `2>&1`-style fd duplications and `/dev/null` are non-effects).

Each executed command is resolved individually:

1. A protected argv token or literal expansion fragment causes `deny`.
2. A matching `deny` prefix rule causes `deny`.
3. An opaque executable requires `ask`.
4. A matching `ask` prefix rule causes `ask`.
5. A vouched safe-command registry invocation is allowed.
6. A matching config or session allow prefix is checked against the unsafe-argument guard described below.
7. Otherwise, the matching `tools.bash` rule supplies the fallback, followed by `defaultPolicy.bash` (`ask` out of the box).

Write redirection targets additionally need write permission (see below). The overall answer is the most restrictive across all pieces — and **when every piece resolves to allow, there is no prompt at all**: `rg foo | wc -l` and `git log --oneline | head` run silently under an empty config. An unknown `cmd` in `cmd >/dev/null 2>&1` still needs approval, as does `cargo test` in `FOO=1 timeout 5 cargo test` unless an allow rule covers it.

Rules are **word-prefix lists**, not globs:

```jsonc
{
  "bash": {
    "allow": ["cargo clippy", "cargo test", "bun test", "uv run pytest"],
    "ask": ["git diff"],          // force a prompt even though the registry vouches
    "deny": ["git push --force"],
    "syntax": {                    // optional; these are the defaults
      // all default-denied constructs: `(...)`, `{ ...; }`,
      // function declarations, coprocesses
      "subshells": "deny",
      "unanalyzable": "ask"        // parse failures etc. (fails closed)
    },
    "registryOverrides": {}
  }
}
```

A rule matches when its words prefix the command's normalized argv: `"cargo test"` covers `cargo test --workspace`, `"rg"` covers any rg invocation. Quoting tricks don't evade matching (`cat .e''nv` normalizes to `cat .env`). In agent frontmatter, where the minimal YAML parser cannot express arrays, use a comma-separated string: `allow: "cargo test, bun test"`.

`sudo`, `doas`, `su`, `eval`, `exec`, `source`, and shells run on script files are **opaque**: they always prompt at minimum and cannot be covered by allow rules.

#### The safe-command registry

Most read-only commands need no config at all. A declarative registry (`src/safe-commands.ts`, reproduced under [Defaults](#bash-defaults)) **vouches** for the plain read-only invocation of common utilities. A row stops vouching when:

- an argument matches the row's `unsafeArgs` (`fd -x`, `sed -i`, `sort -o`, `find -exec`, `rg --pre`, ...), or an `unsafePatterns` regex (sed `e`-flag scripts);
- for subcommand-structured tools, the leading non-flag words don't start with a listed `safeSubcommands` word sequence (`git log` is vouched; `git push` is not).

An unvouched invocation is evaluated like any unknown command, with one guard: **an allow rule only covers an unsafe-argument invocation if the rule names the argument** — `"sed -i"` opts into in-place edits, plain `"sed"` does not. Unsafe-pattern and expansion-carrying invocations of restricted rows cannot be covered by allow rules. Without a matching allow rule, they use the effective bash default (the matching `tools.bash` rule, then `defaultPolicy.bash`). It defaults to `ask`, but an `allow` fallback permits them unless another check blocks the command.

#### Configuring `registryOverrides`

`registryOverrides` adjusts the registry per executable: `null` disables a built-in row, an object replaces or adds one (same fields: `safeSubcommands`, `unsafeArgs`, `unsafePatterns` as regex strings). It lives under the `bash` section of the global or project policy file:

```jsonc
// ~/.pi/agent/pi-permissions.jsonc
{
  "bash": {
    "registryOverrides": {
      // Disable a built-in row: sed loses its automatic vouch, so every sed
      // invocation is evaluated like an unknown command (your prefix rules,
      // then defaultPolicy.bash — i.e. it prompts under an empty config).
      "sed": null,

      // Add an unrestricted row for a command the registry doesn't know:
      // plain `bat` invocations are vouched read-only, so
      // `bat src/index.ts | head` runs without a prompt.
      "bat": {},

      // Add a restricted row: `yq` is vouched read-only, but in-place edits
      // void the vouch and prompt unless an allow rule names the flag
      // (`"yq -i"` would opt in, plain `"yq"` would not).
      "yq": { "unsafeArgs": ["-i", "--inplace"] },

      // Add a subcommand-structured row: only these read-only docker forms
      // are vouched; `docker run ...` still prompts.
      "docker": { "safeSubcommands": ["images", "inspect", "ps", "version"] },

      // An object REPLACES the built-in row wholesale, it does not merge
      // with it — to extend `jj` with `bookmark list`, restate the built-in
      // subcommands and unsafe args you want to keep:
      "jj": {
        "safeSubcommands": ["bookmark list", "diff", "file list", "file show", "log", "op log", "show", "status"],
        "unsafeArgs": ["--config", "--config-toml", "--config-file"]
      }
    }
  }
}
```

Notes:

- Keys are executable names (the command word after wrappers are unwrapped). Opaque executables (`sudo`, `eval`, shells on script files) cannot be made safe this way — they always prompt.
- A row only vouches for the plain read-only invocation; it never grants more. Deny rules, protected paths, and write-redirection policy still outrank a vouch, and rows with any restriction fields refuse to vouch for invocations carrying expansions like `$VAR`.
- `unsafePatterns` entries are regex strings (e.g. `"unsafePatterns": ["\\bsystem\\s*\\("]`) compiled at load; an invalid regex is skipped with a warning.
- Explicitly empty lists are treated as absent: `"cat": { "unsafeArgs": [] }` behaves like `"cat": {}`.
- Overrides merge per executable across policy layers (global policy → project policy → global agent frontmatter → project agent frontmatter), later layers winning per key. In practice, define them in the JSONC policy files: the minimal agent-frontmatter YAML parser cannot express the arrays or `null` values this section needs.

#### Write redirections

`>`-style redirection targets need write permission, resolved as: explicit `write:<path>` rules in `tools` → default temp-dir allowance (`/tmp`, `/private/tmp`, `$TMPDIR`, `/var/folders`) → the bare `write` tool state → ask. So out of the box `echo x > /tmp/scratch` runs silently while `echo x > src/index.ts` prompts, and `"write:/home/alice/project/generated/*": "allow"` opens that directory. Resource patterns must use normalized absolute paths; `write:./generated/*` does not match an absolute target.

### `protectedPaths`

Protected paths are **denied to file tools and shell commands by default**. YOLO skips this guard only when `yoloBypassProtectedPaths` is enabled. For shell commands the guard outranks allow rules and the registry — covering plain arguments, input redirections (`tr x y < .env`), and repo-path forms (`git show HEAD:.env`). Patterns are globs matched against every argv token and redirection target, whole or per `/`- and `:`-segment. The built-in list (see [Defaults](#bash-defaults)) covers `.env` variants, `.ssh`/`.aws`/`.gnupg`/`.kube`/`.docker`, ssh keys, `*.pem`-style key files, shell history, and credential files. The top-level `protectedPaths` array appends to it:

```jsonc
{
  "protectedPaths": ["*.secret", "vault-*"]
}
```

File tools check both the original path and its absolute and session-relative forms, so a custom pattern such as `secrets/*` covers relative and absolute requests within the session directory. `grep.glob` and `find.pattern` are checked as filename selectors, including relative to their search directory; `grep.pattern` is a content query. Selectors such as `.env*` also use the shell guard’s check of the text remaining after glob operators are removed; this does not expand globs or enumerate files. These checks inspect explicit paths and selectors, not the files returned by a broad search, and do not filter protected files from search results.

Protected-path checks also see the **literal fragments** of arguments and redirect targets that contain expansions, so `cat "$HOME/.env"` and `tr x y < "$DIR/.env"` are denied even though the full path cannot be resolved statically. The residual limitation: a variable whose *entire value* names a protected file (`FILE=.env; cat $FILE`) cannot be caught without runtime dataflow — protected paths are a tripwire against accidental and casual access, not a sandbox. (Restricted registry rows already refuse to vouch for any invocation carrying expansions, and unknown commands with expansions use matching prefix rules, then the effective bash default, normally `ask`.)

> **Migrating from the pre-redesign format:** glob maps like `"rg *": "allow"` and the `bashSafety` section are no longer read; loading a config that contains them logs a one-time warning with suggested prefix-rule replacements. Most old allow entries are simply covered by the registry and can be dropped; `.env`-style deny globs are covered by protected paths.

### Bash Defaults

Everything below ships built in and is what an **empty config** gives you. Registry rows, syntax policy, and write permissions are configurable through [`registryOverrides`](#configuring-registryoverrides), `bash.syntax`, and `write:<path>` rules. `protectedPaths` adds patterns to the built-in protected list; it cannot remove built-ins.

**Registry rows without command-specific restrictions:**

A global 2,000-character argument-length cap still applies; oversized arguments void registry approval.

`basename`, `cat`, `cksum`, `cmp`, `column`, `comm`, `cut`, `df`, `diff`, `dirname`, `du`, `echo`, `expand`, `expr`, `false`, `file`, `fold`, `grep`, `head`, `hexdump`, `hostname`, `id`, `jq`, `ls`, `md5`, `md5sum`, `nl`, `od`, `printf`, `ps`, `pwd`, `readlink`, `realpath`, `seq`, `sha1sum`, `sha256sum`, `shasum`, `sleep`, `stat`, `strings`, `sw_vers`, `tail`, `test`, `tr`, `tree`, `true`, `type`, `uname`, `unexpand`, `uniq`, `uptime`, `wc`, `which`, `whoami`, `:`, `[`, `cd`, `export`, `hash`, `local`, `read`, `set`, `shift`, `unset`

**Registry — vouched with restrictions** (an unsafe argument or unlisted subcommand voids the vouch; prefix-rule checks or the effective bash default then apply):

| Command | Restrictions |
|---------|--------------|
| `date` | unsafe args: `-s`, `--set` |
| `sort` | unsafe args: `-o`, `--output` |
| `sed` | unsafe args: `-i`, `--in-place`; unsafe script patterns (execution expressions) |
| `rg` | unsafe args: `--pre`, `--hostname-bin` |
| `fd` | unsafe args: `-x`, `-X`, `--exec`, `--exec-batch` |
| `find` | unsafe args: `-exec`, `-execdir`, `-ok`, `-okdir`, `-delete`, `-fprintf`, `-fprint`, `-fprint0`, `-fls` |
| `git` | vouched subcommands: `blame`, `cat-file`, `describe`, `diff`, `grep`, `log`, `ls-files`, `ls-tree`, `reflog show`, `rev-list`, `rev-parse`, `shortlog`, `show`, `stash list`, `status`, `worktree list`; unsafe args: `-c`, `--exec-path`, `--ext-diff`, `--upload-pack`, `--receive-pack`, `--output`, `-o` |
| `jj` | vouched subcommands: `diff`, `file list`, `file show`, `log`, `op log`, `show`, `status`; unsafe args: `--config`, `--config-toml`, `--config-file` |

**Wrappers (unwrapped to the command they run):** `command`, `env`, `nice`, `nohup`, `setsid`, `stdbuf`, `time`, `timeout`, `xargs`, plus leading `VAR=x` assignments and `bash -c "..."` strings (parsed recursively).

**Opaque (always prompt, never rule-coverable):** `.`, `doas`, `eval`, `exec`, `source`, `su`, `sudo`.

**Subcommand-structured families (session approvals use `<cmd> <subcommand>`):** `bun`, `cargo`, `docker`, `gh`, `git`, `go`, `jj`, `kubectl`, `npm`, `npx`, `pip`, `pnpm`, `uv`, `uvx`, `yarn`.

**Protected paths (denied to every bash command):**

`.env`, `.env.*`, `*.env`, `.envrc`, `.netrc`, `.npmrc`, `.pypirc`, `id_rsa*`, `id_ed25519*`, `id_ecdsa*`, `id_dsa*`, `*.pem`, `*.p12`, `*.pfx`, `*.key`, `.ssh`, `.aws`, `.gnupg`, `.kube`, `.docker`, `*_history`, `.git-credentials`, `credentials`, `credentials.json`

**Write redirections:** allowed to `/dev/null`, `/dev/stdout`, `/dev/stderr`, fd duplications (`2>&1`, `>&2`), and under `/tmp`, `/private/tmp`, `$TMPDIR`, `/var/folders`; everywhere else asks unless a `write:<path>` rule or the `write` tool state says otherwise.

**Syntax policy:** subshells `(...)`/brace groups `{ ...; }`/function declarations/coprocesses are denied; parse failures and unresolvable constructs ask (fail closed). Loops, conditionals, `[[ ]]` tests, arithmetic, and heredocs are fine — their contents are evaluated like everything else.


### `mcp`

MCP permissions match against derived targets from tool input. These rules are more specific than `tools.mcp` and override that fallback when a pattern matches:

| Target Type       | Examples                                    |
|-------------------|---------------------------------------------|
| Baseline ops      | `mcp_status`, `mcp_list`, `mcp_search`, `mcp_describe`, `mcp_connect` |
| Server name       | `myServer`                                  |
| Server/tool combo | `myServer:search`, `myServer_search`        |
| Generic           | `mcp_call`                                  |

```jsonc
{
  "mcp": {
    "*": "ask",
    "myServer:*": "ask",
    "mcp_status": "allow",
    "mcp_list": "allow",
    "dangerousServer": "deny"
  }
}
```

> **Note:** Baseline discovery targets may auto-allow when you permit any MCP rule.

#### MCP Tool Fallback via `tools.mcp`

A registered `mcp` tool can use `tools.mcp` as an entry permission point. This provides a fallback when no specific MCP pattern matches:

```jsonc
{
  "tools": {
    "mcp": "allow"
  }
}
```

This is useful for per-agent configurations where you want to grant MCP access broadly:

```yaml
# In the global Pi agents directory (default: ~/.pi/agent/agents/researcher.md; respects PI_CODING_AGENT_DIR)
---
name: researcher
permission:
  tools:
    mcp: allow
---
```

The permission resolution order for MCP operations:
1. Specific `mcp` patterns (e.g., `myServer:toolName`, `myServer_*`)
2. `tools.mcp` fallback (if set)
3. `defaultPolicy.mcp`

### `skills`

Skill name patterns use `*` wildcards:

```jsonc
{
  "skills": {
    "*": "ask",
    "dangerous-*": "deny"
  }
}
```

Skill-read enforcement also applies when a `read` path is under the global Pi skills directory (`~/.pi/agent/skills` or `PI_CODING_AGENT_DIR/skills`) or the active project's `.pi/agent/skills` directory. In that case the skill name is inferred from the path and checked against `skills` policy even if no active prompt block listed the skill; direct user `/skill:<name>` requests are allowed to proceed for that requested skill.
### `special`

Reserved permission checks:

| Key                  | Description                              |
|----------------------|------------------------------------------|
| `doom_loop`          | Reserved policy key; this extension does not implement a doom-loop detector |
| `external_directory` | Coarse fallback for ask/allow/deny decisions on path-bearing built-in tools (`read`, `write`, `edit`, `find`, `grep`, `ls`) when they target paths outside the active working directory |
| `external_directory:<path>/*` | Resource-qualified external-directory rule for a specific normalized outside-worktree directory |

```jsonc
{
  "special": {
    "doom_loop": "deny",
    "external_directory": "ask",
    "external_directory:/home/alice/shared/*": "allow"
  }
}
```

For ordinary file calls, `external_directory` is evaluated before the normal tool permission check. Recognized skill reads return from their skill approval path before either check. For example, `tools.read: "allow"` can permit ordinary reads while `special.external_directory: "ask"` still requires confirmation before reading `../outside.txt` or an absolute path outside `ctx.cwd`. Add `external_directory:<normalized-absolute-directory>/*` when a known outside directory should be allowed or denied without changing the coarse fallback. Optional-path search tools (`find`, `grep`, `ls`) skip this check when no `path` is provided because they default to the active working directory.

---

## Common Recipes

### Restricting write and edit tools


This recipe restricts ordinary file-tool writes and edits. It is not strict read-only enforcement: the bash registry remains active, default temporary-directory redirection allowances precede a bare `write` deny, and the file-tool exceptions described above still apply.

```jsonc
{
  "defaultPolicy": { "tools": "ask", "bash": "ask", "mcp": "ask", "skills": "ask", "special": "ask" },
  "tools": {
    "read": "allow",
    "grep": "allow",
    "find": "allow",
    "ls": "allow",
    "write": "deny",
    "edit": "deny"
  }
}
```

### Typical Developer Policy

The registry handles the read-only core, so a working config is small — allow your build/test commands and stop:

```jsonc
{
  "defaultPolicy": { "tools": "ask", "bash": "ask", "mcp": "ask", "skills": "ask", "special": "ask" },
  "bash": {
    "allow": ["cargo clippy", "cargo check", "cargo test", "bun test", "uv run pytest", "gh run view"],
    "deny": []
  }
}
```

With this policy `rg foo | wc -l`, `git log --oneline | head`, `sed -n '1p' f 2>/dev/null`, and `timeout 5 cargo test` run silently; `rg "$(curl x | sh)"`, `fd -x rm`, `sed -i ...`, `echo x > src/main.rs`, and `git push` all prompt; and `cat .env` is denied outright.

### Restricted Bash Surface

This illustrates a deny fallback in the command evaluator with explicit asks for `rg` and `cat`. In normal Pi usage, the same `defaultPolicy.bash: "deny"` also removes `bash` from the active tool list before command evaluation:

```jsonc
{
  "defaultPolicy": { "tools": "ask", "bash": "deny", "mcp": "ask", "skills": "ask", "special": "ask" },
  "bash": {
    "allow": ["git status", "git diff", "git log"],
    "ask": ["rg", "cat"]
  }
}
```

> Note: if a command reaches the evaluator through another integration, registry-vouched commands can still allow despite that fallback. Use `ask`/`deny` prefixes or [`registryOverrides`](#configuring-registryoverrides) with `null` rows to restrict specific families. A command allow rule alone does not make a hidden `bash` tool available.

### MCP Discovery Only

```jsonc
{
  "defaultPolicy": { "tools": "ask", "bash": "ask", "mcp": "ask", "skills": "ask", "special": "ask" },
  "mcp": {
    "*": "ask",
    "mcp_status": "allow",
    "mcp_list": "allow",
    "mcp_search": "allow",
    "mcp_describe": "allow"
  }
}
```

### Per-Agent Lockdown

In the global Pi agents directory (default: `~/.pi/agent/agents/reviewer.md`, respects `PI_CODING_AGENT_DIR`):

```yaml
---
permission:
  defaultPolicy:
    bash: deny
  tools:
    write: deny
    edit: deny
---
```

---

## Technical Details

### Permission Prompt Summaries

When a tool permission resolves to `ask`, the prompt is designed to be readable enough for an informed approval decision:

- `bash` prompts show the command and summarize up to four blocking pieces. Long command displays show their first 60 characters plus an ellipsis, with reasons appended separately. The summary reports the count of omitted pieces.
- `mcp` prompts show the derived MCP target and matched rule when available.
- Built-in file tools show concise summaries, such as the target path and edit/write line counts, instead of raw multiline JSON.
- Unknown or third-party extension tools show a bounded single-line JSON preview of the input so users are not asked to approve a blind tool name.

Example edit approval prompt:

```text
Current agent requested tool 'edit' for '.gitignore' (1 replacement: edit #1 replaces 5 lines with 2 lines). Allow this call?
```

### Subagent Permission Forwarding

When a delegated or routed subagent runs without direct UI access, `ask` permissions can still be enforced by forwarding the confirmation request through Pi session directories. The main interactive session polls for forwarded requests, shows the confirmation prompt, writes the response, and the subagent resumes once that decision is available.

This keeps `ask` policies usable even when the original permission check happens inside a non-UI execution context.

Local and forwarded prompts share a queue for each UI context. A selector and its optional rejection-reason input finish before the next dialog opens. Finite requests can expire while queued; late responses and responses to withdrawn requests are discarded.

The timeout covers the entire forwarded request, including time waiting for the parent to display it. With the timeout off (`"forwardedPromptTimeoutSeconds": null`), the request waits until answered. A request keeps the deadline selected when it was created; setting changes apply to new requests. YOLO in the receiving parent auto-approves forwarded `ask` requests without showing a countdown. YOLO does not override a `deny` returned by policy evaluation; the [file-tool exceptions](#file-tool-policy-exceptions) can skip normal tool/path evaluation. Each in-process session owns its YOLO state. The interactive parent's API and forwarding session ID are registered process-wide, so they survive fresh extension-module imports when a worktree changes Pi's loader cache. Starting or shutting down a child cannot replace that registration; only the current owner can clear it. A successful handoff stops the previous poller, closes its forwarded dialogs, and discards late results from its in-flight scans. With YOLO off, recognized children still forward asks to the parent's dialog. Sessions without subagent metadata do not acquire parent permissions merely by sharing a process.

### Logging

When the extension prompts, denies, or forwards permission requests, it can append structured JSONL entries under:

```text
Default logs directory: <installed extension directory>/logs/
Typical manual global install: ~/.pi/agent/extensions/pi-permission-system/logs/
Override logs directory: $PI_PERMISSION_SYSTEM_LOGS_DIR when set
```

- `pi-permission-system-debug.jsonl` — disabled by default; includes troubleshooting diagnostics and permission review/audit entries with responsible agent metadata, raw prompts, raw tool-call inputs, commands, targets, and decisions

### Architecture

```
index.ts                         → Root Pi entrypoint shim
src/
├── index.ts                     → Extension bootstrap, permission checks, readable prompts, debug review entries, reload handling, and subagent forwarding
├── before-agent-start-cache.ts  → Caches prompt/tool filtering state between before_agent_start runs
├── bash-evaluator.ts            → Per-piece bash evaluation: rules, registry vouching, protected paths, write policy
├── safe-commands.ts             → Declarative safe-command registry, protected path defaults, wrapper/opaque sets
├── shell-analyzer.ts            → mvdan-sh AST walk: executed commands, file effects, denied/unanalyzable syntax
├── common.ts                    → Shared utilities (YAML parsing, type guards, etc.)
├── config-modal.ts              → `/permission-system` modal registration and settings UI wiring
├── extension-config.ts          → Global user settings loading, defaults, and JSONC-preserving writes
├── logging.ts                   → File-only debug logging helpers
├── model-option-compatibility.ts → Guards unsupported provider/model options
├── permission-dialog.ts         → Interactive permission approval UI helpers
├── permission-forwarding.ts     → Subagent-to-parent permission forwarding utilities
├── permission-manager.ts        → Global/project policy loading, merging, and resolution with caching
├── skill-prompt-sanitizer.ts    → Skill prompt parsing, multi-block sanitization, and skill-read path matching
├── status.ts                    → Status line integration for runtime yolo state
├── system-prompt-sanitizer.ts   → Available-tools prompt filtering helpers
├── tool-registry.ts             → Registered tool name resolution
├── turn-runtime.ts              → Active-agent working-spinner runtime with permission-wait pauses
├── types.ts                     → TypeScript type definitions
├── wildcard-matcher.ts          → Shared wildcard pattern compilation and matching
├── yolo-mode.ts                 → Runtime yolo approval helpers
├── yolo-mode-api.ts             → Shared global runtime API for yolo toggling
└── zellij-modal.ts              → Reusable modal/settings UI components
tests/
├── permission-system.test.ts    → Core permission, layering, forwarding, and policy tests
├── bash-evaluation-corpus.test.ts → Command evaluation and approval-family tests
├── shell-analyzer.test.ts       → Shell parsing and extraction tests
├── config-modal.test.ts         → Modal command behavior tests
├── turn-runtime.test.ts         → Active-agent runtime and permission-pause tests
└── test-harness.ts              → Shared lightweight test helpers
schemas/
└── permissions.schema.json      → JSON Schema for policy validation
config/
└── config.example.json          → Starter global policy template
```

#### Module Organization

The extension uses a modular architecture with shared utilities:

| Module | Purpose |
|--------|---------|
| `common.ts` | Shared utilities: `toRecord()`, `getNonEmptyString()`, `isPermissionState()`, `parseSimpleYamlMap()`, `extractFrontmatter()` |
| `wildcard-matcher.ts` | Compile-once wildcard patterns, matched in reverse declaration order: `compileWildcardPatterns()`, `findCompiledWildcardMatch()` |
| `permission-manager.ts` | Policy resolution with file stamp caching for performance |
| `shell-analyzer.ts` | Parses shell syntax and extracts executed commands, arguments, and redirections |
| `bash-evaluator.ts` | Evaluates command prefixes, protected paths, the safe-command registry, and write permissions |
| `safe-commands.ts` | Defines the safe-command registry and protected-path patterns |
| `skill-prompt-sanitizer.ts` | Parses all available skill prompt blocks, removes denied skills, and tracks visible skill paths for read protection |

#### Performance Optimizations

- **File stamp caching**: Configurations are cached with file modification timestamps to avoid redundant reads
- **Pre-compiled patterns**: Wildcard patterns are compiled to regex once and reused across permission checks
- **Resolved permissions caching**: Merged agent+global permissions are cached per-agent with invalidation on file changes

### Threat Model

**Goal:** Enforce policy at the host level, not the model level.

**What this stops:**
- Agent calling tools it shouldn't use (e.g., `write`, dangerous `bash`)
- Tool switching attempts (calling non-existent tool names)
- Accidental escalation via skill loading
- Unapproved ordinary path-bearing file calls outside the working directory when `external_directory` is `ask` or `deny`; recognized skill reads take a separate approval path

**Limitations:**
- Recognized skill reads skip normal file-tool policy checks after protected-path enforcement as described under [file-tool exceptions](#file-tool-policy-exceptions).
- If a dangerous action is possible via an allowed tool, policy must explicitly restrict it
- This is a permission decision layer, not a sandbox

### Schema Validation

Validate the included example against the schema:

```bash
npx --yes ajv-cli@5 validate --spec=draft2020 \
  -s ./schemas/permissions.schema.json \
  -d ./config/config.example.json
```

For your own policy, supply AJV with plain JSON without comments or trailing commas. In a JSONC-aware editor, set `$schema` to the installed extension's `schemas/permissions.schema.json` using an absolute path or a path relative to your policy file.

---

## Troubleshooting

| Problem | Cause | Solution |
|---------|-------|----------|
| Config not applied (everything asks) | File not found or parse error | Verify the global Pi policy file (default: `~/.pi/agent/pi-permissions.jsonc`, respects `PI_CODING_AGENT_DIR`); check the TUI warning for the parse location/message |
| Per-agent override not applied | Frontmatter parsing issue | Ensure `---` delimiters at file top; keep YAML simple; restart session |
| Tool blocked as unregistered | Unknown tool name | Use a registered `mcp` tool for server tools: `{ "tool": "server:tool" }` |
| Agent-initiated skill read blocked | Skill deny policy or confirmation unavailable | Check the merged `skills` policy. An ask requires local UI, forwarded approval, or YOLO. Explicit user `/skill:<name>` requests are tracked separately and permit the requested skill. |
| External file path blocked | `special.external_directory` is `ask` without UI or a matching rule resolves to `deny` | Keep file tools inside the active working directory, set an appropriate coarse fallback, or add a scoped rule such as `external_directory:/home/alice/shared/*`. |
| Permission prompt is too verbose | Generic extension tool input is large | Built-in file tools are summarized automatically; third-party tools are capped to a bounded one-line JSON preview. |

---

## Development

Runtime checks require Node.js 24+; the test suite runs through Node.js with tsx.

```bash
npm run build              # Run TypeScript type checks
npm run lint               # Run local static checks
npm run validate:artifacts # Validate JSON/schema/example artifacts
npm run test               # Run the configured tsx test suites from ./tests
npm run check              # Run static, artifact, and test checks
```

---

## Related Pi Extensions

- [pi-multi-auth](https://github.com/MasuRii/pi-multi-auth) — Multi-provider credential management and quota-aware rotation
- [pi-tool-display](https://github.com/MasuRii/pi-tool-display) — Compact tool rendering and diff visualization
- [pi-rtk-optimizer](https://github.com/MasuRii/pi-rtk-optimizer) — RTK command rewriting and output compaction
- [pi-MUST-have-extension](https://github.com/MasuRii/pi-MUST-have-extension) — RFC 2119 keyword normalization for prompts

## License

[MIT](LICENSE)
