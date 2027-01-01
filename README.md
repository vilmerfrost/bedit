# bedit 1.3.0

Create files, edit text, lines or declarations, and rename, move and re-parameterize code across a repository. One binary, as a command line
tool and as an MCP server. Pure Blood `0.0.28`; no Python. macOS (arm64) and Linux (x86_64).

```sh
bedit create docs/notes.md --mkdir --content '# Notes'
bedit replace src/app.ts --symbol Store.save --old 'return null' --new 'return row'
bedit lines notes.md --insert-after 12 --new 'one more line'
bedit batch edits.json --dry-run
bedit rename-symbol loadUser fetchUser --dry-run
```

- **A miss tells you what to fix.** It prints the closest lines and how they differ, so the second try works.
- **`--symbol` replaces context.** The search stays inside one function, class, struct or method.
- **All or nothing.** A batch is checked in full before the first write. On a write error, rollback restores every unmodified file and reports `not_restored` (preserving displaced originals in `.bedit-*.tmp`) if an external writer or permission fault intervenes.
- **No lost work.** A file that changed after it was read is not overwritten.
- **Doubt is a refusal.** A place that may mean something else stops a rename and is listed. It is never changed in silence.
- **Secrets are off limits**, for reading and for writing.

## Install

Needs [Blood](https://github.com/anomalyco/blood) `0.0.28` and `clang` (on Linux also `lld`).

```sh
git clone https://github.com/vilmerfrost/bedit && cd bedit
blood build --release -o ./bedit
./bedit torture-check --all
```

As an MCP server, for example in Claude Code:

```sh
claude mcp add bedit -- /path/to/bedit mcp --root /path/to/repo
```

The 14 tools are `bedit_create`, `bedit_replace`, `bedit_lines`, `bedit_symbol`, `bedit_batch`, `bedit_undo`,
`bedit_add_import`, `bedit_remove_import`, `bedit_rename_symbol`, `bedit_propagate_param`, `bedit_move_block`,
`bedit_edit_table_cell`, `bedit_split_string` and `bedit_scratch`. The last eight take the flags of their commands as
fields, with `_` in place of `-`.
Send one JSON-RPC message per line. Blank lines and notifications have no reply.
Duplicate JSON keys anywhere in a request are rejected with error `-32600` before execution.
If `tools/call` lacks a known tool in `params.name` or passes non-object `params.arguments`, the server returns error `-32602` with the request ID.

All tools accept an optional `root` string for one call. Relative roots start at the server's first root.
With no startup `--root`, any existing unfenced directory is available. With `--root`, choose that directory,
a folder inside it, a registered linked Git worktree, or a subfolder of that worktree. Two checkouts of a bare
repository can select each other. The worktree and Git's registration must
point to each other. A copied `.git` file is insufficient. A selected root disallows symlinks and `..` in file paths.
For a batch, put `root` beside `edits`. Omitting `root` keeps the server's original scope.

## create

`bedit create FILE (--content TEXT | --stdin) [--mkdir] [--overwrite] [--repo DIR] [--dry-run] [--json]`

Write UTF-8 exactly as supplied, including empty text and line endings. NUL bytes and input over 32 MiB
are refused. Use `--repo` or `--root` to set the base. Missing folders require `--mkdir`. A dry run creates
nothing. An existing file requires `--overwrite`. In a batch use `op: "create"` with the same fields. A create must be the only edit of that path.

```sh
printf 'hello\n' | bedit create docs/hello.txt --stdin --mkdir --repo .
```

This MCP call selects a worktree for one operation.

```json
{"name":"bedit_create","arguments":{"root":"../worktree","file":"docs/hello.txt","content":"hello\n","mkdir":true}}
```

Only `file` and `content` are required. The booleans `mkdir`, `overwrite` and `dry_run` default to false.
The MCP limit of 32 MiB applies to the whole encoded request line. The server releases request buffers over
64 KiB after the call.

## replace

`bedit replace FILE --old TEXT --new TEXT`

By default the old text must occur once. On ambiguity, `bedit` lists up to 12 line numbers, previews up to four distinct matching lines
and writes nothing. Pick one with
`--line N`, narrow the search with `--symbol NAME`, or take them all with `--all`. Use `--expected-matches N` (`expected_matches` in JSON) to require and replace exactly N non-overlapping occurrences. N must be positive. With this guard, `line` requires `symbol` and picks the declaration.
A miss shows differences around the first mismatched byte, even on long lines. A note explains missing line endings
or extra blank lines when there is no visible difference.

```
$ bedit replace a.c --old 'int g(void) {
    return 1;' --new '...'
bedit: a.c: the old text is not in the file
  closest: lines 4-5, 100% alike, only white space differs
  5 file: "\treturn 1;"
  5 old:  "    return 1;"
```

`--symbol` takes a name or `Outer.inner` (`Outer::inner` works too). It reads `.blood`, `.py`, `.ts`, `.tsx`, `.js`,
`.pyi`, `.mts`, `.cts`, `.jsx`, `.mjs`, `.cjs`, `.go`, `.rs`, `.c`, `.h`, `.sh`, `.bash` and `.zsh`. Brackets and names inside strings, comments,
regular expressions, templates and here-documents do not count. Decorators, attributes and comments above a declaration
are outside its default range. When several symbols share a name, the error lists them. When the brackets of a file do not add up,
`--symbol` refuses instead of guessing. In C, only the first branch of an `#if` is read, or the `#else` of an `#if 0`.
TypeScript methods, arrow functions and typed properties accept generic types such as `Map<string, Set<number>>`.
For an object member such as `load: <T, U>(x: T): Record<T, U> => { ... }`, `--symbol api.load` includes the
whole body. A comparison such as `a < b` in the body keeps the next member outside the range.
A missing symbol shows similar names or a sample of up to 12 visible declarations and the number omitted.
A Rust file can start with `const`.

Extensionless scripts with a Python shebang such as `#!/usr/bin/env python3` accept `Class.method`.
For Blood `test "reads lines"`, use `--symbol 'reads lines'` or `--symbol 'test "reads lines"'`.
`--symbol 'run:signature'` targets a Blood function header through its `needs`, `fails` and `from` clauses.
The body stays in place. Use `replace` for a substring or `replace-symbol` for the whole header.
For Jest and Vitest, name a literal `describe`, `it` or `test` title. Qualify nested titles as `suite.case`.

## Whole declarations

```sh
bedit replace-symbol app.go --symbol run --new 'func run() { start() }'
bedit before-symbol app.go --symbol run --new 'func start() {}'
bedit append-to-symbol app.go --symbol run --new '    finish()'
bedit after-symbol app.go --symbol run --new 'func stop() {}'
bedit delete-symbol app.go --symbol stop
```

These commands use the languages and symbol lookup rules above. Use `--line N` to choose among
matches. Supply a complete declaration with its indentation. For replacement or insertion, choose
one of `--new TEXT`, `--new-file PATH` and `--stdin`. Empty replacement text is refused. Deleting a declaration
on its own lines removes those lines. On shared lines the edit stays at the declaration boundary.
A separate decorator or attribute above the declaration stays in place. Check the preview for
decorators, punctuation between members and any required indentation.

`before-symbol` inserts above adjacent standalone comments and single-line decorators or attributes.
`after-symbol` adds a sibling. `append-to-symbol` adds indented code inside the closing brace or after the last
line of a Python suite. Use a multiline suite for Python. `replace-symbol` leaves leading comments in place
unless you pass `--include-doc-comment`. This includes contiguous standalone `//` lines, Python or shell
`#` lines except shebangs, and `/** ... */` documentation blocks in languages with block comments.
A blank line or separate attribute stops replacement of leading docs. Interior docstrings are part of the body.

`bedit symbol FILE --symbol NAME` defaults to `replace-symbol`. Pass `--op` with any of the five operation names
to select another. MCP uses `bedit_symbol` with required `file`, `symbol`, `op` and inline `new` except for delete.
Only `replace-symbol` accepts `include_doc_comment` (default `false`). The same fields work inside `bedit_batch`.

## Rename

```sh
bedit rename retry retryOnce src/api.ts src/app.ts --dry-run --json
bedit rename retry retryOnce src/api.ts src/app.ts
```

Name every target explicitly. Each must be a supported source file with at least one match.
Use ASCII identifiers that start with a letter or underscore and contain only letters, digits
and underscores. The language tokenizer skips masked comments and strings and leaves longer names
such as `retryCount` intact. A match can be a reference alone. Multiple recognized definitions
of the old name across targets give `symbol_ambiguous`. An existing destination token gives
`rename_collision`. Either failure stops the entire batch.

For a whole repository use [rename-symbol](#rename-symbol). `rename` is a lexical edit of the files that you name. It can change unrelated names in different scopes and leave references in
masked regions such as string interpolation unchanged. It does not resolve imports, check keywords
or type-check the result. Review the diff. To guard multiple files, pass each current digest back
as `sha256` in a batch. For example, the same edits over MCP use the existing tool.

```json
{"name":"bedit_batch","arguments":{"dry_run":true,"edits":[
  {"file":"src/api.ts","op":"rename","old":"retry","new":"retryOnce"},
  {"file":"src/app.ts","op":"rename","old":"retry","new":"retryOnce"}
]}}
```

## rename-symbol

```sh
bedit rename-symbol loadUser fetchUser --dry-run
bedit rename-symbol Store.save persist --paths src --glob '*.py' --risky skip
```

Rename a function, type or constant in its declaration and in every file of its language that uses it, in one
transaction. The command needs no list of files. Code inside f-strings and templates counts. Strings, comments, longer
names, object keys, enum members and keyword arguments stay as they are. `{ old }` becomes `{ old: new }` where it stands for a
field, also in `export const a = { old }` and `export default { old }`. The list in `export { old }` takes the new name.

No type checker runs, so some places are uncertain:

| Place | Example |
|---|---|
| A local variable or parameter of the same name, and all uses in its scope | `def f(load): load(1)` |
| A function behind a dot that does not name its module | `other.load()` |
| A method on an object whose type the file does not show | `d.get(1)` for `Repo.get` |
| A string that holds exactly the name | `HOOKS = {"load": 1}` |
| Text between JSX tags | `<b>Card</b>` |
| A use outside `--paths` or `--glob` | |

The type of an object is known from an annotation, a constructor call, the class around it or the name of the type.
Uncertain places refuse the write and are listed with file and line. `--dry-run` shows them beside the diff. Then narrow the
scope or choose `--risky`:

| `--risky` | Effect |
|---|---|
| `refuse` | The default. Any uncertain place stops the edit |
| `skip` | Change the certain places and report the others |
| `members` | Also change calls on objects of unknown type. Refuse the rest |
| `rename` | Change every place in the table |

Mentions in comments, prose and other languages are notes and never stop an edit. `--include-comments` renames
whole words in comments too. Several declarations of one name, a new name that is taken and a keyword are refused.

Every file that Git does not ignore is searched on each call. If there is a shared index (`snapshot.bidx`, written by
`bbrain index` to `blood-index/v1` in the common Git directory, or named with `--index-dir`), its facts replace the
extraction for each file whose hash still agrees. An old snapshot therefore hides nothing.

## propagate-param

```sh
bedit propagate-param load --add 'limit: int' --value 10 --dry-run
bedit propagate-param load --rename limit --to max_rows
```

`--add` puts a parameter into the declaration and `--value` into each call, at `--position N` or at the end. Without
`--value` the new parameter needs a default. Python calls that name their arguments get
`name=value`. `--rename` and `--to` change the parameter, its uses in the body and the keyword arguments of Python calls.
Other functions in the file may use the same name. Python defaults such as `limit=limit` keep the outer name.
Calls are found as in `rename-symbol`, with the same `--paths`, `--glob` and `--risky`. A call that spreads its
arguments and a function that is passed on without a call are uncertain too.

## move-block

```sh
bedit move-block app.py --symbol helper --to util.py --at-end
bedit move-block notes.md --start 4 --end 9 --after-line 20
```

Move lines or a declaration with its documentation and decorators, within a file or to another one, in one
transaction. Name the place with one of `--before-line`, `--after-line`, `--before-symbol`, `--after-symbol` and
`--at-end`. `--create` makes the target file, with `--mkdir` its folders too. Imports and callers are not updated.

## Imports

```sh
bedit add-import app.py --module os.path --names 'join, split as cut'
bedit add-import app.ts --module ./api --names load --default Api
bedit add-import package.blood --module csv --source .Blood --caps .Fs
bedit remove-import app.py --module os.path --names join
```

Names join an existing import of the module, in its style. An import that is there already is no change, and so is
removing one that is not. A name that already means something else in the file is refused. `remove-import` refuses
while the name is still used, unless you pass `--risky skip`. JavaScript also takes `--alias` for `import * as` and `--type-only`.
In `package.blood` the command edits the `Dep` list, also when the package stands on one line. A name may hold dashes, as in `my-lib`. A `deps`
field that is not a complete list is refused. Run `blood pkg update` after it.

## edit-table-cell

```sh
bedit edit-table-cell README.md --table Limits --row timeout --column Default --new '30 s'
```

Change one cell of a Markdown table and no other byte. `--table`, `--row` and `--column` take a number from 1 or a
text: the heading above the table, the first cell of the row and the name of the column. Write `=3` for the text `3`.
Padding keeps an aligned table aligned while the text fits. Pipes in the text are escaped. `--old` guards the old text.

## split-string

`bedit split-string src/help.blood --line 12 --width 100` splits one long literal in Blood, Python, JavaScript or
TypeScript at spaces and line ends, never inside an escape or a character. The new source is read back, and the edit is
refused unless the parts hold the same bytes. Strings that hold code, such as f-strings with fields, are refused.

## Mirrors and claims

`--mirror FILE` makes the same change in a second file that shares the text, such as `CLAUDE.md` beside `AGENTS.md`. If the text
is not there exactly once, neither file changes. `--mirror-check FILE` only reports the difference. Both work with
`replace`, `lines`, the symbol commands, the import commands, `edit-table-cell` and `split-string`.

When another checkout holds a changed file through `bdiff-live claim --hold`, the answer has a `claim_overlap` note.
The edit still happens: a claim is advice.

## scratch

```sh
bedit scratch create plan.md --content '# Plan' --ttl 2h --json
bedit scratch list
bedit scratch move --handle scr-0123456789abcdef --to docs/plan.md
bedit scratch delete --handle scr-0123456789abcdef
bedit scratch clean
```

Scratch files stand in `.bedit-scratch` in the root, or in `--scratch-dir`. Relative paths in `--scratch-dir` and `--to` start
at the working directory, or at `--root`, as in `create`. The folder ignores itself in Git. Each file belongs to
a handle, a `bsafe.handle` envelope with `handle_id`, `sha256`, `path_hash` and `expires_epoch_ms`. The time to live is 24 hours, or `--ttl`
from `1ms` to `30d`.

`move` and `delete` need the handle, and the file must still be the one that the handle was made for. `move` stays in the
root and refuses links, secrets and, without `--overwrite`, existing files. `clean` removes only files whose handle has expired and
still agrees. A file without a handle is never touched.

## lines

`bedit lines FILE`, with one of `--start N [--end M]`, `--insert-after N` or `--insert-before N`, and one of `--new TEXT`,
`--new-file PATH`, `--stdin` or `--delete`.

Lines count from 1 and `--end` is inclusive. With only `--start`, replace one line. `--insert-after 0` is the top.
Line replacement terminates the slice when the original ended in a newline. At an unterminated EOF, a
replacement or append ends with a newline only if supplied. Appending there first adds the separator, unless another
edit of the batch ends or removes that line already.
Inserting into an empty file adds a newline. An empty replacement of a terminated line leaves a blank line.
Use `--delete` to remove the line. It cannot be combined with any text input. MCP uses `start`, `end`,
`insert_before`, `insert_after`, `delete` and inline `new`. Batch insertion uses the fields below.

## batch

`bedit batch SPEC.json`, or `bedit batch -` for standard input.

```json
[
  {"file": "docs/changes.md", "op": "create", "content": "Retry policy\n", "mkdir": true},
  {"file": "src/a.ts", "op": "replace", "symbol": "load", "old": "retry(1)", "new": "retry(3)"},
  {"file": "src/a.ts", "op": "insert", "start": 1, "new": "import { retry } from './retry'"},
  {"file": "README.md", "op": "lines", "start": 4, "end": 6, "new": "One line for three."},
  {"file": "old.txt", "op": "delete", "start": 1, "end": 2, "sha256": "9f86d081884c"}
]
```

| `op` | Fields besides `file` and optional `expected_sha256` or `sha256` |
|---|---|
| `create` | `content`, optional `mkdir` and `overwrite` |
| `replace` | `old`, `new`, optional `expected_matches`, `all`, `line` or `symbol` |
| `replace-symbol` | `symbol`, `new`, optional `line` and `include_doc_comment` |
| `before-symbol`, `after-symbol`, `append-to-symbol` | `symbol`, `new` and optional `line` |
| `delete-symbol` | `symbol` and optional `line` |
| `rename` | `old` and `new` identifiers, one edit per target file |
| `lines` | `start`, `end`, `new` |
| `add-import` | `module`, optional `names`, `alias`, `default`, `type_only`, `source`, `caps` and `allow_ffi` |
| `remove-import` | `module`, optional `names`, `all` and `risky` |
| `edit-table-cell` | `row`, `column`, `new`, optional `table` and `old` |
| `split-string` | `line` and optional `width` |
| `insert` | `new`, and `start` (before that line) or `end` (after that line, 0 for the top) |
| `delete` | `start` and `end`, or `old` with `expected_matches`, `all`, `line` or `symbol` |

Every edit refers to the files as they are before the batch, so line numbers do not shift. Two edits of the same text are an
error. Unknown fields are an error. Edits are numbered from 0. A write failure names the first edit for the
affected file, even when its path was normalized. Validation failures are reported together with `ok_indices` and `failed_indices`
plus exact reasons and nearest-match snippets so every broken entry can be fixed in one pass.

Pass `--partial` (or `--continue-on-error`) on the command line, or `"partial": true` to `bedit_batch` over MCP, to opt into
best-effort partial application. Valid non-overlapping edits are committed atomically while failed edits are skipped without
corrupting files. Both CLI and JSON output report per-edit status (`applied` vs `failed` with index, file, reason and closest
match) alongside `retry_spec`, an array containing only the failed edit objects ready to fix and re-run without re-applying
already-applied edits. A partial JSON receipt with applied files can also be reversed with `bedit undo`.

In batch and MCP, omit unused fields. If supplied, `line` starts at 1, `symbol` must be nonempty and `sha256`
must contain 12 to 64 hex digits. Do not combine `all: true` with `line`. No operation accepts NUL in new text.

## Edit options

Use `--name=value` for values that start with `--` or equal `-h`. For example, `--new=--dry-run` inserts the
literal text `--dry-run`. Writing `--new --dry-run` instead exits 2 and leaves the file alone.
Only `mcp` accepts multiple `--root` options. MCP accepts inline text, with no stdin or file-input flags.
Pass `dry_run`, `show_whitespace`, `check_syntax` and `outline` at the call level, alongside `root` and, for batches, `edits`.

| Option | Meaning |
|---|---|
| `--partial`, `--continue-on-error` | For `batch`, apply valid non-overlapping edits, skip failed edits without corrupting files, report per-edit status and emit `retry_spec` for failed entries only. MCP uses `partial: true` on `bedit_batch`. |
| `--dry-run` | Shows a unified diff, current and proposed SHA-256 prefixes, and totals. Writes nothing. |
| `--expected-sha256 HASH` | Require an existing file and its full 64-digit SHA-256. Use `expected_sha256` per target in JSON. Do not mix with the prefix guard. |
| `--show-whitespace` | Show changed spaces as ·, tabs as → and CR as ␍. Display only. |
| `--outline` | Include recognized original declarations touched by a change. |
| `--check-syntax` | Parse JSON and check quote and bracket balance in TOML and recognized code. Extensions ignore case. Skip unrecognized formats such as Markdown and plain text. |
| `--check-sha256 HASH` | For single-file edits of existing files, require a version by 12 to 64 hex digits. Use `sha256` for existing-file edits in a batch or MCP. |
| `--mirror FILE`, `--mirror-check FILE` | Make the same change in a second file, or only report where it differs. |
| `--root DIR` | The folder to stay in. Relative paths then start there. CLI paths start at the working directory inside the enclosing repository. MCP paths start at its root. |
| `--json` | Answers and errors as one JSON object on standard output. |
| `--help` | Flags and examples of the command. |

Use the **current** prefix from a dry run with `--check-sha256` or `sha256` to apply the edit to that version.
JSON dry runs return the full current digest as `current_sha256` for existing files. The `sha256` field always
describes the result. A new file has an empty pre-image digest.

The syntax check treats apostrophes inside words in JSX and TSX as text. Backslashes in single-quoted
TOML literals stay literal. Only JSON gets a full parse. In default atomic mode, a failed `--check-syntax`
check on any supported file aborts the entire batch and leaves all files untouched, including edits to prose;
with `--partial` (or MCP `partial: true`), valid edits on other files are committed while syntactically
invalid entries fail and are returned in `retry_spec`.

## Receipts and undo

```sh
bedit batch edits.json --json > receipt.json
bedit undo receipt.json --dry-run
bedit undo receipt.json
```

Save only successful, applied receipts. Keep them private and use only receipts you trust. They contain absolute
roots, diff text and the removed bytes in hexadecimal. No history directory is needed. The CLI accepts a receipt
file or `-` for stdin up to 256 MiB. MCP returns human-readable `content` and a JSON object in `structuredContent`.
Pass that object as `receipt` to `bedit_undo`, with the same root. MCP's 32 MiB request limit still applies.

`lines_added` and `lines_removed` count a shortest line edit script. `added` and `removed` remain aliases.
Each result includes its canonical `root`, relative `file`, numeric permission `mode` (384 means 0600), full
`sha256_before` and `sha256_after`, and `hunks` numbered by `hunk_id` from 1 per file. `old_range` and
`new_range` use unified diff `start,count` with up to three context lines. Applied diff text is clipped at
64 KiB. Previews, counts, hunk metadata and inverse edits stay complete.

Undo checks every path against the current roots. It checks each result hash and mode and verifies restored bytes
against the original hash before writing. It removes newly created files and leaves their parent directories.
A preview, an undo result, a corrupt inverse or any drift stops the transaction. Receipts are unsigned.
Use `--root` when needed to reselect the original root.

| Exit | Meaning |
|---|---|
| 0 | Done |
| 1 | A torture check failed |
| 2 | Bad flag, invalid receipt, syntax or match count, overlapping edits, file-vs-directory path conflict (`parent_is_file`, `is_directory`), rolled back by a commit failure (`rolled_back`), missing parent, file already exists, invalid text or size, failed match, ambiguous definition, rename collision, uncertain place in a rename, import conflict or import still in use, missing value for a new parameter, declaration that the target of a move has already, mirror without the text, failed byte proof, unknown or damaged scratch handle, missing file or line, read-only file or folder |
| 3 | A secret, `.git`, outside the allowed roots, a forbidden link or a non-regular file |
| 4 | The file contents or required mode have changed |
| 5 | The disk failed or rollback could not restore an already-modified file (`not_restored`). The message names any file that could not be put back and where its original is, and reports unexchanged leftover staging files separately with their targets unchanged. |

In default atomic mode, exits `2`, `3`, and `4` leave every file unchanged. Under `--partial` (or MCP `partial: true`), valid non-conflicting sibling edits commit and failed entries are returned in `retry_spec` (with pre-image or post-edit SHA-256 guards pinned on failed modify and overwrite-create entries, and a conflict sentinel SHA-256 on absent targets or structural/duplicate-key conflicts).

LF in the old text matches CRLF in the file, and an old text that begins with LF takes the whole CRLF. New text takes the local line endings in either direction, including
CRLF pasted into an LF file. An unterminated last line uses the previous line's style, or LF if there is none. All other bytes of
the file stay as they are, also when they are not UTF-8.

## How a write works

For `create`, check the name and every parent before making folders. Open each folder by identity and
lock the final folder. Write an exclusive temporary file (`O_CREAT | O_EXCL`, mode `0600`) and link it to
the new name. The link fails if another writer claimed the name first. Remove the temporary name.
An explicit overwrite uses the checked exchange below and refuses a file system without exchange support.
New folders use mode `0700`. On failure the transaction attempts to remove only empty folders it made and can still identify. On macOS, both `/tmp` and `/var` work
with or without the `/private` prefix.

A mixed batch stages creates alongside existing files. Publication starts only after all writes to temporary files succeed.

1. Read every file through [bsafe](https://github.com/vilmerfrost/bsafe), which proves that the open file is the one that was
   checked. Resolve all edits in memory.
2. Open each folder once in file identity order. Keep the same handles through staging, exchange,
   rollback and cleanup. Use exclusive `flock` where supported.
3. Stage each new version in its target folder with `O_EXCL` and the original mode. Recheck folder identity
   before exchange. Under an exclusive lock, matching device, inode, size, mtime, permission bits (`st_mode & 0o7777`) and ctime allow the
   pre-exchange read to be skipped. Without a lock, compare the original bytes and permission bits before exchange too.
4. Exchange the names with `renameatx_np` or `renameat2`. Always verify the displaced file byte for byte
   and by permission bits, even when its metadata matched. A mismatch triggers rollback.
5. On success verify each displaced original against its pre-exchange snapshot (identity, size, mode, mtime, SHA-256 and `ctime`
   stability across the read) before removing staging names: if a displaced original was modified (for example through an open
   descriptor) or cannot be verified, `bedit` preserves it on disk and reports a `displaced_modified` warning naming the
   `.bedit-*.tmp` recovery path in JSON `warnings`, text output, MCP receipts and CLI stderr. If removing an unchanged staging
   name fails, commit still succeeds and reports a `cleanup_failed` warning in JSON `warnings` and on stderr. On failure roll back
   in reverse order, restoring unmodified files (including published new files) and reporting `not_restored`
   if an external write, permission change, or disk fault intervenes.

A file system without this exchange gets a hard link and a rename. That is as safe against a failed write, but leaves a
moment in which another writer's new file could be replaced.

### Limits

- Readers can see some files of a batch new and others old for the moment between two exchanges.
- `SIGKILL` or a power cut in that moment can leave a batch half done, with the originals in `.bedit-*.tmp`. `bedit` does not
  call `fsync`.
- Writes arriving through an already-open descriptor *after* post-commit cleanup has already unlinked a displaced inode cannot be
  observed retroactively (an inherent POSIX limit).
- The new file belongs to you. Mode bits are kept; ownership by someone else, extended attributes and ACLs are not.
- Files over 32 MiB are refused. Only `create`, `move-block --create` and `scratch` can add a file.
- `rename-symbol` and `propagate-param` read code without types. Run your compiler or tests after them.

## Safety

A path is held against the fence as it is written and as it resolves. Environment files, private keys, `.ssh`, credential
files and the other names in `bsafe` are refused, and so is everything in `.git`, hooks included. Creation rejects
links and `..` components even with `--overwrite`. Other edits follow links within the root unless a per-call root
was selected. Links that lead out are refused. The answer never holds any text of a refused file. `--new-file`
and a batch file may lie outside the root, but the fence applies to them too.

This keeps an agent from an accident. It is no sandbox: whoever runs `bedit` can also run other programs.

## Speed

Batch paths share a compiled bsafe fence. The diff trims equal ends, then uses a dense longest-common-subsequence table for small regions and linear-space Myers bisection for large ones. Hash matches require byte equality. Planning, symbol lookup and diff generation share one index of the original lines. The closest-match search
reuses letter-pair counts and up to 200 lines, and stops scoring a candidate when it cannot win.

For `replace --all`, single-line replacements skip line-ending lookups. Multiline replacements reuse the line
index and prepare the LF and CRLF forms once across matches. On a single 64 KiB line containing `old,` 16,384
times without a final newline, the median time for `bedit replace row.txt --old old --new new --all --dry-run --json`
fell from 13.373 to 3.840 ms on macOS arm64 and from 14.727 to 4.301 ms on Linux x86_64. This compares
commit `8612a2a` with the optimized build over 21 alternating pairs after one warm-up pair, with telemetry
disabled and identical JSON required for each pair.

Median of 41 cold processes, start and exit included, as `bedit torture-check --all` prints it:

| | macOS arm64 | Linux x86_64 |
|---|---|---|
| One file, with `--symbol` | 2.1 ms | 1.3 ms |
| Batch over five files, with `--symbol` | 3.3 ms | 1.7 ms |
| Peak memory | 2.9 MiB | 2.9 MiB |

`rename-symbol` searches 4,152 files in about 60 ms and a repository of 40 files in about 10 ms on that Mac, process start included. The
first of these runs, which had to wait for the disk, took 0.6 s.

A call to a running `bedit mcp` skips the process start: a median of 0.28 ms on that Mac and 0.09 ms on that Linux machine.
The machines are one Apple silicon Mac and one 8-core server, both with other work running, and the files are small. Memory grows with the size of the file.

## Telemetry

Each call appends one line to a local file through [btelemetry](https://github.com/vilmerfrost/btelemetry): command, folder
name, time, memory, bytes printed and exit status. Never arguments, paths or text. Nothing leaves the machine.
`BLOODTOOLS_TELEMETRY=0` turns it off.

`bedit mcp` records `mcp-create`, `mcp-replace`, `mcp-lines`, `mcp-symbol`, `mcp-undo`, `mcp-batch` or `mcp-` and the name of a newer command after each answer, with the time
of that call, the bytes of its answer line and exit 0, or 1 for an error. The server itself, `tools/list`, unknown tools and
other messages are not recorded.

## Verify

`blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` (150 tests), then `./bedit torture-check --all` (59 checks).
Run `bsynth scan --repo . --json`, `blint check --repo . --pack blood` and `blint check --repo . --pack docs`. All must report zero findings.
The suite needs Git for temporary worktrees of regular and bare repositories. It checks concurrent creation and worktree access. The batch
checks include folder reuse, identical metadata with stale bytes, whole declarations, multi-file renames and a third file with an invalid line, a stale hash or a directory that refuses writes. See [AGENTS.md](AGENTS.md).

MIT. See [LICENSE](LICENSE).
