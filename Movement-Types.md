# Movement Types Reference

> **Last updated:** issue #44, #48 — Jump movement (teleport to destination) · Multi-step movement sequences

## Overview

A piece's `MovementType` determines the **directions** it may move and whether it moves step-by-step or by teleporting. All movement types (except Jump) move one tile at a time from the current position; pieces collect coins at every tile they pass through (or land on). Jump pieces, by contrast, teleport directly to their destination and collect coins only at the destination.

For multi-step pieces (e.g., Cogsworth, Remy), each segment has its own movement type defined in a `MovementPattern`. See [Piece Movement Multi-Step](Piece-Movement-Multi-Step) for details.

This page is a quick reference for all movement types. For detailed rules about how movement works within the game engine, see [Game Rules](Game-Rules).

---

## Movement Types Table

| Type | Behavior | Segment Model | Distance Calculation | Coin Collection | Example Pieces |
|------|----------|---------------|----------------------|-----------------|-----------------|
| **Orthogonal** | Step up, down, left, or right (cardinal directions) | List of orthogonal steps | Number of steps ≤ MaxDistance | Every step | Mickey (3), Stitch (3), Ralph (3), Oswald (varies) |
| **Diagonal** | Step diagonally in 4 diagonal directions | List of diagonal steps | Number of steps ≤ MaxDistance | Every step | Minnie (3), Remy (2×2), Kristoff (1×3) |
| **AnyDirection** | Step in any of 8 directions | List of any-direction steps | Number of steps ≤ MaxDistance | Every step | Donald (3), Scrooge (2), Cogsworth (1, then Orth 2), Lumiere (1, then Diag 2), Olaf (1×2) |
| **Jump** | Teleport directly to destination in given direction | Single destination position | Chebyshev distance ≤ MaxDistance | Destination only | Goofy (Any 3), Nala (Diag 2×2), Simba (Orth 2×2), EVE (Any 8), Daisy (Any 3), Scar (Any 4), Rafiki (Any 4) |

---

## Detailed Reference

### Orthogonal

**Direction constraints:** Piece may only move horizontally (left/right) or vertically (up/down). Each step must be **adjacent** in one of the four cardinal directions.

**Distance calculation:** Number of steps in the segment. If `MaxDistance = 3`, the piece may move up to 3 orthogonal steps in one segment.

**Validation:** Each step must be:
- Orthogonally adjacent to the previous position (distance = 1)
- Passable (no obstacle blocking it; no piece occupying the destination)

**Coin collection:** Collected at every step along the path.

**Examples:**
- Mickey Mouse: Orthogonal, MaxDistance = 3, MovesPerTurn = 1
- Stitch: Orthogonal, MaxDistance = 3, MovesPerTurn = 1
- Ralph: Orthogonal, MaxDistance = 3, MovesPerTurn = 1
- Anna (Segment 1-3): Orthogonal, MaxDistance = 1, MovesPerTurn = 3

---

### Diagonal

**Direction constraints:** Piece may only move diagonally. Each step must be **adjacent** in one of the four diagonal directions (northwest, northeast, southwest, southeast).

**Distance calculation:** Number of steps in the segment. If `MaxDistance = 3`, the piece may move up to 3 diagonal steps in one segment.

**Validation:** Each step must be:
- Diagonally adjacent to the previous position (distance = 1)
- Passable (no obstacle blocking it; no piece occupying the destination)

**Coin collection:** Collected at every step along the path.

**Examples:**
- Minnie Mouse: Diagonal, MaxDistance = 3, MovesPerTurn = 1
- Remy (both segments): Diagonal, MaxDistance = 2, MovesPerTurn = 2 (two independent 2-step diagonal segments)
- Kristoff (all segments): Diagonal, MaxDistance = 1, MovesPerTurn = 3 (three independent 1-step diagonal moves)

---

### AnyDirection

**Direction constraints:** Piece may move in any of the 8 directions (orthogonal or diagonal). Each step must be **adjacent** in one of these directions.

**Distance calculation:** Number of steps in the segment. If `MaxDistance = 2`, the piece may move up to 2 steps in any direction in one segment.

**Validation:** Each step must be:
- Adjacent to the previous position in any of 8 directions (distance = 1)
- Passable (no obstacle blocking it; no piece occupying the destination)

**Coin collection:** Collected at every step along the path.

**Examples:**
- Donald Duck: AnyDirection, MaxDistance = 3, MovesPerTurn = 1
- Scrooge McDuck: AnyDirection, MaxDistance = 2, MovesPerTurn = 1
- Cogsworth (Segment 1): AnyDirection, MaxDistance = 1, MovesPerTurn = 2
- Lumiere (Segment 1): AnyDirection, MaxDistance = 1, MovesPerTurn = 2
- Olaf (both segments): AnyDirection, MaxDistance = 1, MovesPerTurn = 2 (two independent single-step moves)

---

### Jump

**Direction constraints:** Jump respects the base movement direction. If the piece has `MovementType.Jump + Orthogonal`, it may only jump horizontally or vertically. If `AnyDirection + Jump`, it may jump in any direction.

**Segment model:** Each segment contains **exactly one position** — the destination. The piece teleports from its current position directly to that destination.

**Distance calculation:** **Chebyshev distance** (max of |Δrow|, |Δcol|) — the number of tiles to reach the destination. This is how a king moves in chess.

Examples:
- (0,0) to (3,0): distance = max(3, 0) = **3** tiles
- (0,0) to (2,2): distance = max(2, 2) = **2** tiles  
- (0,0) to (1,3): distance = max(1, 3) = **3** tiles

