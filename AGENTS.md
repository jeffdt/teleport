# tp (teleport)

Directory teleportation tool with worktree-aware bookmarks called **portals**.

## Claude Code plugin

Shared skills (`mockup`, `vhs-recording`, `cutting-a-release`, `live-preview`)
come from the `tui-utils` plugin (github.com/jeffdt/tui-utils), not this
repo. One-time per machine, at user scope:

```
/plugin marketplace add jeffdt/tui-utils
/plugin install tui-utils@tui-utils
```

This repo's per-app modifiers for those skills live in
`[package.metadata.tui-utils]` in `Cargo.toml` (keys documented in the
plugin's README).

## Architecture

Two components that split along a hard boundary: a subprocess cannot change the parent shell's working directory.

- **`tp-core`** (Rust binary): all logic lives here. Config, path resolution, worktree discovery, fzf pickers. Outputs directives to stdout (`cd:`, `cd+c:`, `edit:`, or plain text) but never performs shell actions itself.
- **`tp`** (zsh function, embedded in the binary via `--init`): pure dispatcher. Calls `tp-core`, pattern-matches on the directive prefix, executes the shell-level action. No branching logic of its own.

## Key concepts

- **Portal**: a named bookmark to any directory. Stored as `name = "~/path"` under `[portals]` in config.
- **Substring matching**: `tp <query>` tries exact name match first, then case-insensitive substring across names and paths. Single match teleports directly; multiple matches open an fzf picker.
- **Worktree awareness**: if a portal's path is inside a git repo with multiple worktrees, tp shows a picker to choose which worktree to resolve through. `-m` skips the picker and goes to the main worktree; `-d` skips it and goes to the stored path directly.
- **Config path**: `~/.config/tp/config.toml`. Uses `dirs::home_dir().join(".config")` (XDG style), not `dirs::config_dir()` (which returns `~/Library/Application Support` on macOS).

## Key gotchas

- **Shell integration is embedded**: `shell/tp.zsh` is compiled into the binary via `include_str!` and served by `tp-core --init zsh`. There is no separate install step for the shell wrapper. Users add `eval "$(tp-core --init zsh)"` to their `.zshrc`.
- **Directive protocol**: tp-core communicates with the shell function through a line-oriented protocol. Adding a new directive means updating both the Rust `emit_*` call and the `case` statement in `tp.zsh`.
- **fzf is required at runtime**: tp will error with an install hint if fzf is not found. No fallback picker exists.
- **No `clap_complete`**: shell completions are hand-rolled in `tp.zsh` (calls `tp-core -l` and extracts names). The `clap_complete` crate is not a dependency.

## Development

```bash
source "$HOME/.cargo/env"
cargo build                    # build
cargo run -- <args>            # test tp-core without installing (avoids worktree binary collisions)
cargo install --path .         # install to ~/.cargo/bin/
```

## Packaging and distribution

tp ships as a prebuilt binary through a personal Homebrew tap:

- A `v*` git tag triggers `release.yml`, which builds the `aarch64-apple-darwin`
  binary and attaches it to the GitHub Release as `tp-core-aarch64-apple-darwin`.
- `jeffdt/homebrew-tap` carries `Formula/tp.rb`, a binary formula that
  downloads that asset by pinned `sha256`. Install with
  `brew install jeffdt/tap/tp`. The installed binary is named `tp-core`; the
  `tp` shell function itself is not packaged (see "Shell integration is
  embedded" above).

### Cutting a release

**Every push to `main` that changes shipped behavior must also cut a
release** (Homebrew users never see `main`, only tagged releases). See the
`cutting-a-release` skill for the full bump/tag/tap workflow; set
`TP_TAP_DIR` if the tap isn't at `~/code/homebrew-tap`.

## Regenerating the README demo GIFs

The README's three demo GIFs are generated, not hand-recorded.

Prerequisites: `cargo`, plus `vhs` and `fzf` (`brew install vhs fzf`).

From the repo root:

```bash
cargo build --release      # tapes record target/release/tp-core
vhs docs/demo/worktree.tape
vhs docs/demo/manage.tape
vhs docs/demo/under-cwd.tape
```

`docs/demo/seed-demo.sh` runs automatically from inside each tape. It mints a
throwaway `$HOME` with fake repos, real git worktrees, and a seeded portal
config, then prints the path. All three tapes seed identically, so the GIFs
read as the same machine.

**The seed data is load-bearing.** Two portals deliberately sit outside
`~/code` so `-u` has something to filter out, and two deliberately point at
directories that are never created so prune has something to find. Tidying
either away silently stops the demos from demonstrating anything.

Redirecting `HOME` is what isolates tp's config and its tilde display at once
(both go through `dirs::home_dir()`), which is also why on-screen paths render
as clean `~/code/...` entries. It also strips git's global config, so every
git call in the seed script passes its committer identity inline.

After rendering, watch each GIF with `qlmanage -p docs/images/<name>.gif &`.
Preview.app shows only a static first frame and is not a substitute.

See the `vhs-recording` skill for the general recording workflow. It comes
from the `tui-utils` plugin (see the top of this file) and is shared with
rolomux, boomerang, and bouncer: fix it there, never here.
