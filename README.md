# nvim-config

My Neovim setup: a single-file `init.lua` using [lazy.nvim](https://github.com/folke/lazy.nvim).
Plugins install themselves on first launch, pinned to the versions in `lazy-lock.json`.
It also holds my [Ghostty](https://ghostty.org) terminal config (`ghostty/`) and a Kali
Linux style zsh prompt (`zsh/`), and my [tmux](https://github.com/tmux/tmux) config
(`tmux/`).

## Install on a new machine

```sh
# 1. Back up any existing config (skip if there is none)
mv ~/.config/nvim ~/.config/nvim.bak 2>/dev/null
mv ~/.local/share/nvim ~/.local/share/nvim.bak 2>/dev/null

# 2. Clone into the config folder
git clone https://github.com/DKim50/nvim-config.git ~/.config/nvim

# 3. Launch. lazy.nvim, the plugins, treesitter parsers and the
#    language servers (via Mason) all install themselves.
nvim
```

Once the first launch finishes, run `:Lazy restore` to make sure every plugin is at
the exact commit in `lazy-lock.json`, then restart.

### Ghostty (optional)

`ghostty/config.ghostty` makes Ghostty look like Terminal.app's Basic profile: same
font, see-through blurred background and padding (text is a touch bigger, 11.5).
Its color theme is one line, and `ghostty/themes/` holds custom themes (Kali Dark).
Link the folder into the place Ghostty looks, so the files in this repo are the
ones Ghostty reads (move any existing `~/.config/ghostty` out of the way first):

```sh
ln -s ~/.config/nvim/ghostty ~/.config/ghostty
```

If Ghostty was opened before the link existed, it made a starter file at
`~/Library/Application Support/com.mitchellh.ghostty/config.ghostty` (comments
only). Delete it so `Cmd ,` opens the file in this repo. Then quit and reopen
Ghostty. The font is *JetBrainsMono Orion* in its SemiBold weight, so text isn't
thin on non-Retina screens. Install it from `fonts/` first (see Orion file icons
below). Without it Ghostty falls back to its own font.

### Kali-style zsh prompt (optional)

`zsh/kali.zsh-theme` is an [oh-my-zsh](https://ohmyz.sh) theme: Kali Linux's
two-line prompt in Kali's colors, plus the git branch.

```
┌──(user㉿computer)-[~/.config/nvim]-[main ✗]
└─$
```

With oh-my-zsh installed, link the theme in:

```sh
ln -s ~/.config/nvim/zsh/kali.zsh-theme ~/.oh-my-zsh/custom/themes/kali.zsh-theme
```

then set `ZSH_THEME="kali"` in `~/.zshrc` and open a new tab. `~/.zshrc` itself
stays out of this repo, since it holds private keys.

### tmux (optional)

`tmux/tmux.conf` started as Omarchy's tmux config: prefix Ctrl-Space (Ctrl-b
also works), vi copy mode, the status bar at the top. The top left reads
`Tmux - <session name>`. Link it into the place tmux looks (move any existing
`~/.config/tmux/tmux.conf` or `~/.tmux.conf` out of the way first):

```sh
mkdir -p ~/.config/tmux
ln -s ~/.config/nvim/tmux/tmux.conf ~/.config/tmux/tmux.conf
```

Reload a running tmux with prefix then `q`. Prefix then `?` lists the keys using
an Omarchy command, so it only works on Omarchy.

## Requirements

macOS (Homebrew):

```sh
brew install neovim git ripgrep tree-sitter-cli node
brew install --cask font-jetbrains-mono-nerd-font
xcode-select --install   # C compiler, needed to build treesitter parsers
```

| Tool | Why |
| --- | --- |
| Neovim **0.12+** | nvim-treesitter's `main` branch requires it |
| git | lazy.nvim clones plugins |
| ripgrep (`rg`) | Telescope live grep (`<leader>fg`) |
| tree-sitter CLI + C compiler | builds treesitter parsers |
| node / npm | Mason installs `pyright`, `ts_ls` and the HTML, CSS and Emmet servers through npm |
| python3 (with `venv`) | Mason installs `debugpy` for the Python debugger (`<leader>b`) |
| A Nerd Font | file icons; set your terminal's font to *JetBrainsMono Nerd Font* |
| `claude-agent-acp` | Claude Code in the agent panel's chat view: `npm install -g @agentclientprotocol/claude-agent-acp` |

### Orion file icons

`ORION_ICONS = true` in `init.lua` swaps the Nerd Font icons for the Orion
IDE's icon set (`lua/orion_icons`). They live in a patched font, **JetBrainsMono
Orion**, which is ready-made in `fonts/` (every weight, Regular through
SemiBold). Install it on a new Mac with:

```sh
cp ~/.config/nvim/fonts/*.ttf ~/Library/Fonts/
```

then set your terminal's font to *JetBrainsMono Orion* (the Ghostty config
already does). Without it, set `ORION_ICONS = false` or the icons show as boxes.

The font is JetBrains Mono NL Nerd Font with the icons added, under the SIL Open
Font License (`fonts/OFL.txt`); the icon artwork's MIT notice is in
`fonts/ICONS-LICENSE.txt`. To change the icons, rebuild with
`sh tools/orion-icons/build.sh` (needs the Nerd Font above and the Orion repo),
which also updates `fonts/`. Each committed rebuild adds about 22 MB to the
repo's history, so only commit the fonts when the icons really changed.

Optional formatters for format-on-save (without them it falls back to the LSP formatter):

```sh
brew install stylua black prettier
```

On Linux, distro packages of Neovim are often too old; use the official release
tarball/AppImage or `brew` on Linux.

## Keymaps

Leader is `Space`.

| Keys | Action |
| --- | --- |
| `jk` (insert) | Exit insert mode |
| `<leader>w` / `<leader>q` | Write / quit |
| `<leader>x` | Close buffer, keep window layout |
| `Shift-H` / `Shift-L` | Previous / next buffer tab |
| `<leader><` / `<leader>>` | Move buffer tab left / right |
| `Ctrl-h/j/k/l` | Move between splits |
| `<leader>e` | Toggle file tree |
| `<leader>ff` `fg` `fb` `fr` `fh` `fs` | Find files, grep, buffers, recent, help, symbols |
| `gd` / `gr` / `K` | Definition / references / hover (LSP) |
| `<leader>rn` / `<leader>ca` / `<leader>d` | Rename / code action / show diagnostic |
| `Ctrl-y` / `Ctrl-n` / `Ctrl-p` (insert) | Accept / next / previous suggestion. Accepting expands Emmet (`!`, `ul>li*3`) |
| `Tab` / `Shift-Tab` (insert) | Jump to the next / previous blank in an expanded snippet |
| `<leader>gb` / `<leader>gp` | Git blame line / preview hunk |
| `<leader>rr` | Reload files changed on disk |
| `Ctrl-\` | Floating terminal |
| `<leader>aa` / `<leader>as` | Agent panel: open / close, swap chat ↔ terminal view |
| `<leader>ap` / `<leader>ac` | Agent panel: pick an agent, send the selection or file |
| `<leader>bb` / `<leader>bB` | Debug: toggle breakpoint / conditional breakpoint |
| `<leader>bc` `bn` `bi` `bo` | Debug: continue (start), next line, step into, step out |
| `F5` `F10` `F11` `F12` | Same as above (hold `fn` on a Mac laptop) |
| `<leader>bt` / `<leader>bu` / `<leader>be` | Debug: stop + close panels / toggle panels / evaluate under cursor |

Press `Space` and wait to see everything in the which-key popup.

## Keeping machines in sync

```sh
cd ~/.config/nvim
git pull                  # get changes from another machine
# then in nvim:  :Lazy restore   (match plugin versions to the lockfile)
# and in Ghostty: Cmd Shift ,     (reload its config)
# prompt changes show in a new terminal tab
```

After `:Lazy update` or editing `init.lua`, commit and push so other machines get it:

```sh
cd ~/.config/nvim
git add -A && git commit -m "Update config" && git push
```
