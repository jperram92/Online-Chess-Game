Awesome project. Here’s a practical, end-to-end guide to ship a 1-v-1 online chess game with invites over WebSockets. It starts with a minimal MVP you can run locally, then adds production-grade features (clocks, reconnection, persistence, scaling).

---

# 1) Tech Stack (lean + proven)

* **Backend:** Node.js, Express (for invites/health), `ws` (native WebSocket), `chess.js` (legal move/PGN/FEN).
* **Frontend:** Vanilla HTML/CSS/JS; CSS Grid board; WebSocket client.
* **IDs & Security:** `uuid` for invite/game IDs; short-lived join tokens.
* **(Optional prod)** Redis (session store & pub/sub), Postgres (game archive), Nginx (TLS & reverse proxy), Docker.

---

# 2) Architecture (at a glance)

```mermaid
sequenceDiagram
  participant U1 as Player A (Browser)
  participant U2 as Player B (Browser)
  participant API as Express API
  participant WS as WS Server (Node)
  U1->>API: POST /invites (auth optional)
  API-->>U1: {inviteId, joinUrl, joinTokenA}
  U1->>U2: share joinUrl (link with inviteId)
  U1->>WS: WS connect + {inviteId, token: joinTokenA}
  U2->>API: GET /invites/:inviteId/accept
  API-->>U2: {gameId, joinTokenB}
  U2->>WS: WS connect + {gameId, token: joinTokenB}
  WS-->>U1: game:ready {colors, fen}
  WS-->>U2: game:ready {colors, fen}
  U1->>WS: move:submit {from,to,promo}
  WS-->>U1: move:applied {fen, san, clocks}
  WS-->>U2: move:applied {fen, san, clocks}
```

---

# 3) Data Model (MVP)

**Invite**

* `inviteId (uuid)`, `createdAt`, `hostSide? ('w'|'b'|'random')`, `expiration`
* `joinTokenHost`, `joinTokenGuest (set on accept)`

**Game**

* `gameId (uuid)`, `fen`, `turn ('w'|'b')`, `players: {white: userId?, black: userId?}`
* `status: 'waiting'|'active'|'mate'|'draw'|'resigned'|'timeout'`
* `pgn`, `lastMoveAt`, `clocks: {wMs, bMs, incrementMs}`

---

# 4) WebSocket Protocol (JSON)

**Client → Server**

* `hello`: `{type:'hello', gameId?, inviteId?, token}`
* `move:submit`: `{type:'move:submit', from:'e2', to:'e4', promotion?:'qrbn'}`
* `chat:send`: `{type:'chat:send', text}`
* `control:resign` / `control:offerDraw` / `control:acceptDraw`
* `pong`: `{type:'pong'}` (keepalive)

**Server → Client**

* `game:ready`: `{type:'game:ready', gameId, yourColor, fen, clocks, pgn}`
* `move:applied`: `{type:'move:applied', fen, san, pgn, clocks, turn}`
* `game:ended`: `{type:'game:ended', reason, winner?}`
* `chat:recv`: `{type:'chat:recv', from, text, ts}`
* `error`: `{type:'error', code, message}`

---

# 5) Backend – Minimal Server (Node + Express + ws)

> Create `server/` then run `npm init -y && npm i express ws uuid chess.js cors`

**`server/index.js`**

```js
const express = require('express');
const cors = require('cors');
const { WebSocketServer } = require('ws');
const { v4: uuid } = require('uuid');
const { Chess } = require('chess.js');

const app = express();
app.use(cors());
app.use(express.json());

/** In-memory stores (swap for Redis/Postgres in prod) */
const invites = new Map(); // inviteId -> {...}
const games = new Map();   // gameId -> {...}
const sockets = new Map(); // ws -> {gameId, color, userId}

function makeToken() { return uuid(); }
function nowMs() { return Date.now(); }

/** Create invite */
app.post('/invites', (req, res) => {
  const inviteId = uuid();
  const joinTokenHost = makeToken();
  invites.set(inviteId, {
    inviteId,
    createdAt: new Date().toISOString(),
    hostSide: (req.body && req.body.hostSide) || 'random',
    joinTokenHost,
    expiresAt: nowMs() + 1000 * 60 * 20 // 20 min
  });
  res.json({
    inviteId,
    joinUrl: `${req.protocol}://${req.get('host')}/join/${inviteId}`,
    joinTokenHost
  });
});

