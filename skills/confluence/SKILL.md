---
name: confluence
version: 1.11.12
description: "Use a Confluence wiki as an external knowledge base. Search, read and summarise pages; browse spaces and page trees; create/update/delete/move/copy pages; find edits by actor and time; view or restore versions; manage comments, attachments, labels and watches. Every write accepts --dry-run; session read-only mode blocks writes unless --allow-writes is set. Use when the user gives a Confluence URL or ID, mentions a Confluence/wiki page, asks to find or edit content, find their edits for a worklog, inspect history, manage page resources, check their identity, or use dry-run/read-only mode. Works with Confluence Cloud and Data Center / Server."
metadata:
  requires:
    bins: ["confluence-cli"]
  cliHelp: "confluence-cli --help; confluence-cli page get --help; confluence-cli page history --help; confluence-cli search --help"
---

# confluence

`confluence-cli` reads and writes a Confluence instance for you. Output is JSON
by default; errors are JSON on stderr with a `category`, a `hint` and
`next_steps`.

## Golden rule — resolve to an ID first

Commands targeting a page accept its ID or page URL. Comment update/delete
require the comment ID or its permalink; attachment download/update/delete
require the attachment ID, never a URL. Discover those IDs with `comment list`
or `attachment list` on the page. If the user supplies only a name or topic,
search first; do not guess the target.

## Decision tree

- User gave a **page URL or ID** and wants its content → `page get` (see
  [reading-pages.md](references/reading-pages.md) to pick a `--scope`).
- User describes a topic / keywords but no ID → `confluence-cli search`
  (see [searching-cql.md](references/searching-cql.md)), then `page get`.
- User wants the structure under a page → `page children` / `page descendants`.
- User wants to **create, edit, delete, move or copy** a page → `page create` /
  `update` / `delete` / `move` / `copy` (see [writing-pages.md](references/writing-pages.md)).
- User wants a page's **version history**, or to **roll back** a page →
  `page history` / `page restore --version N` (see
  [writing-pages.md](references/writing-pages.md)).
- User wants pages they **edited during a time range** → find candidates with
  `search --contributor me --after <lower-bound>`, then pipe their IDs to
  `page history - --actor me --since ...` or `--from ... --to ...` (see
  [searching-cql.md](references/searching-cql.md)).
- User wants to **watch / unwatch** a page, or check if they watch it →
  `page watch` / `page unwatch` / `page watch-status`.
- User wants the **comments** on a page → `comment list`; to post one →
  `comment add`; to edit or delete one → `comment update` / `comment delete`
  (see [comments.md](references/comments.md)).
- User asks **who they are** / which Confluence account is in use → `whoami`.
- User wants files on a page → `attachment list` / `attachment download`; to
  put a file on a page → `attachment upload`; to replace one → `attachment
  update`; to remove one → `attachment delete` (see
  [attachments.md](references/attachments.md)).
- User wants to tag / categorise a page → `label list` / `label add` /
  `label remove`.
- A command fails → read the JSON error on stderr and follow `next_steps`
  (see [errors-and-exit-codes.md](references/errors-and-exit-codes.md)).
- Nothing is configured yet → [getting-started.md](references/getting-started.md).

## Commands

