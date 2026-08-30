# Contributing

## Adding a template

1. Create a new top-level directory named after the template id (lowercase,
   matches the app it themes — e.g. `akspraypaint/`).
2. Add `template.toml` with a `[catalog.<id>]` block (`name`, `category`) and
   a `[templates.<id>]` block (`input_path`, `output_path`, optional
   `post_hook`).
3. Add the actual template file, written in Noctalia's template syntax
   (`{{ colors.<role>.default.<format> }}` tokens — see the
   [Template Reference](https://docs.noctalia.dev/noctalia/theming/templates/)).
4. If the target app needs a reload/import step after the file is written,
   add `apply.sh` and reference it via `post_hook`.
5. Add a `README.md` in your template's directory with any app-specific
   setup notes (e.g. a setting the user needs to flip in the target app).
6. Test locally with a `[theme.templates.user.<id>]` entry pointed at your
   working copy (see the root README) — apply the theme, switch dark/light,
   and re-apply once to confirm the render (and hook, if any) is idempotent.
7. Open a PR. **Do not include changes to `registry.json`** — it's rebuilt
   by CI from every `template.toml` in the repo, and a PR that touches it
   directly will fail validation.

## What CI checks

- Every `template.toml` parses as valid TOML and has the required
  `[catalog.<id>]` (`name`, `category`) and `[templates.<id>]`
  (`input_path`, `output_path`) fields.
- The directory name matches the `<id>` used in both TOML table headers.
- `input_path` points to a file that actually exists in the same directory.
- `registry.json` is not touched by the PR — it's regenerated and committed
  by CI after merge.

## Guidelines

- Keep template logic in the input file and `apply.sh` — no remote code
  execution, no downloading and running scripts from elsewhere. A reviewer
  needs to be able to read every line.
- Declare any external command your `apply.sh` shells out to, in that
  template's own `README.md`.
- Prefer the smallest `output_path` and hook footprint that actually themes
  the app — don't touch config the app owns beyond what's needed for
  theming.
