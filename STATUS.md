# bedit Status

- **Version:** `1.3.0`
- **Toolchain:** Blood `0.0.30`, `bsafe 0.4.0`, `btelemetry 0.4.0` and the first-party package `walk`. No Python.
- **1.3.0** adds eight commands, each also an MCP tool: `add-import`, `remove-import`, `rename-symbol`, `propagate-param`,
  `move-block`, `edit-table-cell`, `split-string` and `scratch`. It adds `--mirror`, `--mirror-check` and notes about claims of
  other checkouts. Twenty creators of one file now always give the losers exit 2. Before, a loser could get exit 3 for a moment.
  A review of 1.3.0 then found wrong edits and crashes, now fixed under the same version: a parameter name that a second function
  shares, object shorthands behind `export`, `import A, {}`, a package on one line and sources that stopped or hung the process.
  `batch` now reports `ok_indices` and `failed_indices` on atomic failures and supports opt-in `--partial` / `--continue-on-error`
  (MCP `partial: true`) with per-edit status (`rolled_back` on clean commit rollback, `not_restored` on incomplete restoration)
  and a failed-only `retry_spec` payload.
  Property laws with `bsafe.prop` then found two wrong edits, now fixed: an old text that begins with LF left a lone CR behind in
  a CRLF file, and a batch with several edits behind an unterminated last line added blank lines.
- **1.2.0** added receipts and `undo`, declaration edits, exact match counts, syntax checks and per-call MCP roots.

## Gate

The same commands on macOS arm64 and Linux x86_64: 160 unit tests, 59 torture checks, no findings from `blood lint`, `bsynth` or
`blint`. [AGENTS.md](AGENTS.md) lists them.

## Known limits

- `rename-symbol` and `propagate-param` read code without types. Uncertain places are refused by default. Compile or test
  after an edit.
- `bedit` reads the shared index that `bbrain index` writes and never writes one. Without it, the files that hold the name
  are parsed on each call.
- `split-string` refuses strings that hold code, such as f-strings with fields.
- `move-block` does not update imports or callers.
- Post-commit cleanup verifies displaced originals before unlinking and preserves modified or unreadable ones on disk with a `displaced_modified` warning; writes arriving through an already-open descriptor *after* cleanup has already unlinked a displaced inode cannot be observed retroactively (an inherent POSIX limit).
