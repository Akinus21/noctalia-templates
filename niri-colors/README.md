# Niri Window Colors

Syncs niri's focus-ring and border `active-color`/`inactive-color` (and
border's `urgent-color`) to the currently active Noctalia palette.

## Why this exists

niri's own config has no concept of a "theme" — colors are hardcoded hex
values in `config.kdl`. Without this template, changing the Noctalia
color scheme has no effect on window outline colors at all.

## How it works

Renders to `~/.config/niri/noctalia-colors.kdl`, a small partial `layout`
block. niri's include system merges partial sections rather than
replacing the whole thing, so this only overrides the specific
color properties — gaps, border width, struts, and everything else in
your main `config.kdl` are untouched.

## Setup

Add this line at the top level of `~/.config/niri/config.kdl` (after your
main `layout { }` block, so this include's values take precedence —
niri includes are positional):

```kdl
include "./noctalia-colors.kdl"
```

No `apply.sh` / post_hook needed — niri watches all included files and
live-reloads on save automatically.

## Fields written

| Field | Noctalia role |
|---|---|
| `focus-ring.active-color` | `primary` |
| `focus-ring.inactive-color` | `surface_variant` |
| `border.active-color` | `primary` |
| `border.inactive-color` | `surface_variant` |
| `border.urgent-color` | `error` |
