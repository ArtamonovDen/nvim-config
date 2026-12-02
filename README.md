# Neovim config

A Neovim 0.12+ setup for macOS with project search, a file tree, language-server navigation, completion, and format-on-save.

## Install on macOS

Install the Xcode Command Line Tools if you do not already have them. They provide the C compiler used to build Tree-sitter parsers.

```sh
xcode-select --install
```

Install [Homebrew](https://brew.sh/) if needed, then install the editor and search tools.

```sh
brew install neovim fzf ripgrep tree-sitter-cli
```

Put `init.lua` and `nvim-pack-lock.json` in `~/.config/nvim`, then launch Neovim with `nvim`.

On first launch, `vim.pack` installs the plugins using the revisions in [nvim-pack-lock.json](nvim-pack-lock.json), and Tree-sitter installs its parsers. This needs network access. `curl`, `tar`, a C compiler, and the Tree-sitter CLI must be available on `PATH`.

For icons, install a Nerd Font and select it in your terminal settings. Install tmux if you use pane navigation.

```sh
brew install --cask font-jetbrains-mono-nerd-font
brew install tmux
```

## Language tools

Install the shared EFM server for linting and formatting, then pick the rows for the languages you use. Save with `:w` to format once the relevant server has attached.

```sh
brew install efm-langserver
```

| Language | Navigation and completion | Format-on-save and linting | Install |
| --- | --- | --- | --- |
| Python | Pyright | Ruff formats and lints through EFM | `brew install pyright ruff` |
| Go | gopls | gofumpt and Revive through EFM | `brew install go gopls gofumpt revive` |
| C / C++ | clangd | clang-format and cpplint through EFM | Use Apple's `clangd` from the developer tools if available. Run `brew install clang-format pipx` and `pipx install cpplint`. |
| Rust | rust-analyzer via rustaceanvim | rustfmt via rust-analyzer | Install [Rust with rustup](https://rustup.rs/), then run `rustup component add rust-analyzer rustfmt rust-src`. |
| Lua | Lua Language Server | StyLua and Luacheck through EFM | `brew install lua-language-server stylua luacheck` |
| Shell / Bash | Bash Language Server | shfmt and ShellCheck through EFM | `brew install node shfmt shellcheck` and `npm install -g bash-language-server` |
| JavaScript / TypeScript / JSX / TSX | TypeScript Language Server | prettierd and eslint_d through EFM | `brew install node prettierd` and `npm install -g 'typescript@<7' typescript-language-server eslint_d` |
| Vue / Svelte | | prettierd and eslint_d through EFM | Use the same formatting and linting tools as JavaScript. |
| HTML / CSS / SCSS / JSON / JSONC / Markdown | | prettierd through EFM | `brew install prettierd` |
| C# | OmniSharp | | Run `:MasonInstall omnisharp` inside Neovim and install the .NET SDK required by your project. |

Run `pipx ensurepath` after installing cpplint if its command is missing, then open a fresh terminal. If `clangd` is unavailable, install LLVM with `brew install llvm` and put `$(brew --prefix llvm)/bin` on your shell's `PATH`. For CMake projects, `cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON` supplies clangd with the project's include paths and compiler flags when using a Makefiles or Ninja generator. Put a `.clang-format` file in the project to control its C/C++ formatting.

Mason is available via `:Mason` for installing tools from inside Neovim. Open a source file and run `:checkhealth vim.lsp` to see which servers actually attached. Use `:checkhealth nvim-treesitter` to diagnose parser setup.

## Everyday shortcuts

The leader key is the default backslash (`\`). Press the keys in order from Normal mode.

| Shortcut | Action |
| --- | --- |
| `<leader>e` | Toggle the file tree |
| `<leader>ff` | Find a file by name |
| `<leader>fg` | Search text across the project |
| `<leader>fb` | Find an open buffer |
| `<leader>fs` | Find functions, classes, and other workspace symbols via LSP |
| `Ctrl+]` | Go to definition when a language server is attached |
| `Ctrl+t` | Go back from a tag jump |
| `K` / `grr` / `grn` | Show documentation / find references / rename a symbol |
| `Ctrl+Space` / `Ctrl+y` | Open or accept completion in Insert mode |

The editor uses relative line numbers, highlights the current line, keeps undo history across sessions, and uses the system clipboard. Markdown and plain text get wrapping and spell checking.

## Markdown

Open a `.md` file to see styled headings, code blocks, tables, and checkboxes in Normal mode. Insert mode shows the Markdown source. Run `:RenderMarkdown toggle` to switch rendering on or off.

The renderer is installed on first launch and uses the configured `markdown` and `markdown_inline` Tree-sitter parsers. Select a Nerd Font in your terminal if icons display incorrectly.

## Plugins

| Plugin | What it provides |
| --- | --- |
| `melange-nvim` | Dark theme with a transparent background |
| `lualine.nvim` | Status line with mode, file info, and cursor position |
| `nvim-tree.lua` | File explorer |
| `fzf-lua` | Interactive file, text, buffer, and symbol search |
| `nvim-treesitter` | Syntax highlighting and folding for installed parsers |
| `render-markdown.nvim` | Inline Markdown rendering with styled headings, tables, code blocks, and checkboxes |
| `mini.nvim` | Text objects, commenting, surround edits, line movement, auto-pairs, indent guides, word highlighting, trailing-space tools, buffer removal, notifications, icons, key hints, and sessions |
| `nvim-ts-context-commentstring` | Comment syntax for embedded languages |
| `nvim-lspconfig` | Configurations for Neovim's built-in LSP client |
| `mason.nvim` | Installer for external development tools |
| `efmls-configs-nvim` | EFM integrations for external linters and formatters |
| `blink.cmp` | Completion and function signatures, pinned to the 1.x series |
| `rustaceanvim` | Rust language-server integration |
| `vim-tmux-navigator` | Navigation between Neovim splits and tmux panes |

The configured Tree-sitter parsers cover Lua, Vimscript, Vim help, Python, Bash, JavaScript, TypeScript, TSX, JSON, CSS, HTML, Go, Rust, C, C++, Markdown, and inline Markdown.

Use `:lua vim.pack.update()` to review and apply plugin updates.
