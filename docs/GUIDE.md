# The deeper guide

This is the longer version of the [README](../README.md) — the account rules, the intro, the rooms, what happens when someone drops, and how the server works. If you just want the tour, the README is the place to start.

## The intro

The home page plays the intro once, then fades smoothly to the sign-in screen after a few seconds. If you'd rather skip straight in, click anywhere. The Intro toggle in the corner turns it off for future visits.

The animation at the top of the README is the full sequence, start to finish, at native 1920×1080, and it loops. It has 676 frames, each a full-canvas opaque VP8 WebP image held for 17 ms, for about 6.8 MB total. Every frame is a keyframe with no alpha channel: transparent or delta-compressed 1080p WebP frames make Chrome use a slow blended decode path, while opaque frames finish decoding in roughly 20 ms. Chrome's image-animation scheduler still paces an animated `<img>` at roughly 34 frames a second on a 60 Hz display by alternating 17 ms and 33 ms frames, with an occasional 50 ms frame. That is a browser scheduling limit, not decode cost; the constant 17 ms duration avoids the longer stalls that the alternating 16/17 ms timing produced. The landing-page intro is separate: it still plays once and fades to sign-in, and the README copy does not change that.

The five mode-rail cards below the intro are the Bloom lobby's selected-state buttons. They are 343×126 RGBA WebP tiles with the dark rectangular backdrop removed and the corners masked to the fitted rounded border, so only the glowing rounded card sits on the page at any width; the crop leaves the border's anti-aliased edge intact and keeps the same tile size for all five modes.

## Accounts and signing in

Signing up takes one screen: choose a username, add a password if you want one, and press Continue. Leave the password empty and the server generates a key that starts with `MINE_` and shows it once. The key works as your password, so keep it somewhere safe. There is no email reset, so if you sign out without a password and without your key, there is no way back into that account.

- **Usernames** are three to sixteen characters: letters, numbers, single spaces, and underscores. You can change your username from the lobby menu once a week. Every rename is logged, so the leaderboard can follow you without letting you erase the history behind a name.
- **Passwords** can be changed whenever you're signed in, from the lobby menu: enter a new one (at least three characters), confirm it, and it takes effect the next time you sign in. The form doesn't ask for your old password because being signed in is enough.
- **Generated keys** work like a password. When you save a new password, it replaces the old credential, so a generated `MINE_` key stops working the moment you save.
- **Storage:** sessions live in signed cookies, and custom passwords are stored as a keyed HMAC rather than plain text.

## Rooms and matchmaking

### Public matchmaking

Public matchmaking doesn't let you pick a room. You choose a mode, and the server drops you into the first open room with a free seat and starts a two-minute clock. A public match needs at least three players. If the clock runs out with three or more, the game starts with whoever is there. If the room fills first, the timer drops to five seconds, because once every seat is taken there's nothing left to wait for.

SZC skips the queue timer. A duel is two people, so a public SZC room waits for a second player and starts the moment they arrive.

### Private rooms

A private room works the other way around. You create it, get a code like `SAKURA-4821`, and give that code to the people you want to play with. There's no matchmaking and no queue timer: the room waits until everyone in it has pressed ready, and two players is enough to start. A private room that empties while it's still waiting is cleaned up after thirty seconds, so a host who dropped has time to come back with the code.

### From ready to results

Once the room is locked, everyone is sent to the game page for a short loading window — ten seconds from the public queue, five from a private room — then a five-second countdown and round one. SZC is the exception: both public and private duels skip the loading window and countdown, and start the moment the second player joins.

After that, every mode runs on its own round clock. A round closes when the room has finished with it or the clock reaches zero, and then there's a five-second intermission — three seconds in SZC — to read the score before the next round begins.

At the end you get the standings. Every point is written to your account before the room is deleted, so a match that ends with half the room gone still pays out everything that was earned. Then it's back to the lobby.

### Room sizes

Classic and Pixelary hold up to six players, Recipe Guess and Minele hold four, and SZC is two. Rooms live in memory, not in the database.

## Disconnecting, going AFK, and leaving

A disconnect during a match happens when the connection between your browser and the server drops — Wi-Fi blips, the laptop sleeps, the browser crashes, or you close the tab. The server sees the socket close and marks your scoreboard card DISCONNECTED instead of deleting you from the match.

The match keeps going, and your score stays exactly where it was — the badge sits on the name, and the total does not move. If the round was waiting on you, the server checks the rest of the room and moves on as soon as everyone else is done; it won't hold five people because one browser vanished. In Pixelary, a painter who drops hands the turn to the next painter. If the whole room empties, the server saves every score and closes it.

