# WayStep backgrounds

Workspace backgrounds and tiling patterns for WayStep, in the colours of
its stock theme: the slate violet desktop (`#505075`), the dark teal-slate
title bars (`#202a2e` to `#505a5e`), the lavender-grey menus and icon tiles
(`#c2c0c5`, `#a6a6b6`, `#515561`), with the tan of the WayStep folders
(`#e0b46e`) and the navy of the control centre's icons as accents.

- `backgrounds/`: 32 pictures, 3840×2160 JPEG, to stretch over the screen.
  Twenty of them are low-poly nature scenes in brighter colours than the
  theme: `alpine-lake`, `aurora-peaks`, `autumn-valley`, `desert-mesas`,
  `fjord`, `forest-falls`, `sunset-cliffs`, `tropical-cove`,
  `wildflower-meadow`, and `winter-woods`, each with a `-night` version.
- `patterns/`: 11 seamless tiles, PNG, at their natural size (one whole
  number of repeats, 435 to 1254 pixels), to tile.
- `raw/`: the original drawings, before upscaling and cutting.

Set one with `waystep-setbg`, the Control Centre's Background page, or in
the `WindowMaker` defaults:

    WorkspaceBack = (spixmap, "slate-dunes.jpg", "#505075");
    WorkspaceBack = (tpixmap, "tumbling-blocks.png", "#505075");

`spixmap` stretches a picture over the screen and `tpixmap` tiles it.