/** Accept invite -> create game */
app.get('/invites/:inviteId/accept', (req, res) => {
  const inv = invites.get(req.params.inviteId);
  if (!inv || inv.expiresAt < nowMs()) return res.status(404).json({error:'Invite expired'});
  const gameId = uuid();
  const colors = (() => {
    if (inv.hostSide === 'w') return {host: 'w', guest: 'b'};
    if (inv.hostSide === 'b') return {host: 'b', guest: 'w'};
    return Math.random() < 0.5 ? {host:'w', guest:'b'} : {host:'b', guest:'w'};
  })();
  const chess = new Chess();
  const game = {
    gameId,
    chess,
    status: 'waiting',
    players: { white: null, black: null },
    tokens: { w: inv.joinTokenHost, b: makeToken() }, // assign host token to color later
    inviteId: inv.inviteId,
    pgn: '',
    clocks: { wMs: 5*60*1000, bMs: 5*60*1000, incrementMs: 2000 },
    lastSwitch: nowMs(),
    colorMap: colors
  };
  // Map host token to chosen color
  game.tokens[colors.host] = inv.joinTokenHost;
  // Guest token
  const guestToken = makeToken();
  game.tokens[colors.guest] = guestToken;

  games.set(gameId, game);
  invites.delete(inv.inviteId);
  res.json({ gameId, guestToken });
});

/** Health */
app.get('/health', (_, res) => res.json({ok:true}));

const server = app.listen(8080, () => {
  console.log('HTTP on :8080');
});

/** WebSocket server */
const wss = new WebSocketServer({ server });

function broadcast(game, payload) {
  for (const [ws, meta] of sockets.entries()) {
    if (meta.gameId === game.gameId) {
      try { ws.send(JSON.stringify(payload)); } catch {}
    }
  }
}

function colorOf(ws) { return sockets.get(ws)?.color; }

function tickClocks(game) {
  if (game.status !== 'active') return;
  const turn = game.chess.turn(); // 'w'|'b'
  const elapsed = nowMs() - game.lastSwitch;
  if (turn === 'w') game.clocks.wMs = Math.max(0, game.clocks.wMs - elapsed);
  else game.clocks.bMs = Math.max(0, game.clocks.bMs - elapsed);
  game.lastSwitch = nowMs();

  if (game.clocks.wMs === 0 || game.clocks.bMs === 0) {
    game.status = 'timeout';
    const winner = game.clocks.wMs === 0 ? 'b' : 'w';
    broadcast(game, { type:'game:ended', reason:'timeout', winner });
  }
}

setInterval(() => {
  // light clock maintenance
  for (const game of games.values()) tickClocks(game);
}, 1000);

