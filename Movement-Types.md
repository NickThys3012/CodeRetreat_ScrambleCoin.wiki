# Movement Types Reference

> **Last updated:** issue #44, #47, #48, #49 — Jump movement (teleport to destination) · Elsa ice patches · Multi-step movement sequences · On-stop abilities

## Overview

A piece's `MovementType` determines the **directions** it may move and whether it moves step-by-step or by teleporting. All movement types (except Jump) move one tile at a time from the current position; pieces collect coins at every tile they pass through (or land on). Jump pieces, by contrast, teleport directly to their destination and collect coins only at the destination.

For multi-step pieces (e.g., Cogsworth, Remy), each segment has its own movement type constraint via `Piece.SegmentMovementTypes` and per-segment distance via `Piece.SegmentMaxDistances`. See [Piece Movement Multi-Step](Piece-Movement-Multi-Step) for details.

This page is a quick reference for all movement types. For detailed rules about how movement works within the game engine, see [Game Rules](Game-Rules).

---

## Movement Types Table

| Type | Behavior | Segment Model | Distance Calculation | Coin Collection | Example Pieces |
|------|----------|---------------|----------------------|-----------------|-----------------|
| **Orthogonal** | Step up, down, left, or right (cardinal directions) | List of orthogonal steps | Number of steps ≤ MaxDistance | Every step | Mickey (3), Stitch (3), Ralph (3), Oswald (varies) |
| **Diagonal** | Step diagonally in 4 diagonal directions | List of diagonal steps | Number of steps ≤ MaxDistance | Every step | Minnie (3), Remy (2×2), Kristoff (1×3) |
| **AnyDirection** | Step in any of 8 directions | List of any-direction steps | Number of steps ≤ MaxDistance | Every step | Donald (3), Scrooge (2), Cogsworth (1, then Orth 2), Lumiere (1, then Diag 2), Olaf (1×2) |
| **Ethereal** | Pass through obstacles/pieces on intermediate tiles; must end on a free tile | List of any-direction steps | Number of steps ≤ MaxDistance | Every step (intermediate + destination) | Fairy Godmother (2), Ursula (2), Merlin (2) |
| **Charge** | Slide in chosen direction until blocked by obstacle, fence, piece, or board edge | Single adjacent position (direction tile) | Automatic; determined by first blockage | Every step along slide | Pumbaa, WALL•E |
| **Jump** | Teleport directly to destination in given direction | Single destination position | Chebyshev distance ≤ MaxDistance | Destination only | Goofy (Any 3), Nala (Diag 2×2), Simba (Orth 2×2), EVE (Any 8), Daisy (Any 3), Scar (Any 4), Rafiki (Any 4) |
| **Ice Patches** (Elsa ability) | Non-Jump pieces slide 1 extra tile when landing on ice; Jump pieces unaffected | N/A | N/A | Sliding costs no move | Elsa (Orthogonal 4) — creates ice; all pieces interact with ice |

---

## Detailed Reference

### Orthogonal

**Direction constraints:** Piece may only move horizontally (left/right) or vertically (up/down). Each step must be **adjacent** in one of the four cardinal directions.

**Distance calculation:** Number of steps in the segment. If `MaxDistance = 3`, the piece may move up to 3 orthogonal steps in one segment.

**Validation:** Each step must be:
- Orthogonally adjacent to the previous position (distance = 1)
- Passable (no obstacle blocking it; no piece occupying the destination)

**Coin collection:** Collected at every step along the path.

**Examples:**
- Mickey Mouse: Orthogonal, MaxDistance = 3, MovesPerTurn = 1
- Stitch: Orthogonal, MaxDistance = 3, MovesPerTurn = 1
- Ralph: Orthogonal, MaxDistance = 3, MovesPerTurn = 1
- Anna (Segment 1-3): Orthogonal, MaxDistance = 1, MovesPerTurn = 3

---

### Diagonal

**Direction constraints:** Piece may only move diagonally. Each step must be **adjacent** in one of the four diagonal directions (northwest, northeast, southwest, southeast).

**Distance calculation:** Number of steps in the segment. If `MaxDistance = 3`, the piece may move up to 3 diagonal steps in one segment.

**Validation:** Each step must be:
- Diagonally adjacent to the previous position (distance = 1)
- Passable (no obstacle blocking it; no piece occupying the destination)

**Coin collection:** Collected at every step along the path.

