# ScrambleCoin Wiki

> **Last updated:** issues #5, #6, #7, #8, #9, #10, #11, #13, #18, #35, #36, #37, #38, #39, #40, #42, #44, #45, #46, #47, #48, #49, #50, #51, #52, #53, #54, #55, #57, #59 — Board & Tile model · Piece model · Game aggregate · Turn phases · Coin spawning · Piece placement & replace · Basic movement & coin collection · MudBlazor UI · Release pipeline · EF Core game persistence · CoinSpawnService automation · Game session management & Bot API · Board state query · Placement REST endpoint · Move REST endpoint · Jump movement · Charge movement · Ethereal movement · Multi-step movement sequences · Elsa ice patches · On-stop abilities · Passive abilities · Solo mode villain progression · 1v1 matchmaking queue · Tournament bracket (round-robin + knockout) · Ranking point system & live leaderboard · SignalR GameHub spectator push · **C# starter bot** · **Admin panel** · **Piece turn-availability conditions** · **CPU villain opponent AI**

## Overview

**ScrambleCoin** is a turn-based bot-competition platform inspired by the *Scramblecoin* mini-game from *Disney Dreamlight Valley*. Two bots compete on an 8×8 board, collecting silver and gold coins by moving pieces with different movement rules and entry constraints. The platform hosts the game loop, exposes a REST/SignalR API for bots to connect, and provides a Blazor Server dashboard for spectators and administrators.

The project is built with **Clean Architecture** (.NET 9, Blazor Server, MediatR, EF Core, MudBlazor) and deployed to **Azure App Service** via an automated GitHub Actions pipeline.

> 📖 For the full game rules see [SCRAMBLECOIN_OVERVIEW.md](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/blob/main/SCRAMBLECOIN_OVERVIEW.md) in the repository root.

---

