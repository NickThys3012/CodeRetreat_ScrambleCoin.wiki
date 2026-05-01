# ScrambleCoin Wiki

> **Last updated:** issues #5, #6, #7, #8, #9, #10, #11, #13, #18, #35, #36 — Board & Tile model · Piece model · Game aggregate · Turn phases · Coin spawning · Piece placement & replace · Basic movement & coin collection · MudBlazor UI · Release pipeline · EF Core game persistence · CoinSpawnService automation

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
| [Game Rules](Game-Rules) | `Game` aggregate, `GameStatus`, domain events, turn flow, `MoveAllPieces`, `MoveAllPiecesCommand` |
| [Coin Spawning](Coin-Spawning) | Spawn schedule per turn, `SpawnCoinsCommand`, `CoinSpawnSchedule`, `CoinsSpawned` event |
| [Game Persistence](Game-Persistence) | EF Core persistence — `GameRecord`, `GameRepository`, JSON columns, `Games` table schema |
| [Release and Deploy](Release-and-Deploy) | CI/CD pipeline, semver, changelog |

---

## Quick-start for Bot Developers

> Full bot API documentation will be added once the Bot REST API and SignalR Hub are implemented.

1. **Clone** your bot starter template (language of your choice).
2. **Point** your bot at the ScrambleCoin server URL (ask the tournament organiser for the address).
3. **Register** your bot — send a `POST /api/bots/register` with your bot name and team token.
4. **Submit a lineup** before each game starts — choose exactly **5 pieces** from the available figurines.
5. **Listen** for turn events on the SignalR hub (`/hubs/game`).
6. **Send moves** in response to each `TurnStarted` event — you have a fixed time window to respond.

Key rules to remember:
- Maximum **3 pieces on the board** at any time.
- The game lasts **5 turns** per player; you always go first.
- **Silver coins = 1 pt**, **Gold coins = 3 pts**; highest score wins.
- A forfeit (disconnecting mid-game after lineup submission) counts as a loss.

---

## Related Resources

- [SCRAMBLECOIN_OVERVIEW.md](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin/blob/main/SCRAMBLECOIN_OVERVIEW.md) — authoritative game rules and figurine list
- [GitHub Repository](https://github.com/NickThys3012/CodeRetreat_ScrambleCoin)
- [Changelog](/changelog) — in-app release history at `/changelog`
