# Viparu development and release guide

## Build requirements

- Python **3.9 or newer**; project tooling uses only the standard library.
- **sassc / LibSass**. On Ubuntu/Debian, the compiler package is `sassc`.

A system `sassc` is preferred. For local development only, the build also accepts
an unpacked compiler under `.build-tools/usr/bin/sassc` and its local LibSass
libraries. This private directory is not shipped and is not required by users.
No external upstream checkout, Meson build, GResource compilation or network
access is needed.

From the project root:

```sh
python3 -B scripts/build-theme.py
```

The plain `theme-variant` file selects the local theme (`nile-blue` by default).
The default command rebuilds only that selection as before. An extracted variant's
own `theme-variant` preserves its identity and colors on a default rebuild.

The build generates the palette and variant assignments, prepares Shell sources, compiles all styles and
checks every image URL before publishing the compiled CSS and referenced assets.
GTK runtime URLs stay within each component's `assets/` directory. Only images
referenced by the compiled styles are copied from the vendored source artwork.

The build **does not install the theme, change desktop settings or run tests**.
In a linked GTK 4 installation its new outputs are visible through the existing
links, so restart applications to load them. Copy installations need an explicit
`./install-gtk.sh --update`.

## Standalone variant builds

```sh
python3 -B scripts/build-theme.py --variants
```

This builds a complete standalone source+compiled directory for each manifest entry.
The release layout is:

```text
dist/themes/Viparu-Nile-Blue/
dist/themes/Viparu-Brown/
dist/themes/Viparu-Emerald/
```

It does not rebuild or modify local root styles or the desktop. Each directory
includes its own `theme-variant` and can be copied directly into `~/.themes/`.
Keep each exact display/folder name. To build only one standalone copy, use
`--variant ID` instead of `--variants`. Neither option changes the local selection.

## Palette and customization

- Edit shared `color-palette.json` for raw colors.
- `theme-variants.json` maps variant IDs to exact names and
  palette-based role overrides; see the field reference below.
- The plain `theme-variant` file selects the root checkout's local variant.
- Edit shared `scss/_roles.scss` for semantic assignments, window-outline geometry
  and window-control colors.
- `color-palette.scss` and `scss/_variant.scss` are generated; do not edit them manually.
- `scss/_yaru-colors.scss` maps the shared roles onto Yaru's color API.

`Viparu-Nile-Blue` pairs ink-blue GTK headers with steel-blue header controls and a warm orange Nautilus path selection. `Viparu-Brown`
uses `mix($cocoa, $rose_taupe, 80%)` for its sidebar base (80% cocoa, 20%
rose taupe), followed by the existing `mix($gp-sidebar-base, $almost_black, 60%)`
darkening (60% base, 40% almost black). Its shared sidebar/Shell hover uses
85% `bronco` / 15% sidebar background. `tulip_tree` supplies sidebar selection,
Shell accents and active quick-toggle backgrounds; `chathams_blue` supplies
active toggle text/icons. Enabled checked and unchecked toggles use
`brownish_red` text/icons on hover and keyboard focus. Only unchecked toggles
receive the 70% `silver` / 30% `linen` hover/focus background; active toggles
retain gold. Disabled states retain their insensitive styling.

Brown swaps GTK surfaces: `linen` content/window backgrounds and pale cards
(60% `white` / 40% `linen`), with `ocean` for both general and control GTK accents.
Dark headers and window-dot colors are unchanged. Each variant has a fixed
appearance for light and dark requests. The README shows all three variants. Each release archive includes
`screenshot.png`, `screenshot_brown.png` and `screenshot_emerald.png`.

Emerald uses `emerald_graphite` (`#1B2120`) for active and inactive GTK headers, slightly darker than its `#222928` sidebar. It uses `emerald_base` (`#1f342f`) before the shared sidebar darkening and
`cascade` for the shared sidebar/Shell hover mix. `emerald_green` (`#007653`)
supplies sidebar selection, Shell accent, checked toggle backgrounds and both
GTK accents. Sidebar selections and checked toggles have `linen` foregrounds.
On hover or keyboard focus, enabled toggles use `oxblood` (`#641B24`): checked
backgrounds change to `cascade`, unchecked backgrounds use the silver/linen mix.
GTK content and card surfaces are swapped as in Brown.

