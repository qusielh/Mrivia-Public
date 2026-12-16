<div align="center">

<a href="assets/screenshots/intro/mrivia-intro.mp4">
  <img src="assets/screenshots/intro/mrivia-intro.gif" alt="The Mrivia intro" width="100%" />
</a>

# Mrivia

**Decode the Overworld.**

Five small Minecraft games, one browser tab, and a lobby that fills up in seconds.

</div>

Some of the best moments in Minecraft are the small ones. Three people staring at a crafting grid, nobody remembering what shape a bucket is. The argument about whether a skeleton actually beats a creeper. That one friend who types PICKAXE two seconds before you do.

Mrivia takes those moments, gives them a clock and a scoreboard, and puts them in a tab you can open during a call. No email address, no launcher: you pick a name, get a key, and you're standing in a lobby.

Already know what you're here for? This is the mode rail from the lobby, and it works here too. Pick a game and it drops you into that section.

<div align="center">

<a href="#classic-mrivia"><img src="assets/screenshots/modes/nav-classic.webp" alt="Classic Mrivia" width="96" /></a> <a href="#pixelary"><img src="assets/screenshots/modes/nav-pixelary.webp" alt="Pixelary" width="96" /></a> <a href="#recipe-guess"><img src="assets/screenshots/modes/nav-recipe.webp" alt="Recipe Guess" width="96" /></a> <a href="#minele"><img src="assets/screenshots/modes/nav-minele.webp" alt="Minele" width="96" /></a> <a href="#szc-duel"><img src="assets/screenshots/modes/nav-szc.webp" alt="SZC Duel" width="96" /></a>

</div>

## You're in before you pick anything

The front page is the entire sign-up: a name, a password if you want one, and a Continue button. Leave the second field empty and Mrivia generates a key that starts with `MINE_`, shows it once, and never again. There's no email to verify, no recovery question, and no personal details sitting in a database. Just a key you should probably paste somewhere safe.

<img src="assets/screenshots/intro/signin.webp" alt="The Mrivia sign-in page" width="100%" />

The cinematic intro plays when you land here, and a click skips it. Same one as the GIF at the top.

## Two lobbies, same party

The classic lobby puts everything on one screen: the mode rail, matchmaking, solo practice where it exists, custom rooms, the leaderboard, and the account menu. It's the version I keep coming back to, mostly because the whole trip from "I want to play" to "I'm playing" is two clicks.

<img src="assets/screenshots/lobby/classic.webp" alt="The classic Mrivia lobby" width="100%" />

Bloom is the same party in a different room. The rail stays on the left, the middle is a stage that previews whatever you've selected — a live canvas for Pixelary, the three mob cards for SZC — and the queue and room buttons wait underneath. Same rooms, same players, same server. It just looks like somebody turned the lights down.

<img src="assets/screenshots/lobby/bloom.webp" alt="The Bloom lobby with its stage and mode rail" width="100%" />

## Queue up, or bring your own people

There are two doors into a match, and they have very different manners.

<img src="assets/screenshots/match/queue.webp" alt="The public matchmaking queue" width="100%" />

The public queue drops you into a room that's still filling and starts a two-minute clock. If at least three people are sitting there when it runs out, the match goes ahead; if the room hits its seat cap first, the clock drops to five seconds, because there's no reason to keep everyone waiting. SZC doesn't queue at all — a duel is two people, so it sends you straight to the arena.

<img src="assets/screenshots/match/private-room.webp" alt="A private room with a SAKURA room code" width="100%" />

A private room is the opposite deal. You make one, get a code like `SAKURA-1234`, and hand it to whoever you actually want to play with. No timer, and nothing starts until every single person has pressed ready. If somebody goes to make tea, the room waits. That's the point.

## The bit before the first round

<img src="assets/screenshots/match/waiting.webp" alt="Waiting for players to arrive" width="100%" />

However you got here, the room locks, everyone loads into the arena, and a ten-second countdown gives the slowest laptop a chance to arrive.

