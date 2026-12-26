# Maze Runner: Q-Learning Agent

A reinforcement learning agent that learns to navigate a grid maze from a start cell to a target cell using Q-Learning. The agent is never told the path. It learns from rewards and penalties through trial and error.

## Files
- `sourcecode.ipynb`: full code (maze environment, Q-learning, plots, experiments)
- `README.md`: this file
- `report`: technical report (Q-learning, rewards, implementation, experiments, observations)
- `images/`: saved plots (learning curves, before/after, experiment comparison)

## Installation
Requires Python 3.9+.

```
pip install numpy matplotlib jupyter
```

## How to run
1. Open a terminal in this folder and run `jupyter notebook`
   (or open `sourcecode.ipynb` in VS Code with the Jupyter extension).
2. Choose **Run All**. The cells run in order:
   maze and `step()` -> training -> path drawing -> learning plots
   -> before/after demo -> evaluation -> experiments -> comparison plots.
3. Training takes only a few seconds.

## What it does
- **Maze:** 5x5 grid, walls, start (0,0), target (4,4). State = (row, col). Actions = up, down, left, right.
- **Rewards:** -10 for hitting a wall or leaving the grid (agent stays in place), -1 per normal step, +100 for reaching the target.
- **Algorithm:** Q-learning with an epsilon-greedy policy.
  `Q[s,a] += alpha * (r + gamma * max Q[s'] - Q[s,a])`
- **Default settings:** alpha = 0.1, gamma = 0.9, epsilon from 1.0 decaying by 0.995 per episode to a minimum of 0.05, 1000 episodes, 100 max steps. Each episode starts from a random free cell.

## Results
- Before training: the agent gets stuck, 30 steps, reward -300, target not reached.
- After training: 8 steps from the start, reward 93, target reached.
- From all 16 free cells, the trained agent takes the shortest path (checked against BFS).

## Experiments
Changed one setting at a time: alpha, gamma, epsilon decay, wall penalty, step penalty, goal reward, and fixed vs random start. A fixed start left some cells without an optimal path (88% optimal), so random starts are used. See the report for the full table and analysis.

## Limitations
The Q-table works only for small, fixed mazes. A new maze needs retraining, and larger mazes would need function approximation (for example a Deep Q-Network).