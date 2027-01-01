# CLAUDE.md: `bedit` v1.3.0

1. **Rule #1:** use Blood `0.0.30`. Run `blood guide`, `blood guide std`, `blood guide packages` and `blood show <symbol>` before you write Blood code.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, `provide { std.sys.Host }` in `main.blood` and tests only, functions of 450 lines
   or less, writes in `commit.blood` only.
3. **Doubt is a refusal.** A near match is a hint, never an edit.
4. Gate: `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` (`160/160`), a release build, `./bedit torture-check --all` (`59/59`), then
   `bsynth scan --repo . --json` and `blint check --repo .` with `--pack blood` and `--pack docs`. No findings. On macOS and on Linux.
5. [README.md](README.md), [STATUS.md](STATUS.md) and the help text change with the behavior, in the same commit.
6. `create` and `bedit_create` reject links and fence every parent. Use exclusive staging and no-clobber publication by default.
7. All MCP tools accept per-call `root`. With startup `--root`, allow only configured trees and verified linked worktrees,
   including their subfolders and worktrees of bare repositories.
8. Keep CLI, batch and MCP validation aligned. Reject NUL in new text and invalid explicit filters. Use the current SHA-256
   from a dry run to check an existing file on apply. Preserve the result hash separately.

9. `bedit_batch` and CLI `batch` mix creates with edits and remain all-or-nothing by default (reporting `ok_indices` and `failed_indices` on failure). Use `--partial` / `--continue-on-error` (MCP `partial: true`) to apply valid non-overlapping edits and emit `retry_spec` for failed entries only; commit-time rollbacks report `rolled_back` (exit 2) for restored edits and `not_restored` (exit 5) for any already-modified file rollback could not restore, without mislabeling unexchanged staging files as originals. A create owns one path. Use `rename` directly or in a batch. Preview lexical renames and review all target files for scope conflicts.
    For a whole repository use `rename-symbol` and read its `risky:` lines.
10. Reuse locked folders until cleanup. Always verify displaced bytes after exchange, and re-verify displaced originals (SHA-256, size, mode, mtime and `ctime` stability) before unlinking on commit cleanup, preserving modified or unreadable ones on disk with a `displaced_modified` warning (writes arriving *after* unlink cannot be observed retroactively under POSIX). Line hashes only filter unequal lines.
11. A new command is a row in `request.blood`. Flags, help, MCP schemas and batch fields come from there. Plans never write: they give hash-bound ranges to `execute`.
12. `rename-symbol` and `propagate-param` refuse uncertain places by default. An index snapshot is a shortcut, never the list of files to search.
13. `scratch` touches a file only when its handle, path hash and SHA-256 agree. `clean` also needs an expired handle.
14. `src/prop_laws_tests.blood` holds planning, dry run, undo and refusal against random values from `bsafe.prop`. Keep the smallest value of a failure as an exact case there.


## Edit contract

- Use `bedit symbol --op` or the named commands. MCP requires `op` in `bedit_symbol`. Both accept Python shebangs and `Class.method`, Blood test names and `NAME:signature`, and Jest/Vitest titles.
- `before-symbol` precedes attached docs. `append-to-symbol` inserts indented body lines. `after-symbol` adds a sibling. `replace-symbol` keeps leading documentation unless `--include-doc-comment` or `include_doc_comment: true` selects it.
- Create writes exact bytes. Line slices preserve missing EOF newlines unless supplied. Appending there first adds a separator. MCP uses inline text. CLI also takes files or stdin where help lists them.
- Use `expected_sha256` for full pre-image hashes and `expected_matches` for exact positive replacement counts. Pass `check_syntax`, `show_whitespace` and `outline` per call. CLI uses hyphens.
- `check_syntax` parses JSON and checks balance in TOML and recognized code. Match extensions without regard to case. Skip unknown formats. Keep JSX contractions and TOML literal backslashes intact.
- Save applied `--json` receipts privately for `bedit undo FILE`. MCP takes the `structuredContent` object as `receipt` in `bedit_undo`. Verify roots, modes, both hashes and every inverse before writing. Undo removes created files and leaves parent directories.
