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