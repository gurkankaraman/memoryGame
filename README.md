# Memory Game

A console-based memory matching card game written in C++. Supports saving/loading progress and customizable board sizes.

## Build

The game is a single source file, `memory_game/main.cpp`. It runs on Windows.

### Command line (no Visual Studio needed)

With a MinGW-w64 `g++` on your PATH, run this in the repository root:

```
g++ -std=c++17 -O2 -static memory_game/main.cpp -o memory_game.exe
```

`-static` puts the C++ runtime inside the exe, so `memory_game.exe` runs on other Windows PCs without extra DLLs.

### Visual Studio

Open `memory_game.sln` in Visual Studio 2022 (with the "Desktop development with C++" workload), select `Release` and `x64`, then choose Build > Build Solution. The exe is written to `x64/Release/memory_game.exe`.

## Run

Run it from the `memory_game` folder, where the save files are:

```
cd memory_game
..\memory_game.exe
```

## How to play

- Press `1` for a new game, `2` to load the previous game, `3` to quit.
- Rows and columns must each be at least 4, and the total number of cards must be even.
- The cards are shown for 5 seconds, then hidden (`0` means hidden).
- Enter a card as row and column, for example `1 3`.
- A match gives 3 points, a miss costs 1.
- Type a letter instead of a coordinate to save and return to the main menu.

The save files (`arr2.txt`, `arr3.txt`, `main.txt`) are read from and written to the folder you run the game from. Loading needs these files to be there.
