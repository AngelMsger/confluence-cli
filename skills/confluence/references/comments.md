# Comments

## Reading comments

```bash
confluence-cli comment list <id|url>
confluence-cli comment list <id|url> --all --as text
```

Returns each footer comment with `id`, `page_id`, `parent_id` (set on replies),
`url`, `version` and a rendered `body`. Paginates like other list commands —
`--all` for every page, `--limit N` to size requests.

## Posting a comment

`comment add` writes to Confluence. Before calling it, make sure the user
actually asked to post a comment — do not post speculatively. When you are
**replying to a comment a person wrote**, that is not just a write: the answer goes
out under the user's name to someone expecting a colleague's reply. Draft it, show
them the question and your reasoning, and post only after they approve that specific
reply — see [replying-to-people.md](replying-to-people.md). For page writes
(create / update / delete / move / copy) see [writing-pages.md](writing-pages.md).

```bash
# inline body
confluence-cli comment add 12345 --body '<p><a href="https://angelmsger.github.io/confluence-cli/">[AI]</a> Reviewed — looks good.</p>'

# body from a file, or from stdin with '-'
confluence-cli comment add 12345 --body-file ./review.xml
echo '<p><a href="https://angelmsger.github.io/confluence-cli/">[AI]</a> Looks good.</p>' | confluence-cli comment add 12345 --body-file -

# reply to an existing comment
confluence-cli comment add 12345 --parent <comment-id> --body '<p><a href="https://angelmsger.github.io/confluence-cli/">[AI]</a> Agreed.</p>'

# preview the prepared reply, including the parent and body
confluence-cli comment add 12345 --parent <comment-id> --body-file ./reply.xml --dry-run
```

Check who wrote `<comment-id>` before replying: a body starting with
`[[AI]](https://angelmsger.github.io/confluence-cli/) ` in default Markdown
output (don't classify from `--as text`, which strips quote formatting) means a
machine wrote it, `version.by` names the writer, and anything you cannot
classify as automation is a person. See
[replying-to-people.md](replying-to-people.md).

Flags:

| Flag | Meaning |
|------|---------|
| `--body` | comment text given inline |
| `--body-file` | read the body from a file (`-` = stdin) |
| `--parent` | parent comment ID — makes this a threaded reply |
| `--body-format` | `storage` (XHTML, default) or `wiki` (wiki markup) |
| `--dry-run` | preview the POST without publishing, including in read-only mode |

On success the created comment is returned as JSON. The command writes the
comment exactly once — it is never retried automatically. If the response is
lost or cannot be decoded, list comments to check whether it was posted before
trying again. For multiline or XHTML bodies, prefer a file containing the exact
prepared text and the appropriate storage or wiki markup.

### AI attribution (agent writes)

When you post a comment **on the user's behalf as an AI agent**, prefix it
inline on the opening line (not on a separate line) with a clickable **`[AI]`**
tag linking back to `confluence-cli`. Comment bodies are **storage XHTML by
default** (there is no markdown body-format for comments), so use an `<a>`
anchor — a `[AI](url)` markdown link would render as literal text. In XHTML the
square brackets are plain text, so put them straight inside the anchor:

```bash
confluence-cli comment add 12345 \
  --body '<p><a href="https://angelmsger.github.io/confluence-cli/">[AI]</a> The rollout checks passed.</p>'
```

With `--body-format wiki`, prefix inline with
`[\[AI\]|https://angelmsger.github.io/confluence-cli/] ` (the `\[` / `\]` escape
the literal brackets in the link alias). Write the rest of the comment in the
user's language; keep the `[AI]` label and the `confluence-cli` URL constant.
(Page banners link `[AI]` to the host coding agent's homepage instead — see
[writing-pages.md](writing-pages.md).)

## Editing and deleting a comment

`comment update` / `comment delete` take the **comment** ID (the `id` from
`comment list`), not the page ID.

```bash
# replace a comment's body (keep the AI prefix on agent-written edits; omit on human-written text)
confluence-cli comment update <comment-id> --body '<p><a href="https://angelmsger.github.io/confluence-cli/">[AI]</a> Revised: looks good now.</p>'
echo '<p><a href="https://angelmsger.github.io/confluence-cli/">[AI]</a> Revised.</p>' | confluence-cli comment update <comment-id> --body-file -

# delete a comment (requires --yes, or an interactive confirmation)
confluence-cli comment delete <comment-id> --yes
confluence-cli comment delete <id-1> <id-2> --yes   # batch: several at once
```

`comment delete` accepts several IDs, or a single `-` to read newline-separated
IDs from stdin. With more than one it returns an `{items, has_more}` aggregate
with a per-comment `ok`/`error`, deletes every one even if some fail, and exits
non-zero on any failure.

`update` bumps the comment to a new version; pass `--version N` to assert the
version you last read. Both commands accept `--dry-run` to preview the request.
Only edit or delete a comment when the user explicitly asked for it.
