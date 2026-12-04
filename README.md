<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>OTHELLO / REVERSI VS CPU</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & Noto Sans JP -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@500;600;700;800;900&family=Noto+Sans+JP:wght@500;700;900&display=swap" rel="stylesheet">
  <style>
    :root {
      --wood-dark: #2c1810;
      --wood-mid: #4a2c18;
      --wood-light: #6b4226;
      --felt-dark: #0f3d26;
      --felt-mid: #165b38;
      --felt-light: #1e7348;
    }

    body {
      font-family: 'Noto Sans JP', 'Inter', sans-serif;
      background: radial-gradient(circle at 50% 20%, #163326 0%, #0b1b14 60%, #060f0b 100%);
      color: #f8fafc;
      min-height: 100vh;
      touch-action: manipulation;
      -webkit-tap-highlight-color: transparent;
    }

    .font-display {
      font-family: 'Inter', 'Noto Sans JP', sans-serif;
    }

    /* ダークウッド外枠フレーム */
    .wood-frame {
      background: linear-gradient(145deg, #56341d 0%, #3a2010 50%, #261308 100%);
      box-shadow:
        0 22px 50px rgba(0, 0, 0, 0.75),
        inset 0 2px 3px rgba(255, 255, 255, 0.2),
        inset 0 -3px 6px rgba(0, 0, 0, 0.65);
    }

    /* グリーンフェルト盤面 */
    .felt-board {
      background: radial-gradient(circle at center, var(--felt-light) 0%, var(--felt-mid) 65%, var(--felt-dark) 100%);
      box-shadow: inset 0 0 24px rgba(0, 0, 0, 0.65);
    }

    /* 盤面セル（8x8） */
    .board-cell {
      position: relative;
      border: 1px solid rgba(5, 25, 14, 0.68);
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: background-color 0.15s ease;
    }

    .board-cell.valid-hover:hover {
      background-color: rgba(255, 255, 255, 0.12);
    }

    /* 盤面の4つの星（黒点） */
    .star-point::after {
      content: '';
      position: absolute;
      width: 7px;
      height: 7px;
      border-radius: 9999px;
      background-color: rgba(4, 20, 11, 0.85);
      box-shadow: 0 1px 1px rgba(255, 255, 255, 0.15);
      pointer-events: none;
      z-index: 1;
    }

    /* オセロ石（3D立体表現＆フリップアニメーション） */
    .disc-wrapper {
      width: 82%;
      height: 82%;
      perspective: 600px;
      position: relative;
      z-index: 2;
      pointer-events: none;
    }

    .disc {
      width: 100%;
      height: 100%;
      border-radius: 9999px;
      position: relative;
      transform-style: preserve-3d;
      transition: transform 0.38s cubic-bezier(0.34, 1.4, 0.64, 1), box-shadow 0.25s ease;
    }

    /* 黒石（surface: 黒、厚み表現付き） */
    .disc-black {
      background: radial-gradient(circle at 32% 28%, #4b5563 0%, #1f2937 32%, #090d16 80%, #030712 100%);
      box-shadow:
        0 4px 7px rgba(0, 0, 0, 0.65),
        0 1px 2px rgba(0, 0, 0, 0.9),
        inset 0 2px 3px rgba(255, 255, 255, 0.28),
        inset 0 -3px 4px rgba(0, 0, 0, 0.8);
      border: 1px solid #020617;
    }

    /* 白石（surface: 白、艶やかなパールグラデーション） */
    .disc-white {
      background: radial-gradient(circle at 32% 28%, #ffffff 0%, #f8fafc 45%, #cbd5e1 85%, #94a3b8 100%);
      box-shadow:
        0 4px 7px rgba(0, 0, 0, 0.55),
        0 1px 2px rgba(0, 0, 0, 0.7),
        inset 0 2px 4px rgba(255, 255, 255, 0.95),
        inset 0 -3px 5px rgba(71, 85, 105, 0.5);
      border: 1px solid #94a3b8;
    }

    /* 新規配置時のドロップアニメーション */
    @keyframes discPlace {
      0% {
        transform: scale(1.32) translateY(-6px);
        opacity: 0.7;
      }
      70% {
        transform: scale(0.95) translateY(0);
        opacity: 1;
      }
      100% {
        transform: scale(1) translateY(0);
        opacity: 1;
      }
    }

    .anim-place {
      animation: discPlace 0.24s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    /* 裏返り時の3Dフリップアニメーション */
    @keyframes discFlip {
      0% {
        transform: rotateY(0deg) scale(1);
      }
      45% {
        transform: rotateY(90deg) scale(1.14);
      }
      55% {
        transform: rotateY(90deg) scale(1.14);
      }
      100% {
        transform: rotateY(180deg) scale(1);
      }
    }

    .anim-flip {
      animation: discFlip 0.42s cubic-bezier(0.4, 0.0, 0.2, 1) forwards;
    }

    /* 合法手ガイドドット */
    .legal-dot {
      width: 28%;
      height: 28%;
      border-radius: 9999px;
      pointer-events: none;
      z-index: 2;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }
    .board-cell:hover .legal-dot {
      transform: scale(1.28);
    }
    .legal-dot-black {
      background-color: rgba(15, 23, 42, 0.42);
      box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.18);
    }
    .legal-dot-white {
      background-color: rgba(255, 255, 255, 0.52);
      box-shadow: 0 0 6px rgba(255, 255, 255, 0.35);
    }

    /* 直前に置かれた石のアクセントマーカー */
    .last-move-dot {
      position: absolute;
      width: 22%;
      height: 22%;
      border-radius: 9999px;
      background-color: #f59e0b;
      box-shadow: 0 0 8px rgba(245, 158, 11, 0.95), 0 0 0 2px rgba(255, 255, 255, 0.7);
      z-index: 5;
      pointer-events: none;
    }

    /* アクティブ手番パネルの光彩 */
    .active-turn-ring {
      box-shadow: 0 0 0 2px #34d399, 0 8px 20px rgba(16, 185, 129, 0.22);
    }
  </style>
</head>
<body class="flex flex-col justify-between selection:bg-emerald-500 selection:text-white">

  <!-- メインコンテナ -->
  <main class="w-full max-w-2xl mx-auto px-3 sm:px-5 py-4 sm:py-7 flex-grow flex flex-col items-center">

    <!-- ヘッダー -->
    <header class="w-full flex items-center justify-between gap-2 mb-4 sm:mb-5">
      <div>
        <div class="inline-flex items-center gap-1.5 px-2.5 py-0.5 rounded-full bg-emerald-950/90 border border-emerald-500/30 text-[10px] sm:text-xs font-display font-bold tracking-widest text-emerald-300 uppercase mb-1">
          <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
          Classic Board Strategy
        </div>
        <h1 class="font-display text-xl sm:text-3xl font-black tracking-tight text-white leading-none">
          OTHELLO <span class="text-emerald-400 font-light">/</span> REVERSI
          <span class="ml-1.5 text-xs sm:text-sm font-extrabold px-2 py-0.5 rounded-md bg-amber-500/20 border border-amber-400/40 text-amber-300 align-middle">
            VS CPU
          </span>
        </h1>
      </div>

      <!-- サウンド & ガイド表示トグルボタン -->
      <div class="flex items-center gap-2">
        <!-- ガイド表示ON/OFF -->
        <button
          id="guideToggleBtn"
          type="button"
          onclick="toggleGuide()"
          title="置けるマスのガイド表示切り替え"
          class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-emerald-950/80 hover:bg-emerald-900/90 border border-emerald-500/30 text-xs font-bold text-emerald-200 transition-all cursor-pointer"
        >
          <span id="guideIndicator" class="w-2 h-2 rounded-full bg-emerald-400"></span>
          <span>ガイド<span id="guideStateText" class="ml-0.5 text-white">ON</span></span>
        </button>

        <!-- 効果音ON/OFF -->
        <button
          id="soundToggleBtn"
          type="button"
          onclick="toggleSound()"
          title="効果音ミュート切り替え"
          aria-label="効果音切り替え"
          class="p-2.5 rounded-xl bg-emerald-950/80 hover:bg-emerald-900/90 border border-emerald-500/30 text-emerald-200 hover:text-white transition-all cursor-pointer"
        >
          <!-- 音ありアイコン -->
          <svg id="soundOnIcon" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zM15.54 8.46a5 5 0 010 7.07M19.07 4.93a10 10 0 010 14.14"></path>
          </svg>
          <!-- ミュートアイコン -->
          <svg id="soundOffIcon" class="w-5 h-5 hidden text-slate-400" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M11 5L6 9H2v6h4l5 4V5zM23 9l-6 6M17 9l6 6"></path>
          </svg>
        </button>
      </div>
    </header>

    <!-- 対局設定バー（手番選択 & CPU難易度） -->
    <section class="w-full bg-[#0d241a]/90 backdrop-blur-xs border border-emerald-500/25 rounded-2xl p-3 sm:p-3.5 mb-4 shadow-lg">
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <!-- 先攻（黒）・後攻（白）選択 -->
        <div class="flex flex-col gap-1">
          <span class="text-[11px] font-bold text-emerald-300/80 px-1">あなたの石（先攻 / 後攻）</span>
          <div class="grid grid-cols-2 gap-1.5 bg-black/40 p-1 rounded-xl border border-white/10">
            <button
              id="sideBlackBtn"
              type="button"
              onclick="selectPlayerSide(1)"
              class="py-1.5 px-2.5 rounded-lg text-xs font-bold flex items-center justify-center gap-1.5 transition-all cursor-pointer bg-emerald-600 text-white shadow-sm"
            >
              <span class="w-3.5 h-3.5 rounded-full bg-slate-900 border border-slate-500 inline-block"></span>
              <span>黒（先攻）</span>
            </button>
            <button
              id="sideWhiteBtn"
              type="button"
              onclick="selectPlayerSide(2)"
              class="py-1.5 px-2.5 rounded-lg text-xs font-bold flex items-center justify-center gap-1.5 transition-all cursor-pointer text-slate-300 hover:text-white"
            >
              <span class="w-3.5 h-3.5 rounded-full bg-white border border-slate-300 inline-block"></span>
              <span>白（後攻）</span>
            </button>
          </div>
        </div>

        <!-- CPU難易度 3段階切り替え -->
        <div class="flex flex-col gap-1">
          <span class="text-[11px] font-bold text-emerald-300/80 px-1">CPUの強さ</span>
          <div class="grid grid-cols-3 gap-1 bg-black/40 p-1 rounded-xl border border-white/10">
            <button
              id="diffEasyBtn"
              type="button"
              onclick="selectDifficulty('easy')"
              class="py-1.5 px-2 rounded-lg text-xs font-bold transition-all cursor-pointer text-slate-300 hover:text-white"
            >
              初級
            </button>
            <button
              id="diffMediumBtn"
              type="button"
              onclick="selectDifficulty('medium')"
              class="py-1.5 px-2 rounded-lg text-xs font-bold transition-all cursor-pointer bg-emerald-600 text-white shadow-sm"
            >
              中級
            </button>
            <button
              id="diffHardBtn"
              type="button"
              onclick="selectDifficulty('hard')"
              class="py-1.5 px-2 rounded-lg text-xs font-bold transition-all cursor-pointer text-slate-300 hover:text-white"
            >
              上級
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- スコア＆手番ステータス表示 -->
    <section class="w-full grid grid-cols-3 gap-2 sm:gap-3 mb-4 items-center">
      <!-- 黒石スコアカード -->
      <div
        id="blackScoreCard"
        class="bg-[#0d241a]/95 border border-white/15 rounded-2xl p-2.5 sm:p-3.5 flex items-center justify-between transition-all duration-200 active-turn-ring"
      >
        <div class="flex items-center gap-2 sm:gap-2.5 min-w-0">
          <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full disc-black shrink-0"></span>
          <div class="min-w-0">
            <div id="blackRoleLabel" class="text-[10px] sm:text-xs font-bold text-emerald-300 truncate">あなた</div>
            <div class="text-xs font-extrabold text-slate-200">黒 (BLACK)</div>
          </div>
        </div>
        <span id="blackCount" class="font-display text-2xl sm:text-3xl font-black text-white pl-1">2</span>
      </div>

      <!-- 中央：現在の手番ステータス -->
      <div class="bg-black/45 border border-emerald-500/25 rounded-2xl py-2.5 px-2 text-center flex flex-col items-center justify-center min-h-[64px]">
        <span id="turnBadge" class="text-xs sm:text-sm font-black text-emerald-300 leading-tight">
          あなたの番
        </span>
        <span id="subStatusText" class="text-[10px] sm:text-[11px] font-medium text-slate-400 mt-1">
          置けるマス: 4箇所
        </span>
      </div>

      <!-- 白石スコアカード -->
      <div
        id="whiteScoreCard"
        class="bg-[#0d241a]/95 border border-white/15 rounded-2xl p-2.5 sm:p-3.5 flex items-center justify-between transition-all duration-200"
      >
        <div class="flex items-center gap-2 sm:gap-2.5 min-w-0">
          <span class="w-6 h-6 sm:w-7 sm:h-7 rounded-full disc-white shrink-0"></span>
          <div class="min-w-0">
            <div id="whiteRoleLabel" class="text-[10px] sm:text-xs font-bold text-amber-300 truncate">CPU (中級)</div>
            <div class="text-xs font-extrabold text-slate-200">白 (WHITE)</div>
          </div>
        </div>
        <span id="whiteCount" class="font-display text-2xl sm:text-3xl font-black text-white pl-1">2</span>
      </div>
    </section>

    <!-- 8×8 オセロ盤面（ダークウッド枠＋グリーンフェルト） -->
    <section class="w-full max-w-[480px] aspect-square wood-frame p-2.5 sm:p-4 rounded-2xl sm:rounded-3xl mb-4 sm:mb-5 select-none">
      <!-- 座標ラベル付きの盤面コンテナ -->
      <div class="w-full h-full flex flex-col">
        <!-- 上部列ラベル A〜H -->
        <div class="grid grid-cols-8 pl-4 sm:pl-5 pb-1 text-center font-display text-[10px] sm:text-xs font-bold text-amber-200/75">
          <span>A</span><span>B</span><span>C</span><span>D</span><span>E</span><span>F</span><span>G</span><span>H</span>
        </div>

        <div class="flex-1 flex min-h-0">
          <!-- 左側行ラベル 1〜8 -->
          <div class="grid grid-rows-8 pr-1 sm:pr-1.5 items-center text-center font-display text-[10px] sm:text-xs font-bold text-amber-200/75 w-4 sm:w-5">
            <span>1</span><span>2</span><span>3</span><span>4</span><span>5</span><span>6</span><span>7</span><span>8</span>
          </div>

          <!-- 8x8 フェルトグリッド本体 -->
          <div
            id="othelloBoard"
            class="flex-1 grid grid-cols-8 grid-rows-8 felt-board rounded-lg overflow-hidden border-2 border-[#061d11]"
            role="grid"
            aria-label="オセロ盤面"
          >
            <!-- JavaScriptで64マスを生成 -->
          </div>
        </div>
      </div>
    </section>

    <!-- 下部操作ボタン群（「待った」＆「リセット」） -->
    <section class="w-full max-w-[480px] grid grid-cols-2 gap-3">
      <button
        id="undoBtn"
        type="button"
        disabled
        onclick="undoMove()"
        class="py-3.5 px-4 rounded-2xl bg-slate-800/90 hover:bg-slate-700 text-white font-bold text-xs sm:text-sm border border-white/15 shadow-md active:scale-[0.98] transition-all disabled:opacity-40 disabled:pointer-events-none flex items-center justify-center gap-2 cursor-pointer"
      >
        <svg class="w-4 h-4 text-amber-400" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 10h10a8 8 0 018 8v2M3 10l6 6m-6-6l6-6"></path>
        </svg>
        <span>待った（1手戻す）</span>
      </button>

      <button
        id="resetBtn"
        type="button"
        onclick="resetGame()"
        class="py-3.5 px-4 rounded-2xl bg-emerald-700 hover:bg-emerald-600 text-white font-bold text-xs sm:text-sm border border-emerald-400/30 shadow-md active:scale-[0.98] transition-all flex items-center justify-center gap-2 cursor-pointer"
      >
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15"></path>
        </svg>
        <span>リセット（新規対局）</span>
      </button>
    </section>

  </main>

  <!-- パス通知トースト（画面中央上部に一時表示） -->
  <div
    id="passToast"
    class="fixed top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 z-40 pointer-events-none opacity-0 scale-90 transition-all duration-200 bg-slate-950/95 border-2 border-amber-400 text-white px-7 py-4 rounded-2xl shadow-2xl text-center"
  >
    <div class="text-xs font-display font-extrabold tracking-widest text-amber-400 uppercase mb-0.5">NO LEGAL MOVES</div>
    <div id="passToastText" class="text-lg sm:text-xl font-black">置ける場所がないためパスします</div>
  </div>

  <!-- 終局リザルトモーダル -->
  <div
    id="resultModal"
    class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-black/75 backdrop-blur-xs"
  >
    <div class="w-full max-w-md bg-gradient-to-b from-[#133224] to-[#0a1b13] border-2 border-emerald-400/50 rounded-3xl p-6 sm:p-8 text-center shadow-2xl transform transition-all">
      <div id="resultSubtitle" class="inline-block px-3.5 py-1 rounded-full bg-emerald-500/20 border border-emerald-400/40 text-xs font-display font-bold tracking-widest text-emerald-300 uppercase mb-2">
        GAME SET
      </div>

      <h2 id="resultTitle" class="text-3xl sm:text-4xl font-black tracking-tight text-white mb-2">
        あなたの勝ち！
      </h2>

      <p id="resultDiffBadge" class="text-xs sm:text-sm font-bold text-amber-300 mb-6">
        対戦相手：CPU（中級） / あなた：黒（先攻）
      </p>

      <!-- 最終スコア表示ボックス -->
      <div class="grid grid-cols-2 gap-3 bg-black/45 border border-white/10 rounded-2xl p-4 mb-6">
        <div class="flex flex-col items-center justify-center border-r border-white/10 pr-2">
          <div class="flex items-center gap-2 mb-1">
            <span class="w-5 h-5 rounded-full disc-black"></span>
            <span class="text-xs font-bold text-slate-300">黒 (BLACK)</span>
          </div>
          <span id="finalBlackScore" class="font-display text-4xl font-black text-white">34</span>
          <span id="finalBlackOwner" class="text-[11px] font-bold text-emerald-400 mt-0.5">あなた</span>
        </div>

        <div class="flex flex-col items-center justify-center pl-2">
          <div class="flex items-center gap-2 mb-1">
            <span class="w-5 h-5 rounded-full disc-white"></span>
            <span class="text-xs font-bold text-slate-300">白 (WHITE)</span>
          </div>
          <span id="finalWhiteScore" class="font-display text-4xl font-black text-white">30</span>
          <span id="finalWhiteOwner" class="text-[11px] font-bold text-amber-400 mt-0.5">CPU</span>
        </div>
      </div>

      <!-- アクションボタン（もう一度遊ぶ & Xでシェア） -->
      <div class="flex flex-col sm:flex-row gap-3">
        <button
          type="button"
          onclick="closeModalAndReset()"
          class="flex-1 py-3.5 px-5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-black text-sm shadow-lg shadow-emerald-500/25 active:scale-[0.98] transition-all cursor-pointer"
        >
          もう一度遊ぶ
        </button>

        <a
          id="shareResultBtn"
          href="#"
          target="_blank"
          rel="noopener noreferrer"
          class="flex-1 py-3.5 px-5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white border border-white/20 font-bold text-sm shadow-lg active:scale-[0.98] transition-all inline-flex items-center justify-center gap-2"
        >
          <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24" aria-hidden="true">
            <path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"></path>
          </svg>
          <span>結果をXでシェア</span>
        </a>
      </div>
    </div>
  </div>

  <!-- フッター -->
  <footer class="w-full py-3 px-4 text-center text-[11px] text-emerald-200/45">
    OTHELLO / REVERSI VS CPU — Single-File Web App
  </footer>

  <script>
    // =========================================================================
    // 定数・盤面定義
    // =========================================================================
    const EMPTY = 0;
    const BLACK = 1;
    const WHITE = 2;

    // 8方向ベクトル（上, 右上, 右, 右下, 下, 左下, 左, 左上）
    const DIRECTIONS = [
      [-1, 0], [-1, 1], [0, 1], [1, 1],
      [1, 0],  [1, -1], [0, -1], [-1, -1]
    ];

    // 盤面の位置評価ウェイトテーブル（8x8）
    // 角（120）を最重視し、角の隣（X打ち:-40, C打ち:-20）にペナルティを与える
    const POSITION_WEIGHTS = [
      [ 120, -20,  20,   5,   5,  20, -20, 120],
      [ -20, -40,  -5,  -5,  -5,  -5, -40, -20],
      [  20,  -5,  15,   3,   3,  15,  -5,  20],
      [   5,  -5,   3,   3,   3,   3,  -5,   5],
      [   5,  -5,   3,   3,   3,   3,  -5,   5],
      [  20,  -5,  15,   3,   3,  15,  -5,  20],
      [ -20, -40,  -5,  -5,  -5,  -5, -40, -20],
      [ 120, -20,  20,   5,   5,  20, -20, 120]
    ];

    // 難易度ラベルマップ
    const DIFFICULTY_LABELS = {
      easy: '初級',
      medium: '中級',
      hard: '上級'
    };

    // =========================================================================
    // ゲーム状態変数
    // =========================================================================
    let board = [];                // 8x8 の盤面配列
    let currentTurn = BLACK;       // 現在の手番（BLACK または WHITE）
    let playerColor = BLACK;       // プレイヤーの色（BLACK:先攻 / WHITE:後攻）
    let cpuColor = WHITE;          // CPUの色
    let difficulty = 'medium';     // 'easy' | 'medium' | 'hard'
    let showGuides = true;         // 合法手ガイドドットの表示有無
    let soundEnabled = true;       // Web Audio API 効果音の有効有無
    let isGameOver = false;        // 終局フラグ
    let isCpuThinking = false;     // CPU思考中ロックフラグ
    let lastMove = null;           // 直前の着手座標 { r, c }
    let moveHistory = [];          // 「待った」用の盤面スナップショット履歴
    let cpuTimer = null;           // CPU思考遅延用タイマーID
    let passTimer = null;          // パス進行用タイマーID

    // =========================================================================
    // Web Audio API サウンドエンジン（外部ファイル不要）
    // =========================================================================
    let audioCtx = null;

    function ensureAudioContext() {
      if (!audioCtx) {
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        if (AudioContextClass) {
          audioCtx = new AudioContextClass();
        }
      }
      if (audioCtx && audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
    }

    /**
     * 石を盤面にパチッと置く効果音を合成再生する
     */
    function playPlaceSound() {
      if (!soundEnabled) return;
      try {
        ensureAudioContext();
        if (!audioCtx) return;

        const now = audioCtx.currentTime;

        // 木盤に石が当たる低い打撃音
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = 'triangle';
        osc.frequency.setValueAtTime(220, now);
        osc.frequency.exponentialRampToValueAtTime(68, now + 0.085);

        gain.gain.setValueAtTime(0.32, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + 0.09);

        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start(now);
        osc.stop(now + 0.095);

        // プラスチック石の硬質なクリック成分
        const clickOsc = audioCtx.createOscillator();
        const clickGain = audioCtx.createGain();
        clickOsc.type = 'sine';
        clickOsc.frequency.setValueAtTime(1150, now);
        clickOsc.frequency.exponentialRampToValueAtTime(320, now + 0.03);

        clickGain.gain.setValueAtTime(0.16, now);
        clickGain.gain.exponentialRampToValueAtTime(0.001, now + 0.035);

        clickOsc.connect(clickGain);
        clickGain.connect(audioCtx.destination);
        clickOsc.start(now);
        clickOsc.stop(now + 0.04);
      } catch (e) {
        // オーディオ再生ブロック時は無視
      }
    }

    /**
     * 石が裏返る軽やかな連続音を再生する
     * @param {number} count - 裏返った石の枚数
     */
    function playFlipSound(count) {
      if (!soundEnabled || count <= 0) return;
      try {
        ensureAudioContext();
        if (!audioCtx) return;

        const playCount = Math.min(count, 6);
        for (let i = 0; i < playCount; i++) {
          const startTime = audioCtx.currentTime + 0.06 + i * 0.045;
          const osc = audioCtx.createOscillator();
          const gain = audioCtx.createGain();

          osc.type = 'sine';
          const baseFreq = 520 + i * 55;
          osc.frequency.setValueAtTime(baseFreq, startTime);
          osc.frequency.exponentialRampToValueAtTime(baseFreq * 1.35, startTime + 0.055);

          gain.gain.setValueAtTime(0.11, startTime);
          gain.gain.exponentialRampToValueAtTime(0.001, startTime + 0.06);

          osc.connect(gain);
          gain.connect(audioCtx.destination);
          osc.start(startTime);
          osc.stop(startTime + 0.065);
        }
      } catch (e) {
        // オーディオ再生ブロック時は無視
      }
    }

    // =========================================================================
    // オセロ基本ルールロジック
    // =========================================================================

    /**
     * 初期盤面（8x8）を生成する
     */
    function createInitialBoard() {
      const b = Array.from({ length: 8 }, () => Array(8).fill(EMPTY));
      b[3][3] = WHITE;
      b[3][4] = BLACK;
      b[4][3] = BLACK;
      b[4][4] = WHITE;
      return b;
    }

    /**
     * 盤面をディープコピーする
     */
    function cloneBoard(b) {
      return b.map(row => [...row]);
    }

    /**
     * 指定座標 (r, c) に color の石を置いた場合に裏返る石の座標リストを返す
     */
    function getFlippableDiscs(b, r, c, color) {
      if (b[r][c] !== EMPTY) return [];

      const opponent = color === BLACK ? WHITE : BLACK;
      const flipped = [];

      for (const [dr, dc] of DIRECTIONS) {
        let nr = r + dr;
        let nc = c + dc;
        const line = [];

        while (nr >= 0 && nr < 8 && nc >= 0 && nc < 8 && b[nr][nc] === opponent) {
          line.push([nr, nc]);
          nr += dr;
          nc += dc;
        }

        if (line.length > 0 && nr >= 0 && nr < 8 && nc >= 0 && nc < 8 && b[nr][nc] === color) {
          flipped.push(...line);
        }
      }

      return flipped;
    }

    /**
     * 指定プレイヤー color の全合法手リスト [{ r, c, flipped }] を取得する
     */
    function getValidMoves(b, color) {
      const moves = [];
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          if (b[r][c] === EMPTY) {
            const flipped = getFlippableDiscs(b, r, c, color);
            if (flipped.length > 0) {
              moves.push({ r, c, flipped });
            }
          }
        }
      }
      return moves;
    }

    /**
     * 盤面上の黒石・白石・空きマスの数をカウントする
     */
    function countDiscs(b) {
      let black = 0;
      let white = 0;
      let empty = 0;
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          if (b[r][c] === BLACK) black++;
          else if (b[r][c] === WHITE) white++;
          else empty++;
        }
      }
      return { black, white, empty };
    }

    /**
     * 盤面 b に着手 (r, c) を適用した新しい盤面を返す（AI探索用）
     */
    function applyMoveToBoard(b, r, c, color, flipped) {
      const next = cloneBoard(b);
      next[r][c] = color;
      for (const [fr, fc] of flipped) {
        next[fr][fc] = color;
      }
      return next;
    }

    // =========================================================================
    // CPU AI アルゴリズム（初級 / 中級 / 上級）
    // =========================================================================

    /**
     * CPUの次の一手を決定する
     */
    function chooseCpuMove(b, color, level) {
      const moves = getValidMoves(b, color);
      if (moves.length === 0) return null;
      if (moves.length === 1) return moves[0];

      // 1. 初級：ランダム＋角が取れるなら優先するやさしいAI
      if (level === 'easy') {
        const cornerMoves = moves.filter(m =>
          (m.r === 0 || m.r === 7) && (m.c === 0 || m.c === 7)
        );
        if (cornerMoves.length > 0 && Math.random() < 0.75) {
          return cornerMoves[Math.floor(Math.random() * cornerMoves.length)];
        }
        return moves[Math.floor(Math.random() * moves.length)];
      }

      // 2. 中級：盤面の位置評価テーブル＋獲得石数を考慮する標準AI（1手読み）
      if (level === 'medium') {
        let bestScore = -Infinity;
        let candidates = [];

        for (const move of moves) {
          const nextB = applyMoveToBoard(b, move.r, move.c, color, move.flipped);
          // 位置評価スコア＋獲得枚数ボーナス＋わずかなランダム性
          const posScore = evaluatePositionOnly(nextB, color);
          const gainScore = move.flipped.length * 3;
          const jitter = (Math.random() - 0.5) * 8;
          const total = posScore + gainScore + jitter;

          if (total > bestScore) {
            bestScore = total;
            candidates = [move];
          } else if (Math.abs(total - bestScore) < 0.01) {
            candidates.push(move);
          }
        }
        return candidates[Math.floor(Math.random() * candidates.length)];
      }

      // 3. 上級：ミニマックス法＋αβ枝刈り＋確定石・開放度・終盤完全読みAI
      const { empty } = countDiscs(b);
      // 残り空きマスが10マス以下なら終盤モード（石差重視で深く読む）
      const isEndgame = empty <= 10;
      const searchDepth = isEndgame ? Math.min(empty, 8) : 5;

      let bestScore = -Infinity;
      let bestMove = moves[0];

      // 探索効率を上げるため、角や高評価マスを先に並べる（Move Ordering）
      const orderedMoves = [...moves].sort((a, d) =>
        POSITION_WEIGHTS[d.r][d.c] - POSITION_WEIGHTS[a.r][a.c]
      );

      let alpha = -Infinity;
      const beta = Infinity;

      for (const move of orderedMoves) {
        const nextB = applyMoveToBoard(b, move.r, move.c, color, move.flipped);
        const score = minimaxAlphaBeta(
          nextB,
          searchDepth - 1,
          alpha,
          beta,
          false,
          color,
          isEndgame
        );

        if (score > bestScore) {
          bestScore = score;
          bestMove = move;
        }
        alpha = Math.max(alpha, bestScore);
      }

      return bestMove;
    }

    /**
     * 位置重みテーブルの差分評価（中級用）
     */
    function evaluatePositionOnly(b, color) {
      const opponent = color === BLACK ? WHITE : BLACK;
      let score = 0;
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          if (b[r][c] === color) score += POSITION_WEIGHTS[r][c];
          else if (b[r][c] === opponent) score -= POSITION_WEIGHTS[r][c];
        }
      }
      return score;
    }

    /**
     * 上級AI用：ミニマックス法＋αβ枝刈り探索
     */
    function minimaxAlphaBeta(b, depth, alpha, beta, isMaximizing, aiColor, isEndgame) {
      const opponentColor = aiColor === BLACK ? WHITE : BLACK;
      const turnColor = isMaximizing ? aiColor : opponentColor;

      const moves = getValidMoves(b, turnColor);

      // 探索深さ到達時は静的評価関数を返す
      if (depth === 0) {
        return evaluateBoardAdvanced(b, aiColor, isEndgame);
      }

      // パスまたは終局判定
      if (moves.length === 0) {
        const oppMoves = getValidMoves(b, isMaximizing ? opponentColor : aiColor);
        if (oppMoves.length === 0) {
          // 両者置けない＝終局（石差を極めて大きく評価）
          const { black, white } = countDiscs(b);
          const aiDiscs = aiColor === BLACK ? black : white;
          const oppDiscs = aiColor === BLACK ? white : black;
          const diff = aiDiscs - oppDiscs;
          if (diff > 0) return 100000 + diff * 100;
          if (diff < 0) return -100000 + diff * 100;
          return 0;
        }
        // パスして相手の手番へ
        return minimaxAlphaBeta(b, depth - 1, alpha, beta, !isMaximizing, aiColor, isEndgame);
      }

      // Move Ordering（角優先）
      moves.sort((a, d) => POSITION_WEIGHTS[d.r][d.c] - POSITION_WEIGHTS[a.r][a.c]);

      if (isMaximizing) {
        let maxEval = -Infinity;
        for (const move of moves) {
          const nextB = applyMoveToBoard(b, move.r, move.c, turnColor, move.flipped);
          const ev = minimaxAlphaBeta(nextB, depth - 1, alpha, beta, false, aiColor, isEndgame);
          maxEval = Math.max(maxEval, ev);
          alpha = Math.max(alpha, ev);
          if (beta <= alpha) break; // βカット
        }
        return maxEval;
      } else {
        let minEval = Infinity;
        for (const move of moves) {
          const nextB = applyMoveToBoard(b, move.r, move.c, turnColor, move.flipped);
          const ev = minimaxAlphaBeta(nextB, depth - 1, alpha, beta, true, aiColor, isEndgame);
          minEval = Math.min(minEval, ev);
          beta = Math.min(beta, ev);
          if (beta <= alpha) break; // αカット
        }
        return minEval;
      }
    }

    /**
     * 上級AI用 高度盤面評価関数：
     * 1. 動的ウェイト（角を取った後の隣接マス評価補正）
     * 2. 確定石（角から辺に沿って連続する絶対裏返らない石）
     * 3. 開放度（合法手の数＝機動力）
     * 4. 終盤の石数差
     */
    function evaluateBoardAdvanced(b, aiColor, isEndgame) {
      const oppColor = aiColor === BLACK ? WHITE : BLACK;
      const { black, white } = countDiscs(b);
      const aiCount = aiColor === BLACK ? black : white;
      const oppCount = aiColor === BLACK ? white : black;

      // 終盤は最終石数差と確定石を最重視
      if (isEndgame) {
        const stableDiff = countStableEdgeDiscs(b, aiColor) - countStableEdgeDiscs(b, oppColor);
        return (aiCount - oppCount) * 25 + stableDiff * 40;
      }

      let posScore = 0;
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          if (b[r][c] === EMPTY) continue;
          let w = POSITION_WEIGHTS[r][c];

          // 角が既に確保されている場合、その角の隣接マス（X打ち・C打ち）のペナルティを解除
          if ((r <= 1 && c <= 1) && b[0][0] !== EMPTY) w = 15;
          else if ((r <= 1 && c >= 6) && b[0][7] !== EMPTY) w = 15;
          else if ((r >= 6 && c <= 1) && b[7][0] !== EMPTY) w = 15;
          else if ((r >= 6 && c >= 6) && b[7][7] !== EMPTY) w = 15;

          if (b[r][c] === aiColor) posScore += w;
          else posScore -= w;
        }
      }

      // 確定石スコア
      const stableScore = (countStableEdgeDiscs(b, aiColor) - countStableEdgeDiscs(b, oppColor)) * 35;

      // 開放度（着手可能数）スコア
      const aiMobility = getValidMoves(b, aiColor).length;
      const oppMobility = getValidMoves(b, oppColor).length;
      const mobilityScore = (aiMobility - oppMobility) * 12;

      return posScore + stableScore + mobilityScore;
    }

    /**
     * 4つの角から辺に沿って連続している確定石（裏返らない石）をカウントする
     */
    function countStableEdgeDiscs(b, color) {
      const counted = new Set();
      const corners = [
        { r: 0, c: 0, dr1: 0, dc1: 1, dr2: 1, dc2: 0 },
        { r: 0, c: 7, dr1: 0, dc1: -1, dr2: 1, dc2: 0 },
        { r: 7, c: 0, dr1: 0, dc1: 1, dr2: -1, dc2: 0 },
        { r: 7, c: 7, dr1: 0, dc1: -1, dr2: -1, dc2: 0 }
      ];

      for (const corner of corners) {
        if (b[corner.r][corner.c] !== color) continue;
        counted.add(`${corner.r},${corner.c}`);

        // 横方向の辺
        let r = corner.r + corner.dr1;
        let c = corner.c + corner.dc1;
        while (r >= 0 && r < 8 && c >= 0 && c < 8 && b[r][c] === color) {
          counted.add(`${r},${c}`);
          r += corner.dr1;
          c += corner.dc1;
        }

        // 縦方向の辺
        r = corner.r + corner.dr2;
        c = corner.c + corner.dc2;
        while (r >= 0 && r < 8 && c >= 0 && c < 8 && b[r][c] === color) {
          counted.add(`${r},${c}`);
          r += corner.dr2;
          c += corner.dc2;
        }
      }
      return counted.size;
    }

    // =========================================================================
    // ゲーム進行・UI制御
    // =========================================================================

    /**
     * 新規対局を開始・リセットする
     */
    function resetGame() {
      if (cpuTimer) clearTimeout(cpuTimer);
      if (passTimer) clearTimeout(passTimer);

      board = createInitialBoard();
      currentTurn = BLACK; // オセロのルール通り常に黒が先攻
      cpuColor = playerColor === BLACK ? WHITE : BLACK;
      isGameOver = false;
      isCpuThinking = false;
      lastMove = null;
      moveHistory = [];

      closeResultModal();
      updateSettingsUI();
      renderBoard(null, []);
      updateStatusUI();

      // プレイヤーが後攻（白）を選んでいる場合、先攻（黒）のCPUが初手を打つ
      if (currentTurn === cpuColor) {
        scheduleCpuTurn();
      }
    }

    /**
     * 盤面セルクリック時のハンドラ
     */
    function handleCellClick(r, c) {
      if (isGameOver || isCpuThinking || currentTurn !== playerColor) return;

      const flipped = getFlippableDiscs(board, r, c, playerColor);
      if (flipped.length === 0) return;

      // 「待った」用にプレイヤーが着手する直前の状態を保存
      moveHistory.push({
        board: cloneBoard(board),
        lastMove: lastMove ? { ...lastMove } : null
      });

      executeMove(r, c, playerColor, flipped);
    }

    /**
     * 着手を盤面に反映し、アニメーション再生・手番交代を行う
     */
    function executeMove(r, c, color, flipped) {
      board[r][c] = color;
      for (const [fr, fc] of flipped) {
        board[fr][fc] = color;
      }
      lastMove = { r, c };

      // 効果音再生
      playPlaceSound();
      playFlipSound(flipped.length);

      // 盤面再描画（新規配置マスと裏返りマスのアニメーション指定付き）
      renderBoard({ r, c }, flipped);
      updateUndoButton();

      // 次の手番へ移行
      advanceTurn();
    }

    /**
     * 次の手番判定（パス判定・終局判定を含む）
     */
    function advanceTurn() {
      const nextColor = currentTurn === BLACK ? WHITE : BLACK;
      const nextMoves = getValidMoves(board, nextColor);

      if (nextMoves.length > 0) {
        currentTurn = nextColor;
        renderBoard(null, []);
        updateStatusUI();

        if (currentTurn === cpuColor) {
          scheduleCpuTurn();
        }
        return;
      }

      // nextColor が置けない場合、元の手番プレイヤーが置けるか確認
      const currentMoves = getValidMoves(board, currentTurn);
      if (currentMoves.length === 0) {
        // 両者とも置ける場所がない → 終局
        finishGame();
        return;
      }

      // パス発生！通知トーストを表示して手番を継続
      const passedWho = nextColor === playerColor ? 'あなた' : 'CPU';
      const passedColorName = nextColor === BLACK ? '黒' : '白';
      showPassToast(`${passedWho}（${passedColorName}）は置ける場所がないためパスします`);

      isCpuThinking = true;
      updateStatusUI();

      passTimer = setTimeout(() => {
        isCpuThinking = false;
        renderBoard(null, []);
        updateStatusUI();

        if (currentTurn === cpuColor) {
          scheduleCpuTurn();
        }
      }, 1350);
    }

    /**
     * CPUの思考と着手をスケジュールする
     */
    function scheduleCpuTurn() {
      if (isGameOver) return;
      isCpuThinking = true;
      updateStatusUI();

      // 難易度に応じた自然な思考ディレイ（ms）
      const delay = difficulty === 'easy' ? 480 : difficulty === 'medium' ? 620 : 750;

      cpuTimer = setTimeout(() => {
        if (isGameOver) return;
        const move = chooseCpuMove(board, cpuColor, difficulty);
        isCpuThinking = false;

        if (move) {
          executeMove(move.r, move.c, cpuColor, move.flipped);
        } else {
          advanceTurn();
        }
      }, delay);
    }

    /**
     * 「待った（1手戻す）」処理：直前のプレイヤー着手前の盤面まで巻き戻す
     */
    function undoMove() {
      if (moveHistory.length === 0 || isCpuThinking) return;

      if (cpuTimer) clearTimeout(cpuTimer);
      if (passTimer) clearTimeout(passTimer);

      const snapshot = moveHistory.pop();
      board = snapshot.board;
      lastMove = snapshot.lastMove;
      currentTurn = playerColor;
      isGameOver = false;
      isCpuThinking = false;

      closeResultModal();
      renderBoard(null, []);
      updateStatusUI();
      updateUndoButton();
    }

    /**
     * 終局処理とリザルトモーダル表示
     */
    function finishGame() {
      isGameOver = true;
      isCpuThinking = false;
      renderBoard(null, []);
      updateStatusUI();

      const { black, white } = countDiscs(board);
      const playerScore = playerColor === BLACK ? black : white;
      const cpuScore = cpuColor === BLACK ? black : white;

      let resultHeading = '';
      let resultSub = 'GAME SET';
      let shareResultPhrase = '';

      if (playerScore > cpuScore) {
        resultHeading = 'あなたの勝ち！🎉';
        resultSub = 'VICTORY!';
        shareResultPhrase = '勝利しました！🎉';
      } else if (playerScore < cpuScore) {
        resultHeading = 'CPUの勝ち…';
        resultSub = 'DEFEAT';
        shareResultPhrase = '惜しくも敗北…！';
      } else {
        resultHeading = '引き分け！';
        resultSub = 'DRAW GAME';
        shareResultPhrase = '引き分けでした！🤝';
      }

      const diffName = DIFFICULTY_LABELS[difficulty];
      const sideName = playerColor === BLACK ? '黒（先攻）' : '白（後攻）';

      document.getElementById('resultSubtitle').textContent = resultSub;
      document.getElementById('resultTitle').textContent = resultHeading;
      document.getElementById('resultDiffBadge').textContent = `CPU難易度：${diffName} ／ あなた：${sideName}`;

      document.getElementById('finalBlackScore').textContent = black;
      document.getElementById('finalWhiteScore').textContent = white;
      document.getElementById('finalBlackOwner').textContent = playerColor === BLACK ? 'あなた' : `CPU (${diffName})`;
      document.getElementById('finalWhiteOwner').textContent = playerColor === WHITE ? 'あなた' : `CPU (${diffName})`;

      // X（旧Twitter）シェアリンク設定
      const tweetText =
        `【OTHELLO / REVERSI VS CPU】⚫⚪\n` +
        `CPU（${diffName}）との対局に${shareResultPhrase}\n` +
        `最終スコア：黒 ${black} - ${white} 白（あなた：${sideName}）\n` +
        `#オセロ #リバーシ\n`;
      const shareUrl = `https://twitter.com/intent/tweet?text=${encodeURIComponent(tweetText)}&url=${encodeURIComponent(window.location.href)}`;
      document.getElementById('shareResultBtn').href = shareUrl;

      const modal = document.getElementById('resultModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeResultModal() {
      const modal = document.getElementById('resultModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function closeModalAndReset() {
      closeResultModal();
      resetGame();
    }

    // =========================================================================
    // 盤面・UIレンダリング
    // =========================================================================

    /**
     * 8×8の盤面DOMを描画する
     * @param {{r:number, c:number}|null} placedCoord - 今置かれたばかりの石座標
     * @param {Array<[number, number]>} flippedCoords - 今裏返ったばかりの石座標リスト
     */
    function renderBoard(placedCoord, flippedCoords) {
      const boardEl = document.getElementById('othelloBoard');
      const flippedSet = new Set(flippedCoords.map(([r, c]) => `${r},${c}`));

      // プレイヤーの手番かつ思考中でなければ合法手リストを取得
      const validMoves = (!isGameOver && !isCpuThinking && currentTurn === playerColor)
        ? getValidMoves(board, playerColor)
        : [];
      const validMoveSet = new Set(validMoves.map(m => `${m.r},${m.c}`));

      // 盤面の4つの星座標
      const starCoords = new Set(['2,2', '2,6', '6,2', '6,6']);

      let html = '';
      for (let r = 0; r < 8; r++) {
        for (let c = 0; c < 8; c++) {
          const key = `${r},${c}`;
          const cellVal = board[r][c];
          const isValid = validMoveSet.has(key);
          const isStar = starCoords.has(key);
          const isLast = lastMove && lastMove.r === r && lastMove.c === c;
          const isPlaced = placedCoord && placedCoord.r === r && placedCoord.c === c;
          const isFlipped = flippedSet.has(key);

          const cellClasses = [
            'board-cell',
            isStar ? 'star-point' : '',
            isValid ? 'valid-hover' : ''
          ].filter(Boolean).join(' ');

          let innerHtml = '';

          if (cellVal !== EMPTY) {
            const discColorClass = cellVal === BLACK ? 'disc-black' : 'disc-white';
            const animClass = isPlaced ? 'anim-place' : isFlipped ? 'anim-flip' : '';
            const lastDotHtml = isLast ? '<span class="last-move-dot" title="直前の着手"></span>' : '';

            innerHtml = `
              <div class="disc-wrapper">
                <div class="disc ${discColorClass} ${animClass}"></div>
              </div>
              ${lastDotHtml}
            `;
          } else if (isValid && showGuides) {
            const dotColorClass = playerColor === BLACK ? 'legal-dot-black' : 'legal-dot-white';
            innerHtml = `<span class="legal-dot ${dotColorClass}"></span>`;
          }

          html += `
            <div
              class="${cellClasses}"
              onclick="handleCellClick(${r}, ${c})"
              role="gridcell"
              aria-label="${String.fromCharCode(65 + c)}${r + 1}"
            >
              ${innerHtml}
            </div>
          `;
        }
      }

      boardEl.innerHTML = html;
    }

    /**
     * スコア・手番インジケーター・合法手数を更新する
     */
    function updateStatusUI() {
      const { black, white } = countDiscs(board);
      document.getElementById('blackCount').textContent = black;
      document.getElementById('whiteCount').textContent = white;

      const diffName = DIFFICULTY_LABELS[difficulty];
      document.getElementById('blackRoleLabel').textContent =
        playerColor === BLACK ? 'あなた' : `CPU (${diffName})`;
      document.getElementById('whiteRoleLabel').textContent =
        playerColor === WHITE ? 'あなた' : `CPU (${diffName})`;

      const blackCard = document.getElementById('blackScoreCard');
      const whiteCard = document.getElementById('whiteScoreCard');
      const turnBadge = document.getElementById('turnBadge');
      const subStatus = document.getElementById('subStatusText');

      blackCard.classList.remove('active-turn-ring');
      whiteCard.classList.remove('active-turn-ring');

      if (isGameOver) {
        turnBadge.textContent = '対局終了';
        turnBadge.className = 'text-xs sm:text-sm font-black text-amber-300 leading-tight';
        subStatus.textContent = `最終差: ${Math.abs(black - white)}石`;
        return;
      }

      if (currentTurn === BLACK) blackCard.classList.add('active-turn-ring');
      else whiteCard.classList.add('active-turn-ring');

      if (currentTurn === playerColor && !isCpuThinking) {
        const movesCount = getValidMoves(board, playerColor).length;
        turnBadge.textContent = 'あなたの番';
        turnBadge.className = 'text-xs sm:text-sm font-black text-emerald-300 leading-tight';
        subStatus.textContent = `置けるマス: ${movesCount}箇所`;
      } else {
        turnBadge.textContent = 'CPU思考中...';
        turnBadge.className = 'text-xs sm:text-sm font-black text-amber-300 animate-pulse leading-tight';
        subStatus.textContent = `難易度: ${diffName}`;
      }
    }

    /**
     * 設定ボタン（先攻/後攻・難易度・ガイド・サウンド）の見た目を更新する
     */
    function updateSettingsUI() {
      const blackBtn = document.getElementById('sideBlackBtn');
      const whiteBtn = document.getElementById('sideWhiteBtn');
      const activeSideClass = ['bg-emerald-600', 'text-white', 'shadow-sm'];
      const inactiveSideClass = ['text-slate-300', 'hover:text-white'];

      if (playerColor === BLACK) {
        blackBtn.classList.add(...activeSideClass);
        blackBtn.classList.remove(...inactiveSideClass);
        whiteBtn.classList.remove(...activeSideClass);
        whiteBtn.classList.add(...inactiveSideClass);
      } else {
        whiteBtn.classList.add(...activeSideClass);
        whiteBtn.classList.remove(...inactiveSideClass);
        blackBtn.classList.remove(...activeSideClass);
        blackBtn.classList.add(...inactiveSideClass);
      }

      const diffMap = {
        easy: document.getElementById('diffEasyBtn'),
        medium: document.getElementById('diffMediumBtn'),
        hard: document.getElementById('diffHardBtn')
      };

      Object.entries(diffMap).forEach(([key, btn]) => {
        if (key === difficulty) {
          btn.classList.add(...activeSideClass);
          btn.classList.remove(...inactiveSideClass);
        } else {
          btn.classList.remove(...activeSideClass);
          btn.classList.add(...inactiveSideClass);
        }
      });

      updateUndoButton();
    }

    function updateUndoButton() {
      const undoBtn = document.getElementById('undoBtn');
      undoBtn.disabled = moveHistory.length === 0 || isCpuThinking;
    }

    // =========================================================================
    // 設定切り替えアクション
    // =========================================================================

    function selectPlayerSide(color) {
      if (playerColor === color) return;
      playerColor = color;
      resetGame();
    }

    function selectDifficulty(level) {
      if (difficulty === level) return;
      difficulty = level;
      updateSettingsUI();
      updateStatusUI();
    }

    function toggleGuide() {
      showGuides = !showGuides;
      const indicator = document.getElementById('guideIndicator');
      const stateText = document.getElementById('guideStateText');

      if (showGuides) {
        indicator.classList.remove('bg-slate-500');
        indicator.classList.add('bg-emerald-400');
        stateText.textContent = 'ON';
      } else {
        indicator.classList.remove('bg-emerald-400');
        indicator.classList.add('bg-slate-500');
        stateText.textContent = 'OFF';
      }
      renderBoard(null, []);
    }

    function toggleSound() {
      soundEnabled = !soundEnabled;
      document.getElementById('soundOnIcon').classList.toggle('hidden', !soundEnabled);
      document.getElementById('soundOffIcon').classList.toggle('hidden', soundEnabled);
      if (soundEnabled) {
        playPlaceSound();
      }
    }

    /**
     * パス発生通知トーストを表示する
     */
    function showPassToast(message) {
      const toast = document.getElementById('passToast');
      const textEl = document.getElementById('passToastText');
      textEl.textContent = message;

      toast.classList.remove('opacity-0', 'scale-90');
      toast.classList.add('opacity-100', 'scale-100');

      setTimeout(() => {
        toast.classList.remove('opacity-100', 'scale-100');
        toast.classList.add('opacity-0', 'scale-90');
      }, 1250);
    }

    // ページ読み込み時に初期対局をセットアップ
    window.addEventListener('DOMContentLoaded', resetGame);
  </script>
</body>
</html>