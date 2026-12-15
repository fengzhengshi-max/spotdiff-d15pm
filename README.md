# spotdiff-d15pm

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/fengzhengshi-max/spotdiff-d15pm/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/fengzhengshi-max/spotdiff-d15pm/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

**Lantern Lane — Spot the Difference.** A complete, original spot-the-difference
game that plays offline in a desktop browser from its own static files: two
near-identical hand-drawn canvas pictures side by side, green markers on the
differences you find, and a big counter of how many remain.

Three scenes, 20 differences in all:

1. **Lantern Night Market** — 6 differences (a full moon, a dark window, a
   recolored lantern, a renamed sign, a cat's tail, a missing balloon)
2. **The Cozy Bookshop** — 7 differences (rug, bird, clock, poster, striped
   cat, flower, tea steam)
3. **Harbor at Dawn** — 7 differences (sunrise, gull, lighthouse stripes,
   sail emblem, flag, buoy, a cat that caught a fish)

## How to play

- Click a spot that differs — either picture works. Found differences get a
  green ring and check mark on both sides; the counter ticks down.
- Wrong clicks cost 15 points and 5 seconds and flash a red ✗.
- **Hint** (−30) makes a dashed lantern-glow circle pulse near a remaining
  difference. Finishing a level earns a time bonus and a 1–3 star rating.
- Keyboard: arrow keys move the crosshair, `Enter` guesses, `H` hint,
  `1`–`3` switch level, `R` restart. Original WebAudio chimes, no assets,
  no network requests.

## Run it

```sh
# play: open game/index.html in Chrome (fully offline)
# hand in / build the dossier:
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22) copies `game/` and `screenshots/` to the output directory
and writes `dossier.json` via the vendored `vendor/makefun-game.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=cgq1ed20&utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
