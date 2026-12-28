# for-ulyana-3
люблю тебя 
[Красная_роза_для_тебя.html](https://github.com/user-attachments/files/36945749/_._._.html)
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>для тебя 🌹</title>
  <style>
    /* Базовый сброс стилей и адаптивный макет на весь экран */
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
      background-color: #000000;
      overflow: hidden;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      color: #f8fafc;
    }

    /* Полноэкранный холст для 3D ASCII-розы */
    #rose-canvas {
      display: block;
      width: 100vw;
      height: 100vh;
      cursor: pointer;
    }

    /* Тонкая подсказка сверху (исчезает и появляется ненавязчиво) */
    #hint-badge {
      position: fixed;
      top: max(16px, env(safe-area-inset-top));
      left: 50%;
      transform: translateX(-50%);
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(20, 8, 12, 0.65);
      border: 1px solid rgba(255, 65, 108, 0.28);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      font-size: 11px;
      letter-spacing: 0.04em;
      color: rgba(255, 200, 212, 0.85);
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.6s ease;
      z-index: 20;
      white-space: nowrap;
    }

    #hint-badge.visible {
      opacity: 1;
    }

    /* Плавающее окно терминала в стиле macOS */
    #code-card {
      position: fixed;
      left: 50%;
      bottom: max(16px, env(safe-area-inset-bottom));
      transform: translateX(-50%);
      width: min(92vw, 460px);
      background: rgba(14, 14, 18, 0.84);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 16px;
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.78), 0 0 32px rgba(220, 20, 60, 0.14);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      overflow: hidden;
      z-index: 30;
      transition: height 0.35s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.3s ease, transform 0.35s ease;
    }

    /* Свернутое состояние окна кода */
    #code-card.minimized .code-body {
      height: 0;
      padding-top: 0;
      padding-bottom: 0;
      opacity: 0;
    }

    /* Шапка окна с точками светофора */
    .code-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 14px;
      background: rgba(255, 255, 255, 0.03);
      border-bottom: 1px solid rgba(255, 255, 255, 0.07);
      cursor: pointer;
    }

    .header-left {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 4px;
    }

    .window-dots {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
    }

    .dot-red { background: #ff5f56; box-shadow: 0 0 6px rgba(255, 95, 86, 0.5); }
    .dot-yellow { background: #ffbd2e; box-shadow: 0 0 6px rgba(255, 189, 46, 0.4); }
    .dot-green { background: #27c93f; box-shadow: 0 0 6px rgba(39, 201, 63, 0.4); }

    .window-title {
      font-size: 12px;
      color: rgba(255, 255, 255, 0.72);
      letter-spacing: 0.01em;
    }

    .toggle-btn {
      background: transparent;
      border: none;
      color: rgba(255, 255, 255, 0.55);
      font-size: 16px;
      line-height: 1;
      width: 24px;
      height: 24px;
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: background 0.2s, color 0.2s;
    }

    .toggle-btn:hover {
      background: rgba(255, 255, 255, 0.1);
      color: #fff;
    }

    /* Тело окна с авто-прокручивающимся кодом */
    .code-body {
      height: 146px;
      padding: 10px 14px;
      overflow: hidden;
      position: relative;
      transition: height 0.35s cubic-bezier(0.22, 1, 0.36, 1), padding 0.35s ease, opacity 0.25s ease;
    }

    /* Легкие градиентные маски сверху и снизу кода */
    .code-body::before,
    .code-body::after {
      content: "";
      position: absolute;
      left: 0;
      right: 0;
      height: 18px;
      pointer-events: none;
      z-index: 2;
    }

    .code-body::before {
      top: 0;
      background: linear-gradient(to bottom, rgba(14, 14, 18, 0.95), transparent);
    }

    .code-body::after {
      bottom: 0;
      background: linear-gradient(to top, rgba(14, 14, 18, 0.95), transparent);
    }

    .code-scroll {
      font-size: 11px;
      line-height: 1.55;
      white-space: pre;
      will-change: transform;
    }

    .code-line {
      display: flex;
      gap: 12px;
    }

    .line-num {
      color: rgba(255, 255, 255, 0.24);
      min-width: 18px;
      text-align: right;
    }

    /* Подсветка синтаксиса Python (строго без зеленого) */
    .kw { color: #ff4d7d; font-weight: 600; }
    .fn { color: #ff99b8; }
    .num { color: #ffc2d4; }
    .str { color: #ff6b8b; }
    .op { color: #f43f5e; }
    .cm { color: #64535a; font-style: italic; }

    /* Адаптация под узкие мобильные экраны */
    @media (max-width: 420px) {
      .code-body {
        height: 132px;
        padding: 8px 12px;
      }
      .code-scroll {
        font-size: 10px;
      }
    }
  </style>
</head>
<body>

  <!-- Полноэкранный Canvas для отрисовки 3D розы и частиц -->
  <canvas id="rose-canvas" aria-label="Анимированная красная роза для тебя"></canvas>

  <!-- Ненавязчивая подсказка об интерактивности -->
  <div id="hint-badge">Нажми на экран, чтобы повторить</div>

  <!-- Окно с кодом bloom.py в стиле macOS -->
  <section id="code-card" aria-label="Окно кода bloom.py">
    <div class="code-header" id="code-header">
      <div class="header-left">
        <div class="window-dots" aria-hidden="true">
          <span class="dot dot-red"></span>
          <span class="dot dot-yellow"></span>
          <span class="dot dot-green"></span>
        </div>
        <span class="window-title">bloom.py — main()</span>
      </div>
      <div class="header-actions">
        <button class="toggle-btn" id="pause-btn" title="Пауза / Продолжить" aria-label="Пауза">⏸</button>
        <button class="toggle-btn" id="restart-btn" title="Перезапустить анимацию" aria-label="Перезапустить">↻</button>
        <button class="toggle-btn" id="toggle-code-btn" title="Свернуть или развернуть код" aria-label="Свернуть код">×</button>
      </div>
    </div>
    <div class="code-body">
      <div class="code-scroll" id="code-scroll"></div>
    </div>
  </section>

  <script>
    (() => {
      "use strict";

      /* =====================================================================
       * 1. ИНИЦИАЛИЗАЦИЯ ОКНА С КОДОМ (bloom.py — main())
       * ===================================================================== */
      const pythonSnippet = [
        `<span class="kw">def</span> <span class="fn">petal</span>(layer, i, u, v, bloom):`,
        `    k, length = LAYERS[layer]`,
        `    phi = <span class="num">2</span> * math.pi * i / k + layer * <span class="num">0.42</span>`,
        `    tilt = <span class="fn">mix</span>(<span class="num">0.12</span>, <span class="num">0.45</span> + layer * <span class="num">0.24</span>, bloom)`,
        `    cup = (<span class="num">0.85</span> - <span class="num">0.42</span> * bloom) * (u ** <span class="num">1.7</span>)`,
        `    width = length * math.<span class="fn">sin</span>(math.pi * u) ** <span class="num">0.72</span>`,
        `    <span class="kw">return</span> <span class="fn">rotate</span>(phi, u * length, v * width, cup)`,
        ``,
        `<span class="kw">def</span> <span class="fn">shade</span>(normal, light=(-<span class="num">0.4</span>, -<span class="num">0.65</span>, <span class="num">0.75</span>)):`,
        `    diff = <span class="fn">max</span>(<span class="num">0.0</span>, <span class="fn">dot</span>(normal, light))`,
        `    rim = (<span class="num">1.0</span> - <span class="fn">abs</span>(normal.z)) ** <span class="num">2.6</span> * <span class="num">0.48</span>`,
        `    <span class="kw">return</span> <span class="num">0.14</span> + <span class="num">0.82</span> * diff + rim`,
        ``,
        `<span class="kw">def</span> <span class="fn">morph_to_text</span>(particles, target=<span class="str">"люблю тебя ❤️"</span>):`,
        `    <span class="kw">for</span> p, dst <span class="kw">in</span> <span class="fn">zip</span>(particles, <span class="fn">sample_glyphs</span>(target)):`,
        `        p.x = <span class="fn">lerp</span>(p.x, dst.x, ease=<span class="num">0.08</span>)`,
        `        p.y = <span class="fn">lerp</span>(p.y, dst.y, ease=<span class="num">0.08</span>)`,
        `        p.<span class="fn">glow</span>(color=<span class="str">"#ff2d55"</span>)`,
        ``,
        `<span class="kw">def</span> <span class="fn">main</span>():`,
        `    screen = <span class="fn">Screen</span>(title=<span class="str">"для тебя"</span>)`,
        `    <span class="kw">while</span> screen.open:`,
        `        t = screen.time % <span class="num">19.5</span>`,
        `        <span class="fn">render</span>(t) <span class="kw">if</span> t &lt; <span class="num">9.5</span> <span class="kw">else</span> <span class="fn">morph_to_text</span>()`,
        `        screen.<span class="fn">flip</span>(fps=<span class="num">60</span>)`
      ];

      const codeScroll = document.getElementById("code-scroll");
      // Дублируем строки для бесшовной бесконечной прокрутки
      const fullLines = [...pythonSnippet, "", ...pythonSnippet];
      codeScroll.innerHTML = fullLines
        .map((line, idx) => {
          const lineNum = (idx % pythonSnippet.length) + 1;
          return `<div class="code-line"><span class="line-num">${lineNum}</span><span>${line || " "}</span></div>`;
        })
        .join("");

      const codeCard = document.getElementById("code-card");
      const codeHeader = document.getElementById("code-header");
      const toggleBtn = document.getElementById("toggle-code-btn");
      const pauseBtn = document.getElementById("pause-btn");
      const restartBtn = document.getElementById("restart-btn");

      function toggleCodeCard(e) {
        if (e) e.stopPropagation();
        const isMin = codeCard.classList.toggle("minimized");
        toggleBtn.textContent = isMin ? "+" : "×";
        toggleBtn.setAttribute("aria-label", isMin ? "Развернуть код" : "Свернуть код");
      }

      codeHeader.addEventListener("click", toggleCodeCard);
      toggleBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        toggleCodeCard();
      });

      let isPaused = false;
      pauseBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        isPaused = !isPaused;
        pauseBtn.textContent = isPaused ? "▶" : "⏸";
        pauseBtn.setAttribute("aria-label", isPaused ? "Продолжить" : "Пауза");
      });

      restartBtn.addEventListener("click", (e) => {
        e.stopPropagation();
        restartAnimation();
      });

      let scrollOffset = 0;

      /* =====================================================================
       * 2. НАСТРОЙКА ХОЛСТА И ПАРАМЕТРОВ 3D-РОЗЫ
       * ===================================================================== */
      const canvas = document.getElementById("rose-canvas");
      const ctx = canvas.getContext("2d", { alpha: false });
      const hintBadge = document.getElementById("hint-badge");

      const PHRASE = "для тебя ";
      const PHRASE_CHARS = Array.from(PHRASE);

      let width = 0;
      let height = 0;
      let dpr = 1;
      let cellW = 8;
      let cellH = 11;
      let cols = 0;
      let rows = 0;
      let fontSize = 10.5;

      // Z-буфер и буферы символов для чистой 3D сортировки по глубине
      let zBuffer = new Float32Array(0);
      let charBuffer = [];
      let colorBuffer = [];
      let shadeBuffer = new Float32Array(0);
      let edgeBuffer = new Uint8Array(0); // 0 = обычный символ, 1 = край лепестка, 2 = стебель/лист

      // Спиральные слои лепестков настоящей розы: от плотной сердцевины к раскрывающимся внешним
      const LAYERS = [
        { count: 4, len: 0.36, wid: 0.42, baseTilt: 0.08, bloomTilt: 0.22, yOff: 0.04,  rBase: 0.05, twist: 1.1 }, // плотный конус/сердцевина
        { count: 5, len: 0.56, wid: 0.58, baseTilt: 0.16, bloomTilt: 0.44, yOff: -0.02, rBase: 0.10, twist: 0.85 }, // внутренние закрученные
        { count: 6, len: 0.78, wid: 0.74, baseTilt: 0.26, bloomTilt: 0.68, yOff: -0.09, rBase: 0.16, twist: 0.65 }, // средние чашевидные
        { count: 7, len: 0.98, wid: 0.88, baseTilt: 0.38, bloomTilt: 0.94, yOff: -0.17, rBase: 0.22, twist: 0.48 }, // внешние раскрывающиеся
        { count: 8, len: 1.16, wid: 0.96, baseTilt: 0.52, bloomTilt: 1.22, yOff: -0.25, rBase: 0.28, twist: 0.32 }  // нижние отогнутые лепестки
      ];

      function resizeCanvas() {
        dpr = Math.min(window.devicePixelRatio || 1, 2);
        width = window.innerWidth;
        height = window.innerHeight;

        canvas.width = Math.floor(width * dpr);
        canvas.height = Math.floor(height * dpr);
        canvas.style.width = `${width}px`;
        canvas.style.height = `${height}px`;
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

        const minSide = Math.min(width, height);
        fontSize = Math.max(8.5, Math.min(12.5, minSide * 0.021));
        cellW = fontSize * 0.64;
        cellH = fontSize * 0.98;

        cols = Math.max(24, Math.ceil(width / cellW));
        rows = Math.max(24, Math.ceil(height / cellH));

        const totalCells = cols * rows;
        zBuffer = new Float32Array(totalCells);
        shadeBuffer = new Float32Array(totalCells);
        edgeBuffer = new Uint8Array(totalCells);
        charBuffer = new Array(totalCells).fill("");
        colorBuffer = new Array(totalCells).fill("");
      }

      window.addEventListener("resize", resizeCanvas);
      resizeCanvas();

      /* =====================================================================
       * 3. ВСПОМОГАТЕЛЬНАЯ МАТЕМАТИКА И ПАЛИТРА (КРАСНЫЙ + ИЗУМРУДНЫЙ)
       * ===================================================================== */
      function easeOutCubic(t) {
        const x = Math.max(0, Math.min(1, t));
        return 1 - Math.pow(1 - x, 3);
      }

      function mix(a, b, t) {
        return a + (b - a) * t;
      }

      /**
       * Насыщенный цвет красной розы по интенсивности освещения s [0..1]
       */
      function getRedRoseColor(s, isEdge) {
        if (isEdge) {
          // Тонкий светящийся рубиново-розовый контур по краю лепестка
          return s > 0.45 ? "rgb(255,190,210)" : "rgb(255,85,120)";
        }
        const v = Math.max(0, Math.min(1, s));
        let r, g, b;

        if (v < 0.35) {
          const t = v / 0.35;
          r = mix(58, 165, t);
          g = mix(3, 12, t);
          b = mix(16, 34, t);
        } else if (v < 0.72) {
          const t = (v - 0.35) / 0.37;
          r = mix(165, 244, t);
          g = mix(12, 34, t);
          b = mix(34, 62, t);
        } else {
          const t = (v - 0.72) / 0.28;
          r = mix(244, 255, t);
          g = mix(34, 178, t);
          b = mix(62, 198, t);
        }
        return `rgb(${Math.round(r)},${Math.round(g)},${Math.round(b)})`;
      }

      /**
       * Цвет стебля, чашелистиков и листьев (СТРОГО без зеленого — глубокий рубин / алый)
       */
      function getStemRedColor(s, isEdge) {
        if (isEdge) {
          return "rgb(255,145,175)";
        }
        const v = Math.max(0, Math.min(1, s));
        const r = Math.round(mix(92, 225, v));
        const g = Math.round(mix(8, 38, v));
        const b = Math.round(mix(24, 68, v));
        return `rgb(${r},${g},${b})`;
      }

      /**
       * Проекция 3D-точки с общим вращением и покачиванием бутона
       */
      function projectPoint(x, y, z, cosYaw, sinYaw, cosPitch, sinPitch, cx, cy, scale) {
        const x1 = x * cosYaw - z * sinYaw;
        const z1 = x * sinYaw + z * cosYaw;
        const y2 = y * cosPitch - z1 * sinPitch;
        const z2 = y * sinPitch + z1 * cosPitch;
        const persp = 3.4 / (3.4 - z2);
        return {
          sx: cx + x1 * scale * persp,
          sy: cy - y2 * scale * persp,
          z: z2
        };
      }

      /**
       * Вычисляет 3D-точку на поверхности закрученного чашевидного лепестка розы
       */
      function samplePetal(layer, petalIdx, u, v, bloom, cosYaw, sinYaw, cosPitch, sinPitch) {
        // Золотой угол + спиральное смещение для закрученности бутона
        const goldenAngle = petalIdx * (Math.PI * 2 / layer.count) + layer.rBase * 6.2 + u * layer.twist * (1 - 0.35 * bloom);
        const tilt = mix(layer.baseTilt, layer.bloomTilt, bloom);

        const s = v * 2 - 1; // [-1..1] поперек лепестка
        const arch = Math.pow(Math.sin(u * Math.PI * 0.94), 0.68);
        const halfWidth = layer.wid * arch * 0.58;
        const localX = s * halfWidth;

        // Чашевидный изгиб и отвернутый назад верхний край (характерно для розы)
        const cup = s * s * 0.28 * (1 - 0.32 * bloom);
        const lipCurl = Math.pow(u, 2.35) * (0.22 + 0.42 * bloom) * (1 - 0.25 * s * s);
        const radialDist = layer.rBase + u * layer.len * Math.sin(tilt) + lipCurl * 0.34 - cup * 0.14;
        const yLocal = layer.yOff + u * layer.len * Math.cos(tilt) - cup * 0.22 + (1 - bloom) * 0.12 - lipCurl * 0.24;

        const cosP = Math.cos(goldenAngle);
        const sinP = Math.sin(goldenAngle);

        const x = radialDist * cosP - localX * sinP;
        const z = radialDist * sinP + localX * cosP;
        const y = yLocal;

        const x1 = x * cosYaw - z * sinYaw;
        const z1 = x * sinYaw + z * cosYaw;
        const y2 = y * cosPitch - z1 * sinPitch;
        const z2 = y * sinPitch + z1 * cosPitch;

        const nx0 = cosP * Math.cos(tilt) * 0.72 + s * -sinP * 0.52;
        const ny0 = Math.sin(tilt) * 0.68 + (1 - u) * 0.28;
        const nz0 = sinP * Math.cos(tilt) * 0.72 + s * cosP * 0.52;

        const nx1 = nx0 * cosYaw - nz0 * sinYaw;
        const nz1 = nx0 * sinYaw + nz0 * cosYaw;
        const ny2 = ny0 * cosPitch - nz1 * sinPitch;
        const nz2 = ny0 * sinPitch + nz1 * cosPitch;

        const nLen = Math.hypot(nx1, ny2, nz2) || 1;
        return {
          x: x1, y: y2, z: z2,
          nx: nx1 / nLen, ny: ny2 / nLen, nz: nz2 / nLen
        };
      }

      /**
       * Добавляет точку в Z-буфер
       */
      function putCell(sx, sy, z, ch, color, shade, edgeType) {
        const col = Math.floor(sx / cellW);
        const row = Math.floor(sy / cellH);
        if (col < 0 || col >= cols || row < 0 || row >= rows) return;

        const idx = row * cols + col;
        if (z > zBuffer[idx]) {
          zBuffer[idx] = z;
          charBuffer[idx] = ch;
          colorBuffer[idx] = color;
          shadeBuffer[idx] = shade;
          edgeBuffer[idx] = edgeType;
        }
      }

      /* =====================================================================
       * 4. СИСТЕМА ЧАСТИЦ И МОРФИНГ В «ЛЮБЛЮ ТЕБЯ ❤️»
       * ===================================================================== */
      let particles = [];
      let isDissolving = false;
      let cycleTime = 0;

      const BLOOM_END = 9.5;      // Конец цветения и паузы перед разбиванием
      const SHATTER_DUR = 1.6;    // Длительность разлета частиц
      const MORPH_DUR = 3.0;      // Сборка в текст «люблю тебя ❤️»
      const HOLD_DUR = 4.2;       // Удержание готовой надписи
      const FADE_DUR = 1.4;       // Плавное затухание перед новым циклом
      const CYCLE_TOTAL = BLOOM_END + SHATTER_DUR + MORPH_DUR + HOLD_DUR + FADE_DUR;

      /**
       * Генерирует целевые координаты (x, y) для надписи «люблю тебя» и сердца справа/снизу
       */
      function buildTargetPoints() {
        const off = document.createElement("canvas");
        const octx = off.getContext("2d");
        const ow = Math.min(900, Math.max(360, Math.floor(width)));
        const oh = Math.min(420, Math.max(220, Math.floor(height * 0.42)));
        off.width = ow;
        off.height = oh;

        octx.clearRect(0, 0, ow, oh);
        octx.fillStyle = "#ffffff";
        octx.textAlign = "center";
        octx.textBaseline = "middle";

        // Подбираем размер шрифта под ширину экрана
        const isNarrow = width < 520;
        const textSize = Math.floor(Math.min(ow * (isNarrow ? 0.145 : 0.105), 78));
        octx.font = `800 ${textSize}px -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`;

        const textY = isNarrow ? oh * 0.36 : oh * 0.42;
        octx.fillText("люблю тебя", ow * 0.5, textY);

        // Рисуем четкое симметричное сердце под надписью
        const hx = ow * 0.5;
        const hy = isNarrow ? oh * 0.68 : oh * 0.72;
        const hs = textSize * 0.68;

        octx.beginPath();
        octx.moveTo(hx, hy + hs * 0.55);
        octx.bezierCurveTo(hx - hs * 0.95, hy - hs * 0.05, hx - hs * 0.95, hy - hs * 0.78, hx, hy - hs * 0.25);
        octx.bezierCurveTo(hx + hs * 0.95, hy - hs * 0.78, hx + hs * 0.95, hy - hs * 0.05, hx, hy + hs * 0.55);
        octx.closePath();
        octx.fill();

        const img = octx.getImageData(0, 0, ow, oh).data;
        const step = Math.max(3, Math.floor(textSize / 13));
        const pts = [];

        const centerOffsetY = codeCard.classList.contains("minimized") ? -height * 0.04 : -height * 0.12;
        const originX = (width - ow) * 0.5;
        const originY = (height - oh) * 0.5 + centerOffsetY;

        for (let y = 0; y < oh; y += step) {
          for (let x = 0; x < ow; x += step) {
            const alpha = img[(y * ow + x) * 4 + 3];
            if (alpha > 140) {
              const isHeart = y > oh * 0.53;
              pts.push({
                x: originX + x,
                y: originY + y,
                isHeart
              });
            }
          }
        }

        // Перемешиваем, чтобы буквы летели естественно со всех сторон розы
        for (let i = pts.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          const tmp = pts[i];
          pts[i] = pts[j];
          pts[j] = tmp;
        }
        return pts;
      }

      function spawnParticlesFromBuffer() {
        const source = [];
        for (let row = 0; row < rows; row++) {
          for (let col = 0; col < cols; col++) {
            const idx = row * cols + col;
            const ch = charBuffer[idx];
            if (!ch) continue;
            source.push({
              x: col * cellW + cellW * 0.5,
              y: row * cellH + cellH * 0.5,
              char: ch,
              color: colorBuffer[idx]
            });
          }
        }

        const targets = buildTargetPoints();
        particles = [];

        // Создаем ровно столько частиц, чтобы четко сложить фразу и сердце
        const count = Math.max(targets.length, Math.min(source.length, targets.length + 60));

        for (let i = 0; i < count; i++) {
          const src = source[i % Math.max(1, source.length)] || {
            x: width * 0.5,
            y: height * 0.4,
            char: PHRASE_CHARS[i % PHRASE_CHARS.length],
            color: "rgb(255,60,100)"
          };
          const dst = i < targets.length ? targets[i] : null;
          const angle = Math.random() * Math.PI * 2;
          const speed = 70 + Math.random() * 165;

          particles.push({
            x: src.x,
            y: src.y,
            sx: src.x,
            sy: src.y,
            vx: Math.cos(angle) * speed,
            vy: Math.sin(angle) * speed - 20,
            tx: dst ? dst.x : src.x + Math.cos(angle) * 260,
            ty: dst ? dst.y : src.y - 180 - Math.random() * 120,
            isTarget: Boolean(dst),
            isHeart: dst ? dst.isHeart : false,
            char: dst ? (dst.isHeart ? "❤" : (src.char === "·" ? PHRASE_CHARS[i % (PHRASE_CHARS.length - 1)] : src.char)) : src.char,
            color: dst
              ? (dst.isHeart ? "rgb(255,48,92)" : (Math.random() > 0.35 ? "rgb(255,105,145)" : "rgb(255,220,232)"))
              : "rgb(255,65,105)",
            phase: Math.random() * Math.PI * 2,
            swirl: (Math.random() - 0.5) * 90
          });
        }
      }

      function restartAnimation() {
        cycleTime = 0;
        isDissolving = false;
        particles = [];
        hintBadge.classList.remove("visible");
      }

      canvas.addEventListener("click", restartAnimation);

      /* =====================================================================
       * 5. ГЛАВНЫЙ ЦИКЛ ОТРИСОВКИ (60 FPS)
       * ===================================================================== */
      let lastTime = performance.now();

      function render(now) {
        const dt = Math.min(0.05, (now - lastTime) / 1000);
        lastTime = now;

        if (!isPaused) {
          cycleTime += dt;
          if (!codeCard.classList.contains("minimized")) {
            const singleHeight = codeScroll.scrollHeight / 2;
            scrollOffset = (scrollOffset + dt * 19) % Math.max(1, singleHeight);
            codeScroll.style.transform = `translateY(-${scrollOffset}px)`;
          }
        }

        if (cycleTime >= BLOOM_END && !isDissolving) {
          isDissolving = true;
          spawnParticlesFromBuffer();
          hintBadge.classList.add("visible");
        }

        if (cycleTime >= CYCLE_TOTAL) {
          restartAnimation();
        }

        // Чистый черный фон
        ctx.fillStyle = "#000000";
        ctx.fillRect(0, 0, width, height);

        ctx.font = `600 ${fontSize}px ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`;
        ctx.textAlign = "center";
        ctx.textBaseline = "middle";

        if (!isDissolving) {
          zBuffer.fill(-999);
          charBuffer.fill("");
          colorBuffer.fill("");
          shadeBuffer.fill(0);
          edgeBuffer.fill(0);

          const bloom = easeOutCubic((cycleTime - 0.15) / 4.2);
          const grow = easeOutCubic(cycleTime / 2.6);
          const sway = Math.sin(cycleTime * 0.9) * 0.06;
          const yaw = cycleTime * 0.36 + sway;
          const pitch = 0.56 + Math.sin(cycleTime * 0.55) * 0.06;

          const cosYaw = Math.cos(yaw);
          const sinYaw = Math.sin(yaw);
          const cosPitch = Math.cos(pitch);
          const sinPitch = Math.sin(pitch);

          // Центр композиции: чуть выше, чтобы под бутоном красиво поместился стебель и листья
          const centerOffsetY = codeCard.classList.contains("minimized") ? -height * 0.06 : -height * 0.16;
          const cx = width * 0.5;
          const cy = height * 0.5 + centerOffsetY;
          const scale = Math.min(width, height) * 0.215;

          const lx = -0.38, ly = -0.62, lz = 0.68;

          // Массивы для отрисовки тонкого светящегося контура лепестков и листьев
          const petalOutlines = [];
          const leafOutlines = [];

          // --- 1. СТЕБЕЛЬ С ШИПАМИ ---
          const stemSteps = 52;
          const stemLen = 1.95 * grow;
          const stemPoints = [];
          for (let i = 0; i <= stemSteps; i++) {
            const t = i / stemSteps;
            const y = -0.22 - t * stemLen;
            const x = Math.sin(t * Math.PI * 0.92) * 0.18 + sway * t * 0.8;
            const z = Math.cos(t * Math.PI * 0.5) * 0.05;
            const p = projectPoint(x, y, z, cosYaw, sinYaw, cosPitch, sinPitch, cx, cy, scale);
            stemPoints.push(p);

            const thick = mix(0.055, 0.032, t);
            for (let k = -1; k <= 1; k++) {
              const shade = 0.55 + (1 - Math.abs(k)) * 0.4;
              const ch = k === 0 ? "│" : "·";
              putCell(p.sx + k * cellW * 0.6, p.sy, p.z - 0.05, ch, getStemRedColor(shade, false), shade, 2);
            }

            // Маленькие шипы по бокам стебля (темно-рубиновые)
            if (grow > 0.55 && (i === 16 || i === 30 || i === 42)) {
              const dir = i === 30 ? -1 : 1;
              const tx = x + dir * 0.11;
              const ty = y + 0.03;
              const tp = projectPoint(tx, ty, z, cosYaw, sinYaw, cosPitch, sinPitch, cx, cy, scale);
              putCell(tp.sx, tp.sy, tp.z, dir > 0 ? "▸" : "◂", "rgb(255,95,130)", 0.9, 2);
            }
          }

          // --- 2. ЧАШЕЛИСТИКИ (рубиновая чашечка под бутоном) ---
          const sepalCount = 5;
          for (let si = 0; si < sepalCount; si++) {
            const ang = (si * Math.PI * 2) / sepalCount + 0.25;
            const cp = Math.cos(ang);
            const sp = Math.sin(ang);
            const outlinePts = [];

            for (let iu = 0; iu <= 12; iu++) {
              const u = iu / 12;
              const r = 0.16 + u * 0.42 * grow;
              const y = -0.22 - u * 0.24 + Math.sin(u * Math.PI) * 0.08;
              const x = r * cp;
              const z = r * sp;
              const p = projectPoint(x, y, z, cosYaw, sinYaw, cosPitch, sinPitch, cx, cy, scale);
              outlinePts.push(p);

              const w = Math.sin(u * Math.PI) * 0.09;
              for (let s = -1; s <= 1; s++) {
                const wx = x - sp * s * w;
                const wz = z + cp * s * w;
                const wp = projectPoint(wx, y, wz, cosYaw, sinYaw, cosPitch, sinPitch, cx, cy, scale);
                putCell(wp.sx, wp.sy, wp.z - 0.02, "∙", getStemRedColor(0.6 + (1 - Math.abs(s)) * 0.3, s !== 0), 0.75, 2);
              }
            }
            leafOutlines.push(outlinePts);
          }

          // --- 3. ЗУБЧАТЫЕ ЛИСТОЧКИ ПО БОКАМ СТЕБЛЯ (в красной палитре) ---
          if (grow > 0.35) {
            const leafConfigs = [
              { t: 0.42, dir: -1, len: 0.78, wid: 0.34, pitchAng: 0.35 },
              { t: 0.64, dir: 1,  len: 0.68, wid: 0.30, pitchAng: 0.22 }
            ];

            for (const lf of leafConfigs) {
              const lfGrow = easeOutCubic((grow - 0.3) / 0.7);
              const baseY = -0.22 - lf.t * stemLen;
              const baseX = Math.sin(lf.t * Math.PI * 0.92) * 0.18 + sway * lf.t * 0.8;
              const baseZ = 0.03;

              const leftEdge = [];
              const rightEdge = [];

              for (let iu = 0; iu <= 14; iu++) {
                const u = iu / 14;
                const dist = u * lf.len * lfGrow;
                // Легкая зубчатость края листа
                const serration = 1 + Math.sin(u * Math.PI * 7) * 0.09;
                const halfW = lf.wid * Math.sin(u * Math.PI) * 0.55 * serration * lfGrow;
                const dropY = -Math.pow(u, 1.6) * 0.18 + Math.sin(u * Math.PI) * 0.08;

                for (let iv = 0; iv <= 8; iv++) {
                  const v = iv / 8;
                  const s = v * 2 - 1;
                  const lx0 = baseX + lf.dir * dist;
                  const ly0 = baseY + dropY + Math.cos(lf.pitchAng) * s * halfW * 0.25;
                  const lz0 = baseZ + s * halfW;

                  const lp = projectPoint(lx0, ly0, lz0, cosYaw, sinYaw, cosPitch, sinPitch, cx, cy, scale);
                  if (iv === 0) leftEdge.push(lp);
                  if (iv === 8) rightEdge.push(lp);

                  const isEdge = iv === 0 || iv === 8;
                  const shade = 0.45 + 0.5 * (1 - Math.abs(s) * 0.5);
                  const ch = iv === 4 ? "—" : (isEdge ? "•" : "·");
                  putCell(lp.sx, lp.sy, lp.z, ch, getStemRedColor(shade, isEdge), shade, 2);
                }
              }
              leafOutlines.push([...leftEdge, ...rightEdge.reverse()]);
            }
          }

          // --- 4. МНОГОСЛОЙНЫЙ СПИРАЛЬНЫЙ БУТОН РОЗЫ ---
          const uSteps = 22;
          const vSteps = 18;

          for (let li = 0; li < LAYERS.length; li++) {
            const layer = LAYERS[li];
            for (let pi = 0; pi < layer.count; pi++) {
              const rimPts = [];

              for (let iu = 0; iu <= uSteps; iu++) {
                const u = iu / uSteps;
                for (let iv = 0; iv <= vSteps; iv++) {
                  const v = iv / vSteps;
                  const pt = samplePetal(layer, pi, u, v, bloom, cosYaw, sinYaw, cosPitch, sinPitch);
                  const persp = 3.4 / (3.4 - pt.z);
                  const sx = cx + pt.x * scale * persp;
                  const sy = cy - pt.y * scale * persp;

                  // Собираем верхнюю кромку лепестка для тонкого светящегося очертания
                  if (iu === uSteps) {
                    rimPts.push({ sx, sy, z: pt.z });
                  }

                  const diff = Math.max(0, pt.nx * lx + pt.ny * ly + pt.nz * lz);
                  const rim = Math.pow(1 - Math.abs(pt.nz), 2.5) * 0.54;
                  const innerAO = mix(0.62, 1.12, u);
                  const shade = Math.min(1, (0.14 + 0.78 * diff + rim) * innerAO);

                  const isEdge = iu === uSteps || iv === 0 || iv === vSteps;
                  const col = Math.floor(sx / cellW);
                  const row = Math.floor(sy / cellH);
                  const charIdx = Math.abs(col + row * 3) % PHRASE_CHARS.length;
                  const rawCh = PHRASE_CHARS[charIdx];
                  const ch = rawCh === " " ? "·" : rawCh;

                  putCell(sx, sy, pt.z, ch, getRedRoseColor(shade, isEdge), shade, isEdge ? 1 : 0);
                }
              }
              petalOutlines.push(rimPts);
            }
          }

          // --- 5. ОТРИСОВКА ТОНКОГО ОЧЕРТАНИЯ (OUTLINE) ЛЕПЕСТКОВ И ЛИСТЬЕВ ---
          ctx.save();
          ctx.lineCap = "round";
          ctx.lineJoin = "round";

          // Тонкий рубиновый контур листьев и чашелистиков (без зеленого)
          ctx.strokeStyle = "rgba(255, 78, 118, 0.36)";
          ctx.lineWidth = 1.1;
          ctx.shadowColor = "rgba(255, 45, 95, 0.48)";
          ctx.shadowBlur = 5;
          for (const poly of leafOutlines) {
            if (poly.length < 2) continue;
            ctx.beginPath();
            ctx.moveTo(poly[0].sx, poly[0].sy);
            for (let i = 1; i < poly.length; i++) ctx.lineTo(poly[i].sx, poly[i].sy);
            ctx.stroke();
          }

          // Тонкий рубиново-розовый контур по верхним краям лепестков
          ctx.strokeStyle = "rgba(255, 110, 148, 0.48)";
          ctx.lineWidth = 1.25;
          ctx.shadowColor = "rgba(255, 50, 100, 0.65)";
          ctx.shadowBlur = 7;
          for (const poly of petalOutlines) {
            if (poly.length < 2) continue;
            ctx.beginPath();
            ctx.moveTo(poly[0].sx, poly[0].sy);
            for (let i = 1; i < poly.length; i++) ctx.lineTo(poly[i].sx, poly[i].sy);
            ctx.stroke();
          }
          ctx.restore();

          // --- 6. ОТРИСОВКА СИМВОЛОВ ИЗ Z-БУФЕРА ---
          for (let row = 0; row < rows; row++) {
            const py = row * cellH + cellH * 0.5;
            for (let col = 0; col < cols; col++) {
              const idx = row * cols + col;
              const ch = charBuffer[idx];
              if (!ch) continue;

              const px = col * cellW + cellW * 0.5;
              const shade = shadeBuffer[idx];
              const edgeType = edgeBuffer[idx];

              ctx.fillStyle = colorBuffer[idx];
              if (edgeType === 2) {
                ctx.shadowColor = "rgba(255, 45, 95, 0.55)";
                ctx.shadowBlur = 5;
              } else if (edgeType === 1 || shade > 0.64) {
                ctx.shadowColor = "rgba(255, 65, 115, 0.8)";
                ctx.shadowBlur = 9;
              } else {
                ctx.shadowColor = "rgba(200, 15, 50, 0.35)";
                ctx.shadowBlur = 4;
              }

              ctx.fillText(ch, px, py);
            }
          }

          // Мягкое свечение в глубине бутона
          ctx.shadowBlur = 0;
          const glowGrad = ctx.createRadialGradient(cx, cy, 4, cx, cy, scale * 1.45);
          glowGrad.addColorStop(0, "rgba(255, 38, 82, 0.16)");
          glowGrad.addColorStop(0.55, "rgba(180, 10, 45, 0.05)");
          glowGrad.addColorStop(1, "rgba(0, 0, 0, 0)");
          ctx.fillStyle = glowGrad;
          ctx.fillRect(0, 0, width, height);

        } else {
          // ФАЗА РАЗБИВАНИЯ И МОРФИНГА В «ЛЮБЛЮ ТЕБЯ ❤️»
          const elapsed = cycleTime - BLOOM_END;
          const tMorphStart = SHATTER_DUR;
          const tHoldStart = SHATTER_DUR + MORPH_DUR;
          const tFadeStart = tHoldStart + HOLD_DUR;

          // Коэффициент сборки (0 -> 1) и коэффициент затухания (1 -> 0)
          const morphProgress = elapsed > tMorphStart ? easeOutCubic((elapsed - tMorphStart) / MORPH_DUR) : 0;
          const fadeAlpha = elapsed > tFadeStart ? Math.max(0, 1 - (elapsed - tFadeStart) / FADE_DUR) : 1;
          const heartPulse = 1 + Math.sin(elapsed * 5.2) * 0.035;

          const morphFont = Math.max(8, fontSize * 0.92);
          ctx.font = `700 ${morphFont}px ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`;

          for (let i = 0; i < particles.length; i++) {
            const p = particles[i];

            if (elapsed < tMorphStart) {
              // Фаза 1: взрывной разлет тех же букв розы
              if (!isPaused) {
                p.x += p.vx * dt;
                p.y += p.vy * dt;
                p.vx *= 0.96;
                p.vy *= 0.96;
              }
            } else if (p.isTarget) {
              // Фаза 2: плавная сборка букв в надпись «люблю тебя ❤️»
              if (!isPaused) {
                const lerpRate = Math.min(1, dt * (2.6 + morphProgress * 6.5));
                const swirlAmp = (1 - morphProgress) * p.swirl;
                const tx = p.tx + Math.sin(elapsed * 2.5 + p.phase) * swirlAmp;
                const ty = p.ty + Math.cos(elapsed * 2.5 + p.phase) * swirlAmp * 0.45;
                p.x += (tx - p.x) * lerpRate;
                p.y += (ty - p.y) * lerpRate;
              }
            } else {
              // Лишние искры мягко улетают вверх и гаснут
              if (!isPaused) {
                p.y -= 42 * dt;
                p.x += Math.sin(elapsed * 2 + p.phase) * 16 * dt;
              }
            }

            let alpha = fadeAlpha;
            if (!p.isTarget && elapsed >= tMorphStart) {
              alpha *= Math.max(0, 1 - (elapsed - tMorphStart) / 1.4);
            }
            if (alpha <= 0.01) continue;

            // Легкое дыхание и пульсация сердца в собранном состоянии
            let drawX = p.x;
            let drawY = p.y;
            if (p.isTarget && elapsed >= tHoldStart) {
              const shimmer = Math.sin(elapsed * 3.4 + p.phase) * 1.1;
              drawY += shimmer;
              if (p.isHeart) {
                const hx = width * 0.5;
                const hy = height * 0.5 + (codeCard.classList.contains("minimized") ? -height * 0.04 : -height * 0.12) + 46;
                drawX = hx + (p.x - hx) * heartPulse;
                drawY = hy + (p.y - hy) * heartPulse;
              }
            }

            ctx.save();
            ctx.globalAlpha = alpha;
            ctx.fillStyle = p.color;
            ctx.shadowColor = p.isHeart ? "rgba(255, 30, 75, 0.95)" : "rgba(255, 80, 130, 0.85)";
            ctx.shadowBlur = p.isHeart ? 12 : 8;
            ctx.fillText(p.char, drawX, drawY);
            ctx.restore();
          }
        }

        requestAnimationFrame(render);
      }

      requestAnimationFrame(render);
    })();
  </script>
</body>
</html>
