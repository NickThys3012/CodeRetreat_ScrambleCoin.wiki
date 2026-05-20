# Moana Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Moana
- **Trigger:** Start of each turn (OnTurnStart hook) — Turn 2 and onwards only
- **Effect:** +1 to MaxDistance (movement range increases by 1 permanently)
- **Domain Event:** Stat mutation tracked (no explicit event)

## Mechanics

### Activation

Moana's ability triggers **automatically at the start of each turn**, starting from turn 2. As long as Moana is on the board, her maximum movement distance increases by 1 each turn.

### Effect Resolution

1. At the start of each new turn (OnTurnStart hook):
2. If Moana is on the board AND turn number ≥ 2:
3. Increase Moana's MaxDistance by 1
4. This increase is **permanent** and stacks with previous increases

Moana **does not gain the increase on turn 1**.

### Stat Mutations

| Stat | Change | Persistence | Timing |
|------|--------|-------------|--------|
| MaxDistance | +1 per turn | Permanent (cumulative) | Turn 2+ only, once per turn at turn start |

## Examples

### Example 1: Moana Grows Over Full Game

```
Moana starts with MaxDistance = 1

Turn 1:
  → OnTurnStart: Turn 1, no increase
  → MaxDistance still = 1

Turn 2:
  → OnTurnStart: +1 increase
  → MaxDistance now = 2

Turn 3:
  → OnTurnStart: +1 increase
  → MaxDistance now = 3

Turn 4:
  → OnTurnStart: +1 increase
  → MaxDistance now = 4

Turn 5:
  → OnTurnStart: +1 increase
  → MaxDistance now = 5
```

**Total growth:** From 1 to 5 (4 points of growth over 4 turns)

### Example 2: Moana Removed Early

```
Moana starts with MaxDistance = 1

Turn 1:
  → No increase
  → MaxDistance = 1

Turn 2:
  → OnTurnStart: +1 increase
  → MaxDistance = 2

Turn 2 (middle of turn):
  Player removes Moana from board (e.g., swapped out)

Turn 3:
  → Moana not on board
  → No increase
  → MaxDistance stays at 2

Turn 4:
  Moana is placed back on board
  → OnTurnStart: +1 increase
  → MaxDistance = 3
```

### Example 3: Strategic Moana Placement

```
Player strategy: Keep Moana on board to maximize movement

Turn 1: Moana placed at position (4,4)
  → MaxDistance = 1 (can move 1 tile)

Turn 2: Moana moves with MaxDistance = 2
  → Can reach more coins

Turn 3: Moana moves with MaxDistance = 3
  → Continues to get stronger

Turn 5: Moana moves with MaxDistance = 5
  → Can reach almost any tile on the 8×8 board
```

## Special Rules

- **Removed Moana**: If Moana is removed from the board (swapped out, captured by Scar), she loses nothing—her MaxDistance persists. When placed back, she resumes growth
- **Turn 1 exception**: Moana does **not** grow on turn 1 start; growth begins turn 2
- **No hard cap**: There is currently **no upper limit** on Moana's MaxDistance; product owner guidance pending
- **Permanent**: Increases do not reset between turns

## Movement Implications

Moana's movement follows the game's normal movement rules. With increasing MaxDistance:

| Turn | MaxDistance | Typical Reach |
|------|-------------|---------------|
| 1 | 1 | Adjacent tiles only |
| 2 | 2 | 2 tiles away in any direction |
| 3 | 3 | 3 tiles away |
| 4 | 4 | 4 tiles away |
| 5 | 5 | 5 tiles away (most of board) |

## Interaction with Other Abilities

- **Fairy Godmother**: If FG is adjacent after Moana moves, Moana gets +1 move this turn (separate from MaxDistance growth)
- **Ursula**: If Ursula is adjacent after Moana moves, Moana loses 1 move this turn
- **Elsa**: Ice patches still slide Moana normally; MaxDistance is unaffected

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- Similar mechanic to [Jafar's growth](Jafar-Passive-Ability.md)

## Testing

Unit tests cover:
- MaxDistance increments at turn 2 start ✓
- Increment is permanent and cumulative ✓
- No increment at turn 1 ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Jafar Passive Ability](Jafar-Passive-Ability.md) — Similar growth mechanic (MovesPerTurn)
- [Game Rules](Game-Rules.md) — Turn structure and movement rules
- [Movement Types](Movement-Types.md) — How pieces move on the board
