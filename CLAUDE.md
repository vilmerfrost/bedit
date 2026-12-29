# CLAUDE.md: `bedit` v1.0.1

1. **Rule #1:** run `blood guide`, `blood guide std`, `blood guide packages` and `blood show <symbol>` before you write Blood code.
2. Follow [AGENTS.md](AGENTS.md): 0% Python, `provide { std.sys.Host }` in `main.blood` and tests only, functions of 450 lines
   or less, writes in `commit.blood` only.
3. **Doubt is a refusal.** A near match is a hint, never an edit.
4. Gate: `blood check && blood lint && blood test` (`39/39`), a release build, `./bedit torture-check --all` (`35/35`), then
   `bsynth scan --repo . --json`. No findings. On macOS and on Linux.
5. [README.md](README.md) and the help text change with the behavior, in the same commit.
6. `create` and `bedit_create` reject links and fence every parent. Use exclusive staging and no-clobber publication by default.
7. All MCP tools accept per-call `root`. With startup `--root`, allow only configured trees and verified linked worktrees.
