# bedit 1.2.0

Create files, edit text, lines or declarations, and rename identifiers across files. One binary, as a command line
tool and as an MCP server. Pure Blood `0.0.28`; no Python. macOS (arm64) and Linux (x86_64).

```sh
bedit create docs/notes.md --mkdir --content '# Notes'
bedit replace src/app.ts --symbol Store.save --old 'return null' --new 'return row'
bedit lines notes.md --insert-after 12 --new 'one more line'
bedit batch edits.json --dry-run
```

- **A miss tells you what to fix.** It prints the closest lines and how they differ, so the second try works.
- **`--symbol` replaces context.** The search stays inside one function, class, struct or method.
- **All or nothing.** A batch is checked in full before the first write. A failed write puts every file back.
- **No lost work.** A file that changed after it was read is not overwritten.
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

The tools are `bedit_create`, `bedit_replace`, `bedit_lines`, `bedit_symbol`, `bedit_batch` and `bedit_undo`.
Send one JSON-RPC message per line. Blank lines and notifications have no reply.
If `tools/call` lacks a nonempty string in `params.name`, the server returns error `-32602` with the request ID.

All six tools accept an optional `root` string for one call. Relative roots start at the server's first root.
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

This is a lexical edit. It can change unrelated names in different scopes and leave references in
masked regions such as string interpolation unchanged. It does not resolve imports, check keywords
or type-check the result. Review the diff. To guard multiple files, pass each current digest back
as `sha256` in a batch. For example, the same edits over MCP use the existing tool.

```json
{"name":"bedit_batch","arguments":{"dry_run":true,"edits":[
  {"file":"src/api.ts","op":"rename","old":"retry","new":"retryOnce"},
  {"file":"src/app.ts","op":"rename","old":"retry","new":"retryOnce"}
]}}
```

## lines

`bedit lines FILE`, with one of `--start N [--end M]`, `--insert-after N` or `--insert-before N`, and one of `--new TEXT`,
`--new-file PATH`, `--stdin` or `--delete`.

Lines count from 1 and `--end` is inclusive. With only `--start`, replace one line. `--insert-after 0` is the top.
Line replacement terminates the slice when the original ended in a newline. At an unterminated EOF, a
replacement or append ends with a newline only if supplied. Appending there first adds the separator.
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
| `insert` | `new`, and `start` (before that line) or `end` (after that line, 0 for the top) |
| `delete` | `start` and `end`, or `old` with `expected_matches`, `all`, `line` or `symbol` |

Every edit refers to the files as they are before the batch, so line numbers do not shift. Two edits of the same text are an
error. Unknown fields are an error. Edits are numbered from 0. A write failure names the first edit for the
affected file, even when its path was normalized. Validation failures are reported together.

In batch and MCP, omit unused fields. If supplied, `line` starts at 1, `symbol` must be nonempty and `sha256`
must contain 12 to 64 hex digits. Do not combine `all: true` with `line`. No operation accepts NUL in new text.

## Edit options

Use `--name=value` for values that start with `--` or equal `-h`. For example, `--new=--dry-run` inserts the
literal text `--dry-run`. Writing `--new --dry-run` instead exits 2 and leaves the file alone.
Only `mcp` accepts multiple `--root` options. MCP accepts inline text, with no stdin or file-input flags.
Pass `dry_run`, `show_whitespace`, `check_syntax` and `outline` at the call level, alongside `root` and, for batches, `edits`.

