# JuleSkak

A small Christmas board game in Danish for the phone browser. Red and green nisser on a 6×6 board move like pawns in chess.

## Rules
- Each side has 12 nisser in two rows. Who plays red is random, and red moves first.
- A nisse moves one square straight forward onto an empty square, and captures one square diagonally forward.
- You win by reaching the far row, by taking all the opponent's nisser, or when the opponent has no legal move.
- The computer moves at random, but always captures when it can.

## Run
Open `index.html` in a browser. Everything is in one file: graphics are inline SVG and sound is Web Audio.

## Install as an app
The game is a PWA (installable web app) and works offline after the first visit.
1. Turn on GitHub Pages: Settings → Pages → Deploy from branch → `main` / root.
2. Open `https://qannaq-dev.github.io/JuleSkak/` on the phone.
3. Android (Chrome): menu ⋮ → "Installer app" / "Føj til startskærm". iPhone (Safari): Del → "Føj til hjemmeskærm".

When you change the game, bump `CACHE` in `sw.js` (e.g. `juleskak-v2`) so installed copies pick up the new files.
