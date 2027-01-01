# AGENTS.md: `bedit` v1.3.0

## Rule #1: run `blood guide` first

Use Blood `0.0.28`. Before you write Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## Use it

- `bedit create FILE --content TEXT` or `--stdin`. Add `--mkdir` for missing parents and `--overwrite` only to replace a file.
- All 14 MCP tools take an optional per-call `root`. A server with `--root` allows its trees and their registered linked worktrees, including subfolders and checkouts of a bare repository.
- `bedit replace FILE --symbol NAME --old TEXT --new TEXT` for a change in one function. Give little context.
- `replace-symbol`, `delete-symbol`, `before-symbol`, `append-to-symbol` and `after-symbol` take `FILE --symbol NAME` and optional `--line N`. Supply full indented code except on delete.
- `bedit rename OLD NEW FILE ... --dry-run` previews lexical changes. Refuse collisions and multiple recognized definitions. Review scope and masked regions.
- `bedit rename-symbol OLD NEW --dry-run` renames a declaration and its uses in the whole repository. Read the `risky:` lines, then narrow with `--paths` or `--glob`, or choose `--risky skip`, `members` or `rename`. Compile or test after it.
- `bedit propagate-param NAME --add 'x: T' --value V` or `--rename OLD --to NEW` follows a parameter to the calls. `bedit move-block` moves lines or a declaration. Neither updates imports.
- `add-import`, `remove-import`, `edit-table-cell` and `split-string` also work in a batch. An import that is there already is no change.
- Pass `--mirror CLAUDE.md` when you change text that AGENTS.md and CLAUDE.md share. `claim_overlap` means that another checkout works on the file.
- `bedit scratch create NAME` in place of files in `/tmp`. Keep the handle for `move` and `delete`. Relative `--to` and `--scratch-dir` start where the path of `create` does. `clean` removes only expired files.
- Use `bedit symbol --op` or the named commands. MCP requires `op` in `bedit_symbol`. Both accept Python shebangs and `Class.method`, Blood test names and `NAME:signature`, and Jest/Vitest titles.
- `before-symbol` precedes attached docs. `append-to-symbol` inserts indented body lines. `after-symbol` adds a sibling. `replace-symbol` keeps leading documentation unless `--include-doc-comment` or `include_doc_comment: true` selects it.
- Create writes exact bytes. Line slices preserve missing EOF newlines unless supplied. Appending there first adds a separator. MCP uses inline text. CLI also takes files or stdin where help lists them.
- Use `expected_sha256` for full pre-image hashes and `expected_matches` for exact positive replacement counts. Pass `check_syntax`, `show_whitespace` and `outline` per call. CLI uses hyphens.
- `check_syntax` parses JSON and checks balance in TOML and recognized code. Match extensions without regard to case. Skip unknown formats. Keep JSX contractions and TOML literal backslashes intact.
- Save applied `--json` receipts privately for `bedit undo FILE`. MCP takes the `structuredContent` object as `receipt` in `bedit_undo`. Verify roots, modes, both hashes and every inverse before writing. Undo removes created files and leaves parent directories.
- `bedit_batch` accepts mixed creates, replacements, line edits, symbol edits and renames. Give each rename target its own edit. Pass `partial: true` to apply valid non-overlapping edits and receive per-edit status plus `retry_spec` for failed entries only. On a commit-time rollback, cleanly restored edits report `rolled_back` (exit 2) while any already-modified file that rollback could not restore reports `not_restored` (exit 5) with its displaced original path; unexchanged leftover staging files are never labeled as originals.
- `bedit batch -` for a change over several files. Try `--dry-run` first when the change is large. Pass the current SHA-256 prefix back as `sha256` on apply. Default atomic failures report `ok_indices` and `failed_indices`; pass `--partial` (or `--continue-on-error`) for best-effort application with `retry_spec`.
- Exit 2 with `closest:` shows the real lines. Copy them. Exit 4 means: read the file again. Exit 3 is final.

## Layout

| File | Holds |
|---|---|
| `src/main.blood` | The only `provide { std.sys.Host }` outside tests; telemetry of the command line |
| `src/cli.blood` | Commands, flags, help |
| `src/spec.blood` | Edits as JSON, for `batch` and MCP |
| `src/request.blood` | One table of the commands since 1.3.0. Flags, help, MCP fields, schemas and batch fields come from it |
| `src/scan.blood` | Files that hold a name, and facts of the shared `bsafe.index` snapshot |
| `src/uses.blood` | What each occurrence of a name means and how certain that is. Pure |
| `src/refactor.blood`, `src/params.blood` | Plans for `rename-symbol`, `move-block` and `propagate-param` |
| `src/imports.blood`, `src/table.blood`, `src/split.blood` | Edits of imports, table cells and long strings. Pure |
| `src/mirror.blood` | The same change in a second file, and notes about claims |
| `src/scratch.blood` | Scratch files and their handles |
| `src/mcp.blood` | JSON-RPC over standard input and output; telemetry of each tool call |
| `src/engine.blood` | Shared planning, validation, receipts and undo |
| `src/unicode_fold.blood` | Pure Unicode NFD and full case-folding path key for case-insensitive volumes |
| `src/access.blood` | Roots, the fence, reading |
| `src/worktree.blood` | Per-call MCP scope and reciprocal Git worktree registration |
| `src/plan.blood` | Edits to byte ranges. Pure |
| `src/text.blood` | Lines, line ends, search, the nearest match. Pure |
| `src/mask.blood` | Masks strings and comments in supported source languages and TOML. Pure |
| `src/symbols.blood` | Declarations and their ranges. Pure |
| `src/diff.blood` | Exact LCS/Myers counts, numbered unified hunks and inverse bytes. Pure |
| `src/commit.blood` | Parent creation, temporary files, folder locks, publication, exchange and rollback. The only production code that writes edits |
| `src/refusal.blood`, `src/report.blood` | Errors, exit status, text and JSON answers |
| `src/syntax.blood` | Language selection and opt-in structural checks |
| `src/prop_laws_tests.blood` | Laws of planning, dry run, undo and refusal, held against random values from `bsafe.prop` |
| `src/torture.blood`, `src/torture_v120.blood`, `src/torture_v130.blood` | The torture suite. Checks 52 to 59 cover 1.3.0 and partial batch retry |

