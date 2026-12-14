# APaint content library

The downloadable content for [APaint](https://github.com/maneerat3d) — materials, masks, gradients, decals, particle
brushes and stitches, all procedural. There is no code here and no photographic texture: every item is a formula, so the whole library is a few
megabytes rather than a few gigabytes.

APaint's **Online Assets** window reads this repository and installs an item with one press. Nothing here has to be
downloaded by hand, though you can: a `.apack` file dropped on APaint's window installs the same way.

## What is in here

```
content/
  index.json            every item: name, kind, category, size and sha256 of its files
  thumbs/<item>.png     the card picture, 256 x 256
  packs/<item>.apack    the item itself
```

`index.json` is the whole catalogue: there is nothing else to fetch first. Each file is listed with its sha256, and
APaint checks it before anything is written, so a half-finished download or a wrong file is refused rather than
installed.

The raw address of the folder is what APaint is pointed at:

```
https://raw.githubusercontent.com/maneerat3d/ApaintLib/main/content
```

`index.json` has two lists: `items`, which every version of APaint installs, and `items_0_9_14`, which needs APaint
0.9.14 or newer (particle brushes, stitches and the newer decals).

## Licence

The content of this repository is **CC BY 4.0**: use it in anything, including commercial work, and credit
`APaint content library by Candle 3D`. The full terms are in [LICENSE](LICENSE).

Content you make yourself in APaint is yours, and APaint offers **CC0** when you export a pack of your own — your
work carries no obligation from us.

## Reporting a bad item

Open an issue with the item's name as it appears on its card. An item that does not match its picture, or that is
slow to build, is a bug worth a report.
