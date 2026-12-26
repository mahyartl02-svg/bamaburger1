```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>آزمایشگاه نورون — جشنواره نوجوان خوارزمی</title>
  <style>
    :root {
      color-scheme: dark;
      --bg: #000000;
      --panel: #05080d;
      --panel-2: #070c14;
      --border: rgba(0, 212, 255, 0.24);
      --cyan: #00d4ff;
      --cyan-soft: rgba(0, 212, 255, 0.14);
      --sky: #7dd3fc;
      --gold: #f5b942;
      --gold-soft: rgba(245, 185, 66, 0.18);
      --text: #eaf6ff;
      --muted: #8fa9c2;
      --ok: #22c55e;
      --warn: #f59e0b;
    }

    *, *::before, *::after { box-sizing: border-box; }

    html, body {
      margin: 0;
      padding: 0;
      background-color: #000000;
      color: var(--text);
      font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, Tahoma, Arial, sans-serif;
      line-height: 1.65;
      overflow-x: hidden;
      max-width: 100%;
      min-height: 100vh;
    }

    /* Sticky Mobile-First Header */
    header.sticky-header {
      position: sticky;
      top: 0;
      z-index: 40;
      background: #000000;
      border-bottom: 1px solid var(--border);
      padding: 12px 16px;
    }

    .wrap {
      max-width: 1200px;
      margin: 0 auto;
    }

    .header-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 10px;
    }

    .brand-row {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      min-width: 0;
      flex: 1 1 540px;
    }

    .brand-mark {
      width: 44px;
      height: 44px;
      border-radius: 14px;
      background: #070d16;
      border: 1px solid rgba(0, 212, 255, 0.45);
      display: grid;
      place-items: center;
      flex-shrink: 0;
    }

    .badge {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      font-weight: 700;
      padding: 3px 10px;
      border-radius: 999px;
      background: var(--cyan-soft);
      border: 1px solid var(--border);
      color: var(--sky);
    }

    h1 {
      margin: 4px 0 2px;
      font-size: clamp(1rem, 2.4vw, 1.48rem);
      font-weight: 900;
      color: #ffffff;
      line-height: 1.35;
    }

    .meta {
      font-size: 12px;
      color: var(--muted);
    }

    .status-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 7px 13px;
      border-radius: 12px;
      font-size: 12px;
      font-weight: 800;
      border: 1px solid var(--border);
      background: var(--panel-2);
      color: var(--sky);
      flex-shrink: 0;
    }
    .status-pill .dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: var(--warn);
    }
    .status-pill.live {
      border-color: rgba(0, 212, 255, 0.65);
      background: rgba(0, 212, 255, 0.14);
    }
    .status-pill.live .dot {
      background: var(--ok);
      box-shadow: 0 0 10px var(--ok);
    }

    .tabs {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
    }
    @media (min-width: 780px) {
      .tabs { grid-template-columns: repeat(4, minmax(0, 1fr)); }
    }

    .tab-btn {
      background: var(--panel);
      color: #cbd5e1;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 10px 12px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.2s ease;
    }
    .tab-btn:hover { border-color: var(--cyan); color: #ffffff; }
    .tab-btn[aria-selected="true"] {
      background: linear-gradient(135deg, #0284c7, var(--cyan));
      color: #041019;
      border-color: transparent;
      font-weight: 900;
    }

    main { padding: 18px 16px 56px; }

    .panel {
      background: #05080d;
      border: 1px solid var(--border);
      border-radius: 22px;
      padding: 18px;
      margin-bottom: 16px;
      box-shadow: 0 18px 42px rgba(0, 0, 0, 0.75);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: 14px;
      margin-top: 14px;
      padding-top: 14px;
      border-top: 1px solid rgba(0, 212, 255, 0.14);
    }
    @media (min-width: 640px) {
      .hero-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }
    @media (min-width: 1024px) {
      .hero-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }
    }

    .meta-box {
      background: #05080d;
      border: 1px solid rgba(0, 212, 255, 0.2);
      border-radius: 14px;
      padding: 10px 14px;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }
    .meta-box span { font-size: 11px; color: var(--sky); font-weight: 700; }
    .meta-box input, .meta-box select {
      background: transparent;
      border: none;
      color: #ffffff;
      font-size: 13px;
      font-weight: 700;
      width: 100%;
      outline: none;
    }
    .meta-box select option { background: #09101a; color: #eaf6ff; }

    .sim-layout {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: 16px;
      align-items: start;
    }
    @media (min-width: 1024px) {
      .sim-layout { grid-template-columns: minmax(0, 1.45fr) minmax(0, 1fr); }
    }

    .controls-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      margin-bottom: 10px;
    }

    button.ctrl {
      background: var(--panel-2);
      color: #dbeafe;
      border: 1px solid var(--border);
      border-radius: 11px;
      padding: 8px 12px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.16s ease;
    }
    button.ctrl:hover { border-color: var(--cyan); color: #ffffff; }
    button.ctrl.primary, button.ctrl[aria-pressed="true"] {
      background: var(--cyan-soft);
      border-color: var(--cyan);
      color: var(--sky);
    }
    button.ctrl.gold {
      background: var(--gold-soft);
      border-color: rgba(245, 185, 66, 0.55);
      color: #fde68a;
    }

    .canvas-frame {
      position: relative;
      width: 100%;
      border-radius: 18px;
      overflow: hidden;
      border: 1px solid rgba(0, 212, 255, 0.28);
      background: #000000;
    }

    #neuron-3d-canvas {
      display: block;
      width: 100%;
      height: 450px;
      min-height: 360px;
      touch-action: none;
      cursor: grab;
      background: #000000;
    }
    #neuron-3d-canvas:active { cursor: grabbing; }

    .strip {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      padding: 10px 12px;
      background: #05080d;
      border-top: 1px solid rgba(0, 212, 255, 0.16);
      font-size: 11px;
    }
    .strip-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 6px;
    }

    .telemetry {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      padding: 7px 14px;
      background: #04080e;
      border-top: 1px solid rgba(0, 212, 255, 0.1);
      font-size: 11px;
      color: var(--sky);
    }

    .ltr-code {
      direction: ltr;
      unicode-bidi: isolate;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    .formula-box {
      margin-top: 12px;
      background: #05080d;
      border: 1px solid rgba(0, 212, 255, 0.24);
      border-radius: 16px;
      padding: 14px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .slider-card {
      background: #05080d;
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 16px;
      padding: 14px;
      margin-bottom: 12px;
    }

    .slider-row { margin-bottom: 10px; }
    .slider-row:last-child { margin-bottom: 0; }
    .slider-head {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      margin-bottom: 5px;
    }

    input[type="range"].lab-slider {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 7px;
      border-radius: 999px;
      background: #172840;
      cursor: pointer;
    }
    input[type="range"].lab-slider::-webkit-slider-thumb {
      -webkit-appearance: none;
      width: 19px;
      height: 19px;
      border-radius: 50%;
      background: var(--cyan);
      border: 3px solid var(--bg);
      box-shadow: 0 0 10px rgba(0, 212, 255, 0.8);
    }

    .grid-2 {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: 12px;
    }
    @media (min-width: 760px) {
      .grid-2 { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    }

    .grid-3 {
      display: grid;
      grid-template-columns: minmax(0, 1fr);
      gap: 12px;
    }
    @media (min-width: 760px) {
      .grid-3 { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    }

    .metric-box {
      background: #05080d;
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px;
    }
    .metric-val { font-size: 24px; font-weight: 900; color: var(--cyan); margin-top: 4px; }

    details.wiki-card {
      background: #05080d;
      border: 1px solid rgba(0, 212, 255, 0.22);
      border-radius: 16px;
      padding: 16px;
    }
    details.wiki-card summary {
      cursor: pointer;
      font-weight: 800;
      color: var(--cyan);
      margin-bottom: 8px;
    }
    details.wiki-card code {
      display: block;
      background: var(--panel-2);
      border-radius: 10px;
      padding: 8px 10px;
      font-size: 12px;
      color: var(--sky);
      margin: 8px 0 10px;
    }

    .hidden { display: none !important; }

    #self-verify-bar {
      margin-top: 12px;
      padding: 10px 14px;
      border-radius: 14px;
      background: #05080d;
      border: 1px solid rgba(34, 197, 94, 0.32);
      font-size: 12px;
      color: #bbf7d0;
    }

    @media print {
      header.sticky-header, .no-print { display: none !important; }
      body, .panel, details.wiki-card, .metric-box {
        background: #ffffff !important;
        color: #0f172a !important;
        border-color: #cbd5e1 !important;
        box-shadow: none !important;
      }
    }
  </style>
</head>
<body>
  <header class="sticky-header">
    <div class="wrap">
      <div class="header-top">
        <div class="brand-row">
          <div class="brand-mark" aria-hidden="true">
            <svg width="28" height="28" viewBox="0 0 32 32" fill="none">
              <path d="M11 7C7.5 10.5 7 18.5 11.5 24C12.5 20.5 13 16 15.5 14C13.5 11.5 12.5 9.5 11 7Z" fill="#00d4ff"/>
              <path d="M21 7C24.5 10.5 25 18.5 20.5 24C19.5 20.5 19 16 16.5 14C18.5 11.5 19.5 9.5 21 7Z" fill="#7dd3fc"/>
              <circle cx="16" cy="24" r="2.4" fill="#f5b942"/>
            </svg>
          </div>
          <div style="min-width:0;flex:1;">
            <span class="badge">جشنواره نوجوان خوارزمی • مرحله منطقه‌ای / گزینش</span>
            <h1>آزمایشگاه نورون — نورون چیست؟ چه کار می‌کند؟ و ارتباط آن با دنیا</h1>
            <div class="meta">پژوهشگران: مهیار طالع‌زاری و شایان شیخ‌حسنی | گروه و مدرسه: جابر ابن حیان | مناسب آپلود مستقیم در htdocs (adit-ai.page.gd)</div>
          </div>
        </div>

        <div id="sim-status-pill" class="status-pill live" aria-live="polite">
          <span class="dot"></span>
          <span id="sim-status-text">فعال (در حال شلیک)</span>
        </div>
      </div>

      <nav class="tabs" role="tablist" aria-label="بخش‌های پروژه خوارزمی">
        <button type="button" role="tab" aria-selected="true" data-tab="sim" class="tab-btn">۱. شبیه‌ساز زنده</button>
        <button type="button" role="tab" aria-selected="false" data-tab="noise" class="tab-btn">۲. آزمایشگاه خطا و نویز</button>
        <button type="button" role="tab" aria-selected="false" data-tab="wiki" class="tab-btn">۳. دانشنامه نورون</button>
        <button type="button" role="tab" aria-selected="false" data-tab="ai" class="tab-btn">۴. مقایسه علمی و AI</button>
      </nav>
    </div>
  </header>

  <main class="wrap">
    <!-- Metadata Strip -->
    <section class="panel">
      <div style="display:flex;flex-wrap:wrap;justify-content:space-between;gap:12px;align-items:center;">
        <div>
          <strong style="font-size:16px;color:#fff;">پژوهش تعاملی عملکرد نورون، هدایت جهشی، مقاومت در برابر نویز و مقایسه با هوش مصنوعی</strong>
          <div class="meta">بدون وابستگی خارجی • خودتعمیرشونده • آماده ارائه به داوران</div>
        </div>
        <div class="ltr-code" style="font-size:12px;color:var(--gold);">86B Neurons • ~20W Brain • Volumetric 3D</div>
      </div>

      <div class="hero-grid">
        <label class="meta-box">
          <span>دانش‌آموزان</span>
          <input type="text" value="مهیار طالع‌زاری و شایان شیخ‌حسنی" />
        </label>
        <label class="meta-box">
          <span>گروه پژوهشی</span>
          <input type="text" value="جابر ابن حیان" />
        </label>
        <label class="meta-box">
          <span>مدرسه</span>
          <input type="text" value="جابر ابن حیان" />
        </label>
        <label class="meta-box">
          <span>گزینش</span>
          <select>
            <option value="مرحله منطقه‌ای / گزینش" selected>مرحله منطقه‌ای / گزینش</option>
            <option value="منتخب آموزشگاه">منتخب آموزشگاه</option>
            <option value="مرحله استانی">مرحله استانی</option>
          </select>
        </label>
      </div>
    </section>

    <!-- TAB 1: Live Volumetric 3D Simulator -->
    <section id="panel-sim" class="tab-panel sim-layout">
      <div class="panel">
        <div class="controls-row no-print">
          <button type="button" id="btn-toggle-run" class="ctrl primary">توقف / روشن</button>
          <button type="button" id="btn-spike" class="ctrl gold">شلیک پالس 3D</button>
          <button type="button" id="btn-reset-cam" class="ctrl">ریست زاویه</button>
          <button type="button" id="btn-far" class="ctrl">نمای دور / کامل</button>
          <button type="button" id="btn-zoom-out" class="ctrl">دورتر (−)</button>
          <button type="button" id="btn-zoom-in" class="ctrl">نزدیک‌تر (+)</button>
        </div>

        <div class="canvas-frame">
          <canvas id="neuron-3d-canvas" width="800" height="450"></canvas>

          <div class="strip no-print">
            <div class="strip-group">
              <button type="button" data-preset="overview" aria-pressed="true" class="ctrl cam-preset">نمای کلی</button>
              <button type="button" data-preset="soma" aria-pressed="false" class="ctrl cam-preset">سوما و هسته</button>
              <button type="button" data-preset="saltatory" aria-pressed="false" class="ctrl cam-preset">هدایت جهشی</button>
              <button type="button" data-preset="synapse" aria-pressed="false" class="ctrl cam-preset">سیناپس</button>
            </div>
            <div class="strip-group">
              <button type="button" data-mode="standard" aria-pressed="true" class="ctrl view-mode">عادی</button>
              <button type="button" data-mode="xray" aria-pressed="false" class="ctrl view-mode">پرتو ایکس</button>
              <button type="button" data-mode="heatmap" aria-pressed="false" class="ctrl view-mode">نقشه پتانسیل</button>
              <span id="zoom-badge" class="ltr-code" style="padding:4px 8px;border-radius:8px;background:#0d1828;color:var(--sky);">0.72x</span>
            </div>
          </div>

          <div class="telemetry ltr-code">
            <span id="cam-readout">Yaw: 14° | Pitch: 8° | Zoom: 0.72x | Vm: -65.0 mV</span>
            <span id="picked-readout" style="color:#fde68a;">Soma (Nucleus &amp; Hillock)</span>
          </div>
        </div>

        <div class="controls-row no-print" style="margin-top:12px;">
          <button type="button" data-scenario="calm" class="ctrl scenario-btn">سناریو: محیط آرام</button>
          <button type="button" data-scenario="danger" class="ctrl gold scenario-btn">سناریو: خطر / شلیک</button>
          <button type="button" data-scenario="inhibitory" class="ctrl scenario-btn">سناریو: مهار سیناپسی</button>
        </div>

        <div class="formula-box">
          <div style="min-width:0;flex:1;">
            <div style="font-size:12px;color:var(--sky);font-weight:700;">جمع وزنی و آستانه شلیک</div>
            <code id="sim-formula" class="ltr-code" style="font-size:12px;color:#e2e8f0;word-break:break-all;">z = (0.20*0.60 + 0.10*0.50 + 0.30*0.70) + (-1.10) = -0.72</code>
          </div>
          <div class="ltr-code" style="display:flex;gap:18px;align-items:center;">
            <div><div class="meta">z (sum)</div><strong id="sim-z-val" style="font-size:22px;color:var(--cyan);">-0.72</strong></div>
            <div><div class="meta">output</div><strong id="sim-y-val" style="font-size:22px;color:var(--gold);">0</strong></div>
          </div>
        </div>
      </div>

      <div class="panel">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;">
          <strong style="font-size:16px;color:#fff;">کنترل ورودی‌ها، وزن‌ها و نویز</strong>
          <button type="button" id="btn-sim-reset" class="ctrl no-print">بازنشانی</button>
        </div>

        <div class="slider-card">
          <div class="meta" style="color:var(--sky);font-weight:700;margin-bottom:8px;">ورودی‌های حسی (x₁, x₂, x₃)</div>
          <div class="slider-row"><div class="slider-head"><span>نور (x₁)</span><span id="v-x1" class="ltr-code">0.20</span></div><input id="s-x1" type="range" min="0" max="1" step="0.01" value="0.20" class="lab-slider" /></div>
          <div class="slider-row"><div class="slider-head"><span>صدا (x₂)</span><span id="v-x2" class="ltr-code">0.10</span></div><input id="s-x2" type="range" min="0" max="1" step="0.01" value="0.10" class="lab-slider" /></div>
          <div class="slider-row"><div class="slider-head"><span>دما (x₃)</span><span id="v-x3" class="ltr-code">0.30</span></div><input id="s-x3" type="range" min="0" max="1" step="0.01" value="0.30" class="lab-slider" /></div>
        </div>

        <div class="slider-card">
          <div class="meta" style="color:var(--sky);font-weight:700;margin-bottom:8px;">وزن سیناپس‌ها (w₁, w₂, w₃)</div>
          <div class="slider-row"><div class="slider-head"><span>وزن نور (w₁)</span><span id="v-w1" class="ltr-code">0.60</span></div><input id="s-w1" type="range" min="-1" max="1.5" step="0.05" value="0.60" class="lab-slider" /></div>
          <div class="slider-row"><div class="slider-head"><span>وزن صدا (w₂)</span><span id="v-w2" class="ltr-code">0.50</span></div><input id="s-w2" type="range" min="-1" max="1.5" step="0.05" value="0.50" class="lab-slider" /></div>
          <div class="slider-row"><div class="slider-head"><span>وزن دما (w₃)</span><span id="v-w3" class="ltr-code">0.70</span></div><input id="s-w3" type="range" min="-1" max="1.5" step="0.05" value="0.70" class="lab-slider" /></div>
        </div>

        <div class="slider-card">
          <div class="slider-row"><div class="slider-head"><span>بایاس / آستانه (b)</span><span id="v-bias" class="ltr-code" style="color:var(--cyan);">-1.10</span></div><input id="s-bias" type="range" min="-2.2" max="1.0" step="0.05" value="-1.10" class="lab-slider" /></div>
          <div class="slider-row"><div class="slider-head"><span>نویز لحظه‌ای (±)</span><span id="v-noise" class="ltr-code" style="color:var(--gold);">0.00</span></div><input id="s-noise" type="range" min="0" max="0.6" step="0.02" value="0.00" class="lab-slider" /></div>
        </div>
      </div>
    </section>

    <!-- TAB 2: 200-Trial Noise Lab -->
    <section id="panel-noise" class="tab-panel panel hidden">
      <div class="controls-row no-print" style="justify-content:space-between;">
        <div>
          <strong style="font-size:18px;color:#fff;">آزمایشگاه خطا و نویز (۲۰۰ آزمایش در هر سطح)</strong>
          <div class="meta">بررسی پایداری تصمیم نورون و بهینه‌سازی بایاس با خروجی JSON</
