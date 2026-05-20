# Elsa: Ice Patch Ability

> **Last updated:** issue #47 — Elsa ice patches (placed on exit tiles, non-Jump pieces slide one extra)

## Overview

Elsa is a strategic piece that places **ice patches** on every tile she exits during movement (excluding her starting position and final destination). These ice patches act as a movement modifier: when any non-Jump piece lands on an ice patch, it automatically slides one additional tile in the same direction of travel. Ice patches do NOT block movement — they are positioned on tiles and trigger a slide effect when landed on.

Ice patches persist on the board for the entire game and accumulate as Elsa moves. They are never consumed or removed by any mechanic.

## Piece Stats

| Property | Value |
|----------|-------|
| **Name** | Elsa |
| **Movement Type** | Orthogonal (up, down, left, right) |
| **Max Distance** | 4 tiles per move |
| **Entry Point Type** | Border (can be placed on edge tiles when entering) |
| **Moves Per Turn** | 1 |
| **Availability** | Turn 2+ (after initial round) |
| **Special Ability** | Places ice patches on exit tiles during movement |

## Ice Patch Rules

### Placement

When Elsa **completes a move**, ice patches are automatically placed on all **intermediate tiles** she passed through:

- ✅ Placed on: All tiles Elsa stepped through (excluding her starting position and final destination)
- ❌ NOT placed on: Starting position (where the move began)
- ❌ NOT placed on: Final destination (where the move ended)

**Example:**
```
Board state before Elsa's move:
  0 1 2 3 4 5 6 7
0 E . . . . . . .   E = Elsa at (0,0)
1 . . . . . . . .
2 . . . . . . . .
3 . . . . . . . .
...

Elsa's move: (0,0) → (0,4) [4-step move east]
Path taken: (0,0) → (0,1) → (0,2) → (0,3) → (0,4)

Ice patches placed at: (0,1), (0,2), (0,3)
NOT placed at: (0,0) [start], (0,4) [end]

Board state after Elsa's move:
  0 1 2 3 4 5 6 7
0 . I I I E . . .   E = Elsa at (0,4), I = Ice patches
1 . . . . . . . .
2 . . . . . . . .
3 . . . . . . . .
...
```

### Persistence

- Ice patches **remain on the board for the entire game**
- They are **not consumed** when pieces slide over them
- Multiple pieces can slide on the same ice patch repeatedly
- Ice patches are **never removed** by any mechanic (including Elsa moving again)
- Ice patches accumulate as Elsa makes more moves

### Effects on Other Pieces

When a **non-Jump piece lands on an ice patch** during movement, the following happens **automatically**:

1. Piece **immediately slides 1 extra tile** in the same direction it was traveling
2. If the slide target is blocked (obstacle, piece, board edge), piece **stops at the ice patch** (no slide)
3. Coins at the slide destination are collected (if any)
4. The slide direction is calculated from the previous tile (before landing on ice)

**Important:** The slide is automatic and costs **no additional move action**.

**Effect by Piece Type:**

| Piece Type | Ice Effect | Slide Behavior |
|------------|-----------|---|
| **Orthogonal** (Mickey, Stitch, Ralph) | ✅ Slides | Automatic 1-tile slide in movement direction |
| **Diagonal** (Minnie) | ✅ Slides | Automatic 1-tile slide in movement direction |
| **AnyDirection** (Donald, Scrooge) | ✅ Slides | Automatic 1-tile slide in movement direction |
| **Ethereal** (Fairy Godmother, Ursula, Merlin) | ✅ Slides per-step | Slides occur after each ethereal step; continues ethereal sequence from slide position |
| **Charge** (Pumbaa, WALL•E) | ✅ Slides after charge | Charge completes first, then slide occurs if final position is on ice; slide may extend beyond charge distance |
| **Jump** (Goofy, Nala, Simba, etc.) | ❌ Unaffected | No slide occurs; piece lands and stays at destination |

### Slide Blocking Rules

A slide is **blocked** (piece stays at ice patch) if:

1. **Board edge:** Slide target would go out of bounds (row/col < 0 or ≥ 8)
2. **Obstacle blocking:** Fence on the edge between ice position and slide target
3. **Piece occupant:** Another piece already at the slide target
4. **Blocked by obstacle coverage:** Rock or Lake covers the slide target

**Example: Slide blocked by board edge**
```
Ice at (0,7) [far east edge]
Non-Jump piece lands on ice at (0,7)
Slide target would be (0,8) [out of bounds]
Result: Piece stays at (0,7) [blocked by edge]
```

**Example: Slide blocked by another piece**
```
Opponent piece at (3,3)
Non-Jump piece lands on ice at (3,2)
Slide direction: east (from (3,1) → (3,2))
Slide target would be (3,3) [occupied]
Result: Piece stays at (3,2) [blocked by piece]
```

**Example: Slide blocked by fence**
```
Fence on the edge between (4,0) and (4,1)
Non-Jump piece lands on ice at (4,0)
Slide direction: east (from (3,0) → (4,0))
Slide target would be (4,1) [blocked by fence]
Result: Piece stays at (4,0) [blocked by fence]
```

## Movement Examples

### Example 1: Elsa Places Ice, Mickey Slides

```
Turn 1: Elsa's move
─────────────────
Starting position: (0,0)
Move: (0,0) → (0,4) [4-step orthogonal east]
Path: (0,0) → (0,1) → (0,2) → (0,3) → (0,4)
Ice placed at: (0,1), (0,2), (0,3)

Board after Elsa's move:
  0 1 2 3 4 5 6 7
0 . I I I E . . .   E = Elsa, I = Ice
1 . . . . . . . .
...

Turn 2: Mickey's move
─────────────────
Starting position: (5,0)
Move: (5,0) → (5,4) [4-step orthogonal east]
Path: (5,0) → (5,1) → (5,2) → (5,3) → (5,4)
No ice on Mickey's path — slides don't occur

Board after Mickey's move:
  0 1 2 3 4 5 6 7
0 . I I I E . . .   E = Elsa, I = Ice, M = Mickey
1 . . . . . . . .
2 . . . . . . . .
3 . . . . . . . .
4 . . . . . . . .
5 . . . . M . . .
...

Turn 3: Opponent moves Stitch
─────────────────
Starting position: (1,0)
Move: (1,0) → (1,4) [4-step orthogonal east]
Path: (1,0) → (1,1) [no ice] → (1,2) [no ice] → (1,3) [no ice] → (1,4)
No ice on path — no slides

But what if opponent moves east along row 0?

Alternative: Opponent moves Stitch from (2,0) → (2,3)
Path: (2,0) → (2,1) → (2,2) → (2,3)
No ice (row 2), so no slides.

Better alternative: Opponent moves a piece along row 0 where ice is!

Turn 4: Opponent's piece moves along row 0
─────────────────
Starting position: (2,0)
Move: (2,0) → (0,0) [moving north to (0,0) — but actually needs to be orthogonal moves]

Let's say opponent moves a piece north from (1,5) → (1,2):
Starting: (1,5)
Path: (1,5) → (1,4) → (1,3) → (1,2)
No ice on row 1, so no slides

The correct scenario: Move a piece to land ON ice
─────────────────
Let's say there's a piece at (0,6) and it moves west to (0,2):
Starting: (0,6)
Path: (0,6) → (0,5) → (0,4) → (0,3) → (0,2)

At (0,3): Piece lands on ice! 
  Previous position: (0,4)
  Direction: west (from (0,4) → (0,3))
  Slide target: (0,2) [one tile further west]
  
But wait — the piece was also moving to (0,2), so this needs clarification.

Let me restart with a clearer example:
─────────────────

After Elsa places ice at (0,1), (0,2), (0,3):

Opponent piece starts at (0,7) and moves west 3 steps to (0,4):
Path: (0,7) → (0,6) → (0,5) → (0,4)
No ice encountered, so no slides.

Opponent piece starts at (0,5) and moves west 3 steps:
Attempted path: (0,5) → (0,4) → (0,3) [LANDS ON ICE!]

Landing on ice at (0,3):
  Previous position: (0,4)
  Direction: west (from (0,4) → (0,3))
  Slide target: (0,2) [one tile further west]
  Check if (0,2) is passable: YES
  Check if (0,2) is occupied: NO
  Slide occurs: Piece moves to (0,2)

Piece ends at (0,2) instead of (0,3)!
```

### Example 2: Ethereal Piece Slides on Ice

```
Initial board:
  0 1 2 3 4 5 6 7
0 . . . . . . . .
1 . . R . . . . .   R = Rock at (1,2)
2 . . . . . . . .
3 . . . . . . . .
4 . . . . . . . .
5 . . . . . . . .
6 . . . . . . . .
7 . . . . . . . .

Elsa moves (0,0) → (1,0) and places ice at intermediate positions (but this is only 1 step, so no ice).
Let's say Elsa moved (0,0) → (0,2) and placed ice at (0,1).

Fairy Godmother (Ethereal, AnyDirection, MaxDistance 2) starts at (2,0):
Move: (2,0) → (0,0) [2-step diagonal northwest]

Step 1: (2,0) → (1,1) [diagonal northeast, passes through]
  No ice at (1,1)

Step 2: (1,1) → (0,0) [diagonal northwest, lands on free tile]
  No ice at (0,0)

Alternative move: Fairy Godmother starts at (1,3) and moves northwest 2 steps:
Step 1: (1,3) → (0,2) [diagonal northwest]
  No ice at (0,2)
  
Actually, let me set up ice correctly:

Elsa moves (1,5) → (1,3) [2-step orthogonal west]
Ice placed at: (1,4)

Fairy Godmother starts at (2,5) and moves diagonally northwest 2 steps:
Step 1: (2,5) → (1,4) [LANDS ON ICE!]
  Previous position: (2,5)
  Direction: northwest (row−1, col−1)
  Slide target: (0,3) [one more northwest]
  Check if (0,3) is passable: YES
  Check if (0,3) is occupied: NO
  Slide occurs: Piece moves to (0,3)
  
Current position is now (0,3)

Step 2: Ethereal continues from (0,3) for one more step
  Destination: (−1,2) [would be out of bounds]
  
So the move ends. Final position: (0,3)
```

### Example 3: Jump Piece Unaffected

```
Initial board:
  0 1 2 3 4 5 6 7
0 . I I I . . . .   I = Ice patches
1 . . . . . . . .
2 . . . . . . . .
3 . G . . . . . .   G = Goofy (Jump) at (3,1)
...

Elsa placed ice at (0,1), (0,2), (0,3) during a previous move.

Goofy moves: (3,1) → (0,1) [Jump move, 3 tiles north]
  Landing position: (0,1)
  Ice present at (0,1)? YES
  Is Goofy a Jump piece? YES
  Result: Goofy lands at (0,1) — no slide occurs
  
Goofy stays at (0,1), immune to the ice patch.
```

## Coin Collection During Slides

When a piece slides due to ice, **coins at the slide destination are collected**:

```
Board state:
  0 1 2 3 4 5 6 7
0 . I C . . . . .   I = Ice, C = Coin, E = Elsa
1 . . . . . . . .

Elsa placed ice at (0,1).
There's a coin at (0,2).

Piece at (0,3) moves west to (0,1):
Path: (0,3) → (0,2) → (0,1)

Step 1: Lands on (0,2) [not ice]
  Collects coin at (0,2)
  
Step 2: Continues west to (0,1) [lands on ice]
  Previous position: (0,2)
  Direction: west (col−1)
  Slide target: (0,0) [one tile further west]
  Slide occurs: Piece moves to (0,0)
  No coin at (0,0)

Result: Piece at (0,0), coin at (0,2) collected
```

## API Contract: Board State with Ice Patches

When you query the board state or make a move, the response includes all current ice patches:

### Request: Submit a Move

```json
POST /api/games/{gameId}/move

{
  "gameId": "550e8400-e29b-41d4-a716-446655440000",
  "pieceId": "550e8400-e29b-41d4-a716-446655440001",
  "segment": {
    "from": { "row": 2, "col": 3 },
    "to": { "row": 2, "col": 5 },
    "movementType": "Orthogonal"
  }
}
```

### Response: Board State with Ice Patches

```json
{
  "turn": 5,
  "phase": "Move",
  "yourScore": 12,
  "opponentScore": 8,
  "board": {
    "tiles": [
      // Standard 8x8 board tiles
      // Each tile can contain: Coin, Piece, or be empty
    ],
    "icePatches": [
      { "row": 0, "col": 1 },
      { "row": 0, "col": 2 },
      { "row": 0, "col": 3 },
      { "row": 2, "col": 1 },
      { "row": 2, "col": 2 }
    ]
  },
  "yourPieces": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440001",
      "name": "Elsa",
      "position": { "row": 2, "col": 5 },
      "movementType": "Orthogonal",
      "maxDistance": 4
    },
    // ... other pieces
  ],
  "opponentPieces": [ /* similar structure */ ]
}
```

