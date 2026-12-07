https://louilinz.github.io/dynamics-ui/

# Dynamics UI

A lightweight, dependency-free CSS design system inspired by Microsoft Dynamics — built around a high-contrast black-on-white aesthetic, sharp `0px` geometry, `Segoe UI` typography, and a user-customizable accent color.

## Structure

```text
dynamics-ui/
├── dynamics-ui.css   # Complete stylesheet (tokens, layouts, and components)
├── styleguide.html   # Interactive component catalog and live accent tester
└── README.md         # Documentation and usage guidelines

```

## Core Principles

* **Typography:** `'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, sans-serif`
* **Geometry:** `0px` border-radius with crisp `1px solid #000000` borders
* **Layout Modes:**
* `body.layout-app` — Top bar (`48px`) + collapsible sidebar (`250px` / `50px`) for admin panels and internal portals.
* `body.layout-public` — Top bar only (`48px`) for public-facing storefronts and showcases.


* **Responsiveness:** Breakpoint at `768px` (content padding shifts from `32px 48px` to `16px`, sidebar converts to a slide-out drawer with a mobile bottom navigation bar).

## Color Tokens

| Token | Default | Usage |
| --- | --- | --- |
| `--color-bg` | `#FFFFFF` | Primary page and card background |
| `--color-text` | `#000000` | Text, borders, and top bar |
| `--color-hover` | `#EDEBE9` | Table row and secondary button hover |
| `--color-highlight` | `#CE1522` | Accent color (user-configurable) |

### Recommended Accent Presets

* Crimson: `#CE1522`
* Dynamics Blue: `#0078D4`
* Forest Green: `#107C10`
* Royal Purple: `#5C2D91`
* Burnt Orange: `#D83B01`

## Quick Start

1. Include `dynamics-ui.css` in your project:

```html
<link rel="stylesheet" href="dynamics-ui.css">

```

2. Override the accent color if desired:

```css
:root {
    --color-highlight: #0078D4;
}

```

3. Open `styleguide.html` in any browser to preview all components, test custom accent colors, and switch between `Admin` and `Public` layout modes.

```

```