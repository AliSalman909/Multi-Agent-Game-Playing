# Assignment 3 — Multi-Agent Game Playing in Stochastic Environments

> Artificial Intelligence Course — Expectiminimax with Alpha-Beta Pruning  
> Built with Python 3.11 · Dear PyGui

---

## What This Is

A **Stochastic Battlefield Game** where three AI agents compete for territory on a 2D grid. Each agent uses the **Expectiminimax algorithm** to decide its moves, with Alpha-Beta pruning to make the search feasible. The agents have deliberately unequal capabilities — different search depths, vision ranges, and evaluation functions — simulating the difference between an expert, intermediate, and novice player.

The game is fully visual, built with Dear PyGui, and runs step-by-step or automatically.

---

## The Three Agents

| Agent | Label | Search Depth | Vision | Chance Branches | Eval Function | Transposition Table |
|---|---|---|---|---|---|---|
| A | Expert | 7 | Full board | All 6 | 5 factors | Yes |
| B | Intermediate | 5 | 5-cell radius | All 6 | 3 factors | No |
| C | Novice | 3 | 3-cell radius | Top-2 only | Score diff only | No |

---

## Algorithm

**Expectiminimax** — an extension of Minimax for stochastic environments.

The game tree has three node types:
- **MAX Node** — current agent picks the action that maximises expected utility
- **MIN Node** — all other agents are treated as minimisers (paranoid assumption)
- **CHANCE Node** — appears after combat actions; computes probability-weighted average of all die outcomes

Alpha-Beta pruning is applied at MAX and MIN nodes only. Chance Nodes must evaluate all branches to maintain correct probability weighting.

### Optimizations Implemented
1. **Alpha-Beta Pruning** — cuts irrelevant branches at MAX/MIN nodes
2. **Move Ordering** — attacks evaluated first to trigger pruning earlier
3. **Branching Factor Reduction** — illegal/dominated actions removed before search; action cap applied after ordering
4. **Transposition Table** — Expert only; caches repeated board states to avoid redundant re-expansion

---

## Game Rules (Quick Summary)

**Board cells:** Empty `.` · Obstacle `X` · Fortress `F` · Minefield `M` · Owned `A/B/C`

**Each agent has:**
- 2 units (soldiers)
- 20 energy (shared between both units, does not regenerate)
- At energy = 0 the agent is locked to Wait for the rest of the game

**Actions per turn (joint — both units act together):**
- **Move** — step onto adjacent cell; captures empty cells instantly; triggers combat on opponent cells
- **Attack** — fight adjacent opponent cell without moving
- **Fortify** — raise defense of adjacent own cell by 1 (max 3)
- **Wait** — do nothing (costs 1 energy unless at 0)

**Combat (9-sided die):**

| Outcome | Probability | Effect |
|---|---|---|
| Attack Fails + penalty | 0.20 | Defender keeps cell; attacker loses 1 extra energy |
| Attack Fails free | 0.15 | Defender keeps cell; no penalty |
| Partial Success | 0.16 | Cell goes Empty (nobody owns it) |
| Partial + Advance | 0.12 | Cell goes Empty; attacker moves onto it |
| Full Success | 0.26 | Defender's defense value drops by 1 |
| Critical Hit | 0.11 | Defense drops by 1; attacker gets +2 bonus score |

**Scoring:**
- +1 per owned regular cell per round
- +3 per owned Fortress per round
- +5 for eliminating an opponent
- +2 bonus on Critical Hit

**Game ends when:**
- Round 30 is reached — highest score wins
- Any agent owns more than 60% of non-obstacle cells — immediate win
- An agent loses all units — eliminated; game continues

**Random events each round:**
- Supply Drop · Earthquake · Reinforcement · Fog of War (25% each)

---

## Project Structure

```
code.py   ← single Python file; all game logic, search, and GUI
exampleboard.txt        ← board configuration (grid layout + starting positions)
exampleresults.txt      ← auto-generated after game; per-move node reports + final scores
```

---

## Requirements

- Python 3.11 (Dear PyGui does not support Python 3.13)
- Dear PyGui

```bash
py -3.11 -m pip install dearpygui
```

---

## How to Run

```bash
# Default board (board.txt in same directory)
py -3.11 assignment3.py

# Custom board file
py -3.11 assignment3.py myboard.txt
```

If `board.txt` is not found, the program automatically creates the example 8×8 board from the assignment.

---

## Board File Format

```
N M R
<N lines of M characters>
A_startCol A_startRow
B_startCol B_startRow
C_startCol C_startRow
```

**Cell characters:** `.` empty · `X` obstacle · `F` fortress · `M` minefield

**Example (8×8, 30 rounds):**
```
8 8 30
........
.X..F...
....X...
..M.....
.......M
...X....
..F..X..
........
0 0
7 0
3 7
```

Agent A starts top-left `(0,0)`, B top-right `(7,0)`, C bottom-center `(3,7)`.

---

## GUI Controls

| Control | What it does |
|---|---|
| **Next Move** | Advance exactly one agent turn |
| **Run / Pause** | Auto-play the game continuously |
| **Speed slider** | Set delay between moves (0.05s – 2.0s) |

**Board colours:**
- Blue = Agent A (Expert)
- Green = Agent B (Intermediate)
- Orange = Agent C (Novice)
- Gold = Fortress
- Dark red = Minefield
- Dark grey = Obstacle
- Light grey = Empty

Numbers in the top-right corner of each cell = current defense value.  
Coloured circles = unit positions.

---

## Output — results.txt

After every move:
```
Move  12 | Agent A (Expert)       | Action: Attack-S | Move-E
  Expectiminimax nodes explored :      4,821
  Nodes pruned (Alpha-Beta)     :      1,203  (24.9%)
  Chosen action value (utility) :      0.730
```

At game end — summary table with total nodes, pruned count, and pruning efficiency per agent, plus final scores and winner declaration.

---

## Evaluation Function

Expert uses all 5 factors:

```
V = 3.0 × score_differential
  + 2.0 × territory_control
  + 0.8 × positional_advantage
  - 1.2 × threat_assessment
  + 0.5 × energy_advantage
```

Intermediate uses 3 factors (score diff + territory + energy).  
Novice uses score differential only (greedy).

---

## Changing Depths

For testing/demo use reduced depths (fast):
```python
class ExpertCfg(AgentCfg):
    depth = 3   # normally 7

class IntermCfg(AgentCfg):
    depth = 2   # normally 5

class NoviceCfg(AgentCfg):
    depth = 2   # normally 3
```

For final submission restore to `7 / 5 / 3`.

---

## Notes

- Environmental events (Earthquake, Supply Drop, etc.) and Minefield events are resolved during actual gameplay only — not modelled as Chance Nodes inside the search tree
- All probability tables are stored as Python data structures (not hardcoded inline) — easily configurable
- The solution is fully generalised — works on any valid `board.txt` regardless of grid size, obstacle layout, or starting positions
