# Adversarial Search: Connect Four

## Overview

This project implements a Connect Four AI using **depth-limited Minimax search with Alpha-Beta pruning**. A human player (Red) can play against the AI (Yellow) inside a Jupyter/Colab notebook. It was completed as the Week 4 adversarial search assignment.

## Repository Contents

- `connect_four_alpha_beta.ipynb`: the complete notebook, with outputs saved.
- `requirements.txt`: the Python dependencies.
- `README.md`: this file.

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

## Installation

### Option 1: Google Colab (recommended)

1. Open `connect_four_alpha_beta.ipynb` in Google Colab (upload it, or open it from GitHub).
2. Click **Runtime → Run all**. No installation is needed, because the required libraries are already available.

### Option 2: Run locally

1. Clone the repository:
   ```
   git clone https://github.com/nishastha-23/adversarial-search-connect-four.git
   cd adversarial-search-connect-four
   ```
2. Install the dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Start Jupyter and open the notebook:
   ```
   jupyter notebook connect_four_alpha_beta.ipynb
   ```
4. Select **Kernel → Restart & Run All**.

## Usage

- Use the column buttons (0 to 6) to drop a piece, and press **Reset** to start a new game.
- In Human vs AI mode you play Red and the AI replies immediately after each of your moves.
- The AI search depth is set by the `DEPTH` variable (default 5). A smaller value is faster and a larger value is stronger.

## Results

Plain minimax and Alpha-Beta returned the same value and move, but Alpha-Beta visited far fewer nodes.

| Depth | Minimax nodes | Alpha-Beta nodes | Reduction |
|------:|--------------:|-----------------:|----------:|
| 3 | 400 | 152 | 2.6x |
| 4 | 2717 | 357 | 7.6x |

## Technologies

Python 3, NumPy, Matplotlib, ipywidgets
