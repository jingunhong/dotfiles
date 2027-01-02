# dotfiles

Terminal-first dev environment managed by [chezmoi](https://chezmoi.io):
macOS terminal frontend → SSH → remote tmux → Neovim / Claude Code / shell.
tmux on the remote host is the session persistence layer; everything installs
into `$HOME` — no root needed anywhere.

| Concern | Tool |
|---|---|
| Dotfiles | chezmoi |
| Multiplexer | tmux (system package, or static binary pinned to 3.6b in `~/.local/bin` on no-root SLE) |
| Runtimes + CLI tools | mise (python, node, neovim ≥ 0.12, ripgrep, fd, fzf, delta, gh, uv, tree-sitter; Java and agy on macOS) |
| Editor | Neovim, kickstart-derived config on `vim.pack` (fzf-lua, oil.nvim, gitsigns, mason; clangd + basedpyright + ruff + rust-analyzer) |
| Diff review | delta as git pager |
| macOS Homebrew | GUI apps, fonts, tmux, ffmpeg, and the Android SDK tools ONLY |

## Setup

On any fresh machine (Linux or macOS):

```sh
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply jingunhong/dotfiles
```

This installs chezmoi into `~/.local/bin` (the `/lb` suffix; the default
installs into `./bin`), clones this repo, prompts once for
the machine role and git identity, applies all dotfiles, installs mise, runs
`mise install` for the whole toolchain, and installs the coding agents (Claude
Code and the Codex CLI). Safe to re-run.

You will be prompted for:

- **Machine role** — one of:
  - `suse` — SUSE Linux Enterprise host, no root; a static tmux (pinned to
    3.6b, see the checks script for why) is downloaded to `~/.local/bin` if
    the system has none
  - `ubuntu` — small Ubuntu VM (limited RAM; footprint kept light)
  - `mac` — macOS
- **Git author name / email** — written into `~/.gitconfig`

Non-interactive (e.g. provisioning scripts):

```sh
sh -c "$(curl -fsLS get.chezmoi.io/lb)" -- init --apply jingunhong/dotfiles \
  --promptString "Machine role (suse / ubuntu / mac)=ubuntu" \
  --promptString "Git author name=Jingun Hong" \
  --promptString "Git author email=jingun.hong@gmail.com"
```

Then restart your shell (or `exec $SHELL -l`) so mise activation takes effect,
and start Neovim once — `vim.pack` clones plugins and mason installs the LSP
servers (clangd, basedpyright, ruff) on first launch. rust-analyzer comes with
Rust, from mise.

**Coding agents** — Claude Code and the Codex CLI are installed by the
bootstrap through their native installers, not mise
(`run_once_after_28-install-codex`, `run_once_after_29-install-claude-code`).
Both land in `~/.local/bin` and need no root; each is skipped when its command
is already on `PATH`. If a download is blocked, the apply still completes and
prints the command to retry by hand:

```sh
curl -fsSL https://claude.ai/install.sh | bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

### Prerequisites the bootstrap checks but does not install

- **C compiler** (`cc`/`gcc`/`clang`) — needed by nvim-treesitter to build
  parsers. macOS: `xcode-select --install`. Ubuntu:
  `sudo apt install build-essential`. SLE without root: request via your
  admin/dev-tools channel.
- **tmux** on Ubuntu — `sudo apt install tmux`. (On `suse` the bootstrap
  installs a static binary automatically; on `mac` it comes via the Homebrew
  step below.)

### macOS extras (Homebrew: GUI apps, fonts, tmux, ffmpeg, Android SDK tools)

If Homebrew is present, the bootstrap installs these automatically
(`run_once_after_25-macos-apps`); otherwise install brew first
(https://brew.sh), then:

```sh
brew install tmux ffmpeg
brew install --cask ghostty stats font-caskaydia-cove-nerd-font font-caskaydia-mono-nerd-font font-d2coding android-commandlinetools
```

Ghostty is the terminal frontend, configured by the managed
`~/.config/ghostty/config`: CaskaydiaMono Nerd Font (Cascadia Code) with
D2Coding for Hangul, **bold as the default weight**. All
multiplexing/persistence lives in the remote tmux, so the frontend stays a thin, fast client.

**Important:** CLI dev tools are owned by mise, not brew. If brew-installed
duplicates exist (node, python, ripgrep, fd, fzf, delta, neovim, …),
uninstall them — e.g. `brew uninstall neovim ripgrep` — or make sure
`~/.local/share/mise` shims/activation precede `/opt/homebrew/bin` in `PATH`
(the shipped `.zshrc` already orders it that way for interactive shells).

## Daily use

```sh
chezmoi edit ~/.tmux.conf      # edit the source of a managed file
chezmoi diff                   # preview pending changes
chezmoi apply                  # apply them
chezmoi update                 # pull latest from this repo + apply
chezmoi cd                     # drop into the repo checkout
```

### Add or upgrade a tool

Edit the global mise config and apply; a changed tool list also runs
`mise install`:

```sh
chezmoi edit ~/.config/mise/config.toml
chezmoi apply
```

### Change the machine role or git identity

Answers are cached in `~/.config/chezmoi/chezmoi.toml`; re-prompt with:

```sh
chezmoi init --data=false   # asks the questions again
chezmoi apply
```

## Verify an install

```sh
chezmoi apply --dry-run --verbose        # should print nothing (idempotent)
mise doctor
for t in nvim rg fd fzf delta uv tree-sitter; do mise which $t; done
nvim '+checkhealth' # then :q — look for vim.pack / lsp / treesitter status
git log -p          # should page through delta
tmux                # split panes: prefix is C-a; C-a | vertical, C-a - horizontal
tmux show -g focus-events   # must be "on" (Neovim autoread of agent edits)
```

LSP expectations: Python files attach basedpyright + ruff, and Rust files
rust-analyzer, out of the box; C++ needs a `compile_commands.json` in the project root for clangd.

## Layout

```
.chezmoiroot                   # source root is home/
home/
├── .chezmoi.toml.tmpl         # role + git identity prompts (asked once)
├── .chezmoiignore             # .zshrc only on macOS, .bashrc only on Linux
├── dot_tmux.conf              # C-a prefix, vi copy mode, focus-events on
├── dot_gitconfig.tmpl         # delta as pager, gh for GitHub credentials
├── dot_bashrc.tmpl            # Linux shells
├── dot_zshrc.tmpl             # macOS
├── dot_config/
│   ├── shell/common.sh        # shared aliases/env for both shells
│   ├── mise/config.toml       # the global toolchain — edit to add tools
│   ├── nvim/init.lua          # single-file kickstart-derived config
│   └── ghostty/config         # macOS-only terminal frontend (bold Caskaydia)
└── .chezmoiscripts/
    ├── run_once_before_10-install-mise.sh.tmpl
    ├── run_once_after_20-mise-install.sh.tmpl
    ├── run_once_after_25-macos-apps.sh.tmpl           # brew: apps, fonts, tmux, ffmpeg, Android
    ├── run_once_after_28-install-codex.sh.tmpl        # Codex CLI native installer
    ├── run_once_after_29-install-claude-code.sh.tmpl  # Claude Code native installer
    └── run_once_after_30-checks.sh.tmpl               # compiler/tmux checks
```
