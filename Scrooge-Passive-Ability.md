# Scrooge Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Scrooge McDuck
- **Trigger:** End of MovePhase (after all pieces have moved in the turn)
- **Effect:** Player gains +1 coin for each Scrooge piece on the board at turn end
- **Domain Event:** `ScroogeGainedCoin`

## Mechanics

### Activation

Scrooge's ability activates **automatically** at the end of the MovePhase, right before the turn advances. The game scans all pieces on the board for each player and counts how many Scrooges are still in play.

### Effect Resolution

1. At the end of MovePhase (after both players finish moving all their pieces):
2. Count how many Scrooge pieces player 1 has on the board
3. Add that count as bonus coins to player 1's score
4. Count how many Scrooge pieces player 2 has on the board
5. Add that count as bonus coins to player 2's score
6. Raise `ScroogeGainedCoin` domain event

Each Scrooge piece generates exactly **1 bonus coin** per turn, regardless of movement or board position.

### Example

**Scenario:** Player has 2 Scrooge pieces on the board.

- **Setup:** Board state at end of MovePhase, turn 3:
  - Player 1: 3 pieces on board (2 Scrooges, 1 Minnie)
  - Player 2: 1 piece on board (1 Donald)
- **Action:** All players finish moving their pieces
- **Result (Turn 3 end):**
  - Player 1 score increases by 2 (one bonus coin per Scrooge)
  - Player 2 score increases by 0 (no Scrooges)
  - `ScroogeGainedCoin` event raised: coinsGained = 2

**Scenario 2:** Player has 1 Scrooge that stays on board for 5 turns.

- **Turn 1 end:** +1 coin
- **Turn 2 end:** +1 coin
- **Turn 3 end:** +1 coin
- **Turn 4 end:** +1 coin
- **Turn 5 end:** +1 coin
- **Total bonus:** 5 coins from Scrooge alone

## Special Rules

- **Multiple Scrooges**: If a player has 2+ Scrooges on board, the bonus is cumulative (one coin per Scrooge)
- **No Scrooge on board**: If the player has no Scrooges on board, no bonus coins are awarded that turn
- **Removed Scrooges**: If a Scrooge is removed during the turn, it does NOT count at turn end
- **No hard cap**: There is no upper limit on bonus coins Scrooge can generate per turn
- **Timing**: The bonus is awarded **before** the turn advances (still in same turn number in the event)

## Stat Mutations

| Property | Change | Persistence |
|----------|--------|-------------|
| Player Score | +1 per Scrooge on board | Permanent (cumulative across turns) |

## Examples

### Example 1: Single Scrooge Over Time

```
Turn 1 MovePhase: Player has 1 Scrooge on board
  → End of turn: +1 coin (player score: 1)

Turn 2 MovePhase: Scrooge still on board
  → End of turn: +1 coin (player score: 2 total)

Turn 3 MovePhase: Scrooge removed from board
  → End of turn: +0 coins (player score: 2 total)
```

### Example 2: Multiple Scrooges

```
Turn 1: Player places 2 Scrooges on board
  → End of turn 1: +2 coins

Turn 2: Player places a 3rd Scrooge (now at max 3 pieces)
  → End of turn 2: +3 coins

Turn 3: Player removes one Scrooge (down to 2)
  → End of turn 3: +2 coins
```

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- See also: [Coin Spawning](Coin-Spawning.md) for general coin mechanics

## Domain Events

### ScroogeGainedCoin

Raised at the end of each MovePhase if at least one Scrooge is on board.

```
GameId:       Guid              // The game instance
TurnNumber:   int               // Current turn (1–5)
PieceId:      Guid              // One Scrooge piece (first one found)
CoinsGained:  int               // Total coins gained (count of Scrooges on board)
Timestamp:    DateTimeOffset    // When the event occurred
```

## Testing

Unit tests cover:
- Single Scrooge gains 1 coin at turn end ✓
- Multiple Scrooges gain correct bonus ✓
- No Scrooges on board gives no bonus ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Game Rules](Game-Rules.md) — Turn structure and phases
- [Coin Spawning](Coin-Spawning.md) — How coins are generated and scored
