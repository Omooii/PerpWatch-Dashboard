# PerpWatch Dashboard

Live dashboard for **PerpWatch**, a perpetuals signal agent running on HSK Chain mainnet (chain 177). Signals are recorded on-chain in `SignalRegistry` (`0x49C1205aEcDe88d2Cd0122e67C7681711776BC6b`) and paper trades are guarded by `GuardedVault` (`0xA82A47aa05a4990755E971C810Ecbe18EDc95B66`). Paper trades only — no real funds.

- **Live dashboard:** https://omooii.github.io/PerpWatch-Dashboard/
- **Hackathon build (HSK Chain Horizon, AI Agent Trading track):** https://dorahacks.io/build/52873
- **Explorer:** https://hsk.blockscout.com

## Final track record (as shown on the dashboard, generated 1 Dec 2026 22:54 WIB)

- Signals: **43** · Graded (24h horizon): **40** · Direction wins: **16/40** (16 won / 24 lost)
- Mean Brier score: **0.2993** (dashboard shows 2992.8, scaled ×10,000)
- Positions open: **3** · Closed: **4** · Total paper P&L (net of 0.30% fees): **+1.7520 USDT**

Submitted to DoraHacks 2 Dec 2026; winners announced 6 Dec 2026.

## How it is built

Static site: `index.html` + `latest.json`, regenerated from on-chain data (live TWAPs read from HSKSwap pools via read-only `eth_call`; nothing on this page is mocked). This repo is a supporting dashboard for the submission linked above, not the judged submission itself.
