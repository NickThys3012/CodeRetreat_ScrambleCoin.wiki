# Ethereal Movement Ability

> **Last updated:** issue #46 — Ethereal movement (pass through obstacles/pieces, end on free tile)

## Overview

**Ethereal** is a movement ability that allows a piece to pass through obstacles and other pieces as if they don't exist. However, the piece must **end on a completely free tile** (no piece occupant). Ethereal pieces collect coins at **every tile they pass through**, including intermediate tiles and the destination.

This movement mode represents magical ability—the piece can phase through physical barriers but cannot share a final resting place with another piece.

**Affected pieces:** Fairy Godmother, Ursula, Merlin (all have Any 2 Ethereal + special passive abilities)

---

## Game Rules

### Core Mechanic: Pass Through, End Free

1. **Passability during movement:** During an Ethereal move, intermediate tiles do **not** need to be free of obstacles or pieces. The piece glides through them.
2. **End tile validation:** The **final destination tile must be free**:
   - No piece occupant (another piece cannot be there)
   - Coins are fine—they are collected automatically
   - Obstacles (Rock, Lake) are fine—Ethereal can end on an obstacle-covered tile (this is the special power)
3. **Attempting to end on occupied tile:** Throws `DomainException` (piece cannot share a tile)

### Direction Constraints

Ethereal movement respects direction constraints based on the movement pattern:
- **Any direction:** Can move orthogonally or diagonally
- **Cannot move:** Diagonally or orthogonally to other directions if restricted

### Coin Collection

Coins are collected at **every tile traversed**, including:
- The first tile (if it has a coin)
- Every intermediate tile (if it has a coin)
- The final destination tile (if it has a coin)

Coin values:
- **Silver coin:** 1 point
- **Gold coin:** 3 points

### Fence Blocking

Despite being ethereal, pieces **cannot pass through fences**. Fences are **edge-based obstacles** that block movement across that edge, and they apply equally to Ethereal pieces.

- If a fence blocks the edge from tile A to tile B, Ethereal movement from A to B is blocked
- For diagonal moves with corner fences: the same L-shape rule applies

### Movement Distance

Ethereal movement respects `MaxDistance` — the maximum number of tiles the piece can move in a single move action.

---

## Pieces with Ethereal

