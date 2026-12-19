<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <meta name="theme-color" content="#000000" />
  <title>root@github:~/x0kushal — Live Hacker Scroll Profile</title>
  <meta name="description" content="Pure black and green scroll-driven GitHub profile page with built-in live theme editor and GitHub README SVG exporter." />
  <style>
    /* =====================================================================
       1. THEME VARIABLES (Pure Black Background + Phosphor Green Text)
       Tip: You can change colors easily here OR inside the live [EDIT] drawer.
       ===================================================================== */
    :root {
      --bg: #000000;
      --bg-alt: #020603;
      --panel: #040b06;
      --panel-hover: #07130a;
      --border: #133b1d;
      --border-strong: #00ff41;
      --text: #b9f7c6;          /* Soft phosphor green for high readability on black */
      --text-bright: #00ff41;   /* Classic bright hacker green */
      --text-muted: #569964;    /* Secondary terminal green */
      --accent: #00ff41;        /* Primary neon green accent */
      --accent-rgb: 0, 255, 65;
      --glow-strength: 1;
      --scanline-opacity: 0.14;
      --rain-opacity: 0.16;
      --anim-duration: 0.72s;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      --max-w: 1120px;
      --nav-h: 56px;
      --ease-smooth: cubic-bezier(0.22, 1, 0.36, 1);
      --radius: 6px;
    }

    /* =====================================================================
       2. RESET & BASE STYLES
       ===================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      background: var(--bg);
      color: var(--text);
      font-family: var(--font-mono);
      font-size: 16px;
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      overflow-x: clip;
    }

    body {
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      overflow-x: clip;
      line-height: 1.65;
      position: relative;
    }

    ::selection {
      background: var(--accent);
      color: #000000;
    }

    a {
      color: var(--accent);
      text-decoration: none;
      transition: opacity 0.2s ease, text-shadow 0.2s ease, border-color 0.2s ease;
    }

    a:hover, a:focus-visible {
      text-shadow: 0 0 calc(10px * var(--glow-strength)) rgba(var(--accent-rgb), 0.7);
      outline: none;
    }

    button, input, textarea, select {
      font-family: inherit;
      color: inherit;
    }

    button:focus-visible, input:focus-visible, textarea:focus-visible, select:focus-visible, a:focus-visible {
      outline: 2px solid var(--accent);
      outline-offset: 2px;
    }

    img {
      max-width: 100%;
      display: block;
    }

    /* Ambient layers: Matrix rain canvas, CRT scanlines, radial vignette */
    #matrix-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 0;
      pointer-events: none;
      opacity: var(--rain-opacity);
      transition: opacity 0.4s ease;
    }

    .crt-overlay {
      position: fixed;
      inset: 0;
      z-index: 900;
      pointer-events: none;
      background: repeating-linear-gradient(
        to bottom,
        rgba(0, 0, 0, 0) 0px,
        rgba(0, 0, 0, 0) 2px,
        rgba(var(--accent-rgb), 0.08) 3px,
        rgba(0, 0, 0, 0.35) 4px
      );
      opacity: var(--scanline-opacity);
      transition: opacity 0.3s ease;
    }

    .vignette-overlay {
      position: fixed;
      inset: 0;
      z-index: 1;
      pointer-events: none;
      background: radial-gradient(circle at center, transparent 42%, rgba(0, 0, 0, 0.72) 100%);
    }

    /* Subtle cursor spotlight (desktop only) */
    .cursor-glow {
      position: fixed;
      width: 340px;
      height: 340px;
      border-radius: 50%;
      pointer-events: none;
      z-index: 2;
      transform: translate3d(-999px, -999px, 0);
      background: radial-gradient(circle, rgba(var(--accent-rgb), 0.09) 0%, rgba(var(--accent-rgb), 0) 70%);
      opacity: 0;
      transition: opacity 0.35s ease;
      will-change: transform;
    }

    /* =====================================================================
       3. TOP STICKY HUD + SCROLL PROGRESS BAR
       ===================================================================== */
    .scroll-track {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      height: 3px;
      background: rgba(var(--accent-rgb), 0.1);
      z-index: 1000;
    }

    .scroll-bar {
      height: 100%;
      width: 100%;
      background: var(--accent);
      box-shadow: 0 0 calc(12px * var(--glow-strength)) rgba(var(--accent-rgb), 0.9);
      transform-origin: left center;
      transform: scaleX(0);
      will-change: transform;
    }

    .hud-nav {
      position: fixed;
      top: 3px;
      left: 0;
      right: 0;
      height: var(--nav-h);
      z-index: 990;
      background: rgba(0, 0, 0, 0.78);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 clamp(14px, 3vw, 32px);
      gap: 12px;
    }

    .hud-brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--accent);
      letter-spacing: 0.03em;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 calc(8px * var(--glow-strength)) rgba(var(--accent-rgb), 0.95);
      flex-shrink: 0;
      animation: pulseDot 2.2s ease-in-out infinite;
    }

    @keyframes pulseDot {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.35; transform: scale(0.85); }
    }

    .hud-links {
      display: flex;
      align-items: center;
      gap: 6px;
      list-style: none;
    }

    .hud-links a {
      display: inline-flex;
      align-items: center;
      padding: 6px 10px;
      font-size: 0.78rem;
      color: var(--text-muted);
      border: 1px solid transparent;
      border-radius: 4px;
      letter-spacing: 0.04em;
      transition: color 0.2s ease, border-color 0.2s ease, background 0.2s ease;
    }

    .hud-links a:hover,
    .hud-links a.active {
      color: var(--accent);
      border-color: var(--border);
      background: rgba(var(--accent-rgb), 0.06);
    }

    .hud-telemetry {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 0.75rem;
      color: var(--text-muted);
      white-space: nowrap;
    }

    .hud-pct {
      color: var(--accent);
      font-weight: 700;
      min-width: 38px;
      text-align: right;
      font-variant-numeric: tabular-nums;
    }

    .nav-toggle {
      display: none;
      background: transparent;
      border: 1px solid var(--border);
      color: var(--accent);
      padding: 6px 10px;
      border-radius: 4px;
      font-size: 0.8rem;
      cursor: pointer;
      min-height: 36px;
    }

    /* =====================================================================
       4. SUPER-SMOOTH SCROLL ANIMATION UTILITIES
       Easy to use on ANY HTML element:
         data-reveal="up" | "down" | "left" | "right" | "scale" | "blur"
         data-delay="0" | "80" | "160" | "240" | ... (milliseconds)
       All animations use GPU-only properties (transform, opacity, filter).
       ===================================================================== */
    [data-reveal] {
      opacity: 0;
      transition:
        opacity var(--anim-duration) var(--ease-smooth),
        transform var(--anim-duration) var(--ease-smooth),
        filter var(--anim-duration) var(--ease-smooth);
      transition-delay: var(--delay, 0ms);
      will-change: transform, opacity;
    }

    [data-reveal="up"]    { transform: translate3d(0, 38px, 0); }
    [data-reveal="down"]  { transform: translate3d(0, -34px, 0); }
    [data-reveal="left"]  { transform: translate3d(-42px, 0, 0); }
    [data-reveal="right"] { transform: translate3d(42px, 0, 0); }
    [data-reveal="scale"] { transform: scale3d(0.92, 0.92, 1) translate3d(0, 20px, 0); }
    [data-reveal="blur"]  { transform: translate3d(0, 24px, 0); filter: blur(6px); }

    [data-reveal].is-visible {
      opacity: 1;
      transform: translate3d(0, 0, 0) scale3d(1, 1, 1);
      filter: blur(0);
    }

    /* Terminal cursor blink */
    .cursor-blink {
      display: inline-block;
      width: 0.56em;
      height: 1.05em;
      background: var(--accent);
      vertical-align: -0.15em;
      margin-left: 4px;
      box-shadow: 0 0 calc(8px * var(--glow-strength)) rgba(var(--accent-rgb), 0.75);
      animation: blinkCursor 1s step-end infinite;
    }

    @keyframes blinkCursor {
      0%, 49% { opacity: 1; }
      50%, 100% { opacity: 0; }
    }

    /* =====================================================================
       5. LAYOUT CONTAINERS & TERMINAL WINDOWS
       ===================================================================== */
    main {
      position: relative;
      z-index: 3;
      padding-top: var(--nav-h);
    }

    .section {
      position: relative;
      width: 100%;
      padding: clamp(64px, 9vw, 118px) clamp(16px, 4vw, 32px);
    }

    .section-inner {
      max-width: var(--max-w);
      margin: 0 auto;
    }

    .section-header {
      display: flex;
      align-items: baseline;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: clamp(28px, 4vw, 44px);
      padding-bottom: 14px;
      border-bottom: 1px solid var(--border);
    }

    .section-cmd {
      font-size: clamp(1.25rem, 2.8vw, 1.85rem);
      font-weight: 700;
      color: var(--accent);
      text-shadow: 0 0 calc(14px * var(--glow-strength)) rgba(var(--accent-rgb), 0.35);
      letter-spacing: -0.01em;
    }

    .section-cmd .prompt-glyph {
      color: var(--text-muted);
      margin-right: 8px;
      font-weight: 400;
    }

    .section-tag {
      font-size: 0.75rem;
      color: var(--text-muted);
      border: 1px solid var(--border);
      padding: 3px 10px;
      border-radius: 3px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .terminal-window {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      overflow: hidden;
      box-shadow: 0 18px 60px rgba(0, 0, 0, 0.75), 0 0 calc(26px * var(--glow-strength)) rgba(var(--accent-rgb), 0.06);
      position: relative;
    }

    .terminal-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 16px;
      background: var(--bg-alt);
      border-bottom: 1px solid var(--border);
      font-size: 0.78rem;
      color: var(--text-muted);
      gap: 12px;
    }

    .term-dots {
      display: flex;
      align-items: center;
      gap: 7px;
      flex-shrink: 0;
    }

    .term-dots span {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      border: 1px solid var(--border);
      background: rgba(var(--accent-rgb), 0.14);
    }

    .term-dots span:nth-child(3) {
      background: var(--accent);
      box-shadow: 0 0 calc(8px * var(--glow-strength)) rgba(var(--accent-rgb), 0.7);
    }

    .term-title {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      text-align: center;
      flex: 1;
    }

    .term-badge {
      color: var(--accent);
      font-size: 0.72rem;
      letter-spacing: 0.08em;
      flex-shrink: 0;
    }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 11px 20px;
      min-height: 44px;
      border-radius: 4px;
      font-size: 0.86rem;
      font-weight: 700;
      letter-spacing: 0.04em;
      cursor: pointer;
      border: 1px solid var(--accent);
      background: rgba(var(--accent-rgb), 0.12);
      color: var(--accent);
      transition: transform 0.2s var(--ease-smooth), background 0.2s ease, box-shadow 0.2s ease, color 0.2s ease;
    }

    .btn:hover, .btn:focus-visible {
      background: var(--accent);
      color: #000000;
      transform: translate3d(0, -2px, 0);
      box-shadow: 0 0 calc(18px * var(--glow-strength)) rgba(var(--accent-rgb), 0.55);
      text-shadow: none;
    }

    .btn-ghost {
      background: transparent;
      border-color: var(--border);
      color: var(--text);
    }

    .btn-ghost:hover, .btn-ghost:focus-visible {
      border-color: var(--accent);
      color: var(--accent);
      background: rgba(var(--accent-rgb), 0.08);
    }

    .btn-sm {
      padding: 7px 12px;
      min-height: 36px;
      font-size: 0.76rem;
    }

    .btn-danger {
      border-color: #7a2323;
      color: #ff6b6b;
      background: rgba(255, 60, 60, 0.06);
    }

    .btn-danger:hover {
      background: #ff4d4d;
      color: #000000;
      border-color: #ff4d4d;
    }

    /* =====================================================================
       6. HERO SECTION (Parallax Depth Driven by Scroll Progress)
       ===================================================================== */
    .hero {
      min-height: calc(100vh - var(--nav-h));
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding-top: clamp(28px, 5vw, 56px);
      padding-bottom: clamp(44px, 7vw, 80px);
    }

    .hero-parallax-wrap {
      will-change: transform, opacity;
      transform-origin: center top;
    }

    .hero-body {
      padding: clamp(24px, 4.5vw, 48px);
      display: grid;
      grid-template-columns: minmax(190px, 240px) minmax(0, 1fr);
      gap: clamp(24px, 4vw, 48px);
      align-items: center;
      position: relative;
    }

    /* Subtle animated scan beam inside hero terminal */
    .hero-scan-beam {
      position: absolute;
      left: 0;
      right: 0;
      height: 80px;
      top: -80px;
      pointer-events: none;
      background: linear-gradient(
        to bottom,
        rgba(var(--accent-rgb), 0) 0%,
        rgba(var(--accent-rgb), 0.06) 50%,
        rgba(var(--accent-rgb), 0) 100%
      );
      animation: heroScan 6.5s linear infinite;
    }

    @keyframes heroScan {
      0% { transform: translate3d(0, 0, 0); }
      100% { transform: translate3d(0, 720px, 0); }
    }

    /* Bracketed Profile Picture Plate */
    .avatar-plate {
      position: relative;
      padding: 12px;
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 4px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 10px;
      transition: transform 0.3s var(--ease-smooth);
      will-change: transform;
    }

    .corner {
      position: absolute;
      width: 18px;
      height: 18px;
      border-color: var(--accent);
      border-style: solid;
      pointer-events: none;
      transition: transform 0.35s var(--ease-smooth);
    }

    .corner.tl { top: -1px; left: -1px; border-width: 2px 0 0 2px; }
    .corner.tr { top: -1px; right: -1px; border-width: 2px 2px 0 0; }
    .corner.bl { bottom: -1px; left: -1px; border-width: 0 0 2px 2px; }
    .corner.br { bottom: -1px; right: -1px; border-width: 0 2px 2px 0; }

    .avatar-frame {
      width: 100%;
      aspect-ratio: 1 / 1;
      border: 1px solid var(--border);
      background: #000000;
      overflow: hidden;
      position: relative;
      border-radius: 2px;
    }

    .avatar-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.5s var(--ease-smooth);
    }

    .avatar-plate:hover .avatar-frame img {
      transform: scale(1.04);
    }

    .avatar-meta {
      width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.7rem;
      color: var(--text-muted);
      letter-spacing: 0.06em;
    }

    .avatar-meta strong {
      color: var(--accent);
    }

    .hero-copy {
      min-width: 0;
    }

    .hero-prompt {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin-bottom: 8px;
    }

    .hero-name {
      font-size: clamp(2rem, 5.2vw, 3.6rem);
      font-weight: 800;
      color: var(--accent);
      line-height: 1.08;
      letter-spacing: -0.02em;
      text-shadow: 0 0 calc(24px * var(--glow-strength)) rgba(var(--accent-rgb), 0.32);
      word-break: break-word;
    }

    .hero-handle {
      margin-top: 8px;
      font-size: clamp(0.95rem, 2vw, 1.15rem);
      color: var(--text);
    }

    .hero-typing {
      margin-top: 16px;
      font-size: clamp(0.92rem, 1.9vw, 1.08rem);
      color: var(--text);
      min-height: 1.75em;
    }

    .hero-typing .caret-prefix {
      color: var(--accent);
      margin-right: 6px;
    }

    .hero-bio-short {
      margin-top: 14px;
      color: var(--text-muted);
      font-size: 0.92rem;
      max-width: 60ch;
    }

    .hero-actions {
      margin-top: 26px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
    }

    .hero-scroll-hint {
      margin-top: 34px;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 10px;
      font-size: 0.78rem;
      color: var(--text-muted);
      letter-spacing: 0.14em;
      text-transform: uppercase;
      animation: floatHint 2.6s ease-in-out infinite;
    }

    @keyframes floatHint {
      0%, 100% { transform: translate3d(0, 0, 0); opacity: 0.7; }
      50% { transform: translate3d(0, 6px, 0); opacity: 1; }
    }

    /* =====================================================================
       7. SCROLL-DRIVEN TICKER MARQUEE (Moves horizontally on scroll!)
       ===================================================================== */
    .scroll-ticker {
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      background: var(--bg-alt);
      overflow: hidden;
      padding: 13px 0;
      position: relative;
      z-index: 3;
    }

    .scroll-ticker-track {
      display: flex;
      align-items: center;
      gap: 32px;
      white-space: nowrap;
      width: max-content;
      font-size: 0.82rem;
      letter-spacing: 0.14em;
      color: var(--text-muted);
      will-change: transform;
    }

    .scroll-ticker-track .sep {
      color: var(--accent);
      text-shadow: 0 0 calc(8px * var(--glow-strength)) rgba(var(--accent-rgb), 0.75);
    }

    /* =====================================================================
       8. IDENTITY & SPECS SECTION
       ===================================================================== */
    .identity-grid {
      display: grid;
      grid-template-columns: 1.25fr 1fr;
      gap: 24px;
      align-items: stretch;
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: clamp(20px, 3vw, 28px);
      transition: border-color 0.25s ease, background 0.25s ease, box-shadow 0.25s ease;
    }

    .card:hover {
      border-color: rgba(var(--accent-rgb), 0.55);
      background: var(--panel-hover);
      box-shadow: 0 0 calc(22px * var(--glow-strength)) rgba(var(--accent-rgb), 0.08);
    }

    .card-label {
      font-size: 0.75rem;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: 0.1em;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .card-label::before {
      content: "//";
      color: var(--accent);
    }

    .bio-paragraphs p + p {
      margin-top: 12px;
    }

    .spec-table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.88rem;
    }

    .spec-table tr {
      border-bottom: 1px dashed var(--border);
    }

    .spec-table tr:last-child {
      border-bottom: none;
    }

    .spec-table th {
      text-align: left;
      color: var(--text-muted);
      font-weight: 400;
      padding: 9px 12px 9px 0;
      width: 38%;
      vertical-align: top;
    }

    .spec-table td {
      color: var(--text);
      padding: 9px 0;
      word-break: break-word;
    }

    /* =====================================================================
       9. PROJECTS ARCHIVE (3D Tilt + Radial Spotlight on Desktop)
       ===================================================================== */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 20px;
    }

    .project-card {
      position: relative;
      display: flex;
      flex-direction: column;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 22px;
      overflow: hidden;
      transform-style: preserve-3d;
      transition:
        opacity var(--anim-duration) var(--ease-smooth),
        transform 0.25s var(--ease-smooth),
        border-color 0.25s ease,
        box-shadow 0.25s ease;
    }

    .project-card::before {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: radial-gradient(
        300px circle at var(--mx, 50%) var(--my, 50%),
        rgba(var(--accent-rgb), 0.13),
        transparent 65%
      );
      opacity: 0;
      transition: opacity 0.3s ease;
    }

    .project-card:hover::before {
      opacity: 1;
    }

    .project-card:hover {
      border-color: var(--accent);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.7), 0 0 calc(20px * var(--glow-strength)) rgba(var(--accent-rgb), 0.12);
    }

    .project-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 12px;
    }

    .project-name {
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--accent);
      word-break: break-word;
    }

    .project-status {
      font-size: 0.68rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      padding: 2px 8px;
      border: 1px solid var(--border);
      color: var(--text);
      background: rgba(var(--accent-rgb), 0.08);
      border-radius: 3px;
      white-space: nowrap;
    }

    .project-desc {
      font-size: 0.88rem;
      color: var(--text);
      flex: 1;
      margin-bottom: 16px;
    }

    .project-stack {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      margin-bottom: 16px;
    }

    .tag-chip {
      font-size: 0.72rem;
      color: var(--text-muted);
      border: 1px solid var(--border);
      padding: 2px 8px;
      border-radius: 3px;
      background: var(--bg);
    }

    .project-links {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      font-size: 0.8rem;
      padding-top: 12px;
      border-top: 1px dashed var(--border);
    }

    /* =====================================================================
       10. SKILLS & TOOLCHAIN (Scroll-Animated Segmented Bars + Counters)
       ===================================================================== */
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
      gap: 18px;
    }

    .skill-row {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 16px 20px;
    }

    .skill-head {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      margin-bottom: 10px;
      font-size: 0.9rem;
    }

    .skill-name {
      color: var(--text);
      font-weight: 700;
    }

    .skill-pct {
      color: var(--accent);
      font-variant-numeric: tabular-nums;
      font-weight: 700;
    }

    .skill-bar-segments {
      display: grid;
      grid-template-columns: repeat(20, 1fr);
      gap: 3px;
      height: 12px;
    }

    .skill-seg {
      background: rgba(var(--accent-rgb), 0.1);
      border: 1px solid var(--border);
      border-radius: 1px;
      transition: background 0.28s ease, box-shadow 0.28s ease, border-color 0.28s ease;
    }

    .skill-seg.filled {
      background: var(--accent);
      border-color: var(--accent);
      box-shadow: 0 0 calc(8px * var(--glow-strength)) rgba(var(--accent-rgb), 0.55);
    }

    /* =====================================================================
       11. TIMELINE / GIT LOG (Scroll-Drawing Vertical Laser Rail)
       ===================================================================== */
    .timeline-wrap {
      position: relative;
      padding-left: 34px;
    }

    .timeline-rail-bg {
      position: absolute;
      left: 10px;
      top: 6px;
      bottom: 6px;
      width: 2px;
      background: var(--border);
    }

    .timeline-rail-fill {
      position: absolute;
      left: 10px;
      top: 6px;
      bottom: 6px;
      width: 2px;
      background: var(--accent);
      box-shadow: 0 0 calc(10px * var(--glow-strength)) rgba(var(--accent-rgb), 0.9);
      transform-origin: top center;
      transform: scaleY(0);
      will-change: transform;
    }

    .timeline-item {
      position: relative;
      padding: 18px 22px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      margin-bottom: 18px;
      transition: border-color 0.3s ease, box-shadow 0.3s ease;
    }

    .timeline-item:last-child {
      margin-bottom: 0;
    }

    .timeline-node {
      position: absolute;
      left: -30px;
      top: 24px;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      background: var(--bg);
      border: 2px solid var(--border);
      transition: background 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease, transform 0.3s ease;
    }

    .timeline-item.active-node {
      border-color: rgba(var(--accent-rgb), 0.55);
    }

    .timeline-item.active-node .timeline-node {
      background: var(--accent);
      border-color: var(--accent);
      transform: scale(1.25);
      box-shadow: 0 0 calc(12px * var(--glow-strength)) rgba(var(--accent-rgb), 0.9);
    }

    .timeline-meta {
      font-size: 0.76rem;
      color: var(--accent);
      letter-spacing: 0.06em;
      margin-bottom: 4px;
    }

    .timeline-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--text);
      margin-bottom: 6px;
    }

    .timeline-detail {
      font-size: 0.86rem;
      color: var(--text-muted);
    }

    /* =====================================================================
       12. CONTACT / FOOTER
       ===================================================================== */
    .contact-panel {
      text-align: center;
      padding: clamp(32px, 5vw, 56px) clamp(20px, 4vw, 40px);
    }

    .contact-heading {
      font-size: clamp(1.4rem, 3.2vw, 2.2rem);
      color: var(--accent);
      margin-bottom: 12px;
    }

    .contact-sub {
      color: var(--text-muted);
      font-size: 0.92rem;
      max-width: 54ch;
      margin: 0 auto 26px;
    }

    .contact-actions {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 12px;
    }

    .site-footer {
      border-top: 1px solid var(--border);
      padding: 24px 16px 38px;
      text-align: center;
      font-size: 0.76rem;
      color: var(--text-muted);
      position: relative;
      z-index: 3;
      letter-spacing: 0.08em;
    }

    /* Toast feedback */
    .toast {
      position: fixed;
      bottom: 24px;
      left: 50%;
      transform: translate3d(-50%, 80px, 0);
      background: #031106;
      border: 1px solid var(--accent);
      color: var(--accent);
      padding: 10px 18px;
      border-radius: 4px;
      font-size: 0.82rem;
      box-shadow: 0 0 22px rgba(var(--accent-rgb), 0.35);
      opacity: 0;
      pointer-events: none;
      z-index: 2000;
      transition: transform 0.3s var(--ease-smooth), opacity 0.3s ease;
    }

    .toast.show {
      opacity: 1;
      transform: translate3d(-50%, 0, 0);
    }

    /* =====================================================================
       13. FLOATING LIVE EDITOR BUTTON & SLIDE-OVER DRAWER
       (Hidden automatically when you export clean public index.html)
       ===================================================================== */
    .editor-fab {
      position: fixed;
      right: 18px;
      bottom: 18px;
      z-index: 1200;
      padding: 11px 16px;
      min-height: 44px;
      background: #020a04;
      color: var(--accent);
      border: 1px solid var(--accent);
      border-radius: 4px;
      font-size: 0.8rem;
      font-weight: 700;
      letter-spacing: 0.06em;
      cursor: pointer;
      box-shadow: 0 0 24px rgba(var(--accent-rgb), 0.28);
      transition: transform 0.2s var(--ease-smooth), background 0.2s ease, color 0.2s ease;
    }

    .editor-fab:hover {
      background: var(--accent);
      color: #000000;
      transform: translate3d(0, -2px, 0);
    }

    .editor-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.72);
      z-index: 1300;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.28s ease;
    }

    .editor-backdrop.open {
      opacity: 1;
      pointer-events: auto;
    }

    .editor-drawer {
      position: fixed;
      top: 0;
      right: 0;
      bottom: 0;
      width: min(460px, 100vw);
      background: #020603;
      border-left: 1px solid var(--accent);
      z-index: 1310;
      display: flex;
      flex-direction: column;
      transform: translate3d(100%, 0, 0);
      transition: transform 0.34s var(--ease-smooth);
      box-shadow: -16px 0 50px rgba(0, 0, 0, 0.9);
    }

    .editor-drawer.open {
      transform: translate3d(0, 0, 0);
    }

    .drawer-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 14px 18px;
      border-bottom: 1px solid var(--border);
      background: #000000;
    }

    .drawer-title {
      font-size: 0.9rem;
      font-weight: 700;
      color: var(--accent);
      letter-spacing: 0.06em;
    }

    .drawer-tabs {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      border-bottom: 1px solid var(--border);
      background: #000000;
    }

    .drawer-tab {
      background: transparent;
      border: none;
      border-bottom: 2px solid transparent;
      color: var(--text-muted);
      padding: 11px 6px;
      font-size: 0.74rem;
      font-weight: 700;
      cursor: pointer;
      letter-spacing: 0.04em;
      transition: color 0.2s ease, border-color 0.2s ease, background 0.2s ease;
    }

    .drawer-tab.active {
      color: var(--accent);
      border-bottom-color: var(--accent);
      background: rgba(var(--accent-rgb), 0.06);
    }

    .drawer-body {
      flex: 1;
      overflow-y: auto;
      padding: 18px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .tab-pane {
      display: none;
      flex-direction: column;
      gap: 14px;
    }

    .tab-pane.active {
      display: flex;
    }

    .field-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .field-group label {
      font-size: 0.74rem;
      color: var(--text-muted);
      letter-spacing: 0.06em;
      text-transform: uppercase;
    }

    .field-input, .field-textarea, .field-select {
      width: 100%;
      background: #000000;
      border: 1px solid var(--border);
      color: var(--text);
      padding: 9px 11px;
      border-radius: 4px;
      font-size: 0.84rem;
      min-height: 40px;
    }

    .field-textarea {
      min-height: 76px;
      resize: vertical;
      line-height: 1.5;
    }

    .field-input:focus, .field-textarea:focus, .field-select:focus {
      border-color: var(--accent);
      outline: none;
    }

    .color-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    .color-row {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #000000;
      border: 1px solid var(--border);
      padding: 6px 8px;
      border-radius: 4px;
    }

    .color-row input[type="color"] {
      width: 28px;
      height: 28px;
      border: none;
      background: transparent;
      cursor: pointer;
      padding: 0;
    }

    .color-row span {
      font-size: 0.74rem;
      color: var(--text);
    }

    .preset-grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px;
    }

    .preset-btn {
      display: flex;
      align-items: center;
      gap: 8px;
      background: #000000;
      border: 1px solid var(--border);
      color: var(--text);
      padding: 9px 10px;
      border-radius: 4px;
      font-size: 0.75rem;
      cursor: pointer;
      min-height: 40px;
    }

    .preset-btn:hover, .preset-btn.active {
      border-color: var(--accent);
      color: var(--accent);
    }

    .preset-swatch {
      width: 12px;
      height: 12px;
      border-radius: 2px;
      flex-shrink: 0;
    }

    .avatar-style-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
    }

    .avatar-style-btn {
      background: #000000;
      border: 1px solid var(--border);
      color: var(--text);
      padding: 8px 6px;
      border-radius: 4px;
      font-size: 0.72rem;
      cursor: pointer;
      min-height: 38px;
    }

    .avatar-style-btn.active {
      border-color: var(--accent);
      color: var(--accent);
      background: rgba(var(--accent-rgb), 0.1);
    }

    .toggle-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding: 8px 10px;
      background: #000000;
      border: 1px solid var(--border);
      border-radius: 4px;
      font-size: 0.8rem;
    }

    .toggle-row input[type="checkbox"] {
      width: 18px;
      height: 18px;
      accent-color: var(--accent);
      cursor: pointer;
    }

    .list-editor-card {
      background: #000000;
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .list-editor-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 8px;
      font-size: 0.76rem;
      color: var(--accent);
    }

    .list-editor-actions {
      display: flex;
      gap: 6px;
    }

    .export-note {
      font-size: 0.76rem;
      color: var(--text-muted);
      background: #000000;
      border: 1px dashed var(--border);
      padding: 10px 12px;
      border-radius: 4px;
      line-height: 1.55;
    }

    .export-code-box {
      width: 100%;
      min-height: 150px;
      background: #000000;
      border: 1px solid var(--border);
      color: var(--text);
      padding: 10px;
      border-radius: 4px;
      font-size: 0.72rem;
      line-height: 1.45;
      white-space: pre;
      overflow: auto;
    }

    .drawer-foot {
      padding: 12px 18px;
      border-top: 1px solid var(--border);
      background: #000000;
      display: flex;
      gap: 10px;
      justify-content: space-between;
      align-items: center;
    }

    .hidden-editor .editor-fab,
    .hidden-editor .editor-drawer,
    .hidden-editor .editor-backdrop {
      display: none !important;
    }

    /* =====================================================================
       14. RESPONSIVE (Mobile 360px-430px + Tablet + Laptop)
       ===================================================================== */
    @media (max-width: 860px) {
      .hero-body {
        grid-template-columns: 1fr;
        text-align: center;
      }

      .avatar-plate {
        max-width: 210px;
        margin: 0 auto;
      }

      .hero-bio-short {
        margin-left: auto;
        margin-right: auto;
      }

      .hero-actions {
        justify-content: center;
      }

      .identity-grid {
        grid-template-columns: 1fr;
      }

      .hud-links {
        position: fixed;
        top: calc(var(--nav-h) + 3px);
        left: 0;
        right: 0;
        background: rgba(0, 0, 0, 0.96);
        border-bottom: 1px solid var(--border);
        flex-direction: column;
        padding: 12px 16px 18px;
        gap: 6px;
        transform: translate3d(0, -130%, 0);
        opacity: 0;
        pointer-events: none;
        transition: transform 0.28s var(--ease-smooth), opacity 0.25s ease;
      }

      .hud-links.open {
        transform: translate3d(0, 0, 0);
        opacity: 1;
        pointer-events: auto;
      }

      .hud-links a {
        width: 100%;
        padding: 11px 14px;
        min-height: 44px;
      }

      .nav-toggle {
        display: inline-flex;
        align-items: center;
        justify-content: center;
      }
    }

    @media (max-width: 480px) {
      .hud-brand span.brand-full {
        display: none;
      }

      .section {
        padding: 54px 14px;
      }

      .hero-body {
        padding: 20px 16px;
      }

      .btn {
        width: 100%;
      }

      .editor-fab {
        right: 12px;
        bottom: 12px;
        padding: 10px 14px;
      }

      .timeline-wrap {
        padding-left: 28px;
      }

      .timeline-node {
        left: -24px;
      }
    }

    /* =====================================================================
       15. REDUCED MOTION ACCESSIBILITY
       ===================================================================== */
    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
      }
      [data-reveal] {
        opacity: 1 !important;
        transform: none !important;
        filter: none !important;
      }
      #matrix-canvas, .hero-scan-beam, .cursor-glow {
        display: none !important;
      }
    }

    /* =====================================================================
       16. LIVE GITHUB AUTO-SYNC HUD, STATS & REPO FILTER CONTROLS
       ===================================================================== */
    .hero-stats-strip {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 10px;
      margin-top: 18px;
      max-width: 600px;
    }

    .stat-tile {
      background: var(--panel);
      border: 1px solid var(--border);
      border-top: 2px solid var(--accent);
      border-radius: 4px;
      padding: 8px 12px;
      transition: transform 0.25s var(--ease-smooth), border-color 0.25s ease, box-shadow 0.25s ease;
    }

    .stat-tile:hover {
      transform: translateY(-2px);
      border-color: var(--accent);
      box-shadow: 0 0 18px rgba(var(--accent-rgb), 0.14);
    }

    .stat-label {
      display: block;
      font-size: 0.66rem;
      letter-spacing: 0.14em;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    .stat-value {
      display: block;
      margin-top: 2px;
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--accent);
      text-shadow: 0 0 calc(8px * var(--glow-strength)) rgba(var(--accent-rgb), 0.35);
    }

    .gh-sync-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 16px;
      padding: 12px 16px;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: var(--radius);
    }

    .gh-sync-status {
      display: flex;
      align-items: center;
      gap: 9px;
      font-size: 0.78rem;
      color: var(--text);
      letter-spacing: 0.04em;
      min-width: 0;
    }

    .sync-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent);
      box-shadow: 0 0 8px var(--accent);
      flex-shrink: 0;
      animation: syncPulse 1.9s ease-in-out infinite;
    }

    .sync-dot.is-error {
      background: #ffb300;
      box-shadow: 0 0 8px #ffb300;
    }

    @keyframes syncPulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.35; transform: scale(0.85); }
    }

    .gh-sync-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .gh-search-input {
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 7px 11px;
      font-family: var(--font-mono);
      font-size: 0.78rem;
      min-width: 190px;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .gh-search-input::placeholder {
      color: var(--text-muted);
    }

    .gh-search-input:focus {
      outline: none;
      border-color: var(--accent);
      box-shadow: 0 0 12px rgba(var(--accent-rgb), 0.22);
    }

    .gh-sync-btn {
      background: var(--bg);
      color: var(--accent);
      border: 1px solid var(--accent);
      border-radius: 4px;
      padding: 7px 12px;
      font-family: var(--font-mono);
      font-size: 0.74rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      cursor: pointer;
      transition: background 0.2s ease, color 0.2s ease, box-shadow 0.2s ease;
    }

    .gh-sync-btn:hover {
      background: var(--accent);
      color: var(--bg);
      box-shadow: 0 0 16px rgba(var(--accent-rgb), 0.45);
    }

    .gh-sync-btn:disabled {
      opacity: 0.55;
      cursor: wait;
    }

    .gh-filter-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
      margin-bottom: 20px;
    }

    .filter-chip {
      background: var(--bg);
      color: var(--text-muted);
      border: 1px solid var(--border);
      border-radius: 4px;
      padding: 4px 10px;
      font-family: var(--font-mono);
      font-size: 0.7rem;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      cursor: pointer;
      transition: color 0.2s ease, border-color 0.2s ease, background 0.2s ease;
    }

    .filter-chip:hover,
    .filter-chip.is-active {
      color: var(--bg);
      background: var(--accent);
      border-color: var(--accent);
      font-weight: 700;
    }

    .project-meta-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-size: 0.72rem;
      color: var(--text-muted);
      border-top: 1px dashed var(--border);
      padding-top: 8px;
      margin-top: 6px;
    }

    .project-empty {
      grid-column: 1 / -1;
      text-align: center;
      padding: 36px 20px;
      background: var(--panel);
      border: 1px dashed var(--border);
      border-radius: var(--radius);
      color: var(--text-muted);
      font-size: 0.85rem;
    }

    @media (max-width: 640px) {
      .hero-stats-strip {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }
      .gh-sync-bar {
        padding: 10px 12px;
      }
      .gh-search-input {
        width: 100%;
        min-width: 0;
        flex: 1 1 160px;
      }
      .gh-sync-controls {
        width: 100%;
      }
    }

  </style>
