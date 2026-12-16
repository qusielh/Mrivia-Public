<div align="center">

<img src="assets/logo.webp" alt="Mrivia" width="300" />

### Decode the Overworld.

**Five Minecraft minigames. One browser tab. One scoreboard.**

<a href="assets/screenshots/intro/mrivia-intro.mp4"><img src="assets/screenshots/intro/mrivia-intro.webp" alt="The Mrivia title sequence" width="100%" /></a>

<sub>That's the opening cinematic at sixty frames a second. Click it for the full-size video.</sub>

</div>

Mrivia takes the arguments you already have on a Minecraft server — what does this craft into, who can actually draw, which mob beats which — and gives them a clock and a scoreboard. Five games, one lobby, one tab.

The install is opening a link and typing a name. The tutorial is the first round. And a public room usually fills while you're still explaining the rules to whoever you're on call with.

That row below is the mode rail from the Bloom lobby, and it works here too. Pick a game and it drops you into its section.

<div align="center">

<a href="#classic-mrivia"><img src="assets/screenshots/modes/rail-classic.webp" alt="Classic Mrivia" width="19%" /></a> <a href="#pixelary"><img src="assets/screenshots/modes/rail-pixelary.webp" alt="Pixelary" width="19%" /></a> <a href="#recipe-guess"><img src="assets/screenshots/modes/rail-recipe.webp" alt="Recipe Guess" width="19%" /></a> <a href="#minele"><img src="assets/screenshots/modes/rail-minele.webp" alt="Minele" width="19%" /></a> <a href="#szc-duel"><img src="assets/screenshots/modes/rail-szc.webp" alt="SZC Duel" width="19%" /></a>

</div>

## The front page is the sign-up

A username, a password field you can leave empty, and Continue. Skip the password and Mrivia mints a key that starts with `MINE_` and shows it exactly once. That key is the account, so put it somewhere you'll find it later.

<img src="assets/screenshots/intro/signin.webp" alt="The Mrivia sign-in page over a cherry blossom forest" width="100%" />

The intro cinematic plays when you land on the page, a click skips it, and there's a toggle if you'd rather never see it again. The animation at the top of this page is the same sequence.

## Two lobbies, same party

The classic lobby is one card with the whole game on it: the mode selector across the top, public matchmaking and offline training side by side, custom rooms underneath, the global leaderboard parked on the right. Offline training is live for Minele and SZC — a solo board and a bot — and marked coming soon for the rest. The corner menu holds the account and safety controls, and the whole trip from "I want to play" to "I'm playing" is two clicks long.

<img src="assets/screenshots/lobby/classic.webp" alt="The classic Mrivia lobby with its mode selector and matchmaking panel" width="100%" />

Bloom is the same party in a different room. The rail stays put, but the middle becomes a stage that previews whatever you've selected — a live canvas for Pixelary, the three mob cards for SZC — with the queue and room buttons underneath. Same rooms, same players, same server. Somebody just turned the lights down.

<img src="assets/screenshots/lobby/bloom.webp" alt="The Bloom lobby with its stage and mode rail" width="100%" />

## Queue roulette, or a private code

<img src="assets/screenshots/match/queue.webp" alt="The public matchmaking queue" width="100%" />

The public queue drops you into a room that's still filling and starts a two-minute clock. Three players is the floor: if the timer runs out with at least that many, the match goes ahead. If the room fills first, the clock drops to five seconds, because nobody needs to sit there once every seat is warm. SZC doesn't queue at all — a duel is two people, so it sends you straight to the arena.

<img src="assets/screenshots/match/private-room.webp" alt="A private room with a SAKURA room code" width="100%" />

A private room is the opposite deal. You make one, get a code like `SAKURA-1234`, and hand it to the people you actually want to play with. No timer, and nothing starts until every single person has pressed ready. If somebody goes to make tea, the room waits. That's the trade you're making.

## The room locks and the clock starts

<img src="assets/screenshots/match/waiting.webp" alt="Waiting for players to arrive" width="100%" />

However you got here, the room locks, everyone loads into the arena, and a ten-second countdown gives the slowest laptop a chance to arrive.

<img src="assets/screenshots/match/countdown.webp" alt="The final seconds of the match countdown" width="100%" />