## Table of Contents

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | Solution structure, tech stack, Clean Architecture layers |
| [Domain Model](Domain-Model) | Core value objects and exceptions (`Position`, `CoinType`, `DomainException`) |
| [Board and Tiles](Board-and-Tiles) | `Board`, `Tile`, `Coin`, obstacle types (`Rock`, `Lake`, `Fence`), movement validity |
| [Pieces](Pieces) | `Piece`, `Lineup`, `MovementType`, `EntryPointType` |
| [Movement Types](Movement-Types) | Reference for all movement types (Orthogonal, Diagonal, AnyDirection, Charge, Jump, Ice Patches); multi-step segments |
| [Piece Movement Multi-Step](Piece-Movement-Multi-Step) | Multi-step movement sequences (Cogsworth, Lumiere, Remy, Anna, Olaf, Kristoff) — segmented sequences with distinct constraints |
| [Multi-Step-Mechanics](Multi-Step-Mechanics) | Technical reference — domain model, per-segment metadata, validation logic, testing strategy |
| [Charge Movement](Charge-Movement) | Charge ability — slide until blocked, automatic distance, coin collection |
| [Piece Movement Ethereal](Piece-Movement-Ethereal) | Ethereal ability — pass through obstacles/pieces, must end on free tile (Fairy Godmother, Ursula, Merlin) |
| [Piece Movement — Elsa](Piece-Movement-Elsa) | Elsa ice patch ability — places ice on exits, non-Jump pieces slide one extra tile |
| [Piece Movement — On-Stop Abilities](Piece-Movement-On-Stop-Abilities) | Overview: 8 on-stop ability pieces (Ralph, Pumbaa, WALL•E, Sulley, Rafiki, Scar, Daisy, Stitch); trigger points and mechanics |
| [On-Stop Ability — Ralph](On-Stop-Ability-Ralph) | Ralph: Destroyer — removes adjacent rocks & fences on stop |
| [On-Stop Ability — Pumbaa](On-Stop-Ability-Pumbaa) | Pumbaa: Fence Master — removes adjacent fences (all 8 directions) on stop |
| [On-Stop Ability — Push Pieces](On-Stop-Ability-PushPieces) | Push Pieces: WALL•E, Sulley, Rafiki — push mechanics, blockage handling, team interactions |
| [On-Stop Ability — Scar & Daisy](On-Stop-Ability-Scar-Daisy) | Thieves: Scar removes opponent pieces on landing; Daisy swaps positions & steals coins |
| [On-Stop Ability — Stitch](On-Stop-Ability-Stitch) | Stitch: Path Destroyer — passes through & destroys fences along orthogonal movement path |
| [Piece Movement — Passive Abilities](Piece-Movement-Passive-Abilities) | Overview: 11 passive ability pieces (Scrooge, Flynn, Moana, Jafar, Merlin, Rapunzel, Cinderella, Forky, Fairy Godmother, Ursula, Mike Wazowski); turn-start, turn-end, and post-move triggers |
| [Scrooge Passive Ability](Scrooge-Passive-Ability) | Scrooge: Coin Generator — +1 coin at end of each turn per Scrooge on board |
| [Flynn Passive Ability](Flynn-Passive-Ability) | Flynn: Coin Trail — leaves silver coin on previous tile after moving |
| [Moana Passive Ability](Moana-Passive-Ability) | Moana: Growth (MaxDistance) — +1 movement range per turn starting turn 2 |
| [Jafar Passive Ability](Jafar-Passive-Ability) | Jafar: Growth (MovesPerTurn) — +1 extra move per turn starting turn 2 |
| [Merlin Passive Ability](Merlin-Passive-Ability) | Merlin: Coin Converter — converts nearest silver coin (≤2 tiles) to gold |
| [Rapunzel Passive Ability](Rapunzel-Passive-Ability) | Rapunzel: Coin Collector — collects up to 3 coins from orthogonally adjacent tiles |
| [Cinderella Passive Ability](Cinderella-Passive-Ability) | Cinderella: Auto-Remove — auto-removed at start of turn 5 |
| [Forky Passive Ability](Forky-Passive-Ability) | Forky: Auto-Remove — auto-removed after first move |
| [Fairy Godmother Passive Ability](Fairy-Godmother-Passive-Ability) | Fairy Godmother: Ally Buff — grants +1 move to adjacent allies this turn only |
| [Ursula Passive Ability](Ursula-Passive-Ability) | Ursula: Opponent Debuff — grants −1 move to adjacent opponents this turn only |
| [Mike Wazowski Passive Ability](Mike-Wazowski-Passive-Ability) | Mike Wazowski: Coin Buff — grants random adjacent ally +1 coin on next collection |
| [Game Rules](Game-Rules) | `Game` aggregate, `GameStatus`, domain events, turn flow, `MoveAllPieces`, `MoveAllPiecesCommand` |
| [Coin Spawning](Coin-Spawning) | Spawn schedule per turn, `SpawnCoinsCommand`, `CoinSpawnSchedule`, `CoinsSpawned` event |
| [Game Persistence](Game-Persistence) | EF Core persistence — `GameRecord`, `GameRepository`, JSON columns, `Games` table schema |
| [Bot API](Bot-API) | Game session endpoints — create game, join game, matchmaking queue, read board state, authentication |
| [Bot Starter Kit (C#)](Bot-Starter-Kit) | Self-contained C# example bot — quick start, configuration, game loop walkthrough, strategy guide |
| [SignalR Hub](SignalR-Hub) | `GameHub` at `/hubs/game` — real-time board state push to spectators; `BoardStateUpdated`, `PhaseChanged`, `GameEnded` events; Blazor spectator page at `/spectate/{gameId}` |
| [Matchmaking](Matchmaking) | 1v1 queue-based matchmaking — queue lifecycle, conflict detection, timeout, game result endpoint |
| [Tournament System](Tournament-System) | Round-robin group stage + single-elimination knockout bracket; standings, seeding, byes, and all 6 tournament endpoints |
| [Ranking & Leaderboard](Ranking-and-Leaderboard) | Cumulative ranking points (Win +3 / Draw +2 / Loss +1, max 550), figurine-unlock milestones, and `GET /api/tournament/leaderboard` |
| [Solo Mode — Villain Progression System](Solo-Mode-Villain-Progression) | Solo mode — branching villain tree, piece unlocks, progression per bot, re-challenge mechanics |
| [CPU Villain Opponent](CPU-Villain-Opponent) | Server-controlled villain AI for solo games — greedy strategy, automation loop, the 3 villains & lineups, MediatR dispatch, failure isolation |
| [Admin Panel](Admin-Panel) | Organiser dashboard at `/admin` — create/start tournaments, monitor live games, force-end stuck games, solo progress, leaderboard widget |
| [Live Tournament Dashboard (Grafana)](Grafana-Dashboard) | Grafana live scoreboard backed by SQL Server — `docker compose` setup, auto-provisioned MSSQL data source & dashboard, the 4 tournament panels |
| [API Metrics & Observability (Prometheus)](Prometheus-Metrics) | `ScrambleCoin.Api` `/metrics` endpoint (`prometheus-net`), default HTTP metrics + `scramblecoin_moves_total` counter, Prometheus container, the Grafana "API Health" dashboard, Production guard & dual scrape targets |
| [Log Aggregation (Loki + Promtail)](Log-Aggregation-Loki-Promtail) | Loki (port 3100) + Promtail scraping Serilog JSON file logs into Grafana; the "ScrambleCoin — Logs" dashboard, LogQL cheat-sheet, mixed host/container log access (`api-logs` volume + Web bind-mount) |
| [Release and Deploy](Release-and-Deploy) | CI/CD pipeline (Azure App Service, Web + API), semver, changelog |
| [Deploy to Azure Container Apps (ACA)](Deploy-to-Azure-Container-Apps) | Full-stack event deploy — Web, API, Grafana, Loki, Prometheus on Azure Container Apps; ACR custom images, conditional Loki push sink, deploy runbook |

---

## Quick-start for Bot Developers

1. **Clone the C# starter bot** from `samples/ScrambleCoin.StarterBot/` (or your language of choice once available). See [Bot Starter Kit (C#)](Bot-Starter-Kit) for the full guide.
2. **Point** your bot at the ScrambleCoin server URL (ask the tournament organiser for the address).
3. **Join a game** — choose one of two flows:
   - *Admin-directed:* receive a `gameId` from the organiser, then call `POST /api/games/{gameId}/join` with your 5-piece lineup.
   - *Matchmaking:* call `POST /api/games/queue` with your lineup; poll `GET /api/games/queue/{queueId}` until you are matched. The queue times out after 5 minutes (configurable) — re-queue if you receive a `409` on poll.
4. **Save** the `playerId` and `token` returned — you need both for every subsequent API call.
5. **Poll board state** on each turn — call `GET /api/games/{gameId}/state` with your `X-Bot-Token` header to get the full board, your pieces, opponent pieces, and available coins.
6. **Listen** for turn events on the SignalR hub (`/hubs/game`).
7. **Submit placements** each turn — call `POST /api/games/{gameId}/place` with your `X-Bot-Token` header to place, replace, or skip placement.
8. **Submit moves** each turn — once in `MovePhase`, call `POST /api/games/{gameId}/move` once per on-board piece. PlayerOne must finish all moves before PlayerTwo may act.
9. **Fetch the result** after the game ends — call `GET /api/games/{gameId}/result` with your `X-Bot-Token` to retrieve final scores and the winner.

See the [Bot API](Bot-API) page for full endpoint reference and request/response examples.

For tournament play, poll `GET /api/tournament/{id}/bracket` to discover your `gameId` and token; then interact with each game exactly as described above. See [Tournament System](Tournament-System) for the full tournament workflow.

Key rules to remember:
- Maximum **3 pieces on the board** at any time.
- The game lasts **5 turns** per player; you always go first.
- **Silver coins = 1 pt**, **Gold coins = 3 pts**; highest score wins.
- A forfeit (disconnecting mid-game after lineup submission) counts as a loss.

---

## Piece Movement Guide

### Single-Move Pieces (Classic)

These pieces move **once per turn** with uniform movement constraints:
- **Orthogonal** (Mickey): Move up, down, left, right up to 3 tiles
- **Diagonal** (Minnie): Move diagonally up to 3 tiles
- **AnyDirection** (Donald, Scrooge): Move in any direction up to 3 or 2 tiles
- **Jump** (Goofy): Teleport to any tile up to 3 tiles away
- **Elsa** (Orthogonal): Move up, down, left, right up to 4 tiles; places ice patches on intermediate tiles

### Multi-Step Pieces (Segmented)

These pieces perform **2–3 sequential moves** in a single turn, each with distinct constraints (see [Piece Movement Multi-Step](Piece-Movement-Multi-Step)):
- **Cogsworth**: Any direction 1 tile, then Orthogonal up to 2 tiles
- **Lumiere**: Any direction 1 tile, then Diagonal up to 2 tiles
- **Remy**: Diagonal up to 2 tiles, then Diagonal up to 2 tiles
- **Anna**: Orthogonal 1 tile × 3 (all 3 must be used)
- **Olaf**: Any direction 1 tile × 2 (both must be used)
- **Kristoff**: Diagonal 1 tile × 3 (all 3 must be used)

### Special Movement Rules

- **Charge** (Pumbaa, WALL•E): Slide in a chosen orthogonal direction until blocked
- **Ethereal** (Fairy Godmother, Ursula, Merlin): Pass through obstacles and pieces on intermediate tiles
- **Jump pieces** (Goofy, Nala, Simba, EVE, Daisy, Scar, Rafiki): Completely immune to ice patches from Elsa
- **Ice Patches** (from Elsa): All non-Jump pieces slide one extra tile when landing on ice

---

## Related Resources

- [SCRAMBLECOIN_OVERVIEW.md](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/blob/main/SCRAMBLECOIN_OVERVIEW.md) — authoritative game rules and figurine list
- [GitHub Repository](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin)
- [Changelog](/changelog) — in-app release history at `/changelog`
