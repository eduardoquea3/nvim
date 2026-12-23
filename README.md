# Neovim configuration

Personal Neovim setup for web, Python, Go and Rust on **Linux** and **Windows**, managed with [lazy.nvim](https://github.com/folke/lazy.nvim) and [Mason](https://github.com/mason-org/mason.nvim).

## Quick path

1. [Install the requirements](#requirements) for your system.
2. [Clone the configuration](#installation).
3. Run `nvim` and wait for plugins, parsers and tools to install.
4. Restart Neovim, then [verify](#verify).

## Requirements

| Tool | Why it is needed |
|------|------------------|
| Neovim **0.12+** | Required by `nvim-treesitter` (`main` branch) |
| `git` | Plugin installation |
| `gcc`, `make` | Compiles Tree-sitter parsers (`CC=gcc` is set in `init.lua`) |
| `tree-sitter` CLI 0.26.1+ | Builds parsers (do not install it with npm) |
| `curl`, `tar`, `unzip`, `gzip` | Mason downloads and HTTP requests |
| `ripgrep`, `fd` | Search and file pickers |
| Node.js and npm | Most language servers and Prettier |
| Python 3 with `pip` and `venv` | Ruff |
| Go | `gopls`, `gofmt`, `golangci-lint` |
| Rust (`rustup`) | `rustfmt` and Rust projects |
| `lazygit` | Git UI inside Neovim |
| A [Nerd Font](https://www.nerdfonts.com/) | Icons (Neovide uses `VictorMono Nerd Font Mono`) |

### Linux (Arch)

```sh
sudo pacman -S neovim git gcc make tree-sitter-cli curl unzip ripgrep fd \
  nodejs npm python go rustup lazygit ttf-victor-mono-nerd wl-clipboard
rustup default stable
```

- **Clipboard:** use `wl-clipboard` on Wayland, or `xclip` on X11.
- **Other distributions:** install the equivalent packages and check `nvim --version`, since some ship a version older than 0.12.

### Windows (Scoop)

```powershell
scoop bucket add extras
scoop bucket add nerd-fonts
scoop install neovim git gcc make tree-sitter curl unzip gzip 7zip ripgrep fd `
  nodejs-lts python go rustup lazygit pwsh VictorMono-NF-Mono
rustup default stable
```

- **Clipboard:** no extra tool is needed; Neovim ships with `win32yank`.
- **Terminal:** set its font to the Nerd Font you installed.

## Installation

Back up any existing configuration first.

**Linux**

```sh
git clone https://github.com/eduardoquea3/nvim.git ~/.config/nvim
nvim
```

**Windows (PowerShell)**

```powershell
git clone https://github.com/eduardoquea3/nvim.git $env:LOCALAPPDATA\nvim
nvim
```

## What gets installed automatically

| Manager | Installs |
|---------|----------|
| lazy.nvim | Plugins |
| Tree-sitter | Parsers |
| Mason | Language servers, formatters and linters |

Run `:Lazy` or `:Mason` to check progress.

## Manual extras

Install only what you use.

| Feature | Command or action |
|---------|-------------------|
| Biome (default JS/TS/JSON formatter and linter) | `npm install -g @biomejs/biome`, or add it to the project |
| Prisma language server | `npm install -g @prisma/language-server` |
| Supermaven completions | Run `:SupermavenUseFree` or `:SupermavenUsePro` |
| Image preview | ImageMagick and a terminal with the Kitty graphics protocol |

Projects with an Oxc config file (`.oxlintrc.json`, `.oxfmtrc.json`, ...) use `oxlint` and `oxfmt` instead of Biome.

## Verify

- [ ] `:checkhealth` reports no errors for the tools you use.
- [ ] `:Mason` shows no failed installations.
- [ ] `:ConformInfo` lists an available formatter for your file.
- [ ] Icons render correctly.

## Optional: full Windows toolset

<details>
<summary>Other applications I install with Scoop</summary>

```powershell
scoop bucket add extras
scoop bucket add versions
scoop install anydesk bat beekeeper-studio brave btop bun cacert composer dark delta `
  eza ffmpeg fnm fzf gh googlechrome imagemagick innounp jid jq lazydocker less lua `
  mysql ngrok obsidian php pnpm poppler postgresql postman superfile tre-command `
  ttyper unar unrar usql uv vscode wezterm wget yazi zip zoxide starship
```

</details>
