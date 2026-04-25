# fallingblocks

A tile-matching puzzle game where shaped blocks descend from the top of a rectangular playing field. The player manipulates each block as it falls, attempting to create complete horizontal lines that are then cleared from the board.

## Game Board

- The playing field is a grid of **10 columns x 20 rows**.
- The grid starts empty. Blocks accumulate from the bottom upward as they land.
- Each cell in the grid is either empty or occupied by a single filled square.

## The Pieces

There are **7 distinct piece shapes**, each composed of exactly 4 unit squares (called "tetrominoes"):

| Name | Shape | Description |
|------|-------|-------------|
| I | `####` | Four squares in a straight line |
| O | `##`<br>`##` | A 2x2 square |
| T | `.#.`<br>`###` | A T-shape |
| S | `.##`<br>`##.` | A right-skew shape |
| Z | `##.`<br>`.##` | A left-skew shape |
| L | `#..`<br>`###` | An L-shape |
| J | `..#`<br>`###` | A reverse L-shape |

Each piece type has a distinct color:

| Piece | Color |
|-------|-------|
| I | Cyan |
| O | Yellow |
| T | Purple |
| S | Green |
| Z | Red |
| L | Orange |
| J | Blue |

## Piece Spawning

- Pieces are selected from the set of 7 using a **random bag** system: all 7 pieces are shuffled into a bag, and pieces are drawn one at a time. When the bag is empty, a new shuffled bag of all 7 is generated. This guarantees every piece appears exactly once per cycle of 7.
- Each new piece spawns at the **top-center** of the board (columns 4-6, rows 0-1, depending on piece width).
- The piece spawns in its default rotation (orientation 0).
- A **next piece preview** displays the upcoming piece so the player can plan ahead.

## Controls and Movement

The player can perform the following actions on the currently falling piece:

| Action | Description |
|--------|-------------|
| Move Left | Shift the piece one column to the left |
| Move Right | Shift the piece one column to the right |
| Soft Drop | Accelerate the piece downward (faster than gravity) |
| Hard Drop | Instantly drop the piece to the lowest valid position and lock it |
| Rotate Clockwise | Rotate the piece 90 degrees clockwise |
| Rotate Counter-Clockwise | Rotate the piece 90 degrees counter-clockwise |
| Hold | Swap the current piece with the held piece (once per drop) |

All movements and rotations are constrained: a piece cannot move into a wall, the floor, or any occupied cell.

## Rotation System

- Each piece has **4 rotation states** (0, 1, 2, 3), except the O-piece which has only 1 (it is rotationally symmetric).
- When a rotation would cause the piece to overlap a wall or occupied cell, a **wall kick** is attempted. The game tests a set of alternate positions (offsets) for the rotated piece. If any offset results in a valid placement, the rotation succeeds at that offset. If none work, the rotation is rejected.
- Wall kick offset data follows the **Super Rotation System (SRS)** standard, with separate tables for the I-piece and all other pieces.

## Gravity and Dropping

- The active piece falls downward by one row at regular intervals determined by the current **gravity speed**.
- Gravity speed increases as the player progresses through levels, making pieces fall faster.
- **Soft drop** overrides the gravity timer and moves the piece down at an accelerated rate. Points are awarded per row of soft drop.
- **Hard drop** immediately places the piece at the lowest valid row directly below its current position. Points are awarded per row of hard drop (typically 2 points per row).

## Locking

- When a piece can no longer move downward (it rests on the floor or on top of other blocks), a **lock delay** timer begins.
- During the lock delay, the player may still move or rotate the piece. Each successful move or rotation resets the lock delay timer, up to a maximum number of resets.
- When the lock delay expires, the piece is **locked** into the grid and its cells become part of the board permanently.

## Line Clearing

- After a piece locks, the game checks every row for completeness.
- A row is **complete** when all 10 cells in that row are occupied.
- All complete rows are removed simultaneously, and all rows above them shift downward to fill the gaps.
- The number of lines cleared at once determines the score awarded:

| Lines Cleared | Name | Base Score |
|---------------|------|------------|
| 1 | Single | 100 x level |
| 2 | Double | 300 x level |
| 3 | Triple | 500 x level |
| 4 | Quad | 800 x level |

