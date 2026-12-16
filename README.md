# cc-profile

Several Claude Code profiles on one machine, each logged in to its own account. Settings, skills, sessions and memory are shared, so a session started on one account can be continued on another.

## Quick start

```sh
git clone https://github.com/AlertRED/cc-profile && cd cc-profile
install -D -m 755 cc-profile ~/.local/bin/cc-profile    # ~/.local/bin has to be in PATH

cc-profile add work     # asks for the sudo password, see "How it works"
cc-profile work         # log in with /login
cc-profile list
```

What you have now in `~/.claude` becomes the profile `main`. Nothing in it changes, and plain `claude` works as before.

Needs Linux, bash ≥ 4.4, `jq` (≥ 1.6) and `flock` (util-linux, usually there). sudo is optional.

## Commands

- `cc-profile <name> [args...]` — run claude under a profile, with any options and subcommands: `cc-profile work --resume`.
- `cc-profile <email> [args...]` — the same for the profile logged in with this email: `cc-profile me@work.com`.
- `cc-profile [-options...]` — run claude under `main`.
- `cc-profile add <name>` — create a profile. Then run it and `/login`.
- `cc-profile list` — profiles: name, account, directory.
- `cc-profile rename <old> <new>` — rename a profile.
- `cc-profile swap [<a>] <b>` — trade the names of two profiles, `main` and `<b>` if one is given. `cc-profile swap work` makes the work account `main`.
- `cc-profile swap-login [<name>]` — make plain `claude`, IDE extensions and the daemon use the account of `<name>` (`main` if omitted).
- `cc-profile remove <name>` — delete a profile and its login. What it shares stays.
- `cc-profile sync` — bring every profile up to date with `~/.claude`. Problems are marked with `!`.
- `cc-profile help` — this list.

A short alias helps: `alias ccp=cc-profile`.

## Deleting a profile

**Never `rm -r ~/.claude-<name>`.** The sessions and memory of all profiles are mounted inside, and rm deletes them too. Use `cc-profile remove <name>`.

## How it works

- `~/.claude` + `~/.claude.json` is the base: plain `claude` runs in it, and it holds what the profiles share.
- Any other profile is a directory `~/.claude-*` with a `.claude.json`; claude runs in it through `CLAUDE_CONFIG_DIR`. Other tools' `~/.claude-*` directories are left alone.
- Shared through symlinks: `CLAUDE.md`, `settings.json`, agents, skills, hooks, history and the rest of `SHARED` in the script. A change made from one profile changes all.
- `projects` (sessions and memory) is shared through a bind mount, kept in `/etc/fstab`. This is what sudo is for. Through a symlink claude asks before every write to its memory, even in auto mode: the link leads into `~/.claude`, a protected path. Without sudo, or in a container, it stays a symlink: everything works, only with these questions.
- Each profile's own: the login (`.credentials.json`, `.claude.json`, org policy caches), plugins, plans and background jobs.
- A name is one line in `<directory>/.cc-profile`; directories never move. So after `rename` a name and its directory can differ: `list` shows both.

## Renaming and switching accounts

- `rename` and `swap` only change names, so they are safe while claude is running: open sessions stay on their account, new ones follow the names.
- `main` is what runs when no name is given. It can't be renamed or removed, only swapped.
- Plain `claude`, IDE extensions and the daemon don't know about names: they always use the account in `~/.claude`. `swap-login` puts another one there. Names move with the accounts, so each still means the same account.
- `swap-login` and `remove` refuse while claude runs under the directories involved: it would write the old login back. For `~/.claude` this includes the background daemon: `claude daemon stop --any` stops it together with its background sessions.
- If a step of `swap-login` fails, the done ones are undone.

## Good to know

- Add plugins and user-scope MCP servers with plain `claude` (`claude mcp add --scope user …`), then close the profiles' sessions and run `cc-profile sync`. Profiles get a copy: `sync` and `swap-login` replace a profile's own user-scope MCP servers and name the ones that go. Plugins are only added, never removed.
- `swap-login` trades the whole `.claude.json`, per-project settings and local-scope MCP servers included. Plugins and background jobs stay in their directory.
- An email has to be whole; case doesn't matter. If several profiles are logged in with it (one email in two organizations), use a name.
- `cc-profile` works the same from inside a profile's session.

## Troubleshooting

- `x is not a link` from `sync`: claude created its own `x` before `~/.claude` had one. Merge it into `~/.claude/x`, delete it from the profile and run `sync` again.
- `projects is not the shared one`: the mount is missing, for example it failed at boot. `cc-profile sync` mounts it again.
- `both … are called …`: a profile directory was copied or made by hand. Write another name into `.cc-profile` in one of them.

## Updating

Install the script again and run `cc-profile sync`. Profiles of older versions keep their names. `swap` used to trade logins; now it trades names, and the old effect is `swap` followed by `swap-login`.

Works with Claude Code. Not affiliated with or endorsed by Anthropic.
