<div align="center">

<img src="assets/logo.webp?v=2" alt="Mrivia" width="300" />

**Trivia & challenging Multiplayer Minigames About MineCraft On the Web!**

<img src="assets/screenshots/intro/mrivia-intro.webp?v=5" alt="The full Mrivia intro cinematic" width="100%" />

</div>

Mrivia is basically Minetrivia — that's where the name comes from. It's my first ever public project, a gift to the Minecraft community as Minecraft is my favorite game, and I wanted to build a place where we as fans can spend fun time together, testing our knowledge and competing to see who is the true fan of MineCraft.

It's pretty straightforward. You open a link, pick a username, and you're in! I hope you have as much fun in there as I did building it.

The five games take ideas you already know from Minecraft — crafting recipes, item categories, mob fights, drawing, and a Wordle board built from Minecraft words — and give each one a clock, a room, and a live scoreboard. You can also enjoy single-player/practice mode for Minele (Wordle) & SZC (basically RPS).

The rail below is the same mode selector from the Bloom lobby, wired to this page. Each tile jumps to that game's section.

<div align="center">

<a href="#classic-mrivia"><img src="assets/screenshots/modes/rail-classic.webp" alt="Classic Mrivia" width="19%" /></a> <a href="#pixelary"><img src="assets/screenshots/modes/rail-pixelary.webp" alt="Pixelary" width="19%" /></a> <a href="#recipe-guess"><img src="assets/screenshots/modes/rail-recipe.webp" alt="Recipe Guess" width="19%" /></a> <a href="#minele"><img src="assets/screenshots/modes/rail-minele.webp" alt="Minele" width="19%" /></a> <a href="#szc-duel"><img src="assets/screenshots/modes/rail-szc.webp" alt="SZC Duel" width="19%" /></a>

</div>

## The front page is the sign-up

<img src="assets/screenshots/intro/signin.webp?v=2" alt="The Mrivia sign-in page over a cherry blossom forest" width="100%" />

Signing up takes one screen: choose a username, add a password if you want one, and press Continue. Leave the password empty and the server generates a key that starts with `MINE_` and shows it once. Don't forget to save your password (or that key) — it's your only way to access your account!

Either way, your account is a username, a credential, and a score. You can change your username once a week. You can change your password whenever you're signed in, from the lobby menu: enter a new one (at least three characters), confirm it, and it takes effect the next time you sign in. The form doesn't ask for the old password — being signed in is enough. The new password replaces the old credential, so if you were using a generated key, that key stops working the moment you save. There's no email reset, so if you sign out without a password and without your key, there is no way back into that account.

The intro cinematic plays when the page loads and keeps repeating until you click anywhere to skip it; the Intro toggle in the corner turns it off for future visits. The animation at the top of this page is the full sequence, start to finish, and it loops too.

## Two lobbies, one set of rooms

Classic keeps the whole lobby on one card: the mode selector across the top, public matchmaking and offline training side by side, private rooms underneath, and the global leaderboard on the right. Solo practice is live for Minele (casual Wordle with no timer) and SZC (a duel against a training bot); the other three are marked coming soon.

<img src="assets/screenshots/lobby/classic.webp" alt="The classic Mrivia lobby with its mode selector and matchmaking panel" width="100%" />

Bloom takes that same lobby and opens up the middle. The rail stays, but the game you picked gets a stage — a live canvas for Pixelary, the three mob cards for SZC — with the queue and room buttons underneath. Nothing changes underneath: same rooms, same players, same server. Bloom only changes what you look at while you wait.

<img src="assets/screenshots/lobby/bloom.webp" alt="The Bloom lobby with its stage and mode rail" width="100%" />

## Finding a match

<img src="assets/screenshots/match/queue.webp" alt="The public matchmaking queue" width="100%" />

Public matchmaking doesn't let you pick a room. You choose a mode, and the server drops you into the first open room with a free seat and starts a two-minute clock. A public match needs at least three players. If the clock runs out with three or more, the game starts with whoever is there. If the room fills first, the timer drops to five seconds — once every seat is taken, there's nothing left to wait for.

SZC skips the queue timer. A duel is two people, so a public SZC room waits for a second player and starts the moment they arrive.

<img src="assets/screenshots/match/private-room.webp" alt="A private room with a SAKURA room code" width="100%" />

A private room works the other way around. You create it, get a code like `SAKURA-4821`, and give that code to the people you want to play with. There's no matchmaking and no queue timer: the room waits until everyone in it has pressed ready, and two players is enough to start. A private room that empties while it's still waiting is cleaned up after thirty seconds, so a host who dropped has time to come back with the code.

## From ready to results

<img src="assets/screenshots/match/waiting.webp" alt="Waiting for players to arrive" width="100%" />

