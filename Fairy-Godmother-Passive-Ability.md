# Fairy Godmother Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Fairy Godmother
- **Trigger:** After Fairy Godmother moves (OnPieceMoved hook)
- **Effect:** +1 move (bonus movement segment) to all adjacent ally pieces **for this turn only**
- **Domain Event:** `MoveBuffApplied`

## Mechanics

### Activation

Fairy Godmother's ability triggers **immediately after she finishes moving**. All allied pieces in adjacent tiles receive a temporary +1 move bonus that lasts only for the current turn.

### Effect Resolution

1. After Fairy Godmother completes a move to position (X, Y):
2. Scan all 8 adjacent tiles (orthogonal + diagonal)
3. For each adjacent tile with an **ally piece** (same player):
   - Apply +1 temporary move adjustment
   - This bonus is **only for this turn**
4. At turn start (OnTurnStart), all temporary move adjustments reset to 0
5. Raise `MoveBuffApplied` domain event

### Adjacency

All **8 surrounding tiles** are checked:

```
     NW  N  NE
     (7 tiles)
     W  FG  E
     SW  S  SE
```

**Not including** Fairy Godmother herself.

## Temporary Buff Mechanics

The +1 move buff is **temporary and this-turn-only**:

- **Applied:** Immediately after Fairy Godmother's move, in the current MovePhase
- **Duration:** Lasts only until the end of the current turn
- **Resets:** At OnTurnStart of the next turn, all temporary adjustments reset to 0
- **Stacking:** Multiple buffs/debuffs can stack on the same piece (e.g., FG buff + Ursula debuff)

## Examples

### Example 1: Simple Ally Buff

```
Setup (Turn 2 MovePhase):
  Fairy Godmother at (3,3)
  Adjacent ally (Mickey) at (3,4)
  All other adjacent tiles: empty or obstacles

Turn 2 MovePhase:
  Fairy Godmother moves from (2,3) to (3,3)
  → OnPieceMoved triggered
  → Scan adjacent tiles
  → Find Mickey at (3,4) [ally]
  → Apply +1 move to Mickey
  
Result:
  Mickey now has +1 extra move segment this turn
  Mickey can move 1 additional tile than normal
  
Turn 3 Start:
  OnTurnStart → temporary adjustments reset
  Mickey's +1 buff is gone
```

### Example 2: Multiple Adjacent Allies

```
Setup (Turn 3 MovePhase):
  Fairy Godmother at (4,4)
  
  Adjacent allies:
    - Cinderella at (3,4) [ally]
    - Olaf at (4,3) [ally]
    - Remy at (4,5) [ally]
    - Flynn at (5,5) [ally, diagonal]
  
  Adjacent opponent: Donald at (3,3) [opponent]

Fairy Godmother moves to (4,4):
  → Scan 8 adjacent tiles
  → Found allies: Cinderella, Olaf, Remy, Flynn (4 total)
  → Apply +1 move to each
  → Donald (opponent) is NOT buffed
  
Result:
  All 4 allies get +1 move this turn only
  Donald gets no buff/debuff (Fairy Godmother doesn't debuff)
  
Event: MoveBuffApplied(source=FairyGodmother, targets=[Cinderella, Olaf, Remy, Flynn], amount=1)
```

### Example 3: Buff + Debuff Stack

```
Setup (Turn 4 MovePhase):
  Ally piece "Merlin" at (4,4)
  Fairy Godmother adjacent → applies +1 move
  Ursula (opponent piece) adjacent → applies −1 move
  
Net effect on Merlin:
  Base MovesPerTurn: 2
  +1 from Fairy Godmother: 3
  −1 from Ursula: 2
  Result: 2 moves this turn (same as base)
```

## Special Rules

- **Fairy Godmother not buffed**: Fairy Godmother cannot buff herself (her own piece is excluded)
- **Ally only**: Only pieces owned by the same player are buffed; opponent pieces are ignored
- **All 8 tiles**: Unlike Rapunzel (orthogonal only), Fairy Godmother checks all 8 surrounding tiles
- **Works every move**: The ability triggers on every Fairy Godmother move, every turn
- **Minimum 0**: Temporary moves cannot go below 0 (other debuffs enforce this)

## Move Buff Stacking Rules

| Scenario | MovesPerTurn | Temporary Buff | Temporary Debuff | Total |
|----------|--------------|---|---|---|
| No buffs | 2 | 0 | 0 | 2 |
| FG buff only | 2 | +1 | 0 | 3 |
| Ursula debuff only | 2 | 0 | −1 | 1 |
| FG buff + Ursula debuff | 2 | +1 | −1 | 2 |
| Minimum floor | 1 | +1 | −2 | 0 |

## Interaction with Other Abilities

- **Ursula**: If an opponent's Ursula is adjacent to Fairy Godmother's buffed allies, the allies are also debuffed (debuff is applied separately)
- **Forky**: If Forky is adjacent and buffed, he gets an extra move but is still removed at end of turn
- **Moana/Jafar**: Permanent stat growth is unaffected; temporary buff is applied on top

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- Contrast with [Ursula Passive Ability](Ursula-Passive-Ability.md) — Similar mechanic for opponent debuff

## Domain Events

### MoveBuffApplied

Raised when Fairy Godmother applies buff(s) to adjacent allies.

```
GameId:              Guid              // The game instance
TurnNumber:          int               // Current turn (1–5)
SourcePieceId:       Guid              // Fairy Godmother's ID
AffectedPieceIds:    List<Guid>        // All buffed ally pieces
AdjustmentAmount:    int               // +1
Timestamp:           DateTimeOffset    // When the event occurred
```

## Testing

Unit tests cover:
- Ally pieces adjacent to Fairy Godmother get +1 move ✓
- Buff lasts only this turn (resets at turn start) ✓
- Fairy Godmother cannot buff herself ✓
- Only allies are buffed (opponents ignored) ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Ursula Passive Ability](Ursula-Passive-Ability.md) — Opposite: debuffs opponent pieces
- [Multi-Step Mechanics](Multi-Step-Mechanics.md) — How multi-move pieces use moves
- [Game Rules](Game-Rules.md) — Turn structure