**Validation:** The destination tile must:
1. Be within Chebyshev distance ≤ MaxDistance
2. Respect direction constraints (Orthogonal, Diagonal, or AnyDirection)
3. Not be occupied by a piece
4. Not be covered by an obstacle

**Path validation:** The **path between current and destination is NOT checked**. Obstacles and pieces along the way do not block the jump; they are ignored.

**Coin collection:** Only coins at the **destination tile** are collected. Intermediate coins are not collected.

**Multi-move Jump pieces:** When `MovesPerTurn > 1` (e.g., Nala with 2 diagonal jumps, Simba with 2 orthogonal jumps), each jump is independent:
1. First segment: jump from starting position to destination 1
2. Second segment: jump from destination 1 (now the current position) to destination 2
3. And so on...

Each jump must satisfy all validation rules independently.

**Examples:**
- **Goofy:** AnyDirection + Jump, MaxDistance = 3, MovesPerTurn = 1
  - Can teleport to any tile up to 3 tiles away (Chebyshev) in any direction
- **Nala:** Diagonal + Jump, MaxDistance = 2, MovesPerTurn = 2
  - Can make 2 independent diagonal jumps, up to 2 tiles each (max 2 Chebyshev distance)
  - Second jump starts from destination of first jump
- **Simba:** Orthogonal + Jump, MaxDistance = 2, MovesPerTurn = 2
  - Can make 2 independent orthogonal jumps, up to 2 tiles each
  - Second jump starts from destination of first jump
- **EVE:** AnyDirection + Jump, MaxDistance = 8, MovesPerTurn = 1
  - Can teleport to any tile up to 8 tiles away in any direction
- **Scar:** AnyDirection + Jump, MaxDistance = 4, MovesPerTurn = 1
  - Can teleport to any tile up to 4 tiles away (plus special on-stop ability to remove opponent pieces)
- **Rafiki:** AnyDirection + Jump, MaxDistance = 4, MovesPerTurn = 1
  - Can teleport to any tile up to 4 tiles away (plus special on-stop ability to push adjacent pieces)

---

## Multi-Step Segments & Movement Types

Multi-step pieces use one movement type per segment, allowing complex movement sequences:

### Example: Cogsworth

```
Cogsworth has 2 segments:
Segment 1: AnyDirection, max 1 tile
Segment 2: Orthogonal, max 2 tiles

Move sequence:
Starting at (3, 3)
→ Segment 1: Move any direction 1 tile → (4, 4) [AnyDirection]
→ Segment 2: Move orthogonal up to 2 tiles → (6, 4) [Orthogonal]
Final position: (6, 4)
```

### Example: Remy

```
Remy has 2 segments:
Segment 1: Diagonal, max 2 tiles
Segment 2: Diagonal, max 2 tiles

Move sequence:
Starting at (0, 0)
→ Segment 1: Move diagonal up to 2 tiles → (2, 2) [Diagonal]
→ Segment 2: Move diagonal up to 2 tiles (any diagonal direction) → (4, 0) [Diagonal]
Final position: (4, 0)

Note: Each segment is independent; the second segment can move in a different
diagonal direction than the first.
```

See [Piece Movement Multi-Step](Piece-Movement-Multi-Step) for complete documentation of all 6 multi-step pieces.

---

## Comparing Movement Types

### Step-by-step vs. Jump

| Aspect | Step-by-step (Orthogonal, Diagonal, AnyDirection) | Jump |
|--------|---------------------------------------------------|------|
| **Movement** | Move 1 tile at a time; player chooses how many (≤ MaxDistance) | Teleport directly to destination in single move |
| **Distance** | Manhattan or king-move distance per step | Chebyshev distance to destination |
| **Path checking** | Every tile along path must be passable | Path is ignored; only destination is checked |
| **Coin collection** | At every step | At destination only |
| **Blocking** | Obstacles and pieces block movement | Obstacles and pieces do not block; path is ignored |
| **Segment model** | List of steps | Single destination |

### Example: Compare Movement Types

**Board state:**
```
  0 1 2 3 4 5 6 7
0 S . * . . . . .
1 . . . . . . . .
2 . . O . . . . .     S = Starting position (piece)
3 . . . C . . . .     * = Intermediate coin (position 0,2)
4 . . . . . . . .     O = Obstacle at (2,2)
5 . . . . . . . .     C = Coin at (3,3) — destination
6 . . . . . . . .
7 . . . . . . . .
```

**Scenario:** Move from S(0,0) to C(3,3)

| Movement Type | MaxDistance | Result |
|---------------|-------------|--------|
| **Orthogonal** | 6 | Cannot reach (3,3) diagonally; must move right 3, then down 3 separately |
| **Diagonal** | 3 | Can move: (0,0) → (1,1) → (2,2) **BLOCKED by obstacle** ✗ |
| **AnyDirection** | 3 | Can move: (0,0) → (1,1) → (2,2) **BLOCKED by obstacle** ✗ |
| **AnyDirection + Jump** | 3 | Jump directly (0,0) → (3,3); obstacle at (2,2) is ignored; collect coin at (3,3) ✓ |

---

## Related Pages

- [Pieces](Pieces) — Piece entity, MovementPatterns, EntryPointType, Lineup
- [Piece Movement Multi-Step](Piece-Movement-Multi-Step) — Multi-step movement sequences with examples
- [Game Rules](Game-Rules) — Detailed movement validation, coin collection, segments
- [Board and Tiles](Board-and-Tiles) — Obstacle types, passability rules
