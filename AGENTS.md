# AGENTS.md: `bedit` v1.0.0

## Rule #1: run `blood guide` first

Before you write Blood code, run `blood guide`, `blood guide std`, `blood guide packages` and `blood guide list`, and
`blood show <symbol>` for every signature you use. Never guess Rust, Zig or Go syntax.

## Use it

- `bedit replace FILE --symbol NAME --old TEXT --new TEXT` for a change in one function. Give little context.
- `bedit batch -` for a change over several files. Try `--dry-run` first when the change is large.
- Exit 2 with `closest:` shows the real lines. Copy them. Exit 4 means: read the file again. Exit 3 is final.

## Layout

| File | Holds |
|---|---|
| `src/main.blood` | The only `provide { std.sys.Host }` outside tests; telemetry of the command line |
| `src/cli.blood` | Commands, flags, help |
| `src/spec.blood` | Edits as JSON, for `batch` and MCP |
| `src/mcp.blood` | JSON-RPC over standard input and output; telemetry of each tool call |
| `src/engine.blood` | `apply`: the one way from edits to files |
| `src/access.blood` | Roots, the fence, reading |
| `src/plan.blood` | Edits to byte ranges. Pure |
| `src/text.blood` | Lines, line ends, search, the nearest match. Pure |
| `src/mask.blood` | Blanks strings and comments of seven languages. Pure |
| `src/symbols.blood` | Declarations and their ranges. Pure |
| `src/diff.blood` | Line diff and unified output. Pure |
| `src/commit.blood` | Temporary files, folder lock, exchange, rollback. The only code that writes |
| `src/refusal.blood`, `src/report.blood` | Errors, exit status, text and JSON answers |
| `src/torture.blood` | The torture suite |

## Rules for changes

- **0% Python.** Blood only: no other language, wrapper or test script.
- Keep Python examples in memory or use a temporary `.pyi` fixture for the CLI. Never write a `.py` file.
- Use `--new=--flag` for literal option text. A separate `--flag` must never be consumed as a missing value.
- Functions stay at 450 lines or less, with the smallest `needs` that works.
- **Only `commit.blood` writes to disk**, and only what `apply` has checked in full. MCP and the command line share `apply`.
- **Exchange only under the folder lock.** Without it, an exchange back can take away what a third writer has just written.
- **Compare bytes, not only metadata.** Linux reuses inodes at once and its file times are coarse, so another file can look the same.
- Telemetry labels are constants (`telemetry_command`, `tool_label`), never a word from outside.
- **Doubt is a refusal.** No fuzzy match is ever applied; it only becomes a hint. Unclear brackets fail `--symbol`.
- Every new kind of refusal gets an exit status in `Refusal.exit` and a place in the table of README.md.
- An error never quotes a fenced file.
- A new language needs a case in `language` and in `skip_quiet`, a reader in `symbols.blood` and a test with brackets in strings.
- Faults are injected with a layer over `std.sys.Fs` (`Faulty` in `torture.blood`), never with a switch in the product.
- `bsafe` and `btelemetry` are `.Git` dependencies at fixed commits. After a change of `rev` run `blood pkg lock`.
- No personal paths, private names or real secrets. Planted secrets in tests hold the word `SECRET`.
- README.md and the help text change with the behavior, in the same commit.

## Before you commit

```sh
blood check && blood lint && blood test                            # 0 findings, 32/32
blood build --release -o ./bedit && ./bedit torture-check --all    # 31/31
bsynth scan --repo . --json                                        # 0 hazards
```

`blood test --seeds 1000 -k "the diff says"` after a change of `diff.blood`. Linux needs `clang` and `lld`.
