# CROSS ME – Bridge Crossing Challenge

An interactive 2D browser-based Data Structures & Algorithms (DSA) educational game built with **HTML5, CSS3, and Vanilla JavaScript** to demonstrate real **Queue (FIFO)** and **Stack (LIFO)** operations.

## Project Structure

```text
cross-me-game/
├── index.html          # All 5 game screens + People CRUD modal
├── css/
│   └── style.css       # Cartoon 2D theme, water/walking animations, responsive layout
├── js/
│   ├── queue.js        # Genuine Queue (FIFO) class: enqueue, dequeue, peek, isEmpty, size, display
│   ├── stack.js        # Genuine Stack (LIFO) class: push, pop, peek, isEmpty, size, display
│   ├── game.js         # Core game logic, health rules, scoring, and state validation
│   ├── crud.js         # Pre-game People CRUD manager + Restore Default Setup
│   ├── animation.js    # Cartoon character rendering & bridge-walking animations
│   └── main.js         # UI controller connecting game engine, DOM, and visualizers
└── README.md           # Documentation & how to run
```

## How to Run

1. Open the `cross-me-game` folder in VS Code (or File Explorer).
2. Double-click `index.html` to open it directly in **Google Chrome** or **Microsoft Edge** (no backend, server, or external dependencies required).
3. Click **Play Game** to start!

## Game Rules & DSA Logic

- **Initial Setup**: 7 travelers (`P1`–`P7`) stand in a **Queue (FIFO)** on the left riverbank. One traveler is **HEAVY** (`2×` weight) and six are **NORMAL** (`1×` weight). The **Stack (LIFO)** starts empty, and **Bridge Health** starts at `100%`.
- **Normal Crossing**: `DEQUEUE` the front normal traveler → walks across the bridge → Bridge Health `-5%`, Score `+10`.
- **Heavy Traveler Rule**: The heavy traveler cannot cross directly while blocking normal travelers.
  1. Click **PUSH TO STACK** (`DEQUEUE` from Queue → `PUSH` onto Stack).
  2. Cross all remaining **NORMAL** travelers (`6 × -5% = -30%` health, leaving `70%`).
  3. Click **POP FROM STACK** (`POP` from Stack TOP).
  4. Click **MOVE TO REAR** (`ENQUEUE` at Queue REAR → `+15` bonus points).
  5. Click **CROSS BRIDGE** to let the heavy traveler cross (`-50%` health, `+20` score), leaving **`20%` Bridge Health** and triggering the **Victory** screen!
- **Bridge Collapse**: Health can never go below `0%`. Crossings that would push health below `0%` are rejected; if health reaches `0%`, **Game Over** is displayed.