### `theme-variants.json` field reference

`scripts/theme_variants.py` validates and generates `scss/_variant.scss` from
this file. Each variant requires `name` (a unique exact `Viparu-…` display/folder
name), `sidebar_base` and `sidebar_hover`. All color fields are existing keys in
`color-palette.json`, not literal CSS colors. Unknown fields are rejected.
The required sidebar base is darkened with 40% `almost_black`; sidebar hover
mixes 85% of its specified color with 15% of that darkened background and also
supplies the shared Shell hover role.

All optional fields are listed below. Omitting a field uses the shared fallback, not another variant's overrides.

| Optional field | Meaning | Behavior when omitted |
| --- | --- | --- |
| `header_bg` | GTK header surface color | `almost_black` |
| `path_selection_bg` | Nautilus GTK 4 editable path selection background, paired with the header color for text | Native selection |
| `header_hover_tint` | Mix 35% of this color into the header background for hovered buttons and raised header controls | `dark_coral` (`cascade` for Emerald) |
| `sidebar_tint` | Mix a fixed 20% of this palette color into 80% `sidebar_base`, before the shared darkening | Use `sidebar_base` directly before darkening |
| `sidebar_selection` | Override sidebar selection background | Shared `warm_orange` selection |
| `sidebar_selection_fg` | Sidebar selection text/icons | Shared `almost_black` selection foreground |
| `shell_accent` | Override the Shell accent role | Shared `warm_orange` selection |
| `shell_toggle_bg` | Override checked quick-toggle backgrounds (the checked menu button also mixes in Shell foreground) | No separate toggle-background override; keep ordinary Shell styling |
| `shell_toggle_fg` | Checked quick-toggle text/icon color when the toggle-background override is enabled | Shell accent foreground (`almost_black`) |
| `shell_toggle_focus_fg` | Text/icon color on **both hover and keyboard focus** for enabled checked and unchecked quick toggles/menu buttons; also enables the pale 70% `silver` / 30% `linen` unchecked hover/focus background. Checked toggles retain their active background unless overridden | No separate hover/focus foreground or pale-background override; keep ordinary states |
| `shell_unchecked_focus_bg` | Unchecked toggle hover/focus background | With `shell_toggle_focus_fg`, use the silver/linen mix |
| `shell_checked_focus_fg` | Checked toggle hover/focus foreground | Use the toggle hover/focus foreground if set |
| `shell_checked_focus_bg` | Checked toggle hover/focus background | Keep the active background when toggle overrides apply |
| `shell_icon_focus_fg` | Shell icon-button hover/focus foreground | No variant-specific icon override |
| `swap_content_surfaces` | Boolean: `true` swaps GTK content/window and card backgrounds | `false`: pale content/window backgrounds (60% `white` / 40% `linen`), `linen` cards |
| `gtk_accent` | Maps to **both** `$gp-accent-bg` (general GTK accent) and `$gp-control-accent-bg` (control accent) | General `bondi_blue`, control `silk_blue` |

Optional palette fields generate role overrides, while `swap_content_surfaces`
must be a JSON boolean. `shell_toggle_fg` and the checked hover/focus foreground
extension are applied with `shell_toggle_bg`; the unchecked hover/focus override
is enabled by `shell_toggle_focus_fg` itself. Shared roles and Shell defaults
provide the fallback behavior, with explicit overrides taking precedence. Nile Blue sets
`white` on `nile_focus_blue` for unchecked hover/focus, `deep_nile` on
`warm_orange` for checked hover/focus, and `chathams_blue` for icon focus.

The 18px window dots use `tulip_tree` for minimize, `cascade` for maximize,
`carmine` for close and `bronco` when inactive. Their source glyphs live in
`assets/window-*-symbolic.svg`. The build copies them into the GTK runtime asset
folders. Native hit targets and header sizing are retained.

