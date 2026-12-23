# envman

An environment manager crafted to my needs.

## Installation

1. Clone envman to your home directory

   ```
   git clone https://github.com/kramerc/envman.git ~/.envman
   ```

2. Symlink envman to a directory in `$PATH`, (e.g., `~/.local/bin`)

   ```
   mkdir -p ~/.local/bin
   ln -s ~/.envman/bin/envman ~/.local/bin
   ```

3. Run envman

   ```
   envman
   ```

   The first run creates `~/.envmanrc` from the [template](templates/.envmanrc) and opens it in `$EDITOR`, or `vim` if that isn't set. See the [Configuration](#configuration) section below for options. Set `DOTFILES_REPO` to your own repo, as the template uses mine.

   envman continues once you quit the editor. To stop instead, make the editor exit with an error, such as with `:cq` in Vim.

## Updating

envman updates itself each time it runs, along with your dotfiles and plugins. If it can't, such as when you have conflicting local changes, it shows a warning and continues with the version you have.

## Configuration

envman can be configured in the `.envmanrc` file in your home directory. Boolean options should be set to `1` for true and `0` for false.

### dotfiles
* `DOTFILES_DIR` - Where to store managed dotfiles  
  **Default:** `~/.dotfiles`


* `DOTFILES_REPO` - Remote repository URL for dotfiles


* `DOTFILES` - Array of dotfiles to manage  
  These should be a list of files and paths without the leading `.`  
  The template uses every file at the root of the dotfiles repo, except for those starting with a `.`


* `VIM_DIR` - Path of `.vim`   
  **Default:** `~/.vim`


* `VIM_BUNDLE_DIR` - Path of `.vim/bundle`  
  **Default:** `~/.vim/bundle`


* `VUNDLE` - (Boolean) Whether to install Vundle if it's not present


* `VUNDLE_INSTALL_PLUGINS` - (Boolean) Whether to install any missing plugins listed in `.vimrc`

### tmux

* `TMUX_TPM_PLUGIN` - (Boolean) Whether to install Tmux Plugin Manager if it's not present


* `TMUX_TPM_INSTALL_PLUGINS` - (Boolean) Whether to install any missing plugins listed in `.tmux.conf`

### zsh

* `OH_MY_ZSH` - (Boolean) Whether to install oh-my-zsh if it's not present


* `OH_MY_ZSH_DIR` - Path to oh-my-zsh  
  **Default:** `~/.oh-my-zsh`


* `OH_MY_ZSH_CUSTOM_PLUGINS` - Array of custom oh-my-zsh plugins, all of which should be Git repos  
  The format for each entry is `name|url`


* `OH_MY_ZSH_CUSTOM_THEMES` - Array of custom oh-my-zsh themes, all of which should be direct raw links  
  The format for each entry is `name|url`

### alternatives

* `ALTERNATIVES` - Array of programs to register with `update-alternatives`, on Debian-based systems  
  The format for each entry is `name|link|path|priority`, where the priority defaults to `50`  
  Uses `sudo` when there is something to add, and skips an entry if its program isn't installed or its link belongs to something else