## Rules for changes

- **0% Python.** Blood only: no other language, wrapper or test script.
- Keep Python examples in memory or use a temporary `.pyi` fixture for the CLI. Never write a `.py` file.
- Use `--new=--flag` for literal option text. A separate `--flag` must never be consumed as a missing value.
- Functions stay at 450 lines or less, with the smallest `needs` that works.
- **Only `commit.blood` writes to disk**, and only validated changes. MCP and the command line share `execute`, `reverse_receipt` and `finish`.
- Reject NUL in all new text. Omit unused JSON filters. An explicit zero `line` or empty `symbol` or `sha256` is invalid.
- Reuse the original line index for planning, symbols and diffs. Compare full lines before clipping hints. Release MCP frame buffers over 64 KiB.
- Keep the first batch index for each changed file through commit, including normalized paths.
- **A create owns its path in a mixed transaction.** Fence every prefix, refuse links, pin each parent and lock the final folder. Publish an exclusive temporary file with a no-clobber link. Only an explicit overwrite may exchange an existing file.
- **Per-call roots expire after one call.** Check both Git pointers and the common directory before accepting a linked worktree. Keep file paths below the selected root without links.
- **Keep one handle per folder.** Lock in identity order and retain the handle through cleanup and rollback. Without lock support keep both byte checks.
- **Always compare displaced bytes after exchange.** Only skip the earlier read under an exclusive lock with matching identity, size, mtime and known ctime. Linux can reuse inodes and timestamps. Before unlinking a displaced original on successful commit cleanup, re-verify its pre-exchange snapshot (SHA-256, size, mode, mtime and `ctime` stability across the read); preserve modified or unreadable displaced originals on disk with a `displaced_modified` warning naming the `.bedit-*.tmp` path (writes arriving *after* unlink cannot be observed retroactively under POSIX).
- Telemetry labels are constants (`telemetry_command`, `tool_label`), never a word from outside.
- **A new command is a row in `request.blood`**, never a list of flags of its own. A test compares flags, fields and schemas, and check 57 compares the bytes that CLI and MCP write.
- **Plans never write.** `rename-symbol`, `propagate-param` and `move-block` give byte ranges bound to the full hash of each file (`Op.Spans`) to `execute`.
- **A separator counts once.** `Span.lead` marks the line end that an insert gives to an unterminated last line. `settle` drops it when the edits in front already end or remove that line.
- **A match never splits a CRLF.** `hit_start` takes the CR too when the old text begins with LF. Only an old text that names the CR itself may part them.
- `prop_laws_tests.blood` uses fixed seeds and prints the smallest value that breaks a law. Fix the cause and keep that value as an exact case in the same file. Raise `DISK_RUNS` and the other runs for a while after a change of `plan.blood`, `diff.blood` or `commit.blood`.
- **An index is only a shortcut.** Search every file, and use a fact only when the hash of the file agrees.
- `spell` needs a token that is there. Guard it with `is_name`, and guard `k - 1` with `k > 0`: a file can end or begin anywhere. Check 58 holds such sources.
- A parameter is judged only inside its own function (`Target.from` and `to`). `export` before an object does not make it a list of names (`is_specifiers`).
- An uncertain use gets a risk in `uses.blood`. A risk blocks by default. Only `other` is silent, for places that cannot mean the declaration.
- `scratch` touches a file only when its handle, path hash and SHA-256 agree. `clean` needs an expired handle too.
- **Doubt is a refusal.** No fuzzy match is ever applied; it only becomes a hint. Unclear brackets fail `--symbol`.
- Every new kind of refusal gets an exit status in `Refusal.exit` and a place in the table of README.md.
- An error never quotes a fenced file.
- A new language needs a case in `language` and in `skip_quiet`, a reader in `symbols.blood` and a test with brackets in strings.
- Faults are injected with a layer over `std.sys.Fs` (`Faulty` in `torture.blood`), never with a switch in the product.
- `bsafe` and `btelemetry` are `.Git` dependencies at fixed commits. `walk` comes with Blood and reads `.gitignore`. After a change of `rev` run `blood pkg update` and verify both lockfile pins.
- No personal paths, private names or real secrets. Planted secrets in tests hold the word `SECRET`.
- README.md, STATUS.md and the help text change with the behavior, in the same commit.

## Before you commit

```sh
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test   # 0 findings, 160/160
blood build --release -o ./bedit && ./bedit torture-check --all    # 59/59, Git needed for the worktree fixture
bsynth scan --repo . --json                                        # 0 hazards
blint check --repo . --pack blood                                  # 0 findings
blint check --repo . --pack docs                                   # 0 findings
```

`blood test --seeds 1000 -k "the diff says"` after a change of `diff.blood`. Linux needs `clang` and `lld`.
