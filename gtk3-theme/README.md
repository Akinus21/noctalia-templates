# GTK3 Accent Colors

Overrides Adwaita's standard named GTK3 colors to match the active
Noctalia palette, via `~/.config/gtk-3.0/gtk.css`.

## Why this exists

`~/.config/gtk-3.0/settings.ini`'s `gtk-color-scheme` key is a legacy
GTK2-era mechanism that modern Adwaita mostly ignores — setting it does
**not** reliably retheme GTK3 apps. The actual supported mechanism is
`@define-color` overrides in a user `gtk.css`, which Adwaita's
stylesheet genuinely reads.

## Setup

No `apply.sh` / post_hook needed — GTK3 apps read `gtk.css` at launch.
Already-running apps (Nemo, etc.) need to be restarted to pick up a
theme change; this doesn't hot-reload like niri does.

## Fields written

| CSS variable | Noctalia role |
|---|---|
| `accent_color` / `accent_bg_color` | `primary` |
| `accent_fg_color` | `on_primary` |
| `theme_selected_bg_color` | `primary` |
| `theme_selected_fg_color` | `on_primary` |
| `theme_bg_color` / `theme_base_color` | `surface` |
| `theme_fg_color` / `theme_text_color` | `on_surface` |
| `borders` / `unfocused_borders` | `surface_variant` |
| `error_color` / `warning_color` | `error` |
