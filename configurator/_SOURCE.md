<!-- Leading-underscore filename => Jekyll excludes this from the built site. Maintainer note only. -->

# Deploy copy — do not edit here

`index.html` and `app.js` in this folder are a **deployed build** of the noknok Housing
Configurator. The source of truth lives in the **Ecosystem** repo:

    Ecosystem/mechanical/housing-configurator/   (main.js = source, app.js = esbuild bundle)

To update the live tool: in the Ecosystem repo run `npm run build` (regenerates `app.js`),
then copy `index.html` + `app.js` here and commit. Never hand-edit `app.js` (minified bundle).

Frozen releases are tagged in Ecosystem (`housing-configurator-v6` … `-v8`). This deploy = Ecosystem c194b36 (2026-12-16, DEV-371: 5 mm grid, sunk LED Button).

Boards and their dimensions are read live from `Ecosystem/mechanical/housing-list.json`, so a new board needs no
deploy. Deploy again after a code change, and now and then to refresh the built-in offline copy.
The how-to page is `/housing-configurator.md` (permalink `/housing-configurator/`).
