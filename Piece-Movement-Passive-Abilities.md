# Passive Abilities Overview

> **Last updated:** issue #50 — Piece ability: Passive & turn-based abilities

## Overview

Passive abilities are automatic effects that trigger at specific moments during the game without requiring player input. Unlike on-stop abilities (which trigger when a piece ends movement), passive abilities fire:

- **At turn start** (e.g., Moana grows stronger)
- **At turn end** (e.g., Scrooge generates coins)
- **After a move** (e.g., Flynn leaves coins behind)

This page organizes all 11 passive abilities by category and trigger type. For detailed mechanics on each ability, see the individual ability pages linked below.

## Ability Categories & Quick Reference

### Turn-Start Abilities (Fire at beginning of each turn)

| Ability | Piece | Effect | Special Notes |
|---------|-------|--------|----------------|
| **Growth (MaxDistance)** | Moana | +1 movement range (permanent) | Turn 2+ only; no cap specified |
| **Growth (MovesPerTurn)** | Jafar | +1 extra move per turn (permanent) | Turn 2+ only; no cap specified |
| **Auto-Remove** | Cinderella | Automatically removed from board | Turn 5 start only; frees player slot |

### Turn-End Abilities (Fire at end of move phase)

| Ability | Piece | Effect | Domain Event |
|---------|-------|--------|-----------------|
| **Coin Generation** | Scrooge | +1 coin per Scrooge on board | `ScroogeGainedCoin` |

### Post-Move Abilities (Fire immediately after piece moves)

| Ability | Piece | Trigger | Effect | Domain Event |
|---------|-------|---------|--------|------------------|
| **Coin Trail** | Flynn | After any move | Silver coin left on previous tile | Coin spawn |
| **Coin Conversion** | Merlin | After any move | Converts nearest silver coin (≤2 tiles) to gold | `CoinConverted` |
| **Coin Collection** | Rapunzel | After any move | Collects up to 3 coins from adjacent tiles | Coin collection |
| **Ally Buff** | Fairy Godmother | After any move | +1 move to adjacent allies (this turn only) | `MoveBuffApplied` |
| **Opponent Debuff** | Ursula | After any move | −1 move to adjacent opponents (this turn only) | `MoveDebuffApplied` |
| **Random Coin Buff** | Mike Wazowski | After any move | Buffs random adjacent ally with +1 coin on next collection | `CoinBuffApplied` |

### First-Move Abilities (Fire after piece's first move)

| Ability | Piece | Effect | Domain Event |
|---------|-------|--------|-----------------|
| **Auto-Remove** | Forky | Automatically removed from board | `PieceAutoRemoved` |

## Passive vs. On-Stop Abilities

| Feature | Passive | On-Stop |
|---------|---------|---------|
| **Trigger** | Turn start, turn end, after move | Piece stops moving |
| **Requires player input?** | No — automatic | No — automatic |
| **Scope** | Can affect multiple pieces or board state | Usually affects single piece or immediate surroundings |
| **Examples** | Moana grows, Scrooge gains coins | Ralph destroys fences, Scar removes opponent piece |
| **Wiki Pages** | This page + 11 individual ability pages | [On-Stop Ability pages](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/wiki/Game-Rules#on-stop-abilities) |

## Buffing & Debuffing Mechanics

### Temporary Buffs (This-Turn-Only)

- **Fairy Godmother's move buff**: Applies +1 move to adjacent allies immediately after her move; resets at next turn start
- **Ursula's move debuff**: Applies −1 move to adjacent opponents immediately after her move; resets at next turn start
- **Minimum cap**: Moves cannot go below 0

### Persistent Buffs

- **Mike Wazowski's coin buff**: Applies +1 coin to a random adjacent ally's next coin collection event; persists until used
- **Moana & Jafar stat growth**: Permanent increases to MaxDistance and MovesPerTurn that persist for the rest of the game

## Stat Growth Mechanics (Moana & Jafar)

Both Moana and Jafar gain permanent stat increases as long as they remain on the board:

- **Moana**: MaxDistance increases by 1 each turn (starting turn 2)
- **Jafar**: MovesPerTurn increases by 1 each turn (starting turn 2)

These increases are **cumulative**:
- Turn 1: Starting stats only
- Turn 2: +1 to stat
- Turn 3: +2 total (another +1)
- Turn 4: +3 total (another +1)
- Turn 5: +4 total (another +1)

**No hard cap** is currently enforced; product owner guidance is pending on max stat values.

## Adjacency Rules

Several abilities check for adjacent pieces or coins:

- **Fairy Godmother (ally buff)**: All 8 surrounding tiles (orthogonal + diagonal)
- **Ursula (opponent debuff)**: All 8 surrounding tiles (orthogonal + diagonal)
- **Mike Wazowski (coin buff)**: All 8 surrounding tiles (orthogonal + diagonal); random selection if multiple allies
- **Rapunzel (coin collection)**: Only orthogonally adjacent tiles (up to 4 adjacent tiles); collects up to 3 coins
- **Merlin (coin conversion)**: Within 2-tile range using Chebyshev distance (max of row/column differences)

## Individual Ability Pages

1. [**Scrooge Passive Ability**](Scrooge-Passive-Ability.md) — +1 bonus coin at turn end
2. [**Flynn Passive Ability**](Flynn-Passive-Ability.md) — Leaves silver coin on previous tile
3. [**Moana Passive Ability**](Moana-Passive-Ability.md) — +1 MaxDistance per turn (turn 2+)
4. [**Jafar Passive Ability**](Jafar-Passive-Ability.md) — +1 MovesPerTurn per turn (turn 2+)
5. [**Merlin Passive Ability**](Merlin-Passive-Ability.md) — Converts nearest silver coin to gold
6. [**Rapunzel Passive Ability**](Rapunzel-Passive-Ability.md) — Collects up to 3 adjacent coins
7. [**Cinderella Passive Ability**](Cinderella-Passive-Ability.md) — Auto-removes at turn 5 start
8. [**Forky Passive Ability**](Forky-Passive-Ability.md) — Auto-removes after first move
9. [**Fairy Godmother Passive Ability**](Fairy-Godmother-Passive-Ability.md) — +1 move to adjacent allies (this turn)
10. [**Ursula Passive Ability**](Ursula-Passive-Ability.md) — −1 move to adjacent opponents (this turn)
11. [**Mike Wazowski Passive Ability**](Mike-Wazowski-Passive-Ability.md) — +1 coin buff to random adjacent ally

## Related Pages

- [Game Rules](Game-Rules.md) — Overall game structure and turn sequence
- [Coin Spawning](Coin-Spawning.md) — How coins appear on the board
- [On-Stop Abilities](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/wiki/Game-Rules#on-stop-abilities) — Piece abilities triggered when stopping

## Testing

All passive abilities are covered by unit tests in `PassiveAbilitiesTests.cs`:
- Scrooge coin generation
- Flynn coin trail placement
- Moana/Jafar stat growth
- Merlin coin conversion
- Rapunzel coin collection
- Cinderella auto-removal
- Forky auto-removal
- Fairy Godmother ally buffs
- Ursula opponent debuffs
- Mike Wazowski random coin buffs