Once the room is locked, everyone is sent to the game page for a short loading window — ten seconds from the public queue, five from a private room — then a five-second countdown and round one. A public SZC duel is the one exception: it skips the loading window and starts the moment the second player joins.

<img src="assets/screenshots/match/countdown.webp" alt="The final seconds of the match countdown" width="100%" />

After that, every mode runs on its own round clock. A round closes when the room has finished with it or the clock reaches zero, and then there's a five-second intermission — three seconds in SZC — to read the score before the next round begins.

<img src="assets/screenshots/match/results.webp" alt="Final standings after a match" width="100%" />

At the end you get the standings. Every point is written to the account before the room is deleted, so a match that ends with half the room gone still pays out everything that was earned. Then it's back to the lobby.

## The five games

All five share the room flow, the chat, and the scoreboard. What changes is what you do with the clock — and that's where each game gets its own personality.

### Classic Mrivia

<img src="assets/screenshots/modes/lead-classic.webp" alt="Classic Mrivia selected in the Bloom lobby" width="100%" />

A category appears and an answer hides behind blanks. One letter is already showing; every eight seconds another one flips over, stopping with one letter still hidden. The round clock is built from the word itself — one eight-second block per letter after the first — so a five-letter answer gives you thirty-two seconds and a nine-letter answer gives you sixty-four. Longer answers get more time, which is the only reason a nine-letter item is fair.

<img src="assets/screenshots/modes/classic-1.webp" alt="A Classic Mrivia round" width="49%" /> <img src="assets/screenshots/modes/classic-2.webp" alt="A later Classic Mrivia round" width="49%" />

The first correct guess is worth 160 points, and each solver after that takes 20 less, down to a floor of 20. There are twelve rounds, and the guess has to match exactly, so "pickaxe" is an answer and "diamond pickaxe" is a chat message.

### Pixelary

<img src="assets/screenshots/modes/lead-pixelary.webp" alt="Pixelary selected in the Bloom lobby" width="100%" />

Everyone gets one turn with the brush. The painter sees the word; the rest of the room sees an empty canvas and types guesses into chat. A correct guess is 120 points for the guesser and 30 for the painter, which is why a painter with a loud room does well. Each turn lasts two minutes. If the painter hasn't drawn a single stroke after the first minute, the room skips the turn and moves on. A full room is six turns, one per player.

<img src="assets/screenshots/modes/pixelary.webp" alt="Pixelary with a drawing in progress and guesses in chat" width="100%" />

### Recipe Guess

<img src="assets/screenshots/modes/lead-recipe.webp" alt="Recipe Guess selected in the Bloom lobby" width="100%" />

A crafting grid starts with one ingredient and adds another every seven seconds. You're naming the item that comes out, not the ingredients. Two ingredients means a fourteen-second round; six means forty-two. A confident early guess can beat someone who actually knows the recipe — that's the fun of it.

<img src="assets/screenshots/modes/recipe-1.webp" alt="Recipe Guess with the grid filling in" width="49%" /> <img src="assets/screenshots/modes/recipe-2.webp" alt="A finished Recipe Guess board" width="49%" />

The first correct answer is worth 200 points, then 150, 100, and 50. The match runs for eight rounds.

### Minele

<img src="assets/screenshots/modes/lead-minele.webp" alt="Minele selected in the Bloom lobby" width="100%" />

Each round picks a word between three and seven letters, and every player gets a board. The room moves through the rows together: when everyone still guessing has submitted, or the ninety-second row clock runs out, the row closes for the whole room and the next one opens. You can't run ahead, and you can't sit on a row without spending it.

<img src="assets/screenshots/modes/minele-1.webp" alt="A Minele board" width="49%" /> <img src="assets/screenshots/modes/minele-2.webp" alt="A later Minele row" width="49%" />

Green is the right letter in the right place; orange is the right letter in the wrong place. A three-letter word gives you four attempts; longer words give you one per letter. The match runs for four rounds, and solving earlier pays more: 200, 150, 100, 50.

### SZC Duel

<img src="assets/screenshots/modes/lead-szc.webp" alt="SZC Duel selected in the Bloom lobby" width="100%" />

A duel is two players, three mobs, and thirty seconds to choose. Skeleton beats creeper, creeper beats zombie, zombie beats skeleton. Neither choice is visible until both are locked in, so there's nothing to read and nothing to counter — you pick, and then you find out.

<img src="assets/screenshots/modes/szc-1.webp" alt="Waiting for an SZC opponent" width="100%" />

<img src="assets/screenshots/modes/szc-2.webp" alt="Choosing a mob in SZC" width="100%" />

<img src="assets/screenshots/modes/szc-3.webp" alt="SZC late in a duel" width="49%" /> <img src="assets/screenshots/modes/szc-4.webp" alt="The SZC winner screen" width="49%" />

