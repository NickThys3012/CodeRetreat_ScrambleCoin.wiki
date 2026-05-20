# On-Stop Ability — Push Pieces (WALL•E, Sulley, Rafiki)

> **Last updated:** issue #49 — Piece ability: On-stop abilities

## Overview

Three pieces have on-stop abilities that **push adjacent pieces** away from their final position:
- **WALL•E** — Pushes each adjacent piece 1 tile away (all 8 directions)
- **Sulley** — Pushes only opponent pieces 2 tiles away (orthogonal only)
- **Rafiki** — Pushes all adjacent pieces 1 tile away (all 8 directions, including allies)

Each pusher has distinct characteristics and strategic implications.

---

## WALL•E: Universal 1-Tile Pusher

### Piece Identity

- **Name:** WALL•E
- **Character:** Disney/Pixar's WALL•E (from *WALL-E*)
- **Movement Type:** Charge (slides until blocked)
- **Max Distance:** 8 tiles
- **Entry Point:** Borders (outer edge tiles)
- **Moves Per Turn:** 1 (single move)
- **Unlock Rank:** 147

### On-Stop Ability: Push All Adjacent Pieces

**What it does:** When WALL•E stops moving, he pushes each adjacent piece **1 tile away** from WALL•E in the direction directly away from him (all 8 directions). If a push is blocked or there's no space, the target piece stays in place.

**When it triggers:** After WALL•E completes his Charge movement.

**Range:** All 8 adjacent tiles (orthogonal + diagonal).

**Push logic:**
```
        Up
        ↑
    Left ← WALL•E → Right
        ↓
       Down

Adjacent piece at (R,C) is pushed away from WALL•E:
  - Piece moves in the opposite direction from WALL•E's center
  - Direction is preserved: if piece is directly above, it moves up; diagonal pieces move diagonally
  - Distance: 1 tile
  - If target space is blocked or off-board, piece stays in place
```

### Mechanics: Push Validation

For each adjacent piece:
1. **Determine push direction** — away from WALL•E
2. **Calculate target position** — 1 tile in that direction
3. **Validate target:**
   - Is it in bounds? (not off the board edge)
   - Is it free? (no obstacle, no other piece)
4. **If valid:** Move piece to target, raise `PieceMoved` event
5. **If blocked:** Piece stays in place (no event)

### Examples: WALL•E Pushes

```
WALL•E at (2,2) surrounded by pieces:

Before:
  . . . . .
  . P P P .   (P = adjacent pieces)
  . P W P .   (W = WALL•E)
  . P P P .
  . . . . .

After WALL•E stops:
All 8 pieces are pushed away from WALL•E:
  - (1,1) pushed up-left → (0,0)
  - (1,2) pushed up → (0,2)
  - (1,3) pushed up-right → (0,4)
  - (2,1) pushed left → (2,0) blocked by edge, stays at (2,1)
  - (2,3) pushed right → (2,4)
  - (3,1) pushed down-left → (4,0)
  - (3,2) pushed down → (4,2)
  - (3,3) pushed down-right → (4,4)

After:
  P P P . .
  . . W . P   (pieces at edge cannot be pushed further)
  . . . . .
  . . . . .
  P . P . P

Domain events: PieceMoved × 7 (one piece couldn't be pushed)
```

---

## Sulley: Opponent 2-Tile Pusher

### Piece Identity

- **Name:** Sulley
- **Character:** Disney/Pixar's Sulley (from *Monsters, Inc.*)
- **Movement Type:** Any Direction (any of 8 directions)
- **Max Distance:** 2 tiles
- **Entry Point:** Borders (outer edge tiles)
- **Moves Per Turn:** 1 (single move)
- **Unlock Rank:** 237

### On-Stop Ability: Push Opponent Pieces 2 Tiles Away

**What it does:** When Sulley stops moving, he pushes each **adjacent opponent piece** 2 tiles away from Sulley in the orthogonal direction directly away from him. **Ally pieces are NOT affected.** If a push is blocked, the piece stops at the first free tile or stays in place.

**When it triggers:** After Sulley completes his Any Direction movement.

**Range:** 4 orthogonal neighbors only (not diagonal).

**Key difference:** 
- **2-tile push distance** (not 1 tile like WALL•E or Rafiki)
- **Opponents only** (not allies)
- **Orthogonal only** (not diagonal)
- **Multi-tile logic:** If 1st tile blocked, push fails; if 1st free but 2nd blocked, piece moves 1 tile

### Mechanics: 2-Tile Push with Blockage Handling

For each orthogonally adjacent opponent piece:
1. **Skip if ally** — Sulley does not push ally pieces
2. **Determine push direction** — orthogonal direction away from Sulley
3. **Check 1st tile:**
   - If blocked (obstacle, other piece, off-board): **Push fails entirely** (piece stays in place)
   - If free: **Continue to 2nd tile check**
4. **Check 2nd tile:**
   - If blocked (obstacle, other piece): **Move piece to 1st tile only**
   - If free: **Move piece to 2nd tile**
