---
name: predictme-bet-qa
description: Use when asked to QA-test, smoke-test, or dogfood PredictMe practice-mode betting in a real browser — claims TEST balance, places practice bets on the grid by driving Chrome, verifies the result, and reports. Requires the claude-in-chrome MCP and a browser already signed in with a wallet.
---

# PredictMe Bet QA

Drive a real Chrome browser to run an end-to-end **practice-mode** betting QA pass on a
PredictMe deployment, then report what happened with evidence.

This skill **only ever touches TEST / practice balance**. It never places real-money (LIVE)
bets, never deposits, never withdraws, and never enters credentials or private keys.

## Requirements

- The **claude-in-chrome** MCP must be available (tools prefixed `mcp__claude-in-chrome__*`).
  Load them with `ToolSearch` before use.
- A target app URL (e.g. the PredictMe web app you want to test). **Always passed in — never
  hardcode a deployment URL.**
- The browser must already be **signed in**: the user has connected their wallet once and the
  app has stored a session. Wallet-extension connection cannot be automated, so if there is no
  session the skill stops and asks the user to connect manually.

## Parameters (from the user's request; ask only if missing)

| Param | Default | Notes |
|-------|---------|-------|
| `url` | — (required) | App URL to test, e.g. `https://app.example.com` |
| `bets` | `3` | How many practice bets to place |
| `amount` | `1` | Preset stake per bet (must match a visible preset button: 1/5/10/25) |
| `gatewayUrl` | auto-detect | WS/gateway origin for the TEST-balance faucet; auto-detected from network if omitted |

## Procedure

Create a TodoWrite item per phase and work them in order.

