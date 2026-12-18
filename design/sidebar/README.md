# Sidebar

The final design for Gerb's app sidebar: an icon rail that switches sections, and a panel that lists what's inside the open section.

Open `sidebar.html` in a browser. It has no build step and no dependencies. Click the rail icons and list items, hide the panel from the main area, and switch themes with the sun/moon button or **Shift+X**.

| Dark | Light |
| --- | --- |
| ![Dark theme](dark.png) | ![Light theme](light.png) |

## Layout

- **Rail (64px):** Wisp logo, New chat, then Chats, Projects, Bots, Diagrams, Database, Finances. A gap separates the integrations, GitHub and Plugins. Theme toggle, settings and account sit at the bottom.
- **Panel (256px):** the section title with a **+** button, then grouped lists (for example, Projects has Active and Archived, with counts).
- **Main:** a breadcrumb (`Projects / gerb`) and a button that hides or shows the panel.

All list items are sample data.

## Theme tokens

Every color is a CSS custom property on `:root`, so a theme is just a different set of values. Dark greys were sampled from the Codex-style reference. Hermes Agent doesn't publish its colors, so light is a close match, not exact values.

| Token | Dark | Light |
| --- | --- | --- |
| `--outer` | `#151515` | `#F0F0EE` |
| `--rail` | `#1F1F1F` | `#F6F6F4` |
| `--rail-active` | `#313131` | `#E8E8E5` |
| `--panel` | `#171717` | `#FBFBFA` |
| `--row-active` | `#262626` | `#EFEFEC` |
| `--main` | `#0A0A0A` | `#FFFFFF` |
| `--title` | `#F5F5F5` | `#111111` |
| `--item` | `#D4D4D4` | `#3A3A3A` |
| `--label` | `#8F8F8F` | `#6B6B6B` |

## Details

- **Font:** Instrument Sans (Google Fonts).
- **Icons:** [Hugeicons](https://hugeicons.com) free set (MIT), 1.5px stroke on a 24px grid. The SVG paths are inlined in the page.
- **Logo:** Wisp, black and white only.
- **Hover:** each icon has its own small spring motion. All motion turns off when the system's reduced-motion setting is on.
