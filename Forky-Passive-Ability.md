# Forky Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Forky
- **Trigger:** End of MovePhase after Forky's first move (CheckForkyAutoRemoval hook)
- **Effect:** Automatically removed from the board after completing any move
- **Domain Event:** `PieceAutoRemoved`

## Mechanics

### Activation

Forky's ability triggers **after Forky moves for the first time**. The game tracks whether Forky has moved in the current turn and removes him at the end of the MovePhase if he has.

### Effect Resolution

1. Forky is placed on the board by the player during PlacePhase
2. During MovePhase, Forky is moved from his starting position
3. After the move completes (OnPieceMoved hook):
   - Mark Forky as "HasMovedOnFirstTurn"
4. At the end of MovePhase (after all pieces finish moving):
   - Check if Forky has the "HasMovedOnFirstTurn" flag
   - If true: Remove Forky from the board
   - Free the player's lineup slot
5. Raise `PieceAutoRemoved` domain event

### Key Point: Move Completes Successfully

The move is **fully valid and complete** before removal. Coins collected during the move are awarded normally.

## Timeline Example

```
Turn 1:
  PlacePhase: Player places Forky at (2,2)
  
  MovePhase:
    Player moves Forky from (2,2) to (3,3)
    → Coins collected normally during move
    → OnPieceMoved triggered: MarkAsMovedOnFirstTurn()
    → Forky flagged for removal
    
  End of MovePhase:
    CheckForkyAutoRemoval() called
    → Forky has HasMovedOnFirstTurn = true
    → Remove Forky from board
    → Free player slot
    → Event: PieceAutoRemoved(reason="Forky auto-removed after first move")
    
Turn 2:
  PlacePhase: Player can now place a new piece (slot freed by Forky)
```

## Collection Before Removal

Forky's move collects coins **before** he is removed. The removal is post-move, not mid-move.

### Example: Forky Collects Then Leaves

```
Setup:
  Forky at (2,2)
  Coins at (2,3), (3,3), (3,4)

Move sequence:
  Forky moves from (2,2) to (3,4)
  Path: (2,2) → (2,3) → (3,3) → (3,4)
  
  Collection:
    - Coin at (2,3): +1 point
    - Coin at (3,3): +1 point
    - Coin at (3,4): destination, collected
    Total: +3 points
  
  Removal:
    After move completes:
    → Forky removed from board
    → Slot freed for next turn
```

## Special Rules

- **First move only**: Forky is removed after his **first move ever**, regardless of turn number
- **Move must complete**: Forky can only be removed after a valid, completed move (not if blocked or no moves available)
- **Slot freed immediately**: The player's lineup slot is freed at the end of the current MovePhase
- **Can only be placed once per game**: Forky cannot be placed again after removal
- **Works on any turn**: If Forky is placed on turn 1, he's removed turn 1 end. If placed turn 4, removed turn 4 end.

## Forky Placement Strategy

| Placement Turn | Removal Turn | Notes |
|---|---|---|
| Turn 1 | Turn 1 | Immediate removal; slot freed for turn 2 |
| Turn 2 | Turn 2 | Forky runs for one turn; slot freed for turn 3 |
| Turn 3 | Turn 3 | Forky runs for one turn; slot freed for turn 4 |
| Turn 4 | Turn 4 | Forky runs for one turn; slot freed for turn 5 |
| Turn 5 | Turn 5 | Forky runs for one turn; game ends after turn 5 |

**Strategy:** Early placement maximizes the freed slot's utility in later turns.

## Examples

### Example 1: Turn 1 Placement & Removal

```
Turn 1 PlacePhase:
  Player places Forky at (0,0)
  Player places Mickey at (1,1)
  Player has 2 pieces (1 slot free)

Turn 1 MovePhase:
  Player moves Forky from (0,0) to (1,0)
  → Forky collects coins on path (+2 points)
  → OnPieceMoved: Forky marked for removal
  
  Player moves Mickey from (1,1) to (2,1)
  → Mickey collects coins (+1 point)
  
  Opponent moves their pieces

End of Turn 1 MovePhase:
  Forky auto-removed
  Player now has: Mickey only (1 piece, 2 slots free)

Turn 2 PlacePhase:
  Player has 2 empty slots
  Forky's slot is now available for a new piece
```

### Example 2: Later Placement

```
Turn 3 PlacePhase:
  Player still has 1 free slot
  Decides to place Forky as a sacrificial collector
  → Board: 3 pieces including Forky

Turn 3 MovePhase:
  Player moves Forky; collects 3 coins (+4 points)
  → Forky marked for removal

End of Turn 3 MovePhase:
  Forky auto-removed
  → Freed slot available for turn 4 placement

Turn 4 PlacePhase:
  Player places a strong piece (Merlin)
  → Board: 3 pieces including Merlin
```

### Example 3: No Valid Moves (Edge Case)

```
Setup (unlikely):
  Forky placed on a tile
  All adjacent tiles are blocked
  
Turn X:
  Player cannot move Forky (no free adjacent tile)
  Forky's move is forfeited
  → Forky is NOT marked for removal (move didn't complete)
  → Forky remains on board next turn
  
Turn X+1:
  Board state changes; adjacent tiles now free
  Player moves Forky
  → Forky marked for removal after first successful move
```

## Interaction with Other Abilities

- **Flynn**: If Forky moves and leaves a coin trail, Flynn's coin is placed normally before Forky's removal
- **Fairy Godmother**: If FG is adjacent after Forky moves, Forky gets +1 move (temporary; doesn't prevent removal)
- **Rapunzel**: If Rapunzel's tile becomes free after Forky's removal, Rapunzel can collect coins from it

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- Related to [Cinderella Passive Ability](Cinderella-Passive-Ability.md) — Also auto-removes

## Domain Events

### PieceAutoRemoved

Raised at the end of MovePhase when Forky is removed.

```
GameId:      Guid              // The game instance
TurnNumber:  int               // The turn Forky moved and was removed
PieceId:     Guid              // Forky's ID
Reason:      string            // "Forky auto-removed after first move"
Timestamp:   DateTimeOffset    // When the event occurred
```

## Testing

Unit tests cover:
- Forky auto-removed after first move ✓
- Coins collected before removal ✓
- Slot freed for next turn ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Cinderella Passive Ability](Cinderella-Passive-Ability.md) — Also auto-removes (turn 5 only)
- [Game Rules](Game-Rules.md) — Turn structure and lineup management
