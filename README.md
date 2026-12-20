# Circuit-Cascade-game
A console puzzle game in C++. Rotate and swap wire tiles to connect a power source to a battery. Complete a circuit and the powered wires are replaced with random tiles. If the new tiles connect again, you get a cascade with a bigger multiplier.
This repository contains the Phase 3 version: the full game rebuilt with functions, with the high scores saved in a file.
Made by Muhammad Haseeb Butt and Muhammad Hassaan Khan, BSSE-1B, FAST-NUCES Faisalabad-Chiniot Campus, for Programming Fundamentals (Fall 2026).
How to run
Visual Studio: create a Console App (C++) project, paste the code into the `.cpp` file, then press `Ctrl+F5`.
g++:
```
g++ -o circuitcascade main.cpp
./circuitcascade
```
Use Windows Terminal or a recent Command Prompt so the colours show. The scores are saved in `highscores.txt`, in the folder the program runs from.
How to play
The board is 8 x 8. Energy starts at the source `S`. Build a path to a battery `B` before your moves run out. Two tiles connect only if both have an arm on the side they share.
Command	What it does
`R row col`	Rotate a tile a quarter turn clockwise (1 move)
`S row col U/D/L/R`	Swap a tile with its neighbour (1 move)
`H`	Hint (free, limited per level)
`HELP`	Show the commands
`Q`	Quit the level
Scoring: `points = tiles x 10 x multiplier + 100 per battery`. The multiplier is the stage number (x1, x2, then x3 at most). Moves left give a bonus of 10 points each when you win.
Level	Moves	Target	Hints
1 First Spark	25	400	3
2 Twin Cells	22	1000	3
3 Power Grid	20	1800	2
How the code works
`main()` is short and has no game logic. Every job is its own function, so there is no repeated code. For example, the network search is written once in `findNetwork`.
Group	Main functions
Input	`readLine`, `trimSpaces`, `parseInt`, `readPlayerName`, `readMenuChoice`
Board and network	`isInside`, `opensToward`, `isConnected`, `randomTile`, `startLevel`, `findNetwork`
Moves and scoring	`checkRotate`, `checkSwap`, `doRotate`, `doSwap`, `resolveCascades`, `findHint`
Screens	`displayScreen`, `displayBoard`, `showHelp`, `showHowToPlay`
High scores and file	`addHighScore`, `loadHighScores`, `saveHighScores`
Game flow	`handleCommand`, `checkLevelEnd`, `playLevel`, `runMainMenu`
The program runs as a chain of calls:
```
main -> runMainMenu -> playOneLevel -> playLevel -> handleCommand
                                                 -> resolveCascades -> findNetwork
```
Each time around the level loop in `playLevel`, the program finds the powered tiles, draws the screen, reads a command and carries it out. After an accepted move it scores the circuits and cascades, then checks for a win or loss.
High scores
The best 5 won levels are saved in `highscores.txt`:
```
3
Ayesha Khan
1850 3
Sam
1320 2
Bilal 7
720 1
```
The first line is the count. Each entry then has the name, and the score and level. A missing file gives an empty table. A damaged file gives a warning and an empty table, never a half-loaded one.
Testing
Set `DEV\_TEST` at the top of the code to `1`, `2`, `3` or `4` to start with a fixed test board. For example, on board 1, `R 4 4` completes a circuit worth 160 points. Set it back to `0` to play normally.
Rules followed
No global variables (constants only)
No `string`, `vector` or classes
Arrays that a function only reads are `const`
`main()` has no game logic
