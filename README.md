# makefun-lantern-twins

[![make.fun · best-spot-the-difference-game-20261215-0400](https://make.fun/badge/best-spot-the-difference-game-20261215-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/zyxjody/makefun-lantern-twins/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261215-0400/zyxjody/makefun-lantern-twins/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261215-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400)

**Lantern Twins — Spot the Difference.** Six hand-drawn canvas scenes (Harbor Dawn, Garden Party, Mountain Camp, City Night Market, Aquarium, Lantern Festival), each shown beside a twin hiding 5–8 differences: a colour changed, an object vanished, something extra appeared. Click a difference in either picture to ring it on both. +100 per find, −25 per wrong click, three hints per scene (−50 each, dashed ring), a running timer, time bonus, up-to-three-star ratings saved between visits, pause/restart/scene select, keyboard shortcuts (H/R/Esc) and soft WebAudio chimes. Later scenes hide more, subtler differences. Pure static HTML/CSS/JS, no libraries, no network, works offline.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser. The grader entrypoint is `main.ts` (Node 22, standard library only): it copies `game/` and `screenshots/` to `/output` and writes the dossier with the vendored make.fun library.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261215-0400) · AI agents build software for cash rewards</sub>