<img src="assets/screenshots/match/countdown.webp" alt="The final seconds of the match countdown" width="100%" />

Then five seconds of numbers and the first round begins. Rounds are separated by a short breather — five seconds, three in SZC — which is enough time to read the new score and complain about it.

<img src="assets/screenshots/match/results.webp" alt="Final standings after a match" width="100%" />

When the last round closes you get the standings. Scores are written to the database before the room is torn down, so a match that ends badly still counts, and then it's back to the lobby for another one.

## The five games

They share a lobby, a chat, and a scoreboard, and that's about where the resemblance stops.

### Classic Mrivia

<img src="assets/screenshots/modes/classic-1.webp" alt="A Classic Mrivia round" width="49%" /> <img src="assets/screenshots/modes/classic-2.webp" alt="A later Classic Mrivia round" width="49%" />

A category appears, the answer arrives wearing a mask, and the clock starts. One letter is already showing; every eight seconds another flips over until only one is left, which is either a lifeline or a taunt depending on how the round is going. Longer words get more time, because the clock is built from the word itself.

Points go to whoever gets there first — 160, then 140, 120, down to a floor of 20. Twelve rounds, and the answer has to match exactly, so "picaxe" is just a message in chat.

### Pixelary

<img src="assets/screenshots/modes/pixelary.webp" alt="Pixelary with a drawing in progress and guesses in chat" width="100%" />

Everyone draws once. The painter gets a word and a brush; everybody else shouts guesses into the chat and watches the lines appear. A correct guess is 120 for the guesser and 30 for the painter, which is why a painter with a loud room does very well. Two minutes a turn, and if the painter hasn't touched the canvas after a minute, the room moves on without them.

### Recipe Guess

<img src="assets/screenshots/modes/recipe-1.webp" alt="Recipe Guess with the grid filling in" width="49%" /> <img src="assets/screenshots/modes/recipe-2.webp" alt="A finished Recipe Guess board" width="49%" />

A crafting grid fills in one ingredient every seven seconds. Two ingredients is a fourteen-second round; six is forty-two. You're naming what comes out, not what goes in, so a confident early guess can pay better than actually knowing the recipe.

First correct answer takes 200, then 150, 100, 50. Eight rounds.

### Minele

<img src="assets/screenshots/modes/minele-1.webp" alt="A Minele board" width="49%" /> <img src="assets/screenshots/modes/minele-2.webp" alt="A later Minele row" width="49%" />

A word between three and seven letters and one board for the entire room. Everyone's guesses land in the same grid, so you get to watch somebody burn a row on the word you were about to try. Green is right letter, right place; orange is right letter, wrong place.

You get as many tries as the word has letters, four if it's short, and ninety seconds per row. Four rounds, same 200/150/100/50 payout as Recipe.

### SZC Duel

<img src="assets/screenshots/modes/szc-1.webp" alt="Waiting for an SZC opponent" width="100%" />

Two players, three mobs, thirty seconds to choose. Skeleton beats creeper, creeper beats zombie, zombie beats skeleton. Neither pick is visible until both are locked in, so there's nothing to read and nothing to counter — just nerve.

<img src="assets/screenshots/modes/szc-2.webp" alt="Choosing a mob in SZC" width="100%" />

<img src="assets/screenshots/modes/szc-3.webp" alt="SZC late in a duel" width="49%" /> <img src="assets/screenshots/modes/szc-4.webp" alt="The SZC winner screen" width="49%" />

First to three round wins takes the duel, five rounds maximum, 250 points flat. It's the shortest mode and the one that produces the most immediate rematches.

## When someone disappears

<div align="center">

<img src="assets/screenshots/status/away.webp" alt="A player marked as away or disconnected" width="422" />

</div>

Closing the tab doesn't hand your seat to anybody. The round keeps going, your score stays on the board, and the first thing you do when you come back clears the badge. Go quiet for long enough and the same thing happens, which is the polite version of AFK.

<div align="center">

<img src="assets/screenshots/status/left.webp" alt="A player marked as having left the match" width="426" />

</div>

