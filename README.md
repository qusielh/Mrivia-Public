# Mrivia

A web project with Minecraft-themed puzzle and party games.

## Games

- **Classic Mrivia** — race other players to name the Minecraft item first.
- **Pixelary** — draw an item while other players guess what it is.
- **Recipe Guess** — identify the crafted item from its ingredients.
- **Minele** — solve a five-letter word puzzle.
- **SZC Duel** — a 1v1 rock-paper-scissors-style mob duel.

## Run locally

Requirements:

- Node.js 18 or newer
- A libSQL-compatible database URL and auth token

Steps:

1. Install dependencies:

   ```sh
   npm install
   ```

2. Copy the variable names from `env.example` into your environment. `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, and `COOKIE_SECRET` are required.

3. Start the server:

   ```sh
   npm start
   ```

The server binds to `127.0.0.1:5000` by default. Use `HOST` and `PORT` to change the bind address and port.

## Note

This is an unofficial fan project. It is not approved by or associated with Mojang or Microsoft.
