# CPU Villain Opponent

> **Last updated:** issue #41 — CPU villain opponent: server-controlled AI for solo mode games

## Overview

In **solo mode**, a bot plays a normal Scramblecoin game against a server-controlled CPU
opponent — the **villain**. The bot always plays as **PlayerOne** (who moves first); the villain
plays as **PlayerTwo**. Unlike a 1v1 game, the villain receives *no* human or bot input: the server
itself decides which piece the villain places, where it places it, and how it moves each piece, then
applies those decisions through the game engine.

This page documents the **AI engine** that drives the villain's turns — the strategy interface, the
greedy algorithm, the three predefined villains, the automation loop that triggers after the bot
acts, and the failure-isolation/safety behaviour. The broader solo *progression* system (the villain
unlock tree, piece rewards, and the solo REST endpoints) is documented separately in
[Solo Mode — Villain Progression System](Solo-Mode-Villain-Progression).

> **Out of scope (by design):** there are no difficulty levels, no look-ahead/min-max AI, and no
> configurable lineups. Villains are hardcoded and use a single shared greedy strategy.

---

## Key concepts

| Term | Meaning |
|------|---------|
| **Villain** | The CPU-controlled opponent (PlayerTwo) in a solo game, identified by the game's `VillainId` slug (e.g. `elsa`). |
| **Greedy strategy** | The villain AI: place toward the nearest coin, move each piece one legal step toward the nearest coin. Deterministic, no look-ahead. |
| **`VillainAction`** | A closed discriminated union describing one decision: place, skip-placement, move, or skip-movement. |
| **Villain automation** | The post-bot-action loop (`VillainAutomationService`) that asks the strategy for actions and dispatches them until control returns to the bot. |
| **Villain command** | A MediatR command under `Games/VillainActions/*` — the *same* command pipeline bots use, just keyed on a player ID instead of a bot token. |

---

## Architecture at a glance

All villain AI lives in the **Application** layer; the **Domain** is unchanged except for one
read-only accessor. Villain decisions are applied through the existing Application MediatR command
pipeline — there is **no special domain path** for the villain.

| Layer | What was added |
|-------|----------------|
| **Domain** | One pure read accessor: `Game.HasPieceMovedThisTurn(Guid pieceId)`. No new rules — the villain obeys the same domain rules as any player. |
| **Application** | `IVillainStrategy` + `VillainAction` union; `GreedyVillainStrategy`; the three villain subclasses; `VillainRegistry`; `IVillainStrategyFactory`/`VillainStrategyFactory`; `VillainActionDispatcher`; `VillainAutomationService`; and the `Games/VillainActions/*` MediatR commands. Lineup registration happens in `CreateSoloGameCommandHandler`. |
| **Web / API** | DI registration of the three villain services, and the post-action hook into `MovePieceCommandHandler` and `SubmitPlacementCommandHandler`. |

---

## How a solo turn works

The villain never runs on a background timer. Instead, the bot-facing command handlers call the
automation service *after* the bot's own action succeeds:

```
Bot calls SubmitPlacement / MovePiece (REST → MediatR handler)
        │
        ▼
Handler applies the bot's action to the Game aggregate, saves, publishes notifications
        │
        ▼
Handler calls IVillainAutomationService.EnsureVillainActsIfNeededAsync(gameId)
        │
        ├─ game.VillainId is null?  ──►  no-op (standard 1v1 game), return
        │
        ▼  (solo game)
   loop (bounded by a safety cap of 32 iterations):
        reload game
        is it the villain's turn?
            PlacePhase  → villain has not yet acted this PlacePhase
            MovePhase   → game.MovePhaseActivePlayer == villainPlayerId
        if not the villain's turn → break (control is back with the bot / game over)
        │
        ▼
   strategy.DecideAction(game, villainPlayerId)  →  a VillainAction
        │
        ▼
   dispatcher.ExecuteVillainActionAsync(action, …)  →  sends the matching MediatR command
        │
        ▼
   repeat until it is no longer the villain's turn
        │
        ▼
Handler returns its normal result to the bot
```

Because automation runs **inside the bot's request**, by the time the bot receives its HTTP response
the villain has already taken its turn — so the next board-state poll reflects the villain's move.

---

## Public API reference

### `IVillainStrategy`
**Namespace:** `ScrambleCoin.Application.Services`

The contract for a villain AI. A strategy reads the read-only domain state and computes a single
legal action.

