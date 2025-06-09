# Installing plugins
Ascendance uses [lazy.nvim](https://github.com/folke/lazy.nvim), a package manager which is quite easy to get into. The bad thing is the configuration of plugins (it is a mess). Pretty much all neovim package managers are interchangeable (in term of packages, they all share the same repository), but lazy.nvim is more popular.

Head to where you copied the config. Go to /lua/plugins/. Either create a new <name>.lua file, or use any of the provided file.

## Reuse file
Assume that everyone reading this wiki has some knowledge of programming, put any plugin code you want to install into the return statement. For example: 

```
return {

    {

        "Zeioth/compiler.nvim",

        cmd = {"CompilerOpen", "CompilerToggleResults", "CompilerRedo"},

        dependencies = { "stevearc/overseer.nvim", "nvim-telescope/telescope.nvim" },

        opts = {},

    },

}
```

Plugin code can be found in any plugins you want to install. You can use [this migration guide](https://lazy.folke.io/usage/migration) for plugins that requires any other managers.

## New file
In the new file, create a return statement
```
return {

}
```
Then paste your plugin code inside that statement.

## Post 'declaration'
After you've 'declared' (written into lua file) your plugins, open neovim. Press 'q' to enter lazy.nvim menu. It will automatically install your plugins.

# Configuring plugins
Most plugin code has configurations on it.

Some plugins (e.g. markview) requires users to configure it on their own. To do that, go to where you've declared your plugins, search `config = function()`. Put your configurations inside that.

Some other plugins requires configuring inside the init file. Since we're using Lua (not Vimscript) this is much easier. Just paste the configuration inside the init file.