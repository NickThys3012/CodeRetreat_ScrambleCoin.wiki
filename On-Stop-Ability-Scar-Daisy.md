# On-Stop Ability — Scar & Daisy (Thieves)

> **Last updated:** issue #49 — Piece ability: On-stop abilities

## Overview

Two Jump pieces have special abilities that trigger **during their Jump movement**, not after it completes:
- **Scar** — Lands on opponent piece to remove it from the board
- **Daisy** — Lands on any piece to swap positions and steal 1 coin (if opponent)

These are **landing abilities**, resolved as part of the Jump itself, not post-move.

---

## Scar: The Piece Remover

### Piece Identity

- **Name:** Scar
- **Character:** Disney's Scar (from *The Lion King*)
- **Movement Type:** Jump (teleport to destination)
- **Max Distance:** 4 tiles (Chebyshev distance)
- **Entry Point:** Corners (corner tiles only)
- **Moves Per Turn:** 1 (single move)
- **Turn availability:** Turn 3+ (late-game piece)
- **Unlock Rank:** 450

### Ability: Remove Opponent Piece on Landing

**What it does:** When Scar jumps to a destination tile and that tile is occupied by an **opponent piece**, Scar immediately removes (captures) that opponent piece from the board. Scar occupies the now-vacated tile.

**When it triggers:** During Scar's Jump resolution, **after destination is calculated** but **before Scar lands**. If an opponent piece is present, it is removed.

**Special behaviors:**
- **Landing on opponent:** Opponent is removed, Scar occupies the tile
- **Landing on ally:** Move is invalid; the move is rejected (cannot land on allies)
- **Landing on empty tile:** Normal Jump; Scar lands, no removal

### Mechanics: Scar Jump Validation

Before Scar lands on destination:
1. **Destination calculated** — must be within 4 tiles (Chebyshev distance)
2. **Check destination tile:**
   - **If occupied by opponent** → **Remove opponent** (raise `PieceRemoved` event), Scar lands
   - **If occupied by ally** → **INVALID** (move rejected; Scar cannot land on allies)
   - **If empty** → **Normal landing** (no removal)

Key difference from standard Jump:
- Standard Jump pieces cannot land on occupied tiles
- Scar **can land on opponent tiles** (special privilege)
- Scar **cannot land on ally tiles** (standard restriction)

### Examples: Scar's Removal

```
Example 1: Scar jumps onto opponent piece

Before:
  . . . . .
  . . . . .
  . S . O .   (S = Scar at (2,1), O = opponent at (2,3))
  . . . . .

Scar jumps to (2,3) where opponent is:

During Jump resolution:
1. Destination (2,3) calculated: within 4 tiles ✓
2. Destination occupied by opponent? ✓ YES
3. Remove opponent piece from board
4. Scar lands at (2,3)
5. Raise PieceRemoved event

After:
  . . . . .
  . . . . .
  . . . S .   (Scar at (2,3), opponent removed)
  . . . . .

Domain events:
  - PieceRemoved (opponent piece removed by Scar)
  - PieceMoved (Scar moved from (2,1) to (2,3))
```

```
Example 2: Scar jumps to empty tile (no removal)

Before:
  . . . . .
  . . . . .
  . S . . .   (S = Scar, empty destination)
  . . . . .

Scar jumps to (2,4):

During Jump resolution:
1. Destination (2,4) calculated: within 4 tiles ✓
2. Destination occupied? ✗ NO
3. Normal landing

After:
  . . . . .
  . . . . .
  . . . . S   (Scar at (2,4), no removal)
  . . . . .

Domain events:
  - PieceMoved (Scar moved to (2,4))
```

```
Example 3: Scar attempts to land on ally (INVALID)

Before:
  . . . . .
  . . . . .
  . S . A .   (S = Scar, A = ally piece)
  . . . . .

Scar attempts to jump to (2,3) where ally is:

During Jump validation:
1. Destination (2,3) calculated: within 4 tiles ✓
2. Destination occupied by ally? ✓ YES
3. Move REJECTED (Scar cannot land on allies)

After: (unchanged)
  . . . . .
  . . . . .
  . S . A .   (move rejected, no piece removed)

Domain events: NONE (move did not occur)

Result: Player must choose different destination
```

### Variants & Edge Cases

| Scenario | Behavior | Result |
|----------|----------|--------|
| Jump to opponent piece | Remove opponent, Scar lands | `PieceRemoved` + `PieceMoved` events |
| Jump to ally piece | Move rejected | No events, move fails |
| Jump to empty tile | Normal landing | `PieceMoved` event |
| Jump to tile with multiple fences | Fences do NOT block Jump | Scar lands normally (Jump ignores obstacles) |
| Jump off board | Move rejected | Move validation fails before ability |

---

## Daisy: The Position Swapper & Coin Thief

### Piece Identity

- **Name:** Daisy
- **Character:** Disney's Daisy Duck
- **Movement Type:** Jump (teleport to destination)
- **Max Distance:** 3 tiles (Chebyshev distance)
- **Entry Point:** Anywhere (any free tile on board)
- **Moves Per Turn:** 1 (single move)
- **Turn availability:** Turn 2+ (mid-game piece)
- **Unlock Rank:** 201

### Ability: Swap Positions & Steal Coin (If Opponent)

**What it does:** When Daisy jumps to a destination tile and that tile is occupied by a **piece (ally or opponent)**, Daisy **swaps positions** with that piece. If the target piece is an opponent's, Daisy also **steals 1 coin** from the opponent.

**When it triggers:** During Daisy's Jump resolution, **after destination is calculated**. If any piece is present (ally or opponent), a swap occurs.

**Swap mechanics:**
- Daisy moves to the destination tile
- The target piece moves to Daisy's original tile
- **Coin stealing** happens only with opponents (not allies)

### Mechanics: Daisy Swap & Steal

Before Daisy lands on destination:
1. **Destination calculated** — must be within 3 tiles (Chebyshev distance)
2. **Check destination tile:**
   - **If occupied by opponent:** Swap positions, steal 1 coin (raise `CoinStolen` event), raise `PieceMoved` for both pieces
   - **If occupied by ally:** Swap positions normally (no coin steal)
   - **If empty:** Normal landing (no swap)
3. **Swap is valid** if both tiles are on the board and within bounds

### Examples: Daisy Swaps & Steals

```
Example 1: Daisy lands on opponent and swaps

Before:
  Daisy at (2,1), Daisy's score: 5 coins
  Opponent at (3,2), Opponent's score: 8 coins

  . . . . .
  . D . . .   (D = Daisy at (2,1))
  . . O . .   (O = opponent at (3,2))
  . . . . .

Daisy jumps to (3,2) where opponent is:

During Jump resolution:
1. Destination (3,2) calculated: within 3 tiles ✓
2. Destination occupied by opponent? ✓ YES
3. Swap positions:
   - Daisy moves to (3,2)
   - Opponent moves to (2,1)
4. Steal 1 coin from opponent:
   - Opponent's score: 8 → 7
   - Daisy's score: 5 → 6

After:
  . . . . .
  . O . . .   (opponent now at (2,1))
  . . D . .   (Daisy now at (3,2))
  . . . . .

Domain events:
  - PieceMoved (Daisy from (2,1) to (3,2))
  - PieceMoved (Opponent from (3,2) to (2,1))
  - CoinStolen (1 coin from opponent to Daisy)
```

```
Example 2: Daisy lands on ally and swaps (no coin steal)

Before:
  Daisy at (2,1), Daisy's score: 5 coins
  Ally at (3,2), Ally's score: 7 coins

  . . . . .
  . D . . .   (D = Daisy)
  . . A . .   (A = ally)
  . . . . .

Daisy jumps to (3,2) where ally is:

During Jump resolution:
1. Destination (3,2) calculated: within 3 tiles ✓
2. Destination occupied by ally? ✓ YES
3. Swap positions:
   - Daisy moves to (3,2)
   - Ally moves to (2,1)
4. Steal coin? NO (ally, not opponent)

After:
  . . . . .
  . A . . .   (ally at (2,1))
  . . D . .   (Daisy at (3,2))
  . . . . .

Domain events:
  - PieceMoved (Daisy from (2,1) to (3,2))
  - PieceMoved (Ally from (3,2) to (2,1))
  - NO CoinStolen event (ally not opponent)

Note: Scores unchanged (no coin transfer)
```

```
Example 3: Daisy lands on empty tile (no swap)

Before:
  Daisy at (2,1)

  . . . . .
  . D . . .   (D = Daisy)
  . . . . .
  . . . . .

Daisy jumps to (2,3) empty tile:

During Jump resolution:
1. Destination (2,3) calculated: within 3 tiles ✓
2. Destination occupied? ✗ NO
3. Normal landing (no swap)

After:
  . . . . .
  . . . D .   (Daisy at (2,3))
  . . . . .
  . . . . .

Domain events:
  - PieceMoved (Daisy moved to (2,3))
```

