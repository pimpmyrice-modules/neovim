# neovim pimp-module

[PimpMyRice](https://github.com/daddodev/pimpmyrice) module for [Neovim](https://neovim.io), to use with the [pimp.nvim](https://github.com/daddodev/pimp.nvim) plugin.

## Set up

```bash
pimp module install neovim
```

On every theme apply the module writes `pimp.conf` to `$XDG_CONFIG_HOME/nvim`, which defaults to `~/.config/nvim`. It lists highlight groups and their colors. pimp.nvim applies them at startup and again whenever the file changes. The module runs on Linux only.

Install pimp.nvim with your plugin manager, for example with [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
    "daddodev/pimp.nvim",
    config = function()
        require("pimp").setup()
    end,
}
```

`Normal` has no background, so the terminal's background shows through.
