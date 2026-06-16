# Solo Mode — Villain Progression System

> **Last updated:** issue #42 — Solo mode: branching villain path & piece unlock system

## Overview

Solo Mode lets a bot progress through a branching tree of AI-controlled villains. After defeating a villain, the bot unlocks that villain's signature piece and advances to challenging children in the tree. This creates a single-player progression system that rewards wins with new pieces for future multiplayer lineups.

Solo games follow the standard 5-turn Scramblecoin rules but are played by one human-controlled bot against one CPU villain controlled by an AI engine. Progression is **per-bot** and **persistent** across server restarts.

> The AI engine that actually plays the villain's turns (greedy strategy, automation loop, the predefined villains and their lineups) is documented in [CPU Villain Opponent](CPU-Villain-Opponent).

---

## Key Concepts

### Villain Tree (DAG)

The villain unlock tree is a **directed acyclic graph (DAG)** where:
- **Root villains** (e.g., Stitch, Jafar) have no prerequisites and are available to all bots from the start
- **Child villains** require their parent to be defeated first; once the parent is defeated, all children unlock
- **Piece rewards** — defeating a villain unlocks a specific piece, but does **not** auto-equip it; it becomes available for future lineups
- Multiple levels of nesting are supported (e.g., defeating Elsa unlocks Maleficent)

### Re-Challenge Rule

Defeated villains **can be challenged unlimited times**. Each re-challenge counts as a separate game. Defeating a villain a second time does **not** duplicate the piece in the roster.

### Bot Isolation

Each bot's progression is completely independent. Two bots on the same server can have different unlock states.

---

## Default Villain Tree

The default tree is seeded into the database on first run and includes 8 villains across 3 levels:

```
[Stitch] ─────► [Elsa] ─────► [Maleficent]
│               │
└──(no piece)   └──(Merlin)   └──(Scrooge)

[Stitch] ─────► [Ursula] ────► [Gaston]
                │              │
                └──(Donald)    └──(Ralph)

[Jafar] ────────► [Scar]
│                 │
└──(Goofy)        └──(Daisy)

[Maleficent] ───► [Cruella]
                  │
                  └──(Pumbaa)
```

### Tree Details

| Villain ID | Display Name | Parent | Unlocks | Level |
|-----------|------|--------|---------|-------|
| `stitch` | Stitch | *None* | *None* | 1 (Root) |
| `jafar` | Jafar | *None* | Goofy | 1 (Root) |
| `elsa` | Elsa | stitch | Merlin | 2 |
| `ursula` | Ursula | stitch | Donald | 2 |
| `scar` | Scar | jafar | Daisy | 2 |
| `maleficent` | Maleficent | elsa | Scrooge | 3 |
| `gaston` | Gaston | ursula | Ralph | 3 |
| `cruella` | Cruella | maleficent | Pumbaa | 4 |

---

## Starter Pieces

All bots begin with a fixed set of **4 starter pieces** available immediately:

- **Mickey** (Orthogonal, up to 3 tiles)
- **Minnie** (Diagonal, up to 3 tiles)
- **Donald** (Any direction, up to 3 tiles)
- **Goofy** (Jump, up to 3 tiles)

These pieces are always available for lineup selection, regardless of solo progression.

---

## Game Flow

### 1. Create a Solo Game

A bot requests to start a solo game by specifying a villain:

```
POST /api/games/solo
Content-Type: application/json

{
  "botId": "550e8400-e29b-41d4-a716-446655440000",
  "villainId": "stitch"
}
```

The server validates:
- **Villain exists** — returns `400` if villain ID not found
- **Villain is available** — returns `409 Conflict` if locked (parent not defeated)

On success, returns `201 Created`:

```json
{
  "gameId": "660e8400-e29b-41d4-a716-446655440001",
  "villainId": "stitch",
  "gameMode": "Solo"
}
```

The bot is assigned `playerId = (human)` and the villain is assigned a deterministic `playerId` based on its ID (ensures consistent behavior across server restarts).

### 2. Play the Game

The solo game follows standard Scramblecoin rules (5 turns per player, placement phase, move phase, coin collection). See [Game Rules](Game-Rules) for full turn mechanics.

