# AKSprayPaint

Writes the currently active theme's resolved colors to
`~/.config/noctalia/colors.json`, in the flat format
[AKSprayPaint](https://forge.akinus21.com/akinus/AKSprayPaint) reads.

## Why this exists

AKSprayPaint needs a single, reliable place to read theme colors from,
regardless of whether the active palette source is `custom`, `community`,
`builtin`, or `wallpaper`. Custom and community palettes are already plain
JSON files AKSprayPaint could read directly — but `builtin` and `wallpaper`
sources have no equivalent static file. Routing everything through this
template means Noctalia's own template engine resolves the active theme —
the same way it already does for every other themed app — and AKSprayPaint
only ever has to read one fixed, always-current file.

## Setup

No extra setup beyond enabling the template — there's no `apply.sh` step,
since AKSprayPaint's own `watch` daemon detects the `colors.json` write via
`inotify` and re-applies immediately. Nothing needs to be reloaded or
signaled externally.

## Fields written

Seven flat hex values, matching AKSprayPaint's `NoctaliaTheme` parser:

| Key | Noctalia role |
|---|---|
| `mPrimary` | `primary` |
| `mOnPrimary` | `on_primary` |
| `mSurface` | `surface` |
| `mOnSurface` | `on_surface` |
| `mSurfaceVariant` | `surface_variant` |
| `mOnSurfaceVariant` | `on_surface_variant` |
| `mError` | `error` |
