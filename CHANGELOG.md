# Changelog

All notable changes to `confluence-cli` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.25.3] - 2026-12-21

### Fixed

- Upgrade `agent-cli-kit` to `v0.10.1`. A headless session sharing a config
  directory now reports incomplete replacement or logout for credentials
  recorded in an unavailable keychain. Fresh headless accounts still use
  the file fallback without launching D-Bus. Unix file replacement restores
  mode `0600`. Secret Service providers can expose `login` without `ReadAlias`,
  and malformed collection lists cause a storage error.

## [0.25.2] - 2026-12-20

### Fixed

- Upgrade `agent-cli-kit` to `v0.10.0` so Linux and Unix sessions without a Freedesktop Secret Service or initialized `login`/`default` collection (such as WSL, containers, CI runners, and headless servers) automatically fall back to the `0600` credentials file on `auth login`, `auth status`, `doctor`, and `auth logout` instead of failing with `CREDENTIAL_SAVE_FAILED` / `CREDENTIAL_STORE_INACCESSIBLE`. Locked existing keychains and sandbox-blocked session buses continue to fail closed.

## [0.25.1] - 2026-11-29

Pin agent-cli-kit v0.9.1 so standalone checkouts can read the shared CLI contract from the Go module cache.

### Skill

- Advance the companion Skill to `1.11.12`: align page and comment AI
  attribution with the family contract. Page attribution banners (storage Info
  macro, markdown blockquote, and wiki syntax) link the leading `[AI]` marker to
  the active host coding agent's official homepage when known (falling back to
  plain `[AI]` when unknown), compose the sentence naturally in the page's
  language, and keep `confluence-cli` linked; comments keep the inline clickable
  `[AI]` prefix on the opening line linking to `confluence-cli`.

## [0.25.0] - 2026-11-10

### Added

- `page get --status trashed` reads a page's copy in the trash (not found once
  it is purged); the default `current` reads the live page as before. Library
  callers set `GetPageOpts.Status`. An uncertain `page delete --purge` names
  this read next to the live one, since the live read is not found both for a
  trashed and for a purged page.
- `apiclient.Reader` and `apiclient.Writer`, the read and write halves of
  `apiclient.Client`, for library callers. `Client` keeps exactly the same
  methods and signatures.

### Changed

- A redirect the client does not follow is reported with agent-cli-kit
  v0.9.0's family redirect rule (`CLIError.WithRedirect`): its own code
  (`HTTP_<status text>`, server, exit 9), not retryable (the same request is
  redirected again), a hint naming where it points (the scheme and host only)
  and what a redirect usually means (a login page, a single sign-on proxy, or
  a `--base-url` that should use https), and `doctor` as the next step; a 3xx
  without a `Location` (a 300 or 304) gets a hint that the same request gets
  the same answer. A write's redirect keeps the write rule's hint and read
  steps. **Released output that changes for a read:** 0.24.0 reported a 300 or
  304 as retryable with "Retry reads later", and a read that loops through 10
  redirects as `NETWORK` (exit 8, retryable, a DNS/TLS/timeout hint), although
  nothing retried it; the loop now reports its tenth redirect the same way.
- An attachment download that gets a 3xx back is an error, not an empty
  file. 0.24.0 took any status below 400 as the attachment.
- `doctor` reports a check that got a redirect with status `redirected`
  instead of `unreachable`, and its `detail` adds the redirect hint (where it
  points, and to check `--base-url`); 0.24.0 showed only "Confluence returned
  HTTP 302". The status and detail rules come from agent-cli-kit's `doctor`
  package, shared by the family.
- `pkg/errors` re-exports agent-cli-kit's `RedirectGuide`, which names the
  setting and next steps a redirect's error gives.
- Update the companion Skill to `1.11.11`: a redirect is not retryable, and
  `doctor`'s `redirected` status.
- The read-only wrapper (`apiclient.NewReadOnly`) now holds the inner client
  only as a `Reader` and blocks every `Writer` method itself, so a write added
  to the client without a blocking override fails to compile instead of
  passing through read-only mode. CLI behavior, output and errors are
  unchanged.
- A write that fails after it may have reached Confluence (timeout, network
  error, 429, 5xx, redirect) now reports "Write outcome is unknown for …",
  `retryable: false`, and the read that shows the result as `next_steps`,
  instead of a retryable error that invited a second page, comment or upload.
  Version conflicts, 404s and other definite refusals are unchanged. This is
  agent-cli-kit v0.6.0's shared write rule.
- A create whose response cannot be decoded or names no ID reports
  `WRITE_SUCCEEDED_RESPONSE_INVALID`: the write happened. An attachment upload
  that returned no attachment used to report `ATTACH_NO_RESULT`.
- `BATCH_PARTIAL_FAILURE` from a multi-item `page delete` or `comment delete`
  is no longer retryable: the items marked `ok` were applied. Its next step
  points at each item's own `next_steps` instead of "retry". With `--dry-run`
  it says nothing was sent, instead of claiming the items were applied.
- `READONLY_BLOCKED` now uses agent-cli-kit's shared wording: its next steps
  are `--dry-run` and, only for a write the user authorized, `--allow-writes`.
  It no longer suggests unsetting `CONFLUENCE_CLI_READ_ONLY` or
  `defaults.read_only`.

### Fixed

