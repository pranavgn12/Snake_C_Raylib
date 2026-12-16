# Snake C Raylib

A classic Snake game written in C with [raylib](https://www.raylib.com/).

![Snake game screenshot](https://github.com/user-attachments/assets/d767ac6e-cdfa-468a-8f19-2ec1a030f0a8)

## Features

- Grid-based snake movement
- Randomly placed food
- Score tracking
- Increasing movement speed as your score grows
- Growing snake body
- Automatic wraparound at the window edges
- Collision detection with the snake's body
- Game-over screen with mouse-click restart

## Controls

| Action | Keys |
| --- | --- |
| Move up | `W` or `Up Arrow` |
| Move right | `D` or `Right Arrow` |
| Move down | `S` or `Down Arrow` |
| Move left | `A` or `Left Arrow` |
| Restart after game over | Left mouse button |
| Exit | Window close button or `Esc` |

## Requirements

- Windows (the included batch files use Windows libraries)
- [MinGW-w64 GCC](https://www.mingw-w64.org/)
- [raylib 5.5](https://github.com/raysan5/raylib/releases/tag/5.5)

This project is configured for the `raylib-5.5_win64_mingw-w64.zip` package.

## Setup

1. Download and extract the raylib 5.5 MinGW package.
2. Copy the package's `include` directory into the project root.
3. Copy the package's `lib` directory into the project root.

The project root should contain:

```text
Snake_C_Raylib/
|-- include/
|-- lib/
|-- main.c
|-- Compile.bat
`-- Compile and run.bat
```

## Build and Run

Make sure `gcc` is available in your terminal or environment `PATH`.

### Compile only

Double-click `Compile.bat` or run:

```bat
Compile.bat
```

This creates `snake.exe`.

### Compile and run

Double-click `Compile and run.bat` or run:

```bat
"Compile and run.bat"
```

The batch file compiles and starts `snake.exe`.

### Build from the command line

```bat
gcc main.c -Iinclude -Llib -lraylib -lopengl32 -lgdi32 -lwinmm -osnake.exe
snake.exe
```

## How It Works

The game uses a fixed grid where both the snake and food are positioned in 30-pixel cells. The snake head stores the current direction, and the previous keypress for each body segment is used to propagate the body through the grid.

Food consumption adds 10 points, grows the snake, and selects a new food position that does not overlap the snake. The game target FPS increases every 40 points, making the snake faster as the score rises.

## Project Files

| File | Purpose |
| --- | --- |
| `main.c` | Game logic, rendering, input, collision detection, and main loop |
| `Compile.bat` | Builds `snake.exe` |
| `Compile and run.bat` | Builds and launches the game |

## Contributing

Contributions are welcome. Fork the repository, create a focused branch, and open a pull request with a clear description of your changes.
