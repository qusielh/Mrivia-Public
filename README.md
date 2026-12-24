<div align="center">

<img src="assets/logo.webp?v=2" alt="Mrivia" width="300" />

**Trivia & challenging Multiplayer Minigames About MineCraft On the Web!**

<img src="assets/screenshots/intro/mrivia-intro.webp?v=8" alt="The full Mrivia intro cinematic" width="100%" />

</div>

Mrivia is basically Minetrivia — that's where the name comes from. It's my first ever public project, a gift to the Minecraft community as Minecraft is my favorite game, and I wanted to build a place where we as fans can spend fun time together, testing our knowledge and competing to see who is the true fan of MineCraft.

It's pretty straightforward. You open a link, pick a username, and you're in! I hope you have as much fun in there as I did building it.

The five games take ideas you already know from Minecraft — crafting recipes, item categories, mob fights, drawing, and a Wordle board built from Minecraft words — and give each one a clock, a room, and a live scoreboard. You can also enjoy single-player/practice mode for Minele (Wordle) & SZC (basically RPS).

The rail below is the same mode selector from the Bloom lobby, wired to this page. Each tile jumps to that game's section.

<div align="center">

<a href="#classic-mrivia"><img src="assets/screenshots/modes/rail-classic.webp?v=2" alt="Classic Mrivia" width="19%" /></a> <a href="#pixelary"><img src="assets/screenshots/modes/rail-pixelary.webp?v=2" alt="Pixelary" width="19%" /></a> <a href="#recipe-guess"><img src="assets/screenshots/modes/rail-recipe.webp?v=2" alt="Recipe Guess" width="19%" /></a> <a href="#minele"><img src="assets/screenshots/modes/rail-minele.webp?v=2" alt="Minele" width="19%" /></a> <a href="#szc-duel"><img src="assets/screenshots/modes/rail-szc.webp?v=2" alt="SZC Duel" width="19%" /></a>

</div>

## The front page is the sign-up

<img src="assets/screenshots/intro/signin.webp?v=2" alt="The Mrivia sign-in page over a cherry blossom forest" width="100%" />

Signing up takes one screen: choose a username, add a password if you want one, and press Continue. Leave the password empty and the server generates a key that starts with `MINE_` and shows it once. Don't forget to save your password (or that key) — it's your only way to access your account!

Once you're in, you can change your username or password anytime using the lobby's menu! That's all there is to it — now go pick a mode and have fun!

## Two lobbies, one set of rooms

Classic keeps the whole lobby on one card: the mode selector across the top, public matchmaking and offline practice side by side, private rooms underneath, and the global leaderboard on the right. You can already practice solo in Minele (casual Wordle with no timer) and SZC (a duel against a training bot); the other three are marked coming soon.

<img src="assets/screenshots/lobby/classic.webp" alt="The classic Mrivia lobby with its mode selector and matchmaking panel" width="100%" />

Bloom takes that same lobby and opens up the middle. The rail stays, but the game you picked gets a stage — a live canvas for Pixelary, the three mob cards for SZC — with the queue and room buttons underneath. Nothing changes underneath: same rooms, same players, same server. Bloom just changes what you look at while you wait!

<img src="assets/screenshots/lobby/bloom.webp" alt="The Bloom lobby with its stage and mode rail" width="100%" />

## Finding a match

<img src="assets/screenshots/match/queue.webp" alt="The public matchmaking queue" width="100%" />

Public matchmaking doesn't let you pick a room. You choose a mode, and the server drops you into the first open room with a free seat and starts a two-minute clock. A public match needs at least three players; when the clock runs out, the game starts with whoever is there — or right away if the room fills first!

SZC skips the queue timer. A duel is two people, so a public SZC room waits for a second player and starts the moment they arrive.

<img src="assets/screenshots/match/private-room.webp" alt="A private room with a SAKURA room code" width="100%" />

A private room works the other way around. You create it, get a code like `SAKURA-4821`, and give that code to the people you want to play with. There's no matchmaking and no queue timer: the room waits until everyone in it has pressed ready, and two players is enough to start.

