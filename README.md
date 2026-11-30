# TEVS_OS
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Clean Sweep OS — Build 2026-11-30.1</title>
  <meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate" />
  <meta http-equiv="Pragma" content="no-cache" />
  <meta http-equiv="Expires" content="0" />
  <style>
    :root {
      --bg-desktop: #1d3557;
      --bg-window: #c4c4c4;
      --bg-panel: #dcdcdc;
      --bg-inset: #ffffff;
      --text-main: #111111;
      --text-muted: #444444;
      --title-active: #1b263b;
      --title-inactive: #6c757d;
      --title-text: #f1faee;
      --accent: #e63946;
      --accent-2: #2a9d8f;
      --border-light: #ffffff;
      --border-dark: #4a4a4a;
      --border-black: #000000;
    }

    body.theme-midnight {
      --bg-desktop: #0b0c10;
      --bg-window: #1f2833;
      --bg-panel: #2b3644;
      --bg-inset: #12171e;
      --text-main: #edf2f4;
      --text-muted: #9baec8;
      --title-active: #45a29e;
      --title-inactive: #2b3644;
      --title-text: #0b0c10;
      --accent: #66fcf1;
      --accent-2: #ff9f1c;
      --border-light: #4e6178;
      --border-dark: #0d1117;
    }

    body.theme-jungle {
      --bg-desktop: #1b4332;
      --bg-window: #b7e4c7;
      --bg-panel: #d8f3dc;
      --bg-inset: #f4fbf6;
      --text-main: #081c15;
      --text-muted: #2d6a4f;
      --title-active: #2d6a4f;
      --title-inactive: #74c69d;
      --title-text: #ffffff;
      --accent: #d90429;
      --accent-2: #f77f00;
      --border-light: #ffffff;
      --border-dark: #40916c;
    }

    body.theme-gameboy {
      --bg-desktop: #306230;
      --bg-window: #8bac0f;
      --bg-panel: #9bbc0f;
      --bg-inset: #cadc9f;
      --text-main: #0f380f;
      --text-muted: #306230;
      --title-active: #0f380f;
      --title-inactive: #306230;
      --title-text: #9bbc0f;
      --accent: #0f380f;
      --accent-2: #306230;
      --border-light: #cadc9f;
      --border-dark: #306230;
    }

    * {
      box-sizing: border-box;
      user-select: none;
    }

    input, textarea, select {
      user-select: text;
    }

    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      font-family: "Courier New", Courier, monospace;
      font-size: 13px;
      color: var(--text-main);
      background: var(--bg-desktop);
    }

    canvas {
      image-rendering: pixelated;
      image-rendering: crisp-edges;
    }

    /* CRT Scanlines & Vignette Overlay */
    #crt-overlay {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 99999;
      display: none;
      background:
        linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.24) 50%),
        radial-gradient(circle at center, transparent 62%, rgba(0, 0, 0, 0.35) 100%);
      background-size: 100% 4px, 100% 100%;
    }

    body.scanlines-on #crt-overlay {
      display: block;
    }

    /* Retro 3D Beveled UI */
    .retro-box, .window {
      background: var(--bg-window);
      border: 2px solid var(--border-black);
      box-shadow:
        inset 2px 2px 0 var(--border-light),
        inset -2px -2px 0 var(--border-dark),
        4px 4px 0 rgba(0, 0, 0, 0.45);
    }

    .retro-inset {
      background: var(--bg-inset);
      color: var(--text-main);
      border: 2px solid var(--border-black);
      box-shadow:
        inset 2px 2px 0 var(--border-dark),
        inset -2px -2px 0 var(--border-light);
    }

    .retro-btn {
      background: var(--bg-window);
      color: var(--text-main);
      border: 2px solid var(--border-black);
      box-shadow:
        inset 2px 2px 0 var(--border-light),
        inset -2px -2px 0 var(--border-dark);
      padding: 5px 10px;
      font-family: inherit;
      font-weight: bold;
      font-size: 12px;
      cursor: pointer;
    }

    .retro-btn:hover {
      filter: brightness(1.06);
    }

    .retro-btn:active, .retro-btn.active {
      box-shadow:
        inset 2px 2px 0 var(--border-dark),
        inset -2px -2px 0 var(--border-light);
      transform: translate(1px, 1px);
    }

    .retro-btn.primary {
      background: var(--accent-2);
      color: #ffffff;
    }

    .retro-btn.danger {
      background: var(--accent);
      color: #ffffff;
    }

    .retro-btn.small {
      padding: 3px 7px;
      font-size: 11px;
    }

    .retro-btn.full {
      width: 100%;
      margin-top: 4px;
    }

    .hidden {
      display: none !important;
    }

    /* Update Notification Banner */
    #update-banner {
      position: fixed;
      top: 8px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 95000;
      background: #ffd166;
      color: #111;
      border: 3px solid #000;
      padding: 8px 14px;
      display: flex;
      align-items: center;
      gap: 12px;
      box-shadow: 4px 4px 0 #000;
      font-weight: bold;
    }

    /* Boot Screen */
    #boot-screen {
      position: fixed;
      inset: 0;
      background: #0d1117;
      color: #f1faee;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 90000;
    }

    .boot-box {
      width: min(440px, 92vw);
      border: 3px solid #f1faee;
      background: #161b22;
      padding: 20px;
      text-align: center;
      box-shadow: 8px 8px 0 #000;
    }

    #boot-nika-canvas {
      width: 128px;
      height: 128px;
      border: 2px solid #f1faee;
      background: #1d3557;
      margin-bottom: 10px;
    }

    .boot-title {
      margin: 4px 0;
      font-size: 22px;
      letter-spacing: 2px;
      color: #66fcf1;
    }

    .boot-sub {
      margin: 0 0 12px;
      font-size: 11px;
      color: #adb5bd;
    }

    .boot-log {
      text-align: left;
      background: #090c10;
      border: 2px solid #30363d;
      padding: 8px;
      font-size: 11px;
      height: 68px;
      overflow: hidden;
      margin-bottom: 12px;
      color: #80ed99;
    }

    .boot-progress-frame {
      height: 20px;
      border: 2px solid #f1faee;
      background: #090c10;
      padding: 2px;
    }

    .boot-progress-bar {
      height: 100%;
      width: 0%;
      background: repeating-linear-gradient(
        90deg,
        #2a9d8f,
        #2a9d8f 12px,
        #66fcf1 12px,
        #66fcf1 16px
      );
      transition: width 0.2s steps(8);
    }

    .boot-status {
      margin-top: 8px;
      font-size: 12px;
      font-weight: bold;
      color: #ffd166;
    }

    /* Desktop & Icons */
    #desktop {
      position: relative;
      width: 100%;
      height: calc(100% - 42px);
      background-color: var(--bg-desktop);
      background-size: cover;
      background-position: center;
      overflow: hidden;
    }

    #desktop.pattern-grid {
      background-image:
        linear-gradient(to right, rgba(255,255,255,0.06) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255,255,255,0.06) 1px, transparent 1px);
      background-size: 24px 24px;
    }

    #desktop.pattern-checker {
      background-image:
        linear-gradient(45deg, rgba(0,0,0,0.14) 25%, transparent 25%),
        linear-gradient(-45deg, rgba(0,0,0,0.14) 25%, transparent 25%),
        linear-gradient(45deg, transparent 75%, rgba(0,0,0,0.14) 75%),
        linear-gradient(-45deg, transparent 75%, rgba(0,0,0,0.14) 75%);
      background-size: 32px 32px;
      background-position: 0 0, 0 16px, 16px -16px, -16px 0;
    }

    #desktop-icons {
      position: absolute;
      top: 12px;
      left: 12px;
      bottom: 12px;
      display: flex;
      flex-direction: column;
      flex-wrap: wrap;
      align-content: flex-start;
      gap: 10px;
      z-index: 1;
    }

    .desktop-icon {
      width: 84px;
      padding: 6px 4px;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      cursor: pointer;
      border: 2px solid transparent;
      color: #ffffff;
      text-shadow: 2px 2px 0 #000000;
    }

    .desktop-icon:hover, .desktop-icon.selected {
      background: rgba(255, 255, 255, 0.16);
      border: 2px dashed #ffffff;
    }

    .icon-glyph {
      width: 40px;
      height: 40px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 22px;
      background: var(--bg-window);
      color: var(--text-main);
      border: 2px solid #000;
      box-shadow: inset 2px 2px 0 var(--border-light), inset -2px -2px 0 var(--border-dark);
      margin-bottom: 5px;
      text-shadow: none;
    }

    .icon-label {
      font-size: 11px;
      font-weight: bold;
      line-height: 1.2;
      word-break: break-word;
    }

    /* Windows */
    .window {
      position: absolute;
      display: flex;
      flex-direction: column;
      min-width: 260px;
      min-height: 180px;
    }

    .window.maximized {
      top: 0 !important;
      left: 0 !important;
      width: 100% !important;
      height: 100% !important;
    }

    .window-titlebar {
      height: 28px;
      background: var(--title-inactive);
      color: var(--title-text);
      padding: 0 6px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      cursor: move;
      border-bottom: 2px solid var(--border-black);
    }

    .window.active .window-titlebar {
      background: var(--title-active);
    }

    .window-title {
      font-weight: bold;
      font-size: 12px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .window-controls {
      display: flex;
      gap: 3px;
    }

    .win-ctrl-btn {
      width: 20px;
      height: 20px;
      padding: 0;
      font-size: 11px;
      line-height: 1;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .window-body {
      flex: 1;
      overflow: auto;
      padding: 8px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .resize-handle {
      position: absolute;
      right: 0;
      bottom: 0;
      width: 14px;
      height: 14px;
      cursor: nwse-resize;
      background: linear-gradient(135deg, transparent 50%, var(--border-dark) 50%);
    }

    /* Taskbar & Start Menu */
    #taskbar {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      height: 42px;
      background: var(--bg-window);
      border-top: 2px solid var(--border-black);
      box-shadow: inset 0 2px 0 var(--border-light);
      display: flex;
      align-items: center;
      padding: 3px 6px;
      gap: 6px;
      z-index: 80000;
    }

    .start-btn {
      height: 32px;
      display: flex;
      align-items: center;
      gap: 6px;
      background: var(--accent);
      color: #fff;
    }

    .start-dot {
      width: 10px;
      height: 10px;
      background: #ffd166;
      border: 1px solid #000;
    }

    .taskbar-apps {
      flex: 1;
      display: flex;
      gap: 4px;
      overflow-x: auto;
      height: 32px;
    }

    .task-tab {
      height: 32px;
      min-width: 110px;
      max-width: 170px;
      text-align: left;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .task-tab.active {
      background: var(--bg-panel);
      border-color: #000;
    }

    .taskbar-tray {
      display: flex;
      align-items: center;
      gap: 8px;
      height: 32px;
      padding: 0 8px;
      background: var(--bg-panel);
      border: 2px solid var(--border-black);
      box-shadow: inset 1px 1px 0 var(--border-dark);
    }

    .nika-status-pill {
      display: flex;
      align-items: center;
      gap: 6px;
      font-size: 11px;
      font-weight: bold;
      cursor: pointer;
    }

    #tray-nika-canvas {
      width: 26px;
      height: 26px;
      border: 1px solid #000;
      background: #1d3557;
    }

    .tray-clock {
      text-align: right;
      font-size: 11px;
      line-height: 1.15;
      font-weight: bold;
    }

    #start-menu {
      position: fixed;
      bottom: 42px;
      left: 4px;
      width: 280px;
      background: var(--bg-window);
      border: 2px solid #000;
      box-shadow: 4px -4px 0 rgba(0, 0, 0, 0.45);
      display: flex;
      z-index: 85000;
    }

    .start-sidebar {
      width: 30px;
      background: var(--title-active);
      color: var(--title-text);
      display: flex;
      align-items: flex-end;
      justify-content: center;
      padding-bottom: 12px;
    }

    .start-sidebar span {
      writing-mode: vertical-rl;
      transform: rotate(180deg);
      font-weight: bold;
      letter-spacing: 2px;
    }

    .start-main {
      flex: 1;
      padding: 8px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .start-header {
      display: flex;
      align-items: center;
      gap: 8px;
      padding-bottom: 6px;
      border-bottom: 2px solid var(--border-dark);
    }

    #start-nika-canvas {
      width: 42px;
      height: 42px;
      border: 2px solid #000;
      background: #1d3557;
    }

    .start-app-list {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .start-app-item {
      display: flex;
      align-items: center;
      gap: 8px;
      text-align: left;
      padding: 5px 8px;
    }

    /* App Specific Helpers */
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 5px;
      align-items: center;
      padding: 4px;
      background: var(--bg-panel);
      border: 2px solid var(--border-black);
    }

    .file-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(110px, 1fr));
      gap: 8px;
      padding: 8px;
      flex: 1;
      align-content: start;
    }

    .file-card {
      padding: 8px 4px;
      text-align: center;
      border: 2px solid transparent;
      cursor: pointer;
      word-break: break-word;
      font-size: 11px;
    }

    .file-card:hover {
      border-color: var(--border-black);
      background: var(--bg-panel);
    }

    .calc-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      flex: 1;
    }

    .calc-display {
      padding: 10px;
      font-size: 20px;
      font-weight: bold;
      text-align: right;
      overflow: hidden;
    }

    /* Arcade Deck & Live /Games Cartridges */
    .arcade-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
      gap: 10px;
    }

    .game-card {
      background: var(--bg-panel);
      border: 2px solid #000;
      padding: 8px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 6px;
    }

    .game-badge {
      display: inline-block;
      padding: 2px 5px;
      font-size: 10px;
      font-weight: bold;
      border: 1px solid #000;
      background: #ffd166;
      color: #000;
    }

    .game-badge.live {
      background: #80ed99;
    }

    .game-card-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 4px;
    }
  </style>
