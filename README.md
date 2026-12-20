# Circuit Cascade

A C++ console puzzle game where you rotate and swap wire tiles to connect a power source to batteries. Power connected batteries to score points, trigger cascades, and reach each level's target before you run out of moves.

This repository contains **Phase 3** of our Programming Fundamentals project. It restructures the Phase 2 game into reusable functions and adds file handling so high scores are saved between runs.

## Project Details

- **Course:** Programming Fundamentals (C++)
- **Semester:** Fall 2026
- **Section:** BSSE-1B
- **Campus:** FAST-NUCES, Faisalabad–Chiniot Campus
- **Team:** Muhammad Haseeb Butt and Muhammad Hassaan Khan

## Features

- 8 × 8 game board with three playable levels.
- Rotate tiles or swap them with adjacent tiles to build a path.
- Connection detection: both neighbouring tiles must have matching open sides.
- Queue-based network search to find every tile powered from the source.
- Circuit scoring and automatic cascades with increasing multipliers (up to ×3).
- Limited hints that test possible moves on a copy of the board.
- Coloured board display to distinguish powered tiles and connections.
- Top-five high-score table saved to `highscores.txt`.
- Input validation for player names, menus, and game commands.

## Getting Started

### Requirements

- A C++ compiler (such as `g++`) or Microsoft Visual Studio.
- A terminal that supports ANSI colour escape codes for the coloured board display.

### Compile and run with g++

Run these commands from the folder containing the source file:

```bash
g++ -std=c++11 PH3_26F-3046.cpp -o circuitcascade
./circuitcascade
```

On Windows, run the generated executable with:

```powershell
.\circuitcascade.exe
```

If the source file has a different name in your checkout, replace `PH3_26F-3046.cpp` with that filename.

### Run with Visual Studio

1. Create or open a C++ Console App project.
2. Add `PH3_26F-3046.cpp` to the project.
3. Build the solution.
4. Run with **Ctrl + F5**.

The game creates or updates `highscores.txt` in its **working directory** when a winning score is added to the high-score table.

## How to Play

The board has 8 rows and 8 columns. Energy starts at the source (`S`). Rotate or swap wire tiles to create a path to a battery (`B`). Two neighbouring tiles connect only when **both tiles have an open arm facing each other**.

### Commands

| Command | Action | Uses a move? |
|---|---|:---:|
| `R row col` | Rotate the tile at the given row and column 90° clockwise. | Yes |
| `S row col U/R/D/L` | Swap the selected tile with its neighbour in the given direction. | Yes |
| `H` | Request a hint. Hints are limited in each level. | No |
| `HELP` | Display the command list. | No |
| `Q` | Ask for confirmation to quit the current level. | No |

Rows and columns are entered from **1 to 8**. For example, `R 3 4` rotates the tile in row 3, column 4. Swap directions can also be entered as `UP`, `RIGHT`, `DOWN`, or `LEFT`.

## Levels and Scoring

| Level | Name | Moves | Target score | Hints |
|:---:|---|---:|---:|---:|
| 1 | First Spark | 25 | 400 | 3 |
| 2 | Twin Cells | 22 | 1,000 | 3 |
| 3 | Power Grid | 20 | 1,800 | 2 |

When a battery becomes powered, the game completes a circuit stage. Powered wire tiles are replaced with new random tiles, and the game checks for another circuit. If another battery is powered, a cascade begins.

**Stage score:**

```text
(powered wire tiles × 10 × multiplier) + (powered batteries × 100)
```

The multiplier increases with the stage: **×1, ×2, then ×3 maximum**. When you win, each remaining move adds a **10-point bonus**.

## High Scores and File Handling

The game keeps the **top five winning level scores**, ordered from highest to lowest. Each entry stores the player's name, score, and level.

High scores are loaded from `highscores.txt` when the program starts and saved after a new score is added. If the file does not exist, the game starts with an empty high-score table. If the file is damaged or has an invalid format, the game displays a warning and starts with an empty table rather than loading incomplete data.

The file format is:

```text
3
Ayesha Khan
1850 3
Sam
1320 2
Bilal 7
720 1
```

The first line is the number of entries. Each entry then contains the player's name on one line, followed by the score and level on the next line.

## How the Code Is Organized

Phase 3 gives each major task its own function. This makes the program easier to read, test, and maintain. For example:

| Area | Example functions | Responsibility |
|---|---|---|
| Input | `readLine`, `trimSpaces`, `parseInt`, `splitTokens`, `readPlayerName`, `readMenuChoice` | Read, clean, convert, and validate input. |
| Board and network | `fillBoard`, `startLevel`, `opensToward`, `isConnected`, `findNetwork` | Build the board and find tiles connected to the source. |
| Moves and hints | `checkRotate`, `checkSwap`, `doRotate`, `doSwap`, `findHint` | Validate moves, update tiles, and search for helpful moves. |
| Scoring | `resolveCascades`, `replacePowered`, `checkLevelEnd` | Score circuits, generate cascades, and check win/loss conditions. |
| Display | `displayScreen`, `displayBoard`, `printCellLine`, `showHelp` | Draw the board and display game information. |
| High scores | `addHighScore`, `readScoreFile`, `loadHighScores`, `saveHighScores` | Maintain the score table and handle the score file. |
| Game flow | `handleCommand`, `playLevel`, `playOneLevel`, `runMainMenu` | Coordinate commands, levels, and menus. |

At a high level, the game starts in `main()`, loads the high scores, reads the player's name, and enters the main menu. When a level begins, `playLevel()` creates the board and runs the level loop. Accepted moves are resolved through the scoring and cascade logic.

## Testing

The project uses four fixed test boards and three groups of tests:

- **V1–V4:** Fixed-board tests for move results, network counts, and scoring.
- **T1–T10:** Game behaviour tests covering input, menus, board setup, commands, scoring, hints, win/loss conditions, high scores, and quitting.
- **F1–F9:** File-handling tests covering missing, valid, unsorted, and damaged high-score files, as well as saving scores.

Our Phase 3 test log records **23/23 tests passed** across V1–V4, T1–T10, and F1–F9.

### Run a fixed test board

At the top of the source file, change:

```cpp
const int DEV_TEST = 0;
```

to `1`, `2`, `3`, or `4` to start with the corresponding fixed test board. For normal gameplay, keep it set to `0`.

For example, on fixed board V1, the command `R 4 4` completes a circuit with a stage score of **160 points**.

## Phase 3 Requirements

The implementation follows the Phase 3 project constraints:

- Each major task is separated into a function, with prototypes before `main()`.
- `main()` coordinates the program and contains no game logic.
- No global variables are used; constants and lookup tables are defined outside functions.
- Arrays that are only read by a function are declared `const` in its parameters.
- The implementation uses character arrays and built-in arrays rather than `string`, `vector`, or classes.
- High scores are stored in `highscores.txt`.

---

*Created as a team project for Programming Fundamentals, Fall 2026.*
