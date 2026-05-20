# Rapunzel Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Rapunzel
- **Trigger:** After Rapunzel moves (OnPieceMoved hook)
- **Effect:** Collects up to 3 coins from orthogonally adjacent tiles
- **Domain Event:** Coin collection event

## Mechanics

### Activation

Rapunzel's ability triggers **immediately after she completes a move**. The game checks all orthogonally adjacent tiles (up, down, left, right) for coins and collects up to 3 of them.

### Collection Rules

1. After Rapunzel finishes moving to position (X, Y):
2. Check all 4 orthogonally adjacent tiles (not diagonal)
3. Collect any coins found, up to a maximum of 3 coins
4. Award points to player (1 pt per silver, 3 pts per gold)
5. Remove coins from board

### Adjacent Tiles

```
       (X-1,Y)
         ↑
(X,Y-1) ← (X,Y) → (X,Y+1)
         ↓
       (X+1,Y)

Only these 4 tiles are checked (no diagonals).
```

### Example

```
Setup: Rapunzel moves to (4,4)

Adjacent tiles:
  (3,4) [up] - has silver coin
  (5,4) [down] - empty
  (4,3) [left] - has gold coin
  (4,5) [right] - has silver coin

Collection:
  Up to 3 coins collected:
  1. Silver coin from (3,4) → +1 point
  2. Gold coin from (4,3) → +3 points
  3. Silver coin from (4,5) → +1 point
  
Total: +5 points, 3 coins collected
```

## Collection Priority

If there are **more than 3 coins** in adjacent tiles, the first 3 encountered are collected. The order follows: top → bottom → left → right (or the implementation's traversal order).

## Special Rules

- **Orthogonal only**: Diagonal adjacent tiles are **not** checked (unlike Fairy Godmother/Ursula which check all 8 tiles)
- **Up to 3 maximum**: If only 1 coin is adjacent, only 1 is collected. If 5 coins are adjacent, only 3 are collected
- **Immediate points**: Points are awarded immediately to the player's score
- **Works every move**: Ability triggers on every Rapunzel move, every turn
- **Multiple moves**: If Rapunzel has multiple move segments in one turn, each move triggers the ability independently

## Examples

### Example 1: Mixed Coins

```
Setup: Rapunzel at (2,2), moves to (3,2)

Adjacent to (3,2):
  (2,2) [up] - silver
  (4,2) [down] - gold
  (3,1) [left] - silver
  (3,3) [right] - empty

Result:
  - Silver from (2,2): +1 point
  - Gold from (4,2): +3 points
  - Silver from (3,1): +1 point
  Total: +5 points, 3 coins collected
```

### Example 2: Fewer Than 3 Coins

```
Setup: Rapunzel moves to (1,1)

Adjacent:
  (0,1) [up] - out of bounds (board edge)
  (2,1) [down] - empty
  (1,0) [left] - out of bounds (board edge)
  (1,2) [right] - silver

Result:
  - Silver from (1,2): +1 point
  Total: +1 point, 1 coin collected
```

### Example 3: More Than 3 Coins

```
Setup: Rapunzel moves to (4,4)

Adjacent:
  (3,4) [up] - silver
  (5,4) [down] - silver
  (4,3) [left] - gold
  (4,5) [right] - gold

Result (up to 3 maximum):
  - Takes first 3: silver, silver, gold
  - Total: +1 + 1 + 3 = +5 points
  - Coin at (4,5) remains uncollected
```

### Example 4: All Adjacent Coins—Rapunzel as Coin Magnet

```
Turn 2:
  Rapunzel moves to a central tile with 3 adjacent coins
  → Collects all 3 (+5 points)

Turn 3:
  Rapunzel moves to another tile with 2 adjacent coins
  → Collects both (+4 points total)

Total from Rapunzel's collection: +9 points
  (Plus any coins collected during normal movement)
```

## Interaction with Other Abilities

- **Flynn**: If Flynn leaves a coin on an adjacent tile to Rapunzel's destination, she collects it
- **Merlin**: If Merlin converts a silver coin to gold before Rapunzel moves adjacent to it, she collects the gold (+3 instead of +1)
- **Fairy Godmother**: If FG is adjacent after Rapunzel moves, Rapunzel gets +1 move (temporary, doesn't trigger more collections)

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- See also: [Fairy Godmother Passive Ability](Fairy-Godmother-Passive-Ability.md) — Contrast orthogonal vs. all-8-tiles adjacency

## Domain Events

Coin collection events are tracked; specifically:
- Coins removed from board
- Points awarded to player
- Associated with Rapunzel's piece ID in turn history

## Testing

Unit tests cover:
- Rapunzel collects coins from up to 3 adjacent orthogonal tiles ✓
- Collects mixed silver/gold correctly ✓
- Respects 3-coin maximum cap ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Flynn Passive Ability](Flynn-Passive-Ability.md) — Leaves coins for Rapunzel
- [Merlin Passive Ability](Merlin-Passive-Ability.md) — Converts coins
- [Fairy Godmother Passive Ability](Fairy-Godmother-Passive-Ability.md) — Contrast: uses all-8 adjacency
- [Coin Spawning](Coin-Spawning.md) — Coin types and scoring
- [Game Rules](Game-Rules.md) — Turn structure