**Examples:**
- Minnie Mouse: Diagonal, MaxDistance = 3, MovesPerTurn = 1
- Remy (both segments): Diagonal, MaxDistance = 2, MovesPerTurn = 2 (two independent 2-step diagonal segments)
- Kristoff (all segments): Diagonal, MaxDistance = 1, MovesPerTurn = 3 (three independent 1-step diagonal moves)

---

### AnyDirection

**Direction constraints:** Piece may move in any of the 8 directions (orthogonal or diagonal). Each step must be **adjacent** in one of these directions.

**Distance calculation:** Number of steps in the segment. If `MaxDistance = 2`, the piece may move up to 2 steps in any direction in one segment.

**Validation:** Each step must be:
- Adjacent to the previous position in any of 8 directions (distance = 1)
- Passable (no obstacle blocking it; no piece occupying the destination)

**Coin collection:** Collected at every step along the path.

**Examples:**
- Donald Duck: AnyDirection, MaxDistance = 3, MovesPerTurn = 1
- Scrooge McDuck: AnyDirection, MaxDistance = 2, MovesPerTurn = 1
- Cogsworth (Segment 1): AnyDirection, MaxDistance = 1, MovesPerTurn = 2
- Lumiere (Segment 1): AnyDirection, MaxDistance = 1, MovesPerTurn = 2
- Olaf (both segments): AnyDirection, MaxDistance = 1, MovesPerTurn = 2 (two independent single-step moves)

---

### Ethereal

**Direction constraints:** Ethereal pieces may move in any of the 8 directions (orthogonal or diagonal). Each step must be **adjacent** in one of these directions.

**Segment model:** Each segment is a list of steps, just like AnyDirection. However, Ethereal has special passability rules (see below).

**Distance calculation:** Number of steps in the segment. If `MaxDistance = 2`, the piece may move up to 2 Ethereal steps in one segment.

**Passability rules (the core difference from AnyDirection):**
- **Intermediate tiles:** Obstacles (Rock, Lake) and other pieces do **NOT** block Ethereal movement. The piece passes through them as if they aren't there.
- **Destination tile:** Must be completely free — no piece occupant and no obstacle (rock/lake). Coins are fine and are collected.
- **Fences:** Still block Ethereal movement (fences are edge-based, not tile-based). A fence on the edge between two tiles blocks Ethereal just like regular movement.

**Validation:** Each step must be:
1. Adjacent to the previous position in any of 8 directions (distance = 1)
2. Not blocked by a fence (fence edges still apply)
3. For the final step only: the destination tile must not be occupied by a piece or covered by an obstacle

**Coin collection:** Collected at **every step along the path**, including intermediate tiles and the destination. This is similar to step-based movement.

**Examples:**
- **Fairy Godmother:** AnyDirection + Ethereal, MaxDistance = 2, MovesPerTurn = 1
  - Can pass through obstacles to reach a free tile up to 2 steps away
  - Collects coins on all steps
- **Ursula:** AnyDirection + Ethereal, MaxDistance = 2, MovesPerTurn = 1
  - Same movement as Fairy Godmother
- **Merlin:** AnyDirection + Ethereal, MaxDistance = 2, MovesPerTurn = 1
  - Same movement as Fairy Godmother and Ursula

For detailed rules, examples, and test cases, see [Piece Movement — Ethereal](Piece-Movement-Ethereal).

---

### Charge

**Direction constraints:** The initial direction may be orthogonal or diagonal, depending on the piece's configuration. Pumbaa and WALL•E are orthogonal-only Charge pieces; other Charge pieces may support other directions.

**Segment model:** Each segment contains **exactly one position** — the direction tile. This is an adjacent tile (orthogonally or diagonally adjacent) that indicates the direction the piece should slide. The piece continues sliding in that direction until blocked.

**Distance calculation:** **Automatic** — determined by the first blockage encountered. The piece slides as far as possible until hitting:
- An obstacle (Rock, Lake)
- A fence
- Another piece
- The board edge

**Validation:** The direction tile must:
1. Be adjacent (orthogonally or diagonally) to the piece's current position
2. Not be blocked by an obstacle, fence, or piece (if the first tile is blocked, the piece does not move)
3. Match the piece's directional constraints (e.g., orthogonal-only for Pumbaa)

**Path validation:** Each tile along the slide path is checked for passability. Movement stops before the first impassable or occupied tile.

**Coin collection:** All coins along the entire slide path are collected, not just the destination. This is similar to step-based movement.

**Examples:**
- **Pumbaa:** Orthogonal Charge, MovesPerTurn = 1
  - Can charge up, down, left, or right until blocked
  - Collects all coins along the path
