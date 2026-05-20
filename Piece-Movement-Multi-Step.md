# Multi-Step Movement Sequences

> **Last updated:** issue #48 — Multi-step movement sequences for Cogsworth, Lumiere, Remy, Anna, Olaf, Kristoff

## Overview

Six Disney pieces have **compound movement sequences** where each turn consists of **multiple independent movement steps**, each with its own movement type and distance constraint.

When a multi-step piece is selected, the bot **submits all segments in a single move request**. Each segment is validated independently against its per-segment movement type and distance constraints.

**Key difference from single-move pieces:**
- Single-move pieces: One action per turn using one movement type (e.g., Mickey moves orthogonally up to 3 tiles)
- Multi-step pieces: Two or three actions per turn, each using a potentially different movement type (e.g., Cogsworth: move any direction 1, then orthogonal up to 2)

---

## The 6 Multi-Step Pieces

| Piece | Entry | Segments | Per-Segment Movement | Total Distance |
|-------|-------|----------|----------------------|---|
| **Cogsworth** | Borders | 2 | Any(1) → Ortho(2) | Up to 3 |
| **Lumiere** | Borders | 2 | Any(1) → Diag(2) | Up to 3 |
| **Remy** | Borders | 2 | Diag(2) → Diag(2) | Up to 4 |
| **Anna** | Borders | 3 | Ortho(1) × 3 | Exactly 3 |
| **Olaf** | Anywhere | 2 | Any(1) × 2 | Exactly 2 |
| **Kristoff** | Borders | 3 | Diag(1) × 3 | Exactly 3 |

**Note:** Anna and Kristoff **must use all segments**; partial sequences are rejected.

---

## Implementation Model

### Piece Class Properties

The `Piece` entity stores per-segment movement constraints:

```csharp
public class Piece
{
    // Primary (fallback) movement properties
    public MovementType MovementType { get; }      // Fallback for single-move pieces
    public int MaxDistance { get; }                // Fallback for single-move pieces
    public int MovesPerTurn { get; }               // Number of segments required
    
    // Per-segment movement constraints
    public IReadOnlyList<MovementType>? SegmentMovementTypes { get; }
    public IReadOnlyList<int>? SegmentMaxDistances { get; }
    
    // Accessor methods (return per-segment value or fallback to primary)
    public MovementType GetSegmentMovementType(int segmentIndex) { ... }
    public int GetSegmentMaxDistance(int segmentIndex) { ... }
}
```

**Backward Compatibility:**
- Single-move pieces (Mickey, Minnie, etc.) have `SegmentMovementTypes = null` and `SegmentMaxDistances = null`
- When accessors are called, they fall back to `MovementType` and `MaxDistance`
- No changes needed to single-move piece code

### PieceFactory Registration

All 6 multi-step pieces are registered in `PieceFactory.cs`:

```csharp
["Cogsworth"] = new(
    EntryPointType.Borders, 
    MovementType.AnyDirection, MaxDistance: 1, 
    MovesPerTurn: 2,
    SegmentTypes: new[] { MovementType.AnyDirection, MovementType.Orthogonal }, 
    SegmentMaxDistances: new[] { 1, 2 }),

["Anna"] = new(
    EntryPointType.Borders, 
    MovementType.Orthogonal, MaxDistance: 1, 
    MovesPerTurn: 3,
    SegmentTypes: new[] { MovementType.Orthogonal, MovementType.Orthogonal, MovementType.Orthogonal }, 
    SegmentMaxDistances: new[] { 1, 1, 1 }),
```

---

## Movement Rules

### Segment Submission

When moving a multi-step piece, the bot submits **all segments in a single API request**:

```json
POST /api/games/{gameId}/move

{
  "gameId": "550e8400-e29b-41d4-a716-446655440000",
  "pieceId": "550e8400-e29b-41d4-a716-446655440001",
  "segments": [
    [
      { "row": 2, "col": 3 },    // Segment 1 destination (1 tile, Any direction)
      { "row": 0, "col": 3 }     // Segment 2 destination (2 tiles, Orthogonal)
    ]
  ]
}
```

**How it works:**
1. Segment 1 starts from the piece's current position (2,2)
2. Segment 2 starts from where Segment 1 ended (2,3)
3. All segments must be provided in order (cannot skip)

### Per-Segment Movement Types

Each piece has **different movement type requirements per segment**:

**Cogsworth (Segment 1: Any, Segment 2: Orthogonal):**
- Segment 1: Any direction ≤ 1 tile (↑↓←→↖↗↙↘)
- Segment 2: Orthogonal ≤ 2 tiles (↑↓←→)

**Lumiere (Segment 1: Any, Segment 2: Diagonal):**
- Segment 1: Any direction ≤ 1 tile (↑↓←→↖↗↙↘)
- Segment 2: Diagonal ≤ 2 tiles (↖↗↙↘)

**Remy (Segment 1: Diagonal, Segment 2: Diagonal):**
- Segment 1: Diagonal ≤ 2 tiles (↖↗↙↘)
- Segment 2: Diagonal ≤ 2 tiles (↖↗↙↘)

**Anna (Segment 1-3: Orthogonal — REQUIRED):**
- All 3 segments: Orthogonal ≤ 1 tile (↑↓←→)
- **MUST submit all 3 segments** (incomplete sequences rejected)

**Olaf (Segment 1-2: Any Direction):**
- Segment 1: Any direction ≤ 1 tile (↑↓←→↖↗↙↘)
- Segment 2: Any direction ≤ 1 tile (↑↓←→↖↗↙↘)

