# Jafar Passive Ability

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

- **Piece:** Jafar
- **Trigger:** Start of each turn (OnTurnStart hook) — Turn 2 and onwards only
- **Effect:** +1 to MovesPerTurn (additional movement step per turn, must be used)
- **Domain Event:** Stat mutation tracked (no explicit event)

## Mechanics

### Activation

Jafar's ability triggers **automatically at the start of each turn**, starting from turn 2. As long as Jafar is on the board, his number of move segments increases by 1 each turn.

### Effect Resolution

1. At the start of each new turn (OnTurnStart hook):
2. If Jafar is on the board AND turn number ≥ 2:
3. Increase Jafar's MovesPerTurn by 1
4. This increase is **permanent** and stacks with previous increases

Jafar **does not gain the increase on turn 1**.

### Stat Mutations

| Stat | Change | Persistence | Timing |
|------|--------|-------------|--------|
| MovesPerTurn | +1 per turn | Permanent (cumulative) | Turn 2+ only, once per turn at turn start |

## Important Rule: Must Use All Moves

**All of Jafar's moves must be used each turn.** A player cannot move Jafar fewer times than his current MovesPerTurn value. If Jafar runs out of board space (all adjacent tiles occupied or blocked), the move is forfeit or skipped by the engine.

## Examples

### Example 1: Jafar's Move Growth Over Time

```
Jafar starts with MovesPerTurn = 1

Turn 1:
  → OnTurnStart: Turn 1, no increase
  → MovesPerTurn = 1 (must use 1 move)

Turn 2:
  → OnTurnStart: +1 increase
  → MovesPerTurn = 2 (must use 2 moves, if possible)

Turn 3:
  → OnTurnStart: +1 increase
  → MovesPerTurn = 3 (must use 3 moves, if possible)

Turn 4:
  → OnTurnStart: +1 increase
  → MovesPerTurn = 4 (must use 4 moves, if possible)

Turn 5:
  → OnTurnStart: +1 increase
  → MovesPerTurn = 5 (must use 5 moves, if possible)
```

**Total growth:** From 1 to 5 moves over 4 turns

### Example 2: Multi-Move Sequence

```
Setup: Jafar at (2,2), Turn 3 (MovesPerTurn = 3)

Turn 3 MovePhase:
  Player must move Jafar exactly 3 times
  
  Move 1: (2,2) → (3,2) [collects coins on path]
  Move 2: (3,2) → (4,2) [collects coins on path]
  Move 3: (4,2) → (4,3) [collects coins on path]
  
  All 3 moves completed; turn complete
```

### Example 3: Board Constraint

```
Setup: Jafar at (7,7) in corner, Turn 3 (MovesPerTurn = 3)

Turn 3:
  Adjacent tiles: (6,7), (7,6), (6,6) all occupied by other pieces
  
  Jafar cannot move (no free adjacent tiles)
  → Game engine skips the 3 moves (all unusable)
  OR
  → Board state changes such that moves become available
```

## Special Rules

- **Removed Jafar**: If Jafar is removed from board (swapped out, captured), his MovesPerTurn persists. When placed back, he resumes growth
- **Turn 1 exception**: Jafar does **not** grow on turn 1 start; growth begins turn 2
- **No hard cap**: There is currently **no upper limit** on Jafar's MovesPerTurn; product owner guidance pending
- **Must use all moves**: Even if it seems wasteful, Jafar must complete all available moves
- **Permanent**: Increases do not reset between turns

## Interaction with Other Abilities

- **Fairy Godmother**: If FG is adjacent after Jafar moves, Jafar gets +1 additional move **this turn only** (temporary, on top of his permanent MovesPerTurn)
- **Ursula**: If Ursula is adjacent after Jafar moves, Jafar loses 1 move **this turn only** (temporary; minimum 0)
- **Moana**: Similar growth mechanic but affects MaxDistance instead of MovesPerTurn

## Movement Implications

Jafar with increasing MovesPerTurn can:

| Turn | MovesPerTurn | Typical Coins Collectable |
|------|--------------|--------------------------|
| 1 | 1 | 1–5 coins (depends on path) |
| 2 | 2 | 2–10 coins |
| 3 | 3 | 3–15 coins |
| 4 | 4 | 4–20 coins |
| 5 | 5 | 5–25 coins |

(Actual coin collection depends on board layout and opponent placement)

## Related Issues

- Closes #50
- Part of [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md)
- Similar mechanic to [Moana's growth](Moana-Passive-Ability.md)

## Testing

Unit tests cover:
- MovesPerTurn increments at turn 2 start ✓
- Increment is permanent and cumulative ✓
- No increment at turn 1 ✓
- Test file: `PassiveAbilitiesTests.cs`

## Related Pages

- [Passive Abilities Overview](Piece-Movement-Passive-Abilities.md) — All 11 passive abilities
- [Moana Passive Ability](Moana-Passive-Ability.md) — Similar growth mechanic (MaxDistance)
- [Game Rules](Game-Rules.md) — Turn structure and movement rules
- [Multi-Step Mechanics](Multi-Step-Mechanics.md) — How multi-move pieces work
