# Zate Bots

Zate’s bot artwork and design tokens. These files are visual assets, not agent implementations.

| Bot | Visual role | Base |
| --- | --- | --- |
| **Wisp** | Assistant | `#8d21d9` |
| **Tab** | Files | `#0538ed` |
| **Fern** | Support | `#00c776` |
| **Spark** | Planning | `#ffb900` |
| **Beat** | Voice | `#d10077` |
| **Ember** | Ideas | `#ff6506` |
| **Drift** | Research | `#00bed6` |
| **Flint** | Code review | `#521873` |
| **Thread** | Workflows | `#ff284e` |

- Open `preview.html` in a browser to see the full set. Use the Motion menu to try a loop.
- `static-svg/` contains nine standalone flat portraits.
- `bot-palette.css` provides Zate CSS custom properties.
- `bot-presets.json` records the character geometry, color values across five finishes, and motion names. The SVGs are static; use the motion files when you need animation.
- `motion/` contains 72 transparent animated WebP clips: eight states for each bot in the 2.5D finish. These are rendered exports, not the runtime renderer.