wss.on('connection', (ws) => {
  ws.on('message', (raw) => {
    let msg; try { msg = JSON.parse(raw); } catch { return; }

    // handshake
    if (msg.type === 'hello') {
      const { inviteId, gameId, token } = msg;
      let game = gameId ? games.get(gameId) : null;

      if (!game && inviteId) {
        // attach to game created from invite
        for (const g of games.values()) if (g.inviteId === inviteId) game = g;
      }
      if (!game) return ws.send(JSON.stringify({type:'error', code:'NO_GAME', message:'Game not found'}));

      // validate token matches one side
      let color = null;
      if (token === game.tokens.w) color = 'w';
      if (token === game.tokens.b) color = 'b';
      if (!color) return ws.send(JSON.stringify({type:'error', code:'BAD_TOKEN', message:'Invalid token'}));

      sockets.set(ws, { gameId: game.gameId, color, userId: uuid() });

      // Activate game when second player joins
      const peers = [...sockets.values()].filter(s => s.gameId === game.gameId);
      if (peers.length >= 2 && game.status === 'waiting') {
        game.status = 'active';
        game.lastSwitch = nowMs();
      }

      ws.send(JSON.stringify({
        type:'game:ready',
        gameId: game.gameId,
        yourColor: color,
        fen: game.chess.fen(),
        pgn: game.chess.pgn(),
        clocks: game.clocks
      }));
      return;
    }

    // move submit
    if (msg.type === 'move:submit') {
      const meta = sockets.get(ws);
      if (!meta) return;
      const game = games.get(meta.gameId);
      if (!game || game.status !== 'active') return;

      // ensure it's your turn
      if ((game.chess.turn() === 'w' && meta.color !== 'w') ||
          (game.chess.turn() === 'b' && meta.color !== 'b')) {
        return ws.send(JSON.stringify({type:'error', code:'NOT_YOUR_TURN'}));
      }

      // apply move
      const m = game.chess.move({ from: msg.from, to: msg.to, promotion: msg.promotion || 'q' });
      if (!m) return ws.send(JSON.stringify({type:'error', code:'ILLEGAL_MOVE'}));

      // clock: add increment to side that just moved, switch timer
      if (meta.color === 'w') game.clocks.wMs += game.clocks.incrementMs;
      else game.clocks.bMs += game.clocks.incrementMs;
      game.lastSwitch = nowMs();

      const payload = {
        type:'move:applied',
        fen: game.chess.fen(),
        san: m.san,
        pgn: game.chess.pgn(),
        turn: game.chess.turn(),
        clocks: game.clocks
      };
      broadcast(game, payload);

      // terminal?
      if (game.chess.isGameOver()) {
        game.status = game.chess.isCheckmate() ? 'mate' : 'draw';
        broadcast(game, {
          type:'game:ended',
          reason: game.status,
          winner: game.chess.isCheckmate() ? (meta.color === 'w' ? 'w' : 'b') : undefined
        });
      }
      return;
    }

    if (msg.type === 'control:resign') {
      const meta = sockets.get(ws); if (!meta) return;
      const game = games.get(meta.gameId); if (!game) return;
      game.status = 'resigned';
      broadcast(game, { type:'game:ended', reason:'resigned', winner: meta.color === 'w' ? 'b' : 'w' });
      return;
    }

    if (msg.type === 'chat:send') {
      const meta = sockets.get(ws); if (!meta) return;
      const game = games.get(meta.gameId); if (!game) return;
      broadcast(game, { type:'chat:recv', from: meta.color, text: (msg.text||'').slice(0,256), ts: Date.now() });
      return;
    }
  });

  ws.on('close', () => {
    sockets.delete(ws);
  });
});