Then five seconds of numbers and the first round is live. Rounds are separated by a five-second breather — three in SZC — which is exactly enough time to read the new score and complain about it.

<img src="assets/screenshots/match/results.webp" alt="Final standings after a match" width="100%" />

When the last round closes you get the standings. Every score is written to the database before the room is torn down, so a match that ends badly still counts, and then it's back to the lobby for another one.

## The five games

They share a lobby, a chat, and a scoreboard. That's about where the resemblance stops.

### Classic Mrivia

<img src="assets/screenshots/modes/lead-classic.webp" alt="Classic Mrivia selected in the Bloom lobby" width="100%" />

A category appears, the answer arrives wearing a mask, and the clock starts. One letter is already showing; every eight seconds another flips over until only one is left, which is either a lifeline or a taunt depending on how the round is going. Longer words get more time, because the clock is built from the word itself.

<img src="assets/screenshots/modes/classic-1.webp" alt="A Classic Mrivia round" width="49%" /> <img src="assets/screenshots/modes/classic-2.webp" alt="A later Classic Mrivia round" width="49%" />

Points go to whoever gets there first: 160, then 140, 120, down to a floor of 20. Twelve rounds, and the answer has to match exactly, so "picaxe" is just a message in chat.

### Pixelary

<img src="assets/screenshots/modes/lead-pixelary.webp" alt="Pixelary selected in the Bloom lobby" width="100%" />

Everyone draws once. The painter gets a word and a brush; everybody else shouts guesses into the chat and watches the lines appear. A correct guess is 120 for the guesser and 30 for the painter, which is why a painter with a loud room does very well. Two minutes a turn, and if the painter hasn't touched the canvas after a minute, the room moves on without them.

<img src="assets/screenshots/modes/pixelary.webp" alt="Pixelary with a drawing in progress and guesses in chat" width="100%" />

### Recipe Guess

<img src="assets/screenshots/modes/lead-recipe.webp" alt="Recipe Guess selected in the Bloom lobby" width="100%" />

A crafting grid fills in one ingredient every seven seconds. Two ingredients is a fourteen-second round; six is forty-two. You're naming what comes out, not what goes in, so a confident early guess can pay better than actually knowing the recipe.

<img src="assets/screenshots/modes/recipe-1.webp" alt="Recipe Guess with the grid filling in" width="49%" /> <img src="assets/screenshots/modes/recipe-2.webp" alt="A finished Recipe Guess board" width="49%" />

First correct answer takes 200, then 150, 100, 50. Eight rounds.

### Minele

<img src="assets/screenshots/modes/lead-minele.webp" alt="Minele selected in the Bloom lobby" width="100%" />

A word between three and seven letters and one board for the entire room. Everyone's guesses land in the same grid, so you get to watch somebody burn a row on the word you were about to try. Green is right letter, right place; orange is right letter, wrong place.

<img src="assets/screenshots/modes/minele-1.webp" alt="A Minele board" width="49%" /> <img src="assets/screenshots/modes/minele-2.webp" alt="A later Minele row" width="49%" />

You get as many tries as the word has letters, four if it's short, and ninety seconds per row. Four rounds, same 200/150/100/50 payout as Recipe.

### SZC Duel

<img src="assets/screenshots/modes/lead-szc.webp" alt="SZC Duel selected in the Bloom lobby" width="100%" />

Two players, three mobs, thirty seconds to choose. Skeleton beats creeper, creeper beats zombie, zombie beats skeleton. Neither pick is visible until both are locked in, so there's nothing to read and nothing to counter — just nerve.

<img src="assets/screenshots/modes/szc-1.webp" alt="Waiting for an SZC opponent" width="100%" />

<img src="assets/screenshots/modes/szc-2.webp" alt="Choosing a mob in SZC" width="100%" />

<img src="assets/screenshots/modes/szc-3.webp" alt="SZC late in a duel" width="49%" /> <img src="assets/screenshots/modes/szc-4.webp" alt="The SZC winner screen" width="49%" />

First to three round wins takes the duel, five rounds maximum, 250 points flat. It's the shortest mode in the building and the one that produces the most immediate rematches.

## When someone drops

<div align="center">

<img src="assets/screenshots/status/away.webp" alt="A player marked as away or disconnected" width="422" />

</div>

