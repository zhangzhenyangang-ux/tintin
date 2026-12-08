<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="mobile-web-app-capable" content="yes">
  <title>ちんこポッパー寸止めゲーム</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #1a1a2e;
      font-family: "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
      touch-action: none;
    }

    #game-container {
      position: relative;
      width: 100%;
      height: 100%;
      max-width: 500px;
      margin: 0 auto;
      background: linear-gradient(180deg, #87CEEB 0%, #E0F7FA 60%, #8BC34A 60%, #689F38 100%);
      overflow: hidden;
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    /* ========== ホーム画面 ========== */
    #home-screen {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: linear-gradient(160deg, #ff9a56 0%, #ff6b35 40%, #c44569 100%);
      z-index: 100;
      transition: opacity 0.4s ease;
    }

    #home-screen.hidden {
      opacity: 0;
      pointer-events: none;
    }

    .title {
      font-size: clamp(1.6rem, 7vw, 2.4rem);
      font-weight: 900;
      color: #fff;
      text-shadow: 3px 3px 0 #c44569, 6px 6px 0 rgba(0,0,0,0.2);
      text-align: center;
      line-height: 1.3;
      margin-bottom: 0.5rem;
      padding: 0 1rem;
    }

    .subtitle {
      font-size: 0.95rem;
      color: rgba(255,255,255,0.9);
      margin-bottom: 2rem;
      text-align: center;
    }

    .start-btn {
      background: #fff;
      color: #c44569;
      border: none;
      font-size: 1.4rem;
      font-weight: 800;
      padding: 1rem 3.5rem;
      border-radius: 999px;
      box-shadow: 0 8px 0 #a33454, 0 12px 20px rgba(0,0,0,0.25);
      cursor: pointer;
      transition: transform 0.1s, box-shadow 0.1s;
      letter-spacing: 0.1em;
    }

    .start-btn:active {
      transform: translateY(6px);
      box-shadow: 0 2px 0 #a33454, 0 4px 10px rgba(0,0,0,0.2);
    }

    .how-to {
      margin-top: 2.5rem;
      background: rgba(255,255,255,0.15);
      border-radius: 16px;
      padding: 1rem 1.2rem;
      max-width: 90%;
      color: #fff;
      font-size: 0.85rem;
      line-height: 1.6;
    }

    .how-to h3 {
      font-size: 1rem;
      margin-bottom: 0.4rem;
      text-align: center;
    }

    /* ========== UIオーバーレイ ========== */
    #ui-layer {
      position: absolute;
      inset: 0;
      pointer-events: none;
      z-index: 50;
    }

    #counter {
      position: absolute;
      top: max(12px, env(safe-area-inset-top));
      right: 14px;
      background: rgba(0,0,0,0.55);
      color: #fff;
      font-size: 1.1rem;
      font-weight: 700;
      padding: 0.4rem 0.9rem;
      border-radius: 999px;
      display: flex;
      align-items: center;
      gap: 0.4rem;
      opacity: 0;
      transition: opacity 0.3s;
    }

    #counter.visible {
      opacity: 1;
    }

    #counter .icon {
      font-size: 1.3rem;
    }

    /* 吹き出し */
    .bubble {
      position: absolute;
      background: #fff;
      color: #222;
      padding: 0.5rem 0.9rem;
      border-radius: 16px;
      font-weight: 700;
      font-size: 1.05rem;
      box-shadow: 0 4px 12px rgba(0,0,0,0.2);
      white-space: nowrap;
      opacity: 0;
      transform: scale(0.7);
      transition: opacity 0.2s, transform 0.2s;
      z-index: 60;
      pointer-events: none;
    }

    .bubble.show {
      opacity: 1;
      transform: scale(1);
    }

    .bubble::after {
      content: "";
      position: absolute;
      bottom: -8px;
      left: 50%;
      transform: translateX(-50%);
      border: 8px solid transparent;
      border-top-color: #fff;
    }

    #start-bubble {
      top: 28%;
      left: 50%;
      transform: translateX(-50%) scale(0.7);
    }

    #start-bubble.show {
      transform: translateX(-50%) scale(1);
    }

    #boki-bubble {
      top: 18%;
      left: 50%;
      transform: translateX(-50%) scale(0.7);
      background: #222;
      color: #ff3b3b;
      font-size: 1.4rem;
      letter-spacing: 0.15em;
    }

    #boki-bubble.show {
      transform: translateX(-50%) scale(1);
    }

    #boki-bubble::after {
      border-top-color: #222;
    }

    /* カウント表示 */
    #count-display {
      position: absolute;
      top: 32%;
      left: 50%;
      transform: translateX(-50%);
      font-size: 2.8rem;
      font-weight: 900;
      color: #fff;
      text-shadow: 0 0 12px #ff3b3b, 0 4px 0 #000;
      opacity: 0;
      transition: opacity 0.15s, transform 0.15s;
      z-index: 70;
      pointer-events: none;
    }

    #count-display.show {
      opacity: 1;
      transform: translateX(-50%) scale(1.15);
    }

    /* ========== ゲームオーバー ========== */
    #gameover-screen {
      position: absolute;
      inset: 0;
      background: rgba(0,0,0,0.82);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      z-index: 200;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.4s;
    }

    #gameover-screen.show {
      opacity: 1;
      pointer-events: auto;
    }

    #gameover-screen h2 {
      font-size: 2.6rem;
      color: #ff3b3b;
      text-shadow: 0 0 20px #ff0000;
      margin-bottom: 0.5rem;
      letter-spacing: 0.15em;
    }

    #final-score {
      font-size: 1.3rem;
      color: #fff;
      margin-bottom: 2rem;
    }

    .go-btns {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
      justify-content: center;
    }

    .go-btn {
      border: none;
      font-size: 1.15rem;
      font-weight: 700;
      padding: 0.9rem 1.8rem;
      border-radius: 999px;
      cursor: pointer;
      transition: transform 0.1s;
    }

    .go-btn:active {
      transform: scale(0.95);
    }

    .retry-btn {
      background: #ff6b35;
      color: #fff;
      box-shadow: 0 5px 0 #c44500;
    }

    .home-btn {
      background: #fff;
      color: #333;
      box-shadow: 0 5px 0 #aaa;
    }

    /* タップガイド（初回用） */
    #tap-guide {
      position: absolute;
      bottom: 18%;
      left: 50%;
      transform: translateX(-50%);
      background: rgba(0,0,0,0.7);
      color: #fff;
      padding: 0.6rem 1.2rem;
      border-radius: 12px;
      font-size: 0.9rem;
      opacity: 0;
      transition: opacity 0.3s;
      z-index: 80;
      pointer-events: none;
      text-align: center;
      line-height: 1.4;
    }

    #tap-guide.show {
      opacity: 1;
    }

    /* ========== 邪龍カットイン（ダンガンロンパ風） ========== */
    #cutin {
      position: absolute;
      top: 1%;
      left: 50%;
      width: 98%;
      max-width: 460px;
      transform: translateX(-50%) scale(0.3);
      opacity: 0;
      z-index: 90;
      pointer-events: none;
    }

    #cutin.show {
      animation: cutinSlam 1.35s cubic-bezier(0.2, 0.9, 0.3, 1.1) forwards;
    }

    @keyframes cutinSlam {
      0% {
        opacity: 0;
        transform: translateX(-50%) scale(0.2) rotate(-12deg);
      }
      10% {
        opacity: 1;
        transform: translateX(-50%) scale(1.2) rotate(4deg);
      }
      20% {
        transform: translateX(-50%) scale(0.97) rotate(-2deg);
      }
      30% {
        transform: translateX(-50%) scale(1.07) rotate(1deg);
      }
      55% {
        opacity: 1;
        transform: translateX(-50%) scale(1) rotate(0deg);
      }
      100% {
        opacity: 0;
        transform: translateX(-50%) scale(1.12) translateY(-40px);
      }
    }

    .cutin-bg {
      position: relative;
      width: 100%;
      height: 240px;
      background: radial-gradient(circle at 70% 40%, #ff4444 0%, #cc0000 40%, #880000 100%);
      border-radius: 14px;
      overflow: hidden;
      box-shadow: 0 0 0 5px #111, 0 0 55px rgba(255,0,0,0.75);
    }

    /* スピード線 */
    .speed-lines {
      position: absolute;
      inset: 0;
      background:
        repeating-linear-gradient(
          -25deg,
          transparent,
          transparent 6px,
          rgba(0,0,0,0.25) 6px,
          rgba(0,0,0,0.25) 9px
        );
      opacity: 0.7;
    }

    /* 大きく透ける漢字 */
    .cutin-kanji {
      position: absolute;
      left: 5%;
      top: 50%;
      transform: translateY(-50%) rotate(-8deg);
      font-size: 6.8rem;
      font-weight: 900;
      color: rgba(0,0,0,0.55);
      letter-spacing: -0.08em;
      line-height: 0.85;
      text-shadow: 2px 2px 0 rgba(0,0,0,0.3);
      z-index: 1;
      font-family: "Hiragino Mincho ProN", "Yu Mincho", serif;
    }

    .cutin-face-wrap {
      position: absolute;
      right: 2%;
      top: 50%;
      transform: translateY(-50%);
      z-index: 2;
    }

    .anime-face {
      width: 170px;
      height: 185px;
      position: relative;
    }

    .af-head {
      width: 130px;
      height: 138px;
      background: #ffe0b8;
      border-radius: 50% 50% 48% 48%;
      position: absolute;
      left: 20px;
      top: 28px;
      box-shadow: inset -6px -10px 14px rgba(0,0,0,0.12);
    }

    /* スパイクヘア */
    .af-hair {
      position: absolute;
      left: 10px;
      top: 0;
      width: 150px;
      height: 90px;
      z-index: 3;
      background:
        radial-gradient(ellipse 80px 52px at 50% 70%, #6b5b4f 60%, transparent 70%),
        radial-gradient(ellipse 40px 65px at 20% 40%, #6b5b4f 50%, transparent 70%),
        radial-gradient(ellipse 40px 70px at 80% 35%, #6b5b4f 50%, transparent 70%),
        radial-gradient(ellipse 32px 58px at 35% 15%, #6b5b4f 50%, transparent 70%),
        radial-gradient(ellipse 36px 65px at 65% 10%, #6b5b4f 50%, transparent 70%);
    }

    /* 目 */
    .af-eye {
      width: 34px;
      height: 36px;
      background: #fff;
      border-radius: 50%;
      position: absolute;
      top: 68px;
      z-index: 4;
      box-shadow: 0 0 0 3px #222;
      overflow: hidden;
    }

    .af-eye.left { left: 36px; }
    .af-eye.right { right: 36px; left: auto; }

    .af-pupil {
      width: 18px;
      height: 20px;
      background: #222;
      border-radius: 50%;
      position: absolute;
      top: 8px;
      left: 8px;
    }

    .af-shine {
      width: 10px;
      height: 10px;
      background: #fff;
      border-radius: 50%;
      position: absolute;
      top: 5px;
      left: 5px;
      box-shadow: 0 0 8px 3px #fff;
      opacity: 0;
    }

    #cutin.show .af-shine {
      animation: eyeFlash 0.45s ease-out 0.2s forwards;
    }

    @keyframes eyeFlash {
      0% { opacity: 0; transform: scale(0.2); }
      50% { opacity: 1; transform: scale(1.5); }
      100% { opacity: 1; transform: scale(1); }
    }

    /* 怒り眉 */
    .af-brow {
      width: 32px;
      height: 8px;
      background: #3e2c22;
      border-radius: 4px;
      position: absolute;
      top: 55px;
      z-index: 5;
    }

    .af-brow.left {
      left: 36px;
      transform: rotate(22deg);
    }
    .af-brow.right {
      right: 36px;
      transform: rotate(-22deg);
    }

    /* 大きく開いた口 */
    .af-mouth {
      width: 48px;
      height: 36px;
      background: #3a1010;
      border: 3px solid #222;
      border-radius: 12px 12px 50% 50%;
      position: absolute;
      left: 50%;
      top: 115px;
      transform: translateX(-50%);
      z-index: 4;
      overflow: hidden;
    }

    .af-mouth::after {
      content: "";
      position: absolute;
      bottom: 0;
      left: 0;
      right: 0;
      height: 15px;
      background: #e07070;
      border-radius: 0 0 50% 50%;
    }
  </style>
</head>
<body>
  <div id="game-container">
    <canvas id="gameCanvas"></canvas>

    <!-- ホーム -->
    <div id="home-screen">
      <div class="title">ちんこポッパー<br>寸止めゲーム</div>
      <div class="subtitle">リズムに乗って邪龍を避けろ！</div>
      <button class="start-btn" id="startBtn">スタート</button>
      <div class="how-to">
        <h3>あそびかた</h3>
        普通のちんこポッパーは自動で跨ぎます。<br>
        画面をタップするといつでもジャンプできます。<br>
        黒い<strong>邪龍</strong>が来たら「ﾎﾞｷｨ」のあと<br>
        「ワン・ツー・スリー」の<strong>スリー</strong>でジャンプして避けよう！
      </div>
    </div>

    <!-- UI -->
    <div id="ui-layer">
      <div id="counter">
        <span class="icon">🔺</span>
        <span id="count-num">0</span>
      </div>
      <div class="bubble" id="start-bubble">さぁ、行くぞ‼️</div>
      <div class="bubble" id="boki-bubble">ﾎﾞｷｨ</div>
      <div id="count-display"></div>
      <div id="tap-guide">今だ！タップしてジャンプ！</div>

      <!-- 邪龍カットイン（ダンガンロンパ風） -->
      <div id="cutin">
        <div class="cutin-bg">
          <div class="speed-lines"></div>
          <div class="cutin-kanji">邪龍</div>
          <div class="cutin-face-wrap">
            <div class="anime-face">
              <div class="af-hair"></div>
              <div class="af-head"></div>
              <div class="af-eye left">
                <div class="af-pupil"></div>
                <div class="af-shine"></div>
              </div>
              <div class="af-eye right">
                <div class="af-pupil"></div>
                <div class="af-shine"></div>
              </div>
              <div class="af-brow left"></div>
              <div class="af-brow right"></div>
              <div class="af-mouth"></div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ゲームオーバー -->
    <div id="gameover-screen">
      <h2>GAME OVER</h2>
      <div id="final-score">ちんこカウンター: 0</div>
      <div class="go-btns">
        <button class="go-btn retry-btn" id="retryBtn">もう一度</button>
        <button class="go-btn home-btn" id="homeBtn">ホーム</button>
      </div>
    </div>
  </div>

  <script>
    (() => {
      const canvas = document.getElementById('gameCanvas');
      const ctx = canvas.getContext('2d');
      const homeScreen = document.getElementById('home-screen');
      const counterEl = document.getElementById('counter');
      const countNum = document.getElementById('count-num');
      const startBubble = document.getElementById('start-bubble');
      const bokiBubble = document.getElementById('boki-bubble');
      const countDisplay = document.getElementById('count-display');
      const gameoverScreen = document.getElementById('gameover-screen');
      const finalScoreEl = document.getElementById('final-score');
      const tapGuide = document.getElementById('tap-guide');
      const cutinEl = document.getElementById('cutin');

      // ========== 状態 ==========
      let W, H, groundY;
      let state = 'home'; // home | playing | gameover
      let score = 0;
      let highScore = parseInt(localStorage.getItem('chinkoHigh') || '0', 10);
      let speed = 4.2;
      let frame = 0;
      let lastTime = 0;

      // キャラクター
      const player = {
        x: 0,
        y: 0,
        baseY: 0,
        width: 56,
        height: 90,
        legOpen: 0,       // 0〜1
        jumpOffset: 0,
        jumping: false,
        jumpTimer: 0,
        animPhase: 0,
        facing: 1
      };

      // オブジェクト（ポッパー & 邪龍）
      let objects = [];
      let nextSpawn = 0;
      let spawnInterval = 95; // frames

      // リズム関連
      let evilIncoming = false;
      let beatPhase = 0; // 0:待機 1:ボキィ表示 2:カウント中 3:ジャッジ
      let beatTimer = 0;
      let currentEvil = null;
      let canJump = false;
      let jumpWindow = false;
      let voicePlayed = [false, false, false];
      let bpm = 118;
      let beatMs = 60000 / bpm;
      let lastBeatTime = 0;
      let guideShown = false;

      // 地面スクロール
      let groundOffset = 0;

      // またぎ演出用
      let straddling = false; // 今ちんこポッパーをまたいでいるか

      // 音声
      let audioCtx = null;
      let speechReady = false;

      // カスタム音源
      const sfxStart = new Audio('start.mp3');
      const sfxDeath = new Audio('death.m4a');
      const bgm = new Audio('bgm.m4a');
      bgm.loop = true;
      bgm.volume = 0.55;
      sfxStart.volume = 1.0;
      sfxDeath.volume = 1.0;

      function playSfx(audio) {
        try {
          audio.currentTime = 0;
          const p = audio.play();
          if (p && p.catch) p.catch(() => {});
        } catch (e) {}
      }

      function startBgm() {
        try {
          bgm.currentTime = 0;
          const p = bgm.play();
          if (p && p.catch) p.catch(() => {});
        } catch (e) {}
      }

      function stopBgm() {
        try {
          bgm.pause();
          bgm.currentTime = 0;
        } catch (e) {}
      }

      // ========== リサイズ ==========
      function resize() {
        const container = document.getElementById('game-container');
        const rect = container.getBoundingClientRect();
        W = Math.floor(rect.width * devicePixelRatio);
        H = Math.floor(rect.height * devicePixelRatio);
        canvas.width = W;
        canvas.height = H;
        canvas.style.width = rect.width + 'px';
        canvas.style.height = rect.height + 'px';
        ctx.setTransform(devicePixelRatio, 0, 0, devicePixelRatio, 0, 0);
        groundY = rect.height * 0.72;
        player.x = rect.width * 0.22;
        player.baseY = groundY - player.height + 8;
        player.y = player.baseY;
      }

      window.addEventListener('resize', resize);
      resize();

      // ========== 音声 ==========
      function initAudio() {
        if (!audioCtx) {
          audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtx.state === 'suspended') audioCtx.resume();
      }

      function playBeep(freq, dur, type = 'square', vol = 0.08) {
        if (!audioCtx) return;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.value = freq;
        gain.gain.setValueAtTime(vol, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + dur);
      }

      function speak(text, rate = 1.15) {
        if (!window.speechSynthesis) return;
        window.speechSynthesis.cancel();
        const u = new SpeechSynthesisUtterance(text);
        u.lang = 'ja-JP';
        u.rate = rate;
        u.pitch = 1.35; // 少し高め = 女の子っぽく
        u.volume = 1;
        // 日本語の女声を優先
        const voices = speechSynthesis.getVoices();
        const jaFemale = voices.find(v => v.lang.startsWith('ja') && (v.name.includes('Female') || v.name.includes('女性') || v.name.includes('Kyoko') || v.name.includes('Otoya') === false));
        if (jaFemale) u.voice = jaFemale;
        speechSynthesis.speak(u);
      }

      // 声の準備
      if (window.speechSynthesis) {
        speechSynthesis.onvoiceschanged = () => { speechReady = true; };
        speechReady = speechSynthesis.getVoices().length > 0;
      }

      // ========== オブジェクト生成 ==========
      function spawnObject(isEvil = false) {
        const rect = canvas.getBoundingClientRect();
        objects.push({
          x: rect.width + 40,
          y: groundY - (isEvil ? 58 : 48),
          w: isEvil ? 42 : 36,
          h: isEvil ? 58 : 48,
          isEvil,
          passed: false,
          auraPhase: 0,
          scored: false
        });
      }

      // ========== 入力 ==========
      function handleTap() {
        if (state === 'home') return;
        if (state === 'gameover') return;
        if (player.jumping) return; // 連打防止

        initAudio();

        // いつでもジャンプ可能（直感重視）
        player.jumping = true;
        player.jumpTimer = 0;
        playBeep(880, 0.12, 'sine', 0.12);
        playBeep(1320, 0.08, 'sine', 0.08);

        // 邪龍タイミング中ならガイドを消す
        if (jumpWindow || canJump) {
          tapGuide.classList.remove('show');
        }
      }

      // キャンバスだけでなくコンテナ全体で受け付ける（iOS対策）
      const container = document.getElementById('game-container');
      container.addEventListener('pointerdown', (e) => {
        // ボタン類は除外
        if (e.target.closest('button')) return;
        e.preventDefault();
        handleTap();
      }, { passive: false });

      document.addEventListener('keydown', (e) => {
        if (e.code === 'Space' || e.code === 'ArrowUp') {
          e.preventDefault();
          handleTap();
        }
      });

      // ========== ゲーム開始 ==========
      function startGame() {
        initAudio();
        homeScreen.classList.add('hidden');
        gameoverScreen.classList.remove('show');
        score = 0;
        countNum.textContent = '0';
        counterEl.classList.add('visible');
        objects = [];
        speed = 4.2;
        spawnInterval = 95;
        nextSpawn = 40;
        frame = 0;
        evilIncoming = false;
        beatPhase = 0;
        currentEvil = null;
        canJump = false;
        jumpWindow = false;
        player.jumping = false;
        player.jumpOffset = 0;
        player.legOpen = 0;
        guideShown = false;
        straddling = false;
        cutinEl.classList.remove('show');
        state = 'playing';

        // 開始吹き出し + カスタム音声
        startBubble.classList.add('show');
        playSfx(sfxStart);
        startBgm();
        setTimeout(() => {
          startBubble.classList.remove('show');
        }, 1600);
      }

      document.getElementById('startBtn').addEventListener('click', startGame);
      document.getElementById('retryBtn').addEventListener('click', startGame);
      document.getElementById('homeBtn').addEventListener('click', () => {
        gameoverScreen.classList.remove('show');
        homeScreen.classList.remove('hidden');
        counterEl.classList.remove('visible');
        stopBgm();
        state = 'home';
        objects = [];
        player.jumping = false;
        player.jumpOffset = 0;
      });

      // ========== ゲームオーバー ==========
      function gameOver() {
        state = 'gameover';
        stopBgm();
        playSfx(sfxDeath);
        if (score > highScore) {
          highScore = score;
          localStorage.setItem('chinkoHigh', highScore);
        }
        finalScoreEl.textContent = `ちんこカウンター: ${score}` + (highScore > 0 ? `  (ハイスコア: ${highScore})` : '');
        gameoverScreen.classList.add('show');
        // 暗転はCSSで
      }

      // ========== 描画ヘルパー ==========
      function drawCone(x, y, w, h, isEvil, auraPhase) {
        ctx.save();
        if (isEvil) {
          // 禍々しいオーラ
          const glow = 12 + Math.sin(auraPhase) * 6;
          ctx.shadowColor = '#9b00ff';
          ctx.shadowBlur = glow;
          // 外側の暗いオーラ
          ctx.fillStyle = 'rgba(80,0,120,0.35)';
          ctx.beginPath();
          ctx.ellipse(x + w/2, y + h*0.7, w*0.9, h*0.55, 0, 0, Math.PI*2);
          ctx.fill();
        }

        // 本体
        const topW = w * 0.22;
        const baseY = y + h;
        const topY = y + h * 0.12;

        ctx.beginPath();
        ctx.moveTo(x + w/2 - topW/2, topY);
        ctx.lineTo(x + w/2 + topW/2, topY);
        ctx.lineTo(x + w, baseY);
        ctx.lineTo(x, baseY);
        ctx.closePath();

        if (isEvil) {
          const grad = ctx.createLinearGradient(x, y, x + w, y + h);
          grad.addColorStop(0, '#1a0022');
          grad.addColorStop(0.5, '#3d0066');
          grad.addColorStop(1, '#0d0014');
          ctx.fillStyle = grad;
        } else {
          const grad = ctx.createLinearGradient(x, y, x + w, y + h);
          grad.addColorStop(0, '#ff9800');
          grad.addColorStop(0.6, '#ff6d00');
          grad.addColorStop(1, '#e65100');
          ctx.fillStyle = grad;
        }
        ctx.fill();

        // 反射テープ（先端）
        ctx.fillStyle = isEvil ? '#cc00ff' : '#fff';
        ctx.beginPath();
        ctx.moveTo(x + w/2 - topW/2 - 1, topY);
        ctx.lineTo(x + w/2 + topW/2 + 1, topY);
        ctx.lineTo(x + w/2 + topW/2 + 3, topY + h*0.18);
        ctx.lineTo(x + w/2 - topW/2 - 3, topY + h*0.18);
        ctx.closePath();
        ctx.fill();

        // ベース
        ctx.fillStyle = isEvil ? '#110018' : '#bf360c';
        ctx.fillRect(x - 3, baseY - 4, w + 6, 7);

        // 邪龍の目
        if (isEvil) {
          ctx.shadowBlur = 0;
          ctx.fillStyle = '#ff0044';
          ctx.beginPath();
          ctx.arc(x + w*0.35, y + h*0.45, 3.5, 0, Math.PI*2);
          ctx.arc(x + w*0.65, y + h*0.45, 3.5, 0, Math.PI*2);
          ctx.fill();
          // 目の光
          ctx.fillStyle = '#ff6688';
          ctx.beginPath();
          ctx.arc(x + w*0.35, y + h*0.44, 1.5, 0, Math.PI*2);
          ctx.arc(x + w*0.65, y + h*0.44, 1.5, 0, Math.PI*2);
          ctx.fill();
        }

        ctx.restore();
      }

      function drawPlayer(px, py, legOpen, jumpOff, isStraddling) {
        const scale = 1;
        const cx = px + player.width / 2;
        const headR = 14;
        const bodyH = 28;
        const legLen = 32 + legOpen * 6;
        const legSpread = 10 + legOpen * 22;

        ctx.save();
        ctx.translate(0, -jumpOff);

        // 影
        ctx.fillStyle = 'rgba(0,0,0,0.18)';
        ctx.beginPath();
        ctx.ellipse(cx, groundY + 4, 22 + legOpen*8, 6, 0, 0, Math.PI*2);
        ctx.fill();

        // 脚（開脚）
        ctx.strokeStyle = '#3e2723';
        ctx.lineWidth = 7;
        ctx.lineCap = 'round';

        // 左脚（いつも描画）
        ctx.beginPath();
        ctx.moveTo(cx - 4, py + 38);
        ctx.lineTo(cx - legSpread, py + 38 + legLen);
        ctx.stroke();

        // 右脚（またぎ中は半透明にして「またいでる感」を出す）
        ctx.save();
        if (isStraddling) {
          ctx.globalAlpha = 0.18; // かなり薄くする
        }
        ctx.beginPath();
        ctx.moveTo(cx + 4, py + 38);
        ctx.lineTo(cx + legSpread, py + 38 + legLen);
        ctx.stroke();

        // 右靴も同様に薄く
        ctx.fillStyle = '#212121';
        ctx.beginPath();
        ctx.ellipse(cx + legSpread, py + 38 + legLen + 2, 9, 4.5, 0, 0, Math.PI*2);
        ctx.fill();
        ctx.restore();

        // 左靴（普通に描画）
        ctx.fillStyle = '#212121';
        ctx.beginPath();
        ctx.ellipse(cx - legSpread, py + 38 + legLen + 2, 9, 4.5, 0, 0, Math.PI*2);
        ctx.fill();

        // 胴体
        ctx.fillStyle = '#1565c0';
        ctx.beginPath();
        ctx.roundRect(cx - 13, py + 18, 26, bodyH, 6);
        ctx.fill();

        // 腕
        ctx.strokeStyle = '#ffcc80';
        ctx.lineWidth = 5;
        const armSwing = Math.sin(player.animPhase) * 8;
        ctx.beginPath();
        ctx.moveTo(cx - 12, py + 26);
        ctx.lineTo(cx - 22, py + 38 + armSwing);
        ctx.moveTo(cx + 12, py + 26);
        ctx.lineTo(cx + 22, py + 38 - armSwing);
        ctx.stroke();

        // 頭
        ctx.fillStyle = '#ffcc80';
        ctx.beginPath();
        ctx.arc(cx, py + 12, headR, 0, Math.PI*2);
        ctx.fill();

        // 髪
        ctx.fillStyle = '#3e2723';
        ctx.beginPath();
        ctx.arc(cx, py + 6, headR - 1, Math.PI, 0);
        ctx.fill();

        // 目
        ctx.fillStyle = '#222';
        ctx.beginPath();
        ctx.arc(cx - 5, py + 11, 2.2, 0, Math.PI*2);
        ctx.arc(cx + 5, py + 11, 2.2, 0, Math.PI*2);
        ctx.fill();

        // 口（がんばり顔 or 余裕）
        ctx.strokeStyle = '#222';
        ctx.lineWidth = 1.8;
        ctx.beginPath();
        if (player.jumping) {
          ctx.arc(cx, py + 16, 4, 0.1, Math.PI - 0.1); // 笑顔
        } else {
          ctx.moveTo(cx - 4, py + 17);
          ctx.lineTo(cx + 4, py + 17);
        }
        ctx.stroke();

        ctx.restore();
      }

      function drawGround(offset) {
        const rect = canvas.getBoundingClientRect();
        // 草地
        ctx.fillStyle = '#7CB342';
        ctx.fillRect(0, groundY, rect.width, rect.height - groundY);

        // 道路っぽいライン
        ctx.fillStyle = '#558B2F';
        ctx.fillRect(0, groundY, rect.width, 6);

        // ストライプ
        ctx.fillStyle = 'rgba(255,255,255,0.35)';
        const stripeW = 40;
        const gap = 30;
        let sx = - (offset % (stripeW + gap));
        while (sx < rect.width) {
          ctx.fillRect(sx, groundY + 18, stripeW, 5);
          sx += stripeW + gap;
        }
      }

      function drawClouds(t) {
        const rect = canvas.getBoundingClientRect();
        ctx.fillStyle = 'rgba(255,255,255,0.7)';
        const clouds = [
          {x: (t * 0.3) % (rect.width + 120) - 60, y: 40, s: 1},
          {x: (t * 0.2 + 200) % (rect.width + 120) - 60, y: 80, s: 0.7},
          {x: (t * 0.25 + 400) % (rect.width + 120) - 60, y: 55, s: 0.9},
        ];
        clouds.forEach(c => {
          ctx.beginPath();
          ctx.arc(c.x, c.y, 18 * c.s, 0, Math.PI*2);
          ctx.arc(c.x + 22*c.s, c.y - 6, 14*c.s, 0, Math.PI*2);
          ctx.arc(c.x + 40*c.s, c.y, 16*c.s, 0, Math.PI*2);
          ctx.fill();
        });
      }

      // ========== メインループ ==========
      function update(dt) {
        if (state !== 'playing') return;

        frame++;
        const rect = canvas.getBoundingClientRect();

        // 速度上昇
        if (frame % 400 === 0 && speed < 9) {
          speed += 0.25;
          spawnInterval = Math.max(55, spawnInterval - 4);
        }

        // 地面スクロール
        groundOffset += speed;

        // キャラアニメ
        player.animPhase += 0.18;
        // 脚を徐々に開く
        if (player.legOpen < 1) player.legOpen = Math.min(1, player.legOpen + 0.04);

        // ジャンプ物理（少し長く・高くして避けやすく）
        if (player.jumping) {
          player.jumpTimer += dt;
          const t = player.jumpTimer;
          // 放物線（滞空時間を少し伸ばす）
          player.jumpOffset = Math.sin(t * 7.5) * 88;
          if (t > 0.48) {
            player.jumping = false;
            player.jumpOffset = 0;
          }
        }

        // またぎ判定リセット
        straddling = false;

        // オブジェクト更新
        for (let i = objects.length - 1; i >= 0; i--) {
          const o = objects[i];
          o.x -= speed;
          o.auraPhase += 0.15;

          // 通常ポッパーが股の下を通っているか判定（またぎ演出用）
          if (!o.isEvil) {
            const playerCenterX = player.x + player.width / 2;
            const coneCenterX = o.x + o.w / 2;
            const distX = Math.abs(playerCenterX - coneCenterX);
            // 股の真下付近に来たらまたぎ中とみなす
            if (distX < 28) {
              straddling = true;
            }
          }

          // 通過判定（通常ポッパー）
          if (!o.isEvil && !o.scored && o.x + o.w < player.x + 10) {
            o.scored = true;
            score++;
            countNum.textContent = score;
            playBeep(660 + (score % 5) * 40, 0.07, 'triangle', 0.07);
          }

          // 邪龍との当たり判定（ジャンプしていれば比較的避けやすいように）
          if (o.isEvil && !o.passed) {
            const playerCenterX = player.x + player.width / 2;
            const coneCenterX = o.x + o.w / 2;
            const distX = Math.abs(playerCenterX - coneCenterX);

            // プレイヤーの足元〜胴体の高さ
            const playerBottom = player.baseY - player.jumpOffset + player.height - 8;
            const coneTop = o.y + 8;

            // 横に重なっているか
            const overlappingX = distX < (player.width * 0.45 + o.w * 0.4);

            if (overlappingX) {
              // 十分高くジャンプしていればクリア
              if (player.jumpOffset > 28) {
                o.passed = true;
                score += 3; // ボーナス
                countNum.textContent = score;
                playBeep(990, 0.1, 'sine', 0.1);
                playBeep(1320, 0.12, 'sine', 0.08);
                // 成功フィードバック
                countDisplay.textContent = '避けた！';
                countDisplay.classList.add('show');
                setTimeout(() => countDisplay.classList.remove('show'), 400);
              } else if (playerBottom > coneTop + 12) {
                // ジャンプ不足で当たった
                gameOver();
                return;
              }
            }
          }

          // 画面外削除
          if (o.x + o.w < -30) {
            objects.splice(i, 1);
          }
        }

        // スポーン
        nextSpawn--;
        if (nextSpawn <= 0 && !evilIncoming) {
          // 邪龍出現確率（スコアに応じて上がる）。早めに出して練習しやすく
          const evilChance = Math.min(0.32, 0.12 + score * 0.01);
          if (Math.random() < evilChance && score >= 1) {
            // 邪龍シーケンス開始
            evilIncoming = true;
            beatPhase = 1;
            beatTimer = 0;
            voicePlayed = [false, false, false];
            currentEvil = null;
            bokiBubble.classList.add('show');
            playBeep(200, 0.15, 'sawtooth', 0.1);

            // パチンコ風カットイン
            cutinEl.classList.remove('show');
            // 再トリガーのために強制リフロー
            void cutinEl.offsetWidth;
            cutinEl.classList.add('show');
            // カットイン用の低音
            playBeep(90, 0.25, 'sawtooth', 0.14);
            setTimeout(() => playBeep(140, 0.15, 'square', 0.1), 80);

            // 少し遅れて邪龍を生成（画面外から）
            setTimeout(() => {
              if (state === 'playing') {
                spawnObject(true);
                currentEvil = objects[objects.length - 1];
              }
            }, 280);
          } else {
            spawnObject(false);
          }
          nextSpawn = spawnInterval + Math.random() * 25;
        }

        // リズム処理
        if (evilIncoming) {
          beatTimer += dt * 1000;

          if (beatPhase === 1) {
            // ボキィ表示中 → 少し待ってカウント開始
            if (beatTimer > 450) {
              bokiBubble.classList.remove('show');
              beatPhase = 2;
              beatTimer = 0;
              lastBeatTime = performance.now();
              canJump = true;
              if (!guideShown) {
                tapGuide.classList.add('show');
                guideShown = true;
              }
            }
          } else if (beatPhase === 2) {
            // ワン・ツー・スリー
            const elapsed = beatTimer;
            const beat1 = beatMs * 0.2;
            const beat2 = beatMs * 1.2;
            const beat3 = beatMs * 2.2;
            // かなり広めのウィンドウ（スリーの前後）
            const windowStart = beatMs * 1.7;
            const windowEnd   = beatMs * 3.1;

            if (elapsed >= beat1 && !voicePlayed[0]) {
              voicePlayed[0] = true;
              speak('ワン', 1.3);
              countDisplay.textContent = 'ワン';
              countDisplay.classList.add('show');
              setTimeout(() => countDisplay.classList.remove('show'), 300);
            }
            if (elapsed >= beat2 && !voicePlayed[1]) {
              voicePlayed[1] = true;
              speak('ツー', 1.3);
              countDisplay.textContent = 'ツー';
              countDisplay.classList.add('show');
              setTimeout(() => countDisplay.classList.remove('show'), 300);
            }
            if (elapsed >= beat3 && !voicePlayed[2]) {
              voicePlayed[2] = true;
              speak('スリー', 1.25);
              countDisplay.textContent = 'スリー！';
              countDisplay.classList.add('show');
              setTimeout(() => countDisplay.classList.remove('show'), 450);
            }

            // ジャンプウィンドウ（広め）
            if (elapsed >= windowStart && elapsed <= windowEnd) {
              jumpWindow = true;
            } else if (elapsed > windowEnd) {
              jumpWindow = false;
              // ウィンドウ過ぎたらシーケンス終了
              if (elapsed > beatMs * 3.6) {
                evilIncoming = false;
                beatPhase = 0;
                canJump = false;
                tapGuide.classList.remove('show');
              }
            }
          }
        }
      }

      function draw() {
        const rect = canvas.getBoundingClientRect();
        // 空
        ctx.clearRect(0, 0, rect.width, rect.height);

        // 雲
        drawClouds(frame * 0.8);

        // 地面
        drawGround(groundOffset);

        // オブジェクト
        objects.forEach(o => {
          drawCone(o.x, o.y, o.w, o.h, o.isEvil, o.auraPhase);
        });

        // プレイヤー
        if (state !== 'home') {
          drawPlayer(player.x, player.baseY, player.legOpen, player.jumpOffset, straddling);
        }
      }

      function loop(now) {
        const dt = Math.min((now - lastTime) / 1000, 0.05);
        lastTime = now;
        update(dt);
        draw();
        requestAnimationFrame(loop);
      }

      // 起動
      lastTime = performance.now();
      requestAnimationFrame(loop);

      // 初期リサイズ（フォント読み込み後など）
      setTimeout(resize, 100);
      setTimeout(resize, 400);
    })();
  </script>
</body>
</html>