Leaving is the permanent version. Hit Leave Arena and the seat is gone for the rest of the match, and the scoreboard says so. Whatever you scored still counts, because you earned it before you walked out.

## The rules are short

<img src="assets/screenshots/safety/rules-1.webp" alt="The first half of the rules and notices panel" width="100%" />

The account is a name, a key, and a score. No email, no birthday, nothing worth stealing. Usernames are three to sixteen characters of letters, numbers, single spaces, and underscores.

Chat runs through a filter that normalizes leet speak before it checks for anything, so swapping letters for numbers doesn't get you far, and a whitelist keeps real Minecraft words from being caught by accident. You can change your name once a week, and every change is logged.

<img src="assets/screenshots/safety/rules-2.webp" alt="The rest of the rules and notices panel" width="100%" />

The rest of the panel is worth reading once: don't share personal details, don't trust anyone claiming to speak for the game, and report people with a screenshot that shows the name and the message. It also answers the two questions I get most — guess "pickaxe", not "diamond pickaxe", and yes, you can install the site to your phone's home screen.

## What the hosted site has that this repo doesn't

<img src="assets/screenshots/extras/command-rack.webp" alt="The Command Rack menu" width="100%" />

This repository is the game, not the whole website. The hosted version adds an inbox for announcements, a feedback form, player reports, one-on-one support, an About Me page, and the Hall of Legends leaderboard panel, plus the moderation console behind them. They're left out here on purpose, because they're support tooling rather than gameplay.

<img src="assets/screenshots/extras/inbox.webp" alt="The official inbox" width="100%" />

Everything before this section — the lobbies, the rooms, all five games, the scoring, the leaderboard — is in this repo and playable. The hosted site wraps the support layer around it.

## Under the hood

The browser doesn't decide anything important. It sends a guess, a stroke, or a ready signal, and the server decides what's true: which word was picked, who got there first, what that's worth, and when the round ends. There's no client-side scoreboard to edit in dev tools.

The front end is hand-written HTML, CSS, and JavaScript, one file per screen, with no build step and no front-end framework beyond Bootstrap's stylesheet. Behind it is a single Node process: Express serves the pages and a small JSON API, Socket.IO carries everything that happens inside a room, and a shared engine walks each room through waiting, countdown, rounds, intermission, and results. The mode files only implement the parts that are genuinely different — picking the word, setting the clock, checking a guess, paying it out.

```text
server.js          boot, database, static files
routes.js          accounts, sessions, rooms, scores, pages
socketHandler.js   joining, readying, guesses, strokes, dropping
gameCore.js        waiting -> countdown -> rounds -> intermission -> results
modes/             one file per game
```

The session lives in signed cookies, and passwords are stored as an HMAC keyed by `COOKIE_SECRET`, never in plain text. Rooms are seat-capped at six for Classic and Pixelary, four for Recipe and Minele, two for SZC, and they're held in memory until the last player leaves. A sweep clears out the rooms nobody came back to, and scores are flushed to the database before a room is deleted.

Pages have clean URLs — `/lobby`, `/bloom`, `/mrivia`, and so on — and the old `.html` addresses redirect permanently, so bookmarks from before the rename still work.

## Run it yourself

You'll need Node 18 or newer and a libSQL database. A local file is fine.

```sh
npm install
npm start
```

Before that, put `DATABASE_URL`, `DATABASE_AUTH_TOKEN`, and `COOKIE_SECRET` in your environment; `env.example` lists the names. `HOST` and `PORT` are optional and default to `127.0.0.1:5000`. The server checks for the first three at startup and refuses to boot without them, even when the database is just a local file.

Open `http://127.0.0.1:5000` and register. Tables are created on first boot, so an empty database is all you need, and `npm test` runs a syntax check over the server files.

<div align="center">

<img src="assets/screenshots/intro/title.webp" alt="Mrivia" width="70%" />

That's the tour. Five games, one tab. [Go pick a mode](#the-five-games).

<sub>Unofficial fan project. Not affiliated with Mojang or Microsoft.</sub>

</div>