Closing the tab doesn't hand your seat to anybody. The round keeps going, your score stays on the board, and the first thing you do when you come back clears the badge. Go quiet for long enough and the same thing happens, which is the polite version of AFK.

<div align="center">

<img src="assets/screenshots/status/left.webp" alt="A player marked as having left the match" width="426" />

</div>

Leaving is the permanent version. Hit Leave Arena and the seat is gone for the rest of the match, and the scoreboard says so. Whatever you scored still counts, because you earned it before you walked out.

## The house rules

<img src="assets/screenshots/safety/rules-1.webp" alt="The first half of the rules and notices panel" width="100%" />

The account is a name, a key, and a score. Usernames are three to sixteen characters of letters, numbers, single spaces, and underscores, and you can change yours once a week, with every change logged.

Chat runs through a filter that normalizes leet speak before it checks for anything, so swapping letters for numbers doesn't get you far, and a whitelist keeps real Minecraft words from being caught by accident.

<img src="assets/screenshots/safety/rules-2.webp" alt="The rest of the rules and notices panel" width="100%" />

The rest of the panel is worth reading once: don't share personal details, don't trust anyone claiming to speak for the game, and report people with a screenshot that shows the name and the message. It also settles the two questions I get most — guess "pickaxe", not "diamond pickaxe", and yes, you can install the site to your phone's home screen.

## What the hosted site adds

<img src="assets/screenshots/extras/command-rack.webp" alt="The Command Rack menu" width="100%" />

This repository is the game, not the whole website. The hosted version wraps a support layer around it: an inbox for announcements, a feedback form, player reports, one-on-one support, an About Me page, the Hall of Legends leaderboard, and the moderation console behind all of them. They're left out here on purpose, because they're support tooling rather than gameplay.

<img src="assets/screenshots/extras/inbox.webp" alt="The official inbox" width="100%" />

The tour screenshots come from the hosted build, which is why the menus show About Me, the Hall of Legends, inbox, support, and report links that this repo leaves out. Everything before this section — both lobbies, the rooms, all five games, the scoring, the leaderboard — is in this repo and playable.

## Under the hood

The browser doesn't decide anything important. It sends a guess, a stroke, or a ready signal, and the server decides what's true: which word was picked, who got there first, what that's worth, and when the round ends. There's no client-side scoreboard to edit in dev tools.

The front end is hand-written HTML, CSS, and JavaScript, one file per screen, with no build step and no framework beyond Bootstrap's stylesheet. Behind it is a single Node process: Express serves the pages and a small JSON API, Socket.IO carries everything that happens inside a room, and a shared engine walks each room through waiting, countdown, rounds, intermission, and results. The mode files only implement the parts that are genuinely different — picking the word, setting the clock, checking a guess, paying it out.

```text
server.js          boot, database, static files
routes.js          accounts, sessions, rooms, scores, pages
socketHandler.js   joining, readying, guesses, strokes, dropping
gameCore.js        waiting -> countdown -> rounds -> intermission -> results
modes/             one file per game
```

Sessions live in signed cookies, and passwords are stored as an HMAC keyed by `COOKIE_SECRET`, never in plain text. Rooms are seat-capped at six for Classic and Pixelary, four for Recipe and Minele, two for SZC, and they're held in memory until the last player leaves. A sweep clears out the rooms nobody came back to, and scores are flushed to the database before a room is deleted.

Pages have clean URLs — `/lobby`, `/bloom`, `/mrivia`, and so on — and the old `.html` addresses redirect permanently, so bookmarks from before the rename still work.

## Run it locally

You'll need Node 18 or newer and a libSQL database. A local file is fine.

```sh
npm install
npm start
```

Before that, put `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, and `COOKIE_SECRET` in your environment; `env.example` lists the names. `HOST` and `PORT` are optional and default to `127.0.0.1:5000`. The server checks for the first three at startup and refuses to boot without them, even when the database is just a local file.

Open `http://127.0.0.1:5000` and register. Tables are created on first boot, so an empty database is all you need, and `npm test` runs a syntax check over the server files.

<div align="center">

<img src="assets/screenshots/intro/title.webp" alt="The Mrivia title splash" width="70%" />

That's the tour. Five games, one tab. [Pick a mode](#the-five-games) and start an argument.

<sub>Unofficial fan project. Not affiliated with Mojang or Microsoft.</sub>

</div>