```
confluence-cli page get <id|url>          # fetch + render a page body (-o writes body to a file; --status trashed reads the trash copy)
confluence-cli page children <id|url>     # direct child pages
confluence-cli page descendants <id|url>  # all descendant pages
confluence-cli page create                # create a page (--space --title)
confluence-cli page update <id|url>       # edit a page's title / body
confluence-cli page delete <id|url>...    # trash one or more pages (needs --yes)
confluence-cli page move <id|url>         # reparent / move to another space
confluence-cli page copy <id|url>         # shallow-copy a page
confluence-cli page history <id|url>...   # list/filter versions; '-' reads page refs from stdin
confluence-cli page restore <id|url>      # restore an old version (--version N)
confluence-cli page watch <id|url>        # subscribe to page notifications
confluence-cli page unwatch <id|url>      # unsubscribe
confluence-cli page watch-status <id|url> # check subscription status
confluence-cli search [cql]               # CQL search, or use --text/--author/...
confluence-cli space list                 # list spaces
confluence-cli space get <key>            # one space
confluence-cli comment list <id|url>      # page comments
confluence-cli comment add <id|url>       # post a comment (--dry-run previews)
confluence-cli comment update <id|url>    # edit a comment's body
confluence-cli comment delete <id|url>... # delete one or more comments (needs --yes)
confluence-cli attachment list <id|url>   # page attachments
confluence-cli attachment download <id>   # download an attachment
confluence-cli attachment upload <id|url> # attach a file (--file)
confluence-cli attachment update <id>     # replace an attachment's content
confluence-cli attachment delete <id>     # delete an attachment (needs --yes)
confluence-cli label list <id|url>        # labels on a page
confluence-cli label add <id|url> <l>...  # add labels to a page
confluence-cli label remove <id|url> <l>  # remove a label from a page
confluence-cli user search                # find users (--query); resolves --author/--contributor IDs
confluence-cli user get <selector>        # one user by accountId / username / key
confluence-cli user me                    # the current user (alias: current; same as whoami)
confluence-cli config init|show           # configuration
confluence-cli config get-contexts|use-context|delete-context|path  # named contexts
confluence-cli auth status                # credential check
confluence-cli auth reuse                 # adopt a login already verified for this service (--from-context, --from-scheme, --dry-run)
confluence-cli whoami                      # the user the credentials act as
confluence-cli doctor                     # diagnose setup + connectivity
confluence-cli skill install|status|path|show|uninstall  # manage the companion Skill
```

## Reading efficiently — do not slurp whole pages

`page get` defaults to the full body. For anything but a short page, read in
stages so you spend the least context:

1. `page get <id> --scope outline` — see the section headings and their IDs.
2. `page get <id> --scope section --section <sec-N>` — read just the section
   you need.
3. `page get <id> --scope keyword --keyword "<term>"` — when you only have a
   fuzzy term, get matching blocks plus their heading.

Only fall back to `--scope full` when the whole page is genuinely needed. When
you *do* need the full body but not in your context (e.g. to save or post-process
it), use `page get <id> -o <file>`: the body is written to the file and stdout
carries only metadata (`id`, `title`, `output_path`, `bytes`).
[reading-pages.md](references/reading-pages.md) has the full decision tree.

