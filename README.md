# Max's dotfiles

macOS dotfiles managed with [zinit](https://github.com/zdharma-continuum/zinit),
[Starship](https://starship.rs/), and a versioned [Brewfile](./Brewfile).

## Setup on a new machine

1. **Xcode Command Line Tools**
   ```sh
   xcode-select --install
   sudo xcodebuild -license
   ```
2. **SSH key** — create one and add it to GitHub → `Settings` → `SSH and GPG Keys` → `New SSH key`.
3. **Clone this repo** to `~/dotfiles`:
   ```sh
   git clone git@github.com:maxhakansson/dotfiles.git ~/dotfiles
   ```
4. **Homebrew + packages** — this setup keeps Homebrew in `~/.homebrew` (PATH configured in `.exports`):
   ```sh
   mkdir -p ~/.homebrew && curl -L https://github.com/Homebrew/brew/tarball/master | tar xz --strip 1 -C ~/.homebrew
   export PATH="$HOME/.homebrew/bin:$HOME/.homebrew/sbin:$PATH"
   brew bundle --file="$HOME/dotfiles/Brewfile"
   ```
5. **Symlink the dotfiles**
   ```sh
   cd ~/dotfiles && ./symlink-setup.sh
   ```
   This links all root dotfiles plus `bin/`, `starship.toml` → `~/.config/starship.toml`,
   `.ssh/config`, `crontab`, and `Brewfile`. It prompts before overwriting anything.
6. **Private config** — create your gitignored local git identity:
   ```sh
   $EDITOR ~/.gitconfig.local   # [user] name/email, tokens, work overrides
   touch ~/.extra                # private aliases/exports, sourced by .zshrc
   ```
7. **macOS defaults** (review before running):
   ```sh
   ./macos.sh
   ```
8. **Cron jobs**
   ```sh
   env EDITOR=nano crontab ~/dotfiles/crontab   # see cron/ folder
   ```

For migrating an existing machine, read and run parts of
`setup-a-new-machine.sh` — it's a copy-paste checklist, not a script to run
in one go.

## What's in here

### Shell
* `.zshrc` — zinit plugin manager (zsh-completions, autosuggestions, syntax-highlighting, fzf-tab), atuin history, zoxide, fnm, jenv, direnv, starship
* `.aliases` / `.functions` / `.exports` / `.extra` — sourced by `.zshrc` in that order; `.extra` is your private, gitignored overrides
* `starship.toml` → `~/.config/starship.toml`

### Installation
* `Brewfile` — the single source of truth for Homebrew packages (`brew bundle`)
* `symlink-setup.sh` — creates all symlinks (safe to re-run)
* `setup-a-new-machine.sh` — manual checklist for migrating machines
* `macos.sh` — macOS system defaults (review before running!)
* `dock.sh` — dock setup

### Git
* `.gitconfig` — shared config; identity lives in `~/.gitconfig.local` (gitignored)
* `.gitignore_global` / `.gitattributes`
* `bin/git-delete-merged-branches`, `bin/git-overwritten` — git subcommands

### Misc
* `bin/` — one-off scripts (wifi-password, imgcat, roku, DNS switchers), on `$PATH` via `.exports`
* `cron/` + `crontab` — scheduled jobs
* `prefs/` — iTerm2/Raycast preference backups
* `raycast/` — Raycast script commands
* `docs/` — notes, including `homebrew-migration.md`

## Maintenance

* Install/update packages by editing `Brewfile`, then `brew bundle`
* Update zinit plugins with `update_all` (in `.functions`)
* `~/.extra` and `~/.gitconfig.local` never get committed — keep machine-specific and private stuff there
