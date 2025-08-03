# Conway's Game of Life

This project is an implementation of Conway's Game of Life, a zero-player game devised by the mathematician John Horton Conway. It is a classic example of a cellular automaton where complex, emergent patterns arise from a very simple set of rules.

The "game" evolves on a grid of cells, each of which can be in one of two states: alive or dead. Each cell interacts with its eight neighbours, and at each step in time, the following transitions occur:
1.  Any live cell with fewer than two live neighbours dies (underpopulation).
2.  Any live cell with two or three live neighbours lives on to the next generation.
3.  Any live cell with more than three live neighbours dies (overpopulation).
4.  Any dead cell with exactly three live neighbours becomes a live cell (reproduction).

This simulation demonstrates how these simple rules can produce intricate and unpredictable patterns, such as static "still lifes," oscillating "oscillators," and patterns that move across the grid like "gliders."

*This project was completed as part of the Complex Systems course (Fall 2023).*

### Key Concepts
* Cellular Automata
* Emergent Behavior
* Complexity from Simple Rules
* Turing Completeness