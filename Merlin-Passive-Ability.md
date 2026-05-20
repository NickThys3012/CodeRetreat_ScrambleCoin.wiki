# Merlin Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Merlin
- **Trigger:** After Merlin moves (OnPieceMoved hook)
- **Effect:** Converts the nearest silver coin (within 2-tile range) to gold
- **Domain Event:** `CoinConverted`

## Mechanics

### Activation

Merlin's ability triggers **immediately after he completes a move**. The game searches for nearby silver coins and converts the closest one to gold.

### Search Range

- **Maximum distance:** 2 tiles (Chebyshev distance: max of absolute row and column differences)
- **Priority:** Nearest coin wins; if tied, first found is converted
- **Coin type:** Only **silver coins** are converted to gold; gold coins are ignored

### Effect Resolution

1. After Merlin finishes moving to position (X, Y):
2. Search for all silver coins within 2 tiles of (X, Y)
3. If found, convert the nearest one from silver to gold
4. If no silver coins found, nothing happens
5. Raise `CoinConverted` domain event (if conversion occurred)

### Distance Calculation (Chebyshev)

The distance from Merlin to a coin is the **maximum** of the absolute row difference and column difference:

```
Distance = max(abs(merlin_row - coin_row), abs(merlin_col - coin_col))

Example:
  Merlin at (3,3), coin at (4,4): distance = max(1, 1) = 1 ✓
  Merlin at (3,3), coin at (5,3): distance = max(2, 0) = 2 ✓
  Merlin at (3,3), coin at (6,3): distance = max(3, 0) = 3 ✗ (out of range)
```

## Conversion Effect

Once a silver coin is converted to gold:

- **Points increase:** Silver = 1 pt; Gold = 3 pts
- **Appearance:** Coin visually changes (if UI supports it)
- **Collection:** Any piece collecting this coin gets 3 points instead of 1

## Examples

### Example 1: Adjacent Silver Coin

```
Setup:
  - Merlin at (4,4)
  - Silver coin at (4,5) [distance = 1, within range]

Turn 1:
  Merlin moves from (4,4) to (4,3)
  → OnPieceMoved triggered
  → Scans for silver coins within 2 tiles
  → Finds silver coin at (4,5) [distance = 2 from new position (4,3)]
  → Converts silver to gold
  → Event raised: CoinConverted(fromType=Silver, toType=Gold)
```

### Example 2: Out of Range

```
Setup:
  - Merlin at (4,4)
  - Silver coin at (7,7) [distance = max(3, 3) = 3, out of range]

Turn 1:
  Merlin moves from (4,4) to (4,5)
  → OnPieceMoved triggered
  → Scans for silver coins within 2 tiles
  → Coin at (7,7) is too far (distance = 3)
  → No coin found; no conversion occurs
```

### Example 3: Multiple Silver Coins—Nearest Selected

```
Setup:
  - Merlin at (3,3)
  - Silver coin A at (3,4) [distance = 1]
  - Silver coin B at (3,5) [distance = 2]
  - Silver coin C at (5,5) [distance = max(2, 2) = 2]

Turn 1:
  Merlin moves to (3,3)
  → Scans for silver coins within 2 tiles
  → Found: A (dist 1), B (dist 2), C (dist 2)
  → Nearest is A at distance 1
  → Converts coin A to gold
  → B and C remain silver
```

### Example 4: No Silver Coins—Only Gold

```
Setup:
  - Merlin at (4,4)
  - Gold coin at (4,5) [gold, not silver]

Turn 1:
  Merlin moves from (4,4) to (3,4)
  → OnPieceMoved triggered
  → Scans for silver coins only
  → Gold coin is skipped
  → No conversion occurs
```

## Special Rules

- **Gold coins ignored**: Merlin only converts silver to gold, never gold to a different type
- **No coin found**: If no silver coins exist within range, nothing happens (no error, no event)
- **Immediate effect**: Conversion happens immediately; if another piece collects that coin on the same turn, it's already gold
- **Works every move**: Ability triggers on every Merlin move, every turn
- **Multiple conversions**: If Merlin moves multiple times in one turn (multi-move piece), each move checks for conversion

## Interaction with Other Abilities

- **Flynn**: If Flynn leaves a silver coin and Merlin later moves near it, Merlin can convert it to gold
- **Rapunzel**: If Rapunzel is near Merlin's converted coin, she collects the gold coin (+3 points instead of +1)
- **Coin Spawning**: New coins spawned that turn are subject to Merlin's conversion

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- See also: [Coin Spawning](Coin-Spawning.md) for coin types and values

## Domain Events

### CoinConverted

Raised when Merlin converts a silver coin to gold.

```
GameId:     Guid              // The game instance
TurnNumber: int               // Current turn (1–5)
Position:   Position          // Location of the converted coin
FromType:   string            // "Silver"
ToType:     string            // "Gold"
Timestamp:  DateTimeOffset    // When the event occurred
```

## Testing

Unit tests cover:
- Merlin converts nearest silver coin to gold ✓
- No conversion if no silver coins found ✓
- No conversion if all coins out of range ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Flynn Passive Ability](Flynn-Passive-Ability.md) — Leaves silver coins
- [Rapunzel Passive Ability](Rapunzel-Passive-Ability.md) — Collects coins
- [Coin Spawning](Coin-Spawning.md) — Coin types and scoring
- [Game Rules](Game-Rules.md) — Turn structure