5. **Raise `PieceMoved` event** with actual distance moved

### Examples: Sulley Pushes

```
Sulley at (2,2) with adjacent opponent pieces:

Before:
  . . . . .
  . . O . .   (O = opponent piece at (1,2), directly above)
  . . S . .   (S = Sulley, A = ally piece)
  . . . . .
  . . . . .

Sulley stops at (2,2). Adjacent opponent at (1,2):
- Opponent is orthogonally above Sulley
- Push direction: UP (away from Sulley)
- Check 1st tile (0,2): Empty ✓
- Check 2nd tile (-1,2): Off board ✗
- Result: Opponent moves to (0,2) [1-tile push]

After:
  . . O . .   (opponent pushed 1 tile)
  . . . . .
  . . S . .
  . . . . .

Events: PieceMoved (opponent from (1,2) to (0,2))
```

```
Sulley at (2,2) with blocking obstacles:

Before:
  . . R . .   (R = rock at (0,2), blocks 2nd tile)
  . . O . .   (O = opponent at (1,2))
  . . S . .   (S = Sulley)
  . . . . .

Sulley stops. Opponent at (1,2) to be pushed up:
- Check 1st tile (0,2): Rock present → BLOCKED
- Result: Opponent stays at (1,2), NO push

After: (unchanged)

Events: None (push blocked)
```

```
Sulley with ally piece (NOT pushed):

Before:
  . . A . .   (A = ally piece at (1,2))
  . . . . .
  . . S . .   (S = Sulley)
  . . . . .

Sulley stops. Ally at (1,2):
- Skip: Piece is ally, Sulley only pushes opponents

After: (unchanged)

Events: None (ally not pushed)
```

---

## Rafiki: Universal 1-Tile Pusher (Allies + Opponents)

### Piece Identity

- **Name:** Rafiki
- **Character:** Disney's Rafiki (from *The Lion King*)
- **Movement Type:** Jump (teleport to destination)
- **Max Distance:** 4 tiles (Chebyshev distance)
- **Entry Point:** Corners (corner tiles only)
- **Moves Per Turn:** 1 (single move)
- **Unlock Rank:** Timebending Level 1

### On-Stop Ability: Push All Adjacent Pieces 1 Tile Away

**What it does:** When Rafiki stops moving, he pushes **all adjacent pieces** — both allies and opponents — 1 tile away from Rafiki in the direction directly away from him (all 8 directions). If a push is blocked, the target piece stays in place.

**When it triggers:** After Rafiki completes his Jump movement.

**Range:** All 8 adjacent tiles (orthogonal + diagonal).

**Key difference:**
- Pushes **BOTH allies and opponents** (unlike Sulley who only pushes opponents)
- **1-tile distance** (same as WALL•E)
- **All 8 directions** (same as WALL•E)
- **Strategic**: Can cluster ally pieces for advantage or disrupt both teams

### Mechanics: Universal Push

For each adjacent piece (ally or opponent):
1. **Determine push direction** — away from Rafiki (preserves direction of piece relative to Rafiki)
2. **Calculate target position** — 1 tile in that direction
3. **Validate target:**
   - Is it in bounds? (not off the board edge)
   - Is it free? (no obstacle, no other piece)
4. **If valid:** Move piece, raise `PieceMoved` event
5. **If blocked:** Piece stays in place

### Examples: Rafiki Pushes

```
Rafiki at (2,2) with mixed pieces:

Before:
  . . . . .
  . A O A .   (A = ally, O = opponent)
  . O R O .   (R = Rafiki)
  . A O A .
  . . . . .

Rafiki stops at (2,2). All adjacent pieces pushed away:

After:
  A . O . A   (allies and opponents both pushed)
  . . R . .
  A . O . A
  . . . . .

Note: All 8 pieces pushed, regardless of team ownership!

Events: PieceMoved × 8 (for each successfully pushed piece)
```

```
Rafiki with some blocked pushes:

Before:
  . . R . .   (R = rock at (0,2))
  . . P . .   (P = piece at (1,2), would be pushed up)
  . . R . .   (R = Rafiki at (2,2))
  . . . . .

After Rafiki stops:
- Piece at (1,2) attempts to push up to (0,2)
- Rock at (0,2) blocks → Piece stays at (1,2)
- No push occurs

Events: None for blocked piece
```

---

## Comparison Table: The Three Pushers

| Aspect | WALL•E | Sulley | Rafiki |
|--------|--------|--------|--------|
| **Movement Type** | Charge | Any Direction | Jump |
| **Entry Point** | Borders | Borders | Corners |
| **Max Distance** | 8 | 2 | 4 |
| **Adjacent Range** | All 8 | 4 orthogonal | All 8 |
| **Push Distance** | 1 tile | 2 tiles | 1 tile |
| **Pushes Allies?** | ✓ Yes | ✗ No (only opponents) | ✓ Yes |
| **Pushes Opponents?** | ✓ Yes | ✓ Yes | ✓ Yes |
| **Unlock Rank** | 147 | 237 | Timebending L1 |

