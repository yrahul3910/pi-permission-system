# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.9.1+upstream.0.8.0] - 2026-12-01

### Fixed

- Desktop notifications no longer fire while the tab is focused but no focus event has arrived yet. Terminals report focus only on change, so the extension now assumes the tab is focused until it sees a focus-out. Without focus reporting (tmux without `focus-events on`), no notifications are sent.
- Focus tracking now works with pi's alt-screen TUI, which consumes focus events before extension `onTerminalInput` handlers see them. The tracker also watches stdin passively, so a focus-out is seen and a permission prompt notifies while you are away.

## [0.9.0+upstream.0.8.0] - 2026-10-01

This fork release is based on upstream 0.8.0. The version before `+` tracks fork releases; `upstream.0.8.0` identifies the upstream base and does not affect SemVer precedence.

### Breaking changes

- Move settings from the extension-local `config.json` into `~/.pi/agent/pi-permissions.jsonc` before upgrading. The extension no longer reads the old file and does not migrate it; missing settings use defaults.
- Protected file paths now deny rather than prompt. YOLO bypasses the shared protected-path guard only when `yoloBypassProtectedPaths` is also enabled; explicit policy denies still apply.

### Added
- `autoReviewer` accepts a `provider/model-id` reference, such as `anthropic/claude-sonnet-5-5`, to run auto review on any model in Pi's registry with Pi's credentials for that provider. Unknown models and missing credentials ask the user.
- Added session-local `/permissions ask|auto|yolo` and an Auto mode in the settings modal. Auto reviews policy asks with Luna (default) or Jev and opens the normal approval dialog on reviewer denial or failure. Luna uses the main model's Codex provider credentials when applicable, otherwise `OPENAI_API_KEY`; Jev uses `TYPESAFE_API_KEY`.
- Forward subagent auto reviews to the parent's mode, reviewer, and credentials while retaining child worktree context. Reviews are bounded, cancellable, and never persist automatic approvals.
- Added `yoloBypassProtectedPaths` (default `false`) to the global permission file and the settings modal. With this option and YOLO enabled, built-in and configured protected paths can be accessed through file tools, `bash`, and `bg_start`; explicit policy denies still apply.
- Added `/yolo` to toggle the current session's YOLO state and update its status indicator without saving the toggle. Headless sessions do not attempt a UI notification. ([3e97806](https://github.com/yrahul3910/pi-permission-system/commit/3e97806), September 11)
- Enforced bash and tool permissions for `bg_start`, including the effective tool default, protected paths, shell syntax, and output redirections. A safe bash command does not bypass a background-tool `ask` or `deny`. ([b22a590](https://github.com/yrahul3910/pi-permission-system/commit/b22a590), September 4–5)

### Changed
- Expanded Pi peer dependency compatibility to include `^0.99.0`, retaining the existing ranges. Verified direct and concurrent codemode permission checks through Pi 0.99.2 RPC.
- Documented codemode configuration and Git installation for this fork, which is not published to npm.
- Apply the shared protected-path list to `read`, `write`, `edit`, `find`, `grep`, and `ls`, including implicit search/list directories and recognized skill reads. Protected paths now deny instead of taking the special `.env` approval path. Ordinary file policy rules are evaluated when protected-path bypass is enabled, closing the `.env` path that previously skipped those rules after approval.
- Revised denial messages to remove the "Hard stop" label and instructions to report every block to the user; policy enforcement is unchanged. ([cecd6e4](https://github.com/yrahul3910/pi-permission-system/commit/cecd6e4552b4b38f161ef59fb5c23bd2553b81e4), August 6)
- Expanded the README with a worked `registryOverrides` example, all four policy layers, and a table of contents. ([3818a94](https://github.com/yrahul3910/pi-permission-system/commit/3818a94), August 19)
- Remove the extension-local `config.json` without migration or fallback. Extension settings and global permission rules now share `~/.pi/agent/pi-permissions.jsonc`; missing settings use defaults. Settings saves preserve JSONC comments, permission rules, and symlinks.
- Add **Subagent prompt timeout** to `/permission-system`, defaulting to 600 seconds (10 minutes). Set `"forwardedPromptTimeoutSeconds": null` or select **off** for no limit. The configured timeout replaces the hardcoded forwarding deadline and covers the entire request. Prompts show the remaining time.
- Keep YOLO state and its runtime API owned by each session. Starting or shutting down an in-process child cannot reset the parent or remove its runtime API; the parent auto-approves forwarded asks while YOLO is enabled.

### Fixed
- Preserve the interactive permission owner across fresh extension-module imports, including worktree children and subsequent plain children. Child startup and shutdown cannot replace or remove the parent API or forwarding target. Asks still use parent dialogs with YOLO off; deny policies remain enforced.
- Check `grep.glob` and `find.pattern` filename selectors against protected paths (including the shell guard’s wildcard check for selectors such as `.env*`), preserve relative custom patterns such as `secrets/*`, and use the session working directory consistently for pathless file tools.
- Serialize local and forwarded permission dialogs per UI context so concurrent requests cannot replace an active selector or rejection-reason input. Queued requests retain their deadlines; expired or withdrawn requests leave no orphan response, and manual rejections remain distinct from timeouts. ([9121ab8](https://github.com/yrahul3910/pi-permission-system/commit/9121ab8), September 12)
- Resolve background working directories and session directories through symlinks before external-directory and relative-write checks. Missing or unresolvable directories block execution. Scope background session approvals to the literal command and resolved working directory, so wildcards in an approved command or the same command in another directory cannot reuse that approval. ([6c9c007](https://github.com/yrahul3910/pi-permission-system/commit/6c9c007), [ad868a9](https://github.com/yrahul3910/pi-permission-system/commit/ad868a9), [9e2a4bf](https://github.com/yrahul3910/pi-permission-system/commit/9e2a4bf), September 5)
- Advertise the interactive forwarding parent only after its forwarding location is set up successfully, avoiding requests sent to a parent whose watcher never started. ([59beaa4](https://github.com/yrahul3910/pi-permission-system/commit/59beaa4), September 2)
- `ask` permissions are now enforceable inside **in-process subagents** (e.g. [tintinweb/pi-subagents](https://github.com/tintinweb/pi-subagents)). Those extensions spawn child sessions in the same process — with no router env hints and `hasUI=false` — so the subagent detector never recognized them and every `ask`-policy tool call was silently auto-denied. The detector now also treats a non-interactive session whose system prompt carries an `<active_agent>` tag (which pi-subagents injects for exactly this purpose) as a subagent, and forwarded `ask` prompts fall back to the interactive session discovered in-process when no `PI_AGENT_ROUTER_PARENT_SESSION_ID` env hint is present. The env hint stays authoritative for router-launched (separate-process) subagents.
- Tall permission dialogs no longer make the screen jitter vertically. The prompt-compaction caps are now derived from the live terminal size (`process.stdout.rows`/`columns`) instead of a static 32-line/2200-character limit, and the compactor budgets word-wrapped rows rather than logical lines, so the dialog (prompt + options + borders + footer) fits inside the viewport instead of forcing the TUI to scroll on every repaint. Terminals too small to fit even a minimal prompt keep a floor of 4 lines / 200 characters, and non-TTY contexts keep the previous static caps.

## [0.8.0-patch.2] - 2026-07-22

### Changed
- **Redesigned the bash permission system** around per-piece evaluation. Every bash invocation is parsed with the canonical bash grammar (`mvdan-sh`) and decomposed into the commands it actually executes — across pipes and `&&`/`||`/`;` chains, inside `$(...)`/backtick/process substitutions, loop/conditional bodies, `bash -c "..."` strings, and unwrapped wrappers (`env`, `timeout`, `xargs`, ...) — plus the files it reads and writes via redirections. Each piece resolves individually (protected paths > deny rules > opaque-executable checks > ask rules > registry approval > guarded allow prefixes > tools.bash/defaultPolicy.bash fallback), the overall answer is the most restrictive, and a command whose pieces all allow never prompts: `rg foo | wc -l` and `ls >/dev/null 2>&1` run silently under an empty policy, and heredoc bodies are treated as data, while `rg "$(curl x | sh)"` can no longer ride in on a broad rg rule.
- Replaced glob-map bash rules with **word-prefix rule lists** (`bash.allow`/`ask`/`deny`, e.g. `"git diff"`, `"cargo test"`) matched against normalized argv, killing quote-evasion (`cat .e''nv` matches like `cat .env`). Legacy glob-map configs and the `bashSafety` section are detected at load and reported once with suggested replacements.

### Added
- Added a built-in **safe-command registry** (`src/safe-commands.ts`): a declarative, documented, overridable table that vouches for the read-only forms of common utilities (`rg`, `grep`, `cat`, `git log`, ...), so most agent traffic needs zero configuration. Unsafe arguments (`fd -x`, `sed -i`, `rg --pre`, `sort -o`, `find -delete`, git `-c`/`--ext-diff`, ...) void the vouch. Matching allow-prefix rules must name the unsafe argument; without a matching prefix, the effective bash default applies, including `allow`. Unsafe-pattern and restricted-row expansion findings cannot be covered by allow-prefix rules. Configurable via `bash.registryOverrides`.
- Added **protected paths**: `.env` variants, `.ssh`/`.aws`/`.gnupg`, ssh keys, `*.pem`-style key files, shell history, and credential files are denied to every bash command by default — including through input redirections and `git show HEAD:.env` — outranking every allow rule. Extensible via top-level `protectedPaths`.
- Added a **write-redirection policy**: `>`-style targets resolve through `write:<path>` tool rules, then a default temp-dir allowance (`/tmp`, `$TMPDIR`, ...), then the `write` tool state; `/dev/null` and fd duplications are free. Subshells and brace groups are denied by default and unanalyzable input fails closed to ask, both configurable via `bash.syntax`.
- Reworked local bash approval prompts to summarize up to four blocking pieces (long command displays show their first 60 characters plus an ellipsis, with reasons appended separately) plus an omitted count, and generalized eligible session approvals to `Allow for this session: <families>` (e.g. `mytool`, `git push`) — per-piece prefix approvals that also silence matching pieces of later compound commands, safe by construction because every piece is still evaluated individually.
- Removed `src/bash-safety.ts`, `src/shell-split.ts`, `src/bash-filter.ts`, and the `bashSafety` config section (superseded before release by the redesign above).
- Added an active agent-run runtime to Pi's `Working...` spinner. The runtime persists through tool-call turns until the final response, updates once per second, and excludes time spent awaiting local or forwarded permission decisions.
- Added a gray `Thought for <time>` annotation before the final assistant response on Pi versions with entry-renderer support.
- Added a Claude Code pull-request review workflow. ([6d13fe8](https://github.com/yrahul3910/pi-permission-system/commit/6d13fe8), July 22)

### Changed
- Runtime YOLO toggles no longer synchronize between separate Pi processes. Toggling via the `/permission-system` settings modal or the `__piPermissionSystem` runtime API updates in-memory state: it is never written to the shared `config.json`, and config reloads on `session_start`/`resources_discover`/`before_agent_start` preserve the session's in-memory toggle instead of re-reading it from disk, so enabling YOLO in one Pi process no longer propagates to other running Pi processes. In-process extension instances still shared runtime state in this patch. The `yoloMode` key in `config.json` now only sets the startup default for new sessions, and all other settings (`debug`, `desktopNotifications`, `forwardedPromptTimeoutSeconds`) keep syncing through the config file as before.

### Removed
- Removed the `persist` option from the runtime yolo API (`setYoloMode`/`toggleYoloMode`): yolo mode is session-scoped and never persisted, so the option no longer exists. Results still report `persisted`, which is now always `false`.

### Fixed
- The `/permission-system` settings modal now applies the in-memory config even when persisting the synced fields fails (for example, when `config.json` is corrupt and the save is refused), so a session-local yolo toggle is no longer silently dropped by an unrelated disk-write error. The error notification is still shown, and the synced-field change then applies to the current session only.
- Check literal fragments in shell arguments and redirection targets containing expansions against protected paths, so a variable prefix such as `"$HOME/.env"` does not conceal the protected suffix. ([3d09de3](https://github.com/yrahul3910/pi-permission-system/commit/3d09de3), July 22)
- Treat empty `registryOverrides` lists as absent: empty `unsafeArgs` no longer marks a row as restricted, and empty `safeSubcommands` no longer prevents all registry approvals. ([d8c7c05](https://github.com/yrahul3910/pi-permission-system/commit/d8c7c05), July 22)

## [0.8.0-patch.1] - 2026-07-10

### Added
- Added desktop notifications for waiting permission prompts: when a tool call needs approval and this terminal tab is not focused, the extension sends a native OS notification. On macOS it prefers [`terminal-notifier`](https://github.com/julienXX/terminal-notifier) when installed (clean click-to-terminal, no Script Editor permission needed) and falls back to `osascript`; Linux/BSD uses `notify-send`, and Windows uses a PowerShell toast. Controlled by the new `desktopNotifications` config key (default `true`) and the `/permission-system` settings modal.
- Added terminal focus tracking (DEC private mode `1004`) via `onTerminalInput` so notifications are suppressed while the tab is focused. Focus events are stripped from terminal input so they never leak into the editor. tmux users must set `focus-events on` for accurate off-tab detection (see README); notifications still fire without it.
- Added a `tests/desktop-notification.test.ts` suite covering focus-event parsing, input stripping, and teardown.
- Added a GitHub Actions CI workflow that runs `npm run check` (typecheck, artifact validation, and the tsx test suite) on pushes to `main` and on pull requests.

### Changed
- Raised the minimum supported Node.js version to 24 and dropped Node.js 20/22.
- Completed the Bun-to-tsx test migration in `package.json`: the `test` script now runs through `tsx` and `engines.bun` was removed (the 0.7.0 notes documented the migration, but `package.json` still invoked Bun).
- The config-modal test no longer relies on `node:test` `mock.module()`; it imports the import-safe module directly so it runs under tsx without experimental flags.

### Fixed
- Fixed `npm run validate:artifacts` (and therefore `npm run check`): it no longer requires a root `config.json` (the fork ships only `config/config.example.json`), and the Bun assertions now match the actual tsx-based workflow.

## [0.8.0] - 2026-07-03

### Changed
- Extracted shared utilities and consolidated permission matching. ([d1875bd](https://github.com/MasuRii/pi-permission-system/commit/d1875bdd1a26989bdd8cd1193cad9a50622897f6))
- Preserved non-extension config fields and handled symlinks during config writes. ([acd5c79](https://github.com/MasuRii/pi-permission-system/commit/acd5c79850bfbe00c4511f333b6ea14c6f904178))
- Narrowed types and consolidated modal rendering. ([d2ea4f8](https://github.com/MasuRii/pi-permission-system/commit/d2ea4f8160975bc2b7e1bdc03464841acbc28ad3))
- Extracted a shared test harness and added regression tests. ([cd9a253](https://github.com/MasuRii/pi-permission-system/commit/cd9a253beddd6670b70c0ea3e74f234db2c137c4))
- Updated README with badges, a Ko-fi link, and Bun test instructions. ([7e57c47](https://github.com/MasuRii/pi-permission-system/commit/7e57c47144985da433b6cd1642978026b9cff051))
- Widened Pi peer dependency compatibility to include `^0.80.0` and added vulnerability overrides (`protobufjs`, `ws`). ([0ed23af](https://github.com/MasuRii/pi-permission-system/commit/0ed23af51e5ca0897c83175b420d07fee8823921))

### Removed
- Removed `PermanentApprovalStore` and the `pi-permission-system-approvals.json` persistence file. `Allow Always` now records session-only (in-memory) approvals via `SessionApprovalStore`, matching the documented behavior. Cross-session persistent approvals are no longer written to disk. ([a33ac2c](https://github.com/MasuRii/pi-permission-system/commit/a33ac2c5159eacb81b87b673706902cd95a27029))

## [0.7.1] - 2026-06-16

### Added
- Added resource-qualified path rules for path-bearing built-in tools (`read`, `write`, `edit`, `find`, `grep`, `ls`) using action-scoped `tools` keys such as `read:/home/alice/project/generated/*`.
- Added resource-qualified `external_directory` rules using `external_directory:<normalized-path>/*` for specific outside-worktree directories.

### Changed
- Clarified that `Allow Once` approves only the current request, `Allow Always` records an explicit matching approval for the current session only, and plain `Reject` does not become a future default.
- Clarified that YOLO/auto-response approvals do not create saved approval rules.

## [0.7.0] - 2026-06-01

### Added
- Added `SessionApprovalStore` for in-memory per-session permission approval tracking with `approveAlways`, `approveOnce`, `hasSessionApproval`, and `evaluate` methods.
- Added `evaluate-permission.ts` module with `evaluatePermission()` function that evaluates tool+command pairs against multiple rulesets with last-match-wins semantics.
- Added forwarded permission prompt auto-denial timeout (30 seconds) so unanswered forwarded subagent prompts automatically deny instead of blocking indefinitely.
- Added `Allow Once`/`Allow Always`/`Reject`/`Reject with Reason` permission decision options replacing the previous `Yes`/`No`/`No, provide reason` labels.
- Added `PI_DELEGATED_AUTH_RUNTIME_DIR` and `PI_PERMISSION_SYSTEM_POLICY_AGENT_DIR` environment variable support for resolving forwarded permission request directories when launched by delegated auth or policy agent routers.
- Added notification warning when a forwarded subagent permission prompt is displayed.
- Added automatic expiration of forwarded permission requests that exceed the 10-minute forwarding timeout before display.
- Added pruning of hidden structured skill references (table rows and list items) from system prompts when the referenced skill name is not fully allowed.

### Changed
- Consolidated three separate logging options (`debugLog`, `permissionReviewLog`, `logPlaintextBashCommands`) into a single `debug` config toggle that writes both diagnostics and permission review entries to one `pi-permission-system-debug.jsonl` file.
- Updated wildcard matcher to normalize backslashes to forward slashes on Windows, add case-insensitive matching on Windows, and support `?` single-character wildcards and trailing ` .*` optional-space patterns.
- Skill prompt sanitizer now hides all non-allow skills (including `ask`) from the advertised available-skills section instead of only hiding `deny` skills.
- Migrated test suite from Bun to Node.js with tsx and Node experimental test module mocks.
- Widened Pi peer dependency compatibility to include `^0.77.0 || ^0.78.0`.
- Replaced `PermissionDecisionState` values `approved`/`denied`/`denied_with_reason` with `once`/`always`/`reject` in the permission decision API.

### Fixed
- Fixed forwarded permission response directory resolution when subagents are launched by delegated auth or router components with isolated `PI_CODING_AGENT_DIR`.
- Fixed wildcard matcher to correctly handle Windows backslash path separators in pattern matching.

## [0.6.0] - 2026-05-26

### Added
- Added `hasAllowedSkills()` method to `PermissionManager` that checks whether the resolved permission config has any explicitly allowed skills, returning true when the default skills policy is not "deny" or at least one individual skill entry has state "allow".
- Added skill-scoped `read` tool exception so the `read` tool remains exposed to agents with explicitly allowed skills even when the `read` tool-level permission is "deny", enabling skill file access without granting unrestricted read access.

### Changed
- Widened Pi peer dependency ranges to `^0.74.0 || ^0.75.0` and bumped dev dependencies to `^0.75.5`.

## [0.5.0] - 2026-05-22

### Added
- Added `logPlaintextBashCommands` as an opt-in extension setting and settings-modal control; review logs redact raw bash command strings by default while retaining safe metadata.
- Added structured edit summaries for `replace`, `append`, `prepend`, `replace_text`, and `delete` payloads in permission prompts.
- Added skill-read enforcement for direct `read` calls under global and project Pi skill directories by inferring the skill name from the requested path when prompt entries are absent.

### Changed
- Hardened subagent permission forwarding with watched request directories, async request/response reads, and nonce-bound responses.
- Updated package metadata and lockfile version to `0.5.0` and migrated Pi peer dependency metadata to the `@earendil-works` scope.

## [0.4.9] - 2026-05-05

### Changed
- Permission-system config parsing now accepts JSONC comments and trailing commas across both policy files and the extension config, and invalid config warnings are emitted once per session as a compact single-line message with explicit fallback behavior.

### Fixed
- Stopped repeating identical invalid-config warnings in the TUI when the same broken permission policy is re-evaluated during the same session or reload cycle (thanks to @jviel-beta for issue #20).

## [0.4.8] - 2026-05-04

### Added
- Added runtime yolo-mode control through the `/permission-system` settings modal and `globalThis.__piPermissionSystem` for other extensions.
- Added wildcard support for `permission.tools` so direct tools from any extension can be controlled without adapter-specific hardcoding.
- Added `PI_PERMISSION_SYSTEM_POLICY_AGENT_DIR` so global policy and global agent override lookup can be pointed at a different agent root when needed.

### Changed
- Simplified `/permission-system` to only open the settings modal, removing the previous `show`, `path`, `reset`, `help`, and `yolo ...` subcommands.
- Expanded the README with an OpenCode-to-Pi migration guide covering agent file placement, frontmatter structure, permission mapping, Pi-specific `tools` vs `mcp` behavior, and policy-root overrides.

### Fixed
- Removed artifact validation that forced local runtime `config.json` values to match release defaults.
- Restored requested bash command text in permission review log entries while keeping prompts and generic tool payload previews redacted.
- Clarified last-declared-match wildcard precedence in the README and fixed wildcard-order examples/recipes so documented `tools` and `mcp` examples now match runtime behavior (thanks to @Nateowami for issue #17 and @gotgenes for the rule-order diagnosis).
- Replaced the removed `session_switch` lifecycle subscription with a single supported `session_start` refresh path so session changes rebuild runtime permission state without duplicate handlers (thanks to @gotgenes for PR #11).
- Removed stale README wording around exact-name tool matching and refreshed the documented architecture/module list to match the current extension layout.

## [0.4.7] - 2026-05-04

### Added
- Documented `PI_PERMISSION_SYSTEM_CONFIG_PATH` and `PI_PERMISSION_SYSTEM_LOGS_DIR` overrides for custom config and log locations.
- Added artifact validation to release checks for config defaults, schema support, README references, and package script safety.

### Changed
- Enforced trusted global/system `deny` floors so project-local policy layers can tighten permissions without relaxing higher-trust denies.
- Switched permission review audit entries to metadata hashes and lengths for prompts, commands, denial reasons, and tool input previews instead of raw sensitive content.

### Fixed
- Stopped publishing `config.json` in the package so fresh installs use the runtime default with yolo mode off by default (thanks to @Nateowami for PR #18).

## [0.4.6] - 2026-04-28

### Added
- Added bounded, sanitized tool input previews to permission review logs for non-bash/non-MCP tool calls, inspired by PR #10 from @DevkumarPatel.

### Changed
- Reused the extension's safe JSON serialization path for generic tool approval previews so circular values and BigInts are summarized without raw full-input logging.
- Updated `@mariozechner/pi-ai`, `@mariozechner/pi-coding-agent`, and `@mariozechner/pi-tui` peer dependencies to `^0.70.5`.

## [0.4.5] - 2026-04-27

### Fixed
- Added a model option compatibility guard for OpenAI Responses/Codex streams so unsupported `temperature` values are removed from stream options and outgoing payloads before provider calls.

## [0.4.4] - 2026-04-25

### Added
- Added runtime enforcement for the `external_directory` special permission on path-bearing tools (`read`, `write`, `edit`, `find`, `grep`, `ls`) before normal tool permission checks (thanks to @gotgenes for PR #9)
- Added readable `ask` prompt summaries for built-in file tools and bounded input previews for generic extension tools so users can make informed approval decisions (thanks to @beantownbytes for PR #8)
- Added `skill-prompt-sanitizer.ts` to parse and sanitize every `<available_skills>` block, including prompts with multiple skill sections

### Changed
- Updated `@mariozechner/pi-coding-agent` and `@mariozechner/pi-tui` peer dependencies to `^0.70.2`
- Refactored skill prompt filtering out of `src/index.ts` into a dedicated module for clearer ownership and reuse
- Permission prompts for `edit`, `write`, `read`, `find`, `grep`, and `ls` now show concise path/action summaries instead of raw multiline JSON

### Fixed
- Denied skills are now removed from all available-skill prompt blocks instead of only the first block
- Denied skill entries are no longer retained for later skill-read path matching after prompt sanitization
- External path access now honors `special.external_directory: deny` and blocks `ask` decisions when no UI or forwarding channel is available

### Tests
- Added runtime `tool_call` coverage for external directory deny, ask-without-UI, ask approval, internal path allow, and optional path omission
- Added prompt regression coverage for generic tool input previews and readable built-in file-tool approval summaries
- Added multi-block skill prompt sanitizer regression coverage

## [0.4.2] - 2026-04-20

### Added
- Added project-level permission layering from the active session workspace via `<cwd>/.pi/agent/pi-permissions.jsonc`
- Added project-level per-agent overrides via `<cwd>/.pi/agent/agents/<agent>.md` (thanks to @Talia-12 for PR #7)
- Added reload-aware permission manager refresh paths so policy caches are rebuilt when Pi reload events occur
- Added a dedicated `tests/` directory with modular test entrypoints and a shared test harness
- Added before-agent-start caching module to dedupe unchanged active-tool exposure and prompt state across `before_agent_start` lifecycle invocations
- Added `PermissionPromptDecision` type with `state` and `denialReason` fields for richer permission prompt resolution
- Added `getPolicyCacheStamp()` method to `PermissionManager` for cache invalidation tracking

### Changed
- Global path resolution now follows Pi's `getAgentDir()` helper, so global config, agents, sessions, and logs respect `PI_CODING_AGENT_DIR` (thanks to @jvortmann for PR #6)
- Updated `@mariozechner/pi-coding-agent` and `@mariozechner/pi-tui` peer dependencies to `^0.67.68`
- Updated TypeScript project configuration and npm scripts to run tests from `tests/` instead of `src/`
- Updated README documentation for project-level policy files, yolo mode config, test layout, and `PI_CODING_AGENT_DIR`
- Permission prompts and forwarding now return `PermissionPromptDecision` instead of boolean for richer resolution tracking
- Permission denial messages now include user-provided denial reasons when available

### Removed
- Removed the legacy packaged `asset/` directory because the README now uses externally hosted images instead of repository-bundled screenshots

### Fixed
- `/skill:<name>` permission handling now falls back to the current merged skill policy when no active agent context is available in the main session (thanks to @NSBeidou and @hidromagnetismo for reporting the issue)
- Skill denial messaging now reflects whether the block came from an agent-specific rule or the merged policy without agent context

### Tests
- Added coverage for project-level precedence across global, project, system-agent, and project-agent layers
- Added coverage for resolving config from `PI_CODING_AGENT_DIR`
- Added coverage for before-agent-start cache key generation and state deduplication
- Added coverage for cache invalidation on permission policy changes

## [0.4.1] - 2026-04-01

### Changed
- Updated npm keywords for improved discoverability (`pi-coding-agent`, `coding-agent`, `access-control`, `authorization`, `security`)
- Updated README permission prompt example image
- Added Related Pi Extensions cross-linking section to README

## [0.4.0] - 2026-04-01

### Added
- System prompt sanitizer now removes inactive tool guidelines from the `Guidelines:` section
- Guideline filtering based on allowed tools (e.g., removes task/mcp/bash/write guidance when tools are denied)
- New `TOOL_GUIDELINE_RULES` configuration for extensible guideline filtering
- Helper functions: `findSection()`, `removeLineSection()`, `sanitizeGuidelinesSection()`

### Changed
- Updated `@mariozechner/pi-coding-agent` and `@mariozechner/pi-tui` peer dependencies to ^0.64.0
- Updated `@sinclair/typebox` peer dependency to ^0.34.49
- Refactored system prompt sanitizer to handle both `Available tools:` and `Guidelines:` sections

### Tests
- Added tests for system prompt sanitizer removing Available tools section
- Added tests for guideline filtering based on allowed tools
- Added tests for inactive built-in write/edit/task/mcp guidance removal

## [0.3.1] - 2026-03-24

### Added
- Permission system status module (`status.ts`) to expose yolo mode status to the UI
- `syncPermissionSystemStatus()` function to sync status with the TUI status bar
- `PERMISSION_SYSTEM_STATUS_KEY` and `PERMISSION_SYSTEM_YOLO_STATUS_VALUE` constants for status identification

### Changed
- Integrated status sync on config load, config save, and extension unload
- Status is only exposed when yolo mode is enabled

### Tests
- Added test for permission-system status being undefined when yolo mode is disabled and "yolo" when enabled

## [0.3.0] - 2026-03-23

### Added
- Yolo mode for auto-approval when enabled — bypasses permission prompts for streamlined workflows
- Permission forwarding system for subagent-to-primary IPC communication
- Configuration modal UI with Zellij integration (`config-modal.ts`, `zellij-modal.ts`)
- `permission-forwarding.ts` module for subagent permission request routing
- `yolo-mode.ts` module for automatic permission approval when yolo mode is active

### Changed
- Updated `@mariozechner/pi-coding-agent` and `@mariozechner/pi-tui` peer dependencies to ^0.62.0
- Refactored `index.ts` to export new permission resolution utilities
- Expanded `extension-config.ts` with config normalization for new features
- Added `types-shims.d.ts` for Zellij modal type definitions

### Tests
- Added comprehensive tests for config modal functionality
- Added tests for permission forwarding behavior

## [0.2.2] - 2026-03-13

### Changed
- Removed delegation task restriction logic — the `task` tool is no longer restricted to orchestrator agent only
- Simplified tool permission lookup to use explicit `tools` entries for arbitrary registered tools instead of MCP fallback
- Renamed `TOOL_PERMISSION_NAMES` to `BUILT_IN_TOOL_PERMISSION_NAMES` to clarify it covers only canonical Pi tools
- Updated schema descriptions for `tools` and `mcp` fields to guide configuration usage

### Removed
- Removed delegation-specific permission checks (`isDelegationAllowedAgent`, `getDelegationBlockReason`) from permission evaluation

### Tests
- Added comprehensive test coverage for tool permission lookup behavior

## [0.2.1] - 2026-03-13

### Added
- Extension configuration system (`config.json`) with `debugLog` and `permissionReviewLog` options
- JSONL debug logging to `logs/pi-permission-system-debug.jsonl` when `debugLog` is enabled
- JSONL permission review logging to `logs/pi-permission-system-permission-review.jsonl` for auditing
- Permission request event emission on `pi-permission-system:permission-request` channel for external consumers
- New `extension-config.ts` module for config file management and path resolution
- New `logging.ts` module with `createPermissionSystemLogger` for structured log output

### Changed
- Replaced `console.warn`/`console.error` calls with structured logging to file
- Permission forwarding now logs request creation, response received, timeout, and user prompts
- Updated README documentation to cover extension config, logging, and event emission

## [0.2.0] - 2026-03-12

### Added
- `getToolPermission()` method to retrieve tool-level permission state without evaluating command-level rules, useful for tool injection decisions

## [0.1.8] - 2026-03-10

### Changed
- Refactored pattern compilation to support multiple sources for proper global+agent pattern merging
- Simplified `wildcard-matcher.ts` by removing unused `wildcardCount` and `literalLength` properties
- `BashFilter` now accepts pre-compiled patterns via `BashPermissionSource` type
- Replaced `compilePermissionPatterns` with `compilePermissionPatternsFromSources` for cleaner API

### Fixed
- Permission pattern priority now correctly implements last-match-wins hierarchy (opencode-style)
- MCP tool-level deny no longer blocks specific MCP allow patterns

### Tests
- Updated tests to reflect last-match-wins behavior
- Added test for specific MCP rules winning over `tools.mcp: deny`
- Rearranged test pattern declarations for clarity

## [0.1.7] - 2026-03-10

### Added
- `src/common.ts` — Shared utility module with `toRecord()`, `getNonEmptyString()`, `isPermissionState()`, `parseSimpleYamlMap()`, `extractFrontmatter()`
- `src/wildcard-matcher.ts` — Wildcard pattern compilation and matching with specificity sorting
- File stamp caching in `PermissionManager` for improved performance
- `tools.mcp` fallback permission for MCP operations
- MCP tool permission targets now inferred from configured server names in `mcp.json`

### Changed
- Refactored `bash-filter.ts` to use shared `wildcard-matcher.ts` module
- Refactored `index.ts` to use shared `common.ts` utilities
- Refactored `permission-manager.ts` to use shared modules and caching
- Pre-compiled wildcard patterns are now reused across permission checks
- Updated README architecture documentation to reflect new module organization

### Tests
- Added tests for MCP proxy tool inferring server-prefixed aliases from configured server names
- Added tests for `tools.mcp` fallback behavior
- Added tests for `task` using tool permissions instead of MCP fallback

## [0.1.6] - 2026-03-09

### Added
- Sanitized the `Available tools:` system prompt section so denied tools are removed before the agent starts.

### Changed
- Updated README documentation to describe system-prompt tool sanitization and refreshed the displayed package version.

### Fixed
- Prevented hidden tools from remaining advertised in the startup system prompt after runtime tool filtering.

## [0.1.5] - 2026-03-09

### Changed
- Added `repository`, `homepage`, and `bugs` package metadata so npm links back to the public GitHub repository and issue tracker.

## [0.1.4] - 2026-03-07

### Added
- Added permission request forwarding so non-UI subagent sessions can surface `ask` confirmations back to the main interactive session.
- Added filesystem-based request/response handling for both primary and legacy permission-forwarding directories.

### Changed
- Updated README documentation to describe subagent permission forwarding behavior and current architecture responsibilities.
- Added `package-lock.json` to the repository for reproducible local installs.

### Fixed
- Preserved interactive `ask` permission flows for delegated subagents that would otherwise fail without direct UI access.
- Improved cleanup and compatibility handling around legacy permission-forwarding directories.

## [0.1.3] - 2026-03-04

### Fixed
- Use absolute GitHub raw URL for README image to fix npm display

## [0.1.2] - 2026-03-04

### Changed
- Rewrote README.md with professional documentation standards
- Added comprehensive feature documentation, configuration reference, and usage examples

## [0.1.1] - 2026-03-02

### Changed
- Added `asset/` to the npm package `files` whitelist so README image assets are included in tarballs.

## [0.1.0] - 2026-03-02

### Changed
- Reorganized repository structure to match standard extension layout:
  - moved implementation and tests into `src/`
  - added root `index.ts` shim for Pi auto-discovery
  - standardized TypeScript project settings with Bundler module resolution
- Added package distribution metadata and scripts, including `pi.extensions` and publish file whitelist.
- Added repository scaffolding files (`README.md`, `CHANGELOG.md`, `LICENSE`, `.gitignore`, `.npmignore`) and config starter template.

### Preserved
- Global permission config path semantics remained `~/.pi/agent/pi-permissions.jsonc`.
- Permission schema location remained `schemas/permissions.schema.json`.
- Permission enforcement behavior remained intact.