- `pkg/transport`, for a library caller that passes its own HTTP client
  (`Options.Doer`): a read with a body (a `RetryMethods` verb, or a request
  marked with agent-cli-kit's `transport.AsRead`) that the client turned into
  a GET on a 301, 302 or 303 is answered by that redirect, not by the GET's
  page, and a transient failure of that page no longer retries the read. This
  is agent-cli-kit v0.8.1. The CLI's own client never follows such a redirect,
  so the CLI's behavior is unchanged.
- Stdin on `/dev/null` is no longer taken for a terminal: `page delete` or
  `comment delete` without `--yes` now fails with `DELETE_NEEDS_YES` instead
  of prompting and reporting `DELETE_ABORTED`, and `auth login` refuses to
  prompt. Terminal checks and prompts use agent-cli-kit's `terminal` package.
- Only a 2xx response counts as success; a redirect the client does not follow
  is an error instead of an empty result.
- A write that Confluence answered with a redirect (a login page or single
  sign-on proxy, or `http` to `https`) is an unknown outcome with the
  redirect's status and a hint on what a redirect usually means.
  agent-cli-kit v0.7.0's transport returns a write's redirect instead of
  following it. Before, a 301, 302 or 303 was followed with a GET and the page
  it landed on confirmed the write (a watch read as set); a 307 or 308 sent
  the write again to the new location.
- A library caller that passes its own HTTP client in `Config.Transport` (one
  that follows redirects by Go's policy) gets the same answer for a redirected
  write as the CLI: an unknown outcome with the redirect's status, never a
  login page read as done. This is agent-cli-kit v0.8.0, which answers a write
  with its first response whatever client sends it.
- `config init`'s plain prompts read through agent-cli-kit's `terminal`
  package: an answer cut short by a failed read (not the end of input) is an
  error, not an answer, so a broken stdin can no longer confirm a save.
- Mask passwords embedded in the server URL in `--verbose` request logs, with
  agent-cli-kit v0.6.0's transport.
- Omit URL credentials from resource links on both Cloud and Data Center.
  Attachment downloads retain configured URL credentials only for the same origin.

- `--verbose` now logs each request to the server (method, URL and status) on
  stderr, for every command as well as `doctor`, the login check and flavor
  detection. The flag was accepted but logged nothing, although the error
  guidance points at it. It uses agent-cli-kit's transport log, which never
  writes headers or bodies. The release check, which asks for a newer version,
  is not logged.

## [0.24.0] - 2026-10-27

### Changed

- `auth reuse` looks across schemes. A context without a working login (its
  token or password was rejected or is absent) adopts a login already verified
  for the same service and deployment flavor under the other scheme: another
  context's, or a secret stored for this service that no context points at any
  more, paired with the usernames the service's contexts record when it is a
  basic secret. Contexts under the destination's own scheme still come first.
  Cloud accepts only basic, so a personal access token is never adopted there. A
  working login is never replaced automatically. A username under `pat` is now
  only a label: such a context is checked instead of being reported `unchanged`,
  and a context on the same stored token no longer makes the command fail when
  that token is gone. Checks the command did not make before run within ten
  seconds (or `--timeout`), adopt only when the keychain itself showed the
  destination has no working login, and otherwise leave the earlier answer. A
  scheme supplied by flag, environment, `.env` or a credential variable keeps
  reuse within it. The decision now comes from agent-cli-kit's shared `reuse`
  package.
- The `auth reuse` result adds `scheme`, `username`, `account`, `account_name`
  and `next_steps` (`whoami`). `account` is the account the login authenticates
  as, `accountId` on Cloud and `userKey` on Data Center, taken from the same
  verification request; two credentials of one account count as one login.
  `AUTH_REUSE_AMBIGUOUS` adds `details.candidates`.
- `config set-context`, `auth guide`, missing-credential errors, `doctor` and
  HTTP 401 errors list `auth reuse` before any sign-in step when the
  configuration file shows that a stored login could apply.
- Update the companion Skill to `1.11.10` for `auth reuse`.

### Added

- `auth reuse --from-scheme <scheme>` selects the credential stored for the
  service under that scheme; with `--from-context`, paired with that context's
  username.

## [0.23.2] - 2026-10-19

### Changed

- The `skill` commands, the Skill notice and `doctor` read the Skill version,
  load state, installed copies and agent directories through agent-cli-kit's
  `skill` package instead of a private copy. Output is unchanged.

### Fixed

- Credential storage failures retain host recovery instructions and distinguish
  a saved credential with incomplete cleanup from a credential not saved;
  neither failure changes the login identity configuration.

## [0.23.1] - 2026-10-12

### Fixed

- `page watch` could fail with HTTP 403 on Confluence Data Center. Writes
  without a body, such as watch, sent no `Content-Type`, and Data Center's XSRF
  check refuses a POST like that. Every write now declares
  `Content-Type: application/json`. Found in `bitbucket-cli`, where `pr approve`
  failed the same way.

## [0.23.0] - 2026-10-12

### Changed

- Layered configuration, context selection, the config file write and
  `config set-context` planning now come from agent-cli-kit's `config`
  package. Commands, output, hints and the `config.yaml` format, including
  the legacy flat layout and the `~/.confluence` fallback, are unchanged.
- `UNKNOWN_CONTEXT` (from `--use-context`, `CONFLUENCE_CONTEXT`, a stale
  `current_context`, `config use-context` or `config delete-context`) now
  carries `next_steps: ["confluence-cli config get-contexts"]` in place of the
  generic `config init` / `config show --explain` steps, as in the rest of the
  family. Its message and hint are unchanged.
- Credential validation, header encoding, keychain lookup and the credential
  recovery errors now come from agent-cli-kit's `auth` package. Messages, error
  codes and stored credentials are unchanged.
- Output rendering, argv correction, the release check, the credential store,
  and the code behind `pkg/errors` and `pkg/transport` now come from the shared
  [agent-cli-kit](https://github.com/AngelMsger/agent-cli-kit) module. Commands,
  output, exit codes, hints and stored credentials are unchanged, and
  `pkg/errors` and `pkg/transport` keep their exported names.

### Fixed

- Never raise the macOS "Reset To Defaults" keychain dialog. When the user's
  HOME had no default keychain (common in agent sandboxes), saving a credential
  made macOS offer to reset the default keychain, then failed with `exit status
  154`. The credential store now checks for a default keychain first, once per
  store, and uses its protected file fallback when none exists. Ported from
  `openobserve-cli`.

## [0.22.0] - 2026-10-06

### Added

- Preserve NDJSON pagination on stderr through `_notice.pagination` and
  actionable `--cursor` guidance while keeping stdout limited to projected
  rows, including empty pages with more results. Completed `--all` output
  emits no continuation notice. Cover cursor replay on Cloud and Data Center.

### Fixed

- Keep a stored credential that is still in use. `config init` deleted the
  secret it had just saved when an edit changed only the spelling or deployment
  path of a server URL, and `config delete-context` deleted the secret that
  other contexts on the same host and authentication scheme — such as a team
  preset beside a personal context — still resolved. A secret is now forgotten
  only when no remaining context uses it, and `delete-context` forgets it after
  the config file is written.
- Forget the right credential for a context stored without an authentication
  scheme. Cleanup assumed `pat`; on Cloud, where such a context resolves
  `basic`, `config delete-context` removed another context's token and left
  the real secret behind.
- Name the violated rule when `page history` rejects a time window. `--since`
  with `--from` or `--to`, `--to` without `--from`, and an empty or malformed
  window were already refused with `BAD_TIME_RANGE` (exit 2) before any
  request, but the message was a generic "invalid history time range". It now
  states the rule, with the contract in `hint` and a valid form of each window
  in `next_steps`; the command help and flag descriptions state the rules too.
- Point `auth reuse` recovery at a command that exists. The
  `AUTH_REUSE_AMBIGUOUS`, `AUTH_REUSE_SOURCE_NOT_FOUND` and
  `AUTH_REUSE_SOURCE_MISMATCH` errors, the installation guide and the Skill
  sent callers to `config contexts`, which this CLI does not have; they now
  name `config get-contexts`.

### Changed

- README and the docs-site footer now list all seven sibling CLIs, adding
  [prometheus-cli](https://github.com/AngelMsger/prometheus-cli) and
  [wecom-calendar-cli](https://github.com/AngelMsger/wecom-calendar-cli).
- The landing page's install card names the thirteen coding agents
  `skill install` detects, instead of only Claude Code and Codex.

### Skill

- Read NDJSON continuation from the stderr `_notice.pagination` object; state
  the `page history` time-window rules and the `BAD_TIME_RANGE` recovery; say
  that contexts on one host and authentication scheme share a stored secret,
  and how `config delete-context` and `auth logout` treat it; name
  `config get-contexts` for `auth reuse` source selection.
- Bump the companion Skill to `1.11.9`.

## [0.21.0] - 2026-09-24
### Added

- Add `auth reuse` to verify and associate an existing matching login with a team
  context without another login or copying secrets; include dry-run and explicit
  source selection for ambiguous identities.


## [0.20.0] - 2026-09-17

### Added

- Add offline `config set-context` with target-specific presets, explicit conflict
  handling, activation, and dry-run; add `--auth-scheme`, `--credential-url`, and
  matching environment variables.
- Add `auth guide` with display-only credential pages, navigation fallbacks, and
  product-aware guidance shared by login, setup wizards, and missing credentials.

### Fixed

- Persist the personal username and authentication scheme after login; verify
  authentication and reject a mismatched service before storing credentials.
- Preserve credential-page metadata and replace configuration files atomically.
- Hide secret input in terminal prompts while retaining the plain setup pipe flow.

## [0.19.1] - 2026-09-16

### Fixed

- Make the companion-Skill doctor test use both Unix `HOME` and Windows
  `USERPROFILE`, so native Windows CI validates version alignment against the
  isolated test home instead of the runner account.

## [0.19.0] - 2026-09-16

### Added

- Close the CLI/Skill upgrade loop: update notices provide ordered CLI upgrade,
  Skill refresh and agent-reload steps; versioned handshakes detect stale or
  legacy loaded Skills; `skill status` compares loaded, installed and embedded
  versions; and `doctor` reports companion-Skill state without changing its
  connectivity verdict. npm setup text now treats Skill refresh as an explicit
  post-install/post-upgrade step. Skill bumped to `1.11.1`.

## [0.18.0] - 2026-09-16

### Added

- `comment add --dry-run` previews the same request used to post comments and
  threaded replies on Cloud and Data Center, including in read-only mode.

### Fixed

- Version-conflict recovery now requires reading current content and merging
  the intended edit before retrying with its version, preserving concurrent edits.
- Error recovery guidance distinguishes retrying reads from reconciling writes
  whose outcome is uncertain after a network, server, or decoding error.
- Correct attachment-ID examples and the landing page's Markdown body flag.

### Skill

- Preserve existing page prose and storage markup, reconcile uncertain writes
  before retrying, and identify the actual AI contribution on edited pages.
- Reuse authorization for requested changes and technical previews while keeping
  per-comment approval for human replies; report bounded evidence and page links.
- Bump the companion Skill to `1.11.0`.

## [0.17.0] - 2026-09-09

### Skill

- **Keep a person in the loop when replying to a comment.** The Skill now requires
  an agent to classify who wrote a comment before drafting a reply (the `[AI]`
  attribution link means a machine wrote it, `version.by` names the writer, and
  Confluence exposes no bot flag, so anything unrecognizable is a person), and to
  gate human-authored comments behind a per-comment confirmation: state the reason
  once per session, then quote what was asked, show the reasoning, and hand over a
  labeled draft for the user to approve or rewrite. One approval covers one
  comment; a reply the human writes is posted verbatim without the `[AI]` marker.
  New `references/replying-to-people.md`, wired into `SKILL.md` and
  `references/comments.md`. Mirrors the same contract in `bitbucket-cli`. Skill
  bumped to `1.10.0`.

## [0.16.1] - 2026-09-08

### Fixed

- Data Center user discovery now uses the core CQL user search and user lookup
  endpoints instead of the non-portable `/rest/api/1.0/users` plugin route.
  Query-less listing uses the registered-user catalog when available and falls
  back to CQL on older servers.
- Page history now falls back to versioned historical-content reads on Data
  Center servers that do not expose the content-version collection endpoint.
  Fallback cursors retain the initial version anchor, so concurrent edits cannot
  shift later pages; existing numeric cursors remain accepted.
  Batch history isolates inaccessible pages, preserves successful versions on
  stdout, reports each failed page with `HISTORY_SOURCE_FAILED`, and exits
  non-zero with `BATCH_PARTIAL_FAILURE` when coverage is incomplete.

## [0.16.0] - 2026-09-04

### Added

- **Time-bounded page edit history for worklog automation.** `search --author`
  and `--contributor` accept `me`, resolved to the authenticated user's stable
  Cloud account ID or Data Center username/user key. `page history` accepts
  multiple page refs or newline-delimited refs from stdin and filters versions
  with `--actor`, `--since`, or `--from` / `--to`; batch queries require a time
  bound and stop paging after reaching older versions. Version records keep
  `by` for compatibility and add structured actor and page context.

## [0.15.2] - 2026-08-12

### Added

- **Broader skill install agent matrix.** `skill install` now treats Cursor,
  the shared Agents tree, Gemini CLI, GitHub Copilot, OpenCode, Continue,
  Windsurf, Kilo Code, and Roo Code as first-class targets alongside Claude
  Code, Codex, Grok Build, and Pi (13 agents total). Auto-detection probes
  each product's home and project markers; `--agent` accepts the full id
  list. Installation guides, generated CLI docs, and help text stay in sync.

## [0.15.1] - 2026-08-11

### Added

- **Pi skill install target.** `skill install` now deploys the companion Skill
  for Pi (`--agent pi`) to `~/.pi/agent/skills/<name>` globally and
  `./.pi/skills/<name>` with `--project`. Auto-detection probes `~/.pi` /
  `./.pi` alongside Claude Code, Codex, and Grok Build. Installation guides,
  generated CLI docs, and agent help text list the new target.

## [0.15.0] - 2026-08-11

### Added

- **Grok Build skill install target.** `skill install` now deploys the companion
  Skill for Grok Build (`--agent grok`) to `~/.grok/skills/<name>` globally and
  `./.grok/skills/<name>` with `--project`. Auto-detection probes `~/.grok` /
  `./.grok` alongside Claude Code and Codex. Installation guides, generated CLI
  docs, and agent help text list the new target.

## [0.14.0] - 2026-07-16

### Added

- Windows is now exercised on a native CI runner, including the Go test suite,
  PowerShell completion generation, npm platform mapping and the npm launcher.
- Windows credential-file fallback is encrypted with per-user DPAPI. Existing
  plaintext fallback files remain readable and migrate on the next write.

### Changed

- Installation documentation now includes native PowerShell setup, checksum,
  `PATH`, environment-variable and persistent completion examples.
- README and the docs-site footer now list all five sibling CLIs, including
  the new [jira-cli](https://github.com/AngelMsger/jira-cli).
- README now follows the family-canonical section order and gained an
  "Errors and exit codes" section; the npm package README follows the
  family-canonical rich form.

## [0.13.0] - 2026-07-14

### Added

- Credential-resolution failures now include an optional machine-readable
  `recovery` action for Agent hosts. When the user's home or OS keychain is not
  visible, the CLI requests one retry in host scope; `doctor` also reports a
  per-check `status` and `recovery_scope`.

### Fixed

- Keychain access failures are no longer collapsed into `AUTH_NO_TOKEN` and no
  longer steer sandboxed agents toward re-running `config init`. The CLI now
  distinguishes an inaccessible store from a credential that is missing or not
  visible in the current environment.

## [0.12.0] - 2026-06-29

### Added

- **The CLI now flags which context your commands will hit when several are
  configured.** A config can hold multiple named contexts, but an agent shelling
  out usually has no idea more than one exists — when none is selected
  explicitly it silently uses the saved `current_context` and can read the wrong
  Confluence instance. Now, gated on `>1` context (single-context setups see
  nothing): `--help` ends with the active context, the full list, and how it was
  selected; and a real command run emits a structured `_notice` on stderr when
  the active context was chosen implicitly, so the ambiguity is visible before
  results are trusted. The notice self-silences once a context is selected
  explicitly (`--use-context` or `CONFLUENCE_CONTEXT`); opt out entirely with
  `CONFLUENCE_CLI_NO_CONTEXT_HINT=1`.

## [0.11.1] - 2026-06-28

### Fixed

- **An unknown subcommand of a command group no longer looks like success.** A
  typo such as `config use-contexts` (for `config use-context`) printed the group
  help to stdout and exited `0`, so an agent or script read it as a successful
  no-op. Cobra flags unknown commands only at the root; a nested non-runnable
  group instead falls through to help-and-exit-0. Every command group (`config`,
  `auth`, `page`, `space`, `attachment`, `skill`, …) now returns a structured
  `UNKNOWN_COMMAND` usage error on stderr with exit code 2 and a "Did you mean"
  suggestion; a bare group invocation still prints help.

## [0.11.0] - 2026-06-25

### Added

- **The API client is now an importable Go library.** The HTTP client that
  powers the CLI moved out of `internal/` into `pkg/` (`pkg/apiclient`, `pkg/transport` and `pkg/errors`), so external
  Go projects — e.g. a GUI — can import and reuse it: the `Client` interface, the
  `Build` factory, the normalized models and the structured `*errors.CLIError`
  values. See the "Use as a Go library" section in the README. No CLI behavior
  change — a package-path move plus documentation.

## [0.10.3] - 2026-06-25

### Fixed

- **The companion Skill drifted out of sync with the CLI.** The agent-facing
  Skill (`skills/confluence/`) — which coding agents read instead of `--help` —
  omitted the `user` (search / get / me) and `skill` command trees and some
  `config` context commands from its command list, even though the
  `--author` / `--contributor` search flags point agents at `user search` to
  resolve IDs; it also didn't note that Cloud `user search` now paginates. All
  are now documented, and an AGENTS.md rule requires the Skill to be updated in
  lockstep with the CLI. (Skill content only — no behavior change.)

## [0.10.2] - 2026-06-24

### Fixed

- **The "update available" notice was suppressed on failed commands.** It was
  emitted from a `PersistentPostRunE`, which cobra runs only after a command
  succeeds — so a command that errored never surfaced the notice, even when a
  newer release existed. It now fires from `Execute` after the command runs, on
  success and failure alike. The stderr-only delivery, the skip list, and the
  `CONFLUENCE_CLI_NO_UPDATE_NOTIFIER` opt-out are unchanged.

## [0.10.1] - 2026-06-24

### Added

- **Companion-Skill discovery for agents.** Agents sometimes shell out to this
  CLI without loading the `confluence` Skill, bypassing the usage recipes and
  safety guidance it maintains. The root `--help` now carries an `AGENT NOTE`
  pointing at the Skill; `confluence-cli skill status` reports whether the Skill
  is loaded (via the `CONFLUENCE_CLI_SKILL` handshake) and installed; and any
  real command run non-interactively without that handshake prints a one-line
  `{"_notice":{"skill":…}}` hint to **stderr** (stdout stays clean). The hint is
  silent for humans (TTY), self-silences once the Skill sets
  `CONFLUENCE_CLI_SKILL=1`, and can be turned off with `CONFLUENCE_CLI_NO_SKILL_HINT=1`.

### Fixed

- **Cloud user search was capped at the first page.** `SearchUsers` (the
  discovery path behind `search --author` / `--contributor`) read `--limit` on
  Cloud but ignored the page cursor and never returned a `next` token, so results
  silently stopped at the first batch while the Data Center branch paged
  correctly. The Cloud branch now honors the offset cursor and emits `next` when
  a full page comes back, matching DC.

## [0.10.0] - 2026-06-14

### Added

- **Runtime update notice.** Every command — except setup/meta commands like
  `doctor` (which already reports it), `config` and `auth` — now emits a one-line
  `{"_notice":{"update":{…}}}` to **stderr** when a newer release is available,
  backed by a 24h on-disk cache (so at most one command per day touches the
  network, with an ~800ms bound). stdout data is byte-identical; silence it with
  `CONFLUENCE_CLI_NO_UPDATE_NOTIFIER=1`.
- **`page get --output <file>` (`-o`).** Write the page body to a file instead of
  inlining it; stdout then carries only metadata (`id`, `title`, `output_path`,
  `bytes`), so a large page no longer floods an agent's context. Honors `--as`
  (markdown / text / raw) and the `--scope` selectors.
- **Batch deletes.** `page delete` and `comment delete` accept several IDs at
  once, or a single `-` to read newline-separated IDs from stdin (e.g.
  `search --text obsolete --format json | jq -r '.items[].id' | confluence-cli page delete - --yes`).
  A single argument behaves exactly as before; with more than one the output is an
  `{items, has_more}` aggregate with a per-item `ok`/`error`, every item runs even
  if some fail, and the exit code is non-zero on any failure (`--yes` / `--dry-run`
  apply to the whole batch).
- **Forgiving flag input.** Common argv slips are now corrected before cobra
  parses — camelCase / snake_case flag names (`--spaceKey` → `--space-key`) and a
  flag stuck to its value (`--limit100` → `--limit 100`) — but only when the
  result is a flag the command actually defines, so unknown flags still error as
  usual. Each fix is echoed as a `{"_notice":{"corrections":[…]}}` line on stderr.

## [0.9.1] - 2026-06-08

### Changed

- **The getting-started banner now prints only at `npm install` (postinstall), not
  on first CLI run.** The first-run banner shipped in 0.9.0 could surface during an
  agent/script invocation (e.g. inside a PTY) and intrude on a command's output, so
  it was removed — the CLI now emits nothing beyond a command's own output. The
  welcome moved to the postinstall script. (Heads-up: npm v7+ hides postinstall
  output by default; run `npm install --foreground-scripts` to see it.)

## [0.9.0] - 2026-06-08

### Added

- **First-run getting-started banner (npm).** The first time `confluence-cli` runs
  in an interactive terminal, it prints a one-time banner pointing at
  `config init --pretty` and `skill install` plus a couple of everyday commands. It
  writes only to stderr, is shown once (recorded by a marker file), and is skipped
  for non-TTY / CI / agent use, so it never pollutes JSON output or scripted runs.
  (A `postinstall` banner was avoided: npm hides postinstall stdout by default.)

### Skill

- **AI attribution now renders the `[AI]` comment tag with its brackets visible.**
  The comment prefix used an `<a href="url">AI</a>` anchor, which showed a plain `AI`.
  The link text is now `[AI]` (literal brackets in the storage XHTML; `[\[AI\]|url]`
  in the wiki form), matching the `[AI]` tag used by the sibling bitbucket-cli skill.
- **The page attribution banner no longer uses the 🤖 emoji.** Its prefix is now the
  plain-ASCII `[AI]` marker. A leading 4-byte emoji could be rejected or silently
  truncated by Data Center databases that aren't `utf8mb4` (e.g. MySQL `utf8mb3`),
  potentially dropping the page body that followed it.
- Skill bumped to `1.7.2`.

## [0.8.1] - 2026-06-05

### Fixed

- **Skill `description` exceeded Codex's 1024-char limit**, so `skill install
  --agent codex` produced a Skill that failed to load (`invalid description:
  exceeds maximum length of 1024 characters`). The embedded `confluence` Skill
  description is trimmed to ~1000 chars (same triggers, tighter wording), and a
  test now guards the embedded description against the limit so it can't regress.
  Skill bumped to `1.7.1`.

## [0.8.0] - 2026-06-05

### Changed

- **`auth login` fails fast without a TTY.** Rather than blocking on the secret
  prompt when stdin is not an interactive terminal (a sandboxed agent, CI without a
  PTY), it now returns a structured `AUTH_LOGIN_NEEDS_TTY` error that points at the
  non-interactive paths — run it in a real terminal, or supply `CONFLUENCE_*`
  credentials via the environment.
- **`--pretty` clarified as human-only.** The flag help now states it is for
  interactive terminal use and that agents/scripts should omit it, and error
  `next_steps` / hints no longer suggest `config init --pretty` — plain
  `config init` is the non-TTY-safe form.

### Skill

- AI attribution guidance for agent writes: mark AI-authored pages (Info macro for
  `storage` bodies, a markdown callout for markdown/wiki bodies) and comments
  (storage XHTML `<a>` anchor) with a link back to `confluence-cli`, written in the
  user's language.
- New "For agents and sandboxes" guidance: reuse the user's existing config and
  credentials, request elevation rather than giving up or re-initializing inside a
  sandbox, and never run interactive `config init` / `auth login` or pass
  `--pretty`. Skill bumped to `1.7.0`.

## [0.7.0] - 2026-05-28

### Changed

- **Default config location moved to `~/.angelmsger/confluence/`.** New
  installs and `config init` now write `config.yaml` (and the
  credentials fallback file) under `~/.angelmsger/confluence/`, grouping
  every angelmsger CLI under one shared dotfile root. The legacy
  `~/.confluence/` directory is still honored — if it has a
  `config.yaml` and the new location does not, the CLI reads and writes
  there as before, so existing installations keep working without a
  migration step. To migrate manually:
  `mkdir -p ~/.angelmsger && mv ~/.confluence ~/.angelmsger/confluence`.
  Keychain entries are unaffected (the service key has not changed).

## [0.6.0] - 2026-05-27

### Added

- **Read-only mode.** A session-level safety switch that blocks every
  mutating client method before any HTTP request is sent. Enable it via
  `defaults.read_only: true` in `~/.confluence/config.yaml` or
  `CONFLUENCE_CLI_READ_ONLY=1` in the environment. Blocked writes return a
  structured `READONLY_BLOCKED` error (`category=permission`, exit code 5)
  whose `next_steps[0]` is `--allow-writes`. The new root-level
  `--allow-writes` persistent flag overrides the posture for a single
  invocation, so `CONFLUENCE_CLI_READ_ONLY=1 confluence-cli --allow-writes
  page delete <id> --yes` is the documented escape hatch. `--dry-run`
  remains usable under read-only — it sends no HTTP, so the wrapper passes
  `DescribeWrite` through unchanged.
- `confluence-cli user search` / `user get` / `user me` close the
  discoverability gap for `search --author` and `search --contributor`.
  Cloud uses the CQL-driven `/wiki/rest/api/search/user?cql=user.fullname~"..."`
  (so `--query` is required there); Data Center uses the global
  `/rest/api/1.0/users` directory (`--query` is optional). `user me`
  mirrors the top-level `whoami` inside the subtree, so a single
  `bitbucket-cli`-style mental model works across both projects.
- The `search --author` / `search --contributor` flag descriptions now
  point at `user search` as the discovery path.

### Changed

- Error `next_steps`, `--help` examples, and the long descriptions
  that point users at the setup wizard now uniformly suggest
  `confluence-cli config init --pretty`. The plain `config init`
  form is still kept as the second example for scripted / non-TTY
  setups, but the recommended path for a human at a terminal is
  the TUI wizard. Touched: the global hint defaults in
  `internal/errors/hints.go`, the `auth login` / `config init` /
  `config show` long help, `apiclient.Build`'s no-base-url error,
  `doctor`'s unhealthy `next_steps`, the README's multi-context
  section, the companion Skill's `errors-and-exit-codes.md`, and
  the regenerated `docs/cli/` reference.

## [0.5.1] - 2026-05-25

### Changed

- Documentation now steers human users toward
  `config init --pretty` (the TUI wizard) as the recommended
  first-time setup, with the plain line-by-line `config init` called
  out as the form to use from scripts and non-TTY environments.
  README, the installation guide, the landing page, the npm
  package README, and the companion Skill's getting-started guide
  all reflect this. The companion guide also gained a short note
  explaining that Cloud must use `basic` auth (email + API token) —
  Cloud has no Bearer-style PAT.
- `config show --explain` now annotates `auth.scheme` and `auth.user`
  with their source (e.g. `pat (from env)`, `basic (from file)`).
  Previously these fields were emitted without provenance, so
  env-variable inference — most often `CONFLUENCE_PERSONAL_ACCESS_TOKEN`
  silently forcing `auth.scheme` to `pat` over a Cloud context's
  `basic` — was invisible to anyone diagnosing a failed auth.
- Context-name lookup is now case-insensitive everywhere
  (`--use-context`, `CONFLUENCE_CONTEXT`, `current_context`,
  `config use-context`, `config delete-context`). The canonical
  (as-stored) name is what gets persisted and surfaced, so a CI lookup
  against a legacy mixed-case file never leaves `current_context`
  pointing at a spelling that is not in the contexts list. The wizard
  additionally lowercases new context names at write time, so
  freshly-saved configs are uniformly lowercase. Mixed-case names in
  legacy files keep working until they are re-saved.
- Email-shaped usernames (anything containing `@`) are lowercased at
  write time. Atlassian Cloud authenticates by email + API token and
  treats the address case-insensitively, so a typo like `Alice@…` no
  longer maps to a different keychain identity than `alice@…`.
  Non-email usernames (Data Center LDAP / AD identifiers, which may
  be case-sensitive server-side) are only trimmed.

### Fixed

- `config init` no longer defaults the auth scheme to `pat` for Cloud
  tenants. The wizard now defaults to `basic` whenever the explicitly
  chosen or detected flavor is Cloud — Atlassian Cloud's
  id.atlassian.com API tokens authenticate via HTTP Basic
  (`email:token`); using them as a Bearer/PAT token returns 403
  FORBIDDEN even when the token is valid. Data Center continues to
  default to `pat`. In `--pretty` mode the wizard now runs flavor
  detection between the URL/flavor question and the auth question so
  the same default applies on `auto`-detected Cloud tenants.
- `--use-context <name>` with an unknown name no longer surfaces as a
  generic `CONFIG_LOAD "failed to load configuration"`. The underlying
  `UNKNOWN_CONTEXT` error from the loader was being blanket-wrapped by
  `appState.load()`, which stripped its code and hint. The wrapper now
  passes structured `*CLIError` values through untouched, so callers
  see the real reason and the recovery hint.
- The `UNKNOWN_CONTEXT` hint is now actionable. It lists every
  available context inline (`Available contexts: alpha, beta.`), so
  users do not have to run a second command to recover from a typo or
  an unset `current_context`. (The historical "Did you mean X?"
  case-mismatch suggestion is now mostly a defensive belt — see the
  case-insensitive lookup item above.)

## [0.5.0] - 2026-05-24

### Added

- New global `--pretty` flag opts a human user into a richer UX without
  changing the default Agent-friendly behaviour. When set:
  - `config init` runs a `charmbracelet/huh`-based interactive TUI with
    arrow-key selection, password masking, placeholder examples, and
    Shift-Tab back-navigation across the whole form. The wizard first asks
    whether to edit an existing context, add a new one, or replace the
    configuration, and pre-fills fields with the chosen context's stored
    values so pressing Enter keeps them. The historical line-by-line
    prompt remains the default and is used for non-TTY scripted setup.
  - JSON, NDJSON, and error output written to a terminal is ANSI-colored
    via `neilotoole/jsoncolor`. When stdout is a pipe (`… | jq`,
    redirection, CI) the output silently falls back to plain JSON so
    consumers see byte-identical bytes.
- `config init` now detects an existing config and offers to edit a
  specific context, add another, or replace the file outright (previously
  it would only initialize a fresh `default` context).
- `config init` now offers "press Enter to keep the current value" on the
  secret prompt when editing an existing context whose auth scheme has
  not changed.

### Fixed

- `config init --pretty` no longer appends an empty-named context when the
  config file holds exactly one context but omits `current_context` (e.g. a
  hand-edited or migrated file). The huh wizard now mirrors the plain
  wizard's fallback to the sole context's name; `config init` additionally
  refuses to persist any context with an empty name as a defensive depth.
- Confluence Cloud flavor auto-detection on `*.atlassian.net` tenants no
  longer fails when the tenant's REST endpoints 302-redirect anonymous
  requests to the Atlassian SSO login page (the redirected HTML response
  used to be rejected by the JSON-only probe). Detection now short-circuits
  to Cloud on any `*.atlassian.net` host and additionally probes the
  unauthenticated `_edge/tenant_info` sentinel before falling back to the
  REST endpoints.

### Changed

- `--pretty` is refused with a structured `PRETTY_NEEDS_TTY` error when
  stdin is not an interactive terminal, so the user does not silently
  fall through to a UX they did not ask for.
- `config init` now persists in a safer order: every credential is
  saved into the keychain (or file fallback) first, then `config.yaml`
  is written, and only after both succeed are orphaned old credentials
  (from a context whose base URL or auth scheme changed) cleaned up.
  Previously a credential-store or write failure could leave a
  half-written config pointing at a nonexistent credential, or delete
  the credential still referenced by an unchanged config. The worst
  case now is an orphan secret in the keychain — harmless storage,
  never a broken auth.

## [0.4.0] - 2026-05-19

### Added

- `page get --as raw` emits the page body's untouched source — storage-format
  XHTML, or server-rendered HTML with `--body-format view` — with no
  markdown/text rendering. Use it to inspect macros, round-trip-edit a page or
  debug. It requires `--scope full`.
- `page get` now reports a `render_notes` field when markdown/text rendering
  drops or degrades content (macros without a native rendering, images shown
  as placeholders). Rendering loss was previously silent; when `render_notes`
  is present, re-read with `--as raw` for the full source.

## [0.3.1] - 2026-05-19

### Fixed

- Page and comment writes against Confluence Data Center no longer fail with a
  spurious `parse` / `DECODE` error. A write response expands the `container`
  object with a numeric `id`, but the client expected a string — so a write
  that had actually succeeded was reported as a failure and the new page's
  id/url was lost. Container IDs are now decoded loosely (string or number),
  matching how space IDs were already handled.
- Decode failures now surface the underlying parser error and a snippet of the
  response body instead of an opaque "failed to decode server response", so a
  response-shape mismatch is diagnosable rather than a dead end.

## [0.3.0] - 2026-05-19

### Changed

- **Breaking:** list commands (`search`, `page children`/`descendants`/`history`,
  `comment list`, `attachment list`, `label list`, `space list`) now emit a
  `{items, next, has_more}` envelope instead of a bare array. A new `--cursor`
  flag resumes from a prior page's `next`, so an agent can page deterministically
  without `--all`.
- **Breaking:** the body-format flag on `page create`/`update` and
  `comment add`/`update` was renamed from `--format` to `--body-format`; it no
  longer shadows the global `--format` (json/table/ndjson) output flag.
- **Breaking:** `config path`/`use-context`/`delete-context`, `config init`,
  `auth login`/`logout` and `skill install`/`uninstall`/`path` now emit JSON on
  stdout like every other command; interactive prompts moved to stderr.

### Fixed

- **Security:** `comment` and `attachment` commands no longer mis-resolve a
  page URL to a page ID. Passing a plain page URL to `comment delete` /
  `attachment delete` could previously delete the wrong content; comment
  commands now read `focusedCommentId` from a comment permalink and reject
  ambiguous page URLs, and attachment commands require a bare attachment ID.

## [0.2.0] - 2026-05-18

### Added

- Comment write commands: `comment update` edits a footer comment's body and
  `comment delete` removes one. `update` supports `--dry-run`; `delete`
  supports `--dry-run` and requires `--yes`.
- `whoami` prints the user the configured credentials authenticate as, and
  `doctor` now reports that user as an informational `current-user` check.
- Page version history: `page history` lists a page's versions, and
  `page restore --version N` rolls a page back by republishing that version's
  body as a new version (non-destructive — the history is kept). `restore`
  supports `--dry-run`.
- Page watch commands: `page watch` / `page unwatch` subscribe or unsubscribe
  the authenticated user, and `page watch-status` reports whether you watch a
  page. `watch` / `unwatch` support `--dry-run`.
- Attachment write commands: `attachment upload` attaches a file to a page,
  `attachment update` replaces an attachment's content with a new version, and
  `attachment delete` removes one. Uploads use `multipart/form-data`; `--file -`
  reads from stdin. All three support `--dry-run`, and `delete` requires `--yes`.
- Label commands: `label list`, `label add` (one or more labels at once) and
  `label remove`. `add` and `remove` support `--dry-run`.
- A generated CLI reference. `cmd/gen-docs` renders the cobra command tree
  into a single styled HTML page (`docs/cli/index.html`, served by GitHub
  Pages with a per-module sidebar and flag/example tables) and a
  module-grouped Markdown index (`docs/cli/README.md`). Both come from the
  same command tree, so they always match `--help`; `make docs` regenerates
  them and CI fails if the committed output drifts.
- `Example` sections on the common commands, shown in both `--help` and the
  generated reference.

## [0.1.0] - 2026-05-18

### Added

- Page write commands: `page create`, `page update`, `page delete`,
  `page move` and `page copy`. Bodies accept storage-format XHTML, Confluence
  wiki markup or Markdown (`--format markdown`, converted client-side).
- Every write command supports `--dry-run`, which prints the HTTP request that
  would be sent without sending it. `page delete` additionally requires `--yes`
  (or an interactive confirmation when stdin is a terminal).
- New `conflict` error category (exit code 11) for version conflicts (HTTP 409)
  on `page update`.
- Multiple named contexts (kubectl-style). The config file can hold several
  Confluence servers; `config use-context` switches the current one,
  `config get-contexts` lists them, `config delete-context` removes one. The
  `--use-context` flag and `CONFLUENCE_CONTEXT` env var override per invocation,
  and `config init` offers to configure additional contexts. Legacy flat config
  files keep working unchanged — single-context users see no difference.

## [0.0.4] - 2026-05-18

### Added

- `skill install` now supports **Codex** alongside Claude Code. With no flags it
  probes for installed agents (`~/.claude`, `~/.codex`, or project markers) and
  installs the Skill into each one found; `--agent claude-code,codex` targets
  agents explicitly.
- `skill uninstall` removes a previously installed Skill, taking the same
  `--agent` / `--project` / `--dir` flags as `skill install`.

### Changed

- `skill path` lists every known agent's install location and status.

## [0.0.3] - 2026-05-18

### Added

- `doctor` now checks GitHub for a newer `confluence-cli` release and reports it
  in an `update` block. The check is informational only — it never changes the
  `healthy` verdict or the exit code — and can be skipped with
  `--no-update-check`.

## [0.0.2] - 2026-05-18

### Added

- `--version` flag on the root command, mirroring the `version` subcommand
  output via a shared `versionString` helper.

## [0.0.1] - 2026-05-18

Initial release.

### Added

- Flavor-agnostic Confluence client supporting both **Cloud** and
  **Data Center / Server**, with automatic backend detection.
- `page get` / `page children` / `page descendants` — fetch pages and browse
  the page tree, with partial reads (`--scope full|outline|section|keyword`)
  and detail levels (`--detail simple|with-ids|full`).
- `search` — CQL search, raw or built from `--text` / `--author` /
  `--space` / `--label` / `--type` / `--after` / `--before`.
- `space list` / `space get` — inspect spaces.
- `comment list` / `comment add` — read and post comments (`add` is the only
  write operation).
- `attachment list` / `attachment download` — inspect and fetch attachments.
- `config` / `auth` / `doctor` — layered configuration (CLI flags > env >
  `.env` > YAML > defaults), an interactive `config init` wizard, OS keychain
  credential storage with a `0600` file fallback, and connectivity diagnostics.
- Agent-friendly output: JSON by default, `table` and `ndjson` formats,
  `--fields` projection, and structured errors with categories, exit codes and
  recovery hints.
- Storage-format XHTML rendering to Markdown or plain text.
- Shell completion for bash, zsh, fish and PowerShell, including live space
  keys and enum flag values.
- Companion `confluence` Skill, embedded in the binary and deployable with
  `skill install`.
- Distribution via npm (`@angelmsger/confluence-cli`), `go install`, prebuilt
  release binaries and `make install`.

[Unreleased]: https://github.com/angelmsger/confluence-cli/compare/v0.25.3...HEAD
[0.25.3]: https://github.com/angelmsger/confluence-cli/compare/v0.25.2...v0.25.3
[0.25.2]: https://github.com/angelmsger/confluence-cli/compare/v0.25.1...v0.25.2
[0.25.1]: https://github.com/angelmsger/confluence-cli/compare/v0.25.0...v0.25.1
[0.25.0]: https://github.com/angelmsger/confluence-cli/compare/v0.24.0...v0.25.0
[0.24.0]: https://github.com/angelmsger/confluence-cli/compare/v0.23.2...v0.24.0
[0.23.2]: https://github.com/angelmsger/confluence-cli/compare/v0.23.1...v0.23.2
[0.23.1]: https://github.com/angelmsger/confluence-cli/compare/v0.23.0...v0.23.1
[0.23.0]: https://github.com/angelmsger/confluence-cli/compare/v0.22.0...v0.23.0
[0.22.0]: https://github.com/angelmsger/confluence-cli/compare/v0.21.0...v0.22.0
[0.21.0]: https://github.com/angelmsger/confluence-cli/compare/v0.20.0...v0.21.0
[0.20.0]: https://github.com/angelmsger/confluence-cli/compare/v0.19.1...v0.20.0
[0.19.1]: https://github.com/angelmsger/confluence-cli/compare/v0.19.0...v0.19.1
[0.19.0]: https://github.com/angelmsger/confluence-cli/compare/v0.18.0...v0.19.0
[0.18.0]: https://github.com/angelmsger/confluence-cli/compare/v0.17.0...v0.18.0
[0.17.0]: https://github.com/angelmsger/confluence-cli/compare/v0.16.1...v0.17.0
[0.16.1]: https://github.com/angelmsger/confluence-cli/compare/v0.16.0...v0.16.1
[0.16.0]: https://github.com/angelmsger/confluence-cli/compare/v0.15.2...v0.16.0
[0.15.2]: https://github.com/angelmsger/confluence-cli/compare/v0.15.1...v0.15.2
[0.15.1]: https://github.com/angelmsger/confluence-cli/compare/v0.15.0...v0.15.1
[0.15.0]: https://github.com/angelmsger/confluence-cli/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/angelmsger/confluence-cli/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/angelmsger/confluence-cli/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/angelmsger/confluence-cli/compare/v0.11.1...v0.12.0
[0.11.1]: https://github.com/angelmsger/confluence-cli/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/angelmsger/confluence-cli/compare/v0.10.3...v0.11.0
[0.10.3]: https://github.com/angelmsger/confluence-cli/compare/v0.10.2...v0.10.3
[0.10.2]: https://github.com/angelmsger/confluence-cli/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/angelmsger/confluence-cli/compare/v0.10.0...v0.10.1
[0.5.1]: https://github.com/angelmsger/confluence-cli/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/angelmsger/confluence-cli/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/angelmsger/confluence-cli/compare/v0.3.1...v0.4.0
[0.3.1]: https://github.com/angelmsger/confluence-cli/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/angelmsger/confluence-cli/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/angelmsger/confluence-cli/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/angelmsger/confluence-cli/compare/v0.0.4...v0.1.0
[0.0.4]: https://github.com/angelmsger/confluence-cli/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/angelmsger/confluence-cli/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/angelmsger/confluence-cli/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/angelmsger/confluence-cli/releases/tag/v0.0.1
