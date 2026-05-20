# Flynn Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Flynn
- **Trigger:** After Flynn completes a move (OnPieceMoved hook)
- **Effect:** A silver coin is placed on Flynn's previous tile (if empty)
- **Domain Event:** Coin spawn

## Mechanics

### Activation

Flynn's ability triggers **immediately after he finishes moving** from one tile to another. The game creates a silver coin on the tile Flynn just vacated.

### Conditions for Coin Placement

1. Flynn must have moved (changed position)
2. The previous tile must be **empty** (no piece, no coin)
3. The previous tile must **not have an obstacle** covering it (rock, lake)

If either condition fails, no coin is placed.

### Example

**Scenario:** Flynn moves from tile (3,3) to (4,4).

- **Setup:** Flynn at (3,3), target tile (4,4) is empty
- **Action:** Player moves Flynn from (3,3) to (4,4)
- **Result:** Silver coin automatically spawned at (3,3)

**Scenario 2:** Flynn moves to a tile, then another piece claims the coin.

- **Turn 1:** Flynn moves to (3,3) from (2,3), leaves silver coin at (2,3)
- **Turn 2:** Another player's piece moves to (2,3) and collects the silver coin (+1 point)

## Special Rules

- **Previous tile with obstacle**: If a rock or lake covers Flynn's previous position, no coin is placed
- **Previous tile occupied**: If another piece is on Flynn's previous tile, no coin is placed
- **Only silver coins**: Flynn always leaves **silver coins** (1 point), never gold
- **Works every move**: The ability triggers on every Flynn move, every turn
- **Multiple moves**: If Flynn has multiple move segments, a coin is placed after each complete move segment (if applicable)

## Stat Mutations

None — this ability does not modify piece statistics, only board state.

## Examples

### Example 1: Simple Coin Trail

```
Turn 1:
  Flynn at (1,1) moves to (2,1)
  → Silver coin placed at (1,1)

Turn 2:
  Flynn at (2,1) moves to (2,2)
  → Silver coin placed at (2,1)
  → Board now has 2 silver coins: (1,1) and (2,1)

Opponent Turn 2:
  Opponent piece collects coin at (1,1)
  → Opponent score +1

Turn 3:
  Flynn at (2,2) moves to (3,2)
  → Silver coin placed at (2,2)
  → 2 silver coins remain: (2,2) and (2,1)
```

### Example 2: Blocked Coin Placement

```
Setup: Rock at (1,1), Flynn at (1,2)

Turn 1:
  Flynn moves from (1,2) to (1,3)
  → Would place coin at (1,2), but rock already covers (1,2)
  → NO coin placed
```

### Example 3: Tile Already Occupied

```
Setup: Flynn at (2,2), another allied piece at (2,1)

Turn 1:
  Flynn moves from (2,2) to (2,3)
  → Would place coin at (2,2), but another piece occupies (2,2)
  → NO coin placed

Turn 2:
  Allied piece at (2,1) moves away
  Flynn moves from (2,3) to (2,2)
  → Silver coin placed at (2,3)
  → Board now has 1 silver coin at (2,3)
```

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- See also: [Coin Spawning](Coin-Spawning.md) for coin mechanics

## Interaction with Other Abilities

- **Rapunzel**: If Rapunzel moves and lands on a tile with Flynn's coin, she collects it
- **Merlin**: If Merlin is near Flynn's coin, he can convert it to gold on his move
- **Elsa**: Ice patches do not affect coin placement, only movement

## Testing

Unit tests cover:
- Flynn places silver coin on previous tile ✓
- Coin not placed if previous tile has obstacle ✓
- Coin not placed if previous tile occupied ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Game Rules](Game-Rules.md) — Turn structure and movement
- [Coin Spawning](Coin-Spawning.md) — How coins appear and are scored
