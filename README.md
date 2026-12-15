# Case Divider Planner

A single-file web app for planning Trekpak-style divider layouts in Pelican, Nanuk and custom hard cases. Lay out dividers top-down, drop in mock-up items, check the fit from the side, and export a cut list.

> **This is a planning tool.** Dimensions and cut sizes are indicative. Confirm all measurements against your case, your items and your materials before cutting anything.

No build step, no dependencies. Just `index.html`.

## Features

**Tabs**
- Each tab is a separate case with its own size, dividers and layout. Add a tab, duplicate one (handy for trying alternatives), double-click a tab to rename it, or close it with the ×. Closing a tab that has a layout asks first.
- Your item list is shared across every tab, so one camera or lens is defined once and can be placed in any case. The list shows how many are placed in the current tab and whether they're used in other tabs.
- Undo and redo cover the whole app, including tabs, and switch back to the tab where the change happened.

**Case**
- Presets for Pelican Protector, Air and Storm cases and a Nanuk model, grouped by series, plus custom internal dimensions (L × W × D) below the dropdown.
- Separate thickness for outer (perimeter) and inner dividers, and base foam depth.

**Dividers**
- **Auto split:** hover a section to preview a divider across its longer side, then click to add it. Hold **Alt/Option** or **Shift** to flip the direction.
- **Move and remove:** drag a divider to move it. Click one to select it, then **Delete** removes it.
- **Snap:** double-click a divider to snug it up to the item beside it, leaving your gap.
- **Even across / Even down:** hover a row or column to preview, click to space its sections equally.
- **Edit sizes:** click any section dimension and type a new size.
- **Select tool:** click a section to label it, double-click to rename it.
- Dividers are drawn as corflute: a speckled skin with the hollow flutes visible along the cut edge.

**Items**
- Boxes and cylinders, created from a popup. Each has a primary label (model or focal length), a secondary label (manufacturer) and a lower label (extra info, variants, lens specifics).
- Custom size and colour, with rotation (tip over, spin 90°) to test different fits.
- Items live in a list in the left pane. Drag them into sections, and drop them back on the list to unplace. The same item can be placed in several sections, and the list shows how many.
- **Auto-size:** dropping an item sizes its section to the item plus a gap (default 3 mm), without squashing neighbours in the same column. Layouts build from the top-left, and items sit centred in their sections.
- **Auto dividers:** drop an item onto an occupied section and a divider is added on the side you hover, with a live preview. Untick it to replace the occupant instead.
- **Item library:** searchable, filterable by manufacturer and type, loaded from `item-library.json`.

**Views**
- Top-down view is the only editable view.
- Side view from the front: the tallest item in each row is solid, others dotted, with usable depth above the base foam and an over-height warning.
- Toggles for dimensions, item labels and section labels, an item opacity slider, zoom (starts fitted to your window), and an accent colour picker.

**Output**
- **Cut list:** see below.
- **Export:** a PNG image or an A4 PDF.
  - **PNG:** the coloured top view and, optionally, the side view, with your choice of dimensions, labels and opacity.
  - **PDF:** the cut list first, followed by a small, ink-friendly line drawing of the plan (with dimensions and an items list) as a reference, kept on the same page when it fits. Without the cut list, the PDF is a full-size drawing with the side view. You can add the full-colour image as an extra page.
- **Save / Load:** export the current tab (with the items it uses) as a JSON file. Loading a file adds it as a new tab.
- **Reset:** clears the dividers and placed items in the current tab but keeps its case settings and your item library. Undo brings the layout back.
- **Share link:** copies a URL with the current tab (and its items) encoded in it. Opening a link adds a new tab, so it never overwrites the viewer's own work.
- Your tabs and item library autosave in the browser. Earlier single-project saves are converted into the first tab automatically.
- Export PNG, PDF, CSV and file names use the current tab's name.

## Cut list

The **Cut list** button opens a dialog with:

- **Perimeter**, which you can switch between two builds:
  - **Four pieces:** two long sides running corner to corner, and two short sides that fit between them.
  - **Single wrapped strip:** one piece, with its length measured along the face against the case wall, plus the fold marks measured from one end.
- **Inner dividers**, grouped by size and direction with quantities (length, height, thickness).

Height defaults to the case depth above the base foam. You can change it in the dialog, for example to leave room for lid foam. Download the list as a CSV, or as an A4 PDF that also includes a small reference drawing of the plan, or copy the CSV to the clipboard. All sizes are in millimetres.

**Perimeter lengths are calculated, not exact.** Bend radius and material thickness are hard to predict, so cut perimeter pieces a little long and trim to fit. Divider lengths are exact for the plan on screen.

## Shortcuts

| Key | Action |
|-----|--------|
| `Cmd/Ctrl+Z` | Undo |
| `Shift+Cmd/Ctrl+Z` or `Ctrl+Y` | Redo |
| `Delete` / `Backspace` | Remove the selected divider, or the selected item from its section |
| `Alt/Option` or `Shift` while hovering | Flip the auto-split direction |

## Running it

Open `index.html` in a browser. To host it on GitHub Pages:

1. Put `index.html` (and optionally `item-library.json`) in a repo.
2. Go to **Settings → Pages**, choose your branch and the root folder.
3. Your app will be live at `https://<user>.github.io/<repo>/`.

The item library file is fetched at runtime, so it loads on GitHub Pages or any local web server. Opened directly from disk, the app falls back to a couple of sample entries.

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
| `mk` | Secondary label: manufacturer |
| `n` | Primary label: model or focal length |
| `sub` | Lower label: extra info, variant, lens specifics |
| `cat` | Type: `camera`, `lens`, `monitor`, `switcher`, `other` |
| `t` | Shape: `b` box, `c` cylinder |
| `w`, `l`, `h` | Millimetres. For cylinders, `w` = `l` = diameter and `h` = length |
| `c` | Hex colour |

## Notes

- Pelican presets (Protector, Air and Storm series) come from a supplied internal-dimensions list. Nanuk 935 is approximate. Check every preset against the manufacturer's specs, and edit or add to the `PRESETS` array at the top of the script.
- Items keep one orientation per item, shared by every copy of it in the case.
- PNG export uses a system font, since the web font isn't embedded in the image.

## Disclaimer

This tool is provided as a planning aid only, with no guarantee of accuracy. Preset case sizes are approximate, item sizes are whatever you enter, and cut lengths are calculated from them. Check everything against your actual case, items and materials before cutting.

## Licence

Add your preferred licence here.
