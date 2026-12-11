# token-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/canvascn00-crypto/token-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/canvascn00-crypto/token-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar ranks every rankable pre-token protocol in the DefiLlama snapshot by an implied token value: TVL times the category's own median market-cap/TVL learned from live-token peers, adjusted for seven-day growth, age with no token, and chain breadth. Each row carries a concrete farm plan with costs and times, and the dashboard lets a reader re-run the model with their own weights.

## Run it

```sh
mkdir -p out && node main.ts --input snapshot.json --output out
```

`snapshot.json` is the sealed input from the competition kit. The run writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`. Open `out/dashboard/index.html` in a browser.

---

<sub>Entered on [make.fun](https://make.fun/?ref={referral_code}&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
