# Cinderella Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Cinderella
- **Trigger:** Start of turn 5 (OnTurnStart hook, only on turn 5)
- **Effect:** Automatically removed from the board, freeing a player slot
- **Domain Event:** `PieceAutoRemoved`

## Mechanics

### Activation

Cinderella's ability triggers **automatically at the start of turn 5**, right when the turn begins during the OnTurnStart hook. She is immediately removed from the board without requiring any player action.

### Effect Resolution

1. At the start of turn 5 (OnTurnStart hook):
2. Find all Cinderellas on the board
3. For each Cinderella:
   - Remove her from the board
   - Clear her position on the tile
   - Free her lineup slot for the player
4. Raise `PieceAutoRemoved` domain event
5. Player can now place a new piece in the freed slot (if in PlacePhase)

### Timing

- **Trigger:** Exactly at turn 5 start (CoinSpawn → PlacePhase transition)
- **Not during turns 1–4:** No removal on earlier turns
- **Not in mid-turn:** The removal happens before PlacePhase, so the player knows a slot is free

## Impact on Gameplay

| Aspect | Impact |
|--------|--------|
| **Board space** | Frees 1 of 3 possible on-board slots |
| **Coins collected** | Cinderella stops collecting coins after turn 4 |
| **Slot reuse** | Player can place a new piece in the freed slot during turn 5's PlacePhase |
| **Scoring** | No bonus/penalty coins awarded |

## Examples

### Example 1: Cinderella's Timeline

```
Turn 1: Player places Cinderella at (3,3)
  → Cinderella on board

Turn 2: Player moves Cinderella, collects coins
  → Cinderella still on board

Turn 3: Player moves Cinderella again
  → Cinderella still on board

Turn 4: Player moves Cinderella one last time
  → Cinderella still on board (turn 4 end)

Turn 5 Start (OnTurnStart):
  → Cinderella automatically removed
  → Player slot is freed
  → Event: PieceAutoRemoved(turn=5, piece=Cinderella)

Turn 5 PlacePhase:
  → Player now has a free slot
  → Can place a new piece to fill it
  → OR skip placement (keep 2 pieces on board)
```

### Example 2: Strategic Replacement

```
Setup:
  Player has 3 pieces on board: Cinderella, Mickey, Minnie
  Opponent has: Donald, Goofy, Scrooge

Turn 5 Start:
  → Cinderella auto-removed
  → Player now has: Mickey, Minnie (2 pieces)

Turn 5 PlacePhase:
  Player places a strong piece (e.g., Moana)
  → Board now: Mickey, Minnie, Moana (back to 3 pieces)

Turn 5 MovePhase:
  Player moves 3 pieces; opponent moves 3 pieces

Turn 5 End:
  Highest score wins
```

### Example 3: Late-Game Slot Efficiency

```
Scenario: Player uses Cinderella as a temporary placeholder

Turn 1–4: Cinderella occupies 1 slot (collecting coins, but not powerful)

Turn 5 Start:
  → Cinderella removed
  → Slot freed

Turn 5 Place Phase:
  → Player places a high-value piece for turn 5 only
  → This new piece moves in Turn 5 MovePhase
  → Game ends after turn 5

Strategy: Cinderella acts as a turn-based placeholder to maximize late-game flexibility.
```

## Special Rules

- **Multiple Cinderellas**: If a player somehow has 2+ Cinderellas on board (unlikely), all are removed at turn 5 start
- **No placement on turn 5**: Cinderella **cannot** be placed during turn 5's PlacePhase (she's already marked for removal at turn start)
- **Freed slot**: The player lineup slot count increases by 1 (from 3 to 2 on-board pieces if Cinderella was the 3rd)
- **Cannot be placed again**: Once Cinderella is removed, her slot is gone for the turn; a different piece can use the freed slot

## Removal vs. Swapping

| Action | Cinderella | Other Pieces |
|--------|-----------|--------------|
| **Auto-removal at turn 5** | Automatic (no action needed) | Do not auto-remove |
| **Manual replacement** | Player can swap her out earlier turns | Player can swap anytime |
| **Slot recovery** | Frees slot at turn 5 start | Always recovers slot if removed |

## Interaction with Other Abilities

- **Moana/Jafar removal**: If Cinderella is the Moana or Jafar piece (not applicable; they're different pieces), stats don't carry over
- **Scar**: Scar cannot capture and remove Cinderella before turn 5 (both are different pieces; Scar targets opponents)
- **Daisy**: Daisy can swap with Cinderella if adjacent on turn 1–4, but Cinderella auto-removes turn 5 start

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- Related to [Forky Passive Ability](Forky-Passive-Ability.md) — Also auto-removes (but different timing)

## Domain Events

### PieceAutoRemoved

Raised at the start of turn 5 when Cinderella is removed.

```
GameId:      Guid              // The game instance
TurnNumber:  int               // Always 5
PieceId:     Guid              // Cinderella's ID
Reason:      string            // "Cinderella auto-removed at turn 5"
Timestamp:   DateTimeOffset    // When the event occurred
```

## Testing

Unit tests cover:
- Cinderella auto-removed at turn 5 start ✓
- Slot freed for new piece placement ✓
- No removal on turns 1–4 ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Forky Passive Ability](Forky-Passive-Ability.md) — Also auto-removes (after first move)
- [Game Rules](Game-Rules.md) — Turn structure and lineup management