---

## Push Mechanics (General Rules)

### Direction Preservation

When a piece is pushed, the direction is always **away from the pusher**:

```
If piece is at:        Direction away from pusher:
- Directly up          Push: UP
- Diagonally up-right  Push: UP-RIGHT
- Directly left        Push: LEFT
- etc.
```

### Blockage Handling

```
WALL•E & Rafiki (1-tile push):
  If target blocked or off-board → Piece stays in place (no event)

Sulley (2-tile push):
  If 1st tile blocked → Push fails, piece stays (no event)
  If 1st free, 2nd blocked → Move piece 1 tile only (1 event)
  If both free → Move piece 2 tiles (1 event)
```

### No Piece-to-Piece Collision

If a push would move piece A to a tile occupied by piece B, the push fails (piece A stays in place). Pushes do not create chain reactions.

### Board Limit Unaffected

The 3-piece board limit is **not enforced by push mechanics** — pieces can be pushed to create temporary board states. However, the game's piece placement validation prevents the limit from being permanently violated.

---

## Test Coverage

### Unit Tests (`OnStopAbilitiesTests.cs`)

Test cases for each pusher:

**WALL•E:**
1. Basic push — Adjacent pieces pushed 1 tile away
2. Blocked pushes — Edges and obstacles block pushes
3. All 8 directions — Pieces in all 8 adjacent tiles pushed correctly
4. Mixed blockage — Some pieces pushed, some blocked

**Sulley:**
1. Opponent push only — Opponent pieces pushed, allies untouched
2. 2-tile push — Pieces pushed 2 tiles when both tiles free
3. 1-tile push on blockage — 2nd tile blocked, piece moves 1 tile
4. Push fail on 1st blockage — 1st tile blocked, no push
5. Orthogonal only — Diagonal neighbors not pushed

**Rafiki:**
1. All adjacent pushed — All 8 neighbors pushed regardless of team
2. Blocked pushes — Edges and obstacles block individual pushes
3. Mixed ally/opponent — Both teams pushed uniformly

### Integration Tests (`OnStopAbilitiesIntegrationTests.cs`)

1. Full game flow with each pusher
2. Coin collection before push ability triggers
3. Multiple turns and repeated pushes
4. Score tracking unaffected by piece movements

---

## Domain Events

All three pushers raise `PieceMoved` events for successfully pushed pieces:

```csharp
public record PieceMoved(
    Guid GameId,
    int TurnNumber,
    Guid PlayerId,        // Moved piece's owner
    Guid PieceId,         // Moved piece's ID
    Position From,        // Starting position
    Position To,          // Ending position
    IReadOnlyList<Position> Path,  // Path taken
    DateTimeOffset Timestamp
);
```

---

## Invariants & Rules

**General to all pushers:**
- On-stop push abilities **always execute** when conditions are met
- Pushed pieces must have **valid destination tiles** (in bounds, no obstacles, no pieces)
- Blocked pushes leave pieces in place with **no event raised**
- Push events are raised **after** the push completes
- Pushed pieces are added to domain events **in order** (for reproducibility)

**WALL•E specifics:**
- Pushes all adjacent pieces (no team distinction)
- 1-tile push distance
- All 8 directions checked

**Sulley specifics:**
- Pushes **only opponent pieces** (ally pieces immune)
- 2-tile push distance with blockage handling
- Only 4 orthogonal directions checked

**Rafiki specifics:**
- Pushes all adjacent pieces (both allies and opponents)
- 1-tile push distance
- All 8 directions checked

---

## Strategic Implications

### WALL•E

- **Defensive**: Pushes away pieces threatening him
- **Offensive**: Creates space on the board
- **Ally interaction**: Indiscriminately pushes allies too (can disrupt own strategy)

### Sulley

- **Targeted**: Only affects opponents; leaves allies in place
- **Long-range effect**: 2-tile push distance
- **Limited scope**: Orthogonal only (no diagonal pushing)

### Rafiki

- **Equalizer**: Pushes both teams uniformly
- **Clustering**: Can cluster pieces near Rafiki
- **Full coverage**: All 8 directions (more pushes than Sulley)

---

## Related Pages

- [Piece Movement — On-Stop Abilities](Piece-Movement-On-Stop-Abilities) — Overview of all 8 on-stop ability pieces
- [On-Stop Ability — Ralph](On-Stop-Ability-Ralph) — Destroyer: rocks + fences
- [On-Stop Ability — Pumbaa](On-Stop-Ability-Pumbaa) — Destroyer: fences only
- [On-Stop Ability — Scar & Daisy](On-Stop-Ability-Scar-Daisy) — Thieves: removal and coin stealing
- [On-Stop Ability — Stitch](On-Stop-Ability-Stitch) — Path destroyer
- [Charge Movement](Charge-Movement) — WALL•E's movement type
- [Movement Types](Movement-Types) — Movement type reference
- [Game Rules](Game-Rules) — Movement validation and turn sequence
