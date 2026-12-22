<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Xadrez Clássico</title>
  <style>
    :root {
      --bg: #0f1419;
      --panel: #1a222c;
      --panel-2: #24303d;
      --text: #eef2f6;
      --muted: #9aa7b6;
      --accent: #769656;
      --light: #eeeed2;
      --dark: #769656;
      --last-light: #f6f669;
      --last-dark: #baca2b;
      --check: #e5484d;
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    body {
      margin: 0;
      min-height: 100dvh;
      background: var(--bg);
      color: var(--text);
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      display: flex;
      justify-content: center;
      padding: 12px;
    }

    .app {
      width: 100%;
      max-width: 960px;
      display: grid;
      grid-template-columns: minmax(0, 1fr) 290px;
      gap: 14px;
      align-items: start;
    }

    @media (max-width: 820px) {
      .app { grid-template-columns: 1fr; }
    }

    .board-col {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: var(--panel);
      padding: 8px 12px;
      border-radius: 10px;
      font-size: 14px;
    }

    .clock {
      font-variant-numeric: tabular-nums;
      background: var(--panel-2);
      padding: 4px 10px;
      border-radius: 6px;
      font-weight: 700;
    }

    .clock.active { outline: 2px solid #81b64c; }

    .board-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 1 / 1;
      border-radius: 8px;
      overflow: hidden;
      box-shadow: 0 14px 36px rgba(0,0,0,.45);
      touch-action: none;
      user-select: none;
    }

    .board {
      width: 100%;
      height: 100%;
      display: grid;
      grid-template-columns: repeat(8, 1fr);
      grid-template-rows: repeat(8, 1fr);
    }

    .sq {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
    }

    .sq.light { background: var(--light); }
    .sq.dark { background: var(--dark); }
    .sq.last.light { background: var(--last-light); }
    .sq.last.dark { background: var(--last-dark); }
    .sq.check { background: var(--check) !important; }

    .sq.legal::after {
      content: "";
      width: 28%;
      height: 28%;
      border-radius: 50%;
      background: rgba(20, 28, 20, 0.28);
      pointer-events: none;
    }

    .sq.legal.capture::after {
      width: 82%;
      height: 82%;
      background: transparent;
      border: 5px solid rgba(20, 28, 20, 0.34);
    }

    .coord-rank, .coord-file {
      position: absolute;
      font-size: 11px;
      font-weight: 700;
      pointer-events: none;
      opacity: .8;
    }
    .coord-rank { top: 3px; left: 4px; }
    .coord-file { bottom: 2px; right: 4px; }
    .sq.light .coord-rank, .sq.light .coord-file { color: var(--dark); }
    .sq.dark .coord-rank, .sq.dark .coord-file { color: var(--light); }

    .piece {
      width: 86%;
      height: 86%;
      display: flex;
      align-items: center;
      justify-content: center;
      pointer-events: none;
    }

    .piece svg {
      width: 100%;
      height: 100%;
      overflow: visible;
    }

    .side {
      background: var(--panel);
      border-radius: 12px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    select, button {
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid rgba(255,255,255,.08);
      border-radius: 8px;
      padding: 8px 10px;
      font-size: 13px;
      cursor: pointer;
    }

    button.primary {
      background: var(--accent);
      color: #fff;
      font-weight: 600;
      grid-column: span 2;
    }

    .status {
      font-size: 14px;
      font-weight: 600;
      padding: 8px 10px;
      border-radius: 8px;
      background: var(--panel-2);
    }

    .moves {
      height: 240px;
      overflow: auto;
      background: var(--bg);
      border-radius: 8px;
      padding: 8px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 12px;
      display: grid;
      grid-template-columns: 32px 1fr 1fr;
      gap: 4px 8px;
      align-content: start;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,.65);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 50;
    }
    .modal-backdrop.open { display: flex; }
    .modal {
      background: var(--panel);
      padding: 16px;
      border-radius: 12px;
      display: flex;
      gap: 10px;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="board-col">
      <div class="bar">
        <span id="top-label">Pretas (IA)</span>
        <span class="clock" id="clock-b">05:00</span>
      </div>
      <div class="board-wrap">
        <div class="board" id="board"></div>
      </div>
      <div class="bar">
        <span id="bottom-label">Brancas</span>
        <span class="clock" id="clock-w">05:00</span>
      </div>
    </div>

    <div class="side">
      <select id="mode">
        <option value="ai">Contra IA</option>
        <option value="pvp">Dois jogadores</option>
      </select>
      <select id="diff">
        <option value="1">IA: Iniciante</option>
        <option value="2" selected>IA: Intermediário</option>
        <option value="3">IA: Avançado</option>
      </select>
      <select id="theme">
        <option value="classic">Verde Clássico</option>
        <option value="wood">Madeira</option>
        <option value="slate">Ardósia</option>
      </select>
      <div class="controls">
        <button class="primary" id="btn-new">Nova partida</button>
        <button id="btn-undo">Desfazer</button>
        <button id="btn-flip">Virar</button>
      </div>
      <div class="status" id="status">Vez das Brancas</div>
      <div class="moves" id="moves"></div>
    </div>
  </div>

  <div class="modal-backdrop" id="promo-modal">
    <div class="modal" id="promo-choices"></div>
  </div>

  <script>
    // Peças tradicionais (estilo Staunton)
    const PIECE_PATHS = {
      p: `<path d="M22.5 9c-2.21 0-4 1.79-4 4 0 .89.29 1.71.78 2.38C17.33 16.5 16 18.59 16 21c0 2.03.94 3.84 2.41 5.03C15.41 27.09 11 31.58 11 39.5H34c0-7.92-4.41-12.41-7.41-13.47C28.06 24.84 29 23.03 29 21c0-2.41-1.33-4.5-3.28-5.62.49-.67.78-1.49.78-2.38 0-2.21-1.79-4-4-4z"/>`,
      r: `<path d="M9 39h27v-3H9v3zm3.5-7 1.5-2.5h17l1.5 2.5h-20zm-.5 4v-4h21v4H12zm1-7V14h19v15H13zm-3-15V9h5v2h5V9h5v2h5V9h5v5H10z"/>`,
      n: `<path d="M22 10c10.5 1 16.5 8 16 29H15c0-9 10-6.5 8-21M24 18c.38 2.91-5.55 7.37-8 9-3 2-2.82 4.34-5 4-1.042-.94 1.41-3.04 0-3-1 0 .19 1.23-1 2-1 0-4.003 1-4-4 0-2 6-12 6-12s1.89-1.9 2-3.5c-.73-.994-.5-2-.5-3 1-1 3 2.5 3 2.5h2s.78-1.992 2.5-3c1 0 1 3 1 3z"/>`,
      b: `<path d="M9 36c3.39-.97 10.11.43 13.5-2 3.39 2.43 10.11 1.03 13.5 2 0 0 1.65.54 3 2-.68.97-1.65.99-3 .5-3.39-.97-10.11.46-13.5-1-3.39 1.46-10.11.03-13.5 1-1.354.49-2.323.47-3-.5 1.354-1.94 3-2 3-2zm15-2.5c0-2-2.5-2.5-2.5-2.5s-2.5.5-2.5 2.5c0 1.65 2.5 2.5 2.5 2.5s2.5-.85 2.5-2.5zM22.5 8a2.5 2.5 0 1 0 0 5 2.5 2.5 0 1 0 0-5zM17.5 26h10M15 30h15m-7.5-14.5v5M20 18h5" stroke-linecap="round"/>`,
      q: `<path d="M8 12a2 2 0 1 1-4 0 2 2 0 0 1 4 0zm16.5-4.5a2 2 0 1 1-4 0 2 2 0 0 1 4 0zM41 12a2 2 0 1 1-4 0 2 2 0 0 1 4 0zM16 8.5a2 2 0 1 1-4 0 2 2 0 0 1 4 0zM33 9a2 2 0 1 1-4 0 2 2 0 0 1 4 0z"/><path d="M9 26c8.5-1.5 21-1.5 27 0l2-12-7 11-5-14-5 14-7-11 2 12zm16.5-12.5L22.5 25l-3-11.5M9 26c0 2 1.5 2 2.5 4 1 1.5 1 1 .5 3.5-1.5 1-1.5 2.5-1.5 2.5-1.5 1.5.5 2.5.5 2.5 6.5 1 16.5 1 23 0 0 0 1.5-1 0-2.5 0 0 .5-1.5-1-2.5-.5-2.5-.5-2 .5-3.5 1-2 2.5-2 2.5-4-8.5-1.5-18.5-1.5-27 0z"/>`,
      k: `<path d="M22.5 11.63V6M20 8h5" stroke-linecap="round"/><path d="M22.5 25s4.5-7.5 3-10.5c0 0-1-2.5-3-2.5s-3 2.5-3 2.5c-1.5 3 3 10.5 3 10.5" stroke-linecap="round"/><path d="M11.5 37c5.5 3.5 15.5 3.5 21 0v-7s9-4.5 6-10.5c-4-6.5-13.5-3.5-16 4V27v-3.5c-3.5-7.5-13-10.5-16-4-3 6 5 10 5 10V37z"/><path d="M11.5 30c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0m-21 3.5c5.5-3 15.5-3 21 0"/>`
    };

    function pieceSVG(p) {
      const isW = p[0] === 'w';
      const fill = isW ? '#fff' : '#222';
      const stroke = isW ? '#181818' : '#f2f2f2';
      return `<svg viewBox="0 0 45 45"><g fill="${fill}" stroke="${stroke}" stroke-width="1.6" stroke-linejoin="round">${PIECE_PATHS[p[1]]}</g></svg>`;
    }

    const INIT_BOARD = [
      ['bR','bN','bB','bQ','bK','bB','bN','bR'],
      ['bP','bP','bP','bP','bP','bP','bP','bP'],
      [null,null,null,null,null,null,null,null],
      [null,null,null,null,null,null,null,null],
      [null,null,null,null,null,null,null,null],
      [null,null,null,null,null,null,null,null],
      ['wP','wP','wP','wP','wP','wP','wP','wP'],
      ['wR','wN','wB','wQ','wK','wB','wN','wR']
    ].map(r => r.map(x => x ? [x[0], x[1].toLowerCase()] : null));

    const VALUES = { p: 100, n: 320, b: 330, r: 500, q: 900, k: 20000 };

    let state, selected, legalForSelected, flipped, gameOver, aiBusy, pendingPromo;
    let clocks = { w: 300, b: 300 };
    let timerId = null;

    const boardEl = document.getElementById('board');
    const statusEl = document.getElementById('status');
    const movesEl = document.getElementById('moves');

    function cloneState(s) {
      return {
        board: s.board.map(r => r.slice()),
        turn: s.turn,
        castling: { ...s.castling },
        ep: s.ep ? [...s.ep] : null,
        lastMove: s.lastMove ? { ...s.lastMove } : null,
        san: s.san.slice()
      };
    }

    function newGame() {
      state = {
        board: INIT_BOARD.map(r => r.slice()),
        turn: 'w',
        castling: { wK: true, wQ: true, bK: true, bQ: true },
        ep: null,
        lastMove: null,
        san: []
      };
      selected = null;
      legalForSelected = [];
      gameOver = false;
      aiBusy = false;
      pendingPromo = null;
      clocks = { w: 300, b: 300 };
      startClock();
      render();
    }

    function startClock() {
      clearInterval(timerId);
      timerId = setInterval(() => {
        if (gameOver || pendingPromo) return;
        clocks[state.turn] = Math.max(0, clocks[state.turn] - 1);
        updateClocks();
        if (clocks[state.turn] === 0) {
          gameOver = true;
          statusEl.textContent = state.turn === 'w' ? 'Tempo esgotado — Pretas vencem' : 'Tempo esgotado — Brancas vencem';
        }
      }, 1000);
    }

    function updateClocks() {
      const fmt = s => `${String(Math.floor(s/60)).padStart(2,'0')}:${String(s%60).padStart(2,'0')}`;
      document.getElementById('clock-w').textContent = fmt(clocks.w);
      document.getElementById('clock-b').textContent = fmt(clocks.b);
      document.getElementById('clock-w').classList.toggle('active', state.turn === 'w' && !gameOver);
      document.getElementById('clock-b').classList.toggle('active', state.turn === 'b' && !gameOver);
    }

    function inBounds(r, c) { return r >= 0 && r < 8 && c >= 0 && c < 8; }

    function findKing(board, color) {
      for (let r = 0; r < 8; r++)
        for (let c = 0; c < 8; c++)
          if (board[r][c] && board[r][c][0] === color && board[r][c][1] === 'k') return [r, c];
      return null;
    }

    function isAttacked(board, tr, tc, byColor) {
      const pDir = byColor === 'w' ? 1 : -1;
      for (const dc of [-1, 1]) {
        const pr = tr + pDir, pc = tc + dc;
        if (inBounds(pr, pc) && board[pr][pc]?.[0] === byColor && board[pr][pc][1] === 'p') return true;
      }
      for (const [dr, dc] of [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]]) {
        const r = tr + dr, c = tc + dc;
        if (inBounds(r, c) && board[r][c]?.[0] === byColor && board[r][c][1] === 'n') return true;
      }
      for (const [dr, dc] of [[-1,0],[1,0],[0,-1],[0,1]]) {
        let r = tr + dr, c = tc + dc;
        while (inBounds(r, c)) {
          const p = board[r][c];
          if (p) { if (p[0] === byColor && (p[1] === 'r' || p[1] === 'q')) return true; break; }
          r += dr; c += dc;
        }
      }
      for (const [dr, dc] of [[-1,-1],[-1,1],[1,-1],[1,1]]) {
        let r = tr + dr, c = tc + dc;
        while (inBounds(r, c)) {
          const p = board[r][c];
          if (p) { if (p[0] === byColor && (p[1] === 'b' || p[1] === 'q')) return true; break; }
          r += dr; c += dc;
        }
      }
      for (let dr = -1; dr <= 1; dr++)
        for (let dc = -1; dc <= 1; dc++)
          if (dr || dc) {
            const r = tr + dr, c = tc + dc;
            if (inBounds(r, c) && board[r][c]?.[0] === byColor && board[r][c][1] === 'k') return true;
          }
      return false;
    }

    function pseudoMoves(s, color) {
      const moves = [];
      const enemy = color === 'w' ? 'b' : 'w';
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          const p = s.board[r][c];
          if (!p || p[0] !== color) continue;
          const t = p[1];
          if (t === 'p') {
            const dir = color === 'w' ? -1 : 1;
            const start = color === 'w' ? 6 : 1;
            const promoRow = color === 'w' ? 0 : 7;
            if (inBounds(r + dir, c) && !s.board[r + dir][c]) {
              if (r + dir === promoRow) for (const pr of ['q','r','b','n']) moves.push({fr:r,fc:c,tr:r+dir,tc:c,promo:pr});
              else {
                moves.push({fr:r,fc:c,tr:r+dir,tc:c});
                if (r === start && !s.board[r + 2*dir][c]) moves.push({fr:r,fc:c,tr:r+2*dir,tc:c,doublePush:true});
              }
            }
            for (const dc of [-1, 1]) {
              const nr = r + dir, nc = c + dc;
              if (!inBounds(nr, nc)) continue;
              if (s.board[nr][nc]?.[0] === enemy) {
                if (nr === promoRow) for (const pr of ['q','r','b','n']) moves.push({fr:r,fc:c,tr:nr,tc:nc,promo:pr});
                else moves.push({fr:r,fc:c,tr:nr,tc:nc});
              } else if (s.ep && s.ep[0] === nr && s.ep[1] === nc) {
                moves.push({fr:r,fc:c,tr:nr,tc:nc,ep:true});
              }
            }
          } else if (t === 'n') {
            for (const [dr, dc] of [[-2,-1],[-2,1],[-1,-2],[-1,2],[1,-2],[1,2],[2,-1],[2,1]]) {
              const nr = r+dr, nc = c+dc;
              if (inBounds(nr, nc) && s.board[nr][nc]?.[0] !== color) moves.push({fr:r,fc:c,tr:nr,tc:nc});
            }
          } else if (t === 'k') {
            for (let dr=-1;dr<=1;dr++) for (let dc=-1;dc<=1;dc++) if (dr||dc) {
              const nr=r+dr, nc=c+dc;
              if (inBounds(nr,nc) && s.board[nr][nc]?.[0] !== color) moves.push({fr:r,fc:c,tr:nr,tc:nc});
            }
            const row = color === 'w' ? 7 : 0;
            if (r === row && c === 4 && !isAttacked(s.board, row, 4, enemy)) {
              if (s.castling[color+'K'] && !s.board[row][5] && !s.board[row][6] && s.board[row][7]?.[1]==='r' &&
                  !isAttacked(s.board, row, 5, enemy) && !isAttacked(s.board, row, 6, enemy))
                moves.push({fr:row,fc:4,tr:row,tc:6,castle:'K'});
              if (s.castling[color+'Q'] && !s.board[row][3] && !s.board[row][2] && !s.board[row][1] && s.board[row][0]?.[1]==='r' &&
                  !isAttacked(s.board, row, 3, enemy) && !isAttacked(s.board, row, 2, enemy))
                moves.push({fr:row,fc:4,tr:row,tc:2,castle:'Q'});
            }
          } else {
            const dirs = t === 'b' ? [[-1,-1],[-1,1],[1,-1],[1,1]]
                       : t === 'r' ? [[-1,0],[1,0],[0,-1],[0,1]]
                       : [[-1,-1],[-1,1],[1,-1],[1,1],[-1,0],[1,0],[0,-1],[0,1]];
            for (const [dr, dc] of dirs) {
              let nr=r+dr, nc=c+dc;
              while (inBounds(nr, nc)) {
                const target = s.board[nr][nc];
                if (!target) moves.push({fr:r,fc:c,tr:nr,tc:nc});
                else { if (target[0] === enemy) moves.push({fr:r,fc:c,tr:nr,tc:nc}); break; }
                nr+=dr; nc+=dc;
              }
            }
          }
        }
      }
      return moves;
    }

    function applyMove(s, m) {
      const ns = cloneState(s);
      const p = ns.board[m.fr][m.fc];
      const enemy = p[0] === 'w' ? 'b' : 'w';
      const cap = m.ep ? ns.board[m.fr][m.tc] : ns.board[m.tr][m.tc];

      ns.board[m.tr][m.tc] = p;
      ns.board[m.fr][m.fc] = null;
      if (m.ep) ns.board[m.fr][m.tc] = null;

      if (m.castle) {
        const row = m.fr;
        if (m.castle === 'K') { ns.board[row][5] = ns.board[row][7]; ns.board[row][7] = null; }
        else { ns.board[row][3] = ns.board[row][0]; ns.board[row][0] = null; }
      }

      if (m.promo) ns.board[m.tr][m.tc] = [p[0], m.promo];

      if (p[1] === 'k') { ns.castling[p[0]+'K'] = false; ns.castling[p[0]+'Q'] = false; }
      if (p[1] === 'r') {
        if (m.fr === 7 && m.fc === 0) ns.castling.wQ = false;
        if (m.fr === 7 && m.fc === 7) ns.castling.wK = false;
        if (m.fr === 0 && m.fc === 0) ns.castling.bQ = false;
        if (m.fr === 0 && m.fc === 7) ns.castling.bK = false;
      }
      if (m.tr === 7 && m.tc === 0) ns.castling.wQ = false;
      if (m.tr === 7 && m.tc === 7) ns.castling.wK = false;
      if (m.tr === 0 && m.tc === 0) ns.castling.bQ = false;
      if (m.tr === 0 && m.tc === 7) ns.castling.bK = false;

      ns.ep = m.doublePush ? [(m.fr + m.tr)/2, m.fc] : null;
      ns.lastMove = m;
      ns.turn = enemy;

      const files = 'abcdefgh';
      const san = m.castle === 'K' ? 'O-O' : m.castle === 'Q' ? 'O-O-O'
        : `${p[1]!=='p'?p[1].toUpperCase():''}${cap||m.ep?(p[1]==='p'?files[m.fc]:'')+'x':''}${files[m.tc]}${8-m.tr}${m.promo?'='+m.promo.toUpperCase():''}`;
      ns.san.push(san);
      return ns;
    }

    function legalMoves(s, color = s.turn) {
      return pseudoMoves(s, color).filter(m => {
        const ns = applyMove(s, m);
        const kp = findKing(ns.board, color);
        return kp && !isAttacked(ns.board, kp[0], kp[1], color === 'w' ? 'b' : 'w');
      });
    }

    function evaluate(s) {
      let score = 0;
      for (let r = 0; r < 8; r++)
        for (let c = 0; c < 8; c++) {
          const p = s.board[r][c];
          if (!p) continue;
          const v = VALUES[p[1]];
          score += p[0] === 'w' ? v : -v;
        }
      return score;
    }

    function minimax(s, depth, alpha, beta, maxing, deadline) {
      if (depth === 0 || performance.now() > deadline) return evaluate(s);
      const moves = legalMoves(s);
      if (!moves.length) {
        const kp = findKing(s.board, s.turn);
        const inCheck = kp && isAttacked(s.board, kp[0], kp[1], s.turn === 'w' ? 'b' : 'w');
        return inCheck ? (maxing ? -99999 : 99999) : 0;
      }
      moves.sort((a,b) => (s.board[b.tr][b.tc]?1:0) - (s.board[a.tr][a.tc]?1:0));
      if (maxing) {
        let best = -Infinity;
        for (const m of moves) {
          best = Math.max(best, minimax(applyMove(s, m), depth - 1, alpha, beta, false, deadline));
          alpha = Math.max(alpha, best);
          if (beta <= alpha) break;
        }
        return best;
      } else {
        let best = Infinity;
        for (const m of moves) {
          best = Math.min(best, minimax(applyMove(s, m), depth - 1, alpha, beta, true, deadline));
          beta = Math.min(beta, best);
          if (beta <= alpha) break;
        }
        return best;
      }
    }

    function triggerAI() {
      if (gameOver || aiBusy || state.turn !== 'b' || document.getElementById('mode').value !== 'ai') return;
      aiBusy = true;
      statusEl.textContent = 'IA pensando...';
      setTimeout(() => {
        const depth = Number(document.getElementById('diff').value);
        const moves = legalMoves(state);
