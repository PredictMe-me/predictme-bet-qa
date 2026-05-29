# Design — predictme-bet-qa

Approved design for the shareable practice-mode betting QA skill. Kept short on purpose; the
authoritative behavior lives in `skills/predictme-bet-qa/SKILL.md`.

## Goal

Let anyone with Claude Code + the Chrome integration run an end-to-end practice-mode betting QA
pass against a PredictMe deployment on their own machine, and get a PASS/FAIL report with
evidence — without custom servers, private keys, or real money.

## Form factor

A Claude Code **plugin** containing a single skill that orchestrates the user's existing
`claude-in-chrome` MCP. No bespoke MCP server (keeps it "simple" and trustless: every action is a
visible browser action). Distributed as a **public** repo under `PredictMe-me`.

## Flow

1. **Preconditions** — claude-in-chrome present; `url` provided.
2. **Open & auth check** — read `localStorage.predictme_session`; if no live session, STOP and ask
   the user to connect their wallet (extension connection can't be automated).
3. **Practice mode** — click the `LIVE | PRACTICE` toggle to PRACTICE, handling the confirm modal.
4. **Faucet (best-effort)** — if TEST balance < $10, emit `claim_test_balance` over the app's
   Socket.IO using the stored JWT (grants $1000 TEST). Skip gracefully if blocked.
5. **Place bets** — grid is a `<canvas>` (no DOM cells); click by coordinate computed from the
   live canvas rect. Stake presets are real DOM buttons.
6. **Verify** — console `[PredictMe] Bet ...` lines + balance / active-bet deltas + screenshots.
7. **Report** — structured PASS/FAIL with evidence.

## Parameters

`url` (required), `bets` (3), `amount` (1), `gatewayUrl` (auto-detected).

## Constraints / known limitations

- Wallet connection is manual and one-time.
- Canvas clicks are layout-sensitive; ratios recomputed each run, not hardcoded.
- Faucet depends on the `claim_test_balance` socket event and a CSP that allows the socket.io
  dynamic import.

## Safety

PRACTICE/TEST only. Never connects wallets, enters keys, deposits, withdraws, or places LIVE bets.
URL is always parameterized — no deployment URL is hardcoded.