## From ready to results

<img src="assets/screenshots/match/waiting.webp" alt="Waiting for players to arrive" width="100%" />

Once the room is locked, everyone loads onto the game page, a short countdown starts, and round one begins.

<img src="assets/screenshots/match/countdown.webp" alt="The final seconds of the match countdown" width="100%" />

Every mode runs on its own clock. When a round finishes, there's a short break to read the score, then the next round starts.

<img src="assets/screenshots/match/results.webp" alt="Final standings after a match" width="100%" />

At the end you get the standings — every point is saved to your account before the room closes — and then it's back to the lobby!

## The five games

All five share the room flow, the chat, and the scoreboard. What changes is what you do with the clock — and that's where each game gets its own personality.

### Classic Mrivia

<img src="assets/screenshots/modes/lead-classic.webp" alt="Classic Mrivia selected in the Bloom lobby" width="100%" />

A category pops up and the answer hides behind blanks. One letter is already showing, and every eight seconds another one flips over — stopping with one letter still hidden. The round clock is built from the word itself: one eight-second block for every letter after the first, so a five-letter answer gives you thirty-two seconds and a nine-letter answer gives you sixty-four. Longer answers get more time, which is the only reason a nine-letter item is fair!

<img src="assets/screenshots/modes/classic-1.webp" alt="A Classic Mrivia round" width="49%" /> <img src="assets/screenshots/modes/classic-2.webp" alt="A later Classic Mrivia round" width="49%" />

The first correct guess is worth 160 points, and every solver after that gets 20 less, down to a floor of 20. There are twelve rounds, and the guess has to match exactly — "pickaxe" is an answer, "diamond pickaxe" is a chat message.

### Pixelary

<img src="assets/screenshots/modes/lead-pixelary.webp" alt="Pixelary selected in the Bloom lobby" width="100%" />

Everyone gets one turn with the brush. The painter sees the word, while the rest of the room stares at an empty canvas and types guesses into chat. A correct guess is worth 120 points for the guesser and 30 for the painter, so a painter with a loud room does well! Each turn lasts two minutes; if the painter hasn't drawn a single stroke after the first minute, the room skips the turn and moves on. A full room is six turns, one per player.

<img src="assets/screenshots/modes/pixelary.webp" alt="Pixelary with a drawing in progress and guesses in chat" width="100%" />

### Recipe Guess

<img src="assets/screenshots/modes/lead-recipe.webp" alt="Recipe Guess selected in the Bloom lobby" width="100%" />

A crafting grid starts with one ingredient and adds another every seven seconds. You're naming the item that comes out, not the ingredients! Two ingredients means a fourteen-second round, six means forty-two. A confident early guess can beat someone who actually knows the recipe — that's the fun of it.

<img src="assets/screenshots/modes/recipe-1.webp" alt="Recipe Guess with the grid filling in" width="49%" /> <img src="assets/screenshots/modes/recipe-2.webp" alt="A finished Recipe Guess board" width="49%" />

The first correct answer is worth 200 points, then 150, 100, and 50. The match runs for eight rounds.

### Minele

<img src="assets/screenshots/modes/lead-minele.webp" alt="Minele selected in the Bloom lobby" width="100%" />

Each round picks a word between three and seven letters, and every player gets a board. The room moves through the rows together: when everyone still guessing has submitted, or the ninety-second row clock runs out, the row closes for the whole room and the next one opens. You can't run ahead, and you can't sit on a row without spending it.

<img src="assets/screenshots/modes/minele-1.webp" alt="A Minele board" width="49%" /> <img src="assets/screenshots/modes/minele-2.webp" alt="A later Minele row" width="49%" />

Green is the right letter in the right place; orange is the right letter in the wrong place. A three-letter word gives you four attempts; longer words give you one per letter. The match runs for four rounds, and solving earlier pays more: 200, 150, 100, 50.

### SZC Duel

<img src="assets/screenshots/modes/lead-szc.webp" alt="SZC Duel selected in the Bloom lobby" width="100%" />

