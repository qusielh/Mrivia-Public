# Project Rules

## Purpose

This repository contains the Mrivia website and game logic: sign-in, intro, classic and bloom lobbies, all game modes, and the backend that supports them. It must not contain personal data, secrets, admin tools, payment or blockchain content, or private links.

## Stack

- Language: JavaScript and HTML with static JSON data
- Runtime: Node.js 18 or newer
- Framework: Express 5 and Socket.IO 4
- Package manager: npm
- Database: libSQL-compatible database configured by environment variables
- Key libraries: @libsql/client, cookie-parser, cors, sqlite, sqlite3

## Commands

| Task | Command |
|---|---|
| Install | `npm install` |
| Start | `npm start` |
| Syntax check | `node --check server.js` |

## Conventions

- Keep game rules in `gameCore.js` or the matching file under `modes/`.
- Keep deployment values in environment variables listed in `env.example`.
- Do not commit `.env`, tokens, database URLs, cookie secrets, logs, build outputs, or temporary files.

## Boundaries

- No personal pages, social links, biographies, payment or blockchain flows, admin pages, or invented community names.
- No secrets or personal information in code, docs, commit messages, or git metadata.
- Never force-push `main` without explicit owner authorization.