| Option | Meaning |
|---|---|
| `--dry-run` | Shows a unified diff, current and proposed SHA-256 prefixes, and totals. Writes nothing. |
| `--expected-sha256 HASH` | Require an existing file and its full 64-digit SHA-256. Use `expected_sha256` per target in JSON. Do not mix with the prefix guard. |
| `--show-whitespace` | Show changed spaces as ·, tabs as → and CR as ␍. Display only. |
| `--outline` | Include recognized original declarations touched by a change. |
| `--check-syntax` | Parse JSON and check quote and bracket balance in TOML and recognized code. Extensions ignore case. Skip unrecognized formats such as Markdown and plain text. |
| `--check-sha256 HASH` | For single-file edits of existing files, require a version by 12 to 64 hex digits. Use `sha256` for existing-file edits in a batch or MCP. |
| `--root DIR` | The folder to stay in. Relative paths then start there. CLI paths start at the working directory inside the enclosing repository. MCP paths start at its root. |
| `--json` | Answers and errors as one JSON object on standard output. |
| `--help` | Flags and examples of the command. |

Use the **current** prefix from a dry run with `--check-sha256` or `sha256` to apply the edit to that version.
JSON dry runs return the full current digest as `current_sha256` for existing files. The `sha256` field always
describes the result. A new file has an empty pre-image digest.

The syntax check treats apostrophes inside words in JSX and TSX as text. Backslashes in single-quoted
TOML literals stay literal. Only JSON gets a full parse. In mixed batches, a failed check on any supported
file prevents every write, including edits to prose.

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
| 2 | Bad flag, invalid receipt, syntax or match count, overlapping edits, missing parent, file already exists, invalid text or size, failed match, ambiguous definition, rename collision, missing file or line, read-only file or folder |
| 3 | A secret, `.git`, outside the allowed roots, a forbidden link or a non-regular file |
| 4 | The file contents or required mode have changed |
| 5 | The disk failed. The message names any file that could not be put back and where its original is. |

After 2, 3 and 4 no file has changed.

LF in the old text matches CRLF in the file. New text takes the local line endings in either direction, including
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
   before exchange. Under an exclusive lock, matching device, inode, size, mtime and ctime allow the
   pre-exchange read to be skipped. Without a lock, compare the original bytes before exchange too.
4. Exchange the names with `renameatx_np` or `renameat2`. Always verify the displaced file byte for byte,
   even when its metadata matched. A mismatch triggers rollback.
5. On success remove staging names. On failure roll back in reverse order, including published new files.

A file system without this exchange gets a hard link and a rename. That is as safe against a failed write, but leaves a
moment in which another writer's new file could be replaced.

### Limits

- Readers can see some files of a batch new and others old for the moment between two exchanges.
- `SIGKILL` or a power cut in that moment can leave a batch half done, with the originals in `.bedit-*.tmp`. `bedit` does not
  call `fsync`.
- The new file belongs to you. Mode bits are kept; ownership by someone else, extended attributes and ACLs are not.
- Files over 32 MiB are refused. Only `create` can add a file.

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

A call to a running `bedit mcp` skips the process start: a median of 0.28 ms on that Mac and 0.09 ms on that Linux machine.
The machines are one Apple silicon Mac and one 8-core server, both with other work running, and the files are small. Memory grows with the size of the file.

## Telemetry

Each call appends one line to a local file through [btelemetry](https://github.com/vilmerfrost/btelemetry): command, folder
name, time, memory, bytes printed and exit status. Never arguments, paths or text. Nothing leaves the machine.
`BLOODTOOLS_TELEMETRY=0` turns it off.

`bedit mcp` records `mcp-create`, `mcp-replace`, `mcp-lines`, `mcp-symbol`, `mcp-undo` or `mcp-batch` after each answer, with the time
of that call, the bytes of its answer line and exit 0, or 1 for an error. The server itself, `tools/list`, unknown tools and
other messages are not recorded.

## Verify

`blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` (70 tests), then `./bedit torture-check --all` (51 checks).
Run `bsynth scan --repo . --json` and `blint check --repo . --pack blood`. Both must report zero findings.
The suite needs Git for temporary worktrees of regular and bare repositories. It checks concurrent creation and worktree access. The batch
checks include folder reuse, identical metadata with stale bytes, whole declarations, multi-file renames and a third file with an invalid line, a stale hash or a directory that refuses writes. See [AGENTS.md](AGENTS.md).

MIT. See [LICENSE](LICENSE).
