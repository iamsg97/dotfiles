# dotfiles

Personal dotfiles for **Pop!_OS / Ubuntu (apt)**, **Fedora (dnf)** and **macOS (Homebrew)**, built with reference to
[cetanu/dotfiles](https://github.com/cetanu/dotfiles) but adapted for:

- **apt, dnf or Homebrew** — `setup.sh` detects the platform at runtime (see [macOS](#macos))
- **fish** shell (macOS), **tmux** multiplexer
- your normal login shell (bash) — nothing here manages or replaces it
- toolchains for **Python, Rust, Go, TypeScript/Node and Java**

## Setup

```sh
git clone <this repo> ~/dotfiles   # or just use it in place
cd ~/dotfiles
./setup.sh
```

`setup.sh` is the single entry point: it installs every CLI tool and toolchain below, then symlinks the
configs into place. Run it as your **normal user, not with sudo** — it calls `sudo` itself, only for the
one step that needs it (apt/dnf packages); everything else installs into `$HOME`.

After that:
1. Open a new terminal (or `source ~/.bashrc`) to pick up the rustup/pyenv/fnm PATH changes
   `setup.sh` appends to `~/.bashrc` (in a guarded, idempotent block).
2. Set your terminal's font to
   **JetBrainsMono Nerd Font** (needed for the icons used by `lsd`).

Everything is idempotent — safe to re-run.

## What's in here

| File / dir | Purpose |
| --- | --- |
| `setup.sh` | Installs every CLI tool/toolchain, then symlinks configs into place |
| `fish/config.fish` | fish shell config (macOS): Homebrew, PATH, pyenv, fnm, pnpm, bun, zoxide — mirrors the `~/.zshrc` block |
| `gitconfig` | `delta` pager/diff, rebase-on-pull, vim as editor |
| `vim/vimrc` | Vim settings, linked to `~/.vimrc` |
| `ghostty/config.ghostty` | Ghostty look and keybindings (macOS; uses the Iosevka font, not installed by `setup.sh`) |
| `vscode/` | VS Code user `settings.json` and `keybindings.json` (macOS; extensions are not installed by `setup.sh`) |
| `tmux.conf` | `Ctrl + a` prefix, fast escape-time + true color, vi copy mode, `\|`/`-` splits (current path), Ctrl+arrow/vi-style pane nav, Alt+arrow window switching, ThePrimeagen's sessionizer bindings |
| `bin/tmux-sessionizer`, `bin/tmux-cht.sh` | [ThePrimeagen's](https://github.com/ThePrimeagen/tmux-sessionizer) project/session switcher and cheat.sh lookup, linked into `~/.local/bin` |
| `bin/dotfiles-bitbucket-sync.fish`, `githooks/` | Mirrors `main` to [Bitbucket](https://bitbucket.org/iamsg97/dotfiles) after every commit/pull (for machines where GitHub is blocked) — see [Bitbucket mirror](#bitbucket-mirror) |
| `tmux-sessionizer/` | Sessionizer search paths (`~/.config/tmux-sessionizer/tmux-sessionizer.conf`) and the cheat.sh language/command lists (`~/.tmux-cht-*`) |

## tmux quick reference

The config ([`tmux.conf`](tmux.conf), symlinked to `~/.tmux.conf`) uses **prefix `Ctrl + a`** (press it twice to send a
literal `Ctrl + a`, e.g. beginning-of-line in the shell) and is tuned for responsiveness and quick keyboard navigation: a 10ms escape-time (tmux's 500ms default
makes `<Esc>` feel laggy in terminal apps like vim), `tmux-256color` + RGB `terminal-overrides` for true
color, `focus-events` and `aggressive-resize` on, and vi-style copy mode. Mouse mode is also on, so
pane/window selection and resizing can be done by click and drag too.

### Keybindings

Prefix is `Ctrl + a` — press it, release, then the key below. Custom bindings from `tmux.conf`:

| Keybinding | Action |
| --- | --- |
| `prefix` then `\|` | Split pane **vertically** — side by side (new pane in the current path) |
| `prefix` then `-` | Split pane **horizontally** — stacked (new pane in the current path) |
| `Ctrl + ←/→/↑/↓` | Switch panes (no prefix needed) |
| `prefix` then `h`/`j`/`k`/`l` | Switch panes, vi-style (repeatable — hold prefix once, tap the letter again) |
| `prefix` then `H`/`J`/`K`/`L` | Resize the active pane in that direction (repeatable, 5 cells per tap) |
| `Alt + ←/→` | Previous / next window (no prefix needed) |
| `prefix` then `r` | Reload `~/.tmux.conf` |
| `prefix` then `c` / `,` / `&` | New window / rename window / kill window *(tmux defaults)* |
| `prefix` then `d` | Detach (session keeps running) |
| `prefix` then `[` | Enter copy mode (vi keys: `v` to select, `y` to copy, `q` to quit) |
| `prefix` then `f` | **tmux-sessionizer**: fuzzy-pick a project dir, jump to its session (created on first use) |
| `Ctrl + f` (fish prompt) | Same as above, outside tmux too (accept autosuggestions with `→` / `Ctrl + e` instead) |
| `prefix` then `A` / `P` / `O` | Jump straight to agentic-ai-course / personal-website / dotfiles sessions |
| `prefix` then `^` | Toggle to the last window |
| `prefix` then `i` | cheat.sh lookup (pick language/command, type query) in a new window |
| `prefix` then `D` | Open `TODO.md` in the current dir (fallback `~/todo.md`) in vim |

The sessionizer searches `~/`, `~/codebase` and `~/codebase/agentic-ai-course` (edit
`tmux-sessionizer/tmux-sessionizer.conf`). A `.tmux-sessionizer` file in a project (fish syntax — it is
`source`d into the new session's shell) runs automatically when its session is first created.

Windows and panes are **1-indexed** and windows renumber automatically when one is closed.

The `lazygit` binary is installed and on `PATH`; run it directly inside any git repo for the status/stage/
commit/branch/push-pull/log TUI (`?` for help, `q` to quit).

## Bitbucket mirror

GitHub (`origin`) is the primary remote; [bitbucket.org/iamsg97/dotfiles](https://bitbucket.org/iamsg97/dotfiles)
is a mirror for networks that block GitHub. `setup.sh` sets `git config core.hooksPath githooks`, so after
every commit on `main` (and every pull that changes it) the hooks run
[`bin/dotfiles-bitbucket-sync.fish`](bin/dotfiles-bitbucket-sync.fish) in the background. It adds a
`bitbucket` remote if missing and runs `git push bitbucket main` over SSH (your key must be added to
Bitbucket). Results go to `~/.local/state/dotfiles-sync.log`; a failed push also shows a macOS notification.
Pushing to GitHub stays manual (`git push`). Run the script by hand any time to re-sync.

On a machine without GitHub access: `git clone git@ssh.bitbucket.org:iamsg97/dotfiles.git ~/dotfiles && cd ~/dotfiles && ./setup.sh`.

## Notable deviations from the reference repo

- **Vim and VS Code settings only (no nvim/yazi/Emacs); fish only on macOS.** No editor is installed by this
  repo; it only links their config files. `setup.sh` appends a small guarded block
  to `~/.bashrc` (rustup/pyenv/fnm/zoxide init) since those tools need to be sourced into an
  interactive shell to work; everything else that installs into `~/.local/bin` relies on that directory
  already being on `PATH` by default on Ubuntu/Fedora.
- **tmux instead of zellij** — the multiplexer config comes from
  [iamsg97/dotfiles](https://github.com/iamsg97/dotfiles) (`.tmux.conf`/`.tmux.config`) and installs from
  apt/dnf.
- **Dropped macOS/author-specific bits**: Homebrew/OrbStack, `opam`, the `cloudtoken` sourcing, the
  Wireshark.app alias, and the `dog` alias (DNS lookup tool we didn't install).
- **Trimmed the curated CLI tool list**: kept `bat`, `lsd`, `ripgrep`, `fd`, `fzf`, `zoxide`, `git-delta`,
  `lazygit`, `dua-cli`, `hyperfine`, `git-cliff`, `gh`. Skipped the more author-specific niche tools
  (`jwt-ui`, `jless`, `envio`, `gitlogue`, `ducker`, `flamelens`, `csvlens`,
  `git-interactive-rebase-tool`).
- **`gitconfig` is actually symlinked** by `setup.sh` — the reference repo's install script never linked
  its own `gitconfig`.

## macOS

Install the Xcode Command Line Tools (`xcode-select --install`) and [Homebrew](https://brew.sh) first;
`setup.sh` then needs no sudo. On macOS it:

- installs everything with `brew`, including the tools Linux pulls from installers/release assets
  (`pyenv`, `fnm`, `pnpm`, `bun`, `lazygit`) and the `font-jetbrains-mono-nerd-font` cask;
- writes the guarded init block to **`~/.zshrc`** (zsh is the macOS login shell), with `brew shellenv`
  and the keg-only `openjdk@21` on `PATH`;
- skips `xclip`/`wl-clipboard` (macOS has `pbcopy`/`pbpaste`).

The macOS path runs under `/bin/bash` 3.2, so keep it free of bash 4+ features.

## Fedora vs. Ubuntu package differences

`setup.sh` handles these automatically; they're listed here because they're the non-obvious part of the
dnf branch.

| Ubuntu (apt) | Fedora (dnf) | Note |
| --- | --- | --- |
| `build-essential` | `gcc gcc-c++ make patch` | no metapackage equivalent |
| `bat`, `fd-find` | `bat`, `fd-find` | Fedora keeps the upstream binary names, so the `batcat`/`fdfind` shims into `~/.local/bin` are **apt-only** |
| `p7zip-full` | `7zip` | p7zip was retired from Fedora |
| `ffmpeg` | `ffmpeg-free` | the Fedora-repo build; avoids pulling in RPM Fusion |
| `openjdk-21-jdk` | `java-25-openjdk-devel` | Fedora 44 has no JDK 21 |
| `libssl-dev`, `zlib1g-dev`, … | `openssl-devel`, `zlib-devel`, … | pyenv build deps, per the pyenv wiki's Fedora list |
| apt: add GitHub's apt repo for `gh` | `gh` from Fedora's own repos | `gh` isn't in default Ubuntu repos |

## Languages / toolchains installed

- **Python**: `pyenv` (latest 3.12.x as global) + `pipx`, `poetry`, `uv`, `ruff`. The version is resolved
  at install time rather than hard-pinned — old patch releases stop building against current gcc/openssl.
  Override with `PY_VERSION=3.12.4 ./setup.sh`.
- **Rust**: `rustup` stable toolchain + curated cargo tools (`dua-cli`, `git-cliff`).
- **Go**: `golang-go` (apt) / `golang` (dnf).
- **Node/TypeScript**: `fnm` (latest LTS), plus **pnpm** and **bun** (with `bunx`). Both are installed
  from their GitHub release assets into `~/.local/bin` rather than via their official `curl | bash`
  installers, since those installers append PATH exports to whatever shell rc file they detect.
- **Java**: `openjdk-21-jdk` on apt, `java-25-openjdk-devel` on dnf (Fedora 44 no longer ships JDK 21).
- **C/C++**: `build-essential`/`gcc gcc-c++` plus `clang`.