A duel is two players, three mobs, and thirty seconds to choose. Skeleton beats creeper, creeper beats zombie, zombie beats skeleton. Neither choice is visible until both are locked in, so there's nothing to read and nothing to counter — you pick, and then you find out!

<img src="assets/screenshots/modes/szc-1.webp" alt="Waiting for an SZC opponent" width="100%" />

<img src="assets/screenshots/modes/szc-2.webp" alt="Choosing a mob in SZC" width="100%" />

<img src="assets/screenshots/modes/szc-3.webp" alt="SZC late in a duel" width="49%" /> <img src="assets/screenshots/modes/szc-4.webp" alt="The SZC winner screen" width="49%" />

It's best of five: first to three round wins takes the duel, and a tie replays the round. The winner gets 250 points; the loser gets nothing.

## When someone disconnects

<div align="center">

<img src="assets/screenshots/status/away.webp" alt="A scoreboard card marked DISCONNECTED with the score still on it" width="422" />

</div>

Life happens. Your Wi-Fi blips, your laptop sleeps, your browser crashes, or you close the tab, and the server sees your connection drop. Instead of kicking you out of the match, it marks your scoreboard card DISCONNECTED and leaves your score exactly where it was. The match keeps going without waiting on you. If you reload the game page while the match is still running, you drop right back into your seat with your score intact; if the match ended while you were away, the link takes you back to the lobby.

Going quiet works the same way. If you don't guess in a Classic or Recipe round, submit a Minele row, or draw or guess in Pixelary, the server marks you DISCONNECTED when that round or row closes. Your score and seat stay put, and your next action clears the badge. The rules panel calls it AFK — same state, same effect on the room.

SZC is the one exception: a duel can't wait. The moment you drop, your score goes to zero and a bot starts picking random mobs for you. If you make it back before the duel ends, you can take the controls again, but the points you lost are gone.

<div align="center">

<img src="assets/screenshots/status/left.webp" alt="A scoreboard card marked LEFT next to a player who stayed" width="426" />

</div>

Hitting Leave Arena is the permanent version. Your card says LEFT, your seat is closed for the rest of the match, and you can't submit to that room anymore. The points you already earned still count, because the server pays every score before the room is deleted — except in SZC, where leaving zeroes your score instead. A forfeit shouldn't pay.

## Chat and the rules panel

<img src="assets/screenshots/safety/rules-1.webp" alt="The first half of the rules and notices panel" width="100%" />

Chat is filtered, and so are guesses, so keep it kind and don't try to sneak anything through!

<img src="assets/screenshots/safety/rules-2.webp" alt="The rest of the rules and notices panel" width="100%" />

Please give the rules panel one read. Don't share personal details, don't trust anyone claiming to speak for the game, and report someone with a screenshot that clearly shows their name and the message. It also settles the two questions I get most: guess "pickaxe", not "diamond pickaxe", and yes, you can install Mrivia to your phone's home screen and play fullscreen!

## What the hosted site adds

<img src="assets/screenshots/extras/command-rack.webp" alt="The Command Rack menu" width="100%" />

This repo is the game itself, not the whole website. The hosted version wraps it with the community side: announcements, a feedback form, player reports, one-on-one support, and the Hall of Legends leaderboard. Those are community management, not gameplay, so they stay out of this repo.

<img src="assets/screenshots/extras/inbox.webp" alt="The official inbox" width="100%" />

The tour screenshots come from that hosted build, which is why the menus show pages this repo doesn't include. Everything before this section — both lobbies, the rooms, all five games, the scoring, the leaderboard — is here and playable!

## Want the deeper details?

The exact account rules, how the intro works, every room timer, the server under the hood, and how to run Mrivia yourself all live in [the full guide](docs/GUIDE.md).

<div align="center">

<img src="assets/screenshots/intro/title.webp" alt="The Mrivia title splash" width="70%" />

Pick a mode, send the link to a friend, and see who actually knows their recipes.

<sub>Unofficial fan project. Not affiliated with Mojang or Microsoft.</sub>

</div>