- **WALL•E:** Orthogonal Charge, MovesPerTurn = 1
  - Can charge up, down, left, or right until blocked
  - Collects all coins along the path

For detailed rules and examples, see [Charge Movement](Charge-Movement).

---

### Jump

**Direction constraints:** Jump respects the base movement direction. If the piece has `MovementType.Jump + Orthogonal`, it may only jump horizontally or vertically. If `AnyDirection + Jump`, it may jump in any direction.

**Segment model:** Each segment contains **exactly one position** — the destination. The piece teleports from its current position directly to that destination.

**Distance calculation:** **Chebyshev distance** (max of |Δrow|, |Δcol|) — the number of tiles to reach the destination. This is how a king moves in chess.

Examples:
- (0,0) to (3,0): distance = max(3, 0) = **3** tiles
- (0,0) to (2,2): distance = max(2, 2) = **2** tiles  
- (0,0) to (1,3): distance = max(1, 3) = **3** tiles

**Validation:** The destination tile must:
1. Be within Chebyshev distance ≤ MaxDistance
2. Respect direction constraints (Orthogonal, Diagonal, or AnyDirection)
3. Not be occupied by a piece
4. Not be covered by an obstacle

**Path validation:** The **path between current and destination is NOT checked**. Obstacles and pieces along the way do not block the jump; they are ignored.

**Coin collection:** Only coins at the **destination tile** are collected. Intermediate coins are not collected.

**Multi-move Jump pieces:** When `MovesPerTurn > 1` (e.g., Nala with 2 diagonal jumps, Simba with 2 orthogonal jumps), each jump is independent:
1. First segment: jump from starting position to destination 1
2. Second segment: jump from destination 1 (now the current position) to destination 2
3. And so on...

Each jump must satisfy all validation rules independently.

**Examples:**
- **Goofy:** AnyDirection + Jump, MaxDistance = 3, MovesPerTurn = 1
  - Can teleport to any tile up to 3 tiles away (Chebyshev) in any direction
- **Nala:** Diagonal + Jump, MaxDistance = 2, MovesPerTurn = 2
  - Can make 2 independent diagonal jumps, up to 2 tiles each (max 2 Chebyshev distance)
  - Second jump starts from destination of first jump
- **Simba:** Orthogonal + Jump, MaxDistance = 2, MovesPerTurn = 2
  - Can make 2 independent orthogonal jumps, up to 2 tiles each
  - Second jump starts from destination of first jump
- **EVE:** AnyDirection + Jump, MaxDistance = 8, MovesPerTurn = 1
  - Can teleport to any tile up to 8 tiles away in any direction
- **Scar:** AnyDirection + Jump, MaxDistance = 4, MovesPerTurn = 1
  - Can teleport to any tile up to 4 tiles away (plus special on-stop ability to remove opponent pieces)
- **Rafiki:** AnyDirection + Jump, MaxDistance = 4, MovesPerTurn = 1
  - Can teleport to any tile up to 4 tiles away (plus special on-stop ability to push adjacent pieces)

---

## Multi-Step Segments & Movement Types

Multi-step pieces use one movement type per segment, allowing complex movement sequences:

### Example: Cogsworth

```
Cogsworth has 2 segments:
Segment 1: AnyDirection, max 1 tile
Segment 2: Orthogonal, max 2 tiles

Move sequence:
Starting at (3, 3)
→ Segment 1: Move any direction 1 tile → (4, 4) [AnyDirection]
→ Segment 2: Move orthogonal up to 2 tiles → (6, 4) [Orthogonal]
Final position: (6, 4)
```

### Example: Remy

```
Remy has 2 segments:
Segment 1: Diagonal, max 2 tiles
Segment 2: Diagonal, max 2 tiles

Move sequence:
Starting at (0, 0)
→ Segment 1: Move diagonal up to 2 tiles → (2, 2) [Diagonal]
→ Segment 2: Move diagonal up to 2 tiles (any diagonal direction) → (4, 0) [Diagonal]
Final position: (4, 0)

Note: Each segment is independent; the second segment can move in a different
diagonal direction than the first.
```

See [Piece Movement Multi-Step](Piece-Movement-Multi-Step) for complete documentation of all 6 multi-step pieces.

---

## Comparing Movement Types

### Step-by-step vs. Ethereal vs. Charge vs. Jump vs. Ice Patches