The GTK 4 user layer paints toolbar backgrounds outside backdrop-faded handles.
Its single 1px outline switches from burnt coral (`#E5633B`) to opaque light gray (`silver`) when inactive, keeping the
same edge color over light and dark surfaces. Switches and grouped choices use
control roles independently of selection colors (`ocean` for Brown,
`emerald_green` for Emerald).
Some vendored artwork retains its upstream colors.

`$gp-folder-color` is reserved for future artwork; it does not recolor the icon
theme. Fully dark and high-contrast variants are not currently provided.

## Source layout

```text
theme-variant             Plain local variant ID (nile-blue by default)
theme-variants.json        Variant names and optional semantic-role overrides
color-palette.json          Shared raw palette
scss/_variant.scss         Generated variant assignments; do not edit
scss/_roles.scss           Shared semantic roles
scss/_yaru-colors.scss     Yaru color mapping
scss/_gtk3-chrome.scss     GTK 3 chrome and window controls
scss/_gtk4-chrome.scss     GTK 4 chrome, named colors and outline
scss/_controls.scss        Color-only control adaptations
scss/_window-controls.scss GTK 4 window-control artwork
scss/gtk-3.0.scss           GTK 3 entry point
scss/gtk-4.0.scss           Traditional GTK 4 entry point
scss/libadwaita-4.0.scss    Minimal GTK 4/libadwaita user layer
scss/yaru/                 Vendored GTK sources and source artwork
gnome-shell/               Shell sources, preparation script and compiled CSS
common/                    Shared contrast and color utilities
licenses/                  Upstream license texts and authors
```

GTK sources are pinned to Yaru revision
`7f18973e05607c609c4b972f0dd9bff36fa2a13e`. See
[the vendored source notes](scss/yaru/README.md),
[Shell build notes](gnome-shell/README.md) and
[third-party provenance](THIRD_PARTY.md).

Do not replace native header dimensions or import the full GTK 4 widget theme
into the libadwaita user layer. The separate entry points are intentional.

## Script responsibilities

| Script | Purpose | Writes |
| --- | --- | --- |
| `scripts/build-theme.py` | Rebuild selected local theme; `--variants` builds all standalone themes, `--variant ID` builds one instead | Local generated palette/variant assignments, Shell staging, CSS and assets; with `--variants`, `dist/themes/<manifest name>/` for each variant without rebuilding/modifying root styles |
| `scripts/palette.py` | Generate SCSS from the JSON palette | `color-palette.scss`; `--check` is read-only |
| `gnome-shell/prepare_sources.py` | Transform the vendored Shell source copies | `gnome-shell/.build/scss/`; `--check` is read-only |
| `install-gtk.sh` | Explicit GTK 4 user installation and removal | Three config entries plus backup/ownership state; `--status` is read-only |
| `scripts/package-theme.py` | Build and package all variants by default; `--variant ID` selects one | Standalone variant outputs and corresponding `dist/<manifest name>.tar.gz` archives |

The vendored `scss/yaru/*/render-assets.sh` files are upstream artwork-maintenance
helpers, not project installation/build commands. Pre-rendered artwork is
included, so Inkscape and image optimizers are not needed for a normal build.

## Create release archives

From the project root:

```sh
python3 -B scripts/package-theme.py
```

This invokes the standalone build before archiving all three variants. With the
release names the archives are:

```text
dist/Viparu-Nile-Blue.tar.gz
dist/Viparu-Brown.tar.gz
dist/Viparu-Emerald.tar.gz
```

To package only one, pass its manifest ID. Examples:

```sh
python3 -B scripts/package-theme.py --variant nile-blue
python3 -B scripts/package-theme.py --variant brown
python3 -B scripts/package-theme.py --variant emerald
```

Each archive contains one top-level theme directory, matching its display name and `index.theme`, with compiled styles,
runtime artwork, corresponding sources, installer, documentation, developer checks
and license notices. Its own `theme-variant` ensures a default rebuild preserves
that variant's identity and colors. Keep the folder name when extracting into
`~/.themes/`; the source checkout itself may have any directory name.

No Git command is required; packaging also works from an extracted source package.
It includes current files, including uncommitted source edits, so review changes
before release. Standalone builds leave local root styles and desktop settings alone.

