# opencode TUI Config Reference

Full reference for TUI configuration (`tui.json`). Schema: `https://opencode.ai/tui.json`

## File Locations

| Location | Path |
|----------|------|
| Global | `~/.config/opencode/tui.json` or `tui.jsonc` |
| Project | `.opencode/tui.json` or `.opencode/tui.jsonc` |
| Custom | `OPENCODE_TUI_CONFIG` env var |

## Top-Level Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `$schema` | `string` | — | Use `"https://opencode.ai/tui.json"` |
| `theme` | `string` | `"opencode"` | UI theme name |
| `keymap` | `KeymapConfig` | — | Keyboard shortcut configuration |
| `keybinds` | `object` | — | **Deprecated** — use `keymap` |
| `scroll_speed` | `number` | `3` | Scroll speed multiplier |
| `scroll_acceleration` | `ScrollAcceleration` | — | macOS-style scroll acceleration |
| `diff_style` | `"auto" \| "stacked"` | `"auto"` | Diff rendering style |
| `mouse` | `boolean` | `true` | Enable mouse capture |

## Built-in Themes

`opencode`, `tokyonight`, `everforest`, `ayu`, `catppuccin`, `catppuccin-macchiato`, `gruvbox`, `kanagawa`, `nord`, `matrix`, `one-dark`, `system`

## Custom Themes

Place `.json` files in:
- `~/.config/opencode/themes/`
- `.opencode/themes/`

Schema: `https://opencode.ai/theme.json`

### Theme colors

| Category | Properties |
|----------|-----------|
| Core | `primary`, `secondary`, `accent`, `error`, `warning`, `success`, `info` |
| Text | `text`, `textMuted` |
| Background | `background`, `backgroundPanel`, `backgroundElement` |
| Border | `border`, `borderActive` |
| Diff | `diffAdded`, `diffRemoved` |
| Syntax | `syntaxKeyword`, `syntaxFunction`, `syntaxString`, `syntaxComment`, `syntaxNumber`, `syntaxType`, `syntaxVariable`, `syntaxOperator` |

### Color value types

| Type | Example |
|------|---------|
| Hex | `"#2E3440"` |
| ANSI index | `3` |
| Color reference | `"primary"` |
| Dark/light | `{"dark": "#000", "light": "#fff"}` |
| None | `"none"` |

## KeymapConfig

```jsonc
{
  "keymap": {
    "leader": "ctrl+x",
    "leader_timeout": 2000,
    "sections": {
      "global": { "action.name": "binding" },
      "session": { "action.name": "binding" }
    }
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `leader` | `string` | `"ctrl+x"` | Leader key prefix |
| `leader_timeout` | `number` | `2000` | Timeout in ms after leader |
| `sections` | `object` | — | Per-section key bindings |

### Keymap Sections

`global`, `session`, `prompt`, `input`, `autocomplete`, `dialog_select`, `dialog_actions`, `model`, `permission`, `question`, `plugins`, `home_tips`

### Binding value types

| Type | Example |
|------|---------|
| String | `"ctrl+p"` |
| Leader ref | `"<leader>n"` |
| Disable | `"none"` or `false` |
| Multiple | `["shift+return", "ctrl+return"]` |
| Advanced | `{"key": "ctrl+v", "preventDefault": false, "event": "press"}` |

### Key modifiers

`ctrl`, `shift`, `meta`, `super`, `hyper`

### Common keymap actions

#### Global
| Action | Default |
|--------|---------|
| `command.palette.show` | `ctrl+p` |
| `session.new` | `<leader>n` |
| `session.list` | `<leader>l` |
| `app.quit` | `ctrl+c` |

#### Session
| Action | Default |
|--------|---------|
| `session.compact` | `<leader>c` |

#### Input
| Action | Default |
|--------|---------|
| `input.submit` | `return` |
| `input.newline` | `shift+return` |
| `input.cancel` | `escape` |

## ScrollAcceleration

```jsonc
{
  "scroll_acceleration": {
    "enabled": true
  }
}
```

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `enabled` | `boolean` | `false` | Enable scroll acceleration |

## Complete Example

```jsonc
{
  "$schema": "https://opencode.ai/tui.json",
  "theme": "catppuccin-macchiato",
  "keymap": {
    "leader": "ctrl+x",
    "leader_timeout": 2000,
    "sections": {
      "global": {
        "command.palette.show": "ctrl+p",
        "session.new": "<leader>n",
        "session.list": "<leader>l"
      },
      "session": {
        "session.compact": "<leader>c"
      },
      "input": {
        "input.submit": ["return", "ctrl+return"],
        "input.newline": "shift+return"
      }
    }
  },
  "scroll_speed": 5,
  "scroll_acceleration": {
    "enabled": true
  },
  "diff_style": "auto",
  "mouse": true
}
```