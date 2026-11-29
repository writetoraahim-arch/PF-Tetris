# PF Tetris

A Tetris game written in C++ with SFML 3, made for CS1002 Programming Fundamentals (Fall 2026) at FAST-NUCES Lahore.

## Team Members

| Name | Roll Number |
|---|---|
| Ahmed Bilal | 26L-2517 |
| Muhammad Hassaan | 26L-2521 |
| Raahim Zeeshan | 26L-2519 |

## Screenshot

![Gameplay screenshot]<img width="960" height="506" alt="screenshot" src="https://github.com/user-attachments/assets/c2f9f44f-e149-46e2-9398-6565b2a0ae27" />


## Controls

| Key | Action |
|---|---|
| Left Arrow / A | Move piece left |
| Right Arrow / D | Move piece right |
| Down Arrow / S | Move piece down |
| Up Arrow / W | Rotate piece clockwise (move up in the menu) |
| Space | Hard drop (piece falls straight down and locks) |
| Enter | Select a menu option / return to the menu after Game Over |
| Esc | Save the game and return to the menu |
| C | Hold piece (bonus) |

## Features

- 520 x 640 window with a 60 FPS game loop (input, update, draw)
- Seven pieces loaded from `pieces.txt` into a 3D array, with an error message if the file is missing
- Moving and rotating, with one `canPlace` function checking every move
- Automatic falling, locking and hard drop
- Line clearing, including several rows at once, with points of 100 / 300 / 500 / 800
- Score, lines, level and next piece shown in the side panel
- Levels go up every 10 lines and the pieces fall faster
- Main menu (New Game, Continue, Exit) and a Game Over screen
- Save and continue using `savegame.txt`
- Shadow piece showing where the piece will land
- [Hold piece with the C key (add this line only if it works)]

## How to Run

1. Install Visual Studio with the "Desktop development with C++" workload.
2. Install SFML 3 and set it up following the official tutorial (this project uses the static libraries and the `SFML_STATIC` definition).
3. Clone this repository: `https://github.com/writetoraahim-arch/PF-Tetris.git`
4. Open `Ping Pong Game.slnx` in Visual Studio.
5. Set the configuration to **Debug** and **x64**.
6. If SFML is installed in a different folder, update the include and library paths in **Project > Properties**.
7. Build and run with **F5**.

`pieces.txt` must be in the same folder as the program. `savegame.txt` is created by the game when you press Esc while playing.

## Save File Format

- Line 1: score, lines, level
- Line 2: next piece (0 to 6)
- Lines 3 to 22: the 20 board rows, with 10 numbers each (0 is empty, 1 to 7 is the piece colour)

## Work Division

- **Muhammad Hassaan:** loading pieces, `canPlace`, moving, rotating and `updatePlaying`
- **Raahim Zeeshan:** falling, locking, line clearing, scoring, levels and the shadow piece
- **Ahmed Bilal:** menu, game states, game over, saving and loading
