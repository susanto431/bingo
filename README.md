# BINGO

Live 6x6 bingo for one host and up to six phones. Players join with a name and a game code. No account needed.

## Status

Draft. The Firebase version has been written but not yet tested end to end.

## Files

- `index.html`: the whole game (HTML, CSS, JavaScript). No build step.
- `firebase-config.js`: paste your Firebase web app values here.
- `database.rules.json`: access rules for the Realtime Database.

## Setup

1. Create a project at https://console.firebase.google.com (the free Spark plan).
2. Build > Authentication > Sign-in method: enable **Anonymous**. Players never see a login.
3. Build > Realtime Database: create a database in locked mode, then paste `database.rules.json` into the Rules tab and publish.
4. Project settings > General > Your apps: add a Web app and copy its values into `firebase-config.js`. Make sure `databaseURL` is included.
5. Host the folder, for example with GitHub Pages (Settings > Pages > branch `main`).

## How it works

- Data lives at `rooms/{CODE}`: `host`, `state` (seed, calls, mode, created), `seats/1..6`, `wins/1..6`.
- A card is a shuffle of 1 to 36 worked out from the round's seed and the seat number, so every screen agrees on every card. A new game is a new seed.
- The host chooses whether players tap their own numbers and call BINGO, or numbers are marked automatically.
- Every screen re-checks each BINGO against the numbers called. Places (1st, 2nd, 3rd) follow the server time of the call.

## To test

- Six phones joining at the same moment, and a seventh being refused.
- Spin, tap, call BINGO, 1st and 2nd place, new game.
- Reloading a phone and the host screen mid-game.
- Sound on a real iPhone and Android phone.
