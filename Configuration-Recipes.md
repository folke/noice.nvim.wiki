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
    routes = {
      {
        filter = {
          event = "cmdline",
          find = "^%s*[/?]",
        },
        view = "cmdline",
      },
    },
  })

```
