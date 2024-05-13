# Presets

Noice now supports a number of the recipes below as a preset, so no need to copy the code.

```lua
require("noice").setup({
    presets = {
      -- you can enable a preset by setting it to true, or a table that will override the preset config
      -- you can also add custom presets that you can enable/disable with enabled=true
      bottom_search = false, -- use a classic bottom cmdline for search
      command_palette = false, -- position the cmdline and popupmenu together
      long_message_to_split = false, -- long messages will be sent to a split
      inc_rename = false, -- enables an input dialog for inc-rename.nvim
    }
})
```

## Show @recording messages

Show as a notify message

```lua
  local noice = require("noice")
  noice.setup({
    routes = {
      {
        view = "notify",
        filter = { event = "msg_showmode" },
      },
    },
  })
```

Or show in the statusline

```lua
require("lualine").setup({
  sections = {
    lualine_x = {
      {
        require("noice").api.statusline.mode.get,
        cond = require("noice").api.statusline.mode.has,
        color = { fg = "#ff9e64" },
      }
    },
  },
})
```

## Display the Cmdline and Popupmenu Together

![image](https://user-images.githubusercontent.com/292349/193823421-05ca391a-aa31-4ede-b3e0-f27bc74cec7e.png)

```lua
  require("noice").setup({
    views = {
      cmdline_popup = {
        position = {
          row = 5,
          col = "50%",
        },
        size = {
          width = 60,
          height = "auto",
        },
      },
      popupmenu = {
        relative = "editor",
        position = {
          row = 8,
          col = "50%",
        },
        size = {
          width = 60,
          height = 10,
        },
        border = {
          style = "rounded",
          padding = { 0, 1 },
        },
        win_options = {
          winhighlight = { Normal = "Normal", FloatBorder = "DiagnosticInfo" },
        },
      },
    },
  })
```

## Classic Cmdline

![image](https://user-images.githubusercontent.com/292349/193685528-5622339d-f620-489e-ab05-178e868619dd.png)

```lua
  require("noice").setup({
    cmdline = {
      view = "cmdline",
    },
  })
```

## Hide `written` messages

```lua
  require("noice").setup({
    routes = {
      {
        filter = {
          event = "msg_show",
          kind = "",
          find = "written",
        },
        opts = { skip = true },
      },
    },
  })
```

## Clean `cmdline_popup`

![image](https://user-images.githubusercontent.com/292349/193680893-1bbc96d6-0747-481b-b9fa-ceb32ea27c27.png)

```lua
  require("noice").setup({
    views = {
      cmdline_popup = {
        border = {
          style = "none",
          padding = { 2, 3 },
        },
        filter_options = {},
        win_options = {
          winhighlight = "NormalFloat:NormalFloat,FloatBorder:FloatBorder",
        },
      },
    },
  })
```

## Use a Classic Bottom Cmdline for Search

![image](https://user-images.githubusercontent.com/292349/193684846-b9b01dc8-377d-4960-8ae4-083a0d5c5581.png)

```lua
  require("noice").setup({
    cmdline = {
      format = {
        search_down = {
          view = "cmdline",
        },
        search_up = {
          view = "cmdline",
        },
      },
    },
  })
```

## Hide Search Virtual Text

```lua
  require("noice").setup({
    routes = {
      {
        filter = {
          event = "msg_show",
          kind = "search_count",
        },
        opts = { skip = true },
      },
    },
  })
```

## Hide `written` messages

```lua
  require("noice").setup({
    routes = {
      {
        filter = {
          event = "msg_show",
          kind = "",
          find = "written",
        },
        opts = { skip = true },
      },
    },
  })
```

## Clean `cmdline_popup`

![image](https://user-images.githubusercontent.com/292349/193680893-1bbc96d6-0747-481b-b9fa-ceb32ea27c27.png)

```lua
  require("noice").setup({
    views = {
      cmdline_popup = {
        border = {
          style = "none",
          padding = { 2, 3 },
        },
        filter_options = {},
        win_options = {
          winhighlight = "NormalFloat:NormalFloat,FloatBorder:FloatBorder",
        },
      },
    },
  })
```

## Hide Search Virtual Text
```lua
  require("noice").setup({
    routes = {
      {
        filter = {
          event = "msg_show",
          kind = "search_count",
        },
        opts = { skip = true },
      },
    },
  })
```

## Ignore certain lsp servers for progress messages

```lua
    require("noice").setup({
      routes = {
        {
          filter = {
            event = "lsp",
            kind = "progress",
            cond = function(message)
              local client = vim.tbl_get(message.opts, "progress", "client")
              return client == "lua_ls"
            end,
          },
          opts = { skip = true },
        },
      },
    })
```