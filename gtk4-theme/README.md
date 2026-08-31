# GTK4 Accent Colors

Overrides libadwaita's standard named GTK4 colors to match the active
Noctalia palette, via `~/.config/gtk-4.0/gtk.css`.

## Setup

No `apply.sh` / post_hook needed. Already-running GTK4/libadwaita apps
need to be restarted to pick up a theme change — GTK CSS isn't
hot-reloaded across running instances the way niri's config is.

## Fields written

| CSS variable | Noctalia role |
|---|---|
| `accent_color` / `accent_bg_color` | `primary` |
| `accent_fg_color` | `on_primary` |
| `window_bg_color` / `view_bg_color` / `headerbar_bg_color` | `surface` |
| `window_fg_color` / `view_fg_color` / `headerbar_fg_color` | `on_surface` |
| `headerbar_border_color` / `card_bg_color` | `surface_variant` |
| `card_fg_color` | `on_surface_variant` |
| `destructive_color` / `destructive_bg_color` | `error` |
