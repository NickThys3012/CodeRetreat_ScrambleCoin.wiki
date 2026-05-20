# Charge Movement Ability

> **Last updated:** issue #45 — Charge movement (slide until blocked, player specifies direction only)

## Overview

**Charge** is a movement type where a piece moves in a single chosen direction (orthogonal only) and automatically slides until it hits an obstacle, another piece, a fence, or the board edge. Unlike normal step-by-step movement where the player chooses how far to go, with Charge the **player only specifies the direction** — the engine computes the full slide distance.

Charge pieces collect coins at **every position along the path**, just like normal movement.

**Affected pieces:** Pumbaa, WALL•E

---

## Game Rules

### Direction Input

When moving a Charge piece, the player submits **exactly one adjacent tile** (orthogonal or diagonal) representing the initial direction of the charge. The engine then resolves the full slide in that direction.

**Example directions from position (3, 3):**
- Up: `(2, 3)` — piece will slide north until blocked
- Down: `(4, 3)` — piece will slide south until blocked
- Left: `(3, 2)` — piece will slide west until blocked
- Right: `(3, 4)` — piece will slide east until blocked
- Up-left: `(2, 2)` — piece will slide northwest (diagonally) until blocked
- Up-right: `(2, 4)` — piece will slide northeast (diagonally) until blocked
- Down-left: `(4, 2)` — piece will slide southwest (diagonally) until blocked
- Down-right: `(4, 4)` — piece will slide southeast (diagonally) until blocked

Both orthogonal and diagonal directions are supported.

### Slide Mechanics

1. **Start sliding** from the first tile in the chosen direction
2. **Continue** moving in that direction (one tile per check)
3. **Stop when**:
   - The piece reaches the board edge
   - An obstacle (`Rock`, `Lake`) blocks the next tile
   - A fence blocks the edge between current and next tile
   - Another piece occupies the next tile
4. **Final position** — piece stops at the last passable tile before the blocking condition

### First Tile Blocked

If the very **first tile** in the chosen direction is blocked (obstacle, piece, or fence), the piece **stays in place** and does not move. This counts as a valid move action (move is consumed, path is empty).

### Coin Collection

The piece collects all coins along the entire slide path, including:
- The first tile (if it contains a coin)
- Every intermediate tile (if it contains a coin)
- The final resting position (if it contains a coin)

Coin values:
- **Silver coin:** 1 point
- **Gold coin:** 3 points

---

## Pieces with Charge

