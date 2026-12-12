# Case Divider Planner

A single-file web app for planning Trekpak-style divider layouts in Pelican, Nanuk and custom hard cases. Lay out dividers top-down, drop in mock-up items, and check how everything fits from the side.

No build step, no dependencies. Just `index.html`.

## Features

- **Case setup:** presets for common Pelican and Nanuk models, plus custom internal dimensions (L × W × D). Separate thickness for outer and inner dividers, and base foam depth.
- **Auto split:** hover a section to preview a divider across its longer side, then click to add it. Hold **Alt/Option** or **Shift** to flip the direction.
- **Drag dividers** to move them. Click one to select it, **Delete** removes it, double-click snaps it snugly to the item beside it (plus your gap).
- **Even across / Even down:** pick a row or column and space its sections equally, with a live overlay preview.
- **Editable dimensions:** click any section dimension and type a new size.
- **Items:** boxes and cylinders with a maker (upper), model (lower) and detail (third) label, custom size, colour, and rotation (tip over, spin 90°) to test different fits.
- **Item list:** items live in the left pane. Drag them into sections, drop them back to unplace. The same item can be placed in several sections.
- **Auto-size:** dropping an item sizes its section to the item plus a gap (default 3 mm), without squashing neighbours in the same column.
- **Side view:** shows the tallest item in each row solid, others dotted, with usable depth above the base foam and an over-height warning.
- **View controls:** toggle dimensions, item labels and section labels, adjust item opacity, zoom, and pick an accent colour.
- **Item library:** searchable, filterable by manufacturer and type, loaded from `item-library.json`.
- **Save and share:** export/import a JSON file, copy a share link (the layout is encoded in the URL), or export a PNG with the view options of your choice.
- **Undo/redo:** `Cmd/Ctrl+Z`, `Shift+Cmd/Ctrl+Z`.

## Running it

Open `index.html` in a browser. To host it on GitHub Pages:

1. Put `index.html` (and optionally `item-library.json`) in a repo.
2. Go to **Settings → Pages**, choose your branch and the root folder.
3. Your app will be live at `https://<user>.github.io/<repo>/`.

The item library file is fetched at runtime, so it loads on GitHub Pages or any local web server. It won't load when `index.html` is opened directly from disk, where the app falls back to a couple of sample entries.

## Item library format

Place `item-library.json` next to `index.html`. It is an array of objects:

```json
[
  {
    "mk": "Sony",
    "n": "A7 IV",
    "sub": "Body only",
    "cat": "camera",
    "t": "b",
    "w": 131,
    "l": 80,
    "h": 96,
    "c": "#2b2f36"
  }
]
```

| Field | Meaning |
|-------|---------|
| `mk` | Manufacturer (upper label) |
| `n` | Model (lower label) |
| `sub` | Third label, e.g. focal length or variant |
| `cat` | Type: `camera`, `lens`, `monitor`, `switcher`, `other` |
| `t` | Shape: `b` box, `c` cylinder |
| `w`, `l`, `h` | Millimetres. For cylinders, `w` = `l` = diameter and `h` = length |
| `c` | Hex colour |

## Notes

- Case preset dimensions are approximate. Check them against the manufacturer's specs and edit the `PRESETS` array at the top of the script.
- Your layout autosaves in the browser's local storage.
- PNG export uses a system font, since the web font isn't embedded in the image.
- Top-down is the only editable view. The side view is read-only.

## Licence

Add your preferred licence here.
