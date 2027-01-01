# MECHFORGE X

A 3D studio that runs in the browser: modeling, animation, rendering, games and simulations. It needs no server, no key and no account.

- **Harbour Chess**: the chess set of the studio, ready to play. Against Stockfish, or with a friend on the same device. Add `#play-chess` or `#play-chess-friend` to the address to open it.
- **AEROFORGE**: an airliner made of 191 parts, with flight physics, wind tunnel and engine cutaway. Add `#aeroforge` to the address to open it.
- **THERMOFORGE**: a gamma Stirling engine with real mechanics and thermodynamics. Add `#thermoforge` to the address to open it.

Add `#aeroforge-show` or `#thermoforge-show` to start the exhibition mode.

## Put it online with GitHub Pages

1. Upload everything in this folder to one repository. All files are small (about 5 MB or less), and there are fewer than 100, so it works in the browser in one go. To get only the website online, `index.html` and the `mfx-….js` files are enough.
2. Open Settings, then Pages. Choose "Deploy from a branch", the branch `main` and the folder `/ (root)`. Press Save.
3. After a few minutes the site is online at `https://YOUR-NAME.github.io/YOUR-REPOSITORY/`.

Never put a key of an AI service into these files.

## What is in here

| Files | What they are |
| --- | --- |
| `index.html`, `mfx-….js` | the website. These have to stay next to each other at the top |
| `START-HERE.txt`, the PDF guides | how to use it, and what is new |
| `AEROFORGE.mfx`, `THERMOFORGE.mfx`, `samples` | projects to open with "Open file" |
| `source/forge-1.zip` and the others | the whole program: code, pictures and projects. Unpacked into one place they make the folder `forge` |
| files that end in `.part1`, `.part2` | large files, cut for GitHub. `python3 tools/join.py` puts them together again |
| `tools`, `split.py`, `build.py` | put changed code into the website again |
| `Chess-Engine` | licence, authors and source code of Stockfish |
| `Roblox-Studio`, `Reference`, `motion-samples`, the other files | everything else from the full version |

The full version on a computer has the website in one single file. To get that file, open the website, press Studio tools and choose "Save website copy".

## Chess engine

The chess game uses Stockfish 17 (Stockfish.js 17.1.0, unchanged, in `mfx-chess.js`). Stockfish is free software under the GNU General Public License, version 3. Source code: https://github.com/nmrugg/stockfish.js/tree/v17.1.0. The licence and the authors are in `Stockfish-licence.txt`; keep that file next to the others.

## Credits

MECHFORGE X  
Aerospace & Mechanical Engineering  
Ali AlSawad  
STEX | Al-Bassam School
