# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

A personal pixel-art repository, not a software project. It holds Aseprite artwork with its exports (`obras/`), a third-party template (`fakemon-template/`), and a small set of Aseprite editor scripts (`aseprite-scripts/`).

There is **no build system, test suite, linter, or package manager** — no `package.json`, `Makefile`, CI config, or `.gitignore`. Do not offer to run or add build/test commands unless asked. The only executable code is Lua, and it runs inside Aseprite, not from a shell. It cannot be exercised from this environment; changes to it are verified by loading them in the app.

## Aseprite scripts

Scripts are installed by copying a `.lua` file into Aseprite's script folder (`File > Scripts > Open Scripts Folder`), then `File > Scripts > Rescan`. They run against the [Aseprite Lua API](https://github.com/aseprite/api) — `app.activeSprite`, `app.command.*`, `Dialog`, `app.fs`.

**`aseprite-scripts/as-record/`** is vendored third-party code (Record v3.x by sprngr, MIT, https://github.com/sprngr/aseprite-record). Aseprite has no module system, so each of the four scripts inlines its own copy of the same "Record Core Library" block, delimited by `--[[ Record Core Library ]]` and `--[[ End Record Core Library ]]` comments.

The copies in `Command Palette.lua`, `Open Time Lapse.lua`, and `Take Snapshot.lua` are byte-identical. The copy in `Automatic Snapshot.lua` deliberately diverges: it hoists `_auto_snap_delay` to a module-level local so the delay survives across dialog interactions. A fix to shared core behavior must be applied to all four files, and must preserve that divergence. Prefer sending such fixes upstream rather than patching the vendored copy.

Record writes snapshots to a `<spritename>__record/` directory beside the sprite (legacy v2 layout used a single underscore, `<spritename>_record/`, which the code still detects and migrates), tracking the frame counter in `_index.txt`. These directories are generated output; `obras/conlang-manzana/apple-conlng__record/` exists locally but is untracked. Since there is no `.gitignore`, take care not to commit them.

**`aseprite-scripts/canvas-dimension-preset/Canvas Dimension Presets.lua`** is local, not vendored. Presets are the tables at the top of the file (`consolePresets`, `onebyonePresets1`, etc.), each entry `{width, height, label}`. Add a preset by appending a tuple to the relevant table — the dialog builds its buttons by iterating them. Note the loops shadow each table's name with the loop variable (`for i, consolePresets in ipairs(consolePresets)`), so a button's `text` reads either the label at index `[3]` or the dimensions at `[1]`/`[2]`, depending on the group.

## Asset conventions

Each artwork has its own folder, `obras/<obra>/`: the `.aseprite` sources sit at its root and every export (`.png`, `.gif`, `.svg`, `.mp4`) goes in `obras/<obra>/renders/`. Folder names describe the piece; file names keep their original names, so they may differ (`obras/edificio/mmm.aseprite`). Study material by others goes in `obras/_referencias/`.

`.aseprite` files are the editable source; `.png`, `.gif`, and `.svg` are exports. Exports are selective — most sprites have no SVG twin — so a missing export is not a defect to fix.

The `.svg` exports are machine-generated pixel art, **not hand-authored vectors**: Aseprite emits one `<rect>` per pixel at 100× scale with `shape-rendering="crispEdges"` (a 128×128 sprite becomes 16,384 rects and a 12800×12800 viewBox). They routinely exceed 7 MB. Never hand-edit an SVG or attempt to read one in full — regenerate it from the `.aseprite` source instead.

## Licensing

`fakemon-template/` is third-party work by Ross Holmes (@chromegnomes), licensed **non-commercial use only**. It may not be used commercially or claimed as original work; altered versions redistributed to others must credit the original. See `fakemon-template/Readme-License.txt`.
