# shjim-jade for FreshRSS

A dark theme for **FreshRSS 1.28.x** built from the shjim-jade palette: jade
green `#7fd88f` on flat `#1b1b1b` surfaces, with ink `#0b0b0b` text on bright
fills.

![shjim-jade FreshRSS preview](shjim-jade/thumbs/original.png)

*Preview rendered from a static mock of FreshRSS 1.28.1's stream view using the
real 1.28.1 stylesheets, not a screenshot of a live server.*

## Files

```
shjim-jade/                theme folder, ready to copy into FreshRSS/p/themes/
  metadata.json            name, author, version, cascade, theme-color
  shjim-jade.css           master stylesheet (also the UserCSS paste)
  shjim-jade.rtl.css       byte-identical copy for FreshRSS's RTL loader
  loader.gif               loader from FreshRSS's Origine theme
  icons/FreshRSS-logo.svg  upstream logo in jade #7fd88f
  thumbs/original.png      theme-picker thumbnail, 1902x923
```

## Install

### Option A: theme folder (full theme)

Copy `shjim-jade/` into the FreshRSS web root:

```sh
scp -r shjim-jade/ user@your-server:/path/to/FreshRSS/p/themes/
```

Make sure the web server can read it (`dirs 755`, `files 644`), then choose
**Settings → Display → Theme → `shjim-jade`**. Dark mode `No` and `Auto` render
identically. Upgrades may overwrite `p/themes/shjim-jade/`, so re-copy the
folder after upgrading.

### Option B: UserCSS extension (web UI only)

1. **Settings → Display**: set Theme to `Origine` and save.
2. **Settings → Extensions → User extensions**: enable **User CSS** and open
   its gear (configure) icon.
3. Paste the full contents of `shjim-jade/shjim-jade.css` into **Additional
   CSS rules**, submit, and reload.

This is per-user and does not change the logo, loader, or theme-picker
thumbnail.

## Uninstall

**Option A (theme folder):**

1. In **Settings → Display**, switch Theme back to `Origine` (or any other
   installed theme) and save.
2. Delete the theme directory from the FreshRSS web root:

   ```sh
   rm -rf /path/to/FreshRSS/p/themes/shjim-jade
   ```

   Reload the page. No database or config cleanup is needed once the theme is
   switched away.

**Option B (UserCSS):**

1. In **Settings → Extensions → User extensions**, click the gear next to
   **User CSS**, clear the **Additional CSS rules** box, and submit.
2. If you set the theme to `Origine` for this route, switch back to your
   preferred theme in **Settings → Display**.

## Palette

| alias | hex | role |
|---|---|---|
| `--jade-bg` | `#1b1b1b` | page background |
| `--jade-fg` | `#c2c2c2` | body text |
| `--jade-surface` | `#262626` | header, sidebar, nav, buttons |
| `--jade-border` | `#323232` | borders, hover step |
| `--jade-green` | `#7fd88f` | links, primary/selected fills, focus |
| `--jade-ink` | `#0b0b0b` | text on bright fills |
| `--jade-slate` | `#536e88` | decorative text, muted accents |
| `--jade-dim` | `#727399` | disabled text |
| `--jade-gold` | `#dbba55` | favourites, empty feed, warnings |
| `--jade-gold-bright` | `#fefdbc` | warning alert text |
| `--jade-red` | `#da4839` | destructive buttons |
| `--jade-red-bright` | `#ff7b6a` | attention hover, errors |
| `--jade-pale` | `#9fcef0` | alias only (no current role) |
| `--jade-mint` | `#b3f4f3` | alias only (no current role) |

Derived tints and hover mixes are documented in the CSS header. Translucent
values are 8-digit alpha variants of palette hexes.

## Notes

- **Cascade:** `base-theme/frss.css` → `Origine/origine.css` →
  `shjim-jade.css`. `metadata.json` lists the files in final cascade order.
- **Always dark:** variables are set under `:root, :root.darkMode_auto`, and
  Origine's hard-coded dark-mode rules are restated, so `No` and `Auto` match.
- **Complete coverage:** all 85 FreshRSS 1.28.1 colour variables are
  overridden; upstream's `--alert-error-boder-color` typo is preserved.
- **Dark-mode fixes:** `--font-color-light` is ink because it sits on bright
  fills; a few Origine rules (pagination, header, button hover, icon filters)
  are overridden directly. `icons/FreshRSS-logo.svg` is the only recoloured
  stock icon; `unread.svg`, `starred.svg` and `default_favicon.ico` stay stock.
- **RTL:** `shjim-jade.rtl.css` is a byte-identical copy of the master CSS
  because the theme has no directional selectors. Re-copy it after editing:
  `cp shjim-jade/shjim-jade.css shjim-jade/shjim-jade.rtl.css`.

## Verification

Validated statically against FreshRSS 1.28.1: metadata and cascade, all 85
colour variables, palette and derived mixes, WCAG contrast, and the RTL copy.
Not tested on a live instance.

## Licence

AGPL-3.0-only. See [LICENSE](LICENSE). Includes upstream FreshRSS assets
(`loader.gif` and a recoloured `FreshRSS-logo.svg`), also AGPL-3.0.

## Acknowledgements

Includes upstream FreshRSS assets: `loader.gif` from `themes/Origine/` and a
recoloured copy of `themes/icons/FreshRSS-logo.svg`.
