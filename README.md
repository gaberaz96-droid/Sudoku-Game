[README (4).md](https://github.com/user-attachments/files/35572415/README.4.md)
# Sudoku Game

A Java Swing desktop Sudoku project with an interactive 9×9 board, a number-selection keypad, and reusable validation components for detecting duplicate values in rows, columns, and 3×3 boxes.

## Overview

The current repository provides the initial desktop interface and validation building blocks. The board is populated with a predefined puzzle. Players can select a number from the keypad and place it into an editable cell.

The source also includes a validation model (`Verifier`, `RowChecker`, `ColumnChecker`, `BoxChecker`, and related result classes). The supplied `MainFrame` currently displays Undo, Verify, and Solve controls, but the uploaded implementation does not connect those controls to completed undo, verification, or solving actions. This README therefore describes those controls as interface elements, not finished features.

## Features implemented in the supplied source

- Java Swing main window.
- 9×9 Sudoku board displayed as a grid.
- Predefined puzzle values displayed as fixed cells.
- Number keypad containing values 1–9.
- Selection of a keypad number followed by placement into an editable cell.
- Visual separation of 3×3 Sudoku subgrids.
- Row, column, and box duplicate-checking classes.
- Structured validation results and duplicate reports.
- FlatLaf dark look and feel integration.
- NetBeans GUI form (`MainFrame.form`).

## Technology stack

- Java
- Java Swing
- FlatLaf (`FlatDarkLaf`)
- NetBeans GUI Builder / `.form` files
- Apache Ant build configuration

The NetBeans project settings should be checked to confirm the exact JDK and FlatLaf dependency location on your machine. The submitted project configuration may refer to a local library path.

## Project structure

```text
Sudoku-Game/
├── build.xml
├── manifest.mf
├── nbproject/
└── src/
    ├── Backend/
    │   ├── BoxChecker.java
    │   ├── ColumnChecker.java
    │   ├── DuplicateReport.java
    │   ├── RandomPairs.java
    │   ├── RowChecker.java
    │   ├── VerificationResult.java
    │   ├── Verifier.java
    │   └── Worker.java
    ├── Frontend/
    │   ├── MainFrame.java
    │   └── MainFrame.form
    └── sudoku/
        └── game/
            └── SudokuGame.java
```

### Main components

| Component | Responsibility |
|---|---|
| `MainFrame` | Creates the Swing window, Sudoku grid, keypad, and visible action controls. |
| `Tile` | Represents a board cell and stores its row and column indexes. |
| `setupBoard()` | Builds the 9×9 board and distinguishes predefined cells from editable cells. |
| `setupKeyPad()` | Creates the 1–9 number selection buttons. |
| `Verifier` | Defines the validation contract. |
| `Worker` | Base class for reusable validation tasks. |
| `RowChecker` | Detects repeated numbers within a row. |
| `ColumnChecker` | Detects repeated numbers within a column. |
| `BoxChecker` | Detects repeated numbers within a 3×3 box. |
| `VerificationResult` | Stores duplicate reports and indicates whether the checked board is valid. |
| `DuplicateReport` | Describes the region, duplicate value, and positions. |
| `RandomPairs` | Generates distinct random coordinate pairs in the range 0–80 for both coordinates. |

## Requirements

- A compatible JDK.
- Apache NetBeans (recommended because the project contains GUI Builder forms).
- FlatLaf library available on the project's classpath.
- Apache Ant, if building from the terminal.

## Setup

1. Clone or download this repository.
2. Open the project directory in NetBeans.
3. Inspect the project libraries and ensure FlatLaf is available.
4. If NetBeans reports a missing library, add the FlatLaf JAR to the project libraries and update the classpath.
5. Select the installed JDK for the project.
6. Clean and build the project.

## Run

In NetBeans, locate `Frontend.MainFrame` and run the project or run that class directly.

The GUI entry point is:

```java
Frontend.MainFrame
```

The `MainFrame` constructor initializes the window, creates the board, and sets up the keypad. The included `sudoku.game.SudokuGame` class is currently an empty starter entry point.

## How to use the current interface

1. Launch the application.
2. Select a number from the 1–9 keypad.
3. Select an editable cell on the Sudoku board to place the selected number.
4. Select a different keypad number to change the active number.
5. Select the active number again to clear the keypad selection.

Pre-filled puzzle cells are displayed separately from empty cells.

## Validation model

The backend is structured to check the three standard Sudoku regions:

- Rows: each row is scanned for repeated values.
- Columns: each column is scanned for repeated values.
- Boxes: each 3×3 subgrid is scanned for repeated values.

When a repeated value is found, a `DuplicateReport` is added to the `VerificationResult`.

## Current limitations

- The supplied source initializes a fixed puzzle rather than loading a puzzle from a file.
- The visible Undo, Verify, and Solve buttons are not wired to complete operations in the supplied `MainFrame.java`.
- A full Sudoku solver is not included in the supplied source.
- The current cell-entry action places the selected number; it does not demonstrate complete Sudoku rule enforcement or win-state handling.
- The `SudokuGame` starter class does not yet launch the GUI.
- The project should be checked for machine-specific library paths before sharing or building on another computer.

## Suggested future improvements

- Connect the Verify button to the backend validation classes.
- Implement a move history and Undo action.
- Implement a Sudoku solving algorithm.
- Add puzzle difficulty selection and puzzle generation.
- Prevent edits to predefined cells.
- Validate entries against row, column, and box constraints.
- Add completion detection, hints, and a reset option.
- Add automated tests for validation and game state.

## License

No license file is included in the supplied project. Add a license if you intend to distribute or accept contributions.

## Author

Developed as a Java Swing/Sudoku project. Replace this section with your name and relevant links.
