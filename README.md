# Adversarial Search: Connect Four

## Overview

This project implements a Connect Four AI using **depth-limited Minimax search with Alpha-Beta pruning**. A human player (Red) can play against the AI (Yellow) inside a Google Colab notebook. It was completed as the Week 4 adversarial search assignment.

## Components

1. **Game Environment**
   - A 6×7 board stored as a NumPy array (0 = empty, 1 = Red, -1 = Yellow), with gravity so pieces fall to the lowest empty cell.
   - Game functions: `PLAYER`, `ACTIONS`, `RESULT`, `TERMINAL` and `UTILITY`.

2. **Heuristic Evaluation**
   - Scores every window of four cells from Red's perspective: +5 for 3 Red and 1 empty, +2 for 2 Red and 2 empty, -4 for 3 Yellow and 1 empty.
   - Adds +3 for each Red piece in the center column.

3. **Minimax with Alpha-Beta Pruning** (homework task)
   - Alpha is the best value the Maximizer can already guarantee, and Beta is the best value the Minimizer can already guarantee.
   - When `alpha >= beta`, the remaining branches are pruned.
   - Columns are searched center-first so that more branches are pruned.

4. **Interactive Gameplay**
   - Human vs Human and Human vs AI modes, played with column buttons (0 to 6) and a Reset button.

## Results

Plain minimax and Alpha-Beta returned the same value and move, but Alpha-Beta visited far fewer nodes.

| Depth | Minimax nodes | Alpha-Beta nodes | Reduction |
|------:|--------------:|-----------------:|----------:|
| 3 | 400 | 152 | 2.6x |
| 4 | 2717 | 357 | 7.6x |

## How to Run

1. Open `connect_four_alpha_beta.ipynb` in Google Colab.
2. Run all cells from top to bottom.
3. Click the column buttons to play. The AI search depth is set by `DEPTH` (default 5).

## Requirements

-Python 3
-NumPy, Matplotlib, ipywidgets
