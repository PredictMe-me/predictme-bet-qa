# predictme-bet-qa

A [Claude Code](https://claude.com/claude-code) plugin that drives a **real Chrome browser** to
QA-test PredictMe **practice-mode** betting end to end: it claims TEST balance, places bets on the
trading grid by clicking, verifies the outcome, and hands you a report with screenshots.

Anyone with Claude Code and the Chrome integration can run it against a PredictMe deployment on
their own machine — no private keys, no real money, no custom server.

> **Practice / TEST only.** This tool never places real-money (LIVE) bets and never deposits,
> withdraws, or enters credentials. It is a QA / dogfooding aid, not a trading bot, and is not
> financial advice.

## What it does

1. Opens the app URL you give it in a fresh browser tab
2. Confirms you're signed in (stops and asks you to connect your wallet if not)
3. Switches to **PRACTICE** mode
4. Tops up TEST balance via the practice faucet if you're low (best-effort)
5. Places N practice bets on the grid
6. Verifies each bet was accepted and that balance / active-bet counts moved
7. Reports **PASS/FAIL** with before/after screenshots and any console errors

## Requirements

- **Claude Code** with the **Claude in Chrome** integration enabled (the `claude-in-chrome` MCP).
- A Chromium browser that is **already signed in** to the target app: connect your wallet once
  manually. Wallet-extension connection cannot be automated, so the skill will pause and ask if
  there's no active session.

## Install

```bash
# Add this repo as a plugin source in Claude Code, then enable it.
/plugin marketplace add PredictMe-me/predictme-bet-qa
/plugin install predictme-bet-qa
```

(Or clone the repo and point Claude Code at the local directory as a plugin.)

## Usage

In Claude Code, just ask — for example:

```
QA-test betting on https://app.example.com — place 3 practice bets of $1 and report.
```

Parameters Claude will use:

| Param | Default | Notes |
|-------|---------|-------|
| `url` | required | The app URL to test |
| `bets` | 3 | Number of practice bets |
| `amount` | 1 | Stake per bet — must match a preset button (1/5/10/25) |
| `gatewayUrl` | auto | Origin used for the TEST-balance faucet; auto-detected if omitted |

## How it works

The betting grid is rendered on an HTML `<canvas>`, so there are no per-cell DOM nodes — the
skill reads the live canvas rectangle and clicks by coordinate. Stake amounts are real DOM
buttons. The TEST-balance faucet is triggered over the app's Socket.IO connection using the JWT
the app already stored in `localStorage` after you signed in. All of this is orchestrated from
the `SKILL.md` instructions; there is no compiled code and nothing to trust beyond the browser
actions you can watch happen.

## Limitations

- **Wallet connection is manual** (one-time) — browser-extension wallets can't be automated.
- **Canvas clicks are layout-sensitive** — recomputed from the live rect each run, but a heavily
  customized layout may need the click ratios adjusted.
- The faucet step depends on the app exposing a `claim_test_balance` socket event and may be
  blocked by a strict Content-Security-Policy; in that case top up manually and re-run.

## License

MIT — see [LICENSE](LICENSE).