### 3. Outcome: Bot Wins

When the bot has a higher score after all turns:
- The defeat is recorded in the database (`BotUnlocks` table)
- The unlocked piece becomes available to the bot
- Any children of this villain unlock for future solo games
- `GET /api/solo/path` now reflects the updated tree for this bot

### 4. Outcome: Bot Loses or Draws

- No unlock is recorded
- The villain remains available for re-challenge
- The tree state does not change

---

## REST API Reference

### Get Villain Path

Returns the full villain tree with lock status for a specific bot.

```
GET /api/solo/path?botId={botId}
```

**Response (`200 OK`):**

```json
{
  "nodes": [
    {
      "villainId": "stitch",
      "name": "Stitch",
      "status": "Available",
      "unlockedPiece": null,
      "childrenVillainIds": ["elsa", "ursula"]
    },
    {
      "villainId": "jafar",
      "name": "Jafar",
      "status": "Defeated",
      "unlockedPiece": {
        "id": "goofy",
        "name": "Goofy"
      },
      "childrenVillainIds": ["scar"]
    },
    {
      "villainId": "elsa",
      "name": "Elsa",
      "status": "Locked",
      "unlockedPiece": {
        "id": "merlin",
        "name": "Merlin"
      },
      "childrenVillainIds": ["maleficent"]
    }
  ]
}
```

**Status Values:**
- `Available` — bot can challenge this villain now (root or parent defeated)
- `Locked` — bot cannot challenge yet (parent not defeated)
- `Defeated` — bot has already defeated this villain; can re-challenge

### Get Unlocked Pieces

Returns all pieces available to a bot (starter pieces + defeated villain rewards).

```
GET /api/solo/pieces?botId={botId}
```

**Response (`200 OK`):**

```json
{
  "pieces": [
    {
      "pieceId": "mickey",
      "pieceName": "Mickey",
      "source": "Starter"
    },
    {
      "pieceId": "minnie",
      "pieceName": "Minnie",
      "source": "Starter"
    },
    {
      "pieceId": "donald",
      "pieceName": "Donald",
      "source": "Starter"
    },
    {
      "pieceId": "goofy",
      "pieceName": "Goofy",
      "source": "Starter"
    },
    {
      "pieceId": "merlin",
      "pieceName": "Merlin",
      "source": "DefeatedVillain"
    }
  ]
}
```

**Source Values:**
- `Starter` — one of the default 4 starter pieces
- `DefeatedVillain` — unlocked by defeating a villain

### Get Starter Pieces

Returns the hardcoded list of starter pieces available to all bots.

```
GET /api/solo/starter-pieces
```

**Response (`200 OK`):**

```json
{
  "starterPieceIds": ["mickey", "minnie", "donald", "goofy"]
}
```

### Create Solo Game

Create a solo game. Validates villain availability before creating.

```
POST /api/games/solo
Content-Type: application/json

{
  "botId": "550e8400-e29b-41d4-a716-446655440000",
  "villainId": "elsa"
}
```

**Success Response (`201 Created`):**

```json
{
  "gameId": "660e8400-e29b-41d4-a716-446655440001",
  "villainId": "elsa",
  "gameMode": "Solo"
}
```

**Error Responses:**

| Status | Scenario | Example Message |
|--------|----------|-----------------|
| `400` | Villain not found | `"Villain 'invalid-villain' not found."` |
| `409` | Villain locked (parent not defeated) | `"Villain 'elsa' is locked. Defeat parent villain 'stitch' first."` |

---

## Domain Model Reference

### VillainTreeNode

**Namespace:** `ScrambleCoin.Domain.Entities`

Represents a single villain in the unlock tree.

| Member | Type | Description |
|--------|------|-------------|
| `Id` | `Guid` | Primary key |
| `VillainId` | `string` | Unique identifier (e.g., "stitch", "elsa"); used in APIs |
| `VillainName` | `string` | Display name (e.g., "Stitch", "Elsa") |
| `RequiredParentVillainId` | `string?` | Villain ID that must be defeated to unlock this one; `null` for roots |
| `UnlockedPieceId` | `string?` | Piece ID unlocked on defeat; `null` if no piece reward |
| `DisplayOrder` | `int` | UI rendering order |
| `CreatedAtUtc` | `DateTime` | Creation timestamp |