| Piece | Entry | Movement | MaxDistance | Moves/Turn | Special Ability |
|-------|-------|----------|-------------|-----------|-----------------|
| **Fairy Godmother** | Anywhere | Any 2 (Ethereal) | 2 | 1 | +1 move to adjacent ally pieces (Passive, Issue #50) |
| **Ursula** | Anywhere | Any 2 (Ethereal) | 2 | 1 | −1 move to adjacent opponent pieces (Passive, Issue #50) |
| **Merlin** | Anywhere | Any 2 (Ethereal) | 2 | 1 | Converts 1 nearby silver coin to gold at turn start (Passive, Issue #50) |

---

## Movement Pattern

- **Direction:** Any direction (orthogonal or diagonal)
- **Distance:** Up to 2 tiles
- **Segments:** Exactly 1 segment with 1+ positions (the path to the destination)
- **Intermediate blocking:** Obstacles and pieces **do NOT block** the path
- **End-tile blocking:** Destination must be free (no piece occupant)
- **Fence blocking:** Fences still block edge transitions
- **Coin collection:** Every tile along the path and at destination

### Example Movement Sequence

**Board state** (piece at row 2, col 1):
```
  0 1 2 3 4 5 6 7
0 . . . . . . . .
1 . . . . . . . .
2 . E R 🪙 P . . .    E = Ethereal piece (at 2,1)
3 . . . . . . . .    R = Rock (at 2,2)
4 . . . . . . . .    🪙 = Coin (at 2,3)
5 . . . . . . . .    P = Opponent piece (at 2,4)
6 . . . . . . . .
7 . . . . . . . .
```

**Move:** Ethereal piece attempts to move right 3 tiles to (2,4)

**Validation:**
1. Check path: (2,1) → (2,2) [has Rock] → (2,3) [has Coin] → (2,4) [has Piece]
2. Intermediate tiles: Rock and Coin don't block ✓
3. End-tile check: Piece at (2,4) means destination is occupied ✗
4. **Result:** `DomainException` — "tile (2,4) is already occupied by a piece"

**Corrected move:** Move right 2 tiles to (2,3)

**Validation:**
1. Check path: (2,1) → (2,2) [has Rock] → (2,3) [has Coin]
2. Intermediate tiles: Rock doesn't block ✓
3. End-tile check: (2,3) is free (coin is collected, not a piece) ✓
4. **Result:** ✓ Piece moves to (2,3), collects coin, score +1

---

## Validation & Error Handling

### Errors (throw `DomainException`)

| Condition | Message |
|-----------|---------|
| End tile occupied by piece | `"Piece {pieceId}: tile {destination} is already occupied by a piece."` |
| Fence blocks edge | `"Piece {pieceId}: step from {from} to {to} is blocked (fence)."` |
| Not adjacent | `"Piece {pieceId}: step from {from} to {to} is not adjacent."` |
| Direction mismatch (if constrained) | `"Piece {pieceId}: step from {from} to {to} is not [direction type]."` |

### Valid Scenarios

- ✓ Move through Rock to free tile
- ✓ Move through Lake to free tile
- ✓ Move through opponent piece to free tile beyond it
- ✓ Collect coin during intermediate passage
- ✓ Collect coin at final destination
- ✓ Stay in place if end position is the current position
- ✗ End on opponent piece
- ✗ End on own piece
- ✗ Cross fence edge (even with Ethereal)

---

## Code Location

**Implementation:** `/src/ScrambleCoin.Domain/Entities/Game.cs` (`MovePiece` method)

**Board passability refactor:** `/src/ScrambleCoin.Domain/Entities/Board.cs`
- `IsPassable(from, to)` — Checks fences and obstacles
- Ethereal movement skips occupant checks but **not** fence checks

**Pieces:** `/src/ScrambleCoin.Domain/Factories/PieceFactory.cs`
- `["Fairy Godmother"]` → `MovementType.AnyDirection, MaxDistance: 2`
- `["Ursula"]` → `MovementType.AnyDirection, MaxDistance: 2`
- `["Merlin"]` → `MovementType.AnyDirection, MaxDistance: 2`

**MovementType enum:** `/src/ScrambleCoin.Domain/Enums/MovementType.cs`
- Note: Ethereal is **not** a separate enum value; it's encoded in the piece's `MovementType` with special handling in `Game.MovePiece`

---

## API Reference (Bot Integration)

When submitting a move for an Ethereal piece, the bot sends:

```json
{
  "pieceId": "<guid>",
  "segments": [
    [
      { "row": 2, "col": 2 },
      { "row": 2, "col": 3 }
    ]
  ]
}
```

**Validation:**
1. Each step is adjacent (orthogonally or diagonally, depending on direction)
2. Fences block edges (even for Ethereal)
3. Final destination is not occupied by a piece
4. Path length ≤ MaxDistance
5. Coins are collected at every step, including destination

---

## Scoring Example

**Board state** (Fairy Godmother at 1,1):
```
  0 1 2 3 4 5 6 7
0 . . . . . . . .
1 . F 🪙 R . . . .    F = Fairy Godmother (at 1,1)
2 . . 🪙 . 💰 . . .   🪙 = Silver coin (1 pt)
3 . . . . . . . .    R = Rock (at 1,3)
4 . . . . . . . .    💰 = Gold coin (3 pts)
5 . . . . . . . .
6 . . . . . . . .
7 . . . . . . . .
```

**Move 1:** Fairy Godmother moves right 2 tiles, phasing through Rock to (1,3)

**Validation:**
- Path: (1,1) → (1,2) [Silver coin] → (1,3) [Rock]
- Intermediate: Silver coin collected; Rock doesn't block ✓
- End-tile: (1,3) has Rock but no piece ✓
- **Result:** Piece moves to (1,3), collects silver coin at (1,2)
- **Score:** +1 point (silver coin only; Rock has no coin)

**Move 2:** Fairy Godmother moves diagonally to (2,4), collecting the gold coin

**Path:** (1,3) → (2,4) [Gold coin]
- **Result:** Piece moves to (2,4), collects gold coin
- **Score:** +3 points (gold coin)
- **Total score for both moves:** 4 points

---

## Interaction with Other Features

### Ice Patches (Elsa) — Issue #47

When an Ethereal piece crosses an ice patch during movement:
- The piece **continues** through the ice patch (Ethereal ignores obstacles)
- On-stop logic determines if the piece slides to the next non-ice tile
- Ice patches **do not interrupt** Ethereal movement path traversal

### Passive Abilities — Issue #50

- **Fairy Godmother:** Grants +1 move to adjacent ally pieces at the start of their turn
- **Ursula:** Grants −1 move to adjacent opponent pieces at the start of their turn
- **Merlin:** Converts 1 nearby silver coin to gold at the start of his turn

These passive abilities are applied **separately** from Ethereal movement.

### On-Stop Abilities — Issue #49

Ethereal pieces do not have custom on-stop abilities, but future pieces might. On-stop logic applies **after** the Ethereal move completes and coin collection is finalized.

---

## Validation & Error Handling Examples

### Example 1: Cannot End on Piece

```csharp
// Fairy Godmother at (1,1), opponent Minnie at (1,3)
var fairy = PieceFactory.Create("Fairy Godmother", p1);
fairy.PlaceAt(new Position(1, 1));

var minnie = PieceFactory.Create("Minnie", p2);
minnie.PlaceAt(new Position(1, 3));

// Attempt: move Fairy to (1,3) — Minnie is there
var segments = new List<IReadOnlyList<Position>>
{
    new List<Position> { new Position(1, 2), new Position(1, 3) }.AsReadOnly()
}.AsReadOnly();

// Throws DomainException: "Piece ... tile (1,3) is already occupied by a piece."
game.MovePiece(p1, fairy.Id, segments);
```

### Example 2: Can Pass Through Rock

```csharp
// Fairy Godmother at (1,1), Rock at (1,2), free tile at (1,3)
var fairy = PieceFactory.Create("Fairy Godmother", p1);
fairy.PlaceAt(new Position(1, 1));

board.AddRock(new Rock(new Position(1, 2)));

// Attempt: move Fairy through Rock to (1,3)
var segments = new List<IReadOnlyList<Position>>
{
    new List<Position> { new Position(1, 2), new Position(1, 3) }.AsReadOnly()
}.AsReadOnly();

// Succeeds ✓ (Rock is passed through, (1,3) is free)
game.MovePiece(p1, fairy.Id, segments);

// Fairy is now at (1,3)
Assert.Equal(new Position(1, 3), fairy.Position);
```

### Example 3: Cannot Cross Fence

```csharp
// Fairy Godmother at (2,2), fence between (2,2) and (2,3)
var fence = new Fence(from: new Position(2, 2), to: new Position(2, 3));
board.AddFence(fence);

// Attempt: move Fairy right to (2,3)
var segments = new List<IReadOnlyList<Position>>
{
    new List<Position> { new Position(2, 3) }.AsReadOnly()
}.AsReadOnly();

// Throws DomainException: "Piece ... step from (2,2) to (2,3) is blocked (obstacle or fence)."
game.MovePiece(p1, fairy.Id, segments);
```

---

## Manual Test Plan

### Test 1: Pass Through Rock and Collect Coin

**Setup:**
- Fairy Godmother at (0, 0)
- Rock at (0, 1)
- Silver coin at (0, 2)
- No obstacles beyond

**Action:** Move Fairy right 2 tiles: `(0,1) → (0,2)`

**Expected:**
- Fairy ends at (0, 2)
- Rock is passed through (not an obstacle for Ethereal)
- Coin at (0, 2) is collected
- Score increases by 1
- `CoinCollected` event raised for the coin

---

### Test 2: Pass Through Opponent Piece

**Setup:**
- Fairy Godmother at (2, 0)
- Opponent Minnie at (2, 1)
- Free tile at (2, 2)

**Action:** Move Fairy right 2 tiles to (2,2): `(2,1) → (2,2)`

**Expected:**
- Fairy ends at (2, 2)
- Minnie is passed through (not an obstacle for Ethereal)
- Minnie remains on the board at (2,1)
- `PieceMoved` event with full path: `[(2,1), (2,2)]`

---

### Test 3: End on Coin Tile (Collects Coin)

**Setup:**
- Fairy Godmother at (3, 0)
- Gold coin at (3, 2)

**Action:** Move Fairy right 2 tiles to (3,2): `(3,1) → (3,2)`

**Expected:**
- Fairy ends at (3, 2)
- Gold coin is collected at destination
- Score increases by 3
- `CoinCollected` event raised

---

### Test 4: Cannot End on Occupied Tile

**Setup:**
- Fairy Godmother at (1, 0)
- Opponent Donald at (1, 2)

**Action:** Move Fairy right 2 tiles to (1,2): `(1,1) → (1,2)`

**Expected:**
- `DomainException` thrown
- Error message: "Piece {id}: tile (1,2) is already occupied by a piece."
- Fairy does not move
- Donald remains at (1, 2)

---

### Test 5: Fence Still Blocks Ethereal

**Setup:**
- Fairy Godmother at (4, 3)
- Fence on edge between (4,3) and (4,4)
- Free tile at (4, 4)

**Action:** Move Fairy right 1 tile to (4,4): `(4,4)`

**Expected:**
- `DomainException` thrown
- Error message: "Piece {id}: step from (4,3) to (4,4) is blocked (obstacle or fence)."
- Fairy does not move

---

### Test 6: Multiple Coins Along Path

**Setup:**
- Ursula at (2, 0)
- Silver coin at (2, 1)
- Rock at (2, 2)
- Silver coin at (2, 3)

**Action:** Move Ursula right 3 tiles through Rock: `(2,1) → (2,2) → (2,3)`

**Expected:**
- Ursula ends at (2, 3)
- Coins at (2,1) and (2,3) collected (but not from Rock)
- Score increases by 2
- Two `CoinCollected` events (one for each coin)
- `PieceMoved` event with full path: `[(2,1), (2,2), (2,3)]`

---

### Test 7: Diagonal Ethereal Movement

**Setup:**
- Merlin at (1, 1)
- Rock at (2, 2)
- Free tile at (3, 3)

**Action:** Move Merlin diagonally 2 tiles to (3,3): `(2,2) → (3,3)`

**Expected:**
- Merlin ends at (3, 3)
- Rock at (2, 2) is passed through
- `PieceMoved` event with full path: `[(2,2), (3,3)]`

---

## Related Pages

- [Movement Types](Movement-Types) — Comparison of all movement types
- [Pieces](Pieces) — Piece structure and Ethereal piece definitions
- [Game Rules](Game-Rules) — Movement validation and segment handling
- [Board and Tiles](Board-and-Tiles) — Obstacle and fence mechanics
- Issue #45: [Charge Movement](Charge-Movement)
- Issue #47: [Ice Patches](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/issues/47)
- Issue #49: [On-Stop Abilities](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/issues/49)
- Issue #50: [Passive Abilities](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/issues/50)
