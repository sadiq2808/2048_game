# 2048 Game in Python

A simple **console-based 2048 game built with Python**.

This project implements the core logic of the classic 2048 puzzle game using a **4×4 grid**. The game runs directly in the terminal and does not require a graphical user interface (GUI).

# Features

-  Console-based gameplay
-  4×4 game grid
-  Move tiles Up
-  Move tiles Down
-  Move tiles Left
-  Move tiles Right
-  Automatic tile compression
-  Merging of equal tiles
-  Random generation of new `2` tiles
-  Win detection when reaching `2048`
-  Game-over detection

# Project Structure

text
2048-Game/
│
├── 2048.py
├── logic.py
└── README.md

# 2048.py
The main file of the game.
It:
- Starts the game
- Displays the available commands
- Gets input from the player
- Calls the movement functions
- Displays the current game board
- Checks the current game status

The available controls are:
text
W / w → Move Up
S / s → Move Down
A / a → Move Left
D / d → Move Right

# logic.py
Contains the main game logic, including:
- Creating the 4×4 grid
- Adding new `2` tiles
- Compressing the grid
- Merging equal tiles
- Moving tiles
- Transposing the grid
- Reversing the grid
- Checking whether the player has won or lost


# How the Game Works

The game uses a 4×4 matrix:

text
[0, 0, 0, 0]
[0, 0, 2, 0]
[0, 0, 0, 0]
[0, 4, 0, 0]


A `0` represents an empty cell.

When two equal tiles are next to each other, they can be merged.

For example:

text
[2, 2, 0, 0]


becomes:

text
[4, 0, 0, 0]


Another example:

text
[4, 4, 8, 8]


becomes:
text
[8, 16, 0, 0]
The goal is to create:
text
2048

# Winning

The player wins when any cell contains:
text
2048


# Game Over

The game is lost when:
- There are no empty cells, and
- No adjacent equal tiles can be merged.
The game checks the board after every move to determine whether the current state is:

text
GAME NOT OVER

text
WON


or:

text
LOST

# Technologies

- Python 3
- Random module
- Lists / Matrices
- Functions
- Loops
- Conditional statements

#Concepts Practiced

This project is useful for practicing:
- Python functions
- 2D lists
- Matrix manipulation
- Loops
- Conditions
- Random number generation
- Modular programming
- Game logic
- User input
- Problem solving

# Author

**Sayed Mohammad Sadiq Alawi**

