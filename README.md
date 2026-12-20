# Tic-Tac-Toe (MIT App Inventor)

A two-player Tic-Tac-Toe app for Android, built with MIT App Inventor's block-based programming (January 2025).

## Features

- 3×3 grid of buttons; X always starts and turns alternate automatically
- A label shows whose turn it is
- Win detection on all 8 lines (3 rows, 3 columns, 2 diagonals) and tie detection after 9 moves, with a pop-up message
- A Reset button starts a new game at any time

## How the blocks work

| Block | Role |
|---|---|
| `newGame` | Clears the 9 buttons, resets the turn to X, the move counter and the winner |
| `onceClicked(button)` | Places the current player's mark if the square is empty and nobody has won yet, then switches turns and calls `hasWon` |
| `hasWon` | Checks the 8 winning lines through `isWinning` and shows the result (win or tie) |
| `isWinning(x, x2, x3)` | Records a winner when three squares hold the same mark |

## Open the project

1. Go to [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu) and sign in.
2. Choose **Projects > Import project (.aia) from my computer** and select `TicTacToeGame.aia`.
3. Test it with the MIT AI2 Companion app, or build an APK from **Build**.

The `src/` folder holds the same project unpacked (`Screen1.scm` is the screen layout, `Screen1.bky` the blocks) so it can be read without App Inventor. `docs/TicTacToeGame_Explanation.docx` is the presentation of the project.

## Author

Armando Kumani, Department of Informatics, University of Piraeus.