### 1. Preconditions
1. `ToolSearch` for `select:mcp__claude-in-chrome__tabs_context_mcp,mcp__claude-in-chrome__navigate,mcp__claude-in-chrome__javascript_tool,mcp__claude-in-chrome__computer,mcp__claude-in-chrome__read_console_messages,mcp__claude-in-chrome__read_network_requests` and load them.
2. `tabs_context_mcp` with `createIfEmpty: true`. Use a **new** MCP tab (do not reuse the user's other tabs).
3. If no `url` was given, ask for it and stop.

### 2. Open & confirm signed in
1. `navigate` the MCP tab to `url`.
2. Read the session with `javascript_tool`:
   ```js
   (() => { try { const s = JSON.parse(localStorage.getItem('predictme_session')||'{}');
     const live = s.jwtToken && (!s.expiry || s.expiry > Math.floor(Date.now()/1000));
     return JSON.stringify({ signedIn: !!live, hasToken: !!s.jwtToken }); } catch(e){ return JSON.stringify({signedIn:false,error:String(e)}); } })();
   ```
3. If `signedIn` is false: **STOP**. Tell the user: "No active session — please connect your
   wallet in this browser tab, then re-run." Do not attempt to automate wallet connection.

### 2b. Enable Fast Trading (session key) — manual, one-time
Betting is gated behind a **session key**. When you reach the trading view you may see an
**"Enable Fast Trading"** modal ("Sign once, bet without wallet popups for 4 hours") with a
**"Sign with Wallet"** button. This authorizes a 4-hour session key so subsequent bets are signed
automatically (no per-bet popup) — it is what makes automated clicking possible.

**STOP and ask the user to click "Sign with Wallet" and approve in their wallet.** Do NOT click it
yourself: it triggers a wallet-extension dialog that blocks automation, and authorizing a signature
on the user's behalf is out of scope. Only continue once the modal is gone and a session exists
(re-check step 2). If the balance still reads `$0.00` and "Waiting for data…", the session key is
not yet active.

### 3. Switch to PRACTICE mode
1. Take a `computer` screenshot to see the current layout.
2. The header has a `LIVE | PRACTICE` toggle. If PRACTICE is not already active, click the
   **PRACTICE** control. Switching modes may open a confirmation modal — if a modal appears,
   click its confirm/continue button. Verify the header balance label switched to practice.
3. Never select LIVE.

### 4. Ensure TEST balance (best-effort faucet)
The practice faucet grants **$1000 TEST** when the current TEST balance is **below $10**.
1. Read the displayed balance from the header. If it is ≥ $10, skip this step.
2. Otherwise attempt the faucet over the app's socket using the stored token. Auto-detect the
   gateway origin first (or use `gatewayUrl` if provided):
   ```js
   (async () => {
     const s = JSON.parse(localStorage.getItem('predictme_session')||'{}');
     if (!s.jwtToken) return JSON.stringify({ok:false, reason:'no token'});
     // auto-detect gateway: a non-app origin the page already talked to
     const guess = '%GATEWAY_URL%'; // replace with detected/passed origin, e.g. from network requests
     try {
       const { io } = await import('https://cdn.socket.io/4.7.5/socket.io.esm.min.js');
       return await new Promise((res) => {
         const sock = io(guess, { auth: { token: s.jwtToken }, transports:['websocket','polling'] });
         sock.on('connect', () => sock.emit('claim_test_balance'));
         sock.on('claim_test_balance_response', d => { sock.close(); res(JSON.stringify({ok:!!d.success, d})); });
         sock.on('connect_error', e => { sock.close(); res(JSON.stringify({ok:false, reason:e.message})); });
         setTimeout(() => { try{sock.close()}catch{}; res(JSON.stringify({ok:false, reason:'timeout'})); }, 8000);
       });
     } catch(e){ return JSON.stringify({ok:false, reason:String(e)}); }
   })();
   ```
   To detect the gateway origin: call `read_network_requests` and look for a request to a
   `socket.io` endpoint or an origin distinct from the app's own; use that origin. If detection
   and `gatewayUrl` both fail, **skip the faucet** and tell the user to claim manually — then
   continue only if balance is sufficient.
3. If a Content-Security-Policy blocks the dynamic `import(...)`, note it in the report and fall
   back to asking the user to top up manually.

### 5. Place practice bets
The betting grid is an HTML `<canvas>` — there are no per-cell DOM elements, so cells are clicked
by coordinate. The stake preset buttons ARE real DOM buttons.
1. Click the stake preset matching `amount` (a button labelled `$1` / `$5` / `$10` / `$25`).
2. Compute click points at runtime from the live canvas rect (never hardcode pixels). **The
   `computer` tool clicks in SCREENSHOT-pixel space, which is usually scaled down from CSS-pixel
   space** (e.g. a 2018px-wide viewport renders to a 1400px-wide screenshot). Get both sizes and
   apply the scale factor, or you will click the wrong cell:
   ```js
   (() => { const c = document.querySelector('canvas'); if(!c) return 'no-canvas';
     const r = c.getBoundingClientRect();
     // page-space point just right of the NOW line, vertically centered — a live, bettable cell
     return JSON.stringify({ pageX: Math.round(r.left + r.width*0.55), pageY: Math.round(r.top + r.height*0.5), innerW: window.innerWidth, innerH: window.innerHeight }); })();
   ```
   Take a `screenshot`, note its width `Ws`/height `Hs`, then `scale = Ws / innerW`. Click at
   `(pageX*scale, pageY*scale)`. (Equivalently: just read a cell's position visually from the
   screenshot and click that — the grid cells are clearly labelled with multipliers like `3.9x`.)
3. For each of `bets`: `computer` `left_click` at the scaled point (vary the page Y by ±60px
   between bets so they land on different rows/cells). Give the app ~1s, then verify (next step).

### 6. Verify
**Primary signal — balance / active-bet delta** (most reliable). Re-read the header balance and
active-bet count and compare to before:
- A practice bet **reserves the stake**: balance drops by ~stake and/or active-bets increments.
- On settlement the bet clears (active returns toward 0); a loss leaves balance down by the stake.
- A correct `amount`-sized delta is proof the click landed on a live cell and placed a bet.

```js
(() => { const t=document.body.innerText;
  return JSON.stringify({ balance:(t.match(/\\$[\\d,]+\\.\\d{2}/)||[])[0], active:(t.match(/(\\d+)\\s*active/)||[])[1]||'0' }); })();
```

**Secondary (best-effort) — console.** Try `read_console_messages` with pattern
`\\[PredictMe\\] Bet|rejected|placed|GRID_`. Note: capture is timing-sensitive via the MCP and may
return nothing even on a successful bet — **do not treat an empty console as a failure**; trust the
balance/active delta. A `GRID_EXPIRED` line means the targeted cell aged out before the click —
recompute the rect and retry on a cell nearer the NOW line.

Take an after `computer` screenshot (the placed bet shows as a marker on the grid).

### 7. Report
Produce a concise structured report:
- Target URL, mode (PRACTICE), bets attempted / accepted / rejected (with reasons)
- Balance before → after, active-bet count change
- Any console errors or CSP/faucet issues
- before/after screenshots
- A one-line **PASS / FAIL** verdict (FAIL if 0 bets were accepted or a hard error occurred)

## Guardrails
- PRACTICE/TEST only. If the app cannot be put in practice mode, stop and report — do not bet.
- Never connect a wallet, enter a seed phrase/private key, deposit, or withdraw.
- Coordinate clicks are layout-sensitive: always recompute from the live canvas rect; if a click
  produces no console outcome, re-read the rect and retry once before reporting a miss.
