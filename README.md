# claude-acc

Several Claude Code accounts on one machine.

## How it works

- `main` is `~/.claude` + `~/.claude.json`, the source of truth.
- Any other account is a directory `~/.claude-<name>` with a `.claude.json`; claude runs in it through `CLAUDE_CONFIG_DIR`. Other tools' `~/.claude-*` directories are left alone.
- Shared with main through symlinks: `CLAUDE.md`, `settings.json`, agents, skills, hooks, projects, history and the rest of `SHARED` in the script. A change made from an account changes main too.
- Each account's own: the login (`.credentials.json`, `.claude.json`, org policy caches), plugins and background jobs.

## Install

```sh
install -m 755 claude-acc ~/.local/bin/claude-acc
```

Needs:

- Linux (`/proc`)
- bash ≥ 4.4
- jq ≥ 1.6
- GNU coreutils ≥ 9.5 (`mv --exchange`)

## Commands

- `claude-acc [-options...]` — run claude under main.
- `claude-acc main [args...]` — the same, with any claude subcommand: `claude-acc main mcp list`.
- `claude-acc <name> [args...]` — run claude under `~/.claude-<name>`.
- `claude-acc add <name>` — create an account with main's shared links, plugins and MCP servers. Then run `claude-acc <name>` and `/login`.
- `claude-acc sync` — bring every account up to date with main. Problems are marked with `!`.
- `claude-acc list` — accounts and their login.
- `claude-acc rename <old> <new>` — rename an account.
- `claude-acc swap [<a>] <b>` — trade the logins of two accounts. `<a>` is main if omitted: `claude-acc swap work` makes work's login the main one.
- `claude-acc help` — this list.

## Good to know

- `claude-acc` without a name always runs main, even from inside an account's session.
- `sync` adds main's missing plugins to the accounts but never removes any.
- An account's MCP servers are a copy of main's: `sync` and `swap` replace them. Add a server to main (`claude-acc main mcp add --scope user …`), then run `sync` while the accounts' sessions are closed.
- `x is not a link` from `sync`: claude created its own `x` before main had one. Merge it into `~/.claude/x`, delete it from the account and run `sync` again.
- `rename` and `swap` refuse while claude runs under the accounts involved. For main this includes its background daemon and sessions.
- `swap` trades the login: `.credentials.json` (with MCP sign-ins), org policy caches and the whole `.claude.json`, per-project settings and local-scope MCP servers included. Main keeps its user-scope MCP servers; plugins and background jobs stay with the name. If a step fails, the done ones are undone.
- `rename` rewrites the absolute paths kept in plugin metadata and background jobs.
- To delete an account: `rm -r ~/.claude-<name>`. It removes the links, not the shared data.