| Member | Type | Description |
|--------|------|-------------|
| `DecideAction(Game game, Guid villainPlayerId)` | `VillainAction` | Decides the villain's next action for the current phase. |

### `VillainAction` union
**Namespace:** `ScrambleCoin.Application.Services`

`VillainAction` is an abstract record forming a closed discriminated union of four concrete records:

| Record | Fields | Meaning |
|--------|--------|---------|
| `PlacementAction` | `Guid PieceId`, `Position Position` | Place a piece at a board position during PlacePhase. |
| `SkipPlacementAction` | *(none)* | Skip placement (at the 3-piece cap or no legal placement exists). |
| `MovementAction` | `Guid PieceId`, `IReadOnlyList<IReadOnlyList<Position>> Segments` | Move one piece, expressed as one ordered step-list **per segment** (each step-list excludes the start position). |
| `SkipMovementAction` | *(none)* | Skip movement (no on-board pieces, or no legal move exists). |

### `GreedyVillainStrategy`
**Namespace:** `ScrambleCoin.Application.Services.Villains`

Abstract base class implementing the greedy AI shared by all villains. `DecideAction` dispatches on
`game.CurrentPhase`:

- **PlacePhase** → `DecidePlacement`
- **MovePhase** → `DecideMovement`
- any other phase → throws `DomainException`.

**Placement behaviour:**
- Returns `SkipPlacementAction` when the villain already has `Game.MaxPiecesOnBoard` (3) pieces on
  the board.
- Otherwise picks the first lineup piece that is **off-board** and **currently available**
  (`AvailableFromTurn` is `null` or `CurrentTurnNumber >= AvailableFromTurn`).
