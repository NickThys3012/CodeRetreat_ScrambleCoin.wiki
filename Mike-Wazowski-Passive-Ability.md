# Mike Wazowski Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Mike Wazowski
- **Trigger:** After Mike Wazowski moves (OnPieceMoved hook)
- **Effect:** Grants a random adjacent ally +1 coin on their **next coin collection**
- **Domain Event:** `CoinBuffApplied`

## Mechanics

### Activation

Mike Wazowski's ability triggers **immediately after he completes a move**. He identifies a random adjacent ally and grants them a one-time coin buff that persists until they collect a coin.

### Effect Resolution

1. After Mike Wazowski completes a move to position (X, Y):
2. Scan all 8 adjacent tiles (orthogonal + diagonal)
3. Identify all adjacent **ally pieces** (same player, not Mike Wazowski)
4. If at least 1 ally found:
   - Select one **at random**
   - Apply +1 coin buff to that ally (stored on the Piece)
   - The buff persists until the ally collects coins
5. Raise `CoinBuffApplied` domain event
6. When the buffed ally collects a coin:
   - Immediately add +1 bonus coin to the collection
   - Clear the buff from that ally

### Adjacency

All **8 surrounding tiles** are checked (orthogonal + diagonal).

## Random Selection

If multiple adjacent allies exist, the system performs **deterministic random selection** based on:
- Game ID
- Current turn number
- Mike Wazowski's position

This ensures consistency in tests and replays.

## Buff Persistence

Unlike Fairy Godmother's temporary buff:

- **Mike's buff persists across turns** until the buffed ally collects coins
- **Multiple buffs can exist** on different pieces simultaneously
- **Does not reset at turn start** (unlike move buffs/debuffs)
- **One-time use**: After the buffed piece collects a coin, the buff is consumed

## Examples

### Example 1: Simple Coin Buff

```
Setup (Turn 2 MovePhase):
  Mike Wazowski at (3,3)
  Adjacent ally (Rapunzel) at (3,4)
  No other adjacent allies

Turn 2 MovePhase:
  Mike moves from (2,3) to (3,3)
  → OnPieceMoved triggered
  → Scan adjacent tiles
  → Find Rapunzel [ally] at (3,4)
  → No other allies; Rapunzel selected
  → Apply +1 coin buff to Rapunzel
  → Event: CoinBuffApplied(source=Mike, target=Rapunzel, amount=1)
  
Result:
  Rapunzel now has CoinBuffAmount = 1
  Buff persists until Rapunzel collects coins

Turn 3 MovePhase:
  Rapunzel moves and collects 2 silver coins
  → Collection: 2 × 1 pt + 1 pt (buff) = 3 points total
  → Buff is consumed (CoinBuffAmount = 0)
  
Turn 4:
  Rapunzel has no buff; buff was already used
```

### Example 2: Multiple Adjacent Allies—Random Selection

```
Setup (Turn 3 MovePhase):
  Mike Wazowski at (4,4)
  
  Adjacent allies:
    - Flynn at (3,4)
    - Moana at (4,3)
    - Scrooge at (5,4)
    - Cinderella at (4,5)
  
  No adjacent allies beyond these 4

Mike moves to (4,4):
  → Scan adjacent tiles
  → Found 4 allies: Flynn, Moana, Scrooge, Cinderella
  → Deterministic random selection (based on Game ID, turn, position)
  → Suppose Scrooge is selected
  → Apply +1 coin buff to Scrooge
  
Result:
  Only Scrooge gets the buff (others unchanged)
  When Scrooge collects coins, gets +1 bonus
```

### Example 3: Buff Used Immediately

```
Setup:
  Mike at (3,3)
  Adjacent Minnie at (3,4)
  Silver coin at (3,5)

Turn 2:
  Mike moves to (3,3)
  → Applies +1 coin buff to Minnie
  
Turn 2 (same phase):
  Player moves Minnie from (3,4) to (3,5)
  → Minnie collects silver coin: 1 pt + 1 pt (buff) = 2 points
  → Buff consumed immediately
  → Minnie.CoinBuffAmount = 0
```

### Example 4: Buff Persists Across Turns

```
Turn 1:
  Mike moves adjacent to Rapunzel
  → Rapunzel gets +1 coin buff

Turn 2:
  Rapunzel doesn't move (or moves but collects no coins)
  → Buff still present

Turn 3:
  Rapunzel moves and collects coins
  → Gets +1 bonus (buff applied)
  → Buff consumed
```

### Example 5: Multiple Buffs on Different Pieces

```
Turn 1:
  Mike at (4,4) adjacent to Minnie
  → Applies buff to Minnie

Turn 2:
  Mike at (2,2) adjacent to Donald
  → Applies buff to Donald
  
Turn 3:
  Minnie collects coin
  → Gets +1 bonus; Minnie's buff consumed
  → Donald still has buff
  
Turn 4:
  Donald collects coin
  → Gets +1 bonus; Donald's buff consumed
```

## Special Rules

- **Mike cannot buff himself**: Mike Wazowski's buff is not applied to himself
- **Ally only**: Only pieces owned by Mike's player are eligible; opponent pieces are ignored
- **All 8 tiles**: All adjacent tiles (orthogonal + diagonal) are checked
- **Works every move**: Ability triggers on every Mike Wazowski move, every turn
- **Deterministic random**: Same game state produces same random selection (for testing)
- **No buff cap**: Multiple pieces can receive buffs simultaneously
- **Buff persists**: Unlike temporary move buffs, this buff lasts across turns

## Coin Collection with Buff

When a buffed piece collects coins:

| Scenario | Coins Collected | Base Points | Buff | Total |
|----------|---|---|---|---|
| 1 silver, no buff | 1 | 1 | 0 | 1 |
| 1 silver, +1 buff | 1 | 1 | 1 | 2 |
| 1 gold, no buff | 1 | 3 | 0 | 3 |
| 1 gold, +1 buff | 1 | 3 | 1 | 4 |
| 2 silver, +1 buff | 2 | 2 | 1 | 3 |

## Interaction with Other Abilities

- **Rapunzel**: If Rapunzel gets the buff and collects 3 coins, gets +1 bonus on all coins (or just first?)—needs clarification, but implementation likely applies to all
- **Merlin**: If Merlin converts a coin to gold and a buffed piece collects it, gets 3 + 1 = 4 points
- **Scrooge**: Scrooge's +1 coin at turn end is separate; coin buff adds to collection, not to turn-end bonus

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)

## Domain Events

### CoinBuffApplied

Raised when Mike Wazowski applies a coin buff to an adjacent ally.

```
GameId:           Guid              // The game instance
TurnNumber:       int               // Current turn (1–5)
SourcePieceId:    Guid              // Mike Wazowski's ID
TargetPieceId:    Guid              // The buffed ally's ID
BuffAmount:       int               // +1
Timestamp:        DateTimeOffset    // When the event occurred
```

## Testing

Unit tests cover:
- Random adjacent ally receives +1 coin buff ✓
- Buff persists until coin collection ✓
- Buff adds +1 to coin collection points ✓
- No buff if no adjacent allies ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Fairy Godmother Passive Ability](Fairy-Godmother-Passive-Ability.md) — Temporary buff contrast
- [Rapunzel Passive Ability](Rapunzel-Passive-Ability.md) — Coin collection
- [Coin Spawning](Coin-Spawning.md) — Coin types and scoring
- [Game Rules](Game-Rules.md) — Turn structure
