<div align="center">

<a href="assets/screenshots/intro/mrivia-intro.mp4">
  <img src="assets/screenshots/intro/intro-title.webp" alt="Mrivia intro title screen" width="100%" />
</a>

# Mrivia

**Decode the Overworld.**

A cosy, real-time Minecraft party game that lives in a browser tab.
Five modes. Two lobbies. No email, no download.

<sub>Click the frame to watch the 11-second intro with sound. The video holds on its last frame.</sub>

</div>

---

Mrivia is a small multiplayer game for people who know their way around a crafting table. You pick a mode, land in a room with other players, and race them: name the item, guess the recipe, draw the mob, solve the word, or win the duel. Rounds are short. Rematches are one click away. Nobody has to make an account with an email address.

Everything you see is driven by the server. The browser sends a guess, a stroke, or a ready signal, and the server decides what is true: what the word is, who guessed first, how many points that is worth, and when the round ends. There is no client-side scoreboard to fudge.

Jump to: [the modes](#the-five-modes) · [rooms](#the-queue-and-private-rooms) · [safety](#safety-and-privacy) · [running it](#run-it-locally)

## What Mrivia is

Five games share one shell:

| | Mode | You are doing | Seats |
|---|---|---|---:|
| 🧊 | **Classic Mrivia** | Racing to name the Minecraft item behind the mask | 2–6 |
| ✏️ | **Pixelary** | Drawing your word while everyone else guesses | 2–6 |
| ✨ | **Recipe Guess** | Reading a crafting grid and naming what it makes | 2–4 |
| 🔡 | **Minele** | Solving a word puzzle against the same rows as everyone else | 2–4 |
| ⚔️ | **SZC Duel** | Creeper, zombie, skeleton. Best of five, first to three | 2 |

Two lobbies present those modes in different clothes. A public queue fills rooms for you. A private room code lets you play with people you actually know. Two of the modes also have a solo practice page, so you can learn the rules without an audience.

## Your first minute

The front page is the whole sign-up: one name, one optional key.

<img src="assets/screenshots/intro/gate.webp" alt="Mrivia sign-in card: username and key" width="64%" />

Pick any username you like. Type a password if you want one, or leave the field blank and Mrivia generates a key for you, starting with `MINE_`. That key is shown once. Save it, because it is the only way back into the account. There is no email recovery, no security question, and no personal detail to leak, which is exactly the trade: keep the key safe and the account is yours.

That intro sequence plays on the front page and can be skipped with a click. After it, you land in a lobby, and the only decision left is what to play.

## Two lobbies

Both lobbies talk to the same server and the same rooms. They are two ways of looking at the same party, and you can switch whenever you feel like it.

**The classic lobby** is the original hall: a mode rail, a matchmaking button, solo practice where it exists, room creation, the global leaderboard, and a menu with your account tools.

<img src="assets/screenshots/lobby/classic-lobby.webp" alt="Classic Mrivia lobby with five mode buttons" width="66%" />

**Bloom** is the theatre version. The mode rail sits on the left, and the stage in the middle previews whatever you have selected: a live drawing canvas for Pixelary, a mob trio for SZC. The same two buttons wait underneath: queue up, or open a private room.

<img src="assets/screenshots/lobby/bloom-stage.webp" alt="Bloom lobby stage showing the Pixelary preview" width="100%" />

Same rooms, same players, different lighting. Bloom is where the game got its garden.

## The queue and private rooms

There are two ways into a match, and they behave differently on purpose.

<img src="assets/screenshots/matchmaking/queue.webp" alt="Public matchmaking queue at two of six players" width="100%" />

**The public queue** drops you into a room that is still filling. That room has a two-minute clock. If enough players are seated when it runs out, the match starts. If fewer than three made it, the room dissolves and everyone returns to the lobby to try again. A room that fills to its seat cap does not wait around: the clock drops to five seconds and the match begins. SZC skips the queue entirely, since a duel only needs two people.

<img src="assets/screenshots/matchmaking/private-room.webp" alt="Private room showing a SAKURA room code and ready button" width="100%" />

**A private room** is the opposite. You create it, get a code in the shape of `SAKURA-1234`, and share it however you like. There is no start timer and no minimum beyond two players. The match begins when every single person in the room has pressed ready. If someone wanders off, nothing starts, which is the point.

## How a match runs

<img src="assets/screenshots/match/waiting.webp" alt="Waiting for players screen" width="80%" />

Once a room is locked, the arena loads and the room waits ten seconds for everyone to arrive. Then a five-second countdown, and the first round begins.

<img src="assets/screenshots/match/countdown.webp" alt="Start of the match countdown" width="64%" />

Rounds follow each other with a short breather in between: five seconds of intermission, three in SZC, long enough to read the new score and complain about it. When the last round closes, the final standings appear:

<img src="assets/screenshots/match/champion.webp" alt="Match over screen with final standings" width="56%" />

Scores are written to the database before the room is torn down, so a match that ends badly still counts. Then it is back to the lobby for another one.

## The five modes

### Classic Mrivia

The one that started it. A category appears, the answer arrives masked, and the clock starts ticking. One letter is already showing, and another unlocks every eight seconds until only one is left. Longer words get more time, because the round clock is built from the word itself.

<img src="assets/screenshots/modes/classic/classic-1.webp" alt="Classic Mrivia round showing the word equipment" width="49.5%" /> <img src="assets/screenshots/modes/classic/classic-2.webp" alt="Classic Mrivia round revealing the word harness" width="49.5%" />

Speed pays: the first correct answer takes 160 points, then 140, 120, and down in steps of twenty to a floor of 20. Twelve rounds, and the answer has to match exactly, so type fast and spell it right the first time.

### Pixelary

<img src="assets/screenshots/modes/pixelary/pixelary-1.webp" alt="Pixelary drawing canvas with a live guess feed" width="100%" />

Everyone gets the canvas exactly once. The painter sees the word and draws; everybody else types guesses into the chat and watches the strokes appear. Each correct guess is worth 120 to the guesser, and the painter quietly collects 30 for every person they manage to reach. A turn lasts two minutes, and a painter who never touches the canvas for a full minute gets marked away so the room is not held hostage.

### Recipe Guess

<img src="assets/screenshots/modes/recipe/recipe-1.webp" alt="Recipe Guess grid with one ingredient revealed" width="49.5%" /> <img src="assets/screenshots/modes/recipe/recipe-2.webp" alt="Recipe Guess with a solver and a completed grid" width="49.5%" />

A crafting grid fills in one ingredient at a time, every seven seconds, and the round is exactly as long as the recipe needs. Two ingredients? Fourteen seconds. Six? Forty-two. You are guessing the finished item, not the ingredients, so a lucky early guess is worth real points: 200 for first, then 150, 100, 50.

### Minele

<img src="assets/screenshots/modes/minele/minele-1.webp" alt="Minele board with a solved six-letter word" width="49.5%" /> <img src="assets/screenshots/modes/minele/minele-2.webp" alt="Minele board showing a full round of guesses" width="49.5%" />

A word between three and seven letters, and a shared row track: everyone guesses into the same grid, so you can watch somebody else burn an attempt on a word you were about to try. You get as many attempts as the word has letters, with a floor of four for the short ones, and ninety seconds per attempt. Green means right letter, right place. Orange means right letter, wrong place. Four rounds, scored 200 / 150 / 100 / 50.

### SZC Duel

<img src="assets/screenshots/modes/szc/szc-waiting.webp" alt="Waiting for an SZC opponent" width="100%" />

Two players, thirty seconds to choose, and a rule that is older than any of us: skeleton beats creeper, creeper beats zombie, zombie beats skeleton.

<img src="assets/screenshots/modes/szc/szc-choosing.webp" alt="SZC choosing phase with three mob cards" width="100%" />

Both picks stay hidden until both players lock in, so there is no counter-picking, only nerve. First to three round wins takes the duel, with a hard cap of five rounds. The champion banks a flat 250.

<img src="assets/screenshots/modes/szc/szc-round-four.webp" alt="SZC round four with three wins on the board" width="49.5%" /> <img src="assets/screenshots/modes/szc/szc-champion.webp" alt="SZC champion screen with a 250 point reward" width="49.5%" />

Minele and SZC both have solo practice pages if you would rather learn the rules against a bot first.

## When someone drops

Real rooms lose people. Mrivia treats a closed tab and a deliberate exit as two different things.

<img src="assets/screenshots/status/disconnected.webp" alt="Player marked disconnected in the scoreboard" width="60%" />

**Disconnected** means the seat is still yours. You stop being waited on, the round moves on without you, and your score stays on the board. Coming back is automatic: submit an answer, draw a stroke, pick a mob, and the badge clears. This is also what happens if you go quiet for long enough, which is a kinder way of saying AFK.

<img src="assets/screenshots/status/left.webp" alt="Player marked as having left the match" width="60%" />

**Left** means you pressed Leave Arena. That seat is gone for the rest of the match, and the game will not pretend otherwise. Whatever you scored still gets saved, because you earned it before you walked out.

## Safety and privacy

<img src="assets/screenshots/safety/rules-banner.webp" alt="Rules and notices panel with chat safety guidelines" width="100%" />

The account model is deliberately thin. A username, a key, and a score. No email, no real name, no birthday, nothing that would be worth stealing. Usernames are limited to letters, numbers, single spaces, and underscores, three to sixteen characters. Chat is plain text with a filter on top.

Chat and usernames pass through a profanity filter that normalizes leet substitutions before it looks for matches, so swapping letters for numbers or symbols does not get past it. A whitelist protects real Minecraft words that happen to contain unfortunate substrings, because a game about mining should not ban the word "glass".

Changing your username is allowed once a week, and every change is recorded. The in-game rules are short and worth reading once: do not share personal details, do not trust anyone who claims to represent the game, and report bad behaviour with a screenshot that shows both the name and the message.

<img src="assets/screenshots/safety/rules-notes.webp" alt="Rules panel covering gameplay notes and mobile install" width="62%" />

The same panel also explains two things people ask about constantly: word pools ignore material prefixes, so you guess "pickaxe" rather than "diamond pickaxe", and the site can be installed to a phone home screen for a fullscreen game with no browser chrome.

## What the live site adds

This repository is the game, not the whole website. The hosted version runs a few extra pieces on top, and they are intentionally absent here because they are moderation and support tooling rather than gameplay.

<img src="assets/screenshots/extras/command-rack.webp" alt="Command Rack menu with inbox, feedback, report and support" width="34%" />

The hosted Command Rack adds an **Official Inbox** for announcements, **Send Feedback**, **Report a Player**, and **Direct Support** on top of the account tools that ship in this repo. Reports and support threads land in a moderation console that is not part of this repository. The ban checks that back it are already wired into the server, so a suspended account or a locked device is refused at the door.

The public build keeps the parts a player actually needs: accounts, rooms, all five modes, scoring, and the leaderboard. Everything shown before this section is real and playable here. Only the support layer is missing.

<img src="assets/screenshots/extras/inbox.webp" alt="Official Inbox with announcement letters" width="76%" />

## Under the hood

Mrivia is one Node process. Express serves the pages and the small JSON API, Socket.IO carries everything that happens inside a room, and every round is advanced by a shared engine rather than by the mode pages themselves.

```text
server.js          boot, database client, middleware, static files
  ├─ config.js     env validation, seat caps, round counts, word pools
  ├─ routes.js     accounts, sessions, rooms, scores, leaderboard, pages
  ├─ socketHandler.js  room join, ready, guesses, strokes, leave, disconnect
  ├─ gameCore.js   waiting → countdown → rounds → intermission → results
  └─ modes/        mode0..mode4, one file per game and its scoring
```

A room is created by the matchmaking route or by a room code, then handed to `gameCore`, which walks it through the phases and calls into the mode handler for the parts that are actually different: which word to pick, how long the round runs, what counts as a correct guess, and what it pays.

**Accounts.** Signed cookies carry the session: the account, the current room, and a device marker. Passwords are stored as an HMAC of the password keyed by `COOKIE_SECRET`, never in plain text. Generated keys follow the `MINE_` format and are shown exactly once.

**Rooms.** Seat caps are six for Classic and Pixelary, four for Recipe and Minele, two for SZC. Classic runs twelve rounds, Recipe eight, Minele four, SZC up to five, and Pixelary hands every player exactly one turn at the canvas. Rooms live in memory, sweeps clean up the ones nobody came back to, and scores are flushed to the database before a room is deleted.

**The surface.** Everything a client can ask for, in one place:

| Kind | Endpoints and events |
|---|---|
| Pages | `/`, `/lobby`, `/bloom`, `/queue`, `/mrivia`, `/pixelary`, `/recipe`, `/minele`, `/szc`, `/minele-solo`, `/szc-solo` |
| HTTP | `/api/auth/check-or-register`, `/api/auth/login`, `/api/auth/logout`, `/api/user/profile`, `/api/user/change-password`, `/api/user/change-username`, `/api/matchmaking/join`, `/api/rooms/create`, `/api/rooms/join`, `/api/score/update`, `/api/leaderboard`, `/api/user/rank` |
| Client → server | `join_match`, `player_ready`, `submit_guess`, `szc_submit_choice`, `draw_stroke`, `clear_canvas`, `undo_stroke`, `player_leave_match`, `leave_queue` |
| Server → client | `game_waiting_tick`, `game_countdown_tick`, `round_init`, `clock_tick`, `leaderboard_update`, `chat_message`, `round_intermission`, `game_over` |

**Scoring**, for the record:

| Mode | Points |
|---|---|
| Classic | 160, 140, 120 … down to a floor of 20 by answer order |
| Pixelary | 120 per correct guess, plus 30 to the painter for each |
| Recipe | 200 / 150 / 100 / 50 by answer order |
| Minele | 200 / 150 / 100 / 50 by solve order |
| SZC | 250 flat to the duel winner |

Clean URLs are the real routes. The old `.html` addresses redirect permanently, so bookmarks from before the rename keep working.

## Run it locally

You need Node.js 18 or newer and a libSQL-compatible database. A local file works fine for development.

```sh
npm install
```

Copy the variable names from `env.example` into your environment and fill them in:

| Variable | Required | What it does |
|---|---|---|
| `DATABASE_URL` | Yes | libSQL URL, for example `file:local.db` |
| `DATABASE_AUTH_TOKEN` | Yes | Database token. The server refuses to boot without one, even for a local file |
| `COOKIE_SECRET` | Yes | Signs session cookies and keys password hashes |
| `HOST` | No | Bind address, defaults to `127.0.0.1` |
| `PORT` | No | Bind port, defaults to `5000` |

```sh
npm start
```

Then open `http://127.0.0.1:5000`. The first account you register is a normal player account; there is no seeded admin.

`npm test` runs a syntax check across the server files. Tables are created on first boot, so an empty database is all you need.

<div align="center">

**Pick a mode. Enter the lobby. Decode the Overworld.**

<sub>Mrivia is an unofficial fan project. Not an official Minecraft product, not approved by or associated with Mojang or Microsoft.</sub>

<sub>Released under the ISC license. See <a href="LICENSE">LICENSE</a>.</sub>

</div>
