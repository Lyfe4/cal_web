---
slug: ballbattle
name: BallBattle
order: 4
type: Browser game
status: live
url: https://battle-ball.netlify.app
summary: A strategy game for your browser. Pick a lineup of balls, each with its own ability, and watch your plan fight it out.
tags:
  - Side project
year: 2026
stack:
  - TypeScript
  - Canvas 2D
  - Vite
  - Netlify Functions
  - Supabase
source: on request
seo:
  title: 'BallBattle: a browser strategy game'
  description: BallBattle, a browser game I designed and built. Pick a lineup from 45 balls, outguess a bot or a friend, and watch the same fight replay from a link.
screenshot:
  src: ../../assets/projects/ballbattle.webp
  mobile: ../../assets/projects/ballbattle-mobile.webp
  alt: "A BallBattle fight between Storm and Archer: Storm's lightning strikes the arena just beside them, and both health bars are partly down."
gallery:
  - src: ../../assets/projects/ballbattle-chart.webp
    mobile: ../../assets/projects/ballbattle-chart-mobile.webp
    alt: "BallBattle's matchup chart for Thorns: it beats Brawler, Magnet and Jouster, and loses to Venom and Sniper, with the closer matchups listed in between."
    section: what-i-built
---

## The idea

Two balls bounce around an arena until one is knocked out. It's easy to watch, but I wanted a game where the thinking matters: every decision is made before the fight starts, and then you find out whether your plan was any good.

That only works if it's fair. A pick has to matter without deciding the result, you have to be able to see why you lost, and when you play a friend, neither of you should be able to cheat.

## What I built

A game that opens in the browser on a phone or a computer, with nothing to install.

- **45 balls, each with one ability you can watch.** Storm calls down lightning, Thorns hurts whatever bumps into it, and Vampire heals off its hits. You start with 16 and find the rest by playing.
- **A series against a bot** at three levels. You draft a lineup, take turns choosing who fights next, and the first to win enough rounds takes it. A new player's first series is a short guided one.
- **Matches with friends**, live from a link, or by turns with up to a day for each move.
- **A manual and a matchup chart** that say which balls beat which, and why. Both read from the same data the game runs on.
- **Every fight is a link.** Open it and the same fight plays out again, hit for hit.
- You can play the bot without an account. Chests and the store use a currency you earn by playing, never real money.

## How it's built

The fight itself is a self-contained piece of code that always gives the same result for the same two balls and the same starting number. That's how a short link can replay a whole fight without a video.

It's also what keeps matches between friends fair. The server doesn't take a phone's word for who won: it keeps the starting numbers secret until the picks are in, then plays the series itself and records its own result.

Balance is measured rather than guessed. An automated check plays every ball against every other ball hundreds of times and compares the win rates with the range each matchup is meant to fall in. Even a strong counter is meant to win no more than about 78% of the time, so no fight is over before it starts.

### For developers

Strict TypeScript, Canvas 2D and plain DOM, with no game engine, physics library or UI framework. The simulation is a pure function running at a fixed 60 ticks a second with a seeded random number generator. It can't touch the DOM or the clock, and lint rules ban functions like `Math.sin` whose results can differ between browsers. Recorded matches have to come out bit-identical in Node, Chromium, Firefox and WebKit. Each version of the rules is frozen as its own bundle, so the server checks a series against the rules it was played under, and a link from older rules says so instead of quietly replaying a different fight. The API runs on Netlify Functions with Postgres on Supabase.

The source code is private, but I'm happy to walk through it if you ask.
