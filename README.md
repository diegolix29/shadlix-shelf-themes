# Shadlix shelf themes

Animated background themes for the Console Shelf in the Shadlix build of shadPS4.

- **Theme generator:** https://diegolix29.github.io/shadlix-shelf-themes/
  A Shadertoy-style editor: write a GLSL shader, stack layers, preview it with the shelf drawn on
  top, and download a ready-to-install theme zip.
- **Catalog:** `index.xml`. The emulator reads it from
  `https://raw.githubusercontent.com/diegolix29/shadlix-shelf-themes/main/index.xml`
  (Console Shelf > Themes).
- **Format:** see [FORMAT.md](FORMAT.md).

## Installing a theme

Open the shelf, go to **Themes** in the top row, select a theme and press **Download & Apply**.
To install one by hand, unzip it into `<user dir>/custom_themes/shelf/<theme name>/`.

## Adding a theme

1. Build it in the generator and press **Download theme .zip**.
2. Put the zip in `themes/` and its `preview.png` in `previews/`, both named with the same
   lowercase-hyphen id (for example `themes/neon-city.zip` and `previews/neon-city.png`).
3. Press **Copy catalog entry** in the generator and paste the line into `index.xml`.
4. Open a pull request.

Keep zips small (under about 20 MB); video layers are the usual reason a theme gets big.
