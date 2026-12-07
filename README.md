# LazyVim Fedora installer

Sets up [LazyVim](https://www.lazyvim.org) on Fedora.
Also prepares LazyVim for [Ruby](https://www.ruby-lang.org/en/) development.

Requirements:

- Fedora Workstation 45 or newer
- Both x86_64 and aarch64

## Installation procedure:

> [!WARNING]
> This deletes your existing NeoVim setup: `~/.config/nvim`, `~/.cache/nvim`, `~/.local/share/nvim`
> and `~/.local/state/nvim`. When Alacritty isn't installed yet it overwrites `~/.config/alacritty/alacritty.toml`.

Run the scripts from this directory:

- Run `./install-alacritty` to install the Alacritty terminal, make it the default terminal and uninstall gnome-terminal and ptyxis.
- Close this terminal and open Alacritty, so that the fonts and the theme activate.
- In Alacritty, run `./install`

## What this does

In the order the scripts run:

- Installs [Nerd Fonts](https://www.nerdfonts.com/) UbuntuMono and JetBrainsMono, which LazyVim needs to display all icons properly.
- Installs the Alacritty terminal and makes it the default terminal
  - JetBrainsMono Nerd Font, the catppuccin-latte theme
  - Adds a Super+Enter shortcut that opens Alacritty, and puts Alacritty in the dock instead of the old terminal
  - Uninstalls gnome-terminal and ptyxis
- Prepares NeoVim for Ruby development
  - Installs [Ruby](https://mvysny.github.io/ruby/) from dnf, unless already installed
  - Installs other packages so that gems install and update successfully
- Installs [NeoVim](https://neovim.io/) from dnf
  - Installs LazyGit and the LazyVim dependencies: fzf, ripgrep, fd-find, tree-sitter-cli, gcc
- Sets up LazyVim from the [LazyVim starter](https://github.com/LazyVim/starter)
  - The catppuccin-latte theme, fullscreen LazyGit
  - Enables the Lazy Extras `lang.ruby` ([more info](https://www.lazyvim.org/extras/lang/ruby)), `test.core`, `dap.core`,
    `coding.yanky`, `coding.mini-surround` (`gsr'"` turns Ruby `'string'` into `"string"`),
    and `lang.java` when `java` is on PATH

## Once the script finishes

- Run `nvim` from the Alacritty terminal and wait for it to install LazyVim
- Restart `nvim` - you're welcomed by the LazyVim welcome screen.
- Type in `:LazyHealth` to check everything's okay
- (Optional) toggle more Lazy Extras: press `x` on the main LazyVim screen

# Further reading

- [LazyVim for Ambitious Developers](https://lazyvim-ambitious-devs.phillips.codes/) does an excellent job explaining
  in layman's terms how LazyVim works. A great introduction to LazyVim, read this first.
- [Moving Blazingly Fast With The Core Vim Motions](https://www.barbarianmeetscoding.com/boost-your-coding-fu-with-vscode-and-vim/moving-blazingly-fast-with-the-core-vim-motions/)
  to learn how to work with Vim, when you're ready to ditch the mouse.
  - When you're ready to step up your vim game: [Practical Vim](https://pragprog.com/titles/dnvim2/practical-vim-second-edition/)
- [LazyVim for Intellij IDEA developers](https://mvysny.github.io/lazyvim-for-idea-devs/) - if you already
  know IDEA, this will help you learn LazyVim the IDE part faster.