### VillainStatusEnum

Status of a villain node for a specific bot.

| Value | Meaning |
|-------|---------|
| `Available` | Villain can be challenged (root or parent defeated) |
| `Locked` | Villain cannot be challenged (parent not defeated) |
| `Defeated` | Bot has already defeated this villain |

### VillainNodeDto

DTO returned by `GET /api/solo/path`.

| Member | Type | Description |
|--------|------|-------------|
| `VillainId` | `string` | Unique villain identifier |
| `Name` | `string` | Display name |
| `Status` | `VillainStatusEnum` | Lock status for this bot |
| `UnlockedPiece` | `PieceDto?` | Piece rewarded on defeat; `null` if none |
| `ChildrenVillainIds` | `IReadOnlyList<string>` | Villain IDs that unlock on defeating this villain |

### PieceSourceEnum

Where a piece came from.

| Value | Meaning |
|-------|---------|
| `Starter` | One of the default 4 starter pieces |
| `DefeatedVillain` | Unlocked by defeating a villain |

---

## Game Mode Integration

The `Game` entity now includes a `GameMode` enum:

```csharp
public enum GameMode
{
    Standard,  // Multiplayer bot-vs-bot
    Solo       // Bot-vs-CPU villain
}
```

Solo games are created with `GameMode.Solo` and track the `VillainId` for record-keeping and analytics.

---

## Invariants & Business Rules

1. **Root villains are always available** — villains with `RequiredParentVillainId == null` can be challenged immediately by any bot
2. **Child villains unlock on parent defeat** — a villain becomes `Available` only after its parent is `Defeated`
3. **Re-challenge without lock-out** — defeating a villain multiple times is allowed; each counts as a separate game
4. **No duplicate piece on re-defeat** — defeating the same villain twice does not duplicate the piece in the roster
5. **Bot isolation** — each bot tracks its own defeats; one bot's progress does not affect another's
6. **Pieces are not auto-equipped** — unlocking a piece makes it available for future lineups but does not add it to an in-progress game
7. **Starter pieces are always available** — the 4 starter pieces (Mickey, Minnie, Donald, Goofy) are always present, regardless of progression
8. **Persistence across restarts** — defeats are recorded in the database and survive server restarts

---

## Examples

### Example: First Solo Game

```csharp
// 1. Bot requests villain path
GET /api/solo/path?botId=alice-bot-123

// Response shows roots available, others locked
{
  "nodes": [
    { "villainId": "stitch", "status": "Available", ... },
    { "villainId": "jafar", "status": "Available", ... },
    { "villainId": "elsa", "status": "Locked", ... }  // requires stitch
  ]
}

// 2. Bot creates solo game vs. Stitch
POST /api/games/solo
{ "botId": "alice-bot-123", "villainId": "stitch" }

// Response
{
  "gameId": "game-001",
  "villainId": "stitch",
  "gameMode": "Solo"
}

// 3. Bot plays and wins
// (game proceeds as normal)

// 4. Bot checks updated path
GET /api/solo/path?botId=alice-bot-123

// Response now shows Elsa and Ursula as Available
{
  "nodes": [
    { "villainId": "stitch", "status": "Defeated", ... },
    { "villainId": "elsa", "status": "Available", ... },    // unlocked!
    { "villainId": "ursula", "status": "Available", ... }  // unlocked!
  ]
}

// 5. Bot checks pieces
GET /api/solo/pieces?botId=alice-bot-123

// No pieces are unlocked (Stitch awards none)
```

### Example: Unlock a Piece

```csharp
// Bot defeats Jafar (root villain, unlocks Goofy)
POST /api/games/solo
{ "botId": "bob-bot-456", "villainId": "jafar" }
// Bot wins

// Check pieces
GET /api/solo/pieces?botId=bob-bot-456

// Goofy now appears in the list
{
  "pieces": [
    { "pieceId": "mickey", "pieceName": "Mickey", "source": "Starter" },
    { "pieceId": "goofy", "pieceName": "Goofy", "source": "DefeatedVillain" }
  ]
}

// Goofy is now available for future lineups in any game type
```

