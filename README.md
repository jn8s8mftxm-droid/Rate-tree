<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>確率の樹形図ビジュアライザー｜赤4・白4（赤2回で終了）</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Noto Sans JP & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Noto Sans JP"', 'Inter', 'sans-serif'],
          },
          colors: {
            redBall: '#ef4444',
            redBallDark: '#b91c1c',
            highlightBg: '#fef9c3',
            highlightBorder: '#eab308',
          }
        }
      }
    }
  </script>
  <style>
    /* カスタムスクロールバー（樹形図エリア用） */
    .custom-scroll::-webkit-scrollbar {
      height: 8px;
      width: 8px;
    }
    .custom-scroll::-webkit-scrollbar-track {
      background: #f1f5f9;
      border-radius: 4px;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 4px;
    }
    .custom-scroll::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
    /* 玉の立体的な表現 */
    .ball-red {
      background: radial-gradient(circle at 35% 35%, #ff8a8a, #ef4444 55%, #b91c1c 100%);
      box-shadow: 0 2px 4px rgba(185, 28, 28, 0.3);
    }
    .ball-white {
      background: radial-gradient(circle at 35% 35%, #ffffff, #f1f5f9 65%, #cbd5e1 100%);
      border: 1.5px solid #94a3b8;
      box-shadow: 0 2px 4px rgba(71, 85, 105, 0.15);
    }
    /* SVGエッジのトランジション */
    .tree-edge {
      transition: stroke 0.2s, stroke-width 0.2s, opacity 0.2s;
    }
    .tree-node {
      transition: transform 0.15s ease, filter 0.2s;
      cursor: pointer;
    }
    .tree-node:hover {
      filter: brightness(0.95);
    }
    .fade-in {
      animation: fadeIn 0.25s ease-in-out;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased min-h-screen flex flex-col">

  <!-- ヘッダー -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-4">
      <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-3">
        <div>
          <h1 class="text-lg sm:text-xl font-bold text-slate-900 flex items-center gap-2">
            <span class="inline-flex items-center justify-center w-8 h-8 rounded-full bg-red-100 text-red-600 text-sm font-bold">確</span>
            なぜ「5/15」は間違い？正しい樹形図ビジュアライザー
          </h1>
          <p class="text-xs sm:text-sm text-slate-600 mt-1 flex flex-wrap items-center gap-2">
            <span class="inline-flex items-center gap-1 bg-slate-100 px-2 py-0.5 rounded-full">
              <span class="w-3 h-3 rounded-full ball-red inline-block"></span> 赤4個
              <span class="w-3 h-3 rounded-full ball-white inline-block ml-1"></span> 白4個
            </span>
            <span>戻さずに引き、<strong>赤を2回引いたら終了</strong>。6回目で終了する確率は？</span>
            <span class="font-bold text-blue-700 bg-blue-50 px-2 py-0.5 rounded border border-blue-200">正解：1/14（約7.14%）</span>
          </p>
        </div>

        <!-- モード切替タブ -->
        <div class="flex bg-slate-100 p-1 rounded-xl border border-slate-200 self-start md:self-auto" role="tablist">
          <button id="tab-mode-a" onclick="switchMode('A')"
            class="px-3 sm:px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition-all bg-white text-blue-700 shadow-sm">
            モードA：確率の「重み」付き樹形図
          </button>
          <button id="tab-mode-b" onclick="switchMode('B')"
            class="px-3 sm:px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-slate-900">
            モードB：「すべて引き切る」と70通り
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- メインコンテンツ -->
  <main class="max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 flex-1 space-y-6">

    <!-- 概要比較バナー -->
    <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
      <div class="bg-red-50 border border-red-200 rounded-xl p-4 flex items-start gap-3">
        <div class="w-8 h-8 rounded-full bg-red-100 text-red-600 flex items-center justify-center font-bold shrink-0">✕</div>
        <div>
          <h2 class="text-sm font-bold text-red-800">間違った考え方：15通りをすべて「1票」で平等扱い</h2>
          <p class="text-xs text-red-700 mt-1 leading-relaxed">
            枝の数は全部で15本ありますが、<strong>「赤→赤」で終わる確率（15/70）</strong>は、<strong>「白4回→赤2回」（1/70）の15倍</strong>も起こりやすいです。同様に確からしくないのに <span class="font-mono font-bold bg-white/70 px-1 rounded">5/15 = 1/3</span> と割ってはいけません。
          </p>
        </div>
      </div>
      <div class="bg-blue-50 border border-blue-200 rounded-xl p-4 flex items-start gap-3">
        <div class="w-8 h-8 rounded-full bg-blue-100 text-blue-600 flex items-center justify-center font-bold shrink-0">◎</div>
        <div>
          <h2 class="text-sm font-bold text-blue-800">正しい考え方：重み（確率）を掛ける / すべて引き切る</h2>
          <p class="text-xs text-blue-700 mt-1 leading-relaxed">
            各ルートの確率をそのまま足すか、途中で止めずに残りの玉も並べた<strong>全70通り</strong>で考えます。6回目終了の5パターンはすべて <span class="font-mono font-bold bg-white/70 px-1 rounded">1/70</span> なので、合計 <span class="font-mono font-bold bg-white/70 px-1 rounded">5/70 = 1/14</span> です。
          </p>
        </div>
      </div>
    </div>

    <!-- ===================================== -->
    <!-- モードA：確率の「重み」付き樹形図       -->
    <!-- ===================================== -->
    <section id="section-mode-a" class="fade-in space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

        <!-- 左・中央：樹形図エリア -->
        <div class="lg:col-span-8 bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="px-5 py-3.5 border-b border-slate-100 flex flex-wrap items-center justify-between gap-2 bg-slate-50/70">
            <div>
              <h3 class="text-sm font-bold text-slate-800">全15パターンの重み付き樹形図</h3>
              <p class="text-xs text-slate-500">各ルートや右端のバーをクリック/タップすると、右側に詳細な計算式が表示されます。</p>
            </div>
            <div class="flex items-center gap-3 text-xs">
              <span class="inline-flex items-center gap-1.5">
                <span class="w-3 h-3 rounded bg-yellow-300 border border-yellow-500"></span>
                6回目終了（5通り・各1/70）
              </span>
              <span class="inline-flex items-center gap-1.5">
                <span class="w-3 h-3 rounded bg-blue-500"></span>
                確率の重みバー
              </span>
            </div>
          </div>

          <!-- スクロール可能なSVGコンテナ -->
          <div class="custom-scroll overflow-x-auto p-3 sm:p-5 bg-white">
            <div id="tree-svg-container" class="min-w-[780px]"></div>
          </div>

          <!-- フッターサマリー -->
          <div class="px-5 py-3 bg-yellow-50 border-t border-yellow-200 flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm">
            <div class="font-medium text-yellow-900">
              🟡 <strong>6回目終了の合計：</strong>
              <span class="font-mono bg-white px-2 py-0.5 rounded border border-yellow-300 ml-1">
                1/70 × 5通り = 5/70 = <strong>1/14</strong>
              </span>
            </div>
            <div class="text-slate-600 text-xs">
              全15ルートの確率を合計すると：<span class="font-mono font-bold text-slate-800">70/70 = 1（100%）</span>
            </div>
          </div>
        </div>

        <!-- 右：詳細パネル（選択ルート解説） -->
        <div class="lg:col-span-4 space-y-4 lg:sticky lg:top-24">
          <div id="detail-panel" class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5">
            <div class="flex items-center justify-between border-b border-slate-100 pb-3 mb-4">
              <h3 class="text-sm font-bold text-slate-800">選択ルートの詳細計算</h3>
              <span id="detail-badge" class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600">クリックで変更</span>
            </div>

            <!-- 玉の並び -->
            <div class="mb-4">
              <div class="text-xs text-slate-500 mb-1.5">引いた順番</div>
              <div id="detail-balls" class="flex flex-wrap items-center gap-2 min-h-[36px] bg-slate-50 p-2.5 rounded-xl border border-slate-200">
                <!-- JSで挿入 -->
              </div>
            </div>

            <!-- 計算式 -->
            <div class="mb-4">
              <div class="text-xs text-slate-500 mb-1.5">各回の確率の掛け算</div>
              <div id="detail-formula" class="font-mono text-sm bg-slate-900 text-emerald-300 p-3 rounded-xl overflow-x-auto leading-relaxed">
                <!-- JSで挿入 -->
              </div>
            </div>

            <!-- 数値まとめ -->
            <div class="grid grid-cols-2 gap-3 mb-4">
              <div class="bg-blue-50 border border-blue-100 rounded-xl p-3 text-center">
                <div class="text-[11px] text-blue-700 font-medium">正確な確率</div>
                <div id="detail-prob-frac" class="text-lg font-bold text-blue-900 font-mono mt-0.5">-</div>
                <div id="detail-prob-pct" class="text-xs text-blue-600">-</div>
              </div>
              <div class="bg-slate-50 border border-slate-200 rounded-xl p-3 text-center">
                <div class="text-[11px] text-slate-600 font-medium">全70通りのうち</div>
                <div id="detail-weight-70" class="text-lg font-bold text-slate-900 font-mono mt-0.5">-</div>
                <div class="text-xs text-slate-500">通り分の重み</div>
              </div>
            </div>

            <!-- 比較コメント -->
            <div id="detail-comment" class="text-xs text-slate-700 bg-slate-50 border border-slate-200 rounded-xl p-3 leading-relaxed">
              <!-- JSで挿入 -->
            </div>
          </div>

          <!-- クイック比較ボタン -->
          <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-4">
            <div class="text-xs font-bold text-slate-700 mb-2">代表的なルートをワンクリック比較</div>
            <div class="flex flex-col gap-2">
              <button onclick="selectRouteByPath('RR')"
                class="w-full text-left px-3 py-2 rounded-lg border border-slate-200 hover:bg-blue-50 hover:border-blue-300 transition flex items-center justify-between text-xs">
                <span class="flex items-center gap-1.5 font-medium">
                  <span class="w-3 h-3 rounded-full ball-red"></span>
                  <span class="w-3 h-3 rounded-full ball-red"></span>
                  最短（2回目終了）
                </span>
                <span class="font-mono font-bold text-blue-700">15/70 (3/14)</span>
              </button>
              <button onclick="selectRouteByPath('WWWWRR')"
                class="w-full text-left px-3 py-2 rounded-lg border border-yellow-300 bg-yellow-50/70 hover:bg-yellow-100 transition flex items-center justify-between text-xs">
                <span class="flex items-center gap-1.5 font-medium">
                  <span class="w-3 h-3 rounded-full ball-white"></span>
                  <span class="w-3 h-3 rounded-full ball-white"></span>
                  <span class="w-3 h-3 rounded-full ball-white"></span>
                  <span class="w-3 h-3 rounded-full ball-white"></span>
                  <span class="w-3 h-3 rounded-full ball-red"></span>
                  <span class="w-3 h-3 rounded-full ball-red"></span>
                  最長（6回目終了）
                </span>
                <span class="font-mono font-bold text-yellow-800">1/70</span>
              </button>
            </div>
          </div>
        </div>

      </div>
    </section>

    <!-- ===================================== -->
    <!-- モードB：「すべて引き切る」と70通り     -->
    <!-- ===================================== -->
    <section id="section-mode-b" class="hidden fade-in space-y-6">
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm p-5 sm:p-6">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4 border-b border-slate-100 pb-4 mb-5">
          <div>
            <h3 class="text-base font-bold text-slate-900">途中で止めず「残りの玉もすべて引き切る」と何通り？</h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-1">
              赤4個・白4個の玉の並べ方は全部で <span class="font-mono font-bold text-slate-900"><sub>8</sub>C<sub>4</sub> = 70通り</span>（すべて同じ確率）。<br class="hidden sm:inline">
              各カードをクリックすると、終了後に隠れている「残りの玉の並べ方」を展開できます。
            </p>
          </div>
          <div class="bg-slate-900 text-white rounded-xl px-4 py-2.5 text-center shrink-0">
            <div class="text-[11px] text-slate-300">全パターンの合計</div>
            <div class="text-sm sm:text-base font-mono font-bold">
              15 + 20 + 18 + 12 + 5 = <span class="text-emerald-400">70通り</span>
            </div>
          </div>
        </div>

        <!-- 視覚的積み上げバー（70通りの内訳） -->
        <div class="mb-6">
          <div class="flex items-center justify-between text-xs text-slate-600 mb-1.5">
            <span class="font-bold">70通りの内訳バー（終了回数ごと）</span>
            <span>すべて「同様に確からしい」70等分</span>
          </div>
          <div class="w-full h-9 rounded-xl overflow-hidden flex border border-slate-200 text-xs font-bold text-white shadow-inner">
            <div style="width: 21.43%" class="bg-rose-500 flex items-center justify-center" title="2回目終了: 15/70">2回:15</div>
            <div style="width: 28.57%" class="bg-orange-500 flex items-center justify-center" title="3回目終了: 20/70">3回:20</div>
            <div style="width: 25.71%" class="bg-sky-500 flex items-center justify-center" title="4回目終了: 18/70">4回:18</div>
            <div style="width: 17.14%" class="bg-indigo-500 flex items-center justify-center" title="5回目終了: 12/70">5回:12</div>
            <div style="width: 7.14%" class="bg-yellow-400 text-yellow-950 flex items-center justify-center" title="6回目終了: 5/70">5</div>
          </div>
        </div>

        <!-- 終了回数ごとのカードリスト -->
        <div id="mode-b-cards" class="space-y-4">
          <!-- JSで動的生成 -->
        </div>
      </div>
    </section>

  </main>

  <footer class="bg-white border-t border-slate-200 py-4 text-center text-xs text-slate-500 mt-8">
    確率の学習用インタラクティブ教材 ｜ 赤4個・白4個（非復元抽出・赤2回で終了）
  </footer>

  <script>
    // =====================================================
    // 1. データ生成（赤4・白4で赤2回引いたら終了の全15ルート）
    // =====================================================
    const routes = [];

    function generateRoutes(path, redLeft, whiteLeft, rCount, probs) {
      if (rCount === 2) {
        // 分子・分母から「全70通りのうちの重み」を計算
        let probVal = 1;
        for (const p of probs) {
          probVal *= p.num / p.den;
        }
        const weight70 = Math.round(probVal * 70);
        routes.push({
          id: path,
          path: path, // 例: "RR", "RWR", "WWWWRR"
          length: path.length,
          probs: probs, // [{num, den, color}, ...]
          weight70: weight70,
          probVal: probVal,
          redLeft: redLeft,
          whiteLeft: whiteLeft,
          isTarget: path.length === 6
        });
        return;
      }

      const total = redLeft + whiteLeft;
      // 赤を引く分岐
      if (redLeft > 0) {
        generateRoutes(
          path + 'R',
          redLeft - 1,
          whiteLeft,
          rCount + 1,
          [...probs, { num: redLeft, den: total, color: 'R' }]
        );
      }
      // 白を引く分岐
      if (whiteLeft > 0) {
        generateRoutes(
          path + 'W',
          redLeft,
          whiteLeft - 1,
          rCount,
          [...probs, { num: whiteLeft, den: total, color: 'W' }]
        );
      }
    }

    // 生成実行（赤が上、白が下の順になる）
    generateRoutes('', 4, 4, 0, []);

    // 最大公約数（約分用）
    function gcd(a, b) {
      return b === 0 ? a : gcd(b, a % b);
    }

    function formatFraction(num, den) {
      const g = gcd(num, den);
      const n = num / g;
      const d = den / g;
      return d === 1 ? `${n}` : `${n}/${d}`;
    }

    // 組み合わせ列挙（モードBの展開表示用）
    function getPermutations(rCount, wCount) {
      const result = [];
      function helper(str, r, w) {
        if (r === 0 && w === 0) {
          result.push(str);
          return;
        }
        if (r > 0) helper(str + 'R', r - 1, w);
        if (w > 0) helper(str + 'W', r, w - 1);
      }
      helper('', rCount, wCount);
      return result;
    }

    // 玉のHTMLを生成するヘルパー
    function renderBallsHTML(pathStr, sizeClass = 'w-5 h-5') {
      return pathStr.split('').map(c =>
        c === 'R'
          ? `<span class="${sizeClass} rounded-full ball-red inline-block shrink-0" title="赤"></span>`
          : `<span class="${sizeClass} rounded-full ball-white inline-block shrink-0" title="白"></span>`
      ).join('');
    }

    // =====================================================
    // 2. モードA：SVG樹形図の描画
    // =====================================================
    let selectedRouteId = 'WWWWRR';

    function renderTreeSVG() {
      const container = document.getElementById('tree-svg-container');
      const rowHeight = 42;
      const topPadding = 36;
      const startX = 40;
      const stepX = 76; // 1回引くごとの横幅
      const barStartX = startX + stepX * 6 + 38;
      const maxBarWidth = 140;
      const svgWidth = barStartX + maxBarWidth + 95;
      const svgHeight = topPadding + routes.length * rowHeight + 24;

      // 各ルートにY座標を割り当て
      routes.forEach((r, idx) => {
        r.y = topPadding + idx * rowHeight;
      });

      // ノード構造を構築してY座標を子ノードの平均にする
      const nodeMap = new Map();
      const rootNode = { id: 'START', label: '開始', depth: 0, x: startX, y: 0, children: [], edgeColor: null };
      nodeMap.set('START', rootNode);

      routes.forEach(r => {
        let parent = rootNode;
        let prefix = '';
        for (let i = 0; i < r.path.length; i++) {
          const c = r.path[i];
          prefix += c;
          let node = nodeMap.get(prefix);
          if (!node) {
            node = {
              id: prefix,
              label: c === 'R' ? '赤' : '白',
              color: c,
              depth: i + 1,
              x: startX + (i + 1) * stepX,
              y: 0,
              children: [],
              prob: r.probs[i],
              isLeaf: i === r.path.length - 1,
              route: i === r.path.length - 1 ? r : null
            };
            nodeMap.set(prefix, node);
            parent.children.push(node);
          }
          parent = node;
        }
      });

      // 葉ノードから親ノードのY座標を計算
      function calcY(node) {
        if (node.isLeaf) {
          node.y = node.route.y;
          return node.y;
        }
        let sum = 0;
        for (const child of node.children) {
          sum += calcY(child);
        }
        node.y = sum / node.children.length;
        return node.y;
      }
      calcY(rootNode);

      // SVG要素の構築
      let svgParts = [];

      // 上部の回数ガイドライン
      for (let d = 1; d <= 6; d++) {
        const x = startX + d * stepX;
        svgParts.push(`
          <line x1="${x}" y1="22" x2="${x}" y2="${svgHeight - 10}" stroke="#f1f5f9" stroke-width="1" stroke-dasharray="3,3" />
          <text x="${x}" y="14" text-anchor="middle" font-size="11" fill="#64748b" font-weight="600">${d}回目</text>
        `);
      }
      svgParts.push(`
        <text x="${barStartX}" y="14" font-size="11" fill="#64748b" font-weight="600">確率の重み（全70通りのうち何通り分？）</text>
      `);

      // ハイライト背景帯（6回目終了・選択中ルート）
      routes.forEach(r => {
        const isSelected = r.id === selectedRouteId;
        if (r.isTarget || isSelected) {
          const bgFill = isSelected ? '#dbeafe' : '#fef9c3';
          const stroke = isSelected ? '#3b82f6' : '#facc15';
          svgParts.push(`
            <rect x="8" y="${r.y - 18}" width="${svgWidth - 16}" height="36" rx="8"
              fill="${bgFill}" stroke="${stroke}" stroke-width="${isSelected ? 1.5 : 1}" opacity="${isSelected ? 0.9 : 0.7}"
              class="cursor-pointer" onclick="selectRouteByPath('${r.id}')" />
          `);
        } else {
          svgParts.push(`
            <rect x="8" y="${r.y - 18}" width="${svgWidth - 16}" height="36" rx="8"
              fill="transparent" class="cursor-pointer hover:fill-slate-50"
              onclick="selectRouteByPath('${r.id}')" />
          `);
        }
      });

      // エッジ（枝）と枝の確率ラベルを描画
      function drawEdges(node) {
        for (const child of node.children) {
          const isPartOfSelected = selectedRouteId.startsWith(child.id);
          const strokeColor = isPartOfSelected ? '#2563eb' : (child.color === 'R' ? '#f87171' : '#94a3b8');
          const strokeWidth = isPartOfSelected ? 3 : 1.7;
          const midX = (node.x + child.x) / 2;
          const midY = (node.y + child.y) / 2;

          svgParts.push(`
            <line x1="${node.x}" y1="${node.y}" x2="${child.x}" y2="${child.y}"
              stroke="${strokeColor}" stroke-width="${strokeWidth}" class="tree-edge" />
          `);

          // エッジ上の確率分数ラベル
          const label = `${child.prob.num}/${child.prob.den}`;
          svgParts.push(`
            <rect x="${midX - 14}" y="${midY - 8}" width="28" height="15" rx="4" fill="#ffffff" stroke="${isPartOfSelected ? '#93c5fd' : '#e2e8f0'}" stroke-width="1" />
            <text x="${midX}" y="${midY + 3.5}" text-anchor="middle" font-size="9.5" font-weight="${isPartOfSelected ? '700' : '500'}" fill="${isPartOfSelected ? '#1d4ed8' : '#475569'}" font-family="Inter, sans-serif">${label}</text>
          `);

          drawEdges(child);
        }
      }
      drawEdges(rootNode);

      // ノード（玉）を描画
      function drawNodes(node) {
        if (node.depth === 0) {
          svgParts.push(`
            <circle cx="${node.x}" cy="${node.y}" r="14" fill="#1e293b" />
            <text x="${node.x}" y="${node.y + 4}" text-anchor="middle" font-size="9.5" fill="#ffffff" font-weight="700">開始</text>
          `);
        } else {
          const isPartOfSelected = selectedRouteId.startsWith(node.id);
          const fill = node.color === 'R' ? '#ef4444' : '#ffffff';
          const stroke = isPartOfSelected ? '#1d4ed8' : (node.color === 'R' ? '#b91c1c' : '#64748b');
          const textColor = node.color === 'R' ? '#ffffff' : '#334155';
          const radius = node.isLeaf ? 11.5 : 10;

          svgParts.push(`
            <g class="tree-node" ${node.isLeaf ? `onclick="selectRouteByPath('${node.id}')"` : ''}>
              <circle cx="${node.x}" cy="${node.y}" r="${radius}" fill="${fill}" stroke="${stroke}" stroke-width="${isPartOfSelected ? 2.5 : 1.5}" />
              <text x="${node.x}" y="${node.y + 3.5}" text-anchor="middle" font-size="9.5" fill="${textColor}" font-weight="700">${node.label}</text>
            </g>
          `);

          // 末端から右側の棒グラフまでの点線ガイド
          if (node.isLeaf) {
            svgParts.push(`
              <line x1="${node.x + 14}" y1="${node.y}" x2="${barStartX - 6}" y2="${node.y}"
                stroke="${node.route.isTarget ? '#eab308' : '#cbd5e1'}" stroke-width="1" stroke-dasharray="2,3" />
            `);
          }
        }

        for (const child of node.children) {
          drawNodes(child);
        }
      }
      drawNodes(rootNode);

      // 右側の確率「重み」横棒グラフ
      routes.forEach(r => {
        const barW = Math.max(8, (r.weight70 / 15) * maxBarWidth);
        const barColor = r.isTarget ? '#eab308' : '#3b82f6';
        const isSelected = r.id === selectedRouteId;
        const fracSimplified = formatFraction(r.weight70, 70);
        const labelText = fracSimplified === `${r.weight70}/70`
          ? `${r.weight70}/70`
          : `${r.weight70}/70 (${fracSimplified})`;

        svgParts.push(`
          <g class="cursor-pointer" onclick="selectRouteByPath('${r.id}')">
            <rect x="${barStartX}" y="${r.y - 8}" width="${maxBarWidth}" height="16" rx="4" fill="#f1f5f9" />
            <rect x="${barStartX}" y="${r.y - 8}" width="${barW}" height="16" rx="4" fill="${barColor}"
              stroke="${isSelected ? '#1e3a8a' : 'none'}" stroke-width="${isSelected ? 1.5 : 0}" />
            <text x="${barStartX + barW + 8}" y="${r.y + 4}" font-size="11" font-weight="700" fill="${r.isTarget ? '#854d0e' : '#1e293b'}" font-family="Inter, sans-serif">
              ${labelText}
            </text>
          </g>
        `);
      });

      container.innerHTML = `
        <svg viewBox="0 0 ${svgWidth} ${svgHeight}" width="${svgWidth}" height="${svgHeight}" class="select-none">
          ${svgParts.join('')}
        </svg>
      `;
    }

    // ルート選択時の詳細パネル更新
    function selectRouteByPath(routeId) {
      selectedRouteId = routeId;
      const r = routes.find(item => item.id === routeId);
      if (!r) return;

      renderTreeSVG();

      const badge = document.getElementById('detail-badge');
      badge.textContent = `${r.length}回目で終了`;
      badge.className = r.isTarget
        ? 'text-xs font-bold px-2.5 py-0.5 rounded-full bg-yellow-100 text-yellow-800 border border-yellow-300'
        : 'text-xs font-bold px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-800';

      document.getElementById('detail-balls').innerHTML = renderBallsHTML(r.path, 'w-6 h-6') +
        `<span class="text-xs font-bold text-slate-600 ml-1">（終了）</span>`;

      const formulaStr = r.probs.map(p => `${p.num}/${p.den}`).join(' × ');
      const fracSimp = formatFraction(r.weight70, 70);
      const pct = (r.probVal * 100).toFixed(2);

      document.getElementById('detail-formula').innerHTML =
        `${formulaStr}<br>= <span class="text-white font-bold">${r.weight70}/70</span>` +
        (fracSimp !== `${r.weight70}/70` ? ` = <span class="text-yellow-300 font-bold">${fracSimp}</span>` : '');

      document.getElementById('detail-prob-frac').textContent = fracSimp;
      document.getElementById('detail-prob-pct').textContent = `約 ${pct}%`;
      document.getElementById('detail-weight-70').textContent = `${r.weight70}通り`;

      const commentEl = document.getElementById('detail-comment');
      if (r.weight70 === 15) {
        commentEl.innerHTML = `<strong>最も起こりやすいルートです！</strong><br>最長（6回目終了）のルート 1/70 と比べて、実に <strong>15倍</strong> も起こりやすい重みを持っています。`;
      } else if (r.isTarget) {
        commentEl.innerHTML = `🟡 <strong>求める対象（6回目終了）の1つです。</strong><br>同じ「白4回・赤1回→赤」が5パターンあり、どれも <strong>1/70</strong> なので、合計 <span class="font-mono font-bold">5/70 = 1/14</span> になります。`;
      } else {
        commentEl.innerHTML = `このルートは6回目終了のルート（1/70）と比べて <strong>${r.weight70}倍</strong> 起こりやすい重みを持っています。<br>残りの玉（赤${r.redLeft}・白${r.whiteLeft}）を引き切る並べ方がちょうど <strong>${r.weight70}通り</strong> あります。`;
      }
    }

    // =====================================================
    // 3. モードB：「すべて引き切る」と70通りのカード描画
    // =====================================================
    function renderModeB() {
      const container = document.getElementById('mode-b-cards');
      const groups = [
        { len: 2, label: '2回目で終了', colorClass: 'border-rose-200 bg-rose-50/40', badgeClass: 'bg-rose-500 text-white', remLabel: '残りの6個（赤2・白4）の並べ方：₆C₂ = 15通り' },
        { len: 3, label: '3回目で終了', colorClass: 'border-orange-200 bg-orange-50/40', badgeClass: 'bg-orange-500 text-white', remLabel: '残りの5個（赤2・白3）の並べ方：₅C₂ = 10通り' },
        { len: 4, label: '4回目で終了', colorClass: 'border-sky-200 bg-sky-50/40', badgeClass: 'bg-sky-500 text-white', remLabel: '残りの4個（赤2・白2）の並べ方：₄C₂ = 6通り' },
        { len: 5, label: '5回目で終了', colorClass: 'border-indigo-200 bg-indigo-50/40', badgeClass: 'bg-indigo-500 text-white', remLabel: '残りの3個（赤2・白1）の並べ方：₃C₂ = 3通り' },
        { len: 6, label: '6回目で終了（求める対象！）', colorClass: 'border-yellow-300 bg-yellow-50/70', badgeClass: 'bg-yellow-400 text-yellow-950', remLabel: '残りの2個（赤2・白0）の並べ方：₂C₂ = 1通り' },
      ];

      let html = '';
      groups.forEach(g => {
        const groupRoutes = routes.filter(r => r.length === g.len);
        const subtotal = groupRoutes.reduce((acc, r) => acc + r.weight70, 0);
        const perms = getPermutations(groupRoutes[0].redLeft, groupRoutes[0].whiteLeft);

        html += `
          <div class="rounded-2xl border ${g.colorClass} overflow-hidden">
            <button onclick="toggleAccordion('acc-${g.len}')"
              class="w-full px-4 sm:px-5 py-3.5 flex flex-wrap items-center justify-between gap-2 text-left hover:bg-black/[0.02] transition">
              <div class="flex items-center gap-2.5">
                <span class="px-2.5 py-0.5 rounded-full text-xs font-bold ${g.badgeClass}">${g.label}</span>
                <span class="text-xs sm:text-sm font-bold text-slate-800">
                  ${groupRoutes.length}パターン × ${perms.length}通り ＝ <span class="font-mono text-base">${subtotal}通り</span>
                </span>
              </div>
              <div class="flex items-center gap-3 text-xs text-slate-600">
                <span class="hidden sm:inline">${g.remLabel}</span>
                <span id="icon-acc-${g.len}" class="font-bold text-slate-500">▼ 展開</span>
              </div>
            </button>

            <div id="acc-${g.len}" class="${g.len === 2 || g.len === 6 ? '' : 'hidden'} px-4 sm:px-5 pb-4 pt-2 border-t border-slate-200/60 bg-white">
              <p class="text-xs text-slate-500 mb-3 sm:hidden">${g.remLabel}</p>
              <div class="space-y-3">
                ${groupRoutes.map(r => `
                  <div class="border border-slate-200 rounded-xl p-3 bg-slate-50/50">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
                      <div class="flex items-center gap-1.5">
                        ${renderBallsHTML(r.path, 'w-5 h-5')}
                        <span class="text-xs font-bold text-slate-700 ml-1">で終了</span>
                      </div>
                      <span class="text-xs font-mono font-bold text-slate-700 bg-white px-2 py-0.5 rounded border border-slate-200">
                        残りを引き切ると ${perms.length}通り
                      </span>
                    </div>
                    <div class="flex flex-wrap gap-2">
                      ${perms.map(p => `
                        <div class="flex items-center gap-1 bg-white px-2 py-1 rounded-lg border border-slate-200 shadow-2xs text-[10px]">
                          <div class="flex items-center gap-0.5">${renderBallsHTML(r.path, 'w-3 h-3')}</div>
                          <span class="text-slate-300 font-bold">|</span>
                          <div class="flex items-center gap-0.5 opacity-85">${renderBallsHTML(p, 'w-3 h-3')}</div>
                        </div>
                      `).join('')}
                    </div>
                  </div>
                `).join('')}
              </div>
            </div>
          </div>
        `;
      });

      container.innerHTML = html;
    }

    function toggleAccordion(id) {
      const el = document.getElementById(id);
      const icon = document.getElementById('icon-' + id);
      if (el.classList.contains('hidden')) {
        el.classList.remove('hidden');
        if (icon) icon.textContent = '▲ 閉じる';
      } else {
        el.classList.add('hidden');
        if (icon) icon.textContent = '▼ 展開';
      }
    }

    // =====================================================
    // 4. タブ切り替え
    // =====================================================
    function switchMode(mode) {
      const tabA = document.getElementById('tab-mode-a');
      const tabB = document.getElementById('tab-mode-b');
      const secA = document.getElementById('section-mode-a');
      const secB = document.getElementById('section-mode-b');

      if (mode === 'A') {
        tabA.className = 'px-3 sm:px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition-all bg-white text-blue-700 shadow-sm';
        tabB.className = 'px-3 sm:px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-slate-900';
        secA.classList.remove('hidden');
        secB.classList.add('hidden');
      } else {
        tabB.className = 'px-3 sm:px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition-all bg-white text-blue-700 shadow-sm';
        tabA.className = 'px-3 sm:px-4 py-2 rounded-lg text-xs sm:text-sm font-bold transition-all text-slate-600 hover:text-slate-900';
        secB.classList.remove('hidden');
        secA.classList.add('hidden');
      }
    }

    // 初期化
    window.addEventListener('DOMContentLoaded', () => {
      renderTreeSVG();
      selectRouteByPath('WWWWRR');
      renderModeB();
      // 初期状態で開いているアコーディオンのアイコン調整
      document.getElementById('icon-acc-2').textContent = '▲ 閉じる';
      document.getElementById('icon-acc-6').textContent = '▲ 閉じる';
    });
  </script>
</body>
</html>