```
Example 4: Daisy attempts swap with blocked destination (INVALID)

Before:
  Daisy at (2,1), Rock at (3,2)

  . . . . .
  . D . . .
  . . R . .   (R = rock)
  . . . . .

Daisy attempts to jump to (3,2) where rock is:

During Jump resolution:
1. Destination (3,2) calculated: within 3 tiles ✓
2. Destination has rock (obstacle): Jump blocked! ✗
3. Move REJECTED (Jump cannot land on obstacles)

After: (unchanged)

Domain events: NONE (move rejected)

Note: Daisy can only swap with PIECES, not obstacles!
```

### Variants & Edge Cases

| Scenario | Behavior | Result |
|----------|----------|--------|
| Jump to opponent piece | Swap + steal 1 coin | `PieceMoved` × 2 + `CoinStolen` event |
| Jump to ally piece | Swap only | `PieceMoved` × 2 (no coin event) |
| Jump to empty tile | Normal landing | `PieceMoved` event |
| Jump to rock/lake/fence | Move rejected | Move validation fails before ability |
| Opponent has 0 coins | Swap happens but no coin available to steal | Steal fails silently (score stays same) |
| Jump to tile at board edge | Swap works if destination in bounds | Normal swap (edge tiles are valid) |

### Coin Stealing Details

The coin stealing mechanic:
- **Source:** Opponent's score (decremented by 1)
- **Destination:** Daisy's owner score (incremented by 1)
- **Only if:** Target is opponent (not ally)
- **Only if:** Opponent has at least 1 coin available
- **Event:** `CoinStolen` raised with amount = 1

---

## Comparison: Scar vs. Daisy

| Aspect | Scar | Daisy |
|--------|------|-------|
| **Movement** | Jump (4 tiles) | Jump (3 tiles) |
| **Entry Point** | Corners | Anywhere |
| **Unlock Rank** | 450 | 201 |
| **Turn Availability** | Turn 3+ | Turn 2+ |
| **Landing on Opponent** | Removes opponent | Swaps positions + steals coin |
| **Landing on Ally** | Move rejected | Swaps positions (no coin) |
| **Landing on Empty** | Normal landing | Normal landing |
| **Board Repositioning** | Offensive (removes threat) | Defensive/Offensive (moves threat away) |
| **Coin Impact** | None | Steals coins from opponents |

---

## Jump Movement Details

Both Scar and Daisy use **Jump movement**:
- **Teleports** directly to destination (ignores obstacles)
- **Chebyshev distance** — max of |Δrow|, |Δcol|
- **Collects coins** only at destination tile (not along path)
- **Cannot land on rocks/lakes/fences** (obstacles block destination)
- **Cannot land on pieces** (standard Jump rule, with exceptions for Scar/Daisy abilities)

For detailed Jump mechanics, see [Movement Types](Movement-Types) and [Game Rules](Game-Rules).

---

## Public API Reference

### Scar & Daisy Creation

```csharp
// Create Scar
var scar = PieceFactory.Create("Scar", playerId);

// Create Daisy
var daisy = PieceFactory.Create("Daisy", playerId);

// Properties
Console.WriteLine(scar.Name);              // "Scar"
Console.WriteLine(scar.MovementType);      // MovementType.Jump
Console.WriteLine(scar.MaxDistance);       // 4
Console.WriteLine(scar.EntryPointType);    // EntryPointType.Corners

Console.WriteLine(daisy.Name);             // "Daisy"
Console.WriteLine(daisy.MovementType);     // MovementType.Jump
Console.WriteLine(daisy.MaxDistance);      // 3
Console.WriteLine(daisy.EntryPointType);   // EntryPointType.Anywhere
```

### Ability Execution (Internal)

```csharp
// Scar ability (internal to Game.MovePiece)
public Position ApplyScarAbility(Position destination, Guid scarPlayerId)
{
    var destinationTile = Board.GetTile(destination);
    var targetPiece = destinationTile.AsPiece;

    if (targetPiece is not null && targetPiece.PlayerId != scarPlayerId)
    {
        // Opponent piece - remove it
        destinationTile.ClearOccupant();
        targetPiece.RemoveFromBoard();
        _domainEvents.Add(new PieceRemoved(
            Id, TurnNumber, targetPiece.Id,
            Guid.Empty, // scarPieceId would be passed separately
            destination, DateTimeOffset.UtcNow));
    }
    return destination;
}

// Daisy ability (internal to Game.MovePiece)
public Position ApplyDaisyAbility(Position daisyPosition, Position destination, Guid daisyPlayerId)
{
    var destinationTile = Board.GetTile(destination);
    var targetPiece = destinationTile.AsPiece;

    if (targetPiece is not null)
    {
        // Swap positions
        var daisyTile = Board.GetTile(daisyPosition);
        daisyTile.ClearOccupant();
        destinationTile.ClearOccupant();

        daisyTile.SetOccupant(targetPiece);
        targetPiece.PlaceAt(daisyPosition);
        destinationTile.SetOccupant(null); // Will be set to Daisy by caller

        // If opponent, steal 1 coin
        if (targetPiece.PlayerId != daisyPlayerId)
        {
            var opponentId = targetPiece.PlayerId;
            var daisyOwner = daisyPlayerId;

            if (_scores.TryGetValue(opponentId, out var currentScore) && currentScore > 0)
            {
                _scores[opponentId] -= 1;
                _scores[daisyOwner] += 1;
                _domainEvents.Add(new CoinStolen(
                    Id, TurnNumber, opponentId, daisyOwner,
                    Guid.Empty, // Daisy's piece ID
                    1, DateTimeOffset.UtcNow));
            }
        }
    }
    return destination;
}
```