</head>
<body class="theme-classic scanlines-on">
  <!-- CRT Scanline & Vignette Overlay -->
  <div id="crt-overlay" aria-hidden="true"></div>

  <!-- Update Notification Banner (Protects Unsaved Work) -->
  <div id="update-banner" class="hidden">
    <span id="update-banner-text">NEW BUILD DETECTED! Save your work in SweepPad to apply update.</span>
    <div class="update-banner-actions">
      <button id="btn-reload-now" class="retro-btn small">RELOAD NOW</button>
      <button id="btn-dismiss-update" class="retro-btn small">LATER</button>
    </div>
  </div>

  <!-- Animated Boot Screen -->
  <div id="boot-screen">
    <div class="boot-box">
      <canvas id="boot-nika-canvas" width="64" height="64"></canvas>
      <h1 class="boot-title">CLEAN SWEEP OS</h1>
      <p class="boot-sub">BUILD 2026-11-30.1 // NIKA CORE v1.0</p>
      <div class="boot-log" id="boot-log">
        <div>&gt; CHECKING MEMORY... 640K OK</div>
        <div>&gt; INITIALIZING LOW-POLY NIKA ENGINE...</div>
      </div>
      <div class="boot-progress-frame">
        <div class="boot-progress-bar" id="boot-progress-bar"></div>
      </div>
      <div class="boot-status" id="boot-status">BOOTING SYSTEM...</div>
    </div>
  </div>

  <!-- Desktop Area -->
  <main id="desktop" aria-label="Clean Sweep Desktop">
    <div id="desktop-icons"></div>
    <div id="windows-layer"></div>
  </main>

  <!-- Start Menu -->
  <aside id="start-menu" class="hidden" aria-label="Start Menu">
    <div class="start-sidebar">
      <span>CLEAN SWEEP</span>
    </div>
    <div class="start-main">
      <div class="start-header">
        <canvas id="start-nika-canvas" width="48" height="48"></canvas>
        <div>
          <strong>NIKA OS</strong>
          <div class="muted">Build 2026-11-30.1</div>
        </div>
      </div>
      <div id="start-app-list" class="start-app-list"></div>
      <div class="start-footer">
        <button id="btn-check-update" class="retro-btn full">CHECK FOR UPDATES</button>
        <button id="btn-reboot-os" class="retro-btn full">REBOOT SYSTEM</button>
      </div>
    </div>
  </aside>

  <!-- Taskbar -->
  <footer id="taskbar">
    <button id="btn-start" class="retro-btn start-btn">
      <span class="start-dot"></span> START
    </button>

    <div id="taskbar-apps" class="taskbar-apps"></div>

    <div class="taskbar-tray">
      <div class="nika-status-pill" id="nika-pill" title="Nika laughs whenever a file, app, or game finishes loading!">
        <canvas id="tray-nika-canvas" width="32" height="32"></canvas>
        <span id="nika-mood-label">NIKA: READY</span>
      </div>
      <div class="tray-clock">
        <div id="clock-time">12:00 PM</div>
        <div id="clock-date">11/30/2026</div>
      </div>
    </div>
  </footer>

  <script>
    /* ==========================================================================
       CLEAN SWEEP OS — Core Kernel, Nika Mascot, Live Game Cartridges & 8 Apps
       Build Version: 2026-11-30.1
       ========================================================================== */

    const CURRENT_BUILD = "2026-11-30.1";
    const STORAGE_KEYS = {
      VFS: "cleansweep_vfs_v2",
      SETTINGS: "cleansweep_settings_v2",
      GAME_LINKS: "cleansweep_gamelinks_v2",
      RELOAD_LOCK: "cleansweep_reloaded_build"
    };

    /* --------------------------------------------------------------------------
       1. NIKA MASCOT RENDERER (Low-Poly Heavily Pixelated Monkey + Cloud Hair)
       -------------------------------------------------------------------------- */
    const NikaMascot = (() => {
      let laughingUntil = 0;
      let frame = 0;

      function triggerLaugh(durationMs = 2400) {
        laughingUntil = Date.now() + durationMs;
        const label = document.getElementById("nika-mood-label");
        if (label) label.textContent = "NIKA: HA! HA!";
      }

      function isLaughing() {
        return Date.now() < laughingUntil;
      }

      function drawNika(canvas) {
        if (!canvas) return;
        const ctx = canvas.getContext("2d");
        const w = canvas.width;
        const h = canvas.height;
        ctx.clearRect(0, 0, w, h);

        // Draw on a strict 32x32 virtual grid so every canvas gets crisp pixel art
        const s = w / 32;
        const px = (x, y, pw, ph, color) => {
          ctx.fillStyle = color;
          ctx.fillRect(Math.round(x * s), Math.round(y * s), Math.round(pw * s), Math.round(ph * s));
        };

        const laugh = isLaughing();
        const bob = laugh ? (frame % 2 === 0 ? -1 : 1) : 0;

        // Curly Monkey Tail (right side)
        px(23, 18 + bob, 4, 2, "#111111");
        px(26, 14 + bob, 2, 5, "#111111");
        px(24, 12 + bob, 3, 2, "#111111");
        px(23, 13 + bob, 2, 2, "#f8f9fa"); // tail swirl highlight

        // Lean Wukong-style Body & Limbs (side profile facing left)
        px(13, 15 + bob, 7, 9, "#141414"); // slim torso
        px(14, 16 + bob, 5, 7, "#222222"); // low-poly facet shading
        // White body swirls
        px(15, 17 + bob, 3, 1, "#ffffff");
        px(17, 18 + bob, 1, 2, "#ffffff");
        px(15, 19 + bob, 2, 1, "#ffffff");

        // Agile Front & Back Arms
        px(9, 16 + bob, 4, 2, "#141414");
        px(8, 18 + bob, 2, 4, "#141414");
        px(9, 19 + bob, 1, 1, "#ffffff"); // arm swirl

        px(18, 16 + bob, 3, 5, "#0d0d0d");
        px(19, 18 + bob, 1, 2, "#ffffff"); // shoulder swirl

        // Lean Legs
        px(12, 24, 3, 5, "#141414");
        px(10, 28, 4, 2, "#141414");
        px(17, 24, 3, 5, "#141414");
        px(16, 28, 4, 2, "#141414");

        // Side-Profile Head & Jaw
        const headY = 7 + bob;
        px(9, headY + 2, 11, 7, "#1a1a1a");
        px(7, headY + 4, 5, 5, "#2b2b2b"); // muzzle facing left

        // Big Grin / Animated Laugh Mouth
        if (laugh) {
          // Wide open laughing jaw + teeth
          px(7, headY + 6, 6, 4, "#000000");
          px(8, headY + 6, 4, 1, "#ffffff");
          px(8, headY + 9, 4, 1, "#ffffff");
          px(9, headY + 7, 3, 2, "#e63946");
          // Floating pixel laugh sparks ("HA!")
          if (frame % 2 === 0) {
            px(2, 3, 2, 2, "#ffd166");
            px(27, 4, 2, 2, "#66fcf1");
          } else {
            px(3, 5, 2, 2, "#66fcf1");
            px(26, 2, 2, 2, "#ffd166");
          }
        } else {
          // Iconic wide toothy grin
          px(7, headY + 6, 6, 2, "#ffffff");
          px(8, headY + 7, 1, 1, "#111111");
          px(10, headY + 7, 1, 1, "#111111");
          px(12, headY + 6, 1, 1, "#111111");
        }

        // White Cloud-Like Hair Covering Eyes (Low-poly puffy cloud clusters)
        px(8, headY - 3, 12, 5, "#dfe7fd");
        px(6, headY - 1, 15, 5, "#ffffff");
        px(7, headY + 2, 12, 3, "#e2eafc"); // hangs right over eyes!
        px(9, headY - 4, 8, 2, "#ffffff");
        px(11, headY - 2, 4, 2, "#cddafd"); // cloud facet shadow
      }

      function startAnimationLoop() {
        setInterval(() => {
          frame++;
          if (!isLaughing()) {
            const label = document.getElementById("nika-mood-label");
            if (label && label.textContent !== "NIKA: READY") {
              label.textContent = "NIKA: READY";
            }
          }
          drawNika(document.getElementById("boot-nika-canvas"));
          drawNika(document.getElementById("start-nika-canvas"));
          drawNika(document.getElementById("tray-nika-canvas"));
        }, 180);
      }

      return { triggerLaugh, drawNika, startAnimationLoop };
    })();

    /* --------------------------------------------------------------------------
       2. VIRTUAL FILE SYSTEM (VFS) WITH LIVE /GAMES CARTRIDGE SYNC
       -------------------------------------------------------------------------- */
    const EXAMPLE_CUSTOM_GAME_HTML = `<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>
  body { margin: 0; background: #0b0c10; color: #66fcf1; font-family: monospace; overflow: hidden; display: flex; flex-direction: column; align-items: center; }
  canvas { border: 2px solid #66fcf1; background: #161b22; margin-top: 8px; }
  .hud { margin-top: 6px; font-size: 13px; font-weight: bold; }
</style>
</head>
<body>
  <div class="hud">SWIRL DODGE (Editable Example!) — Arrows/A-D | Score: <span id="sc">0</span></div>
  <canvas id="c" width="420" height="310"></canvas>
  <script>
    const c = document.getElementById('c'), ctx = c.getContext('2d');
    let px = 195, score = 0, over = false;
    const hazards = [];
    const keys = {};
    window.addEventListener('keydown', e => { keys[e.key] = true; if (over && e.key === ' ') reset(); });
    window.addEventListener('keyup', e => keys[e.key] = false);
    function reset() { px = 195; score = 0; hazards.length = 0; over = false; document.getElementById('sc').textContent = 0; }
    setInterval(() => {
      if (!over) hazards.push({ x: Math.random() * 396, y: -20, vy: 2.5 + Math.min(4, score / 25) });
    }, 550);
    function loop() {
      ctx.clearRect(0, 0, c.width, c.height);
      if (!over) {
        if (keys['ArrowLeft'] || keys['a']) px = Math.max(0, px - 5);
        if (keys['ArrowRight'] || keys['d']) px = Math.min(390, px + 5);
        for (let i = hazards.length - 1; i >= 0; i--) {
          const h = hazards[i];
          h.y += h.vy;
          ctx.fillStyle = '#e63946';
          ctx.fillRect(h.x, h.y, 22, 22);
          if (h.x < px + 28 && h.x + 22 > px && h.y < 290 && h.y + 22 > 266) over = true;
          if (h.y > 310) { hazards.splice(i, 1); score++; document.getElementById('sc').textContent = score; }
        }
      }
      ctx.fillStyle = '#ffffff';
      ctx.fillRect(px, 266, 28, 24);
      ctx.fillStyle = '#111111';
      ctx.fillRect(px + 4, 274, 20, 14);
      if (over) {
        ctx.fillStyle = 'rgba(0,0,0,0.78)';
        ctx.fillRect(0, 105, 420, 90);
        ctx.fillStyle = '#ffd166';
        ctx.font = 'bold 18px monospace';
        ctx.fillText('GAME OVER! Press SPACE to Retry', 42, 155);
      }
      requestAnimationFrame(loop);
    }
    loop();
  <\/script>
</body>
</html>`;

    const DefaultVFS = {
      "/": { type: "dir", children: ["Documents", "Pictures", "Media", "Games"] },
      "/Documents": { type: "dir", children: ["README.txt", "version.json"] },
      "/Pictures": { type: "dir", children: [] },
      "/Media": { type: "dir", children: [] },
      "/Games": { type: "dir", children: ["Swirl_Dodge.html"] },
      "/Documents/README.txt": {
        type: "file",
        mime: "text/plain",
        content:
`WELCOME TO CLEAN SWEEP OS (Build ${CURRENT_BUILD})!
==================================================
1. Any .html or .js file placed or saved inside /Games
   automatically becomes a playable cartridge in Arcade Deck!
2. Edit any game in SweepPad and hit SAVE — if the game is
   currently running, Clean Sweep hot-reloads your new code!
3. Watch Nika in the bottom-right tray: he laughs whenever
   the OS, a file, or a game finishes loading.`
      },
      "/Documents/version.json": {
        type: "file",
        mime: "application/json",
        content: JSON.stringify({ version: CURRENT_BUILD, notes: "GitHub Pages auto-update manifest" }, null, 2)
      },
      "/Games/Swirl_Dodge.html": {
        type: "file",
        mime: "text/html",
        content: EXAMPLE_CUSTOM_GAME_HTML
      }
    };

    let VFS = loadVFS();

    function loadVFS() {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.VFS);
        if (raw) return JSON.parse(raw);
      } catch (e) {}
      return JSON.parse(JSON.stringify(DefaultVFS));
    }

    function saveVFS() {
      try {
        localStorage.setItem(STORAGE_KEYS.VFS, JSON.stringify(VFS));
      } catch (e) {}
    }

    function writeVFSFile(folderPath, fileName, content, mime = "text/plain") {
      if (!VFS[folderPath] || VFS[folderPath].type !== "dir") return;
      const fullPath = folderPath === "/" ? `/${fileName}` : `${folderPath}/${fileName}`;
      if (!VFS[folderPath].children.includes(fileName)) {
        VFS[folderPath].children.push(fileName);
      }
      VFS[fullPath] = { type: "file", mime, content, updatedAt: Date.now() };
      saveVFS();
      notifyFileChanged(fullPath);
    }

    function deleteVFSFile(folderPath, fileName) {
      const fullPath = folderPath === "/" ? `/${fileName}` : `${folderPath}/${fileName}`;
      if (VFS[folderPath]) {
        VFS[folderPath].children = VFS[folderPath].children.filter(c => c !== fileName);
      }
      delete VFS[fullPath];
      saveVFS();
      notifyFileChanged(fullPath);
    }

    const fileChangeListeners = new Set();
    function onFileChanged(fn) {
      fileChangeListeners.add(fn);
      return () => fileChangeListeners.delete(fn);
    }
    function notifyFileChanged(fullPath) {
      fileChangeListeners.forEach(fn => {
        try { fn(fullPath); } catch (e) {}
      });
    }

    function wrapPlayableCode(fileName, content) {
      if (fileName.toLowerCase().endsWith(".js")) {
        return `<!DOCTYPE html>
<html>
<head><meta charset="UTF-8">
<style>
  body { margin: 0; background: #0d1117; color: #f1faee; font-family: monospace; display: flex; justify-content: center; align-items: center; height: 100vh; overflow: hidden; }
  canvas { border: 2px solid #66fcf1; background: #161b22; }
</style>
</head>
<body>
<canvas id="gameCanvas" width="480" height="360"></canvas>
<script>
window.canvas = document.getElementById('gameCanvas');
window.ctx = window.canvas.getContext('2d');
try {
${content}
} catch (err) {
  document.body.innerHTML = '<pre style="color:#ff6b6b;padding:16px;">JS Game Error:\\n' + err.stack + '</pre>';
}
<\/script>
</body>
</html>`;
      }
      return content;
    }

    /* --------------------------------------------------------------------------
       3. SETTINGS & PERSISTENCE
       -------------------------------------------------------------------------- */
    const DefaultSettings = {
      theme: "theme-classic",
      scanlines: true,
      wallpaperMode: "pattern-grid",
      wallpaperColor: "#1d3557",
      wallpaperImage: ""
    };

    let Settings = (() => {
      try {
        const raw = localStorage.getItem(STORAGE_KEYS.SETTINGS);
        return raw ? { ...DefaultSettings, ...JSON.parse(raw) } : { ...DefaultSettings };
      } catch (e) {
        return { ...DefaultSettings };
      }
    })();

    function applySettings() {
      document.body.classList.remove("theme-classic", "theme-midnight", "theme-jungle", "theme-gameboy");
      document.body.classList.add(Settings.theme);
      document.body.classList.toggle("scanlines-on", !!Settings.scanlines);

      const desktop = document.getElementById("desktop");
      desktop.classList.remove("pattern-grid", "pattern-checker");
      desktop.style.backgroundColor = Settings.wallpaperColor;

      if (Settings.wallpaperMode === "custom" && Settings.wallpaperImage) {
        desktop.style.backgroundImage = `url("${Settings.wallpaperImage}")`;
      } else {
        desktop.style.backgroundImage = "";
        if (Settings.wallpaperMode !== "solid") {
          desktop.classList.add(Settings.wallpaperMode);
        }
      }
      try { localStorage.setItem(STORAGE_KEYS.SETTINGS, JSON.stringify(Settings)); } catch (e) {}
    }

    /* --------------------------------------------------------------------------
       4. WINDOW MANAGER
       -------------------------------------------------------------------------- */
    const WindowManager = (() => {
      let zCounter = 100;
      let winIdCounter = 1;
      const windows = new Map();

      function clampPosition(winEl) {
        const desktop = document.getElementById("desktop");
        const maxW = desktop.clientWidth;
        const maxH = desktop.clientHeight;
        let left = parseInt(winEl.style.left || "40", 10);
        let top = parseInt(winEl.style.top || "30", 10);
        const width = Math.min(parseInt(winEl.style.width || "520", 10), maxW);
        const height = Math.min(parseInt(winEl.style.height || "380", 10), maxH);

        left = Math.max(0, Math.min(left, Math.max(0, maxW - 120)));
        top = Math.max(0, Math.min(top, Math.max(0, maxH - 32)));

        winEl.style.width = `${width}px`;
        winEl.style.height = `${height}px`;
        winEl.style.left = `${left}px`;
        winEl.style.top = `${top}px`;
      }

      function focusWindow(id) {
        windows.forEach((w, key) => {
          w.el.classList.toggle("active", key === id);
          w.tabEl.classList.toggle("active", key === id && !w.minimized);
        });
        const target = windows.get(id);
        if (target) {
          target.minimized = false;
          target.el.classList.remove("hidden");
          target.el.style.zIndex = ++zCounter;
          target.tabEl.classList.add("active");
        }
      }

      function createWindow({ title, icon = "🗔", width = 540, height = 390, onClose, render }) {
        const id = `win_${winIdCounter++}`;
        const desktop = document.getElementById("desktop");
        const offset = (windows.size % 6) * 24;

        const winEl = document.createElement("section");
        winEl.className = "window active";
        winEl.style.width = `${Math.min(width, desktop.clientWidth - 16)}px`;
        winEl.style.height = `${Math.min(height, desktop.clientHeight - 16)}px`;
        winEl.style.left = `${36 + offset}px`;
        winEl.style.top = `${20 + offset}px`;
        winEl.style.zIndex = ++zCounter;

        winEl.innerHTML = `
          <div class="window-titlebar">
            <div class="window-title">${icon} <span class="win-title-text">${title}</span></div>
            <div class="window-controls">
              <button class="retro-btn win-ctrl-btn" data-act="min" title="Minimize">_</button>
              <button class="retro-btn win-ctrl-btn" data-act="max" title="Maximize">□</button>
              <button class="retro-btn win-ctrl-btn danger" data-act="close" title="Close">X</button>
            </div>
          </div>
          <div class="window-body"></div>
          <div class="resize-handle"></div>
        `;

        const bodyEl = winEl.querySelector(".window-body");
        const titlebar = winEl.querySelector(".window-titlebar");
        const resizeHandle = winEl.querySelector(".resize-handle");

        const tabEl = document.createElement("button");
        tabEl.className = "retro-btn task-tab active";
        tabEl.textContent = `${icon} ${title}`;
        tabEl.onclick = () => {
          const state = windows.get(id);
          if (!state) return;
          if (state.minimized) {
            focusWindow(id);
          } else if (winEl.classList.contains("active")) {
            state.minimized = true;
            winEl.classList.add("hidden");
            tabEl.classList.remove("active");
          } else {
            focusWindow(id);
          }
        };
        document.getElementById("taskbar-apps").appendChild(tabEl);

        const winState = {
          id,
          el: winEl,
          tabEl,
          minimized: false,
          setTitle(newTitle) {
            winEl.querySelector(".win-title-text").textContent = newTitle;
            tabEl.textContent = `${icon} ${newTitle}`;
          },
          close() {
            if (onClose && onClose() === false) return;
            winEl.remove();
            tabEl.remove();
            windows.delete(id);
          }
        };

        windows.set(id, winState);
        desktop.querySelector("#windows-layer").appendChild(winEl);
        clampPosition(winEl);
        focusWindow(id);

        winEl.addEventListener("mousedown", () => focusWindow(id));

        winEl.querySelectorAll(".win-ctrl-btn").forEach(btn => {
          btn.addEventListener("click", e => {
            e.stopPropagation();
            const act = btn.dataset.act;
            if (act === "min") {
              winState.minimized = true;
              winEl.classList.add("hidden");
              tabEl.classList.remove("active");
            } else if (act === "max") {
              winEl.classList.toggle("maximized");
            } else if (act === "close") {
              winState.close();
            }
          });
        });

        titlebar.addEventListener("dblclick", () => winEl.classList.toggle("maximized"));

        titlebar.addEventListener("mousedown", e => {
          if (e.target.closest("button") || winEl.classList.contains("maximized")) return;
          const startX = e.clientX;
          const startY = e.clientY;
          const origLeft = winEl.offsetLeft;
          const origTop = winEl.offsetTop;

          const onMove = ev => {
            winEl.style.left = `${origLeft + (ev.clientX - startX)}px`;
            winEl.style.top = `${origTop + (ev.clientY - startY)}px`;
            clampPosition(winEl);
          };
          const onUp = () => {
            window.removeEventListener("mousemove", onMove);
            window.removeEventListener("mouseup", onUp);
          };
          window.addEventListener("mousemove", onMove);
          window.addEventListener("mouseup", onUp);
        });

        resizeHandle.addEventListener("mousedown", e => {
          e.stopPropagation();
          if (winEl.classList.contains("maximized")) return;
          const startX = e.clientX;
          const startY = e.clientY;
          const origW = winEl.offsetWidth;
          const origH = winEl.offsetHeight;

          const onMove = ev => {
            winEl.style.width = `${Math.max(260, origW + (ev.clientX - startX))}px`;
            winEl.style.height = `${Math.max(180, origH + (ev.clientY - startY))}px`;
          };
          const onUp = () => {
            window.removeEventListener("mousemove", onMove);
            window.removeEventListener("mouseup", onUp);
          };
          window.addEventListener("mousemove", onMove);
          window.addEventListener("mouseup", onUp);
        });

        render(bodyEl, winState);
        NikaMascot.triggerLaugh(1600);
        return winState;
      }

      window.addEventListener("resize", () => {
        windows.forEach(w => clampPosition(w.el));
      });

      return { createWindow };
    })();

    /* --------------------------------------------------------------------------
       5. APPLICATIONS (All 8 Required Apps + Live /Games Cartridge Support)
       -------------------------------------------------------------------------- */
    let unsavedEditorsCount = 0;

    function openFileByItem(folderPath, fileName) {
      const fullPath = folderPath === "/" ? `/${fileName}` : `${folderPath}/${fileName}`;
      const entry = VFS[fullPath];
      if (!entry) return;
      const lower = fileName.toLowerCase();

      if (folderPath === "/Games" && (lower.endsWith(".html") || lower.endsWith(".js"))) {
        launchCustomGameWindow(fullPath, fileName);
        return;
      }

      if (entry.mime.startsWith("image/") || /\.(png|jpg|jpeg|gif|webp|svg)$/.test(lower)) {
        Apps.imageViewer(entry.content, fileName);
      } else if (entry.mime.startsWith("audio/") || entry.mime.startsWith("video/") || /\.(mp3|wav|ogg|mp4|webm)$/.test(lower)) {
        Apps.mediaPlayer(entry.content, fileName, entry.mime);
      } else if (entry.mime === "application/pdf" || lower.endsWith(".pdf")) {
        Apps.pdfViewer(entry.content, fileName);
      } else {
        Apps.textEditor({ folderPath, fileName, content: entry.content });
      }
    }

    function launchCustomGameWindow(fullPath, fileName) {
      let unsubscribe = null;
      WindowManager.createWindow({
        title: `PLAYING: ${fileName}`,
        icon: "🕹️",
        width: 540,
        height: 430,
        onClose() {
          if (unsubscribe) unsubscribe();
        },
        render(body) {
          body.innerHTML = `
            <div class="toolbar">
              <button class="retro-btn small primary" id="btn-reload-cart">↻ RELOAD CODE</button>
              <button class="retro-btn small" id="btn-edit-cart">✏️ EDIT IN SWEEPPAD</button>
              <span id="cart-status" style="font-size:11px;font-weight:bold;">LIVE SYNCED: ${fullPath}</span>
            </div>
            <iframe id="cart-frame" class="retro-inset" sandbox="allow-scripts" style="flex:1;width:100%;border:2px solid #000;"></iframe>
          `;

          const frame = body.querySelector("#cart-frame");
          const statusEl = body.querySelector("#cart-status");

          const loadBuild = (isHotReload = false) => {
            const entry = VFS[fullPath];
            if (!entry) {
              statusEl.textContent = "FILE REMOVED FROM /Games";
              return;
            }
            frame.srcdoc = wrapPlayableCode(fileName, entry.content);
            if (isHotReload) {
              statusEl.textContent = `HOT-RELOADED AT ${new Date().toLocaleTimeString()}!`;
              NikaMascot.triggerLaugh(2000);
            }
          };

          loadBuild(false);

          body.querySelector("#btn-reload-cart").onclick = () => loadBuild(true);
          body.querySelector("#btn-edit-cart").onclick = () => {
            const entry = VFS[fullPath];
            if (entry) Apps.textEditor({ folderPath: "/Games", fileName, content: entry.content });
          };

          unsubscribe = onFileChanged(changedPath => {
            if (changedPath === fullPath) {
              loadBuild(true);
            }
          });
        }
      });
    }

    function launchFloodEscapeWindow() {
      let animId = null;
      WindowManager.createWindow({
        title: "NIKA: FLOOD ESCAPE",
        icon: "🌊",
        width: 450,
        height: 500,
        onClose() {
          if (animId) cancelAnimationFrame(animId);
        },
        render(body) {
          body.innerHTML = `
            <div class="toolbar" style="justify-content:space-between;">
              <span><strong>HEIGHT:</strong> <span id="fe-score">0</span>m | <strong>BEST:</strong> <span id="fe-best">0</span>m</span>
              <button class="retro-btn small primary" id="fe-restart">RESTART</button>
            </div>
            <div style="position:relative;flex:1;display:flex;justify-content:center;align-items:center;background:#090c10;border:2px solid #000;">
              <canvas id="fe-canvas" width="380" height="390" tabindex="0"></canvas>
            </div>
            <div style="font-size:11px;text-align:center;">Controls: <strong>A / D</strong> or <strong>Left / Right</strong> to Move | <strong>W / Up / Space</strong> to Jump</div>
          `;

          const canvas = body.querySelector("#fe-canvas");
          const ctx = canvas.getContext("2d");
          const scoreEl = body.querySelector("#fe-score");
          const bestEl = body.querySelector("#fe-best");
          let best = Number(localStorage.getItem("nika_fe_best") || 0);
          bestEl.textContent = best;

          const sprite = document.createElement("canvas");
          sprite.width = 32;
          sprite.height = 32;
          NikaMascot.drawNika(sprite);

          let player, platforms, waterY, cameraY, maxHeight, lastMilestone, gameOver;
          const keys = {};

          const onKeyDown = e => {
            keys[e.key.toLowerCase()] = true;
            if (gameOver && e.code === "Space") resetGame();
          };
          const onKeyUp = e => { keys[e.key.toLowerCase()] = false; };
          window.addEventListener("keydown", onKeyDown);
          window.addEventListener("keyup", onKeyUp);

          function spawnPlatform(y) {
            const types = ["normal", "normal", "moving", "spring"];
            const type = types[Math.floor(Math.random() * types.length)];
            return {
              x: 20 + Math.random() * 260,
              y,
              w: 76,
              h: 12,
              type,
              vx: type === "moving" ? (Math.random() < 0.5 ? 1.8 : -1.8) : 0
            };
          }

          function resetGame() {
            player = { x: 174, y: 310, w: 28, h: 28, vx: 0, vy: 0, grounded: false };
            platforms = [{ x: 110, y: 345, w: 160, h: 14, type: "normal", vx: 0 }];
            for (let y = 280; y > -2000; y -= 62) {
              platforms.push(spawnPlatform(y));
            }
            waterY = 410;
            cameraY = 0;
            maxHeight = 0;
            lastMilestone = 0;
            gameOver = false;
            canvas.focus();
          }

          body.querySelector("#fe-restart").onclick = resetGame;
          resetGame();

          function loop() {
            if (!document.body.contains(canvas)) {
              window.removeEventListener("keydown", onKeyDown);
              window.removeEventListener("keyup", onKeyUp);
              return;
            }

            if (!gameOver) {
              if (keys["a"] || keys["arrowleft"]) player.vx = -4.2;
              else if (keys["d"] || keys["arrowright"]) player.vx = 4.2;
              else player.vx *= 0.8;

              if ((keys["w"] || keys["arrowup"] || keys[" "]) && player.grounded) {
                player.vy = -10.8;
                player.grounded = false;
              }

              player.vy += 0.42;
              player.x += player.vx;
              player.y += player.vy;

              if (player.x < -player.w) player.x = canvas.width;
              if (player.x > canvas.width) player.x = -player.w;

              player.grounded = false;
              for (const p of platforms) {
                if (p.type === "moving") {
                  p.x += p.vx;
                  if (p.x < 10 || p.x + p.w > canvas.width - 10) p.vx *= -1;
                }
                if (
                  player.vy >= 0 &&
                  player.x + player.w - 4 > p.x &&
                  player.x + 4 < p.x + p.w &&
                  player.y + player.h >= p.y &&
                  player.y + player.h <= p.y + p.h + 10
                ) {
                  player.y = p.y - player.h;
                  if (p.type === "spring") {
                    player.vy = -15.5;
                    player.grounded = false;
                  } else {
                    player.vy = 0;
                    player.grounded = true;
                  }
                }
              }

              if (player.y - cameraY < 145) {
                cameraY = player.y - 145;
              }
              const topMost = platforms[platforms.length - 1].y;
              if (topMost > cameraY - 300) {
                platforms.push(spawnPlatform(topMost - 62));
              }

              const floodSpeed = 0.85 + Math.min(1.6, maxHeight / 600);
              waterY -= floodSpeed;
              if (waterY > cameraY + 440) waterY = cameraY + 440;

              const currentM = Math.max(0, Math.floor((310 - player.y) / 10));
              if (currentM > maxHeight) {
                maxHeight = currentM;
                scoreEl.textContent = maxHeight;
                if (maxHeight > best) {
                  best = maxHeight;
                  bestEl.textContent = best;
                  try { localStorage.setItem("nika_fe_best", String(best)); } catch (e) {}
                }
                if (maxHeight - lastMilestone >= 50) {
                  lastMilestone = maxHeight;
                  NikaMascot.triggerLaugh(1500);
                }
              }

              if (player.y + player.h > waterY + 6) {
                gameOver = true;
              }
            }

            ctx.fillStyle = "#101820";
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.strokeStyle = "rgba(102, 252, 241, 0.08)";
            for (let gx = 0; gx < canvas.width; gx += 32) {
              ctx.beginPath(); ctx.moveTo(gx, 0); ctx.lineTo(gx, canvas.height); ctx.stroke();
            }

            ctx.save();
            ctx.translate(0, -cameraY);

            for (const p of platforms) {
              ctx.fillStyle = p.type === "spring" ? "#ffd166" : p.type === "moving" ? "#66fcf1" : "#80ed99";
              ctx.fillRect(p.x, p.y, p.w, p.h);
              ctx.strokeStyle = "#000";
              ctx.strokeRect(p.x, p.y, p.w, p.h);
            }

            ctx.drawImage(sprite, player.x - 2, player.y - 2, 32, 32);

            ctx.fillStyle = "rgba(0, 150, 255, 0.72)";
            ctx.fillRect(0, waterY, canvas.width, 600);
            ctx.fillStyle = "#90e0ef";
            ctx.fillRect(0, waterY, canvas.width, 5);

            ctx.restore();

            if (gameOver) {
              ctx.fillStyle = "rgba(0, 0, 0, 0.78)";
              ctx.fillRect(30, 130, 320, 115);
              ctx.strokeStyle = "#ffd166";
              ctx.strokeRect(30, 130, 320, 115);
              ctx.fillStyle = "#ffd166";
              ctx.font = "bold 20px monospace";
              ctx.fillText("FLOODED!", 138, 168);
              ctx.fillStyle = "#ffffff";
              ctx.font = "13px monospace";
              ctx.fillText(`Climbed: ${maxHeight}m  |  Best: ${best}m`, 86, 196);
              ctx.fillText("Press SPACE or RESTART", 102, 222);
            }

            animId = requestAnimationFrame(loop);
          }

          animId = requestAnimationFrame(loop);
        }
      });
    }

    const Apps = {
      /* APP 1: MY FILES */
      fileExplorer(initialFolder = "/") {
        let currentPath = initialFolder;
        let unsubscribe = null;

        WindowManager.createWindow({
          title: "My Files",
          icon: "📁",
          width: 560,
          height: 390,
          onClose() { if (unsubscribe) unsubscribe(); },
          render(body) {
            body.innerHTML = `
              <div class="toolbar">
                <button class="retro-btn small" id="fe-up">⬆ UP</button>
                <input id="fe-path" class="retro-inset" style="flex:1;padding:3px 6px;" readonly />
                <label class="retro-btn small primary" style="cursor:pointer;">
                  + FILES <input type="file" id="fe-pick-files" multiple hidden />
                </label>
                <label class="retro-btn small" style="cursor:pointer;">
                  + FOLDER <input type="file" id="fe-pick-folder" webkitdirectory multiple hidden />
                </label>
              </div>
              <div style="font-size:11px;color:var(--text-muted);">
                Tip: Drag & drop local files anywhere below. Files placed in <strong>/Games</strong> become playable in Arcade Deck!
              </div>
              <div id="fe-grid" class="retro-inset file-grid"></div>
            `;

            const grid = body.querySelector("#fe-grid");
            const pathInput = body.querySelector("#fe-path");

            const renderDir = () => {
              pathInput.value = currentPath;
              grid.innerHTML = "";
              const dir = VFS[currentPath];
              if (!dir || dir.type !== "dir") return;

              dir.children.forEach(name => {
                const full = currentPath === "/" ? `/${name}` : `${currentPath}/${name}`;
                const item = VFS[full];
                if (!item) return;

                const card = document.createElement("div");
                card.className = "file-card";
                const isDir = item.type === "dir";
                const glyph = isDir ? "📂" : currentPath === "/Games" ? "🕹️" : "📄";
                card.innerHTML = `
                  <div style="font-size:26px;">${glyph}</div>
                  <div style="font-weight:bold;margin-top:4px;">${name}</div>
                  ${!isDir ? `<button class="retro-btn small danger" style="margin-top:4px;" data-del="${name}">DEL</button>` : ""}
                `;

                card.addEventListener("dblclick", () => {
                  if (isDir) {
                    currentPath = full;
                    renderDir();
                  } else {
                    openFileByItem(currentPath, name);
                  }
                });

                const delBtn = card.querySelector("[data-del]");
                if (delBtn) {
                  delBtn.onclick = e => {
                    e.stopPropagation();
                    deleteVFSFile(currentPath, name);
                  };
                }
                grid.appendChild(card);
              });
            };

            const ingestLocalFiles = fileList => {
              const targetFolder = currentPath === "/" ? "/Documents" : currentPath;
              Array.from(fileList).forEach(file => {
                const reader = new FileReader();
                const isBinary = file.type.startsWith("image/") || file.type.startsWith("audio/") || file.type.startsWith("video/") || file.type === "application/pdf";
                reader.onload = () => {
                  writeVFSFile(targetFolder, file.name, reader.result, file.type || "text/plain");
                  NikaMascot.triggerLaugh(1500);
                };
                if (isBinary) reader.readAsDataURL(file);
                else reader.readAsText(file);
              });
            };

            body.querySelector("#fe-up").onclick = () => {
              if (currentPath !== "/") {
                currentPath = "/";
                renderDir();
              }
            };
            body.querySelector("#fe-pick-files").onchange = e => ingestLocalFiles(e.target.files);
            body.querySelector("#fe-pick-folder").onchange = e => ingestLocalFiles(e.target.files);

            grid.addEventListener("dragover", e => { e.preventDefault(); grid.style.outline = "2px dashed var(--accent)"; });
            grid.addEventListener("dragleave", () => { grid.style.outline = "none"; });
            grid.addEventListener("drop", e => {
              e.preventDefault();
              grid.style.outline = "none";
              if (e.dataTransfer.files.length) ingestLocalFiles(e.dataTransfer.files);
            });

            unsubscribe = onFileChanged(() => renderDir());
            renderDir();
          }
        });
      },

      /* APP 2: SWEEPPAD */
      textEditor(initial = { folderPath: "/Documents", fileName: "untitled.txt", content: "" }) {
        let folderPath = initial.folderPath || "/Documents";
        let fileName = initial.fileName || "untitled.txt";
        let dirty = false;

        WindowManager.createWindow({
          title: `SweepPad - ${fileName}`,
          icon: "📝",
          width: 540,
          height: 400,
          onClose() {
            if (dirty) {
              unsavedEditorsCount = Math.max(0, unsavedEditorsCount - 1);
            }
          },
          render(body, win) {
            body.innerHTML = `
              <div class="toolbar">
                <select id="sp-folder" class="retro-inset" style="padding:3px;">
                  <option value="/Documents">/Documents</option>
                  <option value="/Games">/Games</option>
                </select>
                <input id="sp-name" class="retro-inset" style="width:150px;padding:3px 6px;" value="${fileName}" />
                <button class="retro-btn small primary" id="sp-save">💾 SAVE</button>
                <button class="retro-btn small" id="sp-run-game">🕹️ RUN AS GAME</button>
                <button class="retro-btn small" id="sp-download">⬇ EXPORT</button>
              </div>
              <textarea id="sp-area" class="retro-inset" style="flex:1;resize:none;padding:8px;font-family:monospace;font-size:13px;"></textarea>
            `;

            const folderSel = body.querySelector("#sp-folder");
            const nameInput = body.querySelector("#sp-name");
            const area = body.querySelector("#sp-area");

            folderSel.value = folderPath;
            area.value = initial.content || "";

            const setDirty = val => {
              if (val && !dirty) unsavedEditorsCount++;
              if (!val && dirty) unsavedEditorsCount = Math.max(0, unsavedEditorsCount - 1);
              dirty = val;
              win.setTitle(`SweepPad - ${nameInput.value}${dirty ? "*" : ""}`);
              if (!dirty && window.pendingUpdateVersion) {
                document.getElementById("update-banner").classList.remove("hidden");
              }
            };

            area.addEventListener("input", () => setDirty(true));
            nameInput.addEventListener("input", () => setDirty(true));

            body.querySelector("#sp-save").onclick = () => {
              folderPath = folderSel.value;
              fileName = nameInput.value.trim() || "untitled.txt";
              const mime = fileName.endsWith(".html") ? "text/html" : fileName.endsWith(".js") ? "text/javascript" : "text/plain";
              writeVFSFile(folderPath, fileName, area.value, mime);
              setDirty(false);
              NikaMascot.triggerLaugh(1400);
            };

            body.querySelector("#sp-run-game").onclick = () => {
              let gName = nameInput.value.trim() || "Custom_Game.html";
              if (!gName.endsWith(".html") && !gName.endsWith(".js")) gName += ".html";
              nameInput.value = gName;
              folderSel.value = "/Games";
              folderPath = "/Games";
              fileName = gName;
              writeVFSFile("/Games", gName, area.value, gName.endsWith(".js") ? "text/javascript" : "text/html");
              setDirty(false);
              launchCustomGameWindow(`/Games/${gName}`, gName);
            };

            body.querySelector("#sp-download").onclick = () => {
              const blob = new Blob([area.value], { type: "text/plain" });
              const a = document.createElement("a");
              a.href = URL.createObjectURL(blob);
              a.download = nameInput.value.trim() || "document.txt";
              a.click();
            };
          }
        });
      },

      /* APP 3: CALC-64 */
      calculator() {
        WindowManager.createWindow({
          title: "Calc-64",
          icon: "🧮",
          width: 280,
          height: 360,
          render(body) {
            body.innerHTML = `
              <div id="calc-disp" class="retro-inset calc-display">0</div>
              <div class="calc-grid">
                ${["7","8","9","/","4","5","6","*","1","2","3","-","C","0","=","+"].map(
                  k => `<button class="retro-btn" data-k="${k}">${k}</button>`
                ).join("")}
              </div>
            `;
            const disp = body.querySelector("#calc-disp");
            let expr = "";
            body.querySelectorAll("[data-k]").forEach(btn => {
              btn.onclick = () => {
                const k = btn.dataset.k;
                if (k === "C") { expr = ""; disp.textContent = "0"; }
                else if (k === "=") {
                  try {
                    if (/^[0-9+\-*/.() ]+$/.test(expr)) {
                      expr = String(Function(`"use strict"; return (${expr})`)());
                      disp.textContent = expr;
                    }
                  } catch (e) { disp.textContent = "ERR"; expr = ""; }
                } else {
                  expr += k;
                  disp.textContent = expr;
                }
              };
            });
          }
        });
      },

      /* APP 4: PIXELVIEW */
      imageViewer(initialSrc = "", initialName = "No Image") {
        WindowManager.createWindow({
          title: `PixelView - ${initialName}`,
          icon: "🖼️",
          width: 500,
          height: 390,
          render(body, win) {
            let zoom = 1;
            let rot = 0;
            let pix = false;
            body.innerHTML = `
              <div class="toolbar">
                <label class="retro-btn small primary" style="cursor:pointer;">
                  OPEN <input type="file" id="pv-open" accept="image/*" hidden />
                </label>
                <button class="retro-btn small" id="pv-zin">ZOOM +</button>
                <button class="retro-btn small" id="pv-zout">ZOOM -</button>
                <button class="retro-btn small" id="pv-rot">ROTATE 90°</button>
                <button class="retro-btn small" id="pv-pix">PIXELATE</button>
              </div>
              <div class="retro-inset" style="flex:1;overflow:auto;display:flex;align-items:center;justify-content:center;background:#111;">
                <img id="pv-img" style="max-width:90%;max-height:90%;transition:transform 0.15s;" />
              </div>
            `;
            const img = body.querySelector("#pv-img");
            const updateTransform = () => {
              img.style.transform = `scale(${zoom}) rotate(${rot}deg)`;
              img.style.imageRendering = pix ? "pixelated" : "auto";
            };
            if (initialSrc) img.src = initialSrc;

            body.querySelector("#pv-open").onchange = e => {
              const f = e.target.files[0];
              if (!f) return;
              const r = new FileReader();
              r.onload = () => {
                img.src = r.result;
                zoom = 1; rot = 0; updateTransform();
                win.setTitle(`PixelView - ${f.name}`);
                NikaMascot.triggerLaugh(1400);
              };
              r.readAsDataURL(f);
            };
            body.querySelector("#pv-zin").onclick = () => { zoom = Math.min(4, zoom + 0.25); updateTransform(); };
            body.querySelector("#pv-zout").onclick = () => { zoom = Math.max(0.25, zoom - 0.25); updateTransform(); };
            body.querySelector("#pv-rot").onclick = () => { rot = (rot + 90) % 360; updateTransform(); };
            body.querySelector("#pv-pix").onclick = () => { pix = !pix; updateTransform(); };
          }
        });
      },

      /* APP 5: BOOMBOX */
      mediaPlayer(initialSrc = "", initialName = "No Media", mime = "") {
        WindowManager.createWindow({
          title: `BoomBox - ${initialName}`,
          icon: "🎵",
          width: 460,
          height: 340,
          render(body, win) {
            body.innerHTML = `
              <div class="toolbar">
                <label class="retro-btn small primary" style="cursor:pointer;">
                  OPEN AUDIO / VIDEO <input type="file" id="bb-open" accept="audio/*,video/*" hidden />
                </label>
                <span id="bb-label" style="font-size:11px;font-weight:bold;">${initialName}</span>
              </div>
              <div id="bb-stage" class="retro-inset" style="flex:1;display:flex;align-items:center;justify-content:center;background:#0b0c10;padding:8px;"></div>
            `;
            const stage = body.querySelector("#bb-stage");
            const loadMedia = (src, name, type) => {
              stage.innerHTML = "";
              if (!src) {
                stage.innerHTML = `<div style="color:#66fcf1;text-align:center;">Select an MP3, WAV, OGG, MP4, or WebM file to play.</div>`;
                return;
              }
              const isVideo = type.startsWith("video/") || /\.(mp4|webm)$/.test(name.toLowerCase());
              const el = document.createElement(isVideo ? "video" : "audio");
              el.src = src;
              el.controls = true;
              el.autoplay = true;
              el.style.width = "100%";
              if (isVideo) el.style.maxHeight = "100%";
              stage.appendChild(el);
              body.querySelector("#bb-label").textContent = name;
              win.setTitle(`BoomBox - ${name}`);
              NikaMascot.triggerLaugh(1500);
            };
            loadMedia(initialSrc, initialName, mime);

            body.querySelector("#bb-open").onchange = e => {
              const f = e.target.files[0];
              if (!f) return;
              loadMedia(URL.createObjectURL(f), f.name, f.type);
            };
          }
        });
      },

      /* APP 6: DOCREADER */
      pdfViewer(initialSrc = "", initialName = "No PDF Selected") {
        WindowManager.createWindow({
          title: `DocReader - ${initialName}`,
          icon: "📕",
          width: 560,
          height: 420,
          render(body, win) {
            body.innerHTML = `
              <div class="toolbar">
                <label class="retro-btn small primary" style="cursor:pointer;">
                  OPEN PDF <input type="file" id="pdf-open" accept="application/pdf" hidden />
                </label>
                <a id="pdf-tab" class="retro-btn small hidden" target="_blank" rel="noopener">OPEN IN NEW TAB</a>
              </div>
              <div id="pdf-stage" class="retro-inset" style="flex:1;display:flex;align-items:center;justify-content:center;"></div>
            `;
            const stage = body.querySelector("#pdf-stage");
            const tabLink = body.querySelector("#pdf-tab");

            const renderPdf = (src, name) => {
              if (!src) {
                stage.innerHTML = `<div style="padding:16px;text-align:center;">Open a local PDF document from your Chromebook or Windows PC.</div>`;
                return;
              }
              stage.innerHTML = `<embed src="${src}" type="application/pdf" width="100%" height="100%" />`;
              tabLink.href = src;
              tabLink.classList.remove("hidden");
              win.setTitle(`DocReader - ${name}`);
              NikaMascot.triggerLaugh(1500);
            };
            renderPdf(initialSrc, initialName);

            body.querySelector("#pdf-open").onchange = e => {
              const f = e.target.files[0];
              if (!f) return;
              renderPdf(URL.createObjectURL(f), f.name);
            };
          }
        });
      },

      /* APP 7: CONTROL DECK */
      settings() {
        WindowManager.createWindow({
          title: "Control Deck",
          icon: "⚙️",
          width: 450,
          height: 410,
          render(body) {
            body.innerHTML = `
              <div class="retro-inset" style="padding:10px;display:flex;flex-direction:column;gap:10px;">
                <div>
                  <strong>COLOR THEME:</strong><br/>
                  <select id="set-theme" class="retro-inset" style="width:100%;padding:4px;margin-top:4px;">
                    <option value="theme-classic">Classic 90s Console Grey</option>
                    <option value="theme-midnight">Midnight Arcade Neon</option>
                    <option value="theme-jungle">Nika Jungle Swirl</option>
                    <option value="theme-gameboy">Pocket Handheld Green</option>
                  </select>
                </div>
                <div>
                  <strong>WALLPAPER STYLE:</strong><br/>
                  <select id="set-wp-mode" class="retro-inset" style="width:100%;padding:4px;margin-top:4px;">
                    <option value="pattern-grid">Retro Pixel Grid</option>
                    <option value="pattern-checker">Checkerboard Tiles</option>
                    <option value="solid">Solid Color</option>
                    <option value="custom">Custom Uploaded Image</option>
                  </select>
                </div>
                <div style="display:flex;align-items:center;gap:10px;">
                  <label><strong>DESKTOP COLOR:</strong> <input type="color" id="set-wp-color" /></label>
                  <label class="retro-btn small" style="cursor:pointer;">
                    UPLOAD WALLPAPER <input type="file" id="set-wp-file" accept="image/*" hidden />
                  </label>
                </div>
                <div>
                  <label style="font-weight:bold;cursor:pointer;">
                    <input type="checkbox" id="set-scanlines" /> ENABLE CRT SCANLINES
                  </label>
                </div>
                <hr style="width:100%;" />
                <div>
                  <strong>SYSTEM BUILD:</strong> ${CURRENT_BUILD} (Auto-checks every 45s)<br/>
                  <button class="retro-btn small primary" id="set-update-btn" style="margin-top:6px;">CHECK FOR UPDATES NOW</button>
                </div>
              </div>
            `;

            const themeSel = body.querySelector("#set-theme");
            const wpMode = body.querySelector("#set-wp-mode");
            const wpColor = body.querySelector("#set-wp-color");
            const scanChk = body.querySelector("#set-scanlines");

            themeSel.value = Settings.theme;
            wpMode.value = Settings.wallpaperMode;
            wpColor.value = Settings.wallpaperColor;
            scanChk.checked = Settings.scanlines;

            themeSel.onchange = () => { Settings.theme = themeSel.value; applySettings(); };
            wpMode.onchange = () => { Settings.wallpaperMode = wpMode.value; applySettings(); };
            wpColor.onchange = () => { Settings.wallpaperColor = wpColor.value; applySettings(); };
            scanChk.onchange = () => { Settings.scanlines = scanChk.checked; applySettings(); };

            body.querySelector("#set-wp-file").onchange = e => {
              const f = e.target.files[0];
              if (!f) return;
              const r = new FileReader();
              r.onload = () => {
                Settings.wallpaperImage = r.result;
                Settings.wallpaperMode = "custom";
                wpMode.value = "custom";
                applySettings();
                NikaMascot.triggerLaugh(1500);
              };
              r.readAsDataURL(f);
            };

            body.querySelector("#set-update-btn").onclick = () => checkForUpdates(true);
          }
        });
      },

      /* APP 8: ARCADE DECK */
      gameLauncher() {
        let unsubscribe = null;
        let savedLinks = (() => {
          try {
            return JSON.parse(localStorage.getItem(STORAGE_KEYS.GAME_LINKS)) || [
              { title: "2048 (GitHub Pages)", url: "https://play2048.co/" }
            ];
          } catch (e) { return []; }
        })();

        const saveLinks = () => {
          try { localStorage.setItem(STORAGE_KEYS.GAME_LINKS, JSON.stringify(savedLinks)); } catch (e) {}
        };

        WindowManager.createWindow({
          title: "Arcade Deck",
          icon: "🎮",
          width: 620,
          height: 450,
          onClose() { if (unsubscribe) unsubscribe(); },
          render(body) {
            body.innerHTML = `
              <div class="toolbar">
                <label class="retro-btn small primary" style="cursor:pointer;">
                  + IMPORT GAME CODE (.HTML / .JS)
                  <input type="file" id="ad-import-code" accept=".html,.htm,.js" multiple hidden />
                </label>
                <button class="retro-btn small" id="ad-new-code">+ NEW GAME IN SWEEPPAD</button>
              </div>
              <div style="font-size:11px;color:var(--text-muted);">
                Drop any <strong>.html</strong> or <strong>.js</strong> file here (or save to <strong>/Games</strong> in SweepPad). Edits hot-reload automatically!
              </div>
              <div id="ad-dropzone" class="retro-inset" style="flex:1;overflow:auto;padding:8px;display:flex;flex-direction:column;gap:12px;">
                <div>
                  <strong>CARTRIDGES (/Games & Built-In):</strong>
                  <div id="ad-cartridges" class="arcade-grid" style="margin-top:6px;"></div>
                </div>
                <div>
                  <strong>EXTERNAL GITHUB PAGES LINKS:</strong>
                  <div style="display:flex;gap:4px;margin:6px 0;">
                    <input id="ad-link-title" class="retro-inset" placeholder="Game Name" style="width:140px;padding:3px;" />
                    <input id="ad-link-url" class="retro-inset" placeholder="https://username.github.io/game/" style="flex:1;padding:3px;" />
                    <button class="retro-btn small" id="ad-add-link">ADD LINK</button>
                  </div>
                  <div id="ad-links" class="arcade-grid"></div>
                </div>
              </div>
            `;

            const cartGrid = body.querySelector("#ad-cartridges");
            const linkGrid = body.querySelector("#ad-links");
            const dropzone = body.querySelector("#ad-dropzone");

            const renderDeck = () => {
              cartGrid.innerHTML = "";

              // 1. Built-in Nika: Flood Escape
              const feCard = document.createElement("div");
              feCard.className = "game-card";
              feCard.innerHTML = `
                <div>
                  <span class="game-badge">BUILT-IN EXCLUSIVE</span>
                  <div style="font-weight:bold;margin-top:4px;">🌊 Nika: Flood Escape</div>
                  <div style="font-size:11px;color:var(--text-muted);">Jump platform-to-platform upward before the flood catches Nika!</div>
                </div>
                <div class="game-card-actions">
                  <button class="retro-btn small primary" id="play-fe">▶ PLAY</button>
                </div>
              `;
              feCard.querySelector("#play-fe").onclick = launchFloodEscapeWindow;
              cartGrid.appendChild(feCard);

              // 2. Dynamic /Games Folder Code Cartridges
              const gamesDir = VFS["/Games"];
              if (gamesDir && Array.isArray(gamesDir.children)) {
                gamesDir.children.forEach(fileName => {
                  const lower = fileName.toLowerCase();
                  if (!lower.endsWith(".html") && !lower.endsWith(".js")) return;
                  const fullPath = `/Games/${fileName}`;
                  const entry = VFS[fullPath];
                  if (!entry) return;

                  const card = document.createElement("div");
                  card.className = "game-card";
                  card.innerHTML = `
                    <div>
                      <span class="game-badge live">LIVE /Games CODE</span>
                      <div style="font-weight:bold;margin-top:4px;">🕹️ ${fileName}</div>
                      <div style="font-size:11px;color:var(--text-muted);">${entry.content.length} chars — Live-synced with SweepPad</div>
                    </div>
                    <div class="game-card-actions">
                      <button class="retro-btn small primary" data-play>▶ PLAY</button>
                      <button class="retro-btn small" data-edit>✏️ EDIT CODE</button>
                      <button class="retro-btn small danger" data-del>X</button>
                    </div>
                  `;
                  card.querySelector("[data-play]").onclick = () => launchCustomGameWindow(fullPath, fileName);
                  card.querySelector("[data-edit]").onclick = () => Apps.textEditor({ folderPath: "/Games", fileName, content: entry.content });
                  card.querySelector("[data-del]").onclick = () => deleteVFSFile("/Games", fileName);
                  cartGrid.appendChild(card);
                });
              }

              // 3. GitHub Pages Links
              linkGrid.innerHTML = "";
              savedLinks.forEach((item, idx) => {
                const card = document.createElement("div");
                card.className = "game-card";
                card.innerHTML = `
                  <div>
                    <span class="game-badge">WEB LINK</span>
                    <div style="font-weight:bold;margin-top:4px;">🌐 ${item.title}</div>
                    <div style="font-size:10px;color:var(--text-muted);word-break:break-all;">${item.url}</div>
                  </div>
                  <div class="game-card-actions">
                    <button class="retro-btn small primary" data-launch>▶ LAUNCH</button>
                    <a class="retro-btn small" href="${item.url}" target="_blank" rel="noopener">↗ TAB</a>
                    <button class="retro-btn small danger" data-rm>X</button>
                  </div>
                `;
                card.querySelector("[data-launch]").onclick = () => {
                  WindowManager.createWindow({
                    title: item.title,
                    icon: "🌐",
                    width: 620,
                    height: 450,
                    render(gBody) {
                      gBody.innerHTML = `
                        <div class="toolbar" style="justify-content:space-between;">
                          <span style="font-size:11px;">If a site blocks embedding on school Wi-Fi, open in a tab:</span>
                          <a class="retro-btn small primary" href="${item.url}" target="_blank" rel="noopener">OPEN IN NEW TAB ↗</a>
                        </div>
                        <iframe src="${item.url}" class="retro-inset" style="flex:1;width:100%;"></iframe>
                      `;
                    }
                  });
                };
                card.querySelector("[data-rm]").onclick = () => {
                  savedLinks.splice(idx, 1);
                  saveLinks();
                  renderDeck();
                };
                linkGrid.appendChild(card);
              });
            };

            const importGameFiles = files => {
              Array.from(files).forEach(file => {
                if (!/\.(html|htm|js)$/i.test(file.name)) return;
                const reader = new FileReader();
                reader.onload = () => {
                  const mime = file.name.toLowerCase().endsWith(".js") ? "text/javascript" : "text/html";
                  writeVFSFile("/Games", file.name, reader.result, mime);
                  NikaMascot.triggerLaugh(1800);
                };
                reader.readAsText(file);
              });
            };

            body.querySelector("#ad-import-code").onchange = e => importGameFiles(e.target.files);
            body.querySelector("#ad-new-code").onclick = () => {
              Apps.textEditor({
                folderPath: "/Games",
                fileName: "My_New_Game.html",
                content: EXAMPLE_CUSTOM_GAME_HTML
              });
            };

            body.querySelector("#ad-add-link").onclick = () => {
              const title = body.querySelector("#ad-link-title").value.trim();
              const url = body.querySelector("#ad-link-url").value.trim();
              if (!title || !url) return;
              savedLinks.push({ title, url });
              saveLinks();
              body.querySelector("#ad-link-title").value = "";
              body.querySelector("#ad-link-url").value = "";
              renderDeck();
            };

            dropzone.addEventListener("dragover", e => { e.preventDefault(); dropzone.style.outline = "2px dashed var(--accent)"; });
            dropzone.addEventListener("dragleave", () => { dropzone.style.outline = "none"; });
            dropzone.addEventListener("drop", e => {
              e.preventDefault();
              dropzone.style.outline = "none";
              if (e.dataTransfer.files.length) importGameFiles(e.dataTransfer.files);
            });

            unsubscribe = onFileChanged(path => {
              if (path.startsWith("/Games")) renderDeck();
            });

            renderDeck();
          }
        });
      }
    };

    /* --------------------------------------------------------------------------
       6. DESKTOP ICONS, START MENU, CLOCK & 45-SECOND AUTO-UPDATER
       -------------------------------------------------------------------------- */
    const AppRegistry = [
      { id: "files", name: "My Files", icon: "📁", launch: () => Apps.fileExplorer("/") },
      { id: "arcade", name: "Arcade Deck", icon: "🎮", launch: () => Apps.gameLauncher() },
      { id: "flood", name: "Flood Escape", icon: "🌊", launch: () => launchFloodEscapeWindow() },
      { id: "editor", name: "SweepPad", icon: "📝", launch: () => Apps.textEditor() },
      { id: "calc", name: "Calc-64", icon: "🧮", launch: () => Apps.calculator() },
      { id: "viewer", name: "PixelView", icon: "🖼️", launch: () => Apps.imageViewer() },
      { id: "media", name: "BoomBox", icon: "🎵", launch: () => Apps.mediaPlayer() },
      { id: "pdf", name: "DocReader", icon: "📕", launch: () => Apps.pdfViewer() },
      { id: "settings", name: "Control Deck", icon: "⚙️", launch: () => Apps.settings() }
    ];

    function initDesktopAndStart() {
      const desktopIcons = document.getElementById("desktop-icons");
      const startList = document.getElementById("start-app-list");
      const startMenu = document.getElementById("start-menu");

      AppRegistry.forEach(app => {
        const dIcon = document.createElement("div");
        dIcon.className = "desktop-icon";
        dIcon.innerHTML = `<div class="icon-glyph">${app.icon}</div><div class="icon-label">${app.name}</div>`;
        dIcon.ondblclick = () => app.launch();
        dIcon.onclick = () => {
          document.querySelectorAll(".desktop-icon").forEach(el => el.classList.remove("selected"));
          dIcon.classList.add("selected");
        };
        desktopIcons.appendChild(dIcon);

        const sItem = document.createElement("button");
        sItem.className = "retro-btn start-app-item";
        sItem.innerHTML = `<span>${app.icon}</span> <span>${app.name}</span>`;
        sItem.onclick = () => {
          startMenu.classList.add("hidden");
          app.launch();
        };
        startList.appendChild(sItem);
      });

      document.getElementById("btn-start").onclick = e => {
        e.stopPropagation();
        startMenu.classList.toggle("hidden");
      };
      document.getElementById("nika-pill").onclick = () => NikaMascot.triggerLaugh(2000);

      document.addEventListener("click", e => {
        if (!e.target.closest("#start-menu") && !e.target.closest("#btn-start")) {
          startMenu.classList.add("hidden");
        }
      });

      document.getElementById("btn-check-update").onclick = () => {
        startMenu.classList.add("hidden");
        checkForUpdates(true);
      };
      document.getElementById("btn-reboot-os").onclick = () => location.reload();
    }

    function startClock() {
      const update = () => {
        const now = new Date();
        document.getElementById("clock-time").textContent = now.toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" });
        document.getElementById("clock-date").textContent = now.toLocaleDateString();
      };
      update();
      setInterval(update, 1000);
    }

    async function checkForUpdates(manual = false) {
      try {
        const res = await fetch(`version.json?t=${Date.now()}`, { cache: "no-store" });
        if (!res.ok) {
          if (manual) NikaMascot.triggerLaugh(1400);
          return;
        }
        const data = await res.json();
        const latest = data.version;

        if (latest && latest !== CURRENT_BUILD) {
          if (sessionStorage.getItem(STORAGE_KEYS.RELOAD_LOCK) === latest) return;
          window.pendingUpdateVersion = latest;
          if (unsavedEditorsCount > 0) {
            document.getElementById("update-banner").classList.remove("hidden");
          } else {
            sessionStorage.setItem(STORAGE_KEYS.RELOAD_LOCK, latest);
            const url = new URL(window.location.href);
            url.searchParams.set("v", latest);
            window.location.replace(url.toString());
          }
        } else if (manual) {
          NikaMascot.triggerLaugh(1500);
        }
      } catch (e) {
        if (manual) NikaMascot.triggerLaugh(1400);
      }
    }

    document.getElementById("btn-reload-now").onclick = () => {
      if (window.pendingUpdateVersion) {
        sessionStorage.setItem(STORAGE_KEYS.RELOAD_LOCK, window.pendingUpdateVersion);
      }
      location.reload();
    };
    document.getElementById("btn-dismiss-update").onclick = () => {
      document.getElementById("update-banner").classList.add("hidden");
    };

    /* --------------------------------------------------------------------------
       7. BOOT SEQUENCE
       -------------------------------------------------------------------------- */
    function runBootSequence() {
      applySettings();
      NikaMascot.startAnimationLoop();
      initDesktopAndStart();
      startClock();

      const bar = document.getElementById("boot-progress-bar");
      const status = document.getElementById("boot-status");
      const log = document.getElementById("boot-log");

      const steps = [
        { pct: 35, msg: "MOUNTING /Games CARTRIDGE BUS...", line: "> VIRTUAL DRIVE & /Games READY" },
        { pct: 70, msg: "LOADING CHROMEBOOK WINDOW MANAGER...", line: "> CRT SCANLINES & 8 APPS LOADED" },
        { pct: 100, msg: "READY! NIKA SAYS HELLO!", line: "> BOOT COMPLETE!" }
      ];

      steps.forEach((step, idx) => {
        setTimeout(() => {
          bar.style.width = `${step.pct}%`;
          status.textContent = step.msg;
          const div = document.createElement("div");
          div.textContent = step.line;
          log.appendChild(div);
          if (step.pct === 100) {
            NikaMascot.triggerLaugh(2600);
          }
        }, (idx + 1) * 550);
      });

      setTimeout(() => {
        document.getElementById("boot-screen").classList.add("hidden");
      }, 2400);

      setInterval(() => checkForUpdates(false), 45000);
    }

    window.addEventListener("DOMContentLoaded", runBootSequence);
  </script>
</body>
</html>