| Aspect | Step-by-step (Orthogonal, Diagonal, AnyDirection) | Ethereal | Charge | Jump | Ice Patches |
|--------|---------------------------------------------------|----------|--------|------|-------------|
| **Movement** | Move 1 tile at a time; player chooses how many (≤ MaxDistance) | Move 1 tile at a time, pass through obstacles/pieces; player chooses how many (≤ MaxDistance) | Slide in chosen direction until blocked; distance is automatic | Teleport directly to destination in single move | Non-Jump pieces slide 1 extra tile when landing on ice; automatic and free |
| **Distance** | Manhattan or king-move distance per step | Number of steps ≤ MaxDistance | Determined by first blockage | Chebyshev distance to destination | Variable (0 if blocked, 1 if clear) |
| **Path checking** | Every tile along path must be passable (no obstacle, no piece) | Intermediate tiles: obstacles/pieces are ignored; destination: must be free | Every tile along path must be passable | Path is ignored; only destination is checked | Checked only at slide target (blocking rules) |
| **Coin collection** | At every step | At every step (intermediate + destination) | At every step along slide | At destination only | At slide destination (if coins present) |
| **Blocking** | Obstacles and pieces block movement | Obstacles/pieces ignored on path; fences still block | Obstacles and pieces determine where slide ends | Obstacles and pieces do not block; path is ignored | Obstacles, pieces, fences, board edges block the slide |
| **Segment model** | List of steps | List of steps | Single direction tile | Single destination | Triggered per-step (no segment) |
| **Player input** | Choose both direction and number of steps | Choose both direction and number of steps | Choose only the direction (initial step) | Choose direction and destination | Automatic (no input) |
| **Affected by** | N/A | N/A | N/A | N/A | All non-Jump pieces; Jump pieces immune |

### Example: Compare Movement Types

**Board state:**
```
  0 1 2 3 4 5 6 7
0 S . * . . . . .
1 . . . . . . . .
2 . . O . . . . .     S = Starting position (piece)
3 . . P C . . . .     * = Intermediate coin (position 0,2)
4 . . . . . . . .     O = Obstacle at (2,2)
5 . . . . . . . .     P = Opponent piece at (3,2)
6 . . . . . . . .     C = Coin at (3,3) — destination
7 . . . . . . . .
```

**Scenario:** Move from S(0,0) toward C(3,3)

| Movement Type | MaxDistance | Result |
|---------------|-------------|--------|
| **Orthogonal** | 6 | Cannot reach (3,3) diagonally; must move right 3, then down 3 separately |
| **Diagonal** | 3 | Can move: (0,0) → (1,1) → (2,2) **BLOCKED by obstacle** ✗ |
| **AnyDirection** | 3 | Can move: (0,0) → (1,1) → (2,2) **BLOCKED by obstacle** ✗ |
| **AnyDirection + Ethereal** | 3 | Can move: (0,0) → (1,1) → (2,2) [obstacle ignored] → (3,3) ✓; destination free, collects coin ✓ |
| **Charge (diagonal)** | N/A | Charge right: (0,0) → (0,1) → (0,2) → (0,3) → ... → (0,7) **board edge** ✓; collects coin at (0,2); does NOT reach (3,3) |
| **AnyDirection + Jump** | 3 | Jump directly (0,0) → (3,3); obstacle and opponent piece ignored; collect coin at (3,3) ✓ |

---

## Ice Patches (Elsa Ability)

**What is it?** When **Elsa** completes a move, she leaves **ice patches** on every intermediate tile she passed through (excluding her starting position and final destination). These patches act as a movement modifier: any non-Jump piece that lands on an ice patch automatically slides one additional tile in its direction of travel.

**Who is affected?**
- **All non-Jump pieces** (Orthogonal, Diagonal, AnyDirection, Charge, Ethereal): Automatically slide 1 extra tile
- **Jump pieces** (Goofy, Nala, Simba, EVE, Daisy, Scar, Rafiki): Completely immune to ice; land exactly at destination

**Key mechanics:**
- Ice patches are **not obstacles** — pieces move onto them freely
- Ice patches **persist for the entire game** and are never removed
- Sliding is **automatic and free** — doesn't consume a move action
- Sliding **collects coins** at the slide destination
- Slide is **blocked by** board edges, fences, pieces, or obstacles; piece stays at ice patch if blocked