- Places it on the free, legal entry tile (respecting the piece's `EntryPointType`) whose position
  is nearest — by Manhattan distance — to the closest coin (or the board centre when no coins
  exist). Returns `SkipPlacementAction` when no eligible piece or no legal tile exists.

**Movement behaviour:**
- Picks the first on-board piece that has **not yet moved this turn**
  (`game.HasPieceMovedThisTurn`). Returns `SkipMovementAction` when none remain.
- Finds the nearest coin and builds one segment per `Piece.MovesPerTurn`, each a single legal step
  toward that coin, honouring the piece's per-segment movement type and max distance:
  - **Orthogonal / Diagonal / AnyDirection / Ethereal** — one adjacent step (Ethereal ignores
    obstacles en route but must end on a free tile and respect fences).
  - **Jump** — an unoccupied destination within Chebyshev range that minimises distance to the coin.
  - **Charge** — an adjacent first-step direction (the domain then slides the piece automatically).
- For multi-segment pieces it advances its internal cursor exactly as the domain does — including
  **simulating Elsa-style ice-patch slides between segments** — so the next segment's first step
  stays legal. A segment with no legal step is emitted empty (allowed by the domain). Returns
  `SkipMovementAction` only when the piece cannot make any move at all.

> Every candidate action is validated against the same `Board` passability and movement rules the
> domain enforces, so the produced action is always legal for the domain to apply.

### Predefined villains
**Namespace:** `ScrambleCoin.Application.Services.Villains.Implementations`

Three villains, each a thin subclass of `GreedyVillainStrategy` (no behavioural override — they
differ only in their hardcoded lineup, defined in `VillainRegistry`):

| Strategy | Villain ID | 5-piece lineup |
|----------|-----------|----------------|
| `ElsaStrategy` | `elsa` | Mickey, Donald, WALL•E, Merlin, Scrooge |
| `UrsulaStrategy` | `ursula` | Mickey, Donald, Anna, Goofy, Cinderella |
| `GastonStrategy` | `gaston` | Minnie, Goofy, Donald, Scrooge, Mickey |

### `VillainRegistry`
**Namespace:** `ScrambleCoin.Application.Services.Villains`

Static registry of villain identities, display names, and hardcoded lineups. Lookups are
**slug-tolerant** — `Normalize` runs the ID through `VillainCatalogue.ToId`, so `"Elsa"`, `"ELSA"`
and `"elsa"` all resolve.

| Member | Returns | Description |
|--------|---------|-------------|
| `IsKnown(string villainId)` | `bool` | True for `elsa`, `ursula`, `gaston`. |
| `GetLineupForVillain(string, Guid playerId)` | `Lineup` | Bespoke lineup; throws `ArgumentException` for an unknown villain. |
| `GetLineupForVillainOrDefault(string, Guid playerId)` | `Lineup` | Bespoke lineup for known villains, otherwise `GetDefaultLineup`. Never throws — so solo-game creation works for every catalogue villain. |
| `GetDefaultLineup(Guid playerId)` | `Lineup` | Generic fallback lineup (Mickey, Minnie, Donald, Goofy, Scrooge). |
| `GetDisplayName(string villainId)` | `string` | Display name; throws `ArgumentException` for an unknown villain. |
| `Normalize(string villainId)` | `string` | Canonical slug form via `VillainCatalogue.ToId`. |

> **Note:** the villain *progression tree* (issue #42) recognises more villains (Stitch, Jafar,
> Maleficent, Scar, Cruella, …). Those without a bespoke strategy/lineup here fall back to the
> default lineup and the shared greedy behaviour.

### `IVillainStrategyFactory` / `VillainStrategyFactory`
**Namespace:** `ScrambleCoin.Application.Services.Villains`

Resolves a villain ID to its strategy, display name, and lineup.

| Member | Returns | Description |
|--------|---------|-------------|
| `CreateStrategy(string villainId)` | `IVillainStrategy` | New `ElsaStrategy`/`UrsulaStrategy`/`GastonStrategy`; throws `DomainException` for an unknown villain. |
| `GetDisplayName(string villainId)` | `string` | Delegates to `VillainRegistry.GetDisplayName`. |
| `GetVillainLineup(string villainId, Guid playerId)` | `Lineup` | Delegates to `VillainRegistry.GetLineupForVillain`. |

### `IVillainActionDispatcher` / `VillainActionDispatcher`
**Namespace:** `ScrambleCoin.Application.Services`

Translates a decided `VillainAction` into the matching MediatR command and sends it through the
*same* pipeline bots use.

| `VillainAction` | Dispatched command (`ScrambleCoin.Application.Games.VillainActions.*`) |
|-----------------|------------------------------------------------------------------------|
| `PlacementAction` | `VillainPlacePieceCommand(GameId, VillainPlayerId, PieceId, Position)` |
| `SkipPlacementAction` | `VillainSkipPlacementCommand(GameId, VillainPlayerId)` |
| `MovementAction` | `VillainMovePieceCommand(GameId, VillainPlayerId, PieceId, Segments)` |
| `SkipMovementAction` | `VillainSkipMovementCommand(GameId, VillainPlayerId)` |

`ExecuteVillainActionAsync(action, gameId, villainPlayerId, ct)` throws `DomainException` for an
unrecognised action type. These villain commands mirror the bot commands but take the villain's
`playerId` directly instead of a bot token; they implement `IGameStateChangingCommand` like the bot
commands.

### `IVillainAutomationService` / `VillainAutomationService`
**Namespace:** `ScrambleCoin.Application.Services`

| Member | Returns | Description |
|--------|---------|-------------|
| `EnsureVillainActsIfNeededAsync(Guid gameId, CancellationToken ct = default)` | `Task` | Drives the villain's place/move turns until control returns to the bot. No-op when `game.VillainId` is null (non-solo game). |

Behaviour:
- Early-returns for non-solo games, and logs a warning + returns when `VillainId` is not a known
  villain.
- Loops up to `MaxActionsPerInvocation = 32` times — a hard safety cap guarding against any loop bug.
- On each iteration it reloads the game, stops if the game is no longer `InProgress`, and checks
  whether it is the villain's turn (a `PlacePhase` is one action per phase; in `MovePhase` it checks
  `MovePhaseActivePlayer == villainPlayerId`).
- Logs a warning if it exits via the action cap while it is still the villain's turn.

### `Game.HasPieceMovedThisTurn`
**Namespace:** `ScrambleCoin.Domain.Entities`

| Member | Returns | Description |
|--------|---------|-------------|
| `HasPieceMovedThisTurn(Guid pieceId)` | `bool` | Pure read — true when the piece has already moved (or been skipped) during the current MovePhase. Used by the greedy strategy to pick the next unmoved piece. |

---

## Failure isolation & safety

The villain shares the bot's request thread, so a villain bug must never make the bot's request fail
or deadlock the game. `VillainAutomationService` guarantees this:

