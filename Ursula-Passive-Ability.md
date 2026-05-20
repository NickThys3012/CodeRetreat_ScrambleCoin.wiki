# Ursula Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Ursula
- **Trigger:** After Ursula moves (OnPieceMoved hook)
- **Effect:** −1 move to all adjacent opponent pieces **for this turn only** (minimum 0)
- **Domain Event:** `MoveDebuffApplied`

## Mechanics

### Activation

Ursula's ability triggers **immediately after she finishes moving**. All opponent pieces in adjacent tiles receive a temporary −1 move debuff that lasts only for the current turn.

### Effect Resolution

1. After Ursula completes a move to position (X, Y):
2. Scan all 8 adjacent tiles (orthogonal + diagonal)
3. For each adjacent tile with an **opponent piece** (different player):
   - Apply −1 temporary move adjustment
   - **Minimum floor:** Moves cannot go below 0
4. At turn start (OnTurnStart), all temporary move adjustments reset to 0
5. Raise `MoveDebuffApplied` domain event

### Adjacency

All **8 surrounding tiles** are checked:

```
     NW  N  NE
     (7 tiles)
     W Ursula E
     SW  S  SE
```

**Not including** Ursula herself.

## Temporary Debuff Mechanics

The −1 move debuff is **temporary and this-turn-only**:

- **Applied:** Immediately after Ursula's move, in the current MovePhase
- **Duration:** Lasts only until the end of the current turn
- **Resets:** At OnTurnStart of the next turn, all temporary adjustments reset to 0
- **Minimum:** Moves cannot go below 0; use `Math.Max(0, movesPerTurn - 1)`
- **Stacking:** Multiple buffs/debuffs can stack on the same piece

## Examples

### Example 1: Simple Opponent Debuff

```
Setup (Turn 2 MovePhase):
  Ursula at (3,3)
  Adjacent opponent (Opponent's Mickey) at (3,4)
  All other adjacent tiles: empty

Turn 2 MovePhase:
  Ursula moves from (2,3) to (3,3)
  → OnPieceMoved triggered
  → Scan adjacent tiles
  → Find Mickey at (3,4) [opponent]
  → Apply −1 move to Mickey
  
Result:
  Mickey now has −1 move this turn
  If Mickey had 2 moves, now has 1 move
  If Mickey had 1 move, now has 0 moves (cannot move)
  
Turn 3 Start:
  OnTurnStart → temporary adjustments reset
  Mickey's −1 debuff is gone
```

### Example 2: Multiple Adjacent Opponents

```
Setup (Turn 3 MovePhase):
  Ursula at (4,4)
  
  Adjacent opponents:
    - Donald at (3,4) [opponent piece, MovesPerTurn = 2]
    - Goofy at (4,3) [opponent piece, MovesPerTurn = 1]
    - Mickey at (5,4) [opponent piece, MovesPerTurn = 3]
    
  Adjacent ally: Cinderella at (3,3) [ally, NOT debuffed]

Ursula moves to (4,4):
  → Scan 8 adjacent tiles
  → Found opponents: Donald, Goofy, Mickey (3 total)
  → Apply −1 move to each
  
Result:
  Donald: 2 → 1 move
  Goofy: 1 → 0 moves (cannot move)
  Mickey: 3 → 2 moves
  Cinderella (ally): unchanged
  
Event: MoveDebuffApplied(source=Ursula, targets=[Donald, Goofy, Mickey], amount=1)
```

### Example 3: Minimum Floor (0 moves)

```
Setup:
  Opponent's Remy at (4,5) adjacent to Ursula at (4,4)
  Remy has MovesPerTurn = 1

Ursula moves to (4,4):
  → Apply −1 to Remy
  → Remy: 1 − 1 = 0 (cannot move)

Result:
  Remy has 0 moves this turn
  Remy cannot move during MovePhase
  Cannot go negative (stays at 0)
```

### Example 4: Buff + Debuff Stack

```
Setup:
  Opponent piece at (4,4), MovesPerTurn = 2
  Opponent's Fairy Godmother at (4,3) [applies +1 buff to teammate]
  Ursula at (4,5) [applies −1 debuff to opponent]
  
Opponent's Fairy Godmother moves:
  → Buffs teammate at (4,4): +1 move
  → Now has 3 moves

Opponent's piece at (4,4) moves to (4,4):
  → Now adjacent to Ursula
  
Ursula moves to (4,5):
  → Apply −1 debuff to (4,4)
  → 3 − 1 = 2 moves this turn
```

## Special Rules

- **Ursula not debuffed**: Ursula cannot debuff herself (her own piece is excluded)
- **Opponent only**: Only opponent pieces are debuffed; ally pieces are ignored
- **All 8 tiles**: Unlike Rapunzel (orthogonal only), Ursula checks all 8 surrounding tiles
- **Minimum floor = 0**: Opponent cannot have negative moves
- **Works every move**: The ability triggers on every Ursula move, every turn

## Move Debuff Stacking Rules

| Scenario | MovesPerTurn | Temp Debuff | Temporary Buff | Total | Result |
|----------|--------------|---|---|---|---|
| No debuffs | 2 | 0 | 0 | 2 | Can move |
| Ursula debuff only | 2 | −1 | 0 | 1 | Can move 1x |
| FG buff only | 2 | 0 | +1 | 3 | Can move 3x |
| Ursula + Opponent FG | 2 | −1 | +1 | 2 | Can move 2x |
| Minimum floor | 1 | −1 | 0 | 0 | Cannot move |

## Interaction with Other Abilities

- **Fairy Godmother**: If an ally's Fairy Godmother is adjacent, the ally is buffed (+1) separate from Ursula's debuff (−1)
- **Moana/Jafar**: Permanent stat growth is unaffected; temporary debuff applies only this turn
- **Forky**: If Forky is debuffed and has only 1 move, it becomes 0 and he cannot move

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- Contrast with [Fairy Godmother Passive Ability](Fairy-Godmother-Passive-Ability.md) — Similar mechanic for ally buff

## Domain Events

### MoveDebuffApplied

Raised when Ursula applies debuff(s) to adjacent opponents.

```
GameId:              Guid              // The game instance
TurnNumber:          int               // Current turn (1–5)
SourcePieceId:       Guid              // Ursula's ID
AffectedPieceIds:    List<Guid>        // All debuffed opponent pieces
AdjustmentAmount:    int               // −1 (stored as -1)
Timestamp:           DateTimeOffset    // When the event occurred
```

## Testing

Unit tests cover:
- Opponent pieces adjacent to Ursula get −1 move ✓
- Debuff does not go below 0 ✓
- Debuff lasts only this turn (resets at turn start) ✓
- Ursula cannot debuff herself ✓
- Only opponents are debuffed (allies ignored) ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Fairy Godmother Passive Ability](Fairy-Godmother-Passive-Ability.md) — Opposite: buffs ally pieces
- [Multi-Step Mechanics](Multi-Step-Mechanics.md) — How multi-move pieces use moves
- [Game Rules](Game-Rules.md) — Turn structure