It's best of five: first to three round wins takes the duel, and a tie replays the round. The winner gets 250 points; the loser gets nothing.

## When someone disconnects

<div align="center">

<img src="assets/screenshots/status/away.webp" alt="A scoreboard card marked DISCONNECTED with the score still on it" width="422" />

</div>

A disconnect during a match happens when the connection between your browser and the server drops. Wi-Fi blips, the laptop sleeps, the browser crashes, or you close the tab. The server sees the socket close and marks your scoreboard card DISCONNECTED instead of deleting you from the match.

The match keeps going, and your score stays exactly where it was — the badge sits on the name, and the total does not move. If the round was waiting on you, the server checks the rest of the room and moves on as soon as everyone else is done; it won't hold five people because one browser vanished. In Pixelary, a painter who drops hands the turn to the next painter. If the whole room empties, the server saves every score and closes it.

To come back, reload the game page while the match is still running. A signed cookie still points at the room, so the reload puts you back in the same seat. The badge clears, a system message says you reconnected, and you drop back into the match wherever it is, with your score intact. If the match ended while you were away, the room is gone and the link takes you back to the lobby.

SZC is the exception. A duel can't wait, so the moment you drop, your score goes to zero and a bot starts picking random mobs for you. If you make it back before the duel ends, you can take the controls again, but the points you lost are gone.

In the other four modes, going quiet is treated the same way. If you don't guess in a Classic or Recipe round, submit a Minele row, or draw or guess in Pixelary, the server marks you DISCONNECTED when that round or row closes. Your score and seat stay put, and your next action clears the badge. The rules panel calls it AFK; the state is the same because the effect on the room is the same.

<div align="center">

<img src="assets/screenshots/status/left.webp" alt="A scoreboard card marked LEFT next to a player who stayed" width="426" />

</div>

Hitting Leave Arena is the permanent version. The card says LEFT, the seat is closed for the rest of the match, and you can't submit guesses to that room anymore. The points you already earned still count — the server pays every score before the room is deleted. In SZC, leaving zeroes your score instead, because a forfeit shouldn't pay.

If you close the tab while you're still in a public queue, you're just removed from the queue; if that empties the room, the room is deleted. An empty private waiting room waits thirty seconds for someone to come back before it's cleaned up.

## Names, chat, and the rules panel

<img src="assets/screenshots/safety/rules-1.webp" alt="The first half of the rules and notices panel" width="100%" />

The account is a username, a credential, and a score. A credential is either a password you chose or the `MINE_` key the server generated for you. Usernames are three to sixteen characters — letters, numbers, single spaces, underscores — and you can change yours once a week. Every rename is logged, so the leaderboard can follow you without letting you erase the history behind a name.

Chat goes through a filter that normalizes leetspeak before it checks for anything, and a whitelist keeps real Minecraft words from being caught by accident. The filter runs on guesses too, so a wrong answer can't smuggle anything through.

<img src="assets/screenshots/safety/rules-2.webp" alt="The rest of the rules and notices panel" width="100%" />

Please give the rest of the panel one read. Don't share personal details, don't trust anyone claiming to speak for the game, and report someone with a screenshot that clearly shows their name and the message. It also settles the two questions I get most: guess "pickaxe", not "diamond pickaxe", and yes, you can install the site to your phone's home screen and play fullscreen.

## What the hosted site adds

<img src="assets/screenshots/extras/command-rack.webp" alt="The Command Rack menu" width="100%" />

This repository is the game, not the entire website. The hosted version adds the support layer around it: announcements, a feedback form, player reports, one-on-one support, and the Hall of Legends leaderboard. Those are community management, not gameplay, so they stay out of this repo.

<img src="assets/screenshots/extras/inbox.webp" alt="The official inbox" width="100%" />

The tour screenshots come from the hosted build, which is why the menus show pages this repo doesn't include. Everything before this section — both lobbies, the rooms, all five games, the scoring, the leaderboard — is here and playable.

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

## Run it locally

You need Node 18 or newer and a libSQL database. A local file is fine.

```sh
npm install
npm start
```

Put `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, and `COOKIE_SECRET` in your environment before starting; `env.example` lists the names. `HOST` and `PORT` are optional and default to `127.0.0.1:5000`. The server checks for the first three at startup and refuses to boot without them, even when the database is a local file.

Open `http://127.0.0.1:5000` and register. Tables are created on first boot, so an empty database is all you need, and `npm test` runs a syntax check over the server files.

<div align="center">

<img src="assets/screenshots/intro/title.webp" alt="The Mrivia title splash" width="70%" />

Pick a mode, send the link to a friend, and see who actually knows their recipes.

<sub>Unofficial fan project. Not affiliated with Mojang or Microsoft.</sub>

</div>
