# Exhibition simulator: notes for Claude Code

Four spaces, CAD mode and an About page, each a single self-contained HTML file with no build step:

| File | Space | three.js |
|---|---|---|
| `index.html` | ES Home (entry page) | none |
| `about.html` | About this app, linked from Home (screenshots embedded as JPEG) | none |
| `standard.html` | ES Basic, panels and showcases ("How it works" shows "Version x.y") | r128 |
| `cafeteria.html` | ES Cafeteria | 0.160 (ES modules), jsPDF |
| `atrium.html` | ES Atrium (disabled in Home and the space menus for online use) | 0.147 |
| `cad.html` | CAD mode, designer of custom objects | 0.160 (ES modules) |

ES Basic was called ES Standard; its file keeps the name `standard.html` so links and copies still work.

Libraries load from CDNs. CAD mode also loads polygon-clipping (UMD build) the first time Draw's Pathfinder is used. Spaces link to each other with relative links.

## Rules

- This repo is the source of truth. The artifacts on claude.ai are copies: never edit them
  directly, change the file here and republish.
- Do not push to GitHub unless the owner asks. Pushing to `main` deploys GitHub Pages.
- Keep each space a single self-contained file unless the owner asks for a build step.
- Raise the version number in `standard.html` (top of the "How it works" dialog) with every change to it.
- Atrium and Cafeteria model interiors of a real building. Ask the owner before publishing
  them anywhere public, and never name the building or use its initials in any file.

Cafeteria saves sessions with `app: "es-cafeteria-exhibition"`; files saved under the older
name still open in Cafeteria and in Home. Basic and Cafeteria open a built-in demo
on a first visit, and Basic keeps the whole composition in IndexedDB (`es-basic`).

CAD mode saves objects as `.json` with `app: "exhibition-simulator-object"` (parts in mm, y up,
base point at the origin on the floor) and keeps a library in localStorage under `es-cad-library`.
Parts drawn in Draw mode have `shape: "extrude"`: an outline `prof` (`[{o:[[x,y]…], h:[holes]}]`, mm,
centred) given a thickness `t`; `shape: "revolve"` turns such a half profile (x = distance from the axis)
round the y axis. A raised panel is an `extrude` part lying flat (`rot` −90° on x) whose thickness is its height.
Drawn parts keep the drawing itself in `src` (with curve handles) for Edit shape; the spaces ignore it.
Files also give a raised panel `face` (`pts`, the line it follows in its outline frame, `closed`, `t`); Basic lays
a picture along one face of it (object `img`, `imgSide: "other"` for the convex face).
A box or cylinder with `open` (mm) has no top: walls and a base of that thickness.
Basic and Cafeteria build both in `cadGeo` too.
Basic (Designer mode) and Cafeteria (Edit content, Objects) place them as objects of type `cad`,
from that library or a `.json` file; the project keeps a copy of the parts and a small picture.

## Artifact copies

Each space has an artifact on claude.ai. In an artifact copy the relative links must point
back to the artifacts:

| Space | Artifact |
|---|---|
| ES Home | https://claude.ai/artifact/BDgMWWnsj8WEMxkPCKwTVh |
| ES Basic | https://claude.ai/artifact/QT5AbtkeLSwM1CiyPFvGSJ |
| ES Cafeteria | https://claude.ai/artifact/1TPoUWrh6FnGC4Xs9UGhf4 |
| ES Atrium | https://claude.ai/artifact/VwyQenr8azzwUGA1eqzVwk |
| CAD mode | none yet |
| About this app | none yet |

Swap the links on a copy, never in the repo files:

    sed -e 's#href="index.html"#href="https://claude.ai/artifact/BDgMWWnsj8WEMxkPCKwTVh"#' \
        -e 's#href="standard.html"#href="https://claude.ai/artifact/QT5AbtkeLSwM1CiyPFvGSJ"#' \
        -e 's#href="cafeteria.html"#href="https://claude.ai/artifact/1TPoUWrh6FnGC4Xs9UGhf4"#' \
        -e 's#href="atrium.html"#href="https://claude.ai/artifact/VwyQenr8azzwUGA1eqzVwk"#' \
        standard.html > /tmp/standard-artifact.html

The public Cafeteria Viewer (https://claude.ai/artifact/VTZMzLRdeFQapAj9MLvNDs) is not
part of this repo and keeps its claude.ai address.
