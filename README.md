<div align="center">

<img src="assets/screenshots/intro.gif" alt="Mrivia gameplay intro" width="100%" />

# Mrivia

**Decode the Overworld.** A Minecraft-themed browser party game with five compact modes, a cosy lobby, and real-time multiplayer.

</div>

## What this is

Mrivia is a web game project built for short rounds and quick jumps between modes. Pick a game, queue up or share a private room code, and play with other people in the browser. The server owns the round state, so guessing, drawing, scoring, and matchmaking stay in sync across clients.

### Highlights

- Five distinct modes with their own visual identity and rules
- Two lobby presentations: the classic lobby and the Bloom trial lobby
- Matchmaking queue plus private room codes
- Clean URLs for every page (`/lobby`, `/bloom`, `/mrivia`, `/pixelary`, `/recipe`, `/minele`, `/szc`)
- Server-authoritative rounds over Socket.IO
- Environment-only configuration; no credentials live in the repository

## The modes

| Mode | What you do | Players | Still |
|---|---|---:|---|
| **Classic Mrivia** | Race other players to name the shown Minecraft item. Twelve rounds, fastest correct answer takes the lead. | 2–6 | <img src="assets/screenshots/gameplay-classic.png" alt="Classic Mrivia gameplay" width="260" /> |
| **Pixelary** | Draw the secret item while others guess it live on the shared canvas. | 2–6 | <img src="assets/screenshots/gameplay-pixelary.png" alt="Pixelary gameplay" width="260" /> |
| **Recipe Guess** | Read the ingredient list and identify the crafted result. | 2–4 | <img src="assets/screenshots/gameplay-recipe.png" alt="Recipe Guess gameplay" width="260" /> |
| **Minele** | Solve a five-letter Minecraft-themed word puzzle with limited attempts. | 2–4 | <img src="assets/screenshots/gameplay-minele.png" alt="Minele gameplay" width="260" /> |
| **SZC Duel** | A quick 1v1 duel with best-of rounds and instant rematches. | 2 | <img src="assets/screenshots/gameplay-szc-duel.png" alt="SZC Duel gameplay" width="260" /> |

Solo practice pages are also included for Minele and SZC, so the core mechanics can be explored without a room.

## Lobbies

<div align="center">

| Classic lobby | Bloom trial lobby |
|---|---|
| <img src="assets/screenshots/lobby-classic.png" alt="Classic Mrivia lobby" width="520" /> | <img src="assets/screenshots/lobby-bloom.png" alt="Mrivia Bloom trial lobby" width="520" /> |

</div>

Both lobbies expose the same flow: choose a mode, join the matchmaking queue, create a private room, or enter a room code.

## Run locally

Requirements:

- Node.js 18 or newer
- A libSQL-compatible database URL and auth token

Steps:

1. Install dependencies:

   ```sh
   npm install
   ```

2. Set the variables listed in `env.example`. The repository never stores real values. `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, and `COOKIE_SECRET` are required.

3. Start the server:

   ```sh
   npm start
   ```

By default the server listens on `127.0.0.1:5000`. Override `HOST` and `PORT` if you need a different bind address.

## Configuration

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | Yes | libSQL-compatible database URL |
| `DATABASE_AUTH_TOKEN` | Yes | Auth token for the database client |
| `COOKIE_SECRET` | Yes | Secret used to sign session cookies |
| `HOST` | No | Bind address, defaults to `127.0.0.1` |
| `PORT` | No | Bind port, defaults to `5000` |

`.env` and `.env.*` are ignored by Git; only `env.example` is tracked.

## Repository map

| Path | Role |
|---|---|
| `server.js` | Express bootstrap, database adapter, middleware, static file serving |
| `config.js` | Environment validation, mode caps, word pools, shared in-memory state |
| `routes.js` | Auth, profile, score, leaderboard, matchmaking, rooms, clean page routes |
| `socketHandler.js` | Live rooms, chat, matchmaking events, disconnects, reconnects |
| `gameCore.js` | Shared round lifecycle and score handling |
| `modes/` | Mode-specific rules for Classic, Pixelary, Recipe, Minele, and SZC |
| `*.html` | Intro, lobbies, queue, and game pages |
| `recipe_data/` | Item sprites used by Recipe Guess |
| `assets/` | Backgrounds, icons, and gallery images |

## Notes

- This is an unofficial fan project. It is not approved by or associated with Mojang or Microsoft.
- The repository contains source code and assets only. A deployer must provide their own database and cookie secret.
- The source layout keeps game logic separate from page markup so new modes can be added without rewriting the lobby or socket layer.

<div align="center">

**Pick a mode. Enter the lobby. Decode the Overworld.**

</div>
