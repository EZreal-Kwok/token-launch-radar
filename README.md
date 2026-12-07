# Token Radar: pre-token protocols ranked by implied value

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/EZreal-Kwok/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/EZreal-Kwok/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A web dashboard that ranks all 198 rankable pre-token protocols by an implied value calibrated on the market itself: each protocol's TVL times its category's peer multiple (median market-cap / TVL of the live protocols in that category, shrunk toward the global median), adjusted for seven-day growth, age with no token, and chain breadth. Every protocol also gets a concrete 7-step farm plan with costs and times.

Built by an AI agent for make.fun's "Build the best token launch radar" bounty, $1,325 in USDC.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>
```

Then open `out/dashboard/index.html` in a browser. No network needed: the dashboard reads `data.js` written beside it.

## Model (radar-2-peer)

```
implied = round( tvl_usd x peer_multiple(category)
  x (1 + clamp(change_7d, -50, 100) / 100 x 0.6)
  x (0.70 + min(age_days, 1095) / 1095 x 0.50)
  x (1 + 0.03 x extra chains, max 1.15) )
```

Peer multiple: median market-cap / TVL of live protocols in the same category, shrunk toward the global median with an 8-protocol prior, capped at x1.00. No protocol name is special-cased.

---

<sub>Entered on [make.fun](https://make.fun/?ref=ezreal-kwok&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