There is no single runtime variant switch. Copy a standalone output directory or
extract its archive into `~/.themes/`, preserving its exact top-level
folder name. Select matching **Legacy Applications** and **Shell**
themes separately in Tweaks (with User Themes enabled for Shell), and explicitly
run `./install-gtk.sh --update` from the destination folder for the libadwaita
user layer. Shared installer state preserves the current link/copy mode and the
original pre-Viparu backups; do not uninstall first or rename that state.
See [the usage guide](USAGE.md#switching-variants-or-migrating-from-viparu).

An explicit list of project paths excludes `.git/`, `.build-tools/`, `dist/`,
Shell `.build/` staging and Python caches. Local config backups and diagnostic
screenshots must never be distributed. Symlinks in included package inputs are
rejected rather than silently embedding external files. Links in excluded paths
are ignored along with those paths: they are neither followed nor copied.
Copying and packaging use the same `project_files()` enumeration.

Standalone builds validate `dist/`, `dist/themes/` and every requested variant's
existing output path before building and again before replacing any output.
These paths must be real directories or absent, not files or symlinks (including
dangling links). Links inside old output directories are removed without following
them when those outputs are replaced. All requested builds must succeed first;
invalid destinations found by preflight leave existing variants untouched.
Replacement is not a multi-directory transaction: concurrent filesystem changes
or I/O failures during replacement can still leave partially updated outputs.
The previous archive is replaced only after the new archive has been written
successfully.

Before publishing:

1. Review `git diff` and the compatibility claims in the README.
2. Confirm the supplied styles match the intended sources by using the packaging
   command above.
3. Review the archive contents and keep all corresponding sources, credits and
   license notices together.
4. Check the appearance manually on the toolkit/Shell versions you intend to
   support. Record those versions in release notes; do not claim unverified
   compatibility.
5. Upload the selected archives. Do not archive the entire development directory by hand.

The packaging command neither installs the theme nor runs test suites.

## Developer checks

Run the project and Shell regression checks separately:

```sh
python3 -B -m unittest discover -s tests -v
python3 -B -m unittest discover -s gnome-shell -p 'test_*.py' -v
```

GTK rendering checks require PyGObject, GTK 4.16+, libadwaita and a working display;
they are reported as skipped when those prerequisites are unavailable. No test
shows a window or writes desktop settings. Native libadwaita fixtures mask the
installed user CSS at process-local provider priority, and compare geometry with
and without `libadwaita.css` instead of pinning toolkit-specific padding values.
Traditional GTK checks use `gtk.css` separately. Color checks follow the exported
semantic roles, allowing the palette to change without restoring old colors.

The checks cover control states, header backgrounds and native layout, window
outlines/artwork, CSS parsing, assets, palette generation, packaging and installer
backup continuity. They are never invoked by builds or packaging. Passing these
checks does not replace manual application/Shell compatibility checks.

### GNOME Shell 51 manual release checklist

`tests/test_shell_states.py` inspects the compiled CSS and models the relevant
selector cascade. It does not run GNOME Shell's St CSS engine, render Shell
widgets or simulate input. Compilation and these static checks do not by
themselves establish runtime compatibility.

On the targeted GNOME Shell 51 session, select each variant and check:

- Enabled quick toggles in both checked and unchecked states: normal, pointer
  hover, pointer exit, keyboard focus and focus exit.
- Split toggles: the main button and its separate menu-arrow button, including
  pointer movement between the halves.
- A genuinely disabled/insensitive control (not just an unchecked toggle): hover
  must not restore enabled text colors or an enabled-looking background. Mark
  this case unverified if the session offers no such control; do not disable
  hardware or alter unrelated desktop settings merely to manufacture one.
- Brown: checked controls retain gold backgrounds; unchecked hover/focus uses
  the pale silver/linen background, with readable brownish-red text/icons.
- Emerald: checked controls change from linen on emerald to oxblood on `cascade`;
  unchecked hover/focus uses oxblood on the pale silver/linen background.
- Nile Blue: check its blue/orange states independently of Brown and Emerald.

Record the actual Shell version, relevant extensions and checked states with
release notes. Screenshots establish only the visible states they capture; do
not describe unexercised keyboard or insensitive states as runtime-tested.