## Scoring

Points are accumulated from multiple sources:

- **Line clears**: As described above, multiplied by the current level.
- **Soft drop**: 1 point per row dropped.
- **Hard drop**: 2 points per row dropped.
- **T-Spin bonuses**: When the T-piece is locked after a rotation (not a simple move) and at least 3 of the 4 diagonal corners adjacent to the T-piece center are occupied, a T-Spin is recognized. T-Spin line clears receive elevated scores:

| T-Spin Type | Base Score |
|-------------|------------|
| T-Spin (no lines) | 400 x level |
| T-Spin Single | 800 x level |
| T-Spin Double | 1200 x level |
| T-Spin Triple | 1600 x level |

- **Back-to-Back bonus**: Consecutive "difficult" clears (Quads or any T-Spin line clear) receive a 1.5x score multiplier.
- **Combo bonus**: Consecutive piece placements that each clear at least one line build a combo counter. Each successive combo awards 50 x combo_count x level bonus points.

## Levels and Speed

- The game starts at **level 1** (or a player-selected starting level).
- The level increases by 1 for every **10 lines cleared**.
- Each level increase raises the gravity speed. Approximate fall speeds:

| Level | Fall Speed (seconds per row) |
|-------|------------------------------|
| 1 | 1.0 |
| 2 | 0.793 |
| 3 | 0.618 |
| 4 | 0.473 |
| 5 | 0.355 |
| 6 | 0.262 |
| 7 | 0.190 |
| 8 | 0.135 |
| 9 | 0.094 |
| 10 | 0.064 |
| 13 | 0.028 |
| 16 | 0.013 |
| 19 | 0.006 |
| 29+ | 0.001 |

## Hold Piece

- The player may press the hold action to **store** the current piece and retrieve the previously held piece (or the next piece from the queue if no piece is held).
- The hold action can only be used **once per piece drop**. After holding, the player cannot hold again until the next piece locks.
- The held piece is displayed in a dedicated **hold box** on the UI.

## Ghost Piece

- A translucent **ghost piece** is rendered at the position where the active piece would land if hard-dropped.
- This helps the player visualize where the piece will end up.

## Game Over

The game ends when any of the following occur:

- A newly spawned piece **overlaps** occupied cells on the board (block out).
- A piece **locks** entirely above the visible playing field (lock out).

## User Interface Layout

```
+----------+    +--------------------+    +----------+
|          |    |                    |    |          |
|   HOLD   |    |                    |    |   NEXT   |
|          |    |                    |    |          |
+----------+    |                    |    +----------+
                |                    |
  SCORE: 0      |     PLAY FIELD     |
  LEVEL: 1      |     (10 x 20)      |
  LINES: 0      |                    |
                |                    |
                |                    |
                |                    |
                +--------------------+
```

- **Hold box** (left): shows the currently held piece.
- **Play field** (center): the 10x20 game grid.
- **Next preview** (right): shows the next 1-5 upcoming pieces.
- **Score, Level, Lines** (left): current game statistics.

## Game States

1. **Menu**: Title screen with options to start a new game, adjust settings, or view high scores.
2. **Playing**: The active gameplay state.
3. **Paused**: Game is paused; the board is hidden or obscured to prevent abuse.
4. **Game Over**: Final score is displayed with an option to restart or return to the menu.

## Audio

- **Background music**: Looping music track that plays during gameplay, with tempo optionally increasing with level.
- **Sound effects**: Distinct sounds for piece movement, rotation, line clear, quad clear, T-Spin, level up, hard drop, lock, and game over.

## Technical Requirements

- **Frame rate**: Smooth rendering at 60 FPS.
- **Input handling**: Support keyboard input with configurable key bindings. Handle simultaneous key presses. Implement **DAS (Delayed Auto Shift)**: when a movement key is held, the piece moves once immediately, pauses briefly (DAS delay, ~170ms), then auto-repeats at a fast rate (ARR, ~50ms).
- **Rendering**: Draw the grid, active piece, ghost piece, locked blocks, UI panels, and text overlays.
- **State management**: Clean separation between game logic (board state, piece position, scoring) and rendering.
- **Timing**: Use a precise game clock for gravity, lock delay, DAS, and animation timing.