| Piece | Entry | Movement Type | Special |
|-------|-------|---|---------|
| **Pumbaa** | Borders | Charge | Orthogonal constraint (piece-level); Destroys surrounding fences on stop (Issue #49) |
| **WALL•E** | Borders | Charge | Orthogonal constraint (piece-level); Pushes adjacent pieces 1 tile away on stop (Issue #49) |

> **Note:** While the Charge movement type itself supports any direction (orthogonal or diagonal), specific pieces may be constrained to certain directions. Pumbaa and WALL•E are both configured to charge only in orthogonal directions (up, down, left, right). Other Charge pieces may support diagonal or any-direction charging depending on their piece configuration.

---

## Movement Pattern

- **Direction:** Orthogonal or diagonal (8 possible directions) — depends on piece configuration
- **Distance:** Up to 8 tiles (board width/height), automatically computed
- **Segments:** Exactly 1 segment with 1 position (the direction tile)
- **Blocking:** Stops before obstacles, fences, pieces, or board edge
- **Coin collection:** Every tile along the path

---

## Scoring

Charge pieces score coins along the entire slide path. A typical scoring scenario:

**Board state** (piece at row 2, col 0):
```
  0 1 2 3 4 5 6 7
0 . . . . . . . .
1 . . . . . . . .
2 P 🪙 🪙 . 🪙 . R .    P = Pumbaa (at 2,0)
3 . . . . . . . .        🪙 = Coin
4 . . . . . . . .        R = Rock (at 2,7)
5 . . . . . . . .
6 . . . . . . . .
7 . . . . . . . .
```

**Move:** Player submits direction `(2, 1)` (move right)  
**Result:**
- Pumbaa slides right: (2,0) → (2,1) → (2,2) → (2,3) → (2,4) → (2,5) → (2,6)
- Stops at (2,6) because rock at (2,7) blocks further movement
- Collects coins at (2,1), (2,2), (2,4)
- **Score: 3 points** (three silver coins)

---

## Interaction with Other Features

### Ice Patches (Elsa)

When a Charge piece encounters an ice patch during a slide, the behavior depends on implementation:
- Piece slides one extra tile past the ice patch, then stops
- Ice disrupts the normal slide stopping logic (Issue #47)

### On-Stop Abilities

Pumbaa and WALL•E have special on-stop effects that trigger when they come to rest:
- **Pumbaa:** Destroys surrounding fences (Issue #49)
- **WALL•E:** Pushes adjacent pieces 1 tile away (Issue #49)

These abilities are applied **after** the Charge movement completes.

### Board Limits

The board is 8×8 (rows 0–7, cols 0–7). A Charge piece cannot slide past the edge.

---

## Validation & Error Handling

### Errors (throw `DomainException`)

| Condition | Message |
|-----------|---------|
| Segment count ≠ 1 | `"Charge movement requires exactly 1 direction position, but X were provided."` |
| Direction not adjacent | `"Piece ...: first charge step from ... to ... is not adjacent."` |
| Direction blocked by piece-level constraints | May throw if the piece's configuration restricts to specific directions (e.g., Pumbaa requires orthogonal) |

### Valid Scenarios

- ✓ Slide in any direction (orthogonal or diagonal) — unless piece-level constraints apply
- ✓ Slide to board edge
- ✓ Stop before rock or lake
- ✓ Stop before fence
- ✓ Stop before another piece
- ✓ First tile blocked → piece stays in place
- ✓ Collect coins along path

---

## Code Location

**Implementation:** `/src/ScrambleCoin.Domain/Entities/Game.cs` lines 772–839 (`MovePiece` method)

**Test suite:** `/tests/ScrambleCoin.Domain.Tests/ChargeMovementTests.cs` (14 tests)

**MovementType enum:** `/src/ScrambleCoin.Domain/Enums/MovementType.cs`

---

## API Reference (Bot Integration)

When submitting a move for a Charge piece, the bot sends:

```json
{
  "pieceId": "<guid>",
  "segments": [
    [
      { "row": 2, "col": 1 }  // Direction tile (orthogonally adjacent)
    ]
  ]
}
```

The engine validates:
1. Exactly one segment with exactly one position
2. That position is orthogonally adjacent to the piece's current location
3. Computes the full slide and collects coins

---

## Manual Test Plan

### Test 1: Slide to Board Edge

**Setup:** Place Pumbaa at (0, 0); clear path to (0, 7)

**Action:** Move right (direction tile `(0, 1)`)

**Expected:** Pumbaa ends at (0, 7); collects all coins along (0,1)→(0,7)

---

### Test 2: Blocked by Obstacle

**Setup:** Place Pumbaa at (2, 0); rock at (2, 4)

**Action:** Move right (direction tile `(2, 1)`)

**Expected:** Pumbaa ends at (2, 3) (stops before rock)

---

### Test 3: Blocked by Piece

**Setup:** Place Pumbaa at (2, 0); place Minnie at (2, 5)

**Action:** Move right (direction tile `(2, 1)`)

**Expected:** Pumbaa ends at (2, 4) (stops before Minnie)

---

### Test 4: First Tile Blocked

**Setup:** Place Pumbaa at (0, 0); rock at (0, 1)

**Action:** Move right (direction tile `(0, 1)`)

**Expected:** Pumbaa stays at (0, 0); path is empty; event raised but piece does not move

---

### Test 5: Coin Collection

**Setup:** Place Pumbaa at (0, 0); place coins at (0,1), (0,3), (0,5)

**Action:** Move right (direction tile `(0, 1)`)

**Expected:** Pumbaa ends at (0, 7); score increases by 3; three `CoinCollected` events

---

### Test 6: Diagonal Charge (if supported by piece)

**Setup:** Place a Charge piece (with diagonal support) at (2, 2)

**Action:** Move diagonally (direction tile `(1, 1)`)

**Expected:** Piece slides diagonally until blocked; diagonal Charge is valid

**Note:** Pumbaa and WALL•E are orthogonal-only pieces, so they would reject diagonal charges. Other Charge pieces may support diagonal or any-direction charging based on their configuration.

---

## Examples

### Example 1: Basic Slide

```csharp
var playerId = Guid.NewGuid();
var pumbaa = PieceFactory.Create("Pumbaa", playerId);
// Pumbaa has MovementType.Charge

var game = new Game(playerId, opponentId, new Board());
game.PlacePiece(playerId, pumbaa.Id, new Position(0, 0));

// Submit move: charge to the right
var segments = new List<IReadOnlyList<Position>>
{
    new List<Position> { new Position(0, 1) }.AsReadOnly()
}.AsReadOnly();

game.MovePiece(playerId, pumbaa.Id, segments);

// Pumbaa is now at (0, 7) if no obstacles
Assert.Equal(new Position(0, 7), pumbaa.Position);
```

### Example 2: Charge with Coins

```csharp
// Setup: board with coins at (2,2), (2,4), (2,6)
var game = new Game(p1, p2, board);
game.PlacePiece(p1, pumbaa.Id, new Position(2, 0));
game.Board.GetTile(new Position(2, 2)).SetOccupant(new Coin(CoinType.Silver));
game.Board.GetTile(new Position(2, 4)).SetOccupant(new Coin(CoinType.Gold));
game.Board.GetTile(new Position(2, 6)).SetOccupant(new Coin(CoinType.Silver));

// Move right
var segments = new List<IReadOnlyList<Position>>
{
    new List<Position> { new Position(2, 1) }.AsReadOnly()
}.AsReadOnly();

game.MovePiece(p1, pumbaa.Id, segments);

// Collect coins: 1 + 3 + 1 = 5 points
Assert.Equal(5, game.Scores[p1]);
```

---

## Related Pages

- [Movement Types](Movement-Types) — Comparison of all movement types
- [Pieces](Pieces) — Piece structure and Pumbaa/WALL•E definitions
- [Game Rules](Game-Rules) — Movement validation and `MoveAllPieces` command
- [Board and Tiles](Board-and-Tiles) — Obstacle and fence mechanics
- Issue #44: [Jump Movement](Movement-Types#jump)
- Issue #46: [Ethereal Movement](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/issues/46)
- Issue #47: [Ice Patches](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/issues/47)
- Issue #49: [On-Stop Abilities](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/issues/49)