**Kristoff (Segment 1-3: Diagonal — REQUIRED):**
- All 3 segments: Diagonal ≤ 1 tile (↖↗↙↘)
- **MUST submit all 3 segments** (incomplete sequences rejected)

### Validation & Error Handling

**Valid Submission:**
- ✅ All segments provided in correct order
- ✅ Each segment matches its per-segment movement type
- ✅ Each segment respects its maximum distance
- ✅ For Anna & Kristoff: all required segments submitted

**Invalid Submissions (REJECTED):**

1. **Wrong Movement Type:**
   ```
   Cogsworth Segment 2 is Diagonal when Orthogonal required
   Error: "Segment 1 must be Orthogonal"
   ```

2. **Distance Exceeded:**
   ```
   Cogsworth Segment 1 moves 2 tiles when max is 1
   Error: "Segment 0 exceeds max distance of 1"
   ```

3. **Incomplete Sequence:**
   ```
   Anna submitted with only 2 of 3 segments
   Error: "Piece Anna requires exactly 3 segment(s), but 2 were provided."
   ```

4. **Blocked Path:**
   ```
   Any segment blocked by obstacle or opponent piece
   Error: "Piece cannot move to [row, col]: blocked"
   ```

---

## Examples

### Example 1: Valid Cogsworth Sequence

**Initial position:** (2, 2)

**Move submitted:**
```
Segments: [
  [(2,3)],        // Segment 1: Any direction 1 tile east
  [(0,3), (1,3)]  // Segment 2: Orthogonal 2 tiles north
]
```

**Validation:**
- Segment 1: (2,2)→(2,3) = 1 east ✓ AnyDirection ≤ 1
- Segment 2: (2,3)→(0,3) = 2 north ✓ Orthogonal ≤ 2

**Result:** ✅ Move succeeds, Cogsworth at (0, 3)

---

### Example 2: Invalid Cogsworth (Wrong Type)

**Initial position:** (2, 2)

**Move attempted:**
```
Segments: [
  [(2,3)],        // Segment 1: OK
  [(3,4)]         // Segment 2: Diagonal, but must be Orthogonal ✗
]
```

**Validation:**
- Segment 1: (2,2)→(2,3) = 1 tile ✓ AnyDirection ≤ 1
- Segment 2: (2,3)→(3,4) = diagonal ✗ Invalid (Orthogonal required)

**Result:** ❌ Move rejected, error: "Segment 1 must be Orthogonal"

---

### Example 3: Valid Anna (All 3 Required)

**Initial position:** (4, 4)

**Move submitted:**
```
Segments: [
  [(3,4)],        // Segment 1: Orthogonal 1 north
  [(2,4)],        // Segment 2: Orthogonal 1 north
  [(1,4)]         // Segment 3: Orthogonal 1 north
]
```

**Validation:**
- All 3 segments submitted ✓
- All segments are Orthogonal 1 tile ✓

**Result:** ✅ Move succeeds, Anna at (1, 4)

---

### Example 4: Invalid Anna (Incomplete)

**Initial position:** (4, 4)

**Move attempted:**
```
Segments: [
  [(3,4)],        // Segment 1: OK
  [(2,4)]         // Segment 2: OK
  // Missing segment 3!
]
```

**Validation:**
- Only 2 segments provided, but Anna requires 3 ✗

**Result:** ❌ Move rejected, error: "Piece Anna requires exactly 3 segment(s), but 2 were provided."

---

## Strategy Tips

1. **Cogsworth:** Flexible first move (any direction) → precise second move (orthogonal for corridors)
2. **Lumiere:** Flexible first move → diagonal combo for corner positions
3. **Remy:** Chain diagonal moves for maximum diagonal flexibility
4. **Anna:** Three small orthogonal steps — good for cautious advancement and corridor traversal
5. **Olaf:** Flexible any-direction steps; useful for scattered positioning
6. **Kristoff:** Pure diagonal specialist; excellent for diagonal grid patterns and corner control

---

## Interactions with Other Features

✅ **Multi-step + Ice Patches:** Slides apply after each segment; subsequent segments continue from slide position  
✅ **Multi-step + Coins:** Coins collected at each tile in each segment  
✅ **Multi-step + Obstacles:** Each segment validates passability independently  
✅ **Multi-step + Board Edge:** Each segment respects board boundaries

---

## Code Locations

| File | Purpose |
|------|---------|
| `Piece.cs` | SegmentMovementTypes, SegmentMaxDistances properties and accessor methods |
| `PieceFactory.cs` | Registers all 6 multi-step pieces with their segment constraints |
| `Game.cs:MovePiece()` | Per-segment validation (lines 748–770) |
| Tests | MultiStepMovementTests.cs (domain unit tests), MultiStepMovementIntegrationTests.cs (application tests) |

---

## FAQ

**Q: Can I submit segments one at a time?**  
A: No! All segments must be submitted in a single request. The API validates the complete sequence atomically.

**Q: What if segment 2 is blocked?**  
A: The entire move is rejected. The piece does not move at all (atomic operation).

**Q: Must Anna/Kristoff use all segments?**  
A: Yes! Submitting fewer segments is an error. All required segments must be submitted.

**Q: Can I move off the board?**  
A: No. Any segment that would move the piece off the board is rejected.

**Q: What if a segment lands on an ice patch?**  
A: The piece slides one extra tile as part of that segment. The next segment continues from the slid position.

---

## Related Pages

- [Pieces](Pieces) — Piece entity and Lineup
- [Movement Types](Movement-Types) — Detailed reference for Orthogonal, Diagonal, AnyDirection, etc.
- [Game Rules](Game-Rules) — Turn sequence, movement validation, coin collection
- [Ice Patch Mechanics](Ice-Patch-Mechanics) — How ice affects movement