**Examples:**
```
Elsa at (0,0) moves east 4 tiles to (0,4)
Path: (0,0) → (0,1) → (0,2) → (0,3) → (0,4)
Ice placed at: (0,1), (0,2), (0,3) [NOT at start or end]

Later: Mickey at (0,5) moves west 3 tiles toward (0,2)
Path: (0,5) → (0,4) → (0,3)
Landing on ice at (0,3):
  Previous position: (0,4) [direction = west]
  Slide target: (0,2) [one tile further west]
  Result: Mickey ends at (0,2) instead of (0,3)

But: Goofy (Jump) at (3,3) teleports to (0,3)
  No sliding occurs (Jump pieces unaffected)
  Goofy lands exactly at (0,3)
```

**Strategy considerations:**
- Place ice on high-traffic routes to disrupt opponent movements
- Use Jump pieces to counter ice-laden zones
- Slides extend pieces beyond their intended target — plan accordingly

For detailed rules, examples, and strategy tips, see [[Piece-Movement-Elsa]].

---

## On-Stop Abilities (Issue #49)

Eight pieces have special **on-stop abilities** that trigger when they complete movement. These abilities **modify the board state** — removing obstacles, pushing pieces, or stealing coins.

### On-Stop Ability Pieces

| Piece | Movement Type | Ability | Trigger |
|-------|---------------|---------|---------|
| **Ralph** | Orthogonal | Destroys adjacent rocks & fences | Post-move |
| **Pumbaa** | Charge | Destroys adjacent fences only | Post-move |
| **WALL•E** | Charge | Pushes adjacent pieces 1 tile away | Post-move |
| **Sulley** | Any Direction | Pushes opponent pieces 2 tiles away | Post-move |
| **Rafiki** | Jump | Pushes ALL adjacent pieces 1 tile away | Post-move |
| **Scar** | Jump | Removes opponent piece if landed on | During-jump |
| **Daisy** | Jump | Swaps with piece + steals coin if opponent | During-jump |
| **Stitch** | Orthogonal | Destroys fences along path (step-by-step) | Step-by-step |

### Ability Categories

**Destroyers (Obstacle Removal):**
- Ralph, Pumbaa (adjacent), Stitch (on path)

**Pushers (Board Repositioning):**
- WALL•E, Sulley, Rafiki (different ranges and team restrictions)

**Thieves (Landing Abilities):**
- Scar (removes opponent), Daisy (swaps + steals coin)

### Trigger Points in Turn Flow

**Post-Move Abilities** (Ralph, Pumbaa, WALL•E, Sulley, Rafiki):
- Execute after piece completes movement
- Raise domain events for each action

**During-Jump Abilities** (Scar, Daisy):
- Execute during Jump resolution (before landing)
- Integrated into movement logic

**Step-by-Step Abilities** (Stitch):
- Execute for each step of orthogonal movement
- Allows passage through fences

### Key Rules

- **All on-stop abilities resolve automatically** when conditions are met
- **Blocked actions leave pieces in place** (no event raised if push fails)
- **Different team interactions** — some push allies (WALL•E, Rafiki), some don't (Sulley)
- **Event raising** — each action raises appropriate domain events for replayability

For comprehensive details, examples, and strategic implications, see [Piece Movement — On-Stop Abilities](Piece-Movement-On-Stop-Abilities).

---

## Related Pages

- [Pieces](Pieces) — Piece entity, MovementPatterns, EntryPointType, Lineup
- [Charge Movement](Charge-Movement) — Detailed Charge mechanics, examples, API contract
- [Piece Movement Multi-Step](Piece-Movement-Multi-Step) — Multi-step movement sequences with examples
- [Piece Movement — Elsa](Piece-Movement-Elsa) — Elsa ice patch ability, strategy guide, detailed examples
- [Piece Movement — On-Stop Abilities](Piece-Movement-On-Stop-Abilities) — Overview and mechanics of 8 on-stop ability pieces
- [On-Stop Ability — Ralph](On-Stop-Ability-Ralph) — Destroyer: rocks & fences
- [On-Stop Ability — Pumbaa](On-Stop-Ability-Pumbaa) — Destroyer: fences only
- [On-Stop Ability — Push Pieces](On-Stop-Ability-PushPieces) — Pushers (WALL•E, Sulley, Rafiki)
- [On-Stop Ability — Scar & Daisy](On-Stop-Ability-Scar-Daisy) — Thieves
- [On-Stop Ability — Stitch](On-Stop-Ability-Stitch) — Path destroyer
- [Ice Patch Mechanics (Technical)](Ice-Patch-Mechanics) — Implementation details for code reviewers
- [Game Rules](Game-Rules) — Detailed movement validation, coin collection, segments
- [Board and Tiles](Board-and-Tiles) — Obstacle types, passability rules
