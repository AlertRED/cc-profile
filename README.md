# cc-profile

Several Claude Code profiles on one machine, each logged in to its own account.

## How it works

- `main` is `~/.claude` + `~/.claude.json`, the source of truth.
- Any other profile is a directory `~/.claude-<name>` with a `.claude.json`; claude runs in it through `CLAUDE_CONFIG_DIR`. Other tools' `~/.claude-*` directories are left alone.
- Shared with main through symlinks: `CLAUDE.md`, `settings.json`, agents, skills, hooks, projects, history and the rest of `SHARED` in the script. A change made from a profile changes main too.
- Each profile's own: the login (`.credentials.json`, `.claude.json`, org policy caches), plugins and background jobs.

## Install

```sh
install -m 755 cc-profile ~/.local/bin/cc-profile
```

A short alias helps: `alias ccp=cc-profile`.

Needs:

- Linux (`/proc`)
- bash ≥ 4.4
- jq ≥ 1.6
- GNU coreutils ≥ 9.5 (`mv --exchange`)

## Commands

- `cc-profile [-options...]` — run claude under main.
- `cc-profile main [args...]` — the same, with any claude subcommand: `cc-profile main mcp list`.
- `cc-profile <name> [args...]` — run claude under `~/.claude-<name>`.
- `cc-profile add <name>` — create a profile with main's shared links, plugins and MCP servers. Then run `cc-profile <name>` and `/login`.
- `cc-profile sync` — bring every profile up to date with main. Problems are marked with `!`.
- `cc-profile list` — profiles and the account each is logged in to.
- `cc-profile rename <old> <new>` — rename a profile.
- `cc-profile swap [<a>] <b>` — trade the accounts of two profiles. `<a>` is main if omitted: `cc-profile swap work` makes work's account the main one.
- `cc-profile help` — this list.

## Good to know

- `cc-profile` without a name always runs main, even from inside a profile's session.
- `sync` adds main's missing plugins to the profiles but never removes any.
- A profile's MCP servers are a copy of main's: `sync` and `swap` replace them. Add a server to main (`cc-profile main mcp add --scope user …`), then run `sync` while the profiles' sessions are closed.
- `x is not a link` from `sync`: claude created its own `x` before main had one. Merge it into `~/.claude/x`, delete it from the profile and run `sync` again.
- `rename` and `swap` refuse while claude runs under the profiles involved. For main this includes its background daemon and sessions.
- `swap` trades the login: `.credentials.json` (with MCP sign-ins), org policy caches and the whole `.claude.json`, per-project settings and local-scope MCP servers included. Main keeps its user-scope MCP servers; plugins and background jobs stay with the name. If a step fails, the done ones are undone.
- `rename` rewrites the absolute paths kept in plugin metadata and background jobs.
- To delete a profile: `rm -r ~/.claude-<name>`. It removes the links, not the shared data.

Works with Claude Code. Not affiliated with or endorsed by Anthropic.