```

**Run it**

```bash
node server/index.js
# HTTP on :8080; WS upgrades on same port
```

---

# 6) Frontend – Minimal Client (no frameworks)

Create `client/index.html` and open it in a static server (or serve from Express).

**`client/index.html`**

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <title>WebSocket Chess</title>
  <style>
    body { font-family: system-ui, sans-serif; display:flex; gap:24px; padding:24px; }
    #board { display:grid; grid-template-columns: repeat(8, 64px); grid-template-rows: repeat(8,64px); border:2px solid #333 }
    .sq { width:64px; height:64px; display:flex; align-items:center; justify-content:center; font-size:34px; cursor:pointer; }
    .light { background:#eeeed2 } .dark { background:#769656; color:#fff }
    .sel { outline:3px solid #f39c12 }
    #right { width:280px }
    #log { height:320px; overflow:auto; border:1px solid #ddd; padding:8px; }
    #fen { font-size:12px; word-break:break-all; }
    button { padding:8px 12px; }
  </style>
</head>
<body>
  <div>
    <div id="board"></div>
    <div style="margin-top:8px;">
      <button id="resign">Resign</button>
      <span id="clocks"></span>
    </div>
    <div id="fen"></div>
  </div>
  <div id="right">
    <div>
      <button id="createInvite">Create Invite</button>
      <input id="inviteId" placeholder="inviteId" />
      <button id="acceptInvite">Accept</button>
    </div>
    <div style="margin-top:8px;">
      <input id="wsUrl" value="ws://localhost:8080" style="width:100%" />
      <input id="token" placeholder="join token" style="width:100%" />
      <button id="connect">Connect WS</button>
    </div>
    <div style="margin-top:8px;">
      <input id="chatInput" placeholder="say hi..." style="width:100%" />
      <button id="sendChat">Send</button>
      <div id="log"></div>
    </div>
  </div>

  <script>
    const boardEl = document.getElementById('board');
    const fenEl = document.getElementById('fen');
    const clocksEl = document.getElementById('clocks');
    const logEl = document.getElementById('log');

    const files = ['a','b','c','d','e','f','g','h'];
    const ranks = [8,7,6,5,4,3,2,1];

    let ws=null, gameId=null, yourColor='w', sel=null, position={}; // map 'e4'->piece
    let wMs=300000, bMs=300000, turn='w';

    function renderBoard() {
      boardEl.innerHTML='';
      for (let r of ranks) {
        for (let fIdx=0; fIdx<8; fIdx++) {
          const f = files[fIdx];
          const sq = f + r;
          const div = document.createElement('div');
          div.className = 'sq ' + (((fIdx+r)%2===0)?'light':'dark');
          div.dataset.sq = sq;
          div.textContent = pieceChar(position[sq]);
          if (sel === sq) div.classList.add('sel');
          div.onclick = () => onSquareClick(sq);
          boardEl.appendChild(div);
        }
      }
    }
    function pieceChar(p) {
      if (!p) return '';
      const map = { 'p':'♟','r':'♜','n':'♞','b':'♝','q':'♛','k':'♚',
                    'P':'♙','R':'♖','N':'♘','B':'♗','Q':'♕','K':'♔' };
      return map[p] || '';
    }
    function fenToPos(fen) {
      const [placement] = fen.split(' ');
      const rows = placement.split('/');
      const pos={}; rows.forEach((row, i) => {
        let fileIdx=0;
        for (const ch of row) {
          if (/\d/.test(ch)) fileIdx += parseInt(ch,10);
          else {
            const sq = files[fileIdx] + (8 - i);
            pos[sq] = ch;
            fileIdx++;
          }
        }
      });
      return pos;
    }
    function onSquareClick(sq) {
      if (!sel) { sel = sq; renderBoard(); return; }
      if (sel === sq) { sel=null; renderBoard(); return; }
      send({type:'move:submit', from: sel, to: sq});
      sel = null; // server will validate and re-render
    }
    function send(obj){ if(ws && ws.readyState===1) ws.send(JSON.stringify(obj)); }

    // Invite helpers
    document.getElementById('createInvite').onclick = async () => {
      const r = await fetch('http://localhost:8080/invites', {method:'POST', headers:{'Content-Type':'application/json'}, body: JSON.stringify({hostSide:'random'})});
      const j = await r.json();
      document.getElementById('inviteId').value = j.inviteId;
      document.getElementById('token').value = j.joinTokenHost;
      log(`Invite created. Share this inviteId: ${j.inviteId}`);
    };
    document.getElementById('acceptInvite').onclick = async () => {
      const id = document.getElementById('inviteId').value.trim();
      const r = await fetch(`http://localhost:8080/invites/${id}/accept`);
      const j = await r.json();
      gameId = j.gameId;
      document.getElementById('token').value = j.guestToken;
      log(`Accepted invite. gameId: ${gameId}`);
    };

    // WS connect
    document.getElementById('connect').onclick = () => {
      const url = document.getElementById('wsUrl').value;
      const token = document.getElementById('token').value.trim();
      ws = new WebSocket(url);
      ws.onopen = () => {
        const inviteId = document.getElementById('inviteId').value.trim() || undefined;
        ws.send(JSON.stringify({type:'hello', inviteId, gameId, token}));
      };
      ws.onmessage = (ev) => {
        const msg = JSON.parse(ev.data);
        if (msg.type === 'game:ready') {
          gameId = msg.gameId; yourColor = msg.yourColor;
          position = fenToPos(msg.fen); fenEl.textContent = msg.fen;
          wMs = msg.clocks.wMs; bMs = msg.clocks.bMs;
          log(`Joined as ${yourColor==='w'?'White':'Black'}`);
          renderBoard(); renderClocks();
        }
        if (msg.type === 'move:applied') {
          position = fenToPos(msg.fen); fenEl.textContent = msg.fen;
          wMs = msg.clocks.wMs; bMs = msg.clocks.bMs; turn = msg.turn;
          renderBoard(); renderClocks();
        }
        if (msg.type === 'game:ended') {
          log(`Game ended: ${msg.reason}${msg.winner?` – winner: ${msg.winner}`:''}`);
        }
        if (msg.type === 'chat:recv') {
          log(`${msg.from}: ${msg.text}`);
        }
        if (msg.type === 'error') {
          log(`Error: ${msg.code} – ${msg.message}`);
        }
      };
      ws.onclose = () => log('Disconnected.');
    };

    document.getElementById('sendChat').onclick = () => {
      const i = document.getElementById('chatInput');
      const t = i.value.trim(); if(!t) return;
      send({type:'chat:send', text:t});
      i.value='';
    };
    document.getElementById('resign').onclick = () => send({type:'control:resign'});

    function renderClocks(){
      function fmt(ms){ const s=Math.max(0,Math.floor(ms/1000)); const m=Math.floor(s/60), ss=(s%60).toString().padStart(2,'0'); return `${m}:${ss}`; }
      clocksEl.textContent = `White ${fmt(wMs)} | Black ${fmt(bMs)} ${turn ? `(turn: ${turn})`:''}`;
    }
    function log(t){ const p=document.createElement('div'); p.textContent=t; logEl.appendChild(p); logEl.scrollTop=logEl.scrollHeight; }

    // Initial board
    position = fenToPos('rn1qkbnr/pppb1ppp/4p3/3p4/3P4/2N1PN2/PPP2PPP/R1BQKB1R w KQkq - 2 5');
    renderBoard();
  </script>