For edits, fetch the full raw storage body and its version before preparing a
replacement; a section or rendered summary is not a safe editing source. Keep
human prose and unrelated rich content intact. Follow
[writing-pages.md](references/writing-pages.md#update) for versioned updates.

Use the user's existing authorization for the requested change. Preparing a
draft or running `--dry-run` does not require another approval; preserve the
specific human-comment gate below. When `auth reuse` adopted a login for the
context, writes are made as its `account`: confirm that account with the user
before the first write there. Report the answer or completed change with
the relevant page link and supporting section/version. State limited search or
history coverage plainly; do not present a partial result as exhaustive.

## Large result sets

`search`, `page children/descendants`, `page history`, `comment list`,
`attachment list`, `label list` and `user search` return a `{items, next,
has_more}` envelope (Cloud `user search` paginates too — it is no longer capped
at the first page). By default they return one page; when `has_more` is true,
pass `--cursor` with the `next` value to read the following page. Use `--all` to
fetch every page when exhaustive coverage is needed (it resumes from `--cursor`
when both are set), or `--limit N` to size each request. For very large outputs
use `--format ndjson` (one JSON object per line, items only). When more results
remain, read `next` from the stderr `_notice.pagination` object and pass it as
`--cursor`; `has_more` is true there. This notice survives field projection and
empty filtered pages. Final pages and completed `--all` results emit no
pagination notice. Other notices may also appear on stderr, so select the
`_notice.pagination` object rather than treating every stderr line as a cursor.

Batch `page history` queries require `--since` or `--from`. Filter by the
authenticated user with `--actor me`; use `--to` for an optional exclusive
upper bound after `--from`. `--since` cannot be combined with `--from` or
`--to`, and `--to` requires `--from`; a rejected window exits 2 with
`BAD_TIME_RANGE` and names the rule. Time-bounded queries read newest-first and
stop after crossing the lower bound; an actor-only single-page filter may traverse
the full history. Data Center automatically falls back to versioned historical
content when its version-list endpoint is unavailable. If one page in a batch
is inaccessible, successful versions remain on stdout, stderr identifies it
with `HISTORY_SOURCE_FAILED`, and the command returns
`BATCH_PARTIAL_FAILURE`; treat the result as incomplete. `--cursor` is limited
to a direct single-page query. See
[searching-cql.md](references/searching-cql.md) for the exact candidate-search
workflow and its CQL limitation.

## Batch deletes

`page delete` and `comment delete` take several IDs at once, or a single `-` to
read newline-separated IDs from stdin — handy for pruning search results:

```
confluence-cli search --text obsolete --format json | jq -r '.items[].id' \
  | confluence-cli page delete - --yes
```

A single ID behaves as before; with more than one, output is an `{items,
has_more}` aggregate with a per-item `ok`/`error`, every item runs even if some
fail, and the exit code is non-zero on any failure. `--yes` / `--dry-run` apply
to the whole batch.

## Agent-facing conventions

- **Skill handshake — set `CONFLUENCE_CLI_SKILL=1.11.12`.** Once you have
  loaded this Skill, export that exact value in the environment used to run the
  CLI. The CLI compares it with the embedded Skill version and emits a
  structured stderr notice when the Skill is missing, old, or uses the legacy
  unversioned handshake. `confluence-cli skill status` reports loaded,
  installed, and embedded versions. To suppress the notice without loading the
  Skill, set `CONFLUENCE_CLI_NO_SKILL_HINT=1`.
- **Update notices on stderr.** When a newer release exists, commands print a
  one-line `{"_notice":{"update":{…}}}` to **stderr** (never stdout, so parsing
  the data is unaffected). Follow every `next_steps` entry: upgrade the CLI,
  run `confluence-cli skill install`, then reload the agent context. `doctor`
  reports CLI and Skill status too. Silence update notices with
  `CONFLUENCE_CLI_NO_UPDATE_NOTIFIER=1`.
- **Forgiving flags.** camelCase/snake_case flag names (`--spaceKey`) and a flag
  stuck to its value (`--limit100`) are auto-corrected to the canonical form when
  it is a real flag; each fix is echoed as a `{"_notice":{"corrections":[…]}}`
  line on stderr. Prefer the canonical `--kebab-case value` form regardless.

## Replying to people, not to bots

A reply is posted under the user's name. Help them decide what to say to the
person who asked by preparing the relevant facts and a draft.

- **Classify the writer first** — a body starting with the `[AI]` attribution
  link (`[[AI]](https://angelmsger.github.io/confluence-cli/) ` in default
  Markdown output) means a machine wrote it; `version.by` names who did.
  Confluence comments carry no bot flag, so anything you cannot recognize as
  automation (including quoted `[AI]` links) is a person.
- **For a human-authored comment:** state the reason once per session, then go one
  comment at a time — quote what they asked, show your reasoning, and hand over a
  labeled *draft* for the user to approve or rewrite. One approval covers one
  comment. If the user knowingly asks for bulk replies anyway, comply and keep the
  `[AI]` marker on every agent-written reply (still omitting it on any reply the
  user wrote or rewrote).
- **Bot or agent counterparts** do not need the per-comment gate — use existing
  authorization to reply and keep attribution.

Full protocol: [replying-to-people.md](references/replying-to-people.md).

## AI attribution (agent writes)

Mark content you author with plain-ASCII `[AI]` (never an emoji — some Data
Center databases can't store 4-byte characters). For existing pages, identify
the AI-edited sections and preserve the human's content; do not label their
whole page as AI-generated. A title-only update keeps the body unchanged.
Human-authored text, including a reply the user writes or rewrites, is posted
verbatim without an AI marker; approving an agent draft keeps attribution. Keep
or replace attribution once per page/comment. The CLI does not add attribution
automatically.

- **Pages** — for a wholly agent-written page, add a top attribution banner (Info macro for storage, blockquote
  for markdown, or wiki link syntax for wiki) composed naturally in the page's
  language (not fixed copy). Link the leading `[AI]` marker to the active host
  coding agent's official homepage when known (fall back to plain `[AI]` when
  unknown), and keep `confluence-cli` linked to
  `https://angelmsger.github.io/confluence-cli/`. On a human-authored page, place attribution within the section you changed and preserve existing authorship. See
  [writing-pages.md](references/writing-pages.md).
- **Comments** — prefix inline on the opening line (not on a separate line)
  with a clickable **`[AI]`** tag linking to
  `https://angelmsger.github.io/confluence-cli/`. Comment bodies are storage
  XHTML by default, so use `<a href="https://angelmsger.github.io/confluence-cli/">[AI]</a> `
  (**not** `[AI](url)`), or `[\[AI\]|https://angelmsger.github.io/confluence-cli/] `
  for wiki. See [comments.md](references/comments.md).

## Configuration & credentials (agents)

The user has normally already configured `confluence-cli`. **Reuse their existing
config and credentials** from `~/.angelmsger/confluence/config.yaml` + the OS keychain
— do not run `config init` to create a fresh setup, and never pass `--pretty` (a
human-only flag for the interactive TUI / colorized JSON; it errors without a TTY and
agents never need it).

If a failure has code `CREDENTIAL_STORE_INACCESSIBLE` or
`CREDENTIAL_NOT_VISIBLE_OR_MISSING`, or its `recovery.scope` is `host`, **request
elevated permissions / re-run the same command with access to the user's real
environment, then retry once — do not re-initialize config inside the sandbox.** Never launch
interactive `config init` / `auth login` yourself (no TTY → they fail fast, and
historically could hang); if credentials are truly missing, ask the user to run
`config init` in their own terminal or to export `CONFLUENCE_*` env vars. See
[getting-started.md](references/getting-started.md).

## Global flags

`--format json|table|ndjson` · `--fields a,b.c` (project fields) ·
`--base-url` · `--flavor cloud|datacenter` · `--config <dir>` ·
`--use-context <name>` (pick a named server) · `--verbose`

## Team service presets and authentication

- Inspect existing configuration and reuse it. `config set-context <name>` is the
  offline installer entrypoint; it accepts `--base-url`, `--auth-scheme`,
  `--credential-url`, `--activate`, `--overwrite`, and `--dry-run`, plus `--flavor`.
- `CONFLUENCE_AUTH_SCHEME` and `CONFLUENCE_CREDENTIAL_URL` complement the existing
  service variables. Presets never copy a personal username or secret from the
  environment. Conflicts preserve existing values unless explicitly overwritten.
- Run `auth guide` to obtain the current instance's credential page, its source,
  navigation steps, and limitations. Links are hints, not evidence of server
  capabilities. Follow the returned product-specific instructions; do not invent
  a token URL or assume ingestion credentials authorize queries.
- Once a service is preset, direct the member to `auth login` in their terminal
  to save their verified personal identity and secret. Do not ask for secrets in
  chat. In non-interactive environments use transient credential variables.
- Preserve host-keychain recovery for inaccessible credentials. A server/context
  mismatch requires selecting or creating a matching context; a partial login
  write error identifies what was stored and provides recovery steps.

See [team setup](references/team-setup.md) for the output fields, conflict
semantics, credential URL overrides, and failure recovery.


## Reuse existing authentication

A context without a working login can adopt one already verified for the same
service: another context's, or a password, API token or personal access token
stored for the service (Cloud accepts only basic). Workspace tools apply this
during setup. Elsewhere the CLI lists `auth reuse` ahead of any sign-in step,
including after an HTTP 401, and its result names the next step and the login it
used (`scheme`, `username`, `account`). A working login is never replaced
automatically; `--from-context` and `--from-scheme` select one explicitly. See
[reuse and ambiguity recovery](references/getting-started.md#reuse-existing-authentication).