To come back, reload the game page while the match is still running. A signed cookie still points at the room, so the reload puts you back in the same seat. The badge clears, a system message says you reconnected, and you drop back into the match wherever it is, with your score intact. If the match ended while you were away, the room is gone and the link takes you back to the lobby.

SZC is the exception. A duel can't wait, so the moment you drop, your score goes to zero and a bot starts picking random mobs for you. If you make it back before the duel ends, you can take the controls again, but the points you lost are gone.

In the other four modes, going quiet is treated the same way. If you don't guess in a Classic or Recipe round, submit a Minele row, or draw or guess in Pixelary, the server marks you DISCONNECTED when that round or row closes. Your score and seat stay put, and your next action clears the badge. The rules panel calls it AFK; the state is the same because the effect on the room is the same.

Hitting Leave Arena is the permanent version. The card says LEFT, the seat is closed for the rest of the match, and you can't submit guesses to that room anymore. The points you already earned still count — the server pays every score before the room is deleted. In SZC, leaving zeroes your score instead, because a forfeit shouldn't pay.

If you close the tab while you're still in a public queue, you're just removed from the queue; if that empties the room, the room is deleted. An empty private waiting room waits thirty seconds for someone to come back before it's cleaned up.

## Names, chat, and the rules panel

Chat goes through a filter that normalizes leetspeak before it checks for anything, and a whitelist keeps real Minecraft words from being caught by accident. The filter runs on guesses too, so a wrong answer can't smuggle anything through.

The rules panel itself is worth one read in the game. It asks you not to share personal details, not to trust anyone claiming to speak for the game, and to report someone with a screenshot that clearly shows their name and the message. It also settles the two questions I get most: guess "pickaxe", not "diamond pickaxe", and yes, you can install the site to your phone's home screen and play fullscreen.

## The five games

The rules, clocks, and scoring for each game are in the [README](../README.md#the-five-games).

## What the hosted site adds

This repository is the game, not the entire website. The hosted version adds the support layer around it: announcements, a feedback form, player reports, one-on-one support, and the Hall of Legends leaderboard. Those are community management, not gameplay, so they stay out of this repo.

The tour screenshots come from the hosted build, which is why the menus show pages this repo doesn't include. Everything before that section — both lobbies, the rooms, all five games, the scoring, the leaderboard — is here and playable.

## Under the hood

The browser doesn't decide anything that matters. It sends a guess, a stroke, or a ready signal, and the server decides what's true: which word was picked, who got there first, what it's worth, and when the round ends. There's no client-side scoreboard to edit in dev tools.

The front end is hand-written HTML, CSS, and JavaScript, one file per screen, with no build step and no JavaScript framework; Bootstrap supplies the stylesheet. Behind it is a single Node process: Express serves the pages and a small JSON API, Socket.IO carries everything that happens inside a room, and a shared engine walks each room through waiting, countdown, rounds, intermission, and results. The mode files implement only the parts that are actually different — picking the word, setting the clock, checking a guess, paying it out.

```text
server.js          boot, database, static files
routes.js          accounts, sessions, rooms, scores, pages
socketHandler.js   joining, readying, guesses, strokes, dropping
gameCore.js        waiting -> countdown -> rounds -> intermission -> results
modes/             one file per game
```

Sessions live in signed cookies, and custom passwords are stored as a keyed HMAC rather than plain text. Rooms are capped at six players for Classic and Pixelary, four for Recipe and Minele, and two for SZC, and they live in memory rather than in the database. Empty public rooms are deleted immediately; an empty private waiting room gets a thirty-second grace period. Scores are written to the database before a room is removed.

Pages have clean URLs — `/lobby`, `/bloom`, `/mrivia`, and so on — and the old `.html` addresses redirect permanently, so old bookmarks still work.

## Running it locally

You need Node 18 or newer and a libSQL database. A local file is fine.

```sh
npm install
npm start
```

Put `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, and `COOKIE_SECRET` in your environment before starting; `env.example` lists the names. `HOST` and `PORT` are optional and default to `127.0.0.1:5000`. The server checks for the first three at startup and refuses to boot without them, even when the database is a local file.

Open `http://127.0.0.1:5000` and register. Tables are created on first boot, so an empty database is all you need, and `npm test` runs a syntax check over the server files.

For maintainers, the project state, decisions, and verification history live in the [documentation index](INDEX.md).