</body>
</html>
```

**How to try it locally**

1. Start server: `node server/index.js`
2. Open `client/index.html` in two browser windows.
3. In Window A: **Create Invite** → copy `inviteId` (token auto-filled).
4. In Window B: paste `inviteId` → **Accept** (gets its token).
5. Both windows: click **Connect WS**.
6. Click from-square then to-square to move. (Server enforces legality via `chess.js`.)

---

# 7) Features to Add Next

1. **Reconnection & Presence**

* Issue a `sessionId` per player and allow reconnect with `{type:'hello', gameId, token, sessionId}`.
* Keep last FEN & PGN; send `game:ready` on reconnect.

2. **Auth (optional)**

* Protect `/invites` behind a simple auth (JWT or session cookie) so you can attribute games to user accounts.

3. **Persistence**

* **Redis**: store `game:{id}` (FEN, PGN, clocks) + `players:{id}`; also pub/sub if you scale horizontally.
* **Postgres**: append **Game** (header) + **Moves** (SAN, FEN, ts) for archives and analytics.

4. **Time Controls**

* Add selectable presets (e.g., 3+2, 5+3, 10+0). Already supported in server clocks.

5. **Draw Offers / Threefold / 50-move**

* `chess.js` can detect these; wire `offer/accept` protocol messages.

6. **Spectators**

* Allow `hello` with `role:'spectator'` → read-only stream.

7. **Anti-abuse & Fair Play**

* Rate-limit `move:submit` and `chat:send`.
* Basic cheat heuristics (suspiciously strong play flags—if you want, just log first).

8. **Invite UX**

* Create a pretty `join/:inviteId` page (Express static) that does `GET /invites/:inviteId/accept` and opens WS automatically.

---

# 8) Productionizing

**Env**

```bash
PORT=8080
REDIS_URL=redis://redis:6379
NODE_ENV=production
BASE_URL=https://yourdomain.com
```

**Dockerfile**

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY server/package*.json ./
RUN npm ci --only=production
COPY server/. .
EXPOSE 8080
CMD ["node","index.js"]
```

**docker-compose.yml**

```yaml
version: "3"
services:
  api:
    build: .
    ports: ["8080:8080"]
    environment:
      - NODE_ENV=production
    depends_on: [redis]
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
```

**Reverse proxy (Nginx)**

* Terminate TLS, proxy `/` to `api:8080`, set:

  * `proxy_set_header Upgrade $http_upgrade;`
  * `proxy_set_header Connection "upgrade";`
  * `proxy_read_timeout 120s;`
  * `map $http_upgrade $connection_upgrade { default upgrade; '' close; }`

**Sticky sessions?**
Use **Redis** for socket presence + pub/sub and you can scale API replicas behind Nginx or a cloud LB without sticky sessions (each node subscribes to `game:{id}` channel; publish game events).

---

# 9) Testing & QA

* **Unit:** move validation (legal/illegal), clock math, end conditions.
* **Integration:** 2 browser clients + headless WS client.
* **Load:** simulate 100 concurrent games with a WS script.
* **Security:** fuzz `move:submit`, malformed JSON, rate limits, token misuse.

---

# 10) Nice-to-haves

* **PGN export / import** (already available via `chess.js` → `game.chess.pgn()`).
* **Opening explorer** (client-side only for fun).
* **Elo Glicko** for accounts after you add auth.
* **Email/Link invites** with one-click accept page.

---

## Quick Commands Recap

```bash
# backend
npm init -y
npm i express ws uuid chess.js cors
node server/index.js

# frontend
# open client/index.html in two tabs/windows and follow the invite flow
```

---
