# AGENTS.md: `bedit` v1.2.0

## Rule #1: run `blood guide` first

Use Blood `0.0.28`. Before you write Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## Use it

- `bedit create FILE --content TEXT` or `--stdin`. Add `--mkdir` for missing parents and `--overwrite` only to replace a file.
- All six MCP tools take an optional per-call `root`. A server with `--root` allows its trees and their registered linked worktrees, including subfolders and checkouts of a bare repository.
- `bedit replace FILE --symbol NAME --old TEXT --new TEXT` for a change in one function. Give little context.
- `replace-symbol`, `delete-symbol`, `before-symbol`, `append-to-symbol` and `after-symbol` take `FILE --symbol NAME` and optional `--line N`. Supply full indented code except on delete.
- `bedit rename OLD NEW FILE ... --dry-run` previews lexical changes. Refuse collisions and multiple recognized definitions. Review scope and masked regions.
- Use `bedit symbol --op` or the named commands. MCP requires `op` in `bedit_symbol`. Both accept Python shebangs and `Class.method`, Blood test names and `NAME:signature`, and Jest/Vitest titles.
- `before-symbol` precedes attached docs. `append-to-symbol` inserts indented body lines. `after-symbol` adds a sibling. `replace-symbol` keeps leading documentation unless `--include-doc-comment` or `include_doc_comment: true` selects it.
- Create writes exact bytes. Line slices preserve missing EOF newlines unless supplied. Appending there first adds a separator. MCP uses inline text. CLI also takes files or stdin where help lists them.
- Use `expected_sha256` for full pre-image hashes and `expected_matches` for exact positive replacement counts. Pass `check_syntax`, `show_whitespace` and `outline` per call. CLI uses hyphens.
- `check_syntax` parses JSON and checks balance in TOML and recognized code. Match extensions without regard to case. Skip unknown formats. Keep JSX contractions and TOML literal backslashes intact.
- Save applied `--json` receipts privately for `bedit undo FILE`. MCP takes the `structuredContent` object as `receipt` in `bedit_undo`. Verify roots, modes, both hashes and every inverse before writing. Undo removes created files and leaves parent directories.
- `bedit_batch` accepts mixed creates, replacements, line edits, symbol edits and renames. Give each rename target its own edit.
- `bedit batch -` for a change over several files. Try `--dry-run` first when the change is large. Pass the current SHA-256 prefix back as `sha256` on apply.
- Exit 2 with `closest:` shows the real lines. Copy them. Exit 4 means: read the file again. Exit 3 is final.

## Layout

| File | Holds |
|---|---|
| `src/main.blood` | The only `provide { std.sys.Host }` outside tests; telemetry of the command line |
| `src/cli.blood` | Commands, flags, help |
| `src/spec.blood` | Edits as JSON, for `batch` and MCP |
| `src/mcp.blood` | JSON-RPC over standard input and output; telemetry of each tool call |
| `src/engine.blood` | Shared planning, validation, receipts and undo |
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
| `src/torture.blood`, `src/torture_v120.blood` | The torture suite |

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
- **Always compare displaced bytes after exchange.** Only skip the earlier read under an exclusive lock with matching identity, size, mtime and known ctime. Linux can reuse inodes and timestamps.
- Telemetry labels are constants (`telemetry_command`, `tool_label`), never a word from outside.
- **Doubt is a refusal.** No fuzzy match is ever applied; it only becomes a hint. Unclear brackets fail `--symbol`.
- Every new kind of refusal gets an exit status in `Refusal.exit` and a place in the table of README.md.
- An error never quotes a fenced file.
- A new language needs a case in `language` and in `skip_quiet`, a reader in `symbols.blood` and a test with brackets in strings.
- Faults are injected with a layer over `std.sys.Fs` (`Faulty` in `torture.blood`), never with a switch in the product.
- `bsafe` and `btelemetry` are `.Git` dependencies at fixed commits. After a change of `rev` run `blood pkg update` and verify both lockfile pins.
- No personal paths, private names or real secrets. Planted secrets in tests hold the word `SECRET`.
- README.md and the help text change with the behavior, in the same commit.

## Before you commit

```sh
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test   # 0 findings, 70/70
blood build --release -o ./bedit && ./bedit torture-check --all    # 51/51, Git needed for the worktree fixture
bsynth scan --repo . --json                                        # 0 hazards
blint check --repo . --pack blood                                  # 0 findings
```

`blood test --seeds 1000 -k "the diff says"` after a change of `diff.blood`. Linux needs `clang` and `lld`.
