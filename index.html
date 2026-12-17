<!DOCTYPE html>
<html lang="pl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Układanka zdjęciowa na czas</title>
  <style>
    :root {
      --bg: #0f172a;
      --panel: #1e293b;
      --accent: #38bdf8;
      --accent-hover: #0ea5e9;
      --text: #f8fafc;
      --muted: #94a3b8;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background: radial-gradient(circle at top, #1e293b, var(--bg));
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 16px;
    }

    .container {
      width: 100%;
      max-width: 460px;
      background: rgba(30, 41, 59, 0.88);
      border: 1px solid rgba(148, 163, 184, 0.15);
      border-radius: 20px;
      padding: 20px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
      backdrop-filter: blur(8px);
    }

    h1 {
      text-align: center;
      font-size: 1.45rem;
      margin-bottom: 14px;
      letter-spacing: 0.4px;
    }

    .controls {
      display: flex;
      gap: 8px;
      margin-bottom: 10px;
    }

    .sub-controls {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
    }

    select, button, .file-label {
      border: none;
      border-radius: 10px;
      padding: 9px 12px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.12s ease, background 0.2s ease, opacity 0.2s ease;
      text-align: center;
    }

    select {
      background: #0f172a;
      color: var(--text);
      border: 1px solid rgba(148, 163, 184, 0.25);
      flex: 1.3;
    }

    .btn-primary {
      background: var(--accent);
      color: #082f49;
      flex: 1;
    }

    .btn-primary:hover {
      background: var(--accent-hover);
    }

    .btn-secondary, .file-label {
      background: #0f172a;
      color: var(--text);
      border: 1px solid rgba(148, 163, 184, 0.25);
      flex: 1;
      font-size: 0.82rem;
      padding: 8px 10px;
    }

    .btn-secondary:hover, .file-label:hover {
      background: #334155;
    }

    .btn-secondary.active {
      border-color: var(--accent);
      color: var(--accent);
    }

    button:active, .file-label:active {
      transform: scale(0.97);
    }

    #imageInput {
      display: none;
    }

    .stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 14px;
      text-align: center;
    }

    .stat-box {
      background: #0f172a;
      padding: 8px 6px;
      border-radius: 12px;
      border: 1px solid rgba(148, 163, 184, 0.12);
    }

    .stat-label {
      font-size: 0.7rem;
      text-transform: uppercase;
      color: var(--muted);
      letter-spacing: 0.5px;
    }

    .stat-value {
      font-size: 1.1rem;
      font-weight: 700;
      margin-top: 2px;
      font-variant-numeric: tabular-nums;
    }

    .board-wrapper {
      position: relative;
      width: 100%;
      max-height: 68vh;
      margin: 0 auto;
      display: flex;
      justify-content: center;
    }

    .board {
      position: relative;
      display: grid;
      gap: 2px;
      background: #0f172a;
      padding: 4px;
      border-radius: 12px;
      width: 100%;
      max-width: 380px;
      aspect-ratio: 9 / 16;
      overflow: hidden;
    }

    .tile {
      position: relative;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      user-select: none;
      background-repeat: no-repeat;
      background-color: #334155;
      transition: transform 0.1s ease, filter 0.15s ease;
      overflow: hidden;
    }

    .tile:hover {
      filter: brightness(1.08);
    }

    .tile.correct {
      outline: 1px solid rgba(56, 189, 248, 0.45);
      outline-offset: -1px;
    }

    .tile.empty {
      background: #0f172a !important;
      background-image: none !important;
      cursor: default;
      pointer-events: none;
      outline: none;
    }

    .tile-num {
      position: absolute;
      top: 3px;
      left: 3px;
      background: rgba(15, 23, 42, 0.72);
      color: #f8fafc;
      font-size: 0.72rem;
      font-weight: 700;
      padding: 1px 5px;
      border-radius: 4px;
      line-height: 1.2;
      pointer-events: none;
    }

    .preview-overlay {
      position: absolute;
      inset: 4px;
      border-radius: 8px;
      background-size: cover;
      background-position: center;
      display: none;
      z-index: 10;
    }

    .preview-overlay.show {
      display: block;
    }

    .hint {
      text-align: center;
      font-size: 0.82rem;
      color: var(--muted);
      margin-top: 12px;
    }

    .error-msg {
      display: none;
      margin-top: 10px;
      padding: 8px 10px;
      border-radius: 8px;
      background: rgba(245, 158, 11, 0.15);
      border: 1px solid rgba(245, 158, 11, 0.4);
      color: #fcd34d;
      font-size: 0.8rem;
      text-align: center;
    }

    /* Plansza końcowa (modal) */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(2, 6, 23, 0.82);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      backdrop-filter: blur(4px);
      z-index: 50;
    }

    .modal-overlay.show {
      display: flex;
      animation: fadeIn 0.25s ease;
    }

    .modal {
      background: var(--panel);
      border: 1px solid rgba(56, 189, 248, 0.35);
      border-radius: 20px;
      padding: 24px;
      width: 100%;
      max-width: 360px;
      text-align: center;
      box-shadow: 0 25px 60px rgba(0, 0, 0, 0.6);
    }

    .modal h2 {
      font-size: 1.55rem;
      margin-bottom: 6px;
      color: var(--accent);
    }

    .modal p.subtitle {
      color: var(--muted);
      font-size: 0.92rem;
      margin-bottom: 16px;
    }

    .modal-thumb {
      width: 110px;
      aspect-ratio: 9 / 16;
      object-fit: cover;
      border-radius: 10px;
      margin: 0 auto 16px;
      border: 2px solid var(--accent);
      display: block;
    }

    .result-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin-bottom: 18px;
    }

    .result-item {
      background: #0f172a;
      padding: 10px;
      border-radius: 12px;
    }

    .result-item.full {
      grid-column: span 2;
      border: 1px solid rgba(56, 189, 248, 0.3);
    }

    .result-item .label {
      font-size: 0.72rem;
      color: var(--muted);
      text-transform: uppercase;
    }

    .result-item .val {
      font-size: 1.3rem;
      font-weight: 700;
      margin-top: 3px;
    }

    .new-record {
      display: inline-block;
      margin-top: 6px;
      font-size: 0.75rem;
      background: #f59e0b;
      color: #451a03;
      padding: 2px 8px;
      border-radius: 999px;
      font-weight: 700;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: scale(0.95); }
      to { opacity: 1; transform: scale(1); }
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>🧩 Układanka na czas</h1>

    <div class="controls">
      <select id="sizeSelect" aria-label="Rozmiar planszy">
        <option value="3">Łatwy (3×3 — 8 kawałków)</option>
        <option value="4">Klasyczny (4×4 — 15 kawałków)</option>
        <option value="5" selected>Trudny (5×5 — 24 kawałki)</option>
        <option value="6">Ekspert (6×6 — 35 kawałków)</option>
        <option value="7">Mistrz (7×7 — 48 kawałków)</option>
      </select>
      <button id="shuffleBtn" class="btn-primary">Nowa gra</button>
    </div>

    <div class="sub-controls">
      <button id="toggleNumbersBtn" class="btn-secondary active">Numery: WŁ.</button>
      <button id="previewBtn" class="btn-secondary">Podgląd</button>
      <label for="imageInput" class="file-label">Inne zdjęcie</label>
      <input type="file" id="imageInput" accept="image/*" />
    </div>

    <div class="stats">
      <div class="stat-box">
        <div class="stat-label">Czas</div>
        <div class="stat-value" id="timeDisplay">00:00</div>
      </div>
      <div class="stat-box">
        <div class="stat-label">Ruchy</div>
        <div class="stat-value" id="movesDisplay">0</div>
      </div>
      <div class="stat-box">
        <div class="stat-label">Rekord</div>
        <div class="stat-value" id="bestDisplay">—</div>
      </div>
    </div>

    <div class="board-wrapper">
      <div class="board" id="board">
        <div class="preview-overlay" id="previewOverlay"></div>
      </div>
    </div>

    <div class="error-msg" id="errorMsg">
      Nie znaleziono pliku <strong>puzzle.jpg</strong> obok <code>index.html</code>. Wrzuć zdjęcie do repozytorium jako <code>puzzle.jpg</code> lub użyj przycisku <em>Inne zdjęcie</em>.
    </div>

    <p class="hint">Klikaj kafelki obok pustego pola, aby ułożyć zdjęcie.</p>
  </div>

  <!-- Plansza z wynikiem -->
  <div class="modal-overlay" id="resultModal">
    <div class="modal">
      <h2>🎉 Gratulacje!</h2>
      <p class="subtitle">Udało Ci się ułożyć zdjęcie.</p>
      <img id="modalThumb" class="modal-thumb" src="" alt="Ułożone zdjęcie" />

      <div class="result-grid">
        <div class="result-item">
          <div class="label">Czas</div>
          <div class="val" id="resTime">00:00</div>
        </div>
        <div class="result-item">
          <div class="label">Ruchy</div>
          <div class="val" id="resMoves">0</div>
        </div>
        <div class="result-item full">
          <div class="label">Wynik punktowy</div>
          <div class="val" id="resScore">0</div>
          <div id="newRecordBadge" class="new-record" style="display: none;">Nowy rekord!</div>
        </div>
      </div>

      <button id="playAgainBtn" class="btn-primary" style="width: 100%; padding: 12px;">
        Zagraj ponownie
      </button>
    </div>
  </div>

  <script>
    const DEFAULT_IMAGE = 'puzzle.jpg';

    const boardEl = document.getElementById('board');
    const previewOverlay = document.getElementById('previewOverlay');
    const sizeSelect = document.getElementById('sizeSelect');
    const shuffleBtn = document.getElementById('shuffleBtn');
    const toggleNumbersBtn = document.getElementById('toggleNumbersBtn');
    const previewBtn = document.getElementById('previewBtn');
    const imageInput = document.getElementById('imageInput');
    const errorMsg = document.getElementById('errorMsg');

    const timeDisplay = document.getElementById('timeDisplay');
    const movesDisplay = document.getElementById('movesDisplay');
    const bestDisplay = document.getElementById('bestDisplay');

    const resultModal = document.getElementById('resultModal');
    const modalThumb = document.getElementById('modalThumb');
    const resTime = document.getElementById('resTime');
    const resMoves = document.getElementById('resMoves');
    const resScore = document.getElementById('resScore');
    const newRecordBadge = document.getElementById('newRecordBadge');
    const playAgainBtn = document.getElementById('playAgainBtn');

    const SCORE_BASE = {
      3: 1000,
      4: 2500,
      5: 5000,
      6: 8000,
      7: 12000
    };

    let currentImageUrl = DEFAULT_IMAGE;
    let showNumbers = true;
    let size = parseInt(sizeSelect.value, 10);
    let tiles = [];
    let moves = 0;
    let seconds = 0;
    let timer = null;
    let started = false;

    function loadImage(url) {
      const img = new Image();
      img.onload = () => {
        currentImageUrl = url;
        errorMsg.style.display = 'none';
        boardEl.style.aspectRatio = `${img.naturalWidth} / ${img.naturalHeight}`;
        modalThumb.style.aspectRatio = `${img.naturalWidth} / ${img.naturalHeight}`;
        modalThumb.src = url;
        previewOverlay.style.backgroundImage = `url("${url}")`;
        renderBoard();
      };
      img.onerror = () => {
        errorMsg.style.display = 'block';
        renderBoard();
      };
      img.src = url;
    }

    function getBestKey() {
      return `photo_puzzle_best_${size}x${size}`;
    }

    function updateBestDisplay() {
      const best = localStorage.getItem(getBestKey());
      bestDisplay.textContent = best ? best : '—';
    }

    function formatTime(sec) {
      const m = String(Math.floor(sec / 60)).padStart(2, '0');
      const s = String(sec % 60).padStart(2, '0');
      return `${m}:${s}`;
    }

    function startTimer() {
      if (timer) return;
      timer = setInterval(() => {
        seconds++;
        timeDisplay.textContent = formatTime(seconds);
      }, 1000);
    }

    function stopTimer() {
      clearInterval(timer);
      timer = null;
    }

    function getNeighbors(emptyIndex) {
      const row = Math.floor(emptyIndex / size);
      const col = emptyIndex % size;
      const neighbors = [];
      if (row > 0) neighbors.push(emptyIndex - size);
      if (row < size - 1) neighbors.push(emptyIndex + size);
      if (col > 0) neighbors.push(emptyIndex - 1);
      if (col < size - 1) neighbors.push(emptyIndex + 1);
      return neighbors;
    }

    function createSolvedBoard() {
      const total = size * size;
      tiles = Array.from({ length: total }, (_, i) => (i + 1) % total);
    }

    function shuffleBoard() {
      createSolvedBoard();
      const steps = size * size * 25;
      let prevEmpty = -1;

      for (let i = 0; i < steps; i++) {
        const emptyIndex = tiles.indexOf(0);
        let neighbors = getNeighbors(emptyIndex);
        if (prevEmpty !== -1) {
          neighbors = neighbors.filter(n => n !== prevEmpty);
        }
        const pick = neighbors[Math.floor(Math.random() * neighbors.length)];
        [tiles[emptyIndex], tiles[pick]] = [tiles[pick], tiles[emptyIndex]];
        prevEmpty = emptyIndex;
      }

      if (isSolved()) {
        shuffleBoard();
      }
    }

    function renderBoard() {
      boardEl.style.gridTemplateColumns = `repeat(${size}, 1fr)`;
      boardEl.style.gridTemplateRows = `repeat(${size}, 1fr)`;
      boardEl.innerHTML = '';
      boardEl.appendChild(previewOverlay);

      tiles.forEach((value, index) => {
        const tile = document.createElement('button');
        tile.type = 'button';
        tile.className = 'tile';

        if (value === 0) {
          tile.classList.add('empty');
        } else {
          const solvedIndex = value - 1;
          const origRow = Math.floor(solvedIndex / size);
          const origCol = solvedIndex % size;
          const posX = size === 1 ? 0 : (origCol / (size - 1)) * 100;
          const posY = size === 1 ? 0 : (origRow / (size - 1)) * 100;

          tile.style.backgroundImage = `url("${currentImageUrl}")`;
          tile.style.backgroundSize = `${size * 100}% ${size * 100}%`;
          tile.style.backgroundPosition = `${posX}% ${posY}%`;

          if (value === index + 1) {
            tile.classList.add('correct');
          }

          if (showNumbers) {
            const num = document.createElement('span');
            num.className = 'tile-num';
            num.textContent = value;
            tile.appendChild(num);
          }

          tile.addEventListener('click', () => handleTileClick(index));
        }

        boardEl.appendChild(tile);
      });
    }

    function handleTileClick(index) {
      if (previewOverlay.classList.contains('show')) return;

      const emptyIndex = tiles.indexOf(0);
      const neighbors = getNeighbors(emptyIndex);
      if (!neighbors.includes(index)) return;

      if (!started) {
        started = true;
        startTimer();
      }

      [tiles[emptyIndex], tiles[index]] = [tiles[index], tiles[emptyIndex]];
      moves++;
      movesDisplay.textContent = moves;
      renderBoard();

      if (isSolved()) {
        finishGame();
      }
    }

    function isSolved() {
      for (let i = 0; i < tiles.length - 1; i++) {
        if (tiles[i] !== i + 1) return false;
      }
      return tiles[tiles.length - 1] === 0;
    }

    function finishGame() {
      stopTimer();

      const base = SCORE_BASE[size] || 1000;
      const score = Math.max(100, base - (seconds * 5) - (moves * 4));

      resTime.textContent = formatTime(seconds);
      resMoves.textContent = moves;
      resScore.textContent = score;

      const bestKey = getBestKey();
      const prevBest = parseInt(localStorage.getItem(bestKey) || '0', 10);
      if (score > prevBest) {
        localStorage.setItem(bestKey, score);
        newRecordBadge.style.display = 'inline-block';
      } else {
        newRecordBadge.style.display = 'none';
      }

      updateBestDisplay();
      resultModal.classList.add('show');
    }

    function newGame() {
      stopTimer();
      size = parseInt(sizeSelect.value, 10);
      moves = 0;
      seconds = 0;
      started = false;
      timeDisplay.textContent = '00:00';
      movesDisplay.textContent = '0';
      previewOverlay.classList.remove('show');
      previewBtn.classList.remove('active');
      resultModal.classList.remove('show');
      updateBestDisplay();
      shuffleBoard();
      renderBoard();
    }

    toggleNumbersBtn.addEventListener('click', () => {
      showNumbers = !showNumbers;
      toggleNumbersBtn.textContent = showNumbers ? 'Numery: WŁ.' : 'Numery: WYŁ.';
      toggleNumbersBtn.classList.toggle('active', showNumbers);
      renderBoard();
    });

    previewBtn.addEventListener('click', () => {
      const showing = previewOverlay.classList.toggle('show');
      previewBtn.classList.toggle('active', showing);
    });

    imageInput.addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        loadImage(ev.target.result);
        newGame();
      };
      reader.readAsDataURL(file);
    });

    sizeSelect.addEventListener('change', newGame);
    shuffleBtn.addEventListener('click', newGame);
    playAgainBtn.addEventListener('click', newGame);

    loadImage(DEFAULT_IMAGE);
    newGame();
  </script>
</body>
</html>

