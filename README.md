# WME MagicWand

A userscript for the [Waze Map Editor](https://www.waze.com/editor) that works like the magic wand in a graphics editor: click a similarly coloured area of the map imagery (farmland, water, buildings, forest) and it becomes a landmark. It also adds tools for editing landmarks.

## Install

1. Install a userscript manager: Tampermonkey, Violentmonkey or Greasemonkey.
2. Install the script from [Greasy Fork](https://greasyfork.org/scripts/6512-wme-magicwand).
3. Open the Waze Map Editor.

Tested in Chrome and Firefox.

## Landmark tools

| Tool | What it does | Shortcut |
| --- | --- | --- |
| Clone | Copies a landmark with the same type, without other details | Ctrl/Cmd + C |
| Orthogonalize | Straightens near-right angles | Ctrl/Cmd + X |
| Simplify | Removes excess points | |
| Rotate / Resize | Drag the extra vertex of a selected landmark | |
| Right-angle helper | Shows a guide circle while drawing | Hold Shift |
| Highlight | Marks landmarks that need orthogonalizing | |

Custom imagery layers via the Map Overlays extension are supported experimentally. Only edit from a layer if its provider's terms allow it.

## Links

- [Greasy Fork](https://greasyfork.org/scripts/6512-wme-magicwand)
- [Waze forum thread](https://www.waze.com/forum/viewtopic.php?f=819&t=118064)

## License

MIT