### Example: Lock and Unlock

```csharp
// Bot tries to challenge Elsa without defeating Stitch
POST /api/games/solo
{ "botId": "charlie-bot-789", "villainId": "elsa" }

// 409 Conflict
{
  "detail": "Villain 'elsa' is locked. Defeat parent villain 'stitch' first."
}

// Bot defeats Stitch
POST /api/games/solo
{ "botId": "charlie-bot-789", "villainId": "stitch" }
// Bot wins

// Now try Elsa again
POST /api/games/solo
{ "botId": "charlie-bot-789", "villainId": "elsa" }

// 201 Created — success
```

---

## Testing Coverage

The implementation includes:

- **Unit tests** (33 tests)
  - `GetVillainPathQueryHandler`: lock/unlock status calculation
  - `GetUnlockedPiecesQueryHandler`: starter + defeated pieces assembly
  - `CreateSoloGameCommandHandler`: validation, game creation, deterministic villain ID
  - `RecordVillainDefeatedCommandHandler`: defeat recording and UPSERT
  - `GetStarterPiecesQueryHandler`: starter piece list

- **Integration tests** (22 tests)
  - `VillainTreeRepository`: seeding, retrieval, child queries
  - `BotUnlocksRepository`: UPSERT logic, multi-defeat handling, persistence

- **Manual test scenarios** (9 scenarios)
  - Root villains available from start
  - Locked villain returns 409 on solo game creation
  - Child unlocks after parent defeat
  - Pieces appear in roster after defeat
  - Defeated villain can be re-challenged
  - No piece duplication on re-defeat
  - Persistence across server restart
  - Bot isolation (two bots have independent progress)
  - Villain not found returns 400

---

## Known Limitations

- **Fixed default tree** — the tree structure is seeded once and stored in the database; future versions may allow admin UI to add/edit/delete nodes dynamically
- **No piece unlocks reset** — once a bot defeats a villain, the defeat is permanent (no admin override to reset progress)
- **Solo progress not on leaderboard** — solo victories do not contribute to the public ranking board (separate feature)
- **No time-limited events** — the tree is persistent and not seasonal

---

## Related Pages

- [Game Rules](Game-Rules) — core turn flow, placement, movement, scoring
- [Bot API](Bot-API) — general game session endpoints and authentication
- [Domain Model](Domain-Model) — value objects and exceptions
- [Architecture](Architecture) — solution structure and Clean Architecture layers

---

## Technical Implementation Notes

### Database Schema

Two new tables store the villain tree and bot progression:

- **VillainTreeNodes**
  - `Id` (PK): Guid
  - `VillainId` (UK): string (e.g., "stitch")
  - `VillainName`: string
  - `RequiredParentVillainId`: string nullable
  - `UnlockedPieceId`: string nullable
  - `DisplayOrder`: int
  - `CreatedAtUtc`: DateTime

- **BotUnlocks**
  - `BotId` (FK → Bots): Guid
  - `VillainId` (FK → VillainTreeNodes): string
  - `UnlockedPieceId`: string (denormalized from VillainTreeNode)
  - `DefeatedAtUtc`: DateTime
  - **Composite PK**: (BotId, VillainId) — allows multiple defeats by same bot

### Deterministic Villain IDs

Each villain is assigned a deterministic `playerId` (UUID v5) based on its `villainId` string. This ensures:
- The same villain always has the same player ID across server restarts
- Consistent game replay and analytics
- Predictable SignalR hub messages

### UPSERT on Defeat

When recording a defeat, the repository performs an UPSERT (insert or update):

```sql
INSERT INTO BotUnlocks (BotId, VillainId, UnlockedPieceId, DefeatedAtUtc)
VALUES (@BotId, @VillainId, @UnlockedPieceId, @DefeatedAtUtc)
ON CONFLICT (BotId, VillainId) DO UPDATE SET
  DefeatedAtUtc = @DefeatedAtUtc
```

This allows safe re-challenge without duplicate key violations.

### Backward Compatibility

Non-solo games are unaffected. The `GameMode` field defaults to `Standard` for existing games, and all standard game logic remains unchanged.