**Key points:**
- `icePatches` array lists every position currently covered by ice
- Ice is included in **every** board state response (not just after Elsa moves)
- Use this array to plan moves and predict slide effects

## Strategy Guide for Bot Developers

### Offensive Strategies (Using Elsa)

1. **Block High-Traffic Routes**
   - Move Elsa through frequently-used paths to place ice
   - Force opponents into difficult route decisions
   - Example: Place ice along the center row to disrupt midfield traffic

2. **Create Barriers**
   - Place multiple ice patches in a line to force opponents around obstacles
   - Combine ice with board obstacles (rocks, lakes, fences) to create dead ends

3. **Disrupt Coin Collection**
   - Place ice near coin spawn zones to force opponent pieces past coins
   - Since slides carry pieces beyond their intended target, opponents may overshoot coin tiles

4. **Charge Termination**
   - Place ice in paths where Charge pieces frequent
   - A slide after charge may terminate the Charge early if blocked by another piece or obstacle

### Defensive Strategies (Countering Elsa)

1. **Use Jump Pieces**
   - Jump pieces are completely immune to ice patches
   - They ignore all ice effects and land exactly where intended

2. **Plan Around Ice**
   - Query the `icePatches` array in every board state
   - Calculate slide paths before submitting moves
   - Avoid routes that would slide you into traps

3. **Use Ethereal Pieces**
   - While Ethereal pieces **do** slide on ice, they retain their pass-through ability
   - This can be advantageous — use Ethereal pieces to reach tiles behind obstacles while sliding

## Known Interactions

- ✅ **Elsa + Jump:** Jump pieces ignore ice completely — they always land at their destination
- ✅ **Elsa + Ethereal:** Ethereal pieces slide on ice but retain their pass-through ability during the ethereal sequence
- ✅ **Elsa + Charge:** Charge slides after resolution completes; if the slide lands on another piece, Charge terminates early
- ✅ **Elsa + Multi-Move:** Multi-move pieces (e.g., Anna with 3 orthogonal moves) slide for free — the slide doesn't consume a move
- ✅ **Elsa's own pieces:** Elsa's ice patches affect all pieces on the board, including other pieces controlled by the same player
- ✅ **Multiple slides:** A piece lands on ice once and slides once; **no cascading** (piece doesn't slide again if landing on another ice patch)

## FAQ

**Q: Can Elsa slide on her own ice patches?**  
A: Yes! Elsa is affected by her own ice patches just like any other piece. Her ice patches apply to all pieces on the board, including pieces owned by the same player.

**Q: Do ice patches disappear?**  
A: No. Ice patches persist for the entire game and are never removed or consumed. They accumulate as Elsa makes more moves.

**Q: What happens if a piece slides onto another ice patch?**  
A: The piece slides once (onto the first patch) and stops. There is no cascading — landing on ice triggers one slide, regardless of whether the slide destination also has ice.

**Q: Can ice patches block movement like obstacles?**  
A: No! Ice patches are not obstacles. Pieces can move onto them freely. They only trigger a slide effect after landing.

**Q: If a Charge piece slides after charge, can it slide beyond its MaxDistance?**  
A: Yes! The charge slides in its chosen direction until blocked, then the ice slide (if any) happens after. The final position may be farther than the original MaxDistance would allow.

**Q: Does a slide consume a move action for multi-move pieces?**  
A: No! The slide is automatic and free. Multi-move pieces retain their full move count after sliding. Example: Anna with 3 orthogonal moves per turn slides for free and still has 3 moves.

**Q: What if a piece slides off the board edge?**  
A: The piece stops at the edge tile (the ice patch tile). It cannot slide beyond the board.

**Q: Does a slide trigger coin collection?**  
A: Yes! Coins at the slide destination are collected.

**Q: Can Elsa place ice on the same tile twice?**  
A: The `Board.PlaceIcePatch()` method uses a `HashSet`, so adding the same position twice has no effect — it's idempotent. The tile is just marked as having ice once.

## Related Pages

- [Movement Types](Movement-Types) — Overview of all movement types, including ice patch effects
- [Pieces](Pieces) — Piece entity model and properties
- [Game Rules](Game-Rules) — Movement validation, coin collection, turn flow
- [Ice Patch Mechanics (Technical)](Ice-Patch-Mechanics) — Implementation details for code reviewers and maintainers