</head>
<body>
  <!-- Ambient Background Layers -->
  <canvas id="matrix-canvas" aria-hidden="true"></canvas>
  <div class="vignette-overlay" aria-hidden="true"></div>
  <div class="cursor-glow" id="cursor-glow" aria-hidden="true"></div>
  <div class="crt-overlay" aria-hidden="true"></div>

  <!-- Top Sticky Scroll Progress Bar -->
  <div class="scroll-track" aria-hidden="true">
    <div class="scroll-bar" id="scroll-bar"></div>
  </div>

  <!-- Top Sticky Terminal HUD Navigation -->
  <header class="hud-nav">
    <a href="#top" class="hud-brand" aria-label="Home">
      <span class="status-dot" aria-hidden="true"></span>
      <span class="brand-full" id="hud-host">root@github:~/</span><span id="hud-user">x0kushal</span>
    </a>

    <nav aria-label="Section navigation">
      <ul class="hud-links" id="hud-links">
        <li><a href="#identity" data-nav="identity">~/identity</a></li>
        <li><a href="#projects" data-nav="projects">~/projects</a></li>
        <li><a href="#stack" data-nav="stack">~/stack</a></li>
        <li><a href="#timeline" data-nav="timeline">~/log</a></li>
        <li><a href="#contact" data-nav="contact">~/connect</a></li>
      </ul>
    </nav>

    <div class="hud-telemetry">
      <span id="hud-section" style="display:none;">boot</span>
      <span class="hud-pct" id="hud-pct">00%</span>
      <button type="button" class="nav-toggle" id="nav-toggle" aria-expanded="false" aria-label="Toggle navigation">[≡]</button>
    </div>
  </header>

  <main id="top">
    <!-- ==================== HERO SECTION ==================== -->
    <section class="section hero" id="hero" aria-label="Profile header">
      <div class="section-inner hero-parallax-wrap" id="hero-parallax">
        <div class="terminal-window" data-reveal="scale">
          <div class="terminal-bar">
            <div class="term-dots" aria-hidden="true"><span></span><span></span><span></span></div>
            <div class="term-title" id="hero-bar-title">root@github:~/x0kushal — bash</div>
            <div class="term-badge">[ ONLINE ]</div>
          </div>

          <div class="hero-body">
            <div class="hero-scan-beam" aria-hidden="true"></div>

            <!-- Bracketed Profile Photo Plate -->
            <div class="avatar-plate" id="avatar-plate" data-reveal="left" data-delay="120">
              <span class="corner tl" aria-hidden="true"></span>
              <span class="corner tr" aria-hidden="true"></span>
              <span class="corner bl" aria-hidden="true"></span>
              <span class="corner br" aria-hidden="true"></span>
              <div class="avatar-frame">
                <img id="profile-avatar" alt="Profile avatar" />
              </div>
              <div class="avatar-meta">
                <strong id="avatar-id">ID: 0x01A4</strong>
                <span>ACTIVE</span>
              </div>
            </div>

            <!-- Identity & Actions -->
            <div class="hero-copy" data-reveal="right" data-delay="160">
              <p class="hero-prompt">$ ./init_profile.sh --theme=obsidian</p>
              <h1 class="hero-name" id="hero-name">x0kushal</h1>
              <p class="hero-handle" id="hero-handle">@x0kushal // Developer &amp; Builder</p>
              <p class="hero-typing">
                <span class="caret-prefix">&gt;</span><span id="typed-output"></span><span class="cursor-blink" aria-hidden="true"></span>
              </p>
              <p class="hero-bio-short" id="hero-short-bio"></p>

              <div class="hero-actions">
                <a class="btn" id="btn-github" href="https://github.com/x0kushal" target="_blank" rel="noopener noreferrer">&gt;_ GitHub Profile</a>
                <a class="btn btn-ghost" href="#projects">./view_projects.sh</a>
                <a class="btn btn-ghost" href="#contact">ssh connect</a>
              </div>

              <div class="hero-stats-strip" id="hero-stats-strip" aria-label="Live GitHub metrics">
                <div class="stat-tile">
                  <span class="stat-label">REPOS</span>
                  <span class="stat-value" id="stat-repos">--</span>
                </div>
                <div class="stat-tile">
                  <span class="stat-label">STARS</span>
                  <span class="stat-value" id="stat-stars">--</span>
                </div>
                <div class="stat-tile">
                  <span class="stat-label">FOLLOWERS</span>
                  <span class="stat-value" id="stat-followers">--</span>
                </div>
                <div class="stat-tile">
                  <span class="stat-label">TOP LANG</span>
                  <span class="stat-value" id="stat-lang">--</span>
                </div>
              </div>
            </div>
          </div>
        </div>

        <a href="#identity" class="hero-scroll-hint" aria-label="Scroll down to identity section">
          <span>[ scroll to decrypt ]</span>
          <span aria-hidden="true">↓</span>
        </a>
      </div>
    </section>

    <!-- ==================== SCROLL-LINKED HORIZONTAL TICKER ==================== -->
    <div class="scroll-ticker" aria-hidden="true">
      <div class="scroll-ticker-track" id="scroll-ticker-track"></div>
    </div>

    <!-- ==================== IDENTITY & SPECS SECTION ==================== -->
    <section class="section" id="identity">
      <div class="section-inner">
        <div class="section-header" data-reveal="up">
          <h2 class="section-cmd"><span class="prompt-glyph">$</span><span class="scramble-text" data-text="whoami &amp;&amp; cat /etc/profile">whoami &amp;&amp; cat /etc/profile</span></h2>
          <span class="section-tag">01 // IDENTITY</span>
        </div>

        <div class="identity-grid">
          <div class="card bio-paragraphs" data-reveal="left" data-delay="80">
            <div class="card-label">README_BIO.md</div>
            <div id="bio-container"></div>
          </div>

          <div class="card" data-reveal="right" data-delay="140">
            <div class="card-label">SYSTEM_SPECS.ini</div>
            <table class="spec-table" id="specs-table"></table>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== PROJECTS ARCHIVE SECTION ==================== -->
    <section class="section" id="projects">
      <div class="section-inner">
        <div class="section-header" data-reveal="up">
          <h2 class="section-cmd"><span class="prompt-glyph">$</span><span class="scramble-text" data-text="ls -la ./pinned-repos">ls -la ./pinned-repos</span></h2>
          <span class="section-tag">02 // REPOSITORIES</span>
        </div>

        <div class="gh-sync-bar" data-reveal="up">
          <div class="gh-sync-status">
            <span class="sync-dot" id="gh-sync-dot" aria-hidden="true"></span>
            <span id="gh-sync-text">Connecting to GitHub API for @x0kushal...</span>
          </div>
          <div class="gh-sync-controls">
            <input type="search" id="gh-repo-search" class="gh-search-input" placeholder="filter repos / lang..." aria-label="Filter repositories" />
            <button type="button" id="gh-sync-now" class="gh-sync-btn">[ &#x21bb; SYNC NOW ]</button>
          </div>
        </div>
        <div class="gh-filter-chips" id="gh-filter-chips" role="tablist" aria-label="Filter by language"></div>

        <div class="projects-grid" id="projects-container"></div>
      </div>
    </section>

    <!-- ==================== SKILLS & TOOLCHAIN SECTION ==================== -->
    <section class="section" id="stack">
      <div class="section-inner">
        <div class="section-header" data-reveal="up">
          <h2 class="section-cmd"><span class="prompt-glyph">$</span><span class="scramble-text" data-text="cat ./stack.conf">cat ./stack.conf</span></h2>
          <span class="section-tag">03 // TOOLCHAIN</span>
        </div>

        <div class="skills-grid" id="skills-container"></div>
      </div>
    </section>

    <!-- ==================== ACTIVITY / GIT LOG TIMELINE ==================== -->
    <section class="section" id="timeline">
      <div class="section-inner">
        <div class="section-header" data-reveal="up">
          <h2 class="section-cmd"><span class="prompt-glyph">$</span><span class="scramble-text" data-text="git log --graph --oneline">git log --graph --oneline</span></h2>
          <span class="section-tag">04 // COMMIT_LOG</span>
        </div>

        <div class="timeline-wrap" id="timeline-wrap">
          <div class="timeline-rail-bg" aria-hidden="true"></div>
          <div class="timeline-rail-fill" id="timeline-rail-fill" aria-hidden="true"></div>
          <div id="timeline-container"></div>
        </div>
      </div>
    </section>

    <!-- ==================== CONTACT / CHANNEL ==================== -->
    <section class="section" id="contact">
      <div class="section-inner">
        <div class="section-header" data-reveal="up">
          <h2 class="section-cmd"><span class="prompt-glyph">$</span><span class="scramble-text" data-text="ssh connect@github">ssh connect@github</span></h2>
          <span class="section-tag">05 // CHANNEL</span>
        </div>

        <div class="terminal-window" data-reveal="scale">
          <div class="terminal-bar">
            <div class="term-dots" aria-hidden="true"><span></span><span></span><span></span></div>
            <div class="term-title">encrypted-channel // ready</div>
            <div class="term-badge">[ OPEN ]</div>
          </div>
          <div class="contact-panel">
            <h3 class="contact-heading" id="contact-heading">Establish Connection</h3>
            <p class="contact-sub" id="contact-sub">Open to interesting builds, open-source tools, and dark-mode web experiments.</p>
            <div class="contact-actions" id="contact-actions"></div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer class="site-footer" id="site-footer">
    END_OF_TRANSMISSION // BUILT IN PURE BLACK &amp; GREEN
  </footer>

  <!-- Toast notification -->
  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <!-- Live Customizer FAB + Slide-Over Drawer -->
  <button type="button" class="editor-fab" id="editor-fab" aria-label="Open theme and profile editor">[ &gt;_ EDIT / THEME ]</button>
  <div class="editor-backdrop" id="editor-backdrop"></div>

  <aside class="editor-drawer" id="editor-drawer" aria-label="Live Theme and Profile Editor">
    <div class="drawer-head">
      <span class="drawer-title">&gt;_ PROFILE &amp; THEME EDITOR</span>
      <button type="button" class="btn btn-ghost btn-sm" id="editor-close">Close [×]</button>
    </div>

    <div class="drawer-tabs" role="tablist">
      <button type="button" class="drawer-tab active" data-tab="profile">Profile</button>
      <button type="button" class="drawer-tab" data-tab="theme">Theme/FX</button>
      <button type="button" class="drawer-tab" data-tab="content">Content</button>
      <button type="button" class="drawer-tab" data-tab="export">Export</button>
    </div>

    <div class="drawer-body">
      <!-- TAB 1: PROFILE -->
      <div class="tab-pane active" data-pane="profile">
        <div class="field-group">
          <label for="inp-avatar-file">Profile Picture Upload (Square Crop + Hacker Filter)</label>
          <input type="file" id="inp-avatar-file" class="field-input" accept="image/*" />
          <div class="avatar-style-grid">
            <button type="button" class="avatar-style-btn" data-avatar-style="dark">Dark Grade</button>
            <button type="button" class="avatar-style-btn" data-avatar-style="crt">CRT Green</button>
            <button type="button" class="avatar-style-btn" data-avatar-style="ascii">ASCII Plate</button>
          </div>
        </div>

        <div class="field-group">
          <label for="inp-name">Display Name</label>
          <input type="text" id="inp-name" class="field-input" />
        </div>
        <div class="field-group">
          <label for="inp-username">GitHub Username</label>
          <input type="text" id="inp-username" class="field-input" />
        </div>
        <div class="field-group">
          <label for="inp-role">Role / Subtitle</label>
          <input type="text" id="inp-role" class="field-input" />
        </div>
        <div class="field-group">
          <label for="inp-short-bio">Hero Short Tagline</label>
          <input type="text" id="inp-short-bio" class="field-input" />
        </div>
        <div class="field-group">
          <label for="inp-typing">Rotating Typing Phrases (one per line)</label>
          <textarea id="inp-typing" class="field-textarea"></textarea>
        </div>
        <div class="field-group">
          <label for="inp-bio">Bio Paragraphs (blank line between paragraphs)</label>
          <textarea id="inp-bio" class="field-textarea" style="min-height:110px;"></textarea>
        </div>
        <div class="field-group">
          <label for="inp-location">Location / Timezone</label>
          <input type="text" id="inp-location" class="field-input" />
        </div>
        <div class="field-group">
          <label for="inp-email">Email</label>
          <input type="email" id="inp-email" class="field-input" />
        </div>
        <div class="field-group">
          <label for="inp-status">Status Label</label>
          <input type="text" id="inp-status" class="field-input" />
        </div>
        <div class="field-group">
          <label for="inp-site-url">Live Website URL (GitHub Pages)</label>
          <input type="url" id="inp-site-url" class="field-input" />
        </div>
      </div>

      <!-- TAB 2: THEME & SCROLL FX -->
      <div class="tab-pane" data-pane="theme">
        <div class="field-group">
          <label>Quick Hacking Theme Presets</label>
          <div class="preset-grid" id="preset-grid"></div>
        </div>

        <div class="field-group">
          <label>Custom Colors</label>
          <div class="color-grid">
            <label class="color-row"><input type="color" id="clr-bg" /><span>Background</span></label>
            <label class="color-row"><input type="color" id="clr-panel" /><span>Panel</span></label>
            <label class="color-row"><input type="color" id="clr-accent" /><span>Accent Green</span></label>
            <label class="color-row"><input type="color" id="clr-text" /><span>Body Text</span></label>
            <label class="color-row"><input type="color" id="clr-muted" /><span>Muted Text</span></label>
            <label class="color-row"><input type="color" id="clr-border" /><span>Border</span></label>
          </div>
        </div>

        <div class="field-group">
          <label for="rng-scanlines">CRT Scanline Opacity (<span id="val-scanlines">14%</span>)</label>
          <input type="range" id="rng-scanlines" min="0" max="45" step="1" />
        </div>

        <div class="field-group">
          <label for="rng-rain">Matrix Rain Opacity (<span id="val-rain">16%</span>)</label>
          <input type="range" id="rng-rain" min="0" max="50" step="1" />
        </div>

        <div class="field-group">
          <label for="rng-glow">Neon Glow Strength (<span id="val-glow">100%</span>)</label>
          <input type="range" id="rng-glow" min="0" max="180" step="10" />
        </div>

        <div class="field-group">
          <label for="sel-speed">Scroll Animation Speed</label>
          <select id="sel-speed" class="field-select">
            <option value="0.45s">Snappy (0.45s)</option>
            <option value="0.72s">Smooth (0.72s — Recommended)</option>
            <option value="1.05s">Cinematic (1.05s)</option>
          </select>
        </div>

        <label class="toggle-row">
          <span>Bidirectional scroll replay (re-animate on scroll up/down)</span>
          <input type="checkbox" id="chk-replay" />
        </label>

        <label class="toggle-row">
          <span>Text scramble/decrypt effect on section headings</span>
          <input type="checkbox" id="chk-scramble" />
        </label>

        <label class="toggle-row">
          <span>Cursor spotlight glow (desktop)</span>
          <input type="checkbox" id="chk-cursor" />
        </label>
      </div>

      <!-- TAB 3: CONTENT (PROJECTS, SKILLS, TIMELINE) -->
      <div class="tab-pane" data-pane="content">
        <div class="field-group">
          <label style="display:flex;justify-content:space-between;align-items:center;">
            <span>Projects / Pinned Repos</span>
            <button type="button" class="btn btn-sm" id="btn-add-project">+ Add Repo</button>
          </label>
          <div id="edit-projects-list" style="display:flex;flex-direction:column;gap:10px;"></div>
        </div>

        <div class="field-group">
          <label style="display:flex;justify-content:space-between;align-items:center;">
            <span>Skills / Stack Bars</span>
            <button type="button" class="btn btn-sm" id="btn-add-skill">+ Add Skill</button>
          </label>
          <div id="edit-skills-list" style="display:flex;flex-direction:column;gap:10px;"></div>
        </div>

        <div class="field-group">
          <label style="display:flex;justify-content:space-between;align-items:center;">
            <span>Commit Log / Timeline</span>
            <button type="button" class="btn btn-sm" id="btn-add-log">+ Add Log</button>
          </label>
          <div id="edit-timeline-list" style="display:flex;flex-direction:column;gap:10px;"></div>
        </div>
      </div>

      <!-- TAB 4: EXPORT FOR GITHUB -->
      <div class="tab-pane" data-pane="export">
        <div class="export-note">
          <strong>How to use on GitHub (2 repos):</strong><br />
          1. <strong>Scroll-based Website (<code>USERNAME.github.io</code>):</strong> Click <em>Download index.html</em>, upload it to your public repo named <code>USERNAME.github.io</code>, then enable <strong>Settings → Pages → Branch: main</strong>.<br />
          2. <strong>GitHub Profile Page (<code>USERNAME/USERNAME</code>):</strong> GitHub blocks JS &amp; custom CSS inside README files. Upload <code>README.md</code> + <code>assets/hero-terminal.svg</code> + <code>assets/scanline-divider.svg</code> into your repo named identically to your username. Your processed avatar is safely base64-embedded inside the SVG!
        </div>

        <label class="toggle-row">
          <span>Keep [EDIT / THEME] button inside exported index.html</span>
          <input type="checkbox" id="chk-keep-editor" />
        </label>

        <button type="button" class="btn" id="btn-dl-html">⬇ Download Standalone index.html</button>
        <button type="button" class="btn btn-ghost" id="btn-dl-hero-svg">⬇ Download hero-terminal.svg</button>
        <button type="button" class="btn btn-ghost" id="btn-dl-divider-svg">⬇ Download scanline-divider.svg</button>
        <button type="button" class="btn btn-ghost" id="btn-dl-readme">⬇ Download README.md</button>

        <div class="field-group">
          <label style="display:flex;justify-content:space-between;align-items:center;">
            <span>README.md Preview (Copy &amp; Paste)</span>
            <button type="button" class="btn btn-sm" id="btn-copy-readme">Copy</button>
          </label>
          <textarea id="readme-preview" class="export-code-box" readonly></textarea>
        </div>

        <div class="export-note">
          <strong>Profile Picture Reminder:</strong> To change the circular avatar at the top-left of <code>github.com/x0kushal</code>, upload your photo in <strong>GitHub → Settings → Public profile → Profile picture</strong>.
        </div>
      </div>
    </div>

    <div class="drawer-foot">
      <button type="button" class="btn btn-danger btn-sm" id="btn-reset">Reset Defaults</button>
      <span style="font-size:0.72rem;color:var(--text-muted);" id="save-indicator">Auto-saved locally</span>
    </div>
  </aside>

  <script>
    /* Capture clean unmodified HTML BEFORE dynamic JS touches the DOM (used for clean index.html export). */
    const __PRISTINE_HTML__ = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;

    /* __CONFIG_START__ */
    const DEFAULT_PROFILE = {
      name: "x0kushal",
      username: "x0kushal",
      role: "Developer & Creative Builder",
      avatarId: "ID: 0x01A4",
      shortBio: "Building pure dark-mode web interfaces, Python automation tools, and scroll-driven experiences.",
      typingPhrases: [
        "Building dark-mode software & fast web tools.",
        "Turning raw ideas into clean terminal UIs.",
        "Exploring Python, creative JS, and Linux automation.",
        "Scroll down to inspect the system archive."
      ],
      bioParagraphs: [
        "Hello — I'm a developer focused on clean, dark-mode interfaces, lightweight web experiments, and practical software tools.",
        "This single-file profile is built with pure HTML, CSS, and vanilla JavaScript. Open it in VS Code to edit the config directly, or click [ >_ EDIT / THEME ] in the corner to customize colors, upload your photo, tweak scroll animations, and export ready-to-upload GitHub files."
      ],
      location: "GitHub // Online",
      email: "",
      status: "ACTIVE // OPEN TO BUILD",
      siteUrl: "https://x0kushal.github.io",
      avatarStyle: "crt",
      avatarDataUrl: "",
      rawAvatarDataUrl: "",
      showEditorButton: true,
      autoSyncGitHub: true,
      includeForks: false,
      theme: {
        preset: "matrix",
        bg: "#000000",
        panel: "#040b06",
        accent: "#00ff41",
        text: "#b9f7c6",
        muted: "#569964",
        border: "#133b1d",
        scanlines: 14,
        rain: 16,
        glow: 100,
        animSpeed: "0.72s",
        replayOnScroll: true,
        scrambleHeadings: true,
        cursorGlow: true
      },
      projects: [
        {
          name: "x0kushal.github.io",
          status: "LIVE",
          stack: "HTML, CSS, Vanilla JS",
          description: "Pure black and green scroll-driven profile page with GPU-accelerated animations and a built-in live theme editor.",
          repoUrl: "https://github.com/x0kushal/x0kushal.github.io",
          liveUrl: "https://x0kushal.github.io"
        },
        {
          name: "terminal-portfolio-cli",
          status: "ACTIVE",
          stack: "Python, Automation",
          description: "Lightweight local toolkit for scaffolding clean projects, generating static pages, and managing personal experiments.",
          repoUrl: "https://github.com/x0kushal/terminal-portfolio-cli",
          liveUrl: ""
        },
        {
          name: "dark-ui-lab",
          status: "WIP",
          stack: "CSS, Canvas, JS",
          description: "A collection of smooth scroll reveals, CRT shaders, minimal micro-interactions, and responsive mobile-first layouts.",
          repoUrl: "https://github.com/x0kushal/dark-ui-lab",
          liveUrl: ""
        }
      ],
      skills: [
        { name: "HTML5 & Semantic UI", level: 92 },
        { name: "CSS3 & Scroll Animations", level: 88 },
        { name: "JavaScript (ES6+)", level: 84 },
        { name: "Python & Tooling", level: 86 },
        { name: "Git & GitHub Pages", level: 90 },
        { name: "Responsive Mobile Design", level: 85 }
      ],
      timeline: [
        {
          date: "2026-12 // commit 9f4a21c",
          title: "Launched Obsidian Green Scroll Profile",
          detail: "Shipped single-file zero-dependency HTML/CSS/JS GitHub profile with live theme editor and SVG README generator."
        },
        {
          date: "2026-10 // commit 6b11d04",
          title: "Built Interactive Web Experiments",
          detail: "Focused on high-contrast dark interfaces, smooth 60fps requestAnimationFrame animations, and mobile ergonomics."
        },
        {
          date: "2026-06 // commit 2a8c77f",
          title: "Started Open-Source Tool Archive",
          detail: "Organized personal scripts, utilities, and UI templates into structured public GitHub repositories."
        }
      ]
    };
    /* __CONFIG_END__ */

    const THEME_PRESETS = {
      matrix:  { label: "Matrix Green", bg: "#000000", panel: "#040b06", accent: "#00ff41", text: "#b9f7c6", muted: "#569964", border: "#133b1d" },
      mint:    { label: "Neon Mint",    bg: "#000000", panel: "#030a07", accent: "#39ff9c", text: "#c4fbe0", muted: "#4b8e6e", border: "#113a27" },
      lime:    { label: "Toxic Lime",   bg: "#000000", panel: "#050a02", accent: "#9dff00", text: "#e2f9ba", muted: "#6c8f32", border: "#263b0d" },
      emerald: { label: "Deep Emerald", bg: "#000000", panel: "#020806", accent: "#00d96b", text: "#b0f0ce", muted: "#437d5f", border: "#0f3321" },
      amber:   { label: "CRT Amber",    bg: "#000000", panel: "#0a0702", accent: "#ffb000", text: "#ffe4a8", muted: "#997024", border: "#3d2b0a" },
      cyan:    { label: "Ghost Cyan",   bg: "#000000", panel: "#02080b", accent: "#00e5ff", text: "#baf7ff", muted: "#3d8691", border: "#0e353d" }
    };

    const STORAGE_KEY = "hacker_profile_state_x0kushal_v3";
    const prefersReducedMotion = window.matchMedia && window.matchMedia("(prefers-reduced-motion: reduce)").matches;

    let state = loadState();
    let liveGhAvatarUrl = "";
    let activeLangFilter = "ALL";
    let repoSearchQuery = "";
    let isSyncingGh = false;
    let revealObserver = null;
    let scrambleObserver = null;
    let skillObserver = null;
    let typingTimer = null;
    let rainRaf = null;
    let rainController = null;

    /* =====================================================================
       A. STATE & HELPERS
       ===================================================================== */
    function deepClone(obj) {
      return JSON.parse(JSON.stringify(obj));
    }

    function loadState() {
      const base = deepClone(DEFAULT_PROFILE);
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return base;
        const saved = JSON.parse(raw);
        return {
          ...base,
          ...saved,
          theme: { ...base.theme, ...(saved.theme || {}) }
        };
      } catch (e) {
        return base;
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        const el = document.getElementById("save-indicator");
        if (el) el.textContent = "Saved locally ✓";
      } catch (e) {
        const el = document.getElementById("save-indicator");
        if (el) el.textContent = "Storage full (image too large)";
      }
    }

    function esc(str) {
      return String(str == null ? "" : str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function safeUrl(url) {
      const s = String(url || "").trim();
      if (!s) return "";
      if (/^(https?:\/\/|mailto:|#|\/)/i.test(s)) return s;
      return "https://" + s;
    }

    function hexToRgb(hex) {
      const m = /^#?([a-f\d]{2})([a-f\d]{2})([a-f\d]{2})$/i.exec(String(hex || "").trim());
      if (!m) return { r: 0, g: 255, b: 65 };
      return { r: parseInt(m[1], 16), g: parseInt(m[2], 16), b: parseInt(m[3], 16) };
    }

    function showToast(msg) {
      const t = document.getElementById("toast");
      if (!t) return;
      t.textContent = msg;
      t.classList.add("show");
      clearTimeout(showToast._timer);
      showToast._timer = setTimeout(() => t.classList.remove("show"), 2300);
    }

    /* Procedural terminal monogram avatar (no external files required!) */
    function generateDefaultAvatar(accentHex, bgHex, userHandle) {
      const c = document.createElement("canvas");
      c.width = 400;
      c.height = 400;
      const ctx = c.getContext("2d");
      const rgb = hexToRgb(accentHex);

      ctx.fillStyle = bgHex || "#000000";
      ctx.fillRect(0, 0, 400, 400);

      // Subtle terminal grid
      ctx.strokeStyle = `rgba(${rgb.r},${rgb.g},${rgb.b},0.11)`;
      ctx.lineWidth = 1;
      for (let i = 0; i <= 400; i += 25) {
        ctx.beginPath(); ctx.moveTo(i, 0); ctx.lineTo(i, 400); ctx.stroke();
        ctx.beginPath(); ctx.moveTo(0, i); ctx.lineTo(400, i); ctx.stroke();
      }

      // Faint binary backdrop
      ctx.fillStyle = `rgba(${rgb.r},${rgb.g},${rgb.b},0.16)`;
      ctx.font = "13px ui-monospace, monospace";
      const rows = ["01011001 01001111 01010101", "11001010 00110101 10100110", "00101101 11100010 01011100", "10010110 01101001 11010011"];
      for (let y = 32; y < 395; y += 26) {
        ctx.fillText(rows[(y / 26) % rows.length | 0] + " 01", 16, y);
      }

      // Outer radial glow
      const grad = ctx.createRadialGradient(200, 190, 20, 200, 190, 180);
      grad.addColorStop(0, `rgba(${rgb.r},${rgb.g},${rgb.b},0.22)`);
      grad.addColorStop(1, "rgba(0,0,0,0)");
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, 400, 400);

      // Big prompt glyph
      ctx.fillStyle = accentHex || "#00ff41";
      ctx.font = "bold 124px ui-monospace, SFMono-Regular, Menlo, Consolas, monospace";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.shadowColor = accentHex || "#00ff41";
      ctx.shadowBlur = 18;
      ctx.fillText(">_", 200, 184);

      ctx.shadowBlur = 0;
      ctx.font = "bold 18px ui-monospace, monospace";
      ctx.fillStyle = `rgba(${rgb.r},${rgb.g},${rgb.b},0.85)`;
      const label = "@" + String(userHandle || "USER").slice(0, 14).toUpperCase();
      ctx.fillText(label, 200, 290);

      // CRT scanlines
      ctx.fillStyle = "rgba(0,0,0,0.28)";
      for (let y = 0; y < 400; y += 4) {
        ctx.fillRect(0, y, 400, 2);
      }

      return c.toDataURL("image/png");
    }

    /* Process uploaded user photo cleanly via Canvas into 3 dark-theme styles */
    function processPhotoToDataUrl(rawSrc, style, accentHex) {
      return new Promise((resolve, reject) => {
        const img = new Image();
        img.onload = () => {
          const size = 360;
          const c = document.createElement("canvas");
          c.width = size;
          c.height = size;
          const ctx = c.getContext("2d");

          // Square center crop
          const s = Math.min(img.width, img.height);
          const sx = (img.width - s) / 2;
          const sy = (img.height - s) / 2;

          ctx.fillStyle = "#000000";
          ctx.fillRect(0, 0, size, size);
          ctx.drawImage(img, sx, sy, s, s, 0, 0, size, size);

          const rgb = hexToRgb(accentHex || "#00ff41");

          if (style === "ascii") {
            const cols = 48;
            const rows = 36;
            const small = document.createElement("canvas");
            small.width = cols;
            small.height = rows;
            const sctx = small.getContext("2d");
            sctx.drawImage(img, sx, sy, s, s, 0, 0, cols, rows);
            const data = sctx.getImageData(0, 0, cols, rows).data;
            const chars = " .:-=+*#%@";

            ctx.fillStyle = "#000000";
            ctx.fillRect(0, 0, size, size);
            ctx.font = "bold 9px ui-monospace, monospace";
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            const cellW = size / cols;
            const cellH = size / rows;

            for (let y = 0; y < rows; y++) {
              for (let x = 0; x < cols; x++) {
                const i = (y * cols + x) * 4;
                const lum = (0.299 * data[i] + 0.587 * data[i + 1] + 0.114 * data[i + 2]) / 255;
                const boosted = Math.pow(lum, 0.85);
                const ch = chars[Math.min(chars.length - 1, Math.floor(boosted * chars.length))];
                ctx.fillStyle = `rgba(${rgb.r},${rgb.g},${rgb.b},${Math.max(0.08, boosted)})`;
                ctx.fillText(ch, (x + 0.5) * cellW, (y + 0.5) * cellH);
              }
            }
            resolve(c.toDataURL("image/png"));
            return;
          }

          const imgData = ctx.getImageData(0, 0, size, size);
          const d = imgData.data;

          for (let i = 0; i < d.length; i += 4) {
            if (style === "crt") {
              const lum = (0.299 * d[i] + 0.587 * d[i + 1] + 0.114 * d[i + 2]) / 255;
              const cVal = Math.max(0, Math.min(1, (lum - 0.5) * 1.25 + 0.45));
              d[i]     = Math.round(cVal * rgb.r);
              d[i + 1] = Math.round(cVal * rgb.g);
              d[i + 2] = Math.round(cVal * rgb.b);
            } else {
              // Dark moody contrast grade
              d[i]     = Math.round(Math.pow(d[i] / 255, 1.32) * 235);
              d[i + 1] = Math.round(Math.pow(d[i + 1] / 255, 1.18) * 245);
              d[i + 2] = Math.round(Math.pow(d[i + 2] / 255, 1.35) * 225);
            }
          }
          ctx.putImageData(imgData, 0, 0);

          // Vignette
          const vg = ctx.createRadialGradient(size / 2, size / 2, size * 0.28, size / 2, size / 2, size * 0.65);
          vg.addColorStop(0, "rgba(0,0,0,0)");
          vg.addColorStop(1, "rgba(0,0,0,0.68)");
          ctx.fillStyle = vg;
          ctx.fillRect(0, 0, size, size);

          if (style === "crt") {
            ctx.fillStyle = "rgba(0,0,0,0.24)";
            for (let y = 0; y < size; y += 3) {
              ctx.fillRect(0, y, size, 1);
            }
          }

          resolve(c.toDataURL("image/png"));
        };
        img.onerror = reject;
        img.src = rawSrc;
      });
    }

    /* =====================================================================
       B. THEME APPLICATION
       ===================================================================== */
    function applyTheme() {
      const t = state.theme;
      const root = document.documentElement;
      const rgb = hexToRgb(t.accent);

      root.style.setProperty("--bg", t.bg);
      root.style.setProperty("--bg-alt", t.bg);
      root.style.setProperty("--panel", t.panel);
      root.style.setProperty("--accent", t.accent);
      root.style.setProperty("--text-bright", t.accent);
      root.style.setProperty("--accent-rgb", `${rgb.r}, ${rgb.g}, ${rgb.b}`);
      root.style.setProperty("--text", t.text);
      root.style.setProperty("--text-muted", t.muted);
      root.style.setProperty("--border", t.border);
      root.style.setProperty("--scanline-opacity", (Number(t.scanlines) / 100).toFixed(2));
      root.style.setProperty("--rain-opacity", (Number(t.rain) / 100).toFixed(2));
      root.style.setProperty("--glow-strength", (Number(t.glow) / 100).toFixed(2));
      root.style.setProperty("--anim-duration", t.animSpeed || "0.72s");

      const meta = document.querySelector('meta[name="theme-color"]');
      if (meta) meta.setAttribute("content", t.bg);

      if (state.showEditorButton === false) {
        document.body.classList.add("hidden-editor");
      } else {
        document.body.classList.remove("hidden-editor");
      }

      if (rainController) rainController.setColor(t.accent, Number(t.rain));
      const cg = document.getElementById("cursor-glow");
      if (cg && !t.cursorGlow) cg.style.opacity = "0";
    }

    /* =====================================================================
       C. RENDER ALL SECTIONS
       ===================================================================== */
    function renderAll() {
      applyTheme();
      document.title = `root@github:~/${state.username} — ${state.name}`;

      document.getElementById("hud-user").textContent = state.username;
      document.getElementById("hero-bar-title").textContent = `root@github:~/${state.username} — bash`;
      document.getElementById("hero-name").textContent = state.name;
      document.getElementById("hero-handle").textContent = `@${state.username} // ${state.role}`;
      document.getElementById("hero-short-bio").textContent = state.shortBio;
      document.getElementById("avatar-id").textContent = state.avatarId || "ID: 0x01A4";

      const ghBtn = document.getElementById("btn-github");
      ghBtn.href = `https://github.com/${encodeURIComponent(state.username)}`;

      // Avatar (custom upload > live GitHub profile picture > generated terminal SVG)
      const avatarEl = document.getElementById("profile-avatar");
      if (state.avatarDataUrl) {
        avatarEl.src = state.avatarDataUrl;
      } else if (liveGhAvatarUrl) {
        avatarEl.src = liveGhAvatarUrl;
      } else {
        avatarEl.src = generateDefaultAvatar(state.theme.accent, state.theme.bg, state.username);
      }

      // Ticker items
      const skillNames = state.skills.map(s => s.name.toUpperCase());
      const tickerWords = [state.username.toUpperCase(), ...skillNames, state.status.toUpperCase(), "PURE BLACK // GREEN"];
      const repeated = [...tickerWords, ...tickerWords, ...tickerWords];
      document.getElementById("scroll-ticker-track").innerHTML = repeated
        .map(w => `<span>${esc(w)}</span><span class="sep">///</span>`)
        .join("");

      // Bio
      document.getElementById("bio-container").innerHTML = (state.bioParagraphs || [])
        .map(p => `<p>${esc(p)}</p>`)
        .join("");

      // Specs table
      const specs = [
        ["handle", `@${state.username}`],
        ["role", state.role],
        ["location", state.location],
        ["status", state.status],
        ["theme", `${state.theme.preset} (${state.theme.accent})`],
        ["website", state.siteUrl]
      ];
      document.getElementById("specs-table").innerHTML = specs
        .map(([k, v]) => {
          if (k === "website" && v) {
            return `<tr><th>${esc(k)}</th><td><a href="${esc(safeUrl(v))}" target="_blank" rel="noopener noreferrer">${esc(v)}</a></td></tr>`;
          }
          return `<tr><th>${esc(k)}</th><td>${esc(v)}</td></tr>`;
        })
        .join("");

      // Projects (supports live search + language filter chips)
      renderFilteredProjects();

      // Skills (20 segmented blocks per row)
      document.getElementById("skills-container").innerHTML = (state.skills || [])
        .map((s, idx) => {
          const lvl = Math.max(0, Math.min(100, Number(s.level) || 0));
          const delay = Math.min(idx * 65, 320);
          const segs = Array.from({ length: 20 }, () => `<span class="skill-seg"></span>`).join("");
          return `
            <div class="skill-row" data-reveal="up" data-delay="${delay}" data-level="${lvl}">
              <div class="skill-head">
                <span class="skill-name">${esc(s.name)}</span>
                <span class="skill-pct">0%</span>
              </div>
              <div class="skill-bar-segments" role="progressbar" aria-valuenow="${lvl}" aria-valuemin="0" aria-valuemax="100" aria-label="${esc(s.name)}">
                ${segs}
              </div>
            </div>
          `;
        })
        .join("");

      // Timeline
      document.getElementById("timeline-container").innerHTML = (state.timeline || [])
        .map((item, idx) => `
          <div class="timeline-item" data-reveal="left" data-delay="${Math.min(idx * 80, 280)}">
            <span class="timeline-node" aria-hidden="true"></span>
            <div class="timeline-meta">${esc(item.date)}</div>
            <div class="timeline-title">${esc(item.title)}</div>
            <p class="timeline-detail">${esc(item.detail)}</p>
          </div>
        `)
        .join("");

      // Contact buttons
      document.getElementById("contact-actions").innerHTML = `
        <a class="btn" href="https://github.com/${encodeURIComponent(state.username)}" target="_blank" rel="noopener noreferrer">GitHub // @${esc(state.username)}</a>
        ${state.email ? `<button type="button" class="btn btn-ghost" id="btn-copy-email">Copy Email (${esc(state.email)})</button>` : ""}
        ${state.email ? `<a class="btn btn-ghost" href="mailto:${esc(state.email)}">Send Mail ↗</a>` : ""}
      `;
      const copyEmailBtn = document.getElementById("btn-copy-email");
      if (copyEmailBtn) {
        copyEmailBtn.addEventListener("click", () => copyText(state.email, "Email copied to clipboard"));
      }

      document.getElementById("site-footer").textContent =
        `END_OF_TRANSMISSION // @${state.username.toUpperCase()} // PURE BLACK & GREEN`;

      // Start typing loop, observers, and card tilt
      startTypingLoop();
      setupObservers();
      bindCardTilt();
      updateReadmePreview();
    }

    function copyText(text, successMsg) {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => showToast(successMsg)).catch(() => fallbackCopy(text, successMsg));
      } else {
        fallbackCopy(text, successMsg);
      }
    }

    function fallbackCopy(text, successMsg) {
      const ta = document.createElement("textarea");
      ta.value = text;
      ta.style.position = "fixed";
      ta.style.opacity = "0";
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand("copy");
        showToast(successMsg);
      } catch (e) {
        showToast("Copy manually from the text box");
      }
      document.body.removeChild(ta);
    }

    /* =====================================================================
       D. TYPING EFFECT
       ===================================================================== */
    function startTypingLoop() {
      clearTimeout(typingTimer);
      const out = document.getElementById("typed-output");
      const phrases = (state.typingPhrases || []).filter(Boolean);
      if (!out || !phrases.length) return;
      if (prefersReducedMotion) {
        out.textContent = phrases[0];
        return;
      }

      let pi = 0;
      let ci = 0;
      let deleting = false;

      function tick() {
        const phrase = phrases[pi % phrases.length];
        if (!deleting) {
          ci++;
          out.textContent = phrase.slice(0, ci);
          if (ci >= phrase.length) {
            deleting = true;
            typingTimer = setTimeout(tick, 1750);
            return;
          }
          typingTimer = setTimeout(tick, 34);
        } else {
          ci--;
          out.textContent = phrase.slice(0, ci);
          if (ci <= 0) {
            deleting = false;
            pi++;
            typingTimer = setTimeout(tick, 320);
            return;
          }
          typingTimer = setTimeout(tick, 18);
        }
      }
      tick();
    }

    /* =====================================================================
       E. SUPER-SMOOTH BIDIRECTIONAL SCROLL ANIMATIONS
       ===================================================================== */
    function scrambleElement(el) {
      if (prefersReducedMotion || !state.theme.scrambleHeadings) return;
      const target = el.getAttribute("data-text") || el.textContent;
      const chars = "!<>-_\\/[]{}—=+*^?#01";
      let frame = 0;
      const total = Math.max(18, Math.min(34, target.length * 1.4));
      clearInterval(el._scrTimer);

      el._scrTimer = setInterval(() => {
        frame++;
        const progress = frame / total;
        let out = "";
        for (let i = 0; i < target.length; i++) {
          const ch = target[i];
          if (ch === " ") {
            out += " ";
          } else if (i < target.length * progress) {
            out += ch;
          } else {
            out += chars[(Math.random() * chars.length) | 0];
          }
        }
        el.textContent = out;
        if (frame >= total) {
          el.textContent = target;
          clearInterval(el._scrTimer);
        }
      }, 24);
    }

    function animateSkillRow(row, active) {
      const level = Number(row.getAttribute("data-level") || 0);
      const targetSegs = Math.round((level / 100) * 20);
      const segs = row.querySelectorAll(".skill-seg");
      const pctEl = row.querySelector(".skill-pct");

      if (!active) {
        segs.forEach(s => s.classList.remove("filled"));
        if (pctEl) pctEl.textContent = "0%";
        cancelAnimationFrame(row._cntRaf);
        return;
      }

      segs.forEach((seg, i) => {
        setTimeout(() => {
          if (i < targetSegs) seg.classList.add("filled");
        }, i * 26);
      });

      const start = performance.now();
      const dur = 680;
      cancelAnimationFrame(row._cntRaf);
      function step(now) {
        const p = Math.min(1, (now - start) / dur);
        const eased = 1 - Math.pow(1 - p, 3);
        if (pctEl) pctEl.textContent = Math.round(eased * level) + "%";
        if (p < 1) row._cntRaf = requestAnimationFrame(step);
      }
      row._cntRaf = requestAnimationFrame(step);
    }

    function setupObservers() {
      if (revealObserver) revealObserver.disconnect();
      if (scrambleObserver) scrambleObserver.disconnect();
      if (skillObserver) skillObserver.disconnect();

      const replay = !!state.theme.replayOnScroll;

      // 1. General element reveals (fade/slide/scale/blur)
      revealObserver = new IntersectionObserver((entries) => {
        entries.forEach((entry) => {
          const el = entry.target;
          const delay = el.getAttribute("data-delay") || "0";
          el.style.setProperty("--delay", delay + "ms");

          if (entry.isIntersecting) {
            el.classList.add("is-visible");
            if (!replay) revealObserver.unobserve(el);
          } else if (replay) {
            el.classList.remove("is-visible");
          }
        });
      }, { threshold: 0.12, rootMargin: "0px 0px -40px 0px" });

      document.querySelectorAll("[data-reveal]").forEach((el) => {
        if (prefersReducedMotion) el.classList.add("is-visible");
        else revealObserver.observe(el);
      });

      // 2. Heading decrypt scramble reveal
      scrambleObserver = new IntersectionObserver((entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            scrambleElement(entry.target);
            if (!replay) scrambleObserver.unobserve(entry.target);
          }
        });
      }, { threshold: 0.35 });

      document.querySelectorAll(".scramble-text").forEach(el => scrambleObserver.observe(el));

      // 3. Skill bar segment fill + counter
      skillObserver = new IntersectionObserver((entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            animateSkillRow(entry.target, true);
            if (!replay) skillObserver.unobserve(entry.target);
          } else if (replay) {
            animateSkillRow(entry.target, false);
          }
        });
      }, { threshold: 0.28 });

      document.querySelectorAll(".skill-row").forEach(el => skillObserver.observe(el));
    }

    /* Smooth lerped scroll-linked engine (60fps liquid feel, zero scroll hijacking!) */
    function initScrollEngine() {
      const bar = document.getElementById("scroll-bar");
      const pct = document.getElementById("hud-pct");
      const heroWrap = document.getElementById("hero-parallax");
      const ticker = document.getElementById("scroll-ticker-track");
      const railFill = document.getElementById("timeline-rail-fill");
      const tlWrap = document.getElementById("timeline-wrap");
      const navLinks = Array.from(document.querySelectorAll(".hud-links a"));
      const sections = ["identity", "projects", "stack", "timeline", "contact"]
        .map(id => document.getElementById(id))
        .filter(Boolean);

      let targetY = window.scrollY;
      let smoothY = window.scrollY;

      function onScroll() {
        targetY = window.scrollY;
      }
      window.addEventListener("scroll", onScroll, { passive: true });
      window.addEventListener("resize", onScroll, { passive: true });

      function loop() {
        // Exponential lerp makes scroll-linked FX glide smoothly on mouse wheels & trackpads
        const ease = prefersReducedMotion ? 1 : 0.14;
        smoothY += (targetY - smoothY) * ease;
        if (Math.abs(targetY - smoothY) < 0.08) smoothY = targetY;

        const maxScroll = Math.max(1, document.documentElement.scrollHeight - window.innerHeight);
        const progress = Math.max(0, Math.min(1, smoothY / maxScroll));

        if (bar) bar.style.transform = `scaleX(${progress.toFixed(4)})`;
        if (pct) pct.textContent = String(Math.round(progress * 100)).padStart(2, "0") + "%";

        // Hero parallax depth fade on scroll down
        if (heroWrap && !prefersReducedMotion) {
          const heroRange = window.innerHeight * 0.9;
          const hp = Math.max(0, Math.min(1, smoothY / heroRange));
          heroWrap.style.transform = `translate3d(0, ${(hp * 58).toFixed(1)}px, 0) scale(${(1 - hp * 0.05).toFixed(4)})`;
          heroWrap.style.opacity = String((1 - hp * 0.55).toFixed(3));
        }

        // Scroll-driven horizontal ticker glide
        if (ticker && !prefersReducedMotion) {
          const shift = -(smoothY * 0.42) % (ticker.scrollWidth / 3 || 1);
          ticker.style.transform = `translate3d(${shift.toFixed(1)}px, 0, 0)`;
        }

        // Scroll-drawing vertical Git Log timeline laser rail
        if (railFill && tlWrap) {
          const rect = tlWrap.getBoundingClientRect();
          const triggerStart = window.innerHeight * 0.78;
          const tlProgress = Math.max(0, Math.min(1, (triggerStart - rect.top) / Math.max(1, rect.height)));
          railFill.style.transform = `scaleY(${tlProgress.toFixed(4)})`;

          const nodes = tlWrap.querySelectorAll(".timeline-item");
          nodes.forEach((node) => {
            const nr = node.getBoundingClientRect();
            node.classList.toggle("active-node", nr.top < window.innerHeight * 0.72);
          });
        }

        // Active section highlight in sticky HUD nav
        let currentId = "";
        for (const sec of sections) {
          if (sec.getBoundingClientRect().top <= window.innerHeight * 0.36) {
            currentId = sec.id;
          }
        }
        navLinks.forEach(a => a.classList.toggle("active", a.getAttribute("data-nav") === currentId));

        requestAnimationFrame(loop);
      }

      requestAnimationFrame(loop);
    }

    /* Project card spotlight + subtle 3D tilt */
    function bindCardTilt() {
      if (prefersReducedMotion || window.matchMedia("(pointer: coarse)").matches) return;
      document.querySelectorAll(".project-card").forEach((card) => {
        card.addEventListener("pointermove", (e) => {
          const r = card.getBoundingClientRect();
          const x = e.clientX - r.left;
          const y = e.clientY - r.top;
          card.style.setProperty("--mx", x + "px");
          card.style.setProperty("--my", y + "px");
          const rx = ((y / r.height) - 0.5) * -5;
          const ry = ((x / r.width) - 0.5) * 5;
          card.style.transform = `perspective(700px) rotateX(${rx.toFixed(2)}deg) rotateY(${ry.toFixed(2)}deg) translate3d(0, -3px, 0)`;
        });
        card.addEventListener("pointerleave", () => {
          card.style.transform = "";
        });
      });
    }

    /* Subtle ambient cursor glow on desktop */
    function initCursorGlow() {
      const glow = document.getElementById("cursor-glow");
      if (!glow || prefersReducedMotion || window.matchMedia("(pointer: coarse)").matches) return;
      let gx = -500, gy = -500, tx = -500, ty = -500;
      window.addEventListener("pointermove", (e) => {
        if (!state.theme.cursorGlow) { glow.style.opacity = "0"; return; }
        tx = e.clientX - 170;
        ty = e.clientY - 170;
        glow.style.opacity = "1";
      }, { passive: true });
      window.addEventListener("pointerleave", () => { glow.style.opacity = "0"; });
      (function moveGlow() {
        gx += (tx - gx) * 0.14;
        gy += (ty - gy) * 0.14;
        glow.style.transform = `translate3d(${gx.toFixed(1)}px, ${gy.toFixed(1)}px, 0)`;
        requestAnimationFrame(moveGlow);
      })();
    }

    /* Subtle Matrix digital rain canvas */
    function initMatrixRain() {
      const canvas = document.getElementById("matrix-canvas");
      if (!canvas || prefersReducedMotion) return null;
      const ctx = canvas.getContext("2d");
      const glyphs = "01アイウエオカキクケコ>$/#*";
      let fontSize = 15;
      let cols = 0;
      let drops = [];
      let accentColor = state.theme.accent;
      let opacityVal = Number(state.theme.rain);
      let lastTime = 0;

      function resize() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
        cols = Math.ceil(canvas.width / fontSize);
        drops = Array.from({ length: cols }, () => Math.random() * -40);
      }
      resize();
      window.addEventListener("resize", resize, { passive: true });

      function draw(now) {
        rainRaf = requestAnimationFrame(draw);
        if (opacityVal <= 0) return;
        if (now - lastTime < 55) return; // gentle 18fps background rain = super low CPU
        lastTime = now;

        ctx.fillStyle = "rgba(0, 0, 0, 0.08)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.fillStyle = accentColor;
        ctx.font = fontSize + "px ui-monospace, monospace";
        for (let i = 0; i < drops.length; i++) {
          const ch = glyphs[(Math.random() * glyphs.length) | 0];
          ctx.fillText(ch, i * fontSize, drops[i] * fontSize);
          if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
            drops[i] = 0;
          }
          drops[i] += 0.95;
        }
      }
      rainRaf = requestAnimationFrame(draw);

      return {
        setColor(color, op) {
          accentColor = color;
          opacityVal = op;
        }
      };
    }

    /* =====================================================================
       F. EXPORT GENERATORS (GitHub Pages index.html + README.md + SVGs)
       ===================================================================== */
    function buildHeroSvg() {
      const t = state.theme;
      const avatarData = state.avatarDataUrl || generateDefaultAvatar(t.accent, t.bg, state.username);
      const u = esc(state.username);
      const n = esc(state.name);
      const r = esc(state.role);
      const bio = esc(String(state.shortBio || "").slice(0, 68));
      const skillsLine = esc((state.skills || []).slice(0, 4).map(s => s.name).join("  |  "));

      return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 280" width="880" height="280" role="img" aria-label="${n} hacker terminal profile banner">
  <defs>
    <linearGradient id="scanGlow" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="${esc(t.accent)}" stop-opacity="0"/>
      <stop offset="50%" stop-color="${esc(t.accent)}" stop-opacity="0.11"/>
      <stop offset="100%" stop-color="${esc(t.accent)}" stop-opacity="0"/>
    </linearGradient>
    <pattern id="crtLines" width="4" height="4" patternUnits="userSpaceOnUse">
      <rect width="4" height="2" fill="${esc(t.bg)}" fill-opacity="0"/>
      <rect y="2" width="4" height="2" fill="${esc(t.accent)}" fill-opacity="0.04"/>
    </pattern>
    <clipPath id="cardClip"><rect x="1" y="1" width="878" height="278" rx="8"/></clipPath>
    <clipPath id="avClip"><rect x="36" y="64" width="144" height="144" rx="3"/></clipPath>
    <clipPath id="rv1"><rect x="216" y="128" width="0" height="30"><animate attributeName="width" from="0" to="630" dur="1.5s" begin="0.3s" fill="freeze"/></rect></clipPath>
    <clipPath id="rv2"><rect x="216" y="164" width="0" height="26"><animate attributeName="width" from="0" to="630" dur="1.7s" begin="1.0s" fill="freeze"/></rect></clipPath>
    <clipPath id="rv3"><rect x="216" y="194" width="0" height="26"><animate attributeName="width" from="0" to="630" dur="1.4s" begin="1.9s" fill="freeze"/></rect></clipPath>
  </defs>
  <style><![CDATA[
    .mono { font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace; }
    .blink { animation: blink 1s step-end infinite; }
    .pulse { animation: pulse 2.2s ease-in-out infinite; }
    @keyframes blink { 0%,49% { opacity: 1; } 50%,100% { opacity: 0; } }
    @keyframes pulse { 0%,100% { opacity: 1; } 50% { opacity: 0.35; } }
  ]]></style>
  <rect x="1" y="1" width="878" height="278" rx="8" fill="${esc(t.bg)}" stroke="${esc(t.border)}" stroke-width="1.5"/>
  <g clip-path="url(#cardClip)">
    <rect x="1" y="1" width="878" height="34" fill="${esc(t.panel)}"/>
    <line x1="1" y1="35" x2="879" y2="35" stroke="${esc(t.border)}" stroke-width="1"/>
    <rect x="1" y="35" width="878" height="244" fill="url(#crtLines)"/>
    <rect x="1" y="-60" width="878" height="60" fill="url(#scanGlow)">
      <animate attributeName="y" from="-60" to="280" dur="5.5s" repeatCount="indefinite"/>
    </rect>
  </g>
  <circle cx="22" cy="18" r="5" fill="${esc(t.border)}"/>
  <circle cx="40" cy="18" r="5" fill="${esc(t.muted)}"/>
  <circle cx="58" cy="18" r="5" fill="${esc(t.accent)}"/>
  <text x="76" y="22" fill="${esc(t.muted)}" font-size="12" class="mono">root@github:~/${u} — bash</text>
  <circle cx="786" cy="18" r="4" fill="${esc(t.accent)}" class="pulse"/>
  <text x="798" y="22" fill="${esc(t.accent)}" font-size="11" letter-spacing="1.2" class="mono">ONLINE</text>
  <rect x="30" y="58" width="156" height="190" rx="4" fill="${esc(t.panel)}" stroke="${esc(t.border)}" stroke-width="1"/>
  <path d="M30 76 V58 H48 M168 58 H186 V76 M30 230 V248 H48 M168 248 H186 V230" fill="none" stroke="${esc(t.accent)}" stroke-width="2"/>
  <image href="${avatarData}" x="36" y="64" width="144" height="144" preserveAspectRatio="xMidYMid slice" clip-path="url(#avClip)"/>
  <text x="108" y="232" text-anchor="middle" fill="${esc(t.accent)}" font-size="10.5" letter-spacing="1" class="mono">${esc(state.avatarId || "ID: 0x01A4")}</text>
  <text x="218" y="78" fill="${esc(t.muted)}" font-size="13" class="mono">$ whoami</text>
  <text x="218" y="118" fill="${esc(t.accent)}" font-size="35" font-weight="700" class="mono">${n}</text>
  <g clip-path="url(#rv1)"><text x="218" y="149" fill="${esc(t.text)}" font-size="14.5" class="mono">@${u}  //  ${r}</text></g>
  <g clip-path="url(#rv2)"><text x="218" y="182" fill="${esc(t.text)}" font-size="12.5" class="mono" opacity="0.9">&gt; ${bio}</text></g>
  <g clip-path="url(#rv3)"><text x="218" y="211" fill="${esc(t.muted)}" font-size="12" class="mono">&gt; ${skillsLine}</text></g>
  <text x="218" y="244" fill="${esc(t.accent)}" font-size="12.5" class="mono">$ ./open_scroll_portfolio.sh</text>
  <rect x="444" y="232" width="9" height="14" fill="${esc(t.accent)}" class="blink"/>
</svg>`;
    }

    function buildDividerSvg() {
      const t = state.theme;
      return `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 880 12" width="880" height="12" role="presentation">
  <defs>
    <linearGradient id="pulseLine" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="${esc(t.accent)}" stop-opacity="0"/>
      <stop offset="50%" stop-color="${esc(t.accent)}" stop-opacity="1"/>
      <stop offset="100%" stop-color="${esc(t.accent)}" stop-opacity="0"/>
    </linearGradient>
  </defs>
  <rect width="880" height="12" fill="${esc(t.bg)}"/>
  <rect x="0" y="5" width="880" height="2" fill="${esc(t.border)}"/>
  <rect x="-180" y="4" width="180" height="4" fill="url(#pulseLine)">
    <animate attributeName="x" from="-180" to="880" dur="3.4s" repeatCount="indefinite"/>
  </rect>
</svg>`;
    }

    function buildReadmeMd() {
      const u = state.username;
      const site = state.siteUrl || `https://${u}.github.io`;
      const rows = (state.projects || []).map(p =>
        `| **[\`${p.name}\`](${p.repoUrl || "#"})** | \`${p.stack}\` | ${p.description} |`
      ).join("\n");

      return `<div align="center">

<img src="./assets/hero-terminal.svg" alt="${state.name} hacker terminal banner" width="100%" />

<br />

<a href="${site}">
  <code>&nbsp;[ &gt;_ LAUNCH SCROLL-BASED PROFILE SITE ]&nbsp;</code>
</a>
${state.email ? `&nbsp;&nbsp;\n<a href="mailto:${state.email}">\n  <code>&nbsp;[ &gt;_ CONTACT ]&nbsp;</code>\n</a>` : ""}

</div>

<p align="center">
  <img src="./assets/scanline-divider.svg" alt="" width="100%" />
</p>

### \`$ cat ./profile.sys\`

\`\`\`ini
[identity]
handle   = @${u}
role     = ${state.role}
location = ${state.location}
status   = ${state.status}
theme    = ${state.theme.preset} (${state.theme.bg} / ${state.theme.accent})
\`\`\`

### \`$ ls -la ./pinned-repos\`

| Repo | Stack | Description |
| :--- | :--- | :--- |
${rows}

<p align="center">
  <img src="./assets/scanline-divider.svg" alt="" width="100%" />
</p>

<div align="center">
  <sub>\`END_OF_TRANSMISSION // @${u.toUpperCase()} // PURE DARK MODE\`</sub>
</div>
`;
    }

    function buildStandaloneHtml(keepEditor) {
      const exported = deepClone(state);
      exported.showEditorButton = !!keepEditor;
      const jsonBlock = JSON.stringify(exported, null, 2).replace(/<\//g, "<\\/");
      const replacement = `/* __CONFIG_START__ */\n    const DEFAULT_PROFILE = ${jsonBlock};\n    /* __CONFIG_END__ */`;
      return __PRISTINE_HTML__.replace(
        /\/\* __CONFIG_START__ \*\/[\s\S]*?\/\* __CONFIG_END__ \*\//,
        () => replacement
      );
    }

    function downloadFile(filename, content, mime) {
      const blob = new Blob([content], { type: mime });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      setTimeout(() => URL.revokeObjectURL(url), 1000);
      showToast(`Downloaded ${filename}`);
    }

    function updateReadmePreview() {
      const box = document.getElementById("readme-preview");
      if (box) box.value = buildReadmeMd();
    }

    /* =====================================================================
       G. LIVE EDITOR DRAWER WIRING
       ===================================================================== */
    function initEditor() {
      const fab = document.getElementById("editor-fab");
      const drawer = document.getElementById("editor-drawer");
      const backdrop = document.getElementById("editor-backdrop");
      const closeBtn = document.getElementById("editor-close");

      function openDrawer() {
        syncEditorFields();
        drawer.classList.add("open");
        backdrop.classList.add("open");
      }
      function closeDrawer() {
        drawer.classList.remove("open");
        backdrop.classList.remove("open");
      }

      fab.addEventListener("click", openDrawer);
      closeBtn.addEventListener("click", closeDrawer);
      backdrop.addEventListener("click", closeDrawer);
      window.addEventListener("keydown", (e) => {
        if (e.key === "Escape" && drawer.classList.contains("open")) closeDrawer();
      });

      // Tabs
      document.querySelectorAll(".drawer-tab").forEach((tab) => {
        tab.addEventListener("click", () => {
          const target = tab.getAttribute("data-tab");
          document.querySelectorAll(".drawer-tab").forEach(t => t.classList.toggle("active", t === tab));
          document.querySelectorAll(".tab-pane").forEach(p => p.classList.toggle("active", p.getAttribute("data-pane") === target));
          if (target === "export") updateReadmePreview();
        });
      });

      // Build preset buttons
      const presetGrid = document.getElementById("preset-grid");
      presetGrid.innerHTML = Object.entries(THEME_PRESETS)
        .map(([key, p]) => `
          <button type="button" class="preset-btn" data-preset="${key}">
            <span class="preset-swatch" style="background:${p.accent};box-shadow:0 0 8px ${p.accent};"></span>
            <span>${p.label}</span>
          </button>
        `)
        .join("");

      presetGrid.querySelectorAll(".preset-btn").forEach((btn) => {
        btn.addEventListener("click", async () => {
          const key = btn.getAttribute("data-preset");
          const p = THEME_PRESETS[key];
          if (!p) return;
          state.theme.preset = key;
          state.theme.bg = p.bg;
          state.theme.panel = p.panel;
          state.theme.accent = p.accent;
          state.theme.text = p.text;
          state.theme.muted = p.muted;
          state.theme.border = p.border;
          if (state.rawAvatarDataUrl) {
            state.avatarDataUrl = await processPhotoToDataUrl(state.rawAvatarDataUrl, state.avatarStyle, state.theme.accent);
          }
          saveState();
          syncEditorFields();
          renderAll();
          showToast(`Theme applied: ${p.label}`);
        });
      });

      // Avatar upload + style switcher
      document.getElementById("inp-avatar-file").addEventListener("change", (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = async () => {
          state.rawAvatarDataUrl = reader.result;
          state.avatarDataUrl = await processPhotoToDataUrl(state.rawAvatarDataUrl, state.avatarStyle || "crt", state.theme.accent);
          saveState();
          renderAll();
          showToast("Profile photo processed!");
        };
        reader.readAsDataURL(file);
      });

      document.querySelectorAll(".avatar-style-btn").forEach((btn) => {
        btn.addEventListener("click", async () => {
          state.avatarStyle = btn.getAttribute("data-avatar-style");
          if (state.rawAvatarDataUrl) {
            state.avatarDataUrl = await processPhotoToDataUrl(state.rawAvatarDataUrl, state.avatarStyle, state.theme.accent);
          }
          saveState();
          syncEditorFields();
          renderAll();
          showToast(`Avatar style: ${state.avatarStyle}`);
        });
      });

      // Profile text bindings
      const bindInput = (id, setter) => {
        const el = document.getElementById(id);
        el.addEventListener("input", () => {
          setter(el.value);
          saveState();
          renderAll();
        });
      };

      bindInput("inp-name", v => state.name = v);
      bindInput("inp-username", v => state.username = v.replace(/\s+/g, ""));
      bindInput("inp-role", v => state.role = v);
      bindInput("inp-short-bio", v => state.shortBio = v);
      bindInput("inp-typing", v => state.typingPhrases = v.split("\n").map(s => s.trim()).filter(Boolean));
      bindInput("inp-bio", v => state.bioParagraphs = v.split(/\n\s*\n/).map(s => s.trim()).filter(Boolean));
      bindInput("inp-location", v => state.location = v);
      bindInput("inp-email", v => state.email = v);
      bindInput("inp-status", v => state.status = v);
      bindInput("inp-site-url", v => state.siteUrl = v);

      // Theme color pickers
      const colorMap = [
        ["clr-bg", "bg"], ["clr-panel", "panel"], ["clr-accent", "accent"],
        ["clr-text", "text"], ["clr-muted", "muted"], ["clr-border", "border"]
      ];
      colorMap.forEach(([id, key]) => {
        document.getElementById(id).addEventListener("input", async (e) => {
          state.theme[key] = e.target.value;
          state.theme.preset = "custom";
          if (key === "accent" && state.rawAvatarDataUrl) {
            state.avatarDataUrl = await processPhotoToDataUrl(state.rawAvatarDataUrl, state.avatarStyle, state.theme.accent);
          }
          saveState();
          applyTheme();
          if (!state.avatarDataUrl) {
            document.getElementById("profile-avatar").src = generateDefaultAvatar(state.theme.accent, state.theme.bg, state.username);
          }
          updateReadmePreview();
        });
      });

      // Sliders & FX toggles
      document.getElementById("rng-scanlines").addEventListener("input", (e) => {
        state.theme.scanlines = Number(e.target.value);
        document.getElementById("val-scanlines").textContent = state.theme.scanlines + "%";
        saveState(); applyTheme();
      });
      document.getElementById("rng-rain").addEventListener("input", (e) => {
        state.theme.rain = Number(e.target.value);
        document.getElementById("val-rain").textContent = state.theme.rain + "%";
        saveState(); applyTheme();
      });
      document.getElementById("rng-glow").addEventListener("input", (e) => {
        state.theme.glow = Number(e.target.value);
        document.getElementById("val-glow").textContent = state.theme.glow + "%";
        saveState(); applyTheme();
      });
      document.getElementById("sel-speed").addEventListener("change", (e) => {
        state.theme.animSpeed = e.target.value;
        saveState(); applyTheme();
      });
      document.getElementById("chk-replay").addEventListener("change", (e) => {
        state.theme.replayOnScroll = e.target.checked;
        saveState(); setupObservers();
      });
      document.getElementById("chk-scramble").addEventListener("change", (e) => {
        state.theme.scrambleHeadings = e.target.checked;
        saveState();
      });
      document.getElementById("chk-cursor").addEventListener("change", (e) => {
        state.theme.cursorGlow = e.target.checked;
        saveState(); applyTheme();
      });

      // Content add buttons
      document.getElementById("btn-add-project").addEventListener("click", () => {
        state.projects.push({ name: "new-project", status: "ACTIVE", stack: "HTML, CSS, JS", description: "Describe what you built.", repoUrl: `https://github.com/${state.username}/new-project`, liveUrl: "" });
        saveState(); renderContentEditors(); renderAll();
      });
      document.getElementById("btn-add-skill").addEventListener("click", () => {
        state.skills.push({ name: "New Skill", level: 75 });
        saveState(); renderContentEditors(); renderAll();
      });
      document.getElementById("btn-add-log").addEventListener("click", () => {
        state.timeline.unshift({ date: "2026-12 // commit new01", title: "New Milestone", detail: "Short summary of what shipped." });
        saveState(); renderContentEditors(); renderAll();
      });

      // Export buttons
      document.getElementById("btn-dl-html").addEventListener("click", () => {
        const keep = document.getElementById("chk-keep-editor").checked;
        downloadFile("index.html", buildStandaloneHtml(keep), "text/html;charset=utf-8");
      });
      document.getElementById("btn-dl-hero-svg").addEventListener("click", () => {
        downloadFile("hero-terminal.svg", buildHeroSvg(), "image/svg+xml;charset=utf-8");
      });
      document.getElementById("btn-dl-divider-svg").addEventListener("click", () => {
        downloadFile("scanline-divider.svg", buildDividerSvg(), "image/svg+xml;charset=utf-8");
      });
      document.getElementById("btn-dl-readme").addEventListener("click", () => {
        downloadFile("README.md", buildReadmeMd(), "text/markdown;charset=utf-8");
      });
      document.getElementById("btn-copy-readme").addEventListener("click", () => {
        copyText(buildReadmeMd(), "README.md copied!");
      });

      // Reset
      document.getElementById("btn-reset").addEventListener("click", () => {
        if (!confirm("Reset all profile content and colors back to defaults?")) return;
        localStorage.removeItem(STORAGE_KEY);
        state = deepClone(DEFAULT_PROFILE);
        syncEditorFields();
        renderAll();
        showToast("Reset to default black & green theme");
      });
    }

    function syncEditorFields() {
      document.getElementById("inp-name").value = state.name || "";
      document.getElementById("inp-username").value = state.username || "";
      document.getElementById("inp-role").value = state.role || "";
      document.getElementById("inp-short-bio").value = state.shortBio || "";
      document.getElementById("inp-typing").value = (state.typingPhrases || []).join("\n");
      document.getElementById("inp-bio").value = (state.bioParagraphs || []).join("\n\n");
      document.getElementById("inp-location").value = state.location || "";
      document.getElementById("inp-email").value = state.email || "";
      document.getElementById("inp-status").value = state.status || "";
      document.getElementById("inp-site-url").value = state.siteUrl || "";

      document.getElementById("clr-bg").value = state.theme.bg;
      document.getElementById("clr-panel").value = state.theme.panel;
      document.getElementById("clr-accent").value = state.theme.accent;
      document.getElementById("clr-text").value = state.theme.text;
      document.getElementById("clr-muted").value = state.theme.muted;
      document.getElementById("clr-border").value = state.theme.border;

      document.getElementById("rng-scanlines").value = state.theme.scanlines;
      document.getElementById("val-scanlines").textContent = state.theme.scanlines + "%";
      document.getElementById("rng-rain").value = state.theme.rain;
      document.getElementById("val-rain").textContent = state.theme.rain + "%";
      document.getElementById("rng-glow").value = state.theme.glow;
      document.getElementById("val-glow").textContent = state.theme.glow + "%";
      document.getElementById("sel-speed").value = state.theme.animSpeed || "0.72s";
      document.getElementById("chk-replay").checked = !!state.theme.replayOnScroll;
      document.getElementById("chk-scramble").checked = !!state.theme.scrambleHeadings;
      document.getElementById("chk-cursor").checked = !!state.theme.cursorGlow;

      document.querySelectorAll(".preset-btn").forEach(b => b.classList.toggle("active", b.getAttribute("data-preset") === state.theme.preset));
      document.querySelectorAll(".avatar-style-btn").forEach(b => b.classList.toggle("active", b.getAttribute("data-avatar-style") === state.avatarStyle));

      renderContentEditors();
      updateReadmePreview();
    }

    function renderContentEditors() {
      // Projects editor
      const pWrap = document.getElementById("edit-projects-list");
      pWrap.innerHTML = "";
      state.projects.forEach((p, i) => {
        const card = document.createElement("div");
        card.className = "list-editor-card";
        card.innerHTML = `
          <div class="list-editor-head">
            <span>Repo #${i + 1}</span>
            <div class="list-editor-actions">
              <button type="button" class="btn btn-ghost btn-sm" data-act="up">↑</button>
              <button type="button" class="btn btn-ghost btn-sm" data-act="down">↓</button>
              <button type="button" class="btn btn-danger btn-sm" data-act="del">×</button>
            </div>
          </div>
          <input class="field-input" data-k="name" placeholder="Repo name" value="${esc(p.name)}" />
          <input class="field-input" data-k="status" placeholder="Status (LIVE/ACTIVE/WIP)" value="${esc(p.status)}" />
          <input class="field-input" data-k="stack" placeholder="Stack (comma separated)" value="${esc(p.stack)}" />
          <textarea class="field-textarea" data-k="description" placeholder="Short description">${esc(p.description)}</textarea>
          <input class="field-input" data-k="repoUrl" placeholder="GitHub repo URL" value="${esc(p.repoUrl)}" />
          <input class="field-input" data-k="liveUrl" placeholder="Live URL (optional)" value="${esc(p.liveUrl)}" />
        `;
        card.querySelectorAll("[data-k]").forEach(inp => {
          inp.addEventListener("input", () => {
            p[inp.getAttribute("data-k")] = inp.value;
            saveState(); renderAll();
          });
        });
        card.querySelector('[data-act="up"]').addEventListener("click", () => {
          if (i > 0) { [state.projects[i - 1], state.projects[i]] = [state.projects[i], state.projects[i - 1]]; saveState(); renderContentEditors(); renderAll(); }
        });
        card.querySelector('[data-act="down"]').addEventListener("click", () => {
          if (i < state.projects.length - 1) { [state.projects[i + 1], state.projects[i]] = [state.projects[i], state.projects[i + 1]]; saveState(); renderContentEditors(); renderAll(); }
        });
        card.querySelector('[data-act="del"]').addEventListener("click", () => {
          state.projects.splice(i, 1); saveState(); renderContentEditors(); renderAll();
        });
        pWrap.appendChild(card);
      });

      // Skills editor
      const sWrap = document.getElementById("edit-skills-list");
      sWrap.innerHTML = "";
      state.skills.forEach((s, i) => {
        const card = document.createElement("div");
        card.className = "list-editor-card";
        card.innerHTML = `
          <div class="list-editor-head">
            <span>Skill #${i + 1} (${s.level}%)</span>
            <button type="button" class="btn btn-danger btn-sm" data-act="del">×</button>
          </div>
          <input class="field-input" data-k="name" value="${esc(s.name)}" placeholder="Skill name" />
          <input type="range" min="5" max="100" step="1" data-k="level" value="${Number(s.level) || 0}" />
        `;
        card.querySelector('[data-k="name"]').addEventListener("input", (e) => {
          s.name = e.target.value; saveState(); renderAll();
        });
        card.querySelector('[data-k="level"]').addEventListener("input", (e) => {
          s.level = Number(e.target.value);
          card.querySelector(".list-editor-head span").textContent = `Skill #${i + 1} (${s.level}%)`;
          saveState(); renderAll();
        });
        card.querySelector('[data-act="del"]').addEventListener("click", () => {
          state.skills.splice(i, 1); saveState(); renderContentEditors(); renderAll();
        });
        sWrap.appendChild(card);
      });

      // Timeline editor
      const tWrap = document.getElementById("edit-timeline-list");
      tWrap.innerHTML = "";
      state.timeline.forEach((item, i) => {
        const card = document.createElement("div");
        card.className = "list-editor-card";
        card.innerHTML = `
          <div class="list-editor-head">
            <span>Log #${i + 1}</span>
            <button type="button" class="btn btn-danger btn-sm" data-act="del">×</button>
          </div>
          <input class="field-input" data-k="date" value="${esc(item.date)}" placeholder="Date / Commit Hash" />
          <input class="field-input" data-k="title" value="${esc(item.title)}" placeholder="Milestone title" />
          <textarea class="field-textarea" data-k="detail" placeholder="Details">${esc(item.detail)}</textarea>
        `;
        card.querySelectorAll("[data-k]").forEach(inp => {
          inp.addEventListener("input", () => {
            item[inp.getAttribute("data-k")] = inp.value; saveState(); renderAll();
          });
        });
        card.querySelector('[data-act="del"]').addEventListener("click", () => {
          state.timeline.splice(i, 1); saveState(); renderContentEditors(); renderAll();
        });
        tWrap.appendChild(card);
      });
    }

    /* Mobile navigation toggle */
    function initMobileNav() {
      const btn = document.getElementById("nav-toggle");
      const list = document.getElementById("hud-links");
      btn.addEventListener("click", () => {
        const open = list.classList.toggle("open");
        btn.setAttribute("aria-expanded", String(open));
        btn.textContent = open ? "[×]" : "[≡]";
      });
      list.querySelectorAll("a").forEach(a => a.addEventListener("click", () => {
        list.classList.remove("open");
        btn.setAttribute("aria-expanded", "false");
        btn.textContent = "[≡]";
      }));
    }


    /* =====================================================================
       LIVE GITHUB AUTO-SYNC ENGINE (Zero manual edits when adding repos!)
       ===================================================================== */
    const GH_CACHE_TTL_MS = 10 * 60 * 1000;

    function ghCacheKey(username) {
      return `hacker_profile_gh_cache_${String(username || "x0kushal").toLowerCase()}_v1`;
    }

    function fmtCompactNum(n) {
      const val = Number(n) || 0;
      return val >= 1000 ? `${(val / 1000).toFixed(1)}k` : String(val);
    }

    function renderFilterChips() {
      const wrap = document.getElementById("gh-filter-chips");
      if (!wrap) return;
      const counts = new Map();
      (state.projects || []).forEach(p => {
        const lang = String(p.language || String(p.stack || "").split(",")[0] || "CODE").trim().toUpperCase();
        if (!lang) return;
        counts.set(lang, (counts.get(lang) || 0) + 1);
      });
      const chips = ["ALL", ...Array.from(counts.entries()).sort((a, b) => b[1] - a[1]).map(e => e[0])];
      if (!chips.includes(activeLangFilter)) activeLangFilter = "ALL";
      wrap.innerHTML = chips.map(ch => {
        const label = ch === "ALL" ? `ALL (${(state.projects || []).length})` : `${ch} (${counts.get(ch)})`;
        const cls = ch === activeLangFilter ? "filter-chip is-active" : "filter-chip";
        return `<button type="button" class="${cls}" data-lang="${esc(ch)}">${esc(label)}</button>`;
      }).join("");
      wrap.querySelectorAll(".filter-chip").forEach(btn => {
        btn.addEventListener("click", () => {
          activeLangFilter = btn.getAttribute("data-lang") || "ALL";
          renderFilterChips();
          renderFilteredProjects();
          setupObservers();
          bindCardTilt();
        });
      });
    }

    function renderFilteredProjects() {
      const box = document.getElementById("projects-container");
      if (!box) return;
      const q = repoSearchQuery.trim().toLowerCase();
      const filtered = (state.projects || []).filter(p => {
        const primary = String(p.language || String(p.stack || "").split(",")[0] || "CODE").trim().toUpperCase();
        const langOk = activeLangFilter === "ALL" || primary === activeLangFilter;
        const hay = `${p.name || ""} ${p.description || ""} ${p.stack || ""} ${p.language || ""}`.toLowerCase();
        const qOk = !q || hay.includes(q);
        return langOk && qOk;
      });
      if (!filtered.length) {
        box.innerHTML = `<div class="project-empty">[NO MATCH] No repositories match "${esc(repoSearchQuery || activeLangFilter)}". Try clearing the filter.</div>`;
        return;
      }
      box.innerHTML = filtered.map((p, idx) => {
        const stackTags = String(p.stack || "").split(",").map(s => s.trim()).filter(Boolean);
        const delay = Math.min(idx * 70, 350);
        const hasMeta = (p.stars !== undefined) || p.updated;
        return `
          <article class="project-card" data-reveal="up" data-delay="${delay}">
            <div class="project-top">
              <h3 class="project-name">${esc(p.name)}</h3>
              <span class="project-status">${esc(p.status || "ACTIVE")}</span>
            </div>
            <p class="project-desc">${esc(p.description || "No description yet — open on GitHub to view source.")}</p>
            <div class="project-stack">${stackTags.map(t => `<span class="tag-chip">${esc(t)}</span>`).join("")}</div>
            ${hasMeta ? `
              <div class="project-meta-row">
                <span>&#x2605; ${Number(p.stars) || 0} &nbsp;&#x00B7;&nbsp; forks: ${Number(p.forks) || 0}</span>
                <span>${p.updated ? `upd ${esc(p.updated)}` : ""}</span>
              </div>
            ` : ""}
            <div class="project-links">
              ${p.repoUrl ? `<a href="${esc(safeUrl(p.repoUrl))}" target="_blank" rel="noopener noreferrer">[ source &#x2197; ]</a>` : ""}
              ${p.liveUrl ? `<a href="${esc(safeUrl(p.liveUrl))}" target="_blank" rel="noopener noreferrer">[ live demo &#x2197; ]</a>` : ""}
            </div>
          </article>
        `;
      }).join("");
      renderFilterChips();
    }

    function updateHeroStats(user, repos, langEntries) {
      const rEl = document.getElementById("stat-repos");
      const sEl = document.getElementById("stat-stars");
      const fEl = document.getElementById("stat-followers");
      const lEl = document.getElementById("stat-lang");
      const totalStars = (repos || []).reduce((acc, r) => acc + (Number(r.stargazers_count) || 0), 0);
      if (rEl) rEl.textContent = fmtCompactNum(user && user.public_repos != null ? user.public_repos : (repos || []).length);
      if (sEl) sEl.textContent = fmtCompactNum(totalStars);
      if (fEl) fEl.textContent = fmtCompactNum(user && user.followers != null ? user.followers : 0);
      if (lEl) lEl.textContent = langEntries.length ? String(langEntries[0][0]).toUpperCase().slice(0, 9) : "CODE";
    }

    function setSyncStatus(msg, isError) {
      const textEl = document.getElementById("gh-sync-text");
      const dotEl = document.getElementById("gh-sync-dot");
      if (textEl) textEl.textContent = msg;
      if (dotEl) dotEl.classList.toggle("is-error", !!isError);
    }

    function applyGitHubPayload(user, rawRepos, syncedAtMs, fromCache) {
      const repos = (rawRepos || [])
        .filter(r => !r.private && (state.includeForks || !r.fork))
        .sort((a, b) => String(b.pushed_at || "").localeCompare(String(a.pushed_at || "")));

      // Language distribution
      const langCounts = new Map();
      repos.forEach(r => {
        const lang = r.language || "Other";
        langCounts.set(lang, (langCounts.get(lang) || 0) + Math.max(1, Number(r.size) || 1));
      });
      const langEntries = Array.from(langCounts.entries()).sort((a, b) => b[1] - a[1]);
      const langTotal = langEntries.reduce((sum, e) => sum + e[1], 0) || 1;

      if (user && user.avatar_url) {
        liveGhAvatarUrl = user.avatar_url;
      }
      if (user && user.bio && !state._customBioLocked) {
        state.shortBio = user.bio;
      }
      if (user && user.location) {
        state.location = user.location;
      }

      const nowMs = Date.now();
      state.projects = repos.map(r => {
        const pushed = r.pushed_at ? new Date(r.pushed_at) : null;
        const daysAgo = pushed ? (nowMs - pushed.getTime()) / 86400000 : 999;
        const topics = Array.isArray(r.topics) ? r.topics.slice(0, 2) : [];
        const stackArr = [r.language || "Code", ...topics].filter(Boolean);
        let liveUrl = r.homepage || "";
        if (!liveUrl && String(r.name || "").toLowerCase() === `${String(state.username).toLowerCase()}.github.io`) {
          liveUrl = `https://${state.username}.github.io`;
        }
        return {
          name: r.name || "untitled",
          status: daysAgo <= 14 ? "NEW" : (daysAgo <= 45 ? "ACTIVE" : "PUBLIC"),
          stack: stackArr.join(", "),
          language: r.language || "Code",
          description: r.description || "Open-source repository synced live from GitHub.",
          repoUrl: r.html_url || `https://github.com/${state.username}/${r.name}`,
          liveUrl,
          stars: Number(r.stargazers_count) || 0,
          forks: Number(r.forks_count) || 0,
          updated: r.pushed_at ? String(r.pushed_at).slice(0, 10) : ""
        };
      });

      if (langEntries.length) {
        state.skills = langEntries.slice(0, 6).map(([lang, weight]) => ({
          name: lang,
          level: Math.max(8, Math.round((weight / langTotal) * 100))
        }));
      }

      if (repos.length) {
        state.timeline = repos.slice(0, 6).map(r => ({
          date: `${String(r.pushed_at || "").slice(0, 10) || "recent"} // ${r.language || "code"}`,
          title: `Updated ${r.name}`,
          detail: r.description || `Pushed changes to github.com/${state.username}/${r.name}.`
        }));
      }

      updateHeroStats(user, repos, langEntries);
      renderAll();

      const t = new Date(syncedAtMs || Date.now());
      const hhmm = `${String(t.getHours()).padStart(2, "0")}:${String(t.getMinutes()).padStart(2, "0")}`;
      const totalStars = repos.reduce((acc, r) => acc + (Number(r.stargazers_count) || 0), 0);
      setSyncStatus(
        `LIVE GITHUB SYNC // @${state.username} · ${repos.length} repos · ★ ${totalStars} · ${fromCache ? "cached" : "updated"} ${hhmm}`,
        false
      );
    }

    async function syncGitHubData(force) {
      if (state.autoSyncGitHub === false) {
        setSyncStatus(`MANUAL MODE // Auto-sync paused in [ >_ EDIT / THEME ]`, false);
        updateHeroStats({ public_repos: (state.projects || []).length, followers: 0 }, [], []);
        return;
      }
      if (isSyncingGh) return;

      const userHandle = String(state.username || "x0kushal").trim();
      const cacheKey = ghCacheKey(userHandle);
      if (!force) {
        try {
          const cachedRaw = localStorage.getItem(cacheKey);
          if (cachedRaw) {
            const cached = JSON.parse(cachedRaw);
            if (cached && cached.user && Array.isArray(cached.repos) && (Date.now() - cached.savedAt) < GH_CACHE_TTL_MS) {
              applyGitHubPayload(cached.user, cached.repos, cached.savedAt, true);
              return;
            }
          }
        } catch (e) { /* ignore storage errors */ }
      }

      isSyncingGh = true;
      const syncBtn = document.getElementById("gh-sync-now");
      if (syncBtn) syncBtn.disabled = true;
      setSyncStatus(`Syncing live repositories for @${userHandle}...`, false);

      try {
        const hdrs = { Accept: "application/vnd.github+json" };
        const [userResp, reposResp] = await Promise.all([
          fetch(`https://api.github.com/users/${encodeURIComponent(userHandle)}`, { headers: hdrs }),
          fetch(`https://api.github.com/users/${encodeURIComponent(userHandle)}/repos?sort=pushed&direction=desc&type=owner&per_page=100`, { headers: hdrs })
        ]);
        if (!userResp.ok || !reposResp.ok) {
          throw new Error(`GitHub API HTTP ${!userResp.ok ? userResp.status : reposResp.status}`);
        }
        const user = await userResp.json();
        const repos = await reposResp.json();
        const savedAt = Date.now();
        try {
          localStorage.setItem(cacheKey, JSON.stringify({ user, repos, savedAt }));
        } catch (e) { /* quota ignore */ }
        applyGitHubPayload(user, repos, savedAt, false);
        if (force) showToast(`Synced ${repos.length} repositories from @${userHandle}`);
      } catch (err) {
        let usedStale = false;
        try {
          const cachedRaw = localStorage.getItem(cacheKey);
          if (cachedRaw) {
            const cached = JSON.parse(cachedRaw);
            if (cached && cached.user && Array.isArray(cached.repos)) {
              applyGitHubPayload(cached.user, cached.repos, cached.savedAt, true);
              setSyncStatus(`OFFLINE CACHE // Using last snapshot for @${userHandle}`, true);
              usedStale = true;
            }
          }
        } catch (e) { /* ignore */ }
        if (!usedStale) {
          setSyncStatus(`API unreachable (${err.message || "offline"}) — showing local archive`, true);
          updateHeroStats({ public_repos: (state.projects || []).length, followers: 0 }, [], []);
        }
      } finally {
        isSyncingGh = false;
        if (syncBtn) syncBtn.disabled = false;
      }
    }

    function initGitHubSyncControls() {
      const searchEl = document.getElementById("gh-repo-search");
      const syncBtn = document.getElementById("gh-sync-now");
      if (searchEl) {
        searchEl.addEventListener("input", () => {
          repoSearchQuery = searchEl.value || "";
          renderFilteredProjects();
          setupObservers();
          bindCardTilt();
        });
      }
      if (syncBtn) {
        syncBtn.addEventListener("click", () => syncGitHubData(true));
      }
    }

    /* =====================================================================
       H. BOOT SEQUENCE
       ===================================================================== */
    rainController = initMatrixRain();
    renderAll();
    initScrollEngine();
    initCursorGlow();
    initMobileNav();
    initEditor();
    initGitHubSyncControls();
    syncGitHubData(false);
  </script>
</body>
</html>
