# PGN to Puzzles in En Croissant

Convert a PGN into a puzzle database for [En Croissant](https://encroissant.org), the free and open source chess database.

**Open the converter:** https://paulovasconcelos.github.io/pgn-to-puzzles/

**Rules of a puzzle database:** https://paulovasconcelos.github.io/pgn-to-puzzles/rules.html

## What it does

You give it a PGN with one game per puzzle: the position in the `FEN` header and the solution as the main line. It builds the `.duckdb` file that En Croissant reads in its Puzzles tab.

- Several PGN files can be joined into one database.
- En Croissant always plays one opponent move before you solve. If your PGN starts at the position to solve, the converter creates that move for you.
- Everything runs in your browser. Nothing is uploaded.
- Works on Windows, macOS and Linux.

## How to use the file

1. In En Croissant, open **Settings**, then **Directories**, and look at **Puzzles directory**.
2. Put the downloaded file in that folder.
3. Open a new **Puzzles** tab and pick it in **Select database**.
4. If no puzzle comes up, set the rating range in the puzzle settings so it includes your rating, with progressive mode off.

## Credits

Made by [Underkkover Chess](https://www.youtube.com/@Underkkover) for the En Croissant community. An independent tool, not an official part of En Croissant.

Built with [DuckDB-Wasm](https://github.com/duckdb/duckdb-wasm) (MIT), [chess.js](https://github.com/jhlywa/chess.js) (BSD-2-Clause) and [Stockfish.js 19](https://github.com/nmrugg/stockfish.js) (GPL-3.0, licence in `assets/stockfish/Copying.txt`).
