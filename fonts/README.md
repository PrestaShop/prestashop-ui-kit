# Material Symbols Outlined

PrestaKit uses `material-symbols-outlined-300.woff2` when `$local-font` is enabled. The font has the same settings as the Google Fonts import in [`_imports.scss`](../scss/_imports.scss) and the [`use-material-icon` mixin](../scss/mixins/_fonts.scss).

## Updating the font

1. Open the [Google Fonts stylesheet](https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@24,300,0,0&display=block) in a browser.
2. Follow the `src` URL ending in `.woff2` in the `@font-face` rule and save the file here as `material-symbols-outlined-300.woff2`.
3. Rebuild the back office with local fonts enabled. Check the icons in the menu, search field and toolbar, and verify the WOFF2 request in the browser's Network tab.

The URL selects optical size 24, weight 300, fill 0 and grade 0. Leave out `icon_names` so modules can use the full set of icons. Google updates the font at this URL, so check for removed icon names and code points before committing a new version.

Material Symbols Outlined is copyright 2026 Google LLC and licensed under the [Apache License 2.0](LICENSE-Material-Symbols.txt).
