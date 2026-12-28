# ~/dotfiles repo quirks

Only applies when working inside `~/dotfiles`. Every managed dotfile is a symlink into the repo. Editing in place edits the repo.

- Commit before running `mise bootstrap`. It refuses on a dirty tree.
- Capture drift after a tool rewrites a managed file (e.g. `git config --global`): `mise dotfiles add <path>`, then commit.
- `omarchy font set` / `sed -i` on managed files **break symlinks** (atomic replace): check `mise dotfiles status` for `differs` entries and re-link.
- Secrets stay out: API keys live in `~/mise.local.toml` (untracked).

One more quirk for the list: a mapping whose target sits inside another mapped directory conflicts (e.g. a child of the `~/.agents/skills` symlink). Map each skill path individually instead of a parent dir plus children; per-OS content = per-OS mapping entries (config.linux/macos.toml), with sources in a sibling dir like `home/.agents/skills-linux`.
