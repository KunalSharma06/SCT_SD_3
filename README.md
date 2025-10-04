# Sudoku Solver (Java) 🧩

A **console-based Sudoku Solver** built in Java using the **backtracking algorithm**.  
This program can solve Sudoku puzzles of any valid size, including 4×4, 6×6, and 9×9. Users can enter the puzzle via the console, and the program will display the solved board clearly.

---

## Features

- ✅ Solve Sudoku puzzles automatically  
- ✅ Works for different Sudoku sizes  
- ✅ Enter `0` for empty cells  
- ✅ Displays input and solved Sudoku boards in a readable format  
- ✅ Option to solve multiple puzzles in one run  
- ✅ Easy-to-understand console interface  

---

## How It Works

The program uses the **backtracking algorithm**, a recursive approach:

1. Start at the first empty cell (with value `0`)  
2. Try numbers from `1` to `N`  
3. Check if the number is safe to place (no duplicates in the same row, column, or subgrid)  
4. If safe, place the number and move to the next empty cell  
5. If stuck (no number works), **backtrack** to previous cells and try a different number  
6. Repeat until the puzzle is solved or determined unsolvable  

---

## Supported Sudoku Sizes

- **Standard 9×9 Sudoku** (3×3 subgrid)  
- **4×4 Sudoku** (2×2 subgrid)  
- **6×6 Sudoku** (2×3 subgrid)  
- **Custom sizes** where the number of rows × columns forms a perfect square  

---

## Installation

1. Make sure **Java** is installed on your system.  
2. Clone the repository:
```bash
git clone https://github.com/yourusername/sudoku-solver-java.git
cd sudoku-solver-java