1. **Per-action try/catch** — if `DecideAction` or the dispatched command throws, the exception is
   logged at **Error** (it never propagates to the bot's request).
2. **Skip fallback** — after a failure the service dispatches a skip for the current phase
   (`VillainSkipPlacementCommand` in PlacePhase, `VillainSkipMovementCommand` in MovePhase) so the
   villain advances past its turn instead of deadlocking as the active mover.
3. **Skip-failure backstop** — if even the skip throws, it is logged at Error and the loop `break`s,
   abandoning villain automation for this invocation rather than rethrowing.
4. **Iteration cap** — the 32-iteration ceiling plus the per-iteration turn guard prevent any
   infinite loop.

Net effect: the bot's place/move request can never `500` because of the villain, and a stuck villain
can never deadlock the game.

---

## Lineup registration

A solo game's villain lineup is registered at **creation time**, not lazily. In
`CreateSoloGameCommandHandler`, after constructing the `Game` (with `VillainId` set) the handler
calls:

```csharp
game.SetLineup(
    villainPlayerId,
    VillainRegistry.GetLineupForVillainOrDefault(request.VillainId, villainPlayerId));
```

Using the *OrDefault* form means solo-game creation never fails for a catalogue villain that lacks a
bespoke lineup — it simply receives the generic fallback lineup. Once the bot joins as PlayerOne with
its own lineup, the game can start.

---

## Dependency injection

The three villain services are registered (scoped) in both the API and Web hosts:

```csharp
builder.Services.AddScoped<IVillainStrategyFactory, VillainStrategyFactory>();
builder.Services.AddScoped<IVillainActionDispatcher, VillainActionDispatcher>();
builder.Services.AddScoped<IVillainAutomationService, VillainAutomationService>();
```

`MovePieceCommandHandler` and `SubmitPlacementCommandHandler` take `IVillainAutomationService` as a
constructor dependency and call `EnsureVillainActsIfNeededAsync` once the bot's action has been
applied and persisted.

---

## Invariants & rules

- The villain plays as **PlayerTwo**; the bot plays as **PlayerOne** (PlayerOne moves first), so the
  villain only ever acts *after* the bot in any turn.
- The villain obeys the **3-piece-on-board cap** (`Game.MaxPiecesOnBoard == 3`) — it skips placement
  when at the cap.
- The villain respects each piece's `EntryPointType` and `AvailableFromTurn` when placing.
- Every villain action is **legal for the domain to apply** — the strategy validates candidates
  against the same board/movement rules.
- Villain actions go through the **same MediatR pipeline** as bots (`Games/VillainActions/*`) — there
  is no special domain code path.
- Automation is a **no-op for non-solo games** (those with `VillainId == null`).
- The villain **never moves out of turn**: automation acts only while it is genuinely the villain's
  turn, and at most once per PlacePhase.
- A villain failure is **isolated**: logged at Error and converted to a skip; the bot's request never
  fails because of it.

---

## Example: minimal greedy strategy decision

```csharp
// Resolve the villain's strategy by ID and ask for its next action.
IVillainStrategyFactory factory = /* injected */;
IVillainStrategy strategy = factory.CreateStrategy("elsa");

VillainAction action = strategy.DecideAction(game, villainPlayerId: game.PlayerTwo);

switch (action)
{
    case PlacementAction p:
        // place piece p.PieceId at p.Position
        break;
    case MovementAction m:
        // move piece m.PieceId along m.Segments
        break;
    case SkipPlacementAction:
    case SkipMovementAction:
        // villain has nothing legal to do this turn
        break;
}
```

In practice you do not call the strategy directly — `VillainAutomationService` does, and the
`VillainActionDispatcher` turns the action into a MediatR command for you.

---

## Related pages

- [Solo Mode — Villain Progression System](Solo-Mode-Villain-Progression) — the villain unlock tree,
  piece rewards, and solo REST endpoints.
- [SignalR Hub — Spectator page](SignalR-Hub#spectator-page) — in solo mode the spectator board renders
  the villain's pieces in a distinct purple colour (`#4527a0`) with a "Villain (CPU)" legend entry.
- [Game Rules](Game-Rules) — core turn flow, placement, movement, and scoring the villain obeys.
- [Movement Types](Movement-Types) — Orthogonal / Diagonal / AnyDirection / Jump / Charge / Ethereal.
- [Ice Patch Mechanics](Ice-Patch-Mechanics) — the slide rule the greedy strategy simulates between
  segments.
- [Architecture](Architecture) — Clean Architecture layering of these types.
