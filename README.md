# Modular Bar

A drop-in replacement bar plugin for Omarchy (`omarchy-shell`) that upgrades the default bar into a **5-section anchored layout** with **free placement anywhere along the bar**, **dynamic custom snap clusters**, and **midpoint alignment guides**.

Works with every built-in and third-party Omarchy bar widget out of the box, preserves your existing `~/.config/omarchy/shell.json` layout, and follows your Omarchy theme, font, animations, and bar background (`none`, `glassy`, `opaque`) live.

## Features

- **5 Anchored Snap Sections**:
  - `left` — anchored to the start edge (0%)
  - `centerBegin` — anchored at **25%**
  - `center` — anchored at **50%**
  - `centerEnd` — anchored at **75%**
  - `right` — anchored to the end edge (100%)
- **Anchored Cluster Centers**: In `centerBegin`, `center`, `centerEnd`, and every custom cluster, one widget stays pinned to the anchor while neighboring widgets expand symmetrically on either side.
- **Free Placement Anywhere**: Drag any widget into empty space along the bar to drop it at that exact normalized position (`freePos: 0.0–1.0`), creating a new custom snap cluster that adapts automatically across monitor resolutions.
- **Dynamic Custom Snap Clusters**: Drag another widget close to any freely placed widget to snap it into that custom cluster—before or after the anchored widget.
- **Midpoint Alignment Guides**: While dragging a widget, subtle themed guide dots appear at the exact midpoints between occupied clusters (and bar edges) and highlight in your theme accent color when you snap to them.
- **Full Omarchy Bar Parity**:
  - Supports `top`, `bottom`, `left`, and `right` bar positions (horizontal and vertical layouts).
  - Supports multi-monitor setups and display cutout / notch fallback (`besideRight`).
  - Supports drag-off-bar widget removal, bar edge dragging, background double-click cycling, tooltips, popups, system tray drawer, and Quake console blending.

## Dependencies

None. Modular Bar is pure QML/JavaScript built directly on Omarchy's native Quickshell (`omarchy-shell`) runtime and `qs.Commons` / `qs.Ui` components.

## Installation

Install from GitHub and switch the active bar to Modular Bar:

```bash
omarchy plugin add https://github.com/dchristensen8/omarchy-modular-bar --enable
omarchy bar use dchristensen8.modular-bar
```

Your existing widget layout in `~/.config/omarchy/shell.json` is preserved automatically—no manual config migration is required.

## Usage

### Drag and Drop

- **Reorder or move into a section**: Drag any widget near `left`, 25% (`centerBegin`), 50% (`center`), 75% (`centerEnd`), `right`, or any existing custom cluster to snap into it.
- **Place freely**: Drop a widget in open bar space away from existing clusters to create a new custom cluster at that exact fractional position.
- **Snap to midpoints**: While dragging, drop near any midpoint guide dot to align a widget evenly between two neighboring clusters.
- **Remove a widget**: Drag a widget off the bar and release.
- **Move bar edge / cycle background**: Same as the built-in bar—drag empty bar space to move to `top`, `bottom`, `left`, or `right`, or double-click empty bar space to cycle `none` / `glassy` / `opaque`.

### Optional `shell.json` Entry Properties

Modular Bar reads standard `bar.layout` sections in `~/.config/omarchy/shell.json` and supports two optional per-widget properties (managed automatically when you drag widgets):

- `"centered": true` — Pins that widget as the anchor of its `centerBegin`, `center`, `centerEnd`, or custom `freePos` cluster. If omitted, the middle widget of the cluster is centered automatically.
- `"freePos": 0.625` — Places the widget at a normalized fraction (`0.0` to `1.0`) along the bar. Multiple widgets sharing the same `freePos` form a custom snap cluster.

Example snippet (using built-in Omarchy widgets):

```json
{
  "bar": {
    "id": "dchristensen8.modular-bar",
    "position": "top",
    "background": "glassy",
    "layout": {
      "left": [
        { "id": "omarchy.menu" },
        { "id": "omarchy.workspaces" }
      ],
      "centerBegin": [
        { "id": "omarchy.media", "centered": true }
      ],
      "center": [
        { "id": "omarchy.clock", "centered": true }
      ],
      "centerEnd": [
        { "id": "omarchy.weather", "centered": true }
      ],
      "right": [
        { "id": "omarchy.tray" },
        { "id": "omarchy.network" },
        { "id": "omarchy.audio" },
        { "id": "omarchy.power" }
      ]
    }
  }
}
```

## Removal

To switch back to the built-in Omarchy bar and remove the plugin:

```bash
omarchy bar reset
omarchy plugin remove dchristensen8.modular-bar
```

## License & Attribution

MIT License — see [LICENSE](LICENSE).  
Cloned from and built on top of Omarchy's first-party `omarchy.bar` plugin (MIT License, Copyright (c) David Heinemeier Hansson).