---

## Invariants & Rules

**Scar:**
- Scar can **only land on opponent pieces** — landing on allies is invalid (move rejected)
- When landing on opponent: piece is immediately removed from board
- Scar then occupies the now-vacated tile
- Scar **cannot land on obstacles** (Jump still blocked by rocks/lakes/fences)
- Removal is **mandatory** if opponent piece present

**Daisy:**
- Daisy can **land on any piece** (ally or opponent)
- When landing on piece: positions swap
- Coin stealing **only happens with opponents** (not allies)
- Daisy cannot steal more than the opponent has (limited by score)
- Daisy **cannot land on obstacles** (Jump still blocked by rocks/lakes/fences)
- Swap is **mandatory** if piece present

---

## Domain Events

**Scar events:**
- `PieceRemoved` — When opponent piece is removed
  - Parameters: `(GameId, TurnNumber, RemovedPieceId, ScarPieceId, Position, Timestamp)`
- `PieceMoved` — When Scar lands
  - Parameters: `(GameId, TurnNumber, ScarPlayerId, ScarPieceId, From, To, Path, Timestamp)`

**Daisy events:**
- `PieceMoved` — For each piece moved (Daisy + swapped piece)
  - Parameters: `(GameId, TurnNumber, PlayerId, PieceId, From, To, Path, Timestamp)`
- `CoinStolen` — When opponent coin is stolen
  - Parameters: `(GameId, TurnNumber, OpponentId, DaisyOwnerId, DaisyPieceId, Amount, Timestamp)`

---

## Test Coverage

### Unit Tests (`OnStopAbilitiesTests.cs`)

**Scar:**
1. Remove opponent piece — Opponent landing removed, Scar lands
2. Reject ally landing — Move invalid, rejected before landing
3. Empty tile landing — Normal Jump, no removal
4. Event accuracy — Correct PieceRemoved event raised

**Daisy:**
1. Swap with opponent + steal — Positions swapped, coin stolen
2. Swap with ally (no steal) — Positions swapped, no coin transfer
3. Empty tile landing — Normal Jump, no swap
4. Blocked destination — Landing on obstacle, move rejected
5. Coin stealing edge cases — Opponent with 0 coins, limit checks

### Integration Tests (`OnStopAbilitiesIntegrationTests.cs`)

1. Scar removes opponent mid-game
2. Daisy swaps and steals coins
3. Score tracking with coin stealing
4. Multiple turns with repeated abilities

---

## Strategic Implications

**Scar:**
- **Offensive capstone** — only available Turn 3+, removes opponent threats
- **High rank** (450) — late-game reward for reaching high ranking

**Daisy:**
- **Earlier availability** (Turn 2+, Rank 201) — mid-game advantage
- **Versatile** — both defensive (move threat) and offensive (steal coins)
- **Flexible entry** — can place anywhere (Anywhere entry point)

---

## Related Pages

- [Piece Movement — On-Stop Abilities](Piece-Movement-On-Stop-Abilities) — Overview of all 8 on-stop ability pieces
- [On-Stop Ability — Push Pieces](On-Stop-Ability-PushPieces) — Pushers (WALL•E, Sulley, Rafiki)
- [On-Stop Ability — Ralph](On-Stop-Ability-Ralph) — Destroyer: rocks + fences
- [On-Stop Ability — Pumbaa](On-Stop-Ability-Pumbaa) — Destroyer: fences only
- [On-Stop Ability — Stitch](On-Stop-Ability-Stitch) — Path destroyer
- [Movement Types](Movement-Types) — Jump movement reference
- [Game Rules](Game-Rules) — Movement validation and turn sequence
