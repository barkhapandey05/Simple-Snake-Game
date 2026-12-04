# Snake Game in C++

A simple console-based Snake game written in C++ for Windows.

## Requirements

- Windows
- A C++ compiler such as MinGW-w64 (`g++`)

The program uses Windows-specific headers and console functions, including `windows.h`, `conio.h`, and `system("cls")`.

## Build

Open a terminal in this folder and run:

```powershell
g++ -std=c++11 Snake-game-using-C++.cpp -o Snake-game-using-C++.exe
```

## Run

```powershell
.\Snake-game-using-C++.exe
```

## Controls

| Key | Action |
| --- | --- |
| W or 8 | Move up |
| A or 4 | Move left |
| S or 2 | Move down |
| D or 6 | Move right |
| X | Quit |

Move the snake (`O`) to the fruit (`F`) to earn 10 points. Avoid the walls and the snake's tail (`o`).
