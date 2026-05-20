# Piece Movement — On-Stop Abilities

> **Last updated:** issue #49 — Piece ability: On-stop abilities (Ralph, Pumbaa, WALL•E, Sulley, Rafiki, Scar, Daisy, Stitch)

## Overview

**On-stop abilities** are special effects triggered when a piece **stops moving** (completes all its movement for the turn). Unlike passive per-turn abilities or movement modifiers, on-stop abilities allow a piece to **modify the board state** — removing obstacles, pushing other pieces, or stealing resources.

This page provides a high-level overview of all 8 on-stop ability pieces. For detailed mechanics of each piece, see the dedicated ability pages linked in the [Related Pages](#related-pages) section.

---

## Quick Reference Table

| Piece | Movement Type | Entry | On-Stop Ability | Trigger Timing | Range |
|-------|---------------|-------|-----------------|----------------|-------|
| **Ralph** | Orthogonal (3) | Borders | Destroys adjacent rocks AND fences | Post-move | 1 tile in 4 cardinal directions |
| **Pumbaa** | Charge (8) | Borders | Destroys adjacent fences only | Post-move | All 8 adjacent directions |
| **WALL•E** | Charge (8) | Borders | Pushes adjacent pieces 1 tile away | Post-move | All 8 adjacent directions |
| **Sulley** | Any Direction (2) | Borders | Pushes opponent pieces 2 tiles away | Post-move | 4 cardinal directions only |
| **Rafiki** | Jump (4) | Corners | Pushes ALL adjacent pieces 1 tile away | Post-move | All 8 adjacent directions |
| **Scar** | Jump (4) | Corners | Removes opponent piece (if landed on) | During-Jump | Landing destination only |
| **Daisy** | Jump (3) | Anywhere | Swaps positions with piece + steals 1 coin (if opponent) | During-Jump | Landing destination only |
| **Stitch** | Orthogonal (3) | Borders | Destroys fences along movement path | Step-by-step | Every fence blocking orthogonal movement |

---

## Ability Categories

### Destroyers (Removal)

**Ralph** and **Pumbaa** destroy obstacles adjacent to their final position:
- **Ralph**: All adjacent fences AND rocks (orthogonal positions)
- **Pumbaa**: All adjacent fences ONLY (all 8 positions)

This allows players to clear board blockages strategically.

### Pushers (Board Reposition)

**WALL•E**, **Sulley**, and **Rafiki** push pieces away from themselves:
- **WALL•E**: Pushes each adjacent piece 1 tile away (all directions)
- **Sulley**: Pushes only **opponent** pieces 2 tiles away (orthogonal only)
- **Rafiki**: Pushes **all** adjacent pieces 1 tile away (all directions, including allies)

When a push is blocked (obstacle, board edge, or no space available), the target piece stays in place.

### Thieves (Interaction on Landing)

**Scar** and **Daisy** have abilities that trigger **during their Jump movement**, not after it completes:
- **Scar**: Landing on an opponent piece removes it; Scar occupies the tile
- **Daisy**: Landing on any piece swaps positions; if opponent, steals 1 coin

These are **not post-move abilities** — they resolve as part of the Jump itself.

### Path Destroyers (Movement Modification)

**Stitch** differs from all others: his ability triggers **step-by-step during orthogonal movement**, not post-move:
- **Stitch**: Each step through a fence destroys that fence and allows passage
- Does not affect rocks or lakes (impassable)
- Fences along the entire path are destroyed, not just those adjacent to the final position

---

## Trigger Points in Turn Flow

### Post-Move Abilities (Ralph, Pumbaa, WALL•E, Sulley, Rafiki)

These abilities resolve **after** the piece completes all its movement segments for the turn:

1. Piece moves to final position
2. Coins are collected (if applicable)
3. **[Trigger]: On-Stop Ability executes**
4. Domain events (`RockDestroyed`, `FenceDestroyed`, `PieceMoved`) are raised

### During-Jump Abilities (Scar, Daisy)

These abilities resolve **as part of** the Jump movement, before Scar/Daisy occupies the destination:

1. Destination is calculated
2. **[Trigger]: Ability resolves (removal or swap)**
3. Scar/Daisy occupies final destination
4. Coins collected at destination
5. Domain events (`PieceRemoved`, `CoinStolen`, `PieceMoved`) are raised

### Step-by-Step Abilities (Stitch)

Stitch's ability resolves **for each step** of movement:

1. Check if next orthogonal step is blocked by fence
2. If blocked: **[Trigger]: Ability destroys fence(s) on edge**
3. Move step proceeds as normal
4. Repeat for remaining steps

---

## Domain Events

On-stop abilities raise domain events to track their effects:

| Ability | Event Type | When Raised | Details |
|---------|-----------|------------|---------|
| Ralph, Pumbaa, Stitch | `FenceDestroyed` | Fence removed | `(GameId, TurnNumber, Position, Timestamp)` |
| Ralph | `RockDestroyed` | Rock removed | `(GameId, TurnNumber, Position, Timestamp)` |
| WALL•E, Sulley, Rafiki | `PieceMoved` | Piece pushed | `(GameId, TurnNumber, PlayerId, PieceId, From, To, Path, Timestamp)` |
| Scar | `PieceRemoved` | Opponent removed | `(GameId, TurnNumber, RemovedPieceId, ScarPieceId, Position, Timestamp)` |
| Daisy | `CoinStolen` | Coin stolen from opponent | `(GameId, TurnNumber, OpponentId, DaisyOwnerId, DaisyPieceId, Amount, Timestamp)` |

---

## Interaction Rules

### Blocked Pushes

When **WALL•E**, **Sulley**, or **Rafiki** attempt to push a piece:
- If the target space is **occupied** by another piece, the push fails and the piece stays in place
- If the target space is **blocked by an obstacle** (rock, lake), the push fails
- If the target space is **off the board**, the push fails

**Sulley's 2-tile push** has special behavior:
- If the first tile is blocked, the push fails entirely
- If the first tile is free but the second tile is blocked, the piece moves 1 tile (not 2)

### Fence Destruction Interactions

- **Ralph** destroys fences adjacent to his final position, even if they were blocking his movement
- **Pumbaa** destroys fences in all 8 adjacent positions
- **Stitch** destroys fences as he passes through them — the fence destruction allows passage
- Destroyed fences are **immediately removed** from the board (domain event raised)

### Piece Removal (Scar)

- Scar can only remove **opponent pieces**, not ally pieces
- If Scar lands on an ally piece, the move is invalid (rejected before jumping)
- The removed piece is immediately taken off the board

### Position Swapping (Daisy)

- Daisy can swap with **any** piece (ally or opponent)
- The swap must result in a valid board position (within bounds, no obstacles)
- If the destination tile has no piece, no swap occurs
- **Coin stealing happens only with opponent pieces**, not allies

### Piece Limit (3-piece maximum)

On-stop abilities **do not bypass** the 3-piece board limit. When a push or ability moves a piece, it still must obey:
- Maximum 3 pieces per player on the board at any time
- If pushing would violate this, the push may still occur (pieces can be temporarily repositioned by abilities)

---

## Examples

### Ralph Destroys Obstacles

```
Before Ralph's move:
  R = Rock, F = Fence (edge marker), . = empty

    0 1 2 3 4 5 6 7
  0 . . . . . . . .
  1 . . R . . . . .
  2 . F X . . . . .   (X = Ralph stops here)
  3 . . . . . . . .

After Ralph's on-stop ability triggers:
  - Ralph is at (2,2)
  - Adjacent rock at (1,2) → destroyed
  - Adjacent fence at (2,1) → destroyed

    0 1 2 3 4 5 6 7
  0 . . . . . . . .
  1 . . . . . . . .   (rock removed)
  2 . . X . . . . .   (fence removed)
  3 . . . . . . . .
```

### WALL•E Pushes Adjacent Pieces

```
Before WALL•E stops:
    0 1 2 3 4 5 6 7
  0 . . . . . . . .
  1 . P P P . . . .   (P = pieces, W = WALL•E)
  2 . . W . . . . .
  3 . . . . . . . .

After WALL•E stops and triggers ability:
  - Piece at (1,1) pushed left (blocked by edge) → stays at (1,1)
  - Piece at (1,2) pushed up → moves to (0,2)
  - Piece at (1,3) pushed right → moves to (1,4)

    0 1 2 3 4 5 6 7
  0 . . P . . . . .   (pushed up)
  1 . P . W P . . .   (blocked left, pushed right)
  2 . . . . . . . .
  3 . . . . . . . .
```

### Daisy Lands on Opponent and Steals

```
Before Daisy's jump:
    0 1 2 3 4 5 6 7
  0 . . . . . . . .
  1 . D . . . . . .   (D = Daisy, O = opponent)
  2 . . . . . . . .
  3 . . . . O . . .

Daisy jumps to (3,4) where opponent is:
    0 1 2 3 4 5 6 7
  0 . . . . . . . .
  1 . . . . . . . .   (opponent was pushed to Daisy's old position)
  2 . . . . . . . .
  3 . . . . D . . .   (Daisy now at opponent's old position)

Result:
  - Positions swapped
  - 1 coin stolen from opponent → Daisy's score +1, opponent's score -1
```

### Stitch Passes Through Fence

```
Before Stitch's move:
    0 1 2 3 4 5 6 7
  0 . . . . . . . .
  1 S F . . . . . .   (S = Stitch, F = fence on edge between (1,1) and (1,2))
  2 . . . . . . . .

Stitch moves orthogonal right to (1,3):
  Step 1: (1,1) → (1,2) crosses fence
    - Stitch has Orthogonal movement + Stitch ability
    - Fence destroyed, Stitch passes through

    0 1 2 3 4 5 6 7
  0 . . . . . . . .
  1 . . S . . . . .   (after step 1)
  2 . . . . . . . .

  Step 2: (1,2) → (1,3)
    - No fence blocks, normal step

    0 1 2 3 4 5 6 7
  0 . . . . . . . .
  1 . . . S . . . .   (final position after 2 steps)
  2 . . . . . . . .

Fences destroyed: 2 (on edge between 1,1 and 1,2)
```

---

## Invariants & Rules

- **All on-stop abilities resolve in the Domain layer**, with appropriate domain events raised
- **Destroyed obstacles are removed immediately** from the board state (domain layer changes persist to persistence layer)
- **Pushed pieces must have valid destination tiles** (no obstacles, no pieces, in bounds) — blocked pushes leave the piece in place
- **Scar can only remove opponent pieces**, not allies
- **Daisy swaps with any piece** but only steals coins from opponents
- **Stitch ability doesn't grant access to rocks or lakes** — only fences are destroyed
- **Rafiki pushes allies too**, unlike other pushers — this can cluster ally pieces for strategic advantage or disadvantage
- **On-stop abilities are always executed** when conditions are met — they are mandatory, not optional
- **Event ordering**: For post-move abilities, on-stop ability events are raised after the `PieceMoved` event that completed the movement

---

## Test Coverage

All 8 on-stop ability pieces are covered by comprehensive unit and integration tests:
- **Unit tests:** `OnStopAbilitiesTests.cs` (domain layer)
- **Integration tests:** `OnStopAbilitiesIntegrationTests.cs` (full game flow)

Test categories per ability:
- Basic ability execution (ability triggers correctly)
- Blocked variants (when ability is blocked or has no effect)
- Edge cases (board boundaries, multiple obstacles, piece interactions)

---

## Related Pages

- [Pieces](Pieces) — Piece domain model and creation
- [Movement Types](Movement-Types) — Movement type reference (Orthogonal, Charge, Jump)
- [Game Rules](Game-Rules) — Turn flow and movement validation
- [On-Stop Ability — Ralph](On-Stop-Ability-Ralph) — Destroyer: removes rocks and fences
- [On-Stop Ability — Pumbaa](On-Stop-Ability-Pumbaa) — Fence master: removes fences only
- [On-Stop Ability — Push Pieces](On-Stop-Ability-PushPieces) — Pushers (WALL•E, Sulley, Rafiki)
- [On-Stop Ability — Scar & Daisy](On-Stop-Ability-Scar-Daisy) — Thieves: removal and coin stealing
- [On-Stop Ability — Stitch](On-Stop-Ability-Stitch) — Path destroyer: destroys fences along movement
