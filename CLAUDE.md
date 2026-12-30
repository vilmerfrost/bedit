# CLAUDE.md: `bedit` v1.1.0

1. **Rule #1:** use Blood `0.0.28`. Run `blood guide`, `blood guide std`, `blood guide packages` and `blood show <symbol>` before you write Blood code.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, `provide { std.sys.Host }` in `main.blood` and tests only, functions of 450 lines
   or less, writes in `commit.blood` only.
3. **Doubt is a refusal.** A near match is a hint, never an edit.
4. Gate: `blood check && blood lint && blood test` (`60/60`), a release build, `./bedit torture-check --all` (`46/46`), then
   `bsynth scan --repo . --json`. No findings. On macOS and on Linux.
5. [README.md](README.md) and the help text change with the behavior, in the same commit.
6. `create` and `bedit_create` reject links and fence every parent. Use exclusive staging and no-clobber publication by default.
7. All MCP tools accept per-call `root`. With startup `--root`, allow only configured trees and verified linked worktrees,
   including their subfolders and worktrees of bare repositories.
8. Keep CLI, batch and MCP validation aligned. Reject NUL in new text and invalid explicit filters. Use the current SHA-256
   from a dry run to check an existing file on apply. Preserve the result hash separately.

9. Use `replace-symbol`, `delete-symbol`, `after-symbol` and `rename` directly or in `bedit_batch`. Preview lexical renames and review all target files for scope conflicts.
10. Reuse locked folders until cleanup. Always verify displaced bytes after exchange. Line hashes only filter unequal lines.
