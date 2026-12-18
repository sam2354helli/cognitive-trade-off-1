# cognitive-trade-off-1
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Cognitive Trade-off Study — Brain Type &amp; Charisma Map</title>

    <style>
        /* =========================================================
           1. DESIGN TOKENS & RESET (ZERO EXTERNAL DEPENDENCIES)
           ========================================================= */
        :root {
            --bg-deep: #050817;
            --bg-mid: #0d1538;
            --glass-bg: rgba(13, 21, 48, 0.86);
            --glass-bg-soft: rgba(18, 29, 64, 0.82);
            --glass-border: rgba(148, 163, 255, 0.30);
            --text-main: #f1f5f9;
            --text-soft: #cbd5e1;
            --text-muted: #94a3b8;
            --logic: #818cf8;
            --logic-strong: #4f46e5;
            --social: #2dd4bf;
            --social-strong: #0d9488;
            --explorer: #fbbf24;
            --memory: #c084fc;
            --emerald: #34d399;
            --rose: #fb7185;
            --radius-xl: 22px;
            --radius-lg: 16px;
            --radius-md: 12px;
            --shadow-card: 0 18px 40px -20px rgba(0, 0, 0, 0.82);
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            margin: 0;
            padding: 0;
            min-height: 100%;
            width: 100%;
            overflow-x: hidden;
            overflow-wrap: break-word;
            background: radial-gradient(circle at 50% 22%, #17255a 0%, #0b1332 52%, #050817 100%);
            color: var(--text-main);
            font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
            line-height: 1.5;
            -webkit-tap-highlight-color: transparent;
        }

        h1, h2, h3, h4 {
            margin: 0;
            letter-spacing: -0.02em;
            line-height: 1.22;
            font-weight: 800;
        }

        p { margin: 0; }

        a {
            color: #93c5fd;
            text-decoration: underline;
            text-underline-offset: 3px;
        }

        a:hover { color: #5eead4; }

        button {
            font-family: inherit;
            cursor: pointer;
            border: none;
            background: none;
            color: inherit;
        }

        button:focus-visible,
        input:focus-visible {
            outline: 2px solid #5eead4;
            outline-offset: 2px;
        }

        .hidden { display: none !important; }

        /* =========================================================
           2. GPU-PROMOTED ANIMATED CANVAS & FX LAYER (ZERO LAG)
           ========================================================= */
        #neural-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 1;
            pointer-events: none;
            display: block;
            transform: translateZ(0);
            will-change: transform;
        }

        #fx-layer {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            z-index: 9998;
            pointer-events: none;
            overflow: hidden;
            transform: translateZ(0);
        }

        .app-shell {
            position: relative;
            z-index: 10;
            min-height: 100vh;
            width: 100%;
            display: flex;
            flex-direction: column;
        }

        /* =========================================================
           3. STICKY HEADER (NO BLUR FILTER, CLEAN MOBILE WRAPPING)
           ========================================================= */
        .top-header {
            position: sticky;
            top: 0;
            z-index: 50;
            background: rgba(6, 10, 26, 0.95);
            border-bottom: 1px solid rgba(129, 140, 248, 0.28);
            box-shadow: 0 8px 22px -12px rgba(0, 0, 0, 0.85);
            padding: 10px 14px;
            transform: translateZ(0);
        }

        .header-inner {
            max-width: 1040px;
            margin: 0 auto;
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 10px 12px;
            flex-wrap: wrap;
        }

        .brand-btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            min-width: 0;
            max-width: 100%;
            text-align: left;
            padding: 4px 6px;
            border-radius: 12px;
        }

        .brand-btn:hover { background: rgba(129, 140, 248, 0.12); }

        .brand-logo {
            flex-shrink: 0;
            width: 36px;
            height: 36px;
            border-radius: 11px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 19px;
            background: linear-gradient(135deg, #4f46e5, #0d9488);
            box-shadow: 0 0 16px -4px rgba(99, 102, 241, 0.75);
        }

        .brand-text {
            display: flex;
            flex-direction: column;
            min-width: 0;
        }

        .brand-title {
            font-size: 14.5px;
            font-weight: 800;
            color: #f8fafc;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .brand-sub {
            font-size: 11px;
            color: #94a3b8;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        .header-controls {
            display: flex;
            align-items: center;
            gap: 7px;
            flex-wrap: wrap;
            max-width: 100%;
            min-width: 0;
        }

        .hdr-pill {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 6px;
            padding: 8px 12px;
            border-radius: 12px;
            font-size: 12px;
            font-weight: 700;
            line-height: 1.2;
            white-space: nowrap;
            color: #e2e8f0;
            background: rgba(20, 31, 68, 0.92);
            border: 1px solid rgba(148, 163, 255, 0.30);
            transition: background 0.16s ease, transform 0.12s ease, border-color 0.16s ease;
        }

        .hdr-pill:hover {
            background: rgba(42, 56, 112, 0.94);
            border-color: rgba(129, 140, 248, 0.62);
        }

        .hdr-pill:active { transform: scale(0.96); }

        .hdr-pill.is-active {
            background: linear-gradient(135deg, rgba(79, 70, 229, 0.52), rgba(13, 148, 136, 0.48));
            border-color: rgba(94, 234, 212, 0.72);
            color: #ffffff;
        }

        .eq-bars {
            display: inline-flex;
            align-items: flex-end;
            gap: 2px;
            height: 11px;
            width: 11px;
        }

        .eq-bars span {
            display: block;
            width: 2.5px;
            height: 4px;
            border-radius: 2px;
            background: #5eead4;
        }

        .eq-bars.playing span:nth-child(1) { animation: eqBounce 0.7s ease-in-out infinite; }
        .eq-bars.playing span:nth-child(2) { animation: eqBounce 0.55s ease-in-out infinite 0.15s; }
        .eq-bars.playing span:nth-child(3) { animation: eqBounce 0.8s ease-in-out infinite 0.3s; }

        @media (max-width: 560px) {
            .header-controls {
                width: 100%;
                justify-content: flex-start;
            }
            .hdr-pill {
                padding: 7px 10px;
                font-size: 11.5px;
            }
        }

        /* =========================================================
           4. LAYOUT & DARK BIO-NEURAL GLASS CARDS
           ========================================================= */
        .main-wrap {
            flex: 1 1 auto;
            width: 100%;
            max-width: 1040px;
            margin: 0 auto;
            padding: 18px 14px 48px;
        }

        @media (min-width: 640px) {
            .main-wrap { padding: 26px 20px 64px; }
        }

        .view-section {
            width: 100%;
            animation: viewEnter 0.28s ease-out both;
        }

        .glass-card {
            position: relative;
            width: 100%;
            min-width: 0;
            max-width: 100%;
            background: var(--glass-bg);
            border: 1px solid var(--glass-border);
            border-radius: var(--radius-xl);
            padding: 20px;
            box-shadow: var(--shadow-card);
            overflow: hidden;
            overflow-wrap: break-word;
            contain: layout style;
        }

        .glass-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 10%;
            right: 10%;
            height: 1px;
            background: linear-gradient(90deg, transparent, rgba(129, 140, 248, 0.75), rgba(45, 212, 191, 0.75), transparent);
            pointer-events: none;
        }

        @media (min-width: 640px) {
            .glass-card { padding: 28px; }
        }

        .stack-gap > * + * { margin-top: 18px; }

        .badge-row {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 8px;
            margin-bottom: 14px;
        }

        .sticker-badge {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            max-width: 100%;
            padding: 6px 13px;
            border-radius: 999px;
            font-size: 12px;
            font-weight: 800;
            line-height: 1.3;
            background: linear-gradient(135deg, rgba(99, 102, 241, 0.30), rgba(45, 212, 191, 0.24));
            color: #c7d2fe;
            border: 1px solid rgba(129, 140, 248, 0.48);
        }

        .cloud-pill {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            padding: 6px 12px;
            border-radius: 999px;
            font-size: 11.5px;
            font-weight: 800;
            background: rgba(16, 185, 129, 0.20);
            color: #6ee7b7;
            border: 1px solid rgba(52, 211, 153, 0.55);
        }

        .hero-title {
            font-size: clamp(25px, 5vw, 42px);
            background: linear-gradient(115deg, #ffffff 0%, #c7d2fe 46%, #5eead4 100%);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 12px;
        }

        .hero-lead {
            font-size: clamp(14px, 2.2vw, 16px);
            color: var(--text-soft);
            max-width: 720px;
            margin-bottom: 16px;
        }

        .cite-box {
            padding: 12px 15px;
            border-radius: var(--radius-md);
            background: rgba(8, 14, 36, 0.85);
            border-left: 3px solid #2dd4bf;
            border-top: 1px solid rgba(148, 163, 255, 0.18);
            border-right: 1px solid rgba(148, 163, 255, 0.18);
            border-bottom: 1px solid rgba(148, 163, 255, 0.18);
            font-size: 12.5px;
            color: #cbd5e1;
            margin-bottom: 18px;
        }

        /* =========================================================
           5. CORTEX LEGEND & MUSIC STUDIO PANEL
           ========================================================= */
        .cortex-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 8px;
            margin-bottom: 18px;
        }

        @media (min-width: 640px) {
            .cortex-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }
        }

        .cortex-pill {
            display: flex;
            align-items: center;
            gap: 8px;
            min-width: 0;
            padding: 9px 10px;
            border-radius: 13px;
            background: rgba(15, 24, 54, 0.88);
            border: 1px solid rgba(148, 163, 255, 0.24);
            font-size: 11.5px;
            font-weight: 700;
            color: #cbd5e1;
            transition: transform 0.16s ease, border-color 0.2s ease, background 0.2s ease;
        }

        .cortex-pill.is-lit {
            background: rgba(79, 70, 229, 0.30);
            border-color: rgba(94, 234, 212, 0.68);
            color: #ffffff;
        }

        .c-dot {
            flex-shrink: 0;
            width: 10px;
            height: 10px;
            border-radius: 999px;
        }

        .c-meta {
            display: flex;
            flex-direction: column;
            min-width: 0;
            line-height: 1.22;
        }

        .c-meta small {
            font-size: 10px;
            font-weight: 500;
            color: #94a3b8;
        }

        .music-panel {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 12px 14px;
            padding: 15px;
            border-radius: var(--radius-lg);
            background: rgba(20, 25, 68, 0.90);
            border: 1px solid rgba(129, 140, 248, 0.38);
            margin-bottom: 18px;
        }

        .music-info {
            flex: 1 1 220px;
            min-width: 0;
        }

        .music-info h3 {
            font-size: 14.5px;
            color: #f8fafc;
            margin-bottom: 2px;
        }

        .music-info p {
            font-size: 12px;
            color: #c7d2fe;
        }

        .music-controls {
            display: flex;
            align-items: center;
            gap: 7px;
            flex-wrap: wrap;
            max-width: 100%;
            min-width: 0;
        }

        .volume-wrap {
            display: inline-flex;
            align-items: center;
            gap: 7px;
            padding: 5px 10px;
            border-radius: 10px;
            background: rgba(8, 14, 36, 0.78);
            border: 1px solid rgba(148, 163, 255, 0.24);
            font-size: 12px;
            font-weight: 700;
            color: #e0e7ff;
        }

        .volume-slider {
            width: 82px;
            max-width: 32vw;
            accent-color: #2dd4bf;
            cursor: pointer;
        }

        .custom-track-note {
            width: 100%;
            font-size: 11.5px;
            color: #6ee7b7;
            font-weight: 700;
        }

        /* =========================================================
           6. BUTTONS & ALERTS
           ========================================================= */
        .cta-row {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
        }

        .btn-primary {
            flex: 1 1 200px;
            min-width: 0;
            max-width: 100%;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            gap: 8px;
            padding: 15px 20px;
            border-radius: 15px;
            font-weight: 800;
            font-size: 15px;
            line-height: 1.25;
            color: #ffffff;
            background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 52%, #0d9488 100%);
            border: 1px solid rgba(255, 255, 255, 0.22);
            box-shadow: 0 10px 24px -10px rgba(99, 102, 241, 0.72);
            transition: transform 0.14s ease, filter 0.16s ease;
        }

        .btn-primary:hover { filter: brightness(1.08); transform: translateY(-1px); }
        .btn-primary:active { transform: scale(0.97); }

        .btn-secondary {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            gap: 8px;
            padding: 14px 18px;
            border-radius: 15px;
            font-weight: 700;
            font-size: 14px;
            color: #e2e8f0;
            background: rgba(28, 39, 78, 0.90);
            border: 1px solid rgba(148, 163, 255, 0.34);
            transition: background 0.16s ease, transform 0.12s ease;
        }

        .btn-secondary:hover { background: rgba(44, 58, 110, 0.95); }
        .btn-secondary:active { transform: scale(0.97); }

        .btn-teal {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            gap: 8px;
            padding: 14px 18px;
            border-radius: 15px;
            font-weight: 700;
            font-size: 14px;
            color: #ccfbf1;
            background: rgba(13, 148, 136, 0.30);
            border: 1px solid rgba(45, 212, 191, 0.58);
        }

        .btn-teal:hover { background: rgba(13, 148, 136, 0.45); }

        @media (max-width: 520px) {
            .cta-row > button {
                width: 100%;
                flex: 1 1 100%;
            }
        }

        .err-banner {
            padding: 11px 14px;
            border-radius: 12px;
            background: rgba(244, 63, 94, 0.18);
            border: 1px solid rgba(251, 113, 133, 0.55);
            color: #fecdd3;
            font-size: 13px;
            font-weight: 700;
            margin-bottom: 14px;
        }

        /* =========================================================
           7. SURVEY VIEW — PERMANENTLY VISIBLE & EDITABLE CARDS
           ========================================================= */
        .step-jump-grid {
            display: grid;
            grid-template-columns: repeat(4, minmax(0, 1fr));
            gap: 6px;
            margin-bottom: 14px;
        }

        .step-jump-btn {
            min-width: 0;
            padding: 9px 4px;
            border-radius: 11px;
            font-size: 11.5px;
            font-weight: 700;
            text-align: center;
            white-space: nowrap;
            overflow: hidden;
            text-overflow: ellipsis;
            color: #cbd5e1;
            background: rgba(18, 29, 64, 0.88);
            border: 1px solid rgba(148, 163, 255, 0.26);
        }

        .step-jump-btn.is-current {
            background: linear-gradient(135deg, #4f46e5, #0d9488);
            border-color: rgba(255, 255, 255, 0.35);
            color: #ffffff;
        }

        .step-jump-btn.is-done {
            border-color: rgba(52, 211, 153, 0.60);
            color: #a7f3d0;
        }

        .progress-top {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 8px;
            margin-bottom: 8px;
            font-size: 12.5px;
            font-weight: 700;
            color: #e2e8f0;
        }

        .progress-track {
            width: 100%;
            height: 10px;
            border-radius: 999px;
            background: rgba(8, 14, 34, 0.92);
            border: 1px solid rgba(148, 163, 255, 0.24);
            overflow: hidden;
            margin-bottom: 14px;
        }

        .progress-fill {
            height: 100%;
            width: 0%;
            border-radius: 999px;
            background: linear-gradient(90deg, #6366f1, #a855f7, #2dd4bf);
            transition: width 0.3s ease;
        }

        .step-header { margin-bottom: 16px; }
        .step-header h2 { font-size: clamp(19px, 3.8vw, 25px); color: #f8fafc; margin-bottom: 4px; }
        .step-header p { font-size: 13px; color: var(--text-soft); }

        .questions-stack {
            display: flex;
            flex-direction: column;
            gap: 14px;
        }

        /* LOCKED PERMANENTLY AT OPACITY 1 — NEVER DISAPPEARS */
        .question-card {
            opacity: 1 !important;
            visibility: visible !important;
            display: block !important;
            min-width: 0;
            padding: 16px;
            border-radius: var(--radius-lg);
            background: rgba(18, 28, 66, 0.88);
            border: 1.5px solid rgba(148, 163, 255, 0.24);
            transition: border-color 0.2s ease, background 0.2s ease;
        }

        .question-card.is-answered {
            border-color: rgba(52, 211, 153, 0.52);
            background: rgba(18, 33, 70, 0.92);
        }

        .q-header {
            display: flex;
            align-items: flex-start;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 8px 10px;
            margin-bottom: 13px;
        }

        .q-text {
            flex: 1 1 200px;
            min-width: 0;
            font-size: 14.5px;
            font-weight: 600;
            color: #f1f5f9;
            line-height: 1.46;
            display: flex;
            align-items: flex-start;
            gap: 8px;
        }

        .q-num {
            flex-shrink: 0;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            min-width: 26px;
            height: 24px;
            padding: 0 6px;
            border-radius: 7px;
            font-size: 11.5px;
            font-weight: 800;
            background: rgba(99, 102, 241, 0.34);
            color: #e0e7ff;
            border: 1px solid rgba(129, 140, 248, 0.48);
        }

        .saved-pill {
            flex-shrink: 0;
            padding: 4px 10px;
            border-radius: 999px;
            font-size: 11px;
            font-weight: 800;
            background: rgba(148, 163, 184, 0.16);
            color: #cbd5e1;
            border: 1px solid rgba(148, 163, 255, 0.24);
            white-space: nowrap;
        }

        .question-card.is-answered .saved-pill {
            background: rgba(16, 185, 129, 0.22);
            color: #6ee7b7;
            border-color: rgba(52, 211, 153, 0.54);
        }

        .age-input {
            width: 100%;
            max-width: 220px;
            padding: 12px 14px;
            border-radius: 12px;
            font-size: 18px;
            font-weight: 800;
            color: #ffffff;
            background: rgba(8, 14, 34, 0.94);
            border: 1.5px solid rgba(148, 163, 255, 0.42);
        }

        .choice-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 10px;
        }

        @media (max-width: 440px) {
            .choice-grid { grid-template-columns: 1fr; }
        }

        .choice-btn {
            display: flex;
            align-items: center;
            min-width: 0;
            gap: 9px;
            padding: 12px;
            border-radius: 13px;
            border: 1.5px solid rgba(148, 163, 255, 0.28);
            background: rgba(10, 17, 42, 0.88);
            color: #e2e8f0;
            font-size: 13.5px;
            font-weight: 700;
            text-align: left;
            transition: border-color 0.16s ease, background 0.16s ease;
        }

        .choice-btn:hover { border-color: rgba(129, 140, 248, 0.68); }

        .choice-btn.selected {
            background: linear-gradient(135deg, rgba(79, 70, 229, 0.58), rgba(13, 148, 136, 0.54));
            border-color: #5eead4;
            color: #ffffff;
        }

        .likert-grid {
            display: grid;
            grid-template-columns: repeat(5, minmax(0, 1fr));
            gap: 6px;
        }

        @media (min-width: 540px) {
            .likert-grid { gap: 8px; }
        }

        .likert-btn {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-width: 0;
            padding: 10px 3px;
            border-radius: 13px;
            border: 1.5px solid rgba(148, 163, 255, 0.26);
            background: rgba(9, 15, 38, 0.90);
            color: #cbd5e1;
            text-align: center;
            transition: transform 0.12s ease, border-color 0.14s ease, background 0.14s ease;
        }

        .likert-btn:hover { border-color: rgba(129, 140, 248, 0.65); transform: translateY(-1px); }

        .likert-btn.selected {
            background: linear-gradient(145deg, #4f46e5, #0d9488);
            border-color: #99f6e4;
            color: #ffffff;
            box-shadow: 0 6px 14px -6px rgba(45, 212, 191, 0.7);
        }

        .likert-num {
            font-size: 16px;
            font-weight: 800;
            line-height: 1.15;
        }

        .likert-lbl {
            font-size: 9.5px;
            font-weight: 600;
            line-height: 1.15;
            margin-top: 3px;
            opacity: 0.92;
        }

        .survey-nav-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 20px;
            padding-top: 16px;
            border-top: 1px solid rgba(148, 163, 255, 0.22);
        }

        .survey-next-btn { flex: 0 1 auto; min-width: 180px; }

        @media (max-width: 480px) {
            .survey-nav-row > button {
                flex: 1 1 44%;
                min-width: 0;
                padding: 13px 10px;
                font-size: 13.5px;
            }
        }

        /* =========================================================
           8. CLOUD SYNC BANNER & RESULT REVEAL
           ========================================================= */
        .sync-banner {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 10px;
            padding: 13px 16px;
            border-radius: 15px;
            font-size: 13.5px;
            font-weight: 700;
            border: 1px solid rgba(148, 163, 255, 0.35);
            background: rgba(15, 24, 58, 0.92);
            color: #e0e7ff;
        }

        .sync-banner.is-ok {
            background: rgba(16, 185, 129, 0.20);
            border-color: rgba(52, 211, 153, 0.60);
            color: #a7f3d0;
        }

        .sync-banner.is-err {
            background: rgba(245, 158, 11, 0.18);
            border-color: rgba(251, 191, 36, 0.60);
            color: #fde68a;
        }

        .result-hero {
            color: #ffffff;
            border: 1px solid rgba(255, 255, 255, 0.24);
        }

        .result-hero-inner {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 16px;
        }

        .result-hero-text {
            flex: 1 1 230px;
            min-width: 0;
        }

        .result-hero-badge {
            display: inline-block;
            padding: 5px 12px;
            border-radius: 999px;
            background: rgba(255, 255, 255, 0.20);
            font-size: 11.5px;
            font-weight: 800;
            margin-bottom: 10px;
        }

        .result-hero-text h1 {
            font-size: clamp(25px, 5vw, 38px);
            color: #ffffff;
            margin-bottom: 6px;
        }

        .result-hero-emoji {
            flex-shrink: 0;
            width: 82px;
            height: 82px;
            border-radius: 22px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 44px;
            background: rgba(5, 8, 23, 0.30);
            border: 1px solid rgba(255, 255, 255, 0.25);
        }

        .result-verdict {
            margin-top: 14px;
            padding: 12px 14px;
            border-radius: 13px;
            background: rgba(5, 8, 23, 0.34);
            font-size: 13.5px;
            font-weight: 600;
            color: #f8fafc;
        }

        .gauges-3grid {
            display: grid;
            grid-template-columns: minmax(0, 1fr);
            gap: 12px;
            margin: 14px 0 18px;
        }

        @media (min-width: 560px) {
            .gauges-3grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
        }

        .gauge-card {
            min-width: 0;
            padding: 16px 10px;
            border-radius: var(--radius-lg);
            border: 1px solid rgba(148, 163, 255, 0.26);
            background: rgba(15, 23, 52, 0.88);
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            gap: 6px;
        }

        .gauge-title { font-size: 13.5px; font-weight: 800; color: #f1f5f9; }
        .gauge-sub { font-size: 11.5px; color: #94a3b8; font-weight: 600; }

        .blend-wrap {
            padding: 14px 16px;
            border-radius: var(--radius-md);
            background: rgba(9, 15, 38, 0.88);
            border: 1px solid rgba(148, 163, 255, 0.22);
        }

        .blend-labels {
            display: flex;
            justify-content: space-between;
            flex-wrap: wrap;
            gap: 6px;
            font-size: 12.5px;
            font-weight: 700;
            margin-bottom: 8px;
        }

        .blend-bar {
            display: flex;
            width: 100%;
            height: 16px;
            border-radius: 999px;
            overflow: hidden;
            background: rgba(30, 41, 78, 0.78);
        }

        .blend-seg-logic { background: linear-gradient(90deg, #4f46e5, #818cf8); transition: width 0.7s ease; }
        .blend-seg-social { background: linear-gradient(90deg, #0d9488, #2dd4bf); transition: width 0.7s ease; }

        .charts-2col {
            display: grid;
            grid-template-columns: minmax(0, 1fr);
            gap: 18px;
        }

        @media (min-width: 840px) {
            .charts-2col { grid-template-columns: repeat(2, minmax(0, 1fr)); }
        }

        .chart-head { margin-bottom: 12px; }
        .chart-head h3 { font-size: 16.5px; color: #f8fafc; margin-bottom: 3px; }
        .chart-head p { font-size: 12.5px; color: #94a3b8; }

        .chart-guide {
            margin-top: 12px;
            padding: 11px 14px;
            border-radius: 13px;
            background: rgba(79, 70, 229, 0.24);
            border: 1px solid rgba(129, 140, 248, 0.44);
            font-size: 13px;
            color: #e0e7ff;
            text-align: center;
            font-weight: 600;
        }

        .spider-stats-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 8px;
            margin-top: 12px;
        }

        .spider-stat-chip {
            display: flex;
            align-items: center;
            justify-content: space-between;
            min-width: 0;
            gap: 6px;
            padding: 8px 10px;
            border-radius: 11px;
            background: rgba(15, 23, 52, 0.90);
            border: 1px solid rgba(148, 163, 255, 0.24);
            color: #e2e8f0;
            font-size: 11.5px;
            font-weight: 700;
        }

        .spider-stat-chip > span:first-child {
            min-width: 0;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;
        }

        .spider-stat-val {
            flex-shrink: 0;
            padding: 2px 8px;
            border-radius: 999px;
            color: #050817;
            font-size: 11px;
            font-weight: 800;
        }

        .career-tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 10px;
        }

        .career-tag {
            padding: 6px 12px;
            border-radius: 999px;
            font-size: 12px;
            font-weight: 700;
            background: rgba(45, 212, 191, 0.16);
            color: #99f6e4;
            border: 1px solid rgba(45, 212, 191, 0.45);
        }

        /* =========================================================
           9. RESEARCH LAB DASHBOARD
           ========================================================= */
        .dash-top {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
        }

        .dash-actions, .filter-row {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            gap: 8px;
        }

        .filter-pill {
            padding: 7px 13px;
            border-radius: 999px;
            font-size: 12px;
            font-weight: 700;
            color: #cbd5e1;
            background: rgba(18, 29, 66, 0.90);
            border: 1px solid rgba(148, 163, 255, 0.28);
        }

        .filter-pill.is-active {
            background: linear-gradient(135deg, #4f46e5, #0d9488);
            border-color: rgba(255, 255, 255, 0.35);
            color: #ffffff;
        }

        .kpi-grid {
            display: grid;
            grid-template-columns: repeat(2, minmax(0, 1fr));
            gap: 12px;
        }

        @media (min-width: 720px) {
            .kpi-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }
        }

        .kpi-card { min-width: 0; padding: 16px 14px; }
        .kpi-label { font-size: 11px; font-weight: 800; text-transform: uppercase; letter-spacing: 0.04em; color: var(--text-muted); }
        .kpi-val { font-size: clamp(22px, 5vw, 30px); font-weight: 800; color: #f8fafc; margin: 4px 0 2px; }
        .kpi-sub { font-size: 11.5px; color: #94a3b8; }

        /* =========================================================
           10. TOAST & FX ANIMATIONS
           ========================================================= */
        .burst-emoji {
            position: fixed;
            font-size: 19px;
            pointer-events: none;
            user-select: none;
            animation: burstOut 0.78s cubic-bezier(0.18, 0.89, 0.32, 1.2) forwards;
            will-change: transform, opacity;
        }

        .toast-pill {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 10000;
            max-width: 92vw;
            padding: 11px 18px;
            border-radius: 14px;
            font-size: 13px;
            font-weight: 700;
            text-align: center;
            color: #ffffff;
            background: rgba(13, 21, 52, 0.97);
            border: 1px solid rgba(94, 234, 212, 0.52);
            box-shadow: 0 16px 32px rgba(0, 0, 0, 0.65);
        }

        .site-footer {
            text-align: center;
            padding: 16px 14px 26px;
            font-size: 11.5px;
            color: #94a3b8;
        }

        @keyframes viewEnter {
            from { opacity: 0.25; transform: translateY(8px); }
            to { opacity: 1; transform: translateY(0); }
        }

        @keyframes eqBounce {
            0%, 100% { height: 3px; }
            50% { height: 11px; }
        }

        @keyframes burstOut {
            0% { transform: translate(-50%, -50%) scale(0.75); opacity: 1; }
            100% { transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(1.15); opacity: 0; }
        }

        .you-pulse-ring {
            transform-box: fill-box;
            transform-origin: center;
            animation: radarRing 1.9s ease-out infinite;
        }

        @keyframes radarRing {
            0% { transform: scale(1); opacity: 0.72; }
            100% { transform: scale(2.5); opacity: 0; }
        }
    </style>
</head>
<body>
    <!-- Full-screen Lag-Free Floating Brain Cell & Big Bang Canvas -->
    <canvas id="neural-canvas" aria-hidden="true"></canvas>

    <!-- Non-blocking Emoji Burst Layer -->
    <div id="fx-layer" aria-hidden="true"></div>

    <div class="app-shell">
        <!-- STICKY TOP HEADER -->
        <header class="top-header">
            <div class="header-inner">
                <button id="btn-brand-home" type="button" class="brand-btn">
                    <span class="brand-logo" aria-hidden="true">🧠</span>
                    <span class="brand-text">
                        <span class="brand-title">Cognitive Trade-off Study</span>
                        <span class="brand-sub">Brain Type • Charisma • Youth Science</span>
                    </span>
                </button>

                <div class="header-controls">
                    <button id="btn-hdr-music" type="button" class="hdr-pill">
                        <span id="hdr-music-icon" aria-hidden="true">🔇</span>
                        <span id="hdr-music-text">Music Off</span>
                        <span id="hdr-eq" class="eq-bars" aria-hidden="true"><span></span><span></span><span></span></span>
                    </button>
                    <button id="btn-hdr-sfx" type="button" class="hdr-pill is-active">
                        <span aria-hidden="true">✨</span>
                        <span id="hdr-sfx-text">Pop SFX On</span>
                    </button>
                    <button id="btn-hdr-lab" type="button" class="hdr-pill">
                        <span aria-hidden="true">📊</span>
                        <span>Research Lab</span>
                    </button>
                </div>
            </div>
        </header>

        <main class="main-wrap">
            <!-- =====================================================
                 VIEW 1: WELCOME SCREEN
                 ===================================================== -->
            <section id="view-welcome" class="view-section">
                <div class="glass-card">
                    <div class="badge-row">
                        <span class="sticker-badge">🚀 2-Min Interactive Brain Scan • Ages 12–30 • 100% Anonymous</span>
                        <span class="cloud-pill">☁️ Cloud Sheet Connected</span>
                    </div>

                    <h1 class="hero-title">Discover Your Brain Type &amp; Hidden Charisma Style</h1>
                    <p class="hero-lead">
                        Do logical, system-loving minds wire differently from socially intuitive minds? Answer 15 quick statements to unlock your exact percentages, plain-English <strong>2D Brain Coordinate Map</strong>, glowing <strong>6-Trait Power Web</strong>, and best-fit career fields!
                    </p>

                    <div class="cite-box">
                        📚 <strong>Science Behind the Study:</strong> Inspired by the Cognitive Trade-off Hypothesis by
                        <a href="https://www.researchgate.net/publication/279403516_Cognitive_development_in_chimpanzees_A_trade-off_between_memory_and_abstraction" target="_blank" rel="noopener">Tetsuro Matsuzawa (2015)</a>
                        &amp;
                        <a href="https://www.cse.iitk.ac.in/users/se367/14/Readings/papers/matsuzawa-13-evolution-chimpanzee-brain-cognition-social.pdf" target="_blank" rel="noopener">Matsuzawa (2013)</a>.
                        No names, emails, or phone numbers are ever collected.
                    </div>

                    <!-- 4 Categorized Cortex Cards -->
                    <div class="cortex-grid" aria-label="Categorized Brain Cell Cortexes">
                        <div class="cortex-pill">
                            <span class="c-dot" style="background:#818cf8; box-shadow:0 0 8px #818cf8;"></span>
                            <span class="c-meta"><span>Logic Cortex</span><small>Indigo Hex Cells</small></span>
                        </div>
                        <div class="cortex-pill">
                            <span class="c-dot" style="background:#2dd4bf; box-shadow:0 0 8px #2dd4bf;"></span>
                            <span class="c-meta"><span>Social Cortex</span><small>Teal Orb Cells</small></span>
                        </div>
                        <div class="cortex-pill">
                            <span class="c-dot" style="background:#fbbf24; box-shadow:0 0 8px #fbbf24;"></span>
                            <span class="c-meta"><span>Explorer Hub</span><small>Amber Star Cells</small></span>
                        </div>
                        <div class="cortex-pill">
                            <span class="c-dot" style="background:#c084fc; box-shadow:0 0 8px #c084fc;"></span>
                            <span class="c-meta"><span>Memory Core</span><small>Violet Ring Cells</small></span>
                        </div>
                    </div>

                    <!-- Buzz-Free Pure Web Audio Music Studio -->
                    <div class="music-panel">
                        <div class="music-info">
                            <h3>🎧 Focus Soundtrack Studio</h3>
                            <p id="music-status-sub">Tap a relaxing buzz-free soundtrack or load your own MP3/MP4 track.</p>
                        </div>

                        <div class="music-controls">
                            <button id="btn-music-main" type="button" class="hdr-pill">🎵 Turn On Music</button>
                            <button id="style-kalimba" type="button" class="hdr-pill is-active">🌿 Kalimba Harp</button>
                            <button id="style-musicbox" type="button" class="hdr-pill">✨ Music Box</button>
                            <button id="style-cinematic" type="button" class="hdr-pill">🎬 Epic Cinematic</button>
                            <button id="btn-load-track" type="button" class="hdr-pill">📂 Load My Track</button>
                            <input id="input-custom-track" type="file" accept="audio/*,video/mp4" class="hidden">

                            <label class="volume-wrap" for="volume-slider">
                                <span>🔊</span>
                                <input id="volume-slider" class="volume-slider" type="range" min="0" max="100" value="55">
                                <span id="volume-pct">55%</span>
                            </label>
                        </div>
                        <div id="custom-track-label" class="custom-track-note hidden"></div>
                    </div>

                    <div class="cta-row">
                        <button id="btn-start-quiz" type="button" class="btn-primary">🚀 Start 2-Min Brain Scan</button>
                        <button id="btn-open-lab" type="button" class="btn-secondary">📊 Open Research Lab</button>
                    </div>
                </div>
            </section>

            <!-- =====================================================
                 VIEW 2: 4-STEP INTERACTIVE SURVEY (15 QUESTIONS)
                 ===================================================== -->
            <section id="view-survey" class="view-section hidden">
                <div class="glass-card">
                    <!-- Clickable Step Tabs -->
                    <div class="step-jump-grid">
                        <button id="step-jump-0" type="button" class="step-jump-btn is-current">1. Profile</button>
                        <button id="step-jump-1" type="button" class="step-jump-btn">2. Logic</button>
                        <button id="step-jump-2" type="button" class="step-jump-btn">3. Social</button>
                        <button id="step-jump-3" type="button" class="step-jump-btn">4. Bonus</button>
                    </div>

                    <div class="progress-top">
                        <span id="progress-text">Step 1 of 4 • Quick Profile</span>
                        <span id="progress-count">0 / 15 Answered</span>
                    </div>
                    <div class="progress-track">
                        <div id="progress-fill" class="progress-fill"></div>
                    </div>

                    <!-- Live Cortex Highlight Bar -->
                    <div id="survey-cortex-bar" class="cortex-grid">
                        <div class="cortex-pill is-lit" data-cat="logic">
                            <span class="c-dot" style="background:#818cf8; box-shadow:0 0 8px #818cf8;"></span>
                            <span class="c-meta"><span>Logic Cortex</span><small>Q1 – Q5</small></span>
                        </div>
                        <div class="cortex-pill is-lit" data-cat="social">
                            <span class="c-dot" style="background:#2dd4bf; box-shadow:0 0 8px #2dd4bf;"></span>
                            <span class="c-meta"><span>Social Cortex</span><small>Q6 – Q10</small></span>
                        </div>
                        <div class="cortex-pill is-lit" data-cat="explorer">
                            <span class="c-dot" style="background:#fbbf24; box-shadow:0 0 8px #fbbf24;"></span>
                            <span class="c-meta"><span>Explorer Hub</span><small>Q11 – Q13</small></span>
                        </div>
                        <div class="cortex-pill is-lit" data-cat="memory">
                            <span class="c-dot" style="background:#c084fc; box-shadow:0 0 8px #c084fc;"></span>
                            <span class="c-meta"><span>Memory Core</span><small>Q14 – Q15</small></span>
                        </div>
                    </div>

                    <div id="survey-err" class="err-banner hidden"></div>

                    <!-- Step 0: Profile -->
                    <div id="survey-step-0">
                        <div class="step-header">
                            <h2>👤 Step 1: Quick Profile (100% Anonymous)</h2>
                            <p>Helps compare cognitive patterns fairly across age groups from 12 to 30.</p>
                        </div>
                        <div class="questions-stack">
                            <div id="card-age" class="question-card">
                                <div class="q-header">
                                    <div class="q-text"><span class="q-num">Age</span><span>How old are you right now? (Enter 12 to 30)</span></div>
                                    <span id="badge-age" class="saved-pill">Required</span>
                                </div>
                                <input id="input-age" class="age-input" type="number" min="12" max="30" inputmode="numeric" placeholder="e.g. 17">
                            </div>

                            <div id="card-stage" class="question-card">
                                <div class="q-header">
                                    <div class="q-text"><span class="q-num">Stage</span><span>What best describes your current life stage?</span></div>
                                    <span id="badge-stage" class="saved-pill">Pick 1</span>
                                </div>
                                <div id="stage-grid" class="choice-grid"></div>
                            </div>
                        </div>
                    </div>

                    <!-- Step 1: Logic & Systems Cortex (Q1 - Q5) -->
                    <div id="survey-step-1" class="hidden">
                        <div class="step-header">
                            <h2>⚙️ Step 2: Logic &amp; Systems Cortex (5 Statements)</h2>
                            <p>Every question stays visible right here—tap any rating again anytime to update your answer.</p>
                        </div>
                        <div id="questions-logic" class="questions-stack"></div>
                    </div>

                    <!-- Step 2: Social & Charisma Cortex (Q6 - Q10) -->
                    <div id="survey-step-2" class="hidden">
                        <div class="step-header">
                            <h2>💬 Step 3: Social &amp; Charisma Cortex (5 Statements)</h2>
                            <p>Rate from 1 (Strongly Disagree) to 5 (Strongly Agree). Be honest—there are no wrong vibes!</p>
                        </div>
                        <div id="questions-social" class="questions-stack"></div>
                    </div>

                    <!-- Step 3: Explorer Hub & Memory Core (Q11 - Q15) -->
                    <div id="survey-step-3" class="hidden">
                        <div class="step-header">
                            <h2>🚀 Step 4: Explorer Hub &amp; Memory Core (Final 5)</h2>
                            <p>Almost there! These shape your 6-Trait Power Web and Career Alignment.</p>
                        </div>
                        <div id="questions-bonus" class="questions-stack"></div>
                    </div>

                    <!-- Navigation Row -->
                    <div class="survey-nav-row">
                        <button id="btn-prev-step" type="button" class="btn-secondary">← Home</button>
                        <button id="btn-next-step" type="button" class="btn-primary survey-next-btn">Next Step →</button>
                        <button id="btn-submit-quiz" type="button" class="btn-primary survey-next-btn hidden">✨ Reveal My Brain Map</button>
                    </div>
                </div>
            </section>

            <!-- =====================================================
                 VIEW 3: RESULT REVEAL SCREEN
                 ===================================================== -->
            <section id="view-result" class="view-section hidden">
                <div class="stack-gap">
                    <!-- Cloud Sync Status Banner -->
                    <div id="cloud-sync-banner" class="sync-banner">
                        <span id="cloud-sync-text">☁️ Sending your anonymous result to the Study Sheet...</span>
                        <button id="btn-retry-sync" type="button" class="hdr-pill hidden">🔄 Retry Sync</button>
                    </div>

                    <!-- Archetype Hero Card -->
                    <div id="res-hero" class="glass-card result-hero" style="background: linear-gradient(135deg, #4f46e5, #7c3aed, #0d9488);">
                        <div class="result-hero-inner">
                            <div class="result-hero-text">
                                <span class="result-hero-badge">✨ Your Cognitive Archetype Unlocked</span>
                                <h1 id="res-title">Balanced Hybrid</h1>
                                <p id="res-subtitle" style="font-size:14.5px; opacity:0.94;">Dual-Core All-Rounder</p>
                                <p id="res-charisma-line" style="margin-top:8px; font-size:13.5px; color:#ccfbf1; font-weight:700;"></p>
                                <p id="res-meta-line" style="margin-top:6px; font-size:12px; opacity:0.86;"></p>
                            </div>
                            <div id="res-emoji" class="result-hero-emoji" aria-hidden="true">🌟</div>
                        </div>
                        <div id="res-verdict" class="result-verdict"></div>
                    </div>

                    <!-- 3 Circular Gauges + Brain Blend Split Bar -->
                    <div class="glass-card">
                        <div class="chart-head">
                            <h3>📊 Your Exact Brain Score Breakdown</h3>
                            <p>True 0%–100% scale (1.0 = 0%, 3.0 = 50%, 5.0 = 100%).</p>
                        </div>
                        <div id="gauges-grid" class="gauges-3grid"></div>

                        <div class="blend-wrap">
                            <div class="blend-labels">
                                <span style="color:#a5b4fc;">⚙️ Logic Blend: <strong id="blend-lbl-logic">50%</strong></span>
                                <span style="color:#5eead4;">💬 Social Blend: <strong id="blend-lbl-social">50%</strong></span>
                            </div>
                            <div class="blend-bar">
                                <div id="blend-bar-logic" class="blend-seg-logic" style="width:50%;"></div>
                                <div id="blend-bar-social" class="blend-seg-social" style="width:50%;"></div>
                            </div>
                        </div>
                    </div>

                    <!-- 2D Brain Coordinate Map + 6-Trait Power Web -->
                    <div class="charts-2col">
                        <div class="glass-card">
                            <div class="chart-head">
                                <h3>🗺️ Plain-English 2D Brain Coordinate Map</h3>
                                <p>Follow the dashed lines to see your exact Logic × Social quadrant.</p>
                            </div>
                            <div id="svg-coord-map"></div>
                            <div id="coord-guide" class="chart-guide"></div>
                        </div>

                        <div class="glass-card">
                            <div class="chart-head">
                                <h3>🕸️ Glowing 6-Trait Power Web</h3>
                                <p>Outer corners show your strongest natural cognitive traits.</p>
                            </div>
                            <div id="svg-spider-web"></div>
                            <div id="spider-stats" class="spider-stats-grid"></div>
                        </div>
                    </div>

                    <!-- Best-Fit Career & Academic Fields -->
                    <div class="glass-card">
                        <div class="chart-head">
                            <h3>🎯 Best-Fit Career &amp; Academic Fields</h3>
                            <p id="res-career-note">Fields where your natural cognitive wiring and charisma style shine together.</p>
                        </div>
                        <div id="res-careers" class="career-tags"></div>
                    </div>

                    <!-- Action Buttons -->
                    <div class="glass-card">
                        <div class="cta-row">
                            <button id="btn-retake-quiz" type="button" class="btn-secondary">🔄 Retake Quiz</button>
                            <button id="btn-res-lab" type="button" class="btn-primary">📊 Open Research Lab</button>
                        </div>
                    </div>
                </div>
            </section>

            <!-- =====================================================
                 VIEW 4: RESEARCH LAB DASHBOARD
                 ===================================================== -->
            <section id="view-dashboard" class="view-section hidden">
                <div class="stack-gap">
                    <div class="glass-card">
                        <div class="dash-top">
                            <div>
                                <h2 style="font-size:clamp(20px,4vw,26px); color:#f8fafc; margin-bottom:4px;">📊 Research Lab Dashboard</h2>
                                <p style="font-size:13px; color:#94a3b8;">Live Pearson <em>r</em> correlation, age-bracket comparison, and CSV export.</p>
                            </div>
                            <div class="dash-actions">
                                <button id="btn-dash-back" type="button" class="hdr-pill">← Back to Survey</button>
                                <button id="btn-dash-demo" type="button" class="hdr-pill">
                                    <span id="dash-demo-dot" style="width:8px; height:8px; border-radius:99px; background:#64748b;"></span>
                                    <span>Demo Preview (36)</span>
                                </button>
                                <button id="btn-dash-export" type="button" class="hdr-pill is-active">⬇️ Export Real Data (CSV)</button>
                            </div>
                        </div>

                        <div class="filter-row" style="margin-top:14px;">
                            <span style="font-size:12px; font-weight:700; color:#94a3b8;">Age Bracket:</span>
                            <button id="filter-All" type="button" class="filter-pill is-active">All</button>
                            <button id="filter-12-15" type="button" class="filter-pill">12–15</button>
                            <button id="filter-16-18" type="button" class="filter-pill">16–18</button>
                            <button id="filter-19-22" type="button" class="filter-pill">19–22</button>
                            <button id="filter-23-30" type="button" class="filter-pill">23–30</button>
                        </div>
                    </div>

                    <!-- Summary KPIs -->
                    <div class="kpi-grid">
                        <div class="glass-card kpi-card">
                            <div class="kpi-label">Total Responses</div>
                            <div id="kpi-total" class="kpi-val">0</div>
                            <div id="kpi-mode-sub" class="kpi-sub">Real local entries</div>
                        </div>
                        <div class="glass-card kpi-card">
                            <div class="kpi-label">Avg Logic %</div>
                            <div id="kpi-logic" class="kpi-val" style="color:#a5b4fc;">—</div>
                            <div class="kpi-sub">Systems cortex mean</div>
                        </div>
                        <div class="glass-card kpi-card">
                            <div class="kpi-label">Avg Social %</div>
                            <div id="kpi-social" class="kpi-val" style="color:#5eead4;">—</div>
                            <div class="kpi-sub">Charisma cortex mean</div>
                        </div>
                        <div class="glass-card kpi-card">
                            <div class="kpi-label">Pearson r</div>
                            <div id="kpi-r" class="kpi-val">—</div>
                            <div id="kpi-r-desc" class="kpi-sub">Need 3+ responses</div>
                        </div>
                    </div>

                    <!-- Inline SVG Scatter Plot + Grouped Bar Chart -->
                    <div class="charts-2col">
                        <div class="glass-card">
                            <div class="chart-head">
                                <h3>📈 Logic % vs. Social % Scatter Plot</h3>
                                <p>Includes live linear regression trendline across active dataset.</p>
                            </div>
                            <div id="svg-scatter"></div>
                        </div>

                        <div class="glass-card">
                            <div class="chart-head">
                                <h3>📊 Grouped Bar Chart by Age Bracket</h3>
                                <p>Compares Avg Logic % (Indigo) vs. Avg Social % (Teal) across ages.</p>
                            </div>
                            <div id="svg-grouped-bar"></div>
                        </div>
                    </div>
                </div>
            </section>
        </main>

        <footer class="site-footer">
            The Cognitive Trade-off Study • Anonymous Youth Research (Ages 12–30) • Connected to Live Study Sheet
        </footer>
    </div>

    <div id="toast-pill" class="toast-pill hidden"></div>

    <script>
        (function () {
            'use strict';

            /* =========================================================
               1. LIVE SHEET MONKEY CLOUD ENDPOINT & CONSTANTS
               ========================================================= */
            const SHEET_MONKEY_URL = 'https://api.sheetmonkey.io/form/e2WQx3GdW6SnmGXtPjjnma';
            const STORAGE_KEY = 'cognitive_tradeoff_sheetmonkey_v3';

            const STAGES = [
                { id: 'School Student', emoji: '🎒', label: 'School Student' },
                { id: 'College / University Student', emoji: '🎓', label: 'College / University Student' },
                { id: 'Working / Young Professional', emoji: '💼', label: 'Working / Young Professional' },
                { id: 'Other', emoji: '🧭', label: 'Other' }
            ];

            const LIKERT_OPTIONS = [
                { v: 1, label: 'Strongly Disagree' },
                { v: 2, label: 'Disagree' },
                { v: 3, label: 'Neutral' },
                { v: 4, label: 'Agree' },
                { v: 5, label: 'Strongly Agree' }
            ];

            /* 15 Clear Statements: Q1-Q5 Logic, Q6-Q10 Social, Q11-Q15 Explorer & Memory */
            const LOGIC_QUESTIONS = [
                { id: 'Q1', text: 'I enjoy solving complex puzzles, coding, math problems, or strategy games on my own.' },
                { id: 'Q2', text: 'When something breaks (a gadget, app, or plan), my first instinct is to figure out the exact system behind it.' },
                { id: 'Q3', text: 'I prefer clear rules, logical patterns, and step-by-step plans over open-ended guesswork.' },
                { id: 'Q4', text: 'I can stay deeply focused on a technical or analytical task for a long stretch without getting bored.' },
                { id: 'Q5', text: 'When making a big decision, I rely more on facts and clear pros/cons than on group mood.' }
            ];

            const SOCIAL_QUESTIONS = [
                { id: 'Q6', text: 'I quickly sense someone’s mood or unspoken feelings just from their tone or facial expression.' },
                { id: 'Q7', text: 'I feel energized when meeting new people, leading a conversation, or speaking in front of a group.' },
                { id: 'Q8', text: 'Friends often come to me for advice, mediation, or help smoothing out awkward situations.' },
                { id: 'Q9', text: 'I easily adapt my communication style and vibe depending on who I am talking to.' },
                { id: 'Q10', text: 'I enjoy collaborating and brainstorming with a team more than working completely solo.' }
            ];

            const BONUS_QUESTIONS = [
                { id: 'Q11', cat: 'explorer', text: 'I love experimenting with bold, unconventional ideas even if they might fail at first.' },
                { id: 'Q12', cat: 'explorer', text: 'I get excited about combining technology or logic with art, storytelling, or human psychology.' },
                { id: 'Q13', cat: 'explorer', text: 'When learning something new, I look for the big-picture pattern rather than memorizing word for word.' },
                { id: 'Q14', cat: 'memory', text: 'I remember visual layouts, sequences, or random details quickly after seeing them once.' },
                { id: 'Q15', cat: 'memory', text: 'I can switch between analytical focus and social conversations without losing track of details.' }
            ];

            const ALL_QUESTIONS = LOGIC_QUESTIONS.concat(SOCIAL_QUESTIONS, BONUS_QUESTIONS);

            const ARCHETYPES = {
                logic_specialist: {
                    name: 'Logic Specialist / System Architect',
                    short: 'System Architect',
                    emoji: '⚙️',
                    charisma: 'Quiet-Confidence Authority — people trust your calm accuracy and sharp insight.',
                    gradient: 'linear-gradient(135deg, #312e81 0%, #4f46e5 55%, #0ea5e9 100%)',
                    verdict: 'Your Logic Cortex fires brightest! You naturally decode patterns, optimize systems, and solve problems others find overwhelming.',
                    careers: ['Software & AI Engineering', 'Data Science', 'Cybersecurity', 'Architecture', 'Robotics', 'Quantitative Research']
                },
                social_navigator: {
                    name: 'Social Navigator / Charisma Pro',
                    short: 'Charisma Pro',
                    emoji: '💬',
                    charisma: 'Magnetic Connector — you read rooms effortlessly and rally people around ideas.',
                    gradient: 'linear-gradient(135deg, #115e59 0%, #0d9488 55%, #06b6d4 100%)',
                    verdict: 'Your Social Cortex leads the way! You excel at reading human energy, building trust fast, and adapting smoothly in any group.',
                    careers: ['Leadership & Management', 'Psychology & Counseling', 'Public Speaking & Media', 'Marketing Strategy', 'UX Research', 'Diplomacy']
                },
                balanced_hybrid: {
                    name: 'Balanced Hybrid / Dual-Core All-Rounder',
                    short: 'Dual-Core All-Rounder',
                    emoji: '🌟',
                    charisma: 'Bridge-Builder Aura — you translate complex logic into inspiring human stories.',
                    gradient: 'linear-gradient(135deg, #4c1d95 0%, #7c3aed 48%, #0d9488 100%)',
                    verdict: 'Rare dual-cortex wiring! You move smoothly between structured problem-solving and high-EQ social connection.',
                    careers: ['Product Management', 'Startup Founder', 'Science Communication', 'Medicine & Health Tech', 'Design Strategy', 'Consulting']
                },
                creative_explorer: {
                    name: 'Creative Explorer / Intuitive Visionary',
                    short: 'Creative Explorer',
                    emoji: '🎨',
                    charisma: 'Authentic Spark — people love your original perspective and chill, fearless curiosity.',
                    gradient: 'linear-gradient(135deg, #92400e 0%, #d97706 52%, #7c3aed 100%)',
                    verdict: 'You resist rigid boxes and blaze original paths! Your brain thrives on fresh ideas, creative freedom, and unexpected connections.',
                    careers: ['Digital Art & UI Design', 'Content & Filmmaking', 'Game Design', 'Entrepreneurship', 'Creative Writing', 'Innovation Lab']
                }
            };

            /* =========================================================
               2. APP STATE
               ========================================================= */
            let currentStep = 0;
            let userAge = '';
            let userStage = '';
            let answers = {};
            let latestResult = null;
            let includeDemo = false;
            let activeBracketFilter = 'All';
            let toastTimer = null;

            /* Audio state */
            let audioCtx = null;
            let masterGain = null;
            let musicOn = false;
            let sfxOn = true;
            let musicStyle = 'kalimba';
            let musicVolume = 0.55;
            let musicTimer = null;
            let noteIdx = 0;
            let customAudioEl = null;
            let customObjectUrl = null;
            let hasCustomTrack = false;

            /* Canvas controller */
            let neuralCtrl = {
                setCategory: function () {},
                triggerBurst: function () {},
                triggerBigBangAt: function () {}
            };

            /* =========================================================
               3. MATH, STORAGE & DEMO DATA HELPERS
               ========================================================= */
            function mean(arr) {
                if (!arr || !arr.length) return 0;
                let s = 0;
                for (let i = 0; i < arr.length; i++) s += arr[i];
                return s / arr.length;
            }

            function pctFromAvg(val) {
                if (!Number.isFinite(val) || val <= 0) return 0;
                return Math.max(0, Math.min(100, Math.round(((val - 1) / 4) * 100)));
            }

            function getAgeBracket(age) {
                const n = Number(age);
                if (n <= 15) return '12-15';
                if (n <= 18) return '16-18';
                if (n <= 22) return '19-22';
                return '23-30';
            }

            function classifyArchetype(logicPct, socialPct) {
                if (logicPct >= 55 && socialPct >= 55) return 'balanced_hybrid';
                if (logicPct >= 55 && socialPct < 55) return 'logic_specialist';
                if (logicPct < 55 && socialPct >= 55) return 'social_navigator';
                return 'creative_explorer';
            }

            function pearsonR(xs, ys) {
                const n = xs.length;
                if (n < 3) return null;
                const mx = mean(xs);
                const my = mean(ys);
                let num = 0, dx2 = 0, dy2 = 0;
                for (let i = 0; i < n; i++) {
                    const dx = xs[i] - mx;
                    const dy = ys[i] - my;
                    num += dx * dy;
                    dx2 += dx * dx;
                    dy2 += dy * dy;
                }
                const den = Math.sqrt(dx2 * dy2);
                return den === 0 ? 0 : num / den;
            }

            function loadRealResponses() {
                try {
                    const raw = localStorage.getItem(STORAGE_KEY);
                    if (!raw) return [];
                    const parsed = JSON.parse(raw);
                    return Array.isArray(parsed) ? parsed : [];
                } catch (e) {
                    return [];
                }
            }

            function saveRealResponses(list) {
                try {
                    localStorage.setItem(STORAGE_KEY, JSON.stringify(list));
                } catch (e) {}
            }

            function generateDemoData() {
                const presets = [
                    /* 12-15 (9 samples) */
                    { age: 12, l: 82, s: 38, b: 68 }, { age: 13, l: 42, s: 80, b: 60 }, { age: 14, l: 70, s: 64, b: 74 },
                    { age: 15, l: 88, s: 34, b: 56 }, { age: 14, l: 36, s: 86, b: 72 }, { age: 13, l: 75, s: 46, b: 64 },
                    { age: 15, l: 48, s: 44, b: 82 }, { age: 12, l: 62, s: 58, b: 70 }, { age: 14, l: 84, s: 40, b: 62 },
                    /* 16-18 (9 samples) */
                    { age: 16, l: 90, s: 32, b: 54 }, { age: 17, l: 40, s: 84, b: 72 }, { age: 18, l: 68, s: 68, b: 78 },
                    { age: 16, l: 78, s: 48, b: 62 }, { age: 17, l: 34, s: 88, b: 66 }, { age: 18, l: 86, s: 38, b: 58 },
                    { age: 17, l: 52, s: 48, b: 80 }, { age: 16, l: 60, s: 72, b: 74 }, { age: 18, l: 74, s: 50, b: 64 },
                    /* 19-22 (9 samples) */
                    { age: 19, l: 86, s: 36, b: 60 }, { age: 20, l: 44, s: 82, b: 68 }, { age: 21, l: 72, s: 44, b: 58 },
                    { age: 22, l: 66, s: 70, b: 82 }, { age: 19, l: 92, s: 28, b: 52 }, { age: 20, l: 38, s: 86, b: 68 },
                    { age: 21, l: 80, s: 50, b: 66 }, { age: 22, l: 48, s: 76, b: 62 }, { age: 20, l: 50, s: 46, b: 78 },
                    /* 23-30 (9 samples) */
                    { age: 23, l: 88, s: 34, b: 56 }, { age: 24, l: 40, s: 84, b: 64 }, { age: 25, l: 78, s: 46, b: 66 },
                    { age: 26, l: 64, s: 70, b: 76 }, { age: 27, l: 86, s: 38, b: 52 }, { age: 28, l: 32, s: 90, b: 70 },
                    { age: 29, l: 70, s: 52, b: 64 }, { age: 30, l: 46, s: 42, b: 84 }, { age: 26, l: 82, s: 42, b: 60 }
                ];
                return presets.map((p, i) => ({
                    id: 'demo-' + i,
                    isDemo: true,
                    timestamp: new Date(Date.now() - i * 3600000).toISOString(),
                    age: p.age,
                    ageBracket: getAgeBracket(p.age),
                    stage: p.age <= 17 ? 'School Student' : p.age <= 22 ? 'College / University Student' : 'Working / Young Professional',
                    logicPct: p.l,
                    socialPct: p.s,
                    bonusPct: p.b,
                    archetypeKey: classifyArchetype(p.l, p.s)
                }));
            }

            /* =========================================================
               4. UI FEEDBACK: TOAST & EMOJI BURST
               ========================================================= */
            function showToast(msg) {
                const el = document.getElementById('toast-pill');
                if (!el) return;
                el.textContent = msg;
                el.classList.remove('hidden');
                if (toastTimer) clearTimeout(toastTimer);
                toastTimer = setTimeout(() => el.classList.add('hidden'), 2600);
            }

            function spawnEmojiBurst(x, y, pool) {
                const layer = document.getElementById('fx-layer');
                if (!layer) return;
                const list = pool || ['✨', '⚡', '🧠', '💫'];
                for (let i = 0; i < 5; i++) {
                    const sp = document.createElement('span');
                    sp.className = 'burst-emoji';
                    sp.textContent = list[Math.floor(Math.random() * list.length)];
                    const angle = (Math.PI * 2 * i) / 5 + (Math.random() - 0.5) * 0.4;
                    const dist = 40 + Math.random() * 40;
                    sp.style.left = x + 'px';
                    sp.style.top = y + 'px';
                    sp.style.setProperty('--dx', (Math.cos(angle) * dist).toFixed(1) + 'px');
                    sp.style.setProperty('--dy', (Math.sin(angle) * dist - 20).toFixed(1) + 'px');
                    layer.appendChild(sp);
                    setTimeout(() => { if (sp.parentNode) sp.parentNode.removeChild(sp); }, 800);
                }
            }

            /* =========================================================
               5. LIVE SHEET MONKEY SUBMISSION (FORMDATA, NO CORS PREFLIGHT)
               ========================================================= */
            function syncResultToSheetMonkey(entry) {
                const banner = document.getElementById('cloud-sync-banner');
                const textEl = document.getElementById('cloud-sync-text');
                const retryBtn = document.getElementById('btn-retry-sync');

                banner.className = 'sync-banner';
                textEl.textContent = '☁️ Sending your anonymous result to the Study Sheet...';
                retryBtn.classList.add('hidden');

                const arch = ARCHETYPES[entry.archetypeKey];
                const formData = new FormData();
                formData.append('Created', 'x-sheetmonkey-current-date-time');
                formData.append('Timestamp', entry.timestamp);
                formData.append('Age', String(entry.age));
                formData.append('AgeBracket', entry.ageBracket);
                formData.append('Stage', entry.stage);
                formData.append('LogicPct', String(entry.logicPct));
                formData.append('SocialPct', String(entry.socialPct));
                formData.append('BonusPct', String(entry.bonusPct));
                formData.append('Archetype', arch.name);
                formData.append('CharismaStyle', arch.charisma);
                formData.append('TopCareers', arch.careers.join(', '));

                const rawList = [];
                for (let i = 1; i <= 15; i++) {
                    const key = 'Q' + i;
                    const val = entry.answers[key] || '';
                    formData.append(key, String(val));
                    rawList.push(val);
                }
                formData.append('RawAnswers', rawList.join(','));

                fetch(SHEET_MONKEY_URL, {
                    method: 'POST',
                    body: formData
                })
                .then((res) => {
                    if (res.ok) {
                        banner.className = 'sync-banner is-ok';
                        textEl.textContent = '✅ Saved to Study Sheet! Thank you for contributing to youth science.';
                        retryBtn.classList.add('hidden');
                    } else {
                        throw new Error('HTTP ' + res.status);
                    }
                })
                .catch(() => {
                    banner.className = 'sync-banner is-err';
                    textEl.textContent = '⚠️ Saved on this device (offline). Tap Retry Sync to send to the Study Sheet.';
                    retryBtn.classList.remove('hidden');
                });
            }

            /* =========================================================
               6. PURE WEB AUDIO ENGINE (ZERO BUZZ + SYNC UNLOCK)
               ========================================================= */
            function ensureAudio() {
                try {
                    if (!audioCtx) {
                        const AC = window.AudioContext || window.webkitAudioContext;
                        if (!AC) return null;
                        audioCtx = new AC();
                        masterGain = audioCtx.createGain();
                        masterGain.gain.value = musicVolume * 0.55;
                        masterGain.connect(audioCtx.destination);
                    }
                    if (audioCtx.state === 'suspended') {
                        audioCtx.resume().catch(() => {});
                    }
                    return audioCtx;
                } catch (e) {
                    return null;
                }
            }

            function playSinePluck(freq, dur, vol, delaySec, harmonic) {
                const ctx = ensureAudio();
                if (!ctx || !masterGain) return;
                const t0 = ctx.currentTime + (delaySec || 0);
                const osc = ctx.createOscillator();
                const g = ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, t0);

                g.gain.setValueAtTime(0.0001, t0);
                g.gain.exponentialRampToValueAtTime(Math.max(0.001, vol), t0 + 0.016);
                g.gain.exponentialRampToValueAtTime(0.0001, t0 + dur);

                osc.connect(g);
                g.connect(masterGain);
                osc.start(t0);
                osc.stop(t0 + dur + 0.03);
                osc.onended = function () { try { osc.disconnect(); g.disconnect(); } catch (e) {} };

                if (harmonic) {
                    const over = ctx.createOscillator();
                    const og = ctx.createGain();
                    over.type = 'sine';
                    over.frequency.setValueAtTime(freq * 2, t0);
                    og.gain.setValueAtTime(0.0001, t0);
                    og.gain.exponentialRampToValueAtTime(Math.max(0.0005, vol * 0.2), t0 + 0.012);
                    og.gain.exponentialRampToValueAtTime(0.0001, t0 + dur * 0.45);
                    over.connect(og);
                    og.connect(masterGain);
                    over.start(t0);
                    over.stop(t0 + dur * 0.5);
                    over.onended = function () { try { over.disconnect(); og.disconnect(); } catch (e) {} };
                }
            }

            function playPopSound(boost) {
                if (!sfxOn) return;
                const ctx = ensureAudio();
                if (!ctx) return;
                try {
                    const now = ctx.currentTime;
                    const osc = ctx.createOscillator();
                    const g = ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(boost ? 380 : 320, now);
                    osc.frequency.exponentialRampToValueAtTime(boost ? 760 : 720, now + 0.075);

                    g.gain.setValueAtTime(0.0001, now);
                    g.gain.exponentialRampToValueAtTime(0.14, now + 0.01);
                    g.gain.exponentialRampToValueAtTime(0.0001, now + 0.11);

                    osc.connect(g);
                    g.connect(ctx.destination);
                    osc.start(now);
                    osc.stop(now + 0.13);
                    osc.onended = function () { try { osc.disconnect(); g.disconnect(); } catch (e) {} };
                } catch (e) {}
            }

            function playCelebrationChime() {
                if (!sfxOn) return;
                ensureAudio();
                [523.25, 659.25, 783.99, 1046.5].forEach((f, idx) => {
                    playSinePluck(f, 0.85, 0.12, idx * 0.085, true);
                });
            }

            const KALIMBA_SEQ = [
                { n: 261.63, c: 392.00 }, { n: 329.63 }, { n: 392.00 }, { n: 523.25 },
                { n: 329.63, c: 440.00 }, { n: 392.00 }, { n: 523.25 }, { n: 587.33 },
                { n: 220.00, c: 329.63 }, { n: 261.63 }, { n: 329.63 }, { n: 392.00 },
                { n: 196.00, c: 293.66 }, { n: 293.66 }, { n: 392.00 }, { n: 523.25 }
            ];

            const MUSICBOX_SEQ = [
                523.25, 659.25, 783.99, 987.77, 783.99, 659.25,
                587.33, 659.25, 880.00, 659.25, 587.33, 523.25,
                440.00, 523.25, 659.25, 783.99, 659.25, 523.25
            ];

            const CINEMATIC_CHORDS = [
                [146.83, 220.00, 293.66, 349.23],
                [116.54, 174.61, 233.08, 293.66],
                [130.81, 196.00, 261.63, 329.63],
                [110.00, 164.81, 220.00, 261.63]
            ];
            const CINEMATIC_LEAD = [587.33, 523.25, 440.00, 587.33, 698.46, 659.25, 587.33, 523.25];

            function startSynthLoop() {
                stopSynthLoop();
                const stepMs = musicStyle === 'cinematic' ? 320 : musicStyle === 'musicbox' ? 460 : 510;
                const tick = function () {
                    if (!musicOn || (hasCustomTrack && customAudioEl && !customAudioEl.paused)) return;
                    if (musicStyle === 'kalimba') {
                        const ev = KALIMBA_SEQ[noteIdx % KALIMBA_SEQ.length];
                        playSinePluck(ev.n, 1.35, 0.28, 0, true);
                        if (ev.c) playSinePluck(ev.c, 1.5, 0.14, 0.04, false);
                    } else if (musicStyle === 'musicbox') {
                        const f = MUSICBOX_SEQ[noteIdx % MUSICBOX_SEQ.length];
                        playSinePluck(f, 1.25, 0.2, 0, true);
                        if (noteIdx % 4 === 0) playSinePluck(f * 0.5, 1.7, 0.13, 0.02, false);
                    } else {
                        const bar = Math.floor(noteIdx / 4) % CINEMATIC_CHORDS.length;
                        const beat = noteIdx % 4;
                        const chord = CINEMATIC_CHORDS[bar];
                        playSinePluck(chord[1 + (beat % 2)], 0.52, 0.18, 0, false);
                        if (beat === 0) {
                            playSinePluck(chord[0], 1.35, 0.24, 0, false);
                            playSinePluck(chord[3], 1.18, 0.15, 0.02, true);
                            playSinePluck(CINEMATIC_LEAD[Math.floor(noteIdx / 4) % CINEMATIC_LEAD.length], 1.15, 0.2, 0.05, true);
                        } else if (beat === 2) {
                            playSinePluck(chord[2], 0.72, 0.15, 0.01, false);
                        }
                    }
                    noteIdx++;
                };
                tick();
                musicTimer = setInterval(tick, stepMs);
            }

            function stopSynthLoop() {
                if (musicTimer) { clearInterval(musicTimer); musicTimer = null; }
            }

            function syncMusicUI() {
                document.getElementById('btn-hdr-music').classList.toggle('is-active', musicOn);
                document.getElementById('hdr-music-icon').textContent = musicOn ? '🎵' : '🔇';
                document.getElementById('hdr-music-text').textContent = musicOn ? 'Music On' : 'Music Off';
                document.getElementById('hdr-eq').classList.toggle('playing', musicOn);

                const mainBtn = document.getElementById('btn-music-main');
                mainBtn.textContent = musicOn ? '⏸ Pause Music' : '🎵 Turn On Music';
                mainBtn.classList.toggle('is-active', musicOn);

                const names = { kalimba: '🌿 Kalimba Harp', musicbox: '✨ Music Box', cinematic: '🎬 Epic Cinematic' };
                document.getElementById('music-status-sub').textContent = musicOn
                    ? (hasCustomTrack ? 'Now playing your custom track on smooth loop!' : 'Playing: ' + names[musicStyle] + ' (buzz-free)')
                    : (hasCustomTrack ? 'Custom track ready — tap Turn On Music to play.' : 'Tap a relaxing buzz-free soundtrack or load your own MP3/MP4 track.');

                document.getElementById('style-kalimba').classList.toggle('is-active', musicStyle === 'kalimba' && !hasCustomTrack);
                document.getElementById('style-musicbox').classList.toggle('is-active', musicStyle === 'musicbox' && !hasCustomTrack);
                document.getElementById('style-cinematic').classList.toggle('is-active', musicStyle === 'cinematic' && !hasCustomTrack);
            }

            function toggleMusic(forceState) {
                musicOn = typeof forceState === 'boolean' ? forceState : !musicOn;
                ensureAudio();
                if (musicOn) {
                    if (hasCustomTrack && customAudioEl) {
                        stopSynthLoop();
                        customAudioEl.volume = musicVolume;
                        customAudioEl.play().catch(() => startSynthLoop());
                    } else {
                        if (customAudioEl) customAudioEl.pause();
                        startSynthLoop();
                    }
                    playPopSound(true);
                } else {
                    stopSynthLoop();
                    if (customAudioEl) customAudioEl.pause();
                }
                syncMusicUI();
            }

            function selectMusicStyle(style) {
                musicStyle = style;
                hasCustomTrack = false;
                if (customAudioEl) customAudioEl.pause();
                document.getElementById('custom-track-label').classList.add('hidden');
                if (musicOn) { noteIdx = 0; startSynthLoop(); }
                else toggleMusic(true);
                syncMusicUI();
            }

            function setupCustomAudio(src, label, autoPlay) {
                if (!customAudioEl) {
                    customAudioEl = new Audio();
                    customAudioEl.loop = true;
                    customAudioEl.preload = 'auto';
                }
                customAudioEl.src = src;
                customAudioEl.volume = musicVolume;
                hasCustomTrack = true;
                const lbl = document.getElementById('custom-track-label');
                lbl.textContent = '🎧 Loaded track: ' + label;
                lbl.classList.remove('hidden');
                if (autoPlay) {
                    musicOn = true;
                    stopSynthLoop();
                    customAudioEl.play().catch(() => {});
                }
                syncMusicUI();
            }

            /* Auto-detect ./bg-music.mp3 or ./bg-music.mp4 if hosted alongside index.html */
            function probeLocalTrack() {
                if (location.protocol === 'file:') return;
                ['./bg-music.mp3', './bg-music.mp4'].forEach((path) => {
                    fetch(path, { method: 'HEAD' }).then((res) => {
                        if (res.ok && !hasCustomTrack) {
                            setupCustomAudio(path, path.replace('./', ''), false);
                        }
                    }).catch(() => {});
                });
            }

            /* =========================================================
               7. VIEW SWITCHING & SURVEY RENDERING
               ========================================================= */
            function switchView(viewName) {
                ['welcome', 'survey', 'result', 'dashboard'].forEach((v) => {
                    document.getElementById('view-' + v).classList.toggle('hidden', v !== viewName);
                });
                if (viewName === 'welcome' || viewName === 'result') {
                    neuralCtrl.setCategory('all');
                } else if (viewName === 'survey') {
                    syncSurveyCortexHighlight();
                } else if (viewName === 'dashboard') {
                    neuralCtrl.setCategory('logic');
                    renderDashboard();
                }
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }

            function syncSurveyCortexHighlight() {
                const map = {
                    0: ['logic', 'social', 'explorer', 'memory'],
                    1: ['logic'],
                    2: ['social'],
                    3: ['explorer', 'memory']
                };
                const set = map[currentStep] || ['logic', 'social', 'explorer', 'memory'];
                neuralCtrl.setCategory(set.length === 1 ? set[0] : (currentStep === 3 ? 'explorer' : 'all'));
                document.querySelectorAll('#survey-cortex-bar .cortex-pill').forEach((p) => {
                    p.classList.toggle('is-lit', set.indexOf(p.getAttribute('data-cat')) !== -1);
                });
            }

            function renderStageButtons() {
                const grid = document.getElementById('stage-grid');
                grid.innerHTML = STAGES.map((st) =>
                    '<button type="button" class="choice-btn' + (userStage === st.id ? ' selected' : '') + '" data-stage="' + st.id + '">' +
                    '<span style="font-size:18px;">' + st.emoji + '</span>' +
                    '<span>' + st.label + '</span>' +
                    '</button>'
                ).join('');

                grid.querySelectorAll('.choice-btn').forEach((btn) => {
                    btn.addEventListener('click', (e) => {
                        userStage = btn.getAttribute('data-stage');
                        grid.querySelectorAll('.choice-btn').forEach((b) => b.classList.toggle('selected', b === btn));
                        document.getElementById('card-stage').classList.add('is-answered');
                        document.getElementById('badge-stage').textContent = '✓ Saved';
                        playPopSound(false);
                        const px = e.clientX || window.innerWidth / 2;
                        const py = e.clientY || window.innerHeight / 2;
                        spawnEmojiBurst(px, py, ['🎓', '✨', '🚀']);
                        neuralCtrl.triggerBurst(px, py, 'social');
                        updateSurveyProgress();
                    });
                });
            }

            function renderLikertList(containerId, list, defaultCat) {
                const box = document.getElementById(containerId);
                box.innerHTML = list.map((q) => {
                    const cat = q.cat || defaultCat;
                    const val = answers[q.id];
                    const btns = LIKERT_OPTIONS.map((opt) =>
                        '<button type="button" class="likert-btn' + (val === opt.v ? ' selected' : '') + '" data-qid="' + q.id + '" data-val="' + opt.v + '" data-cat="' + cat + '">' +
                        '<span class="likert-num">' + opt.v + '</span>' +
                        '<span class="likert-lbl">' + opt.label + '</span>' +
                        '</button>'
                    ).join('');
                    return (
                        '<div id="qcard-' + q.id + '" class="question-card' + (val ? ' is-answered' : '') + '">' +
                        '<div class="q-header">' +
                        '<div class="q-text"><span class="q-num">' + q.id + '</span><span>' + q.text + '</span></div>' +
                        '<span id="qbadge-' + q.id + '" class="saved-pill">' + (val ? '✓ Saved: ' + val + '/5' : 'Tap 1–5') + '</span>' +
                        '</div>' +
                        '<div class="likert-grid">' + btns + '</div>' +
                        '</div>'
                    );
                }).join('');

                box.querySelectorAll('.likert-btn').forEach((btn) => {
                    btn.addEventListener('click', (e) => {
                        const qid = btn.getAttribute('data-qid');
                        const val = Number(btn.getAttribute('data-val'));
                        const cat = btn.getAttribute('data-cat');
                        const wasAnswered = Boolean(answers[qid]);

                        answers[qid] = val;

                        const card = document.getElementById('qcard-' + qid);
                        card.querySelectorAll('.likert-btn').forEach((b) => b.classList.toggle('selected', b === btn));
                        card.classList.add('is-answered');

                        document.getElementById('qbadge-' + qid).textContent =
                            wasAnswered ? '✓ Updated: ' + val + '/5' : '✓ Saved: ' + val + '/5';

                        const px = e.clientX || window.innerWidth / 2;
                        const py = e.clientY || window.innerHeight / 2;
                        playPopSound(val >= 4);
                        spawnEmojiBurst(px, py, cat === 'logic' ? ['⚙️', '⚡', '🧠'] : cat === 'social' ? ['💬', '🌟', '💖'] : ['🚀', '💥', '✨']);
                        neuralCtrl.triggerBurst(px, py, cat);
                        neuralCtrl.triggerBigBangAt(px, py, cat);

                        document.getElementById('survey-err').classList.add('hidden');
                        updateSurveyProgress();
                    });
                });
            }

            function updateSurveyProgress() {
                const logicDone = LOGIC_QUESTIONS.filter((q) => answers[q.id]).length;
                const socialDone = SOCIAL_QUESTIONS.filter((q) => answers[q.id]).length;
                const bonusDone = BONUS_QUESTIONS.filter((q) => answers[q.id]).length;
                const totalDone = logicDone + socialDone + bonusDone;
                const profileOk = Number(userAge) >= 12 && Number(userAge) <= 30 && Boolean(userStage);

                document.getElementById('progress-count').textContent = totalDone + ' / 15 Answered';
                document.getElementById('progress-fill').style.width = Math.round((totalDone / 15) * 100) + '%';

                const labels = ['Quick Profile', 'Logic & Systems', 'Social & Charisma', 'Explorer & Memory'];
                document.getElementById('progress-text').textContent = 'Step ' + (currentStep + 1) + ' of 4 • ' + labels[currentStep];

                [profileOk, logicDone === 5, socialDone === 5, bonusDone === 5].forEach((done, i) => {
                    const tab = document.getElementById('step-jump-' + i);
                    tab.classList.toggle('is-current', i === currentStep);
                    tab.classList.toggle('is-done', done && i !== currentStep);
                });
            }

            function goToStep(stepIdx) {
                currentStep = Math.max(0, Math.min(3, stepIdx));
                for (let i = 0; i < 4; i++) {
                    document.getElementById('survey-step-' + i).classList.toggle('hidden', i !== currentStep);
                }
                document.getElementById('btn-prev-step').textContent = currentStep === 0 ? '← Home' : '← Back';
                document.getElementById('btn-next-step').classList.toggle('hidden', currentStep === 3);
                document.getElementById('btn-submit-quiz').classList.toggle('hidden', currentStep !== 3);
                document.getElementById('survey-err').classList.add('hidden');
                syncSurveyCortexHighlight();
                updateSurveyProgress();
                window.scrollTo({ top: 0, behavior: 'smooth' });
            }

            function validateStep(stepIdx) {
                const err = document.getElementById('survey-err');
                if (stepIdx === 0) {
                    const n = Number(userAge);
                    if (!userAge || !Number.isFinite(n) || n < 12 || n > 30) {
                        err.textContent = 'Please enter a valid age between 12 and 30.';
                        err.classList.remove('hidden');
                        return false;
                    }
                    if (!userStage) {
                        err.textContent = 'Please select your current life stage.';
                        err.classList.remove('hidden');
                        return false;
                    }
                } else if (stepIdx === 1) {
                    const miss = LOGIC_QUESTIONS.filter((q) => !answers[q.id]).length;
                    if (miss > 0) {
                        err.textContent = 'Please answer the remaining ' + miss + ' Logic statement(s).';
                        err.classList.remove('hidden');
                        return false;
                    }
                } else if (stepIdx === 2) {
                    const miss = SOCIAL_QUESTIONS.filter((q) => !answers[q.id]).length;
                    if (miss > 0) {
                        err.textContent = 'Please answer the remaining ' + miss + ' Social statement(s).';
                        err.classList.remove('hidden');
                        return false;
                    }
                } else if (stepIdx === 3) {
                    const miss = BONUS_QUESTIONS.filter((q) => !answers[q.id]).length;
                    if (miss > 0) {
                        err.textContent = 'Please finish the final ' + miss + ' statement(s) to unlock your Brain Map.';
                        err.classList.remove('hidden');
                        return false;
                    }
                }
                err.classList.add('hidden');
                return true;
            }

            function submitSurvey() {
                for (let s = 0; s < 4; s++) {
                    if (!validateStep(s)) {
                        goToStep(s);
                        return;
                    }
                }

                const logicAvg = mean(LOGIC_QUESTIONS.map((q) => answers[q.id]));
                const socialAvg = mean(SOCIAL_QUESTIONS.map((q) => answers[q.id]));
                const bonusAvg = mean(BONUS_QUESTIONS.map((q) => answers[q.id]));

                const logicPct = pctFromAvg(logicAvg);
                const socialPct = pctFromAvg(socialAvg);
                const bonusPct = pctFromAvg(bonusAvg);
                const archetypeKey = classifyArchetype(logicPct, socialPct);

                const traits = [
                    { name: 'Analytical Focus', emoji: '🎯', pct: pctFromAvg(mean([answers.Q1, answers.Q4, answers.Q5])), color: '#818cf8' },
                    { name: 'Systems Thinking', emoji: '⚙️', pct: pctFromAvg(mean([answers.Q2, answers.Q3])), color: '#a78bfa' },
                    { name: 'Empathy Reading', emoji: '💖', pct: pctFromAvg(mean([answers.Q6, answers.Q8, answers.Q9])), color: '#38bdf8' },
                    { name: 'Social Energy', emoji: '🌟', pct: pctFromAvg(mean([answers.Q7, answers.Q10])), color: '#2dd4bf' },
                    { name: 'Creative Explore', emoji: '🚀', pct: pctFromAvg(mean([answers.Q11, answers.Q12, answers.Q13])), color: '#fbbf24' },
                    { name: 'Pattern Memory', emoji: '🛡️', pct: pctFromAvg(mean([answers.Q14, answers.Q15])), color: '#c084fc' }
                ];

                const entry = {
                    id: 'r-' + Date.now(),
                    isDemo: false,
                    timestamp: new Date().toISOString(),
                    age: Number(userAge),
                    ageBracket: getAgeBracket(userAge),
                    stage: userStage,
                    logicAvg: Number(logicAvg.toFixed(2)),
                    socialAvg: Number(socialAvg.toFixed(2)),
                    bonusAvg: Number(bonusAvg.toFixed(2)),
                    logicPct: logicPct,
                    socialPct: socialPct,
                    bonusPct: bonusPct,
                    archetypeKey: archetypeKey,
                    traits: traits,
                    answers: Object.assign({}, answers)
                };

                latestResult = entry;
                const saved = loadRealResponses();
                saved.push(entry);
                saveRealResponses(saved);

                renderResultScreen(entry);
                switchView('result');
                playCelebrationChime();
                neuralCtrl.triggerBigBangAt(window.innerWidth * 0.5, window.innerHeight * 0.32, 'explorer');
                syncResultToSheetMonkey(entry);
            }

            /* =========================================================
               8. RESULT VISUALIZATIONS (GAUGES, 2D MAP, 6-TRAIT WEB)
               ========================================================= */
            function renderResultScreen(res) {
                const arch = ARCHETYPES[res.archetypeKey];
                document.getElementById('res-hero').style.background = arch.gradient;
                document.getElementById('res-emoji').textContent = arch.emoji;
                document.getElementById('res-title').textContent = arch.name;
                document.getElementById('res-subtitle').textContent = arch.short;
                document.getElementById('res-charisma-line').textContent = '✨ Charisma Style: ' + arch.charisma;
                document.getElementById('res-meta-line').textContent = 'Age ' + res.age + ' (' + res.ageBracket + ') • ' + res.stage + ' • Anonymous';
                document.getElementById('res-verdict').textContent = arch.verdict;

                const gauges = [
                    { title: 'Logic Cortex', pct: res.logicPct, sub: res.logicAvg.toFixed(1) + ' / 5.0 avg', color: '#818cf8' },
                    { title: 'Social Cortex', pct: res.socialPct, sub: res.socialAvg.toFixed(1) + ' / 5.0 avg', color: '#2dd4bf' },
                    { title: 'Explorer & Memory', pct: res.bonusPct, sub: res.bonusAvg.toFixed(1) + ' / 5.0 avg', color: '#fbbf24' }
                ];
                const circ = 2 * Math.PI * 36;
                document.getElementById('gauges-grid').innerHTML = gauges.map((g, i) =>
                    '<div class="gauge-card">' +
                    '<svg viewBox="0 0 92 92" width="92" height="92" role="img" aria-label="' + g.title + '">' +
                    '<circle cx="46" cy="46" r="36" fill="none" stroke="rgba(148,163,255,0.20)" stroke-width="8"></circle>' +
                    '<circle id="gauge-arc-' + i + '" cx="46" cy="46" r="36" fill="none" stroke="' + g.color + '" stroke-width="8" stroke-linecap="round" transform="rotate(-90 46 46)" stroke-dasharray="' + circ.toFixed(1) + '" stroke-dashoffset="' + circ.toFixed(1) + '" style="transition:stroke-dashoffset 0.85s ease;"></circle>' +
                    '<text id="gauge-num-' + i + '" x="46" y="51" text-anchor="middle" font-size="18" font-weight="800" fill="#ffffff">0%</text>' +
                    '</svg>' +
                    '<div class="gauge-title">' + g.title + '</div>' +
                    '<div class="gauge-sub">' + g.sub + '</div>' +
                    '</div>'
                ).join('');

                requestAnimationFrame(() => {
                    gauges.forEach((g, i) => {
                        const arc = document.getElementById('gauge-arc-' + i);
                        const numEl = document.getElementById('gauge-num-' + i);
                        if (arc) arc.style.strokeDashoffset = (circ * (1 - g.pct / 100)).toFixed(1);
                        let cur = 0;
                        const inc = g.pct / 20;
                        const timer = setInterval(() => {
                            cur += inc;
                            if (cur >= g.pct) { cur = g.pct; clearInterval(timer); }
                            if (numEl) numEl.textContent = Math.round(cur) + '%';
                        }, 28);
                    });
                });

                const sumLS = res.logicPct + res.socialPct;
                const logicShare = sumLS > 0 ? Math.round((res.logicPct / sumLS) * 100) : 50;
                const socialShare = 100 - logicShare;
                document.getElementById('blend-lbl-logic').textContent = logicShare + '%';
                document.getElementById('blend-lbl-social').textContent = socialShare + '%';
                document.getElementById('blend-bar-logic').style.width = logicShare + '%';
                document.getElementById('blend-bar-social').style.width = socialShare + '%';

                renderCoordMapSVG(res.logicPct, res.socialPct, res.archetypeKey);
                renderSpiderWebSVG(res.traits);

                document.getElementById('res-careers').innerHTML = arch.careers.map((c) => '<span class="career-tag">' + c + '</span>').join('');
            }

            function renderCoordMapSVG(logicPct, socialPct, archKey) {
                const x0 = 84, y0 = 32, pw = 330, ph = 264;
                const mx = x0 + pw / 2, my = y0 + ph / 2;
                const dx = x0 + (logicPct / 100) * pw;
                const dy = y0 + (1 - socialPct / 100) * ph;
                const lblX = dx > x0 + pw - 86 ? dx - 16 : dx + 16;
                const anchor = dx > x0 + pw - 86 ? 'end' : 'start';
                const lblY = dy < y0 + 28 ? dy + 22 : dy - 14;

                document.getElementById('svg-coord-map').innerHTML =
                    '<svg viewBox="0 0 460 365" style="width:100%; height:auto; display:block;" role="img" aria-label="2D Brain Coordinate Map">' +
                    '<rect x="' + x0 + '" y="' + y0 + '" width="' + (pw / 2) + '" height="' + (ph / 2) + '" rx="8" fill="rgba(13,148,136,0.18)"></rect>' +
                    '<rect x="' + mx + '" y="' + y0 + '" width="' + (pw / 2) + '" height="' + (ph / 2) + '" rx="8" fill="rgba(124,58,237,0.22)"></rect>' +
                    '<rect x="' + x0 + '" y="' + my + '" width="' + (pw / 2) + '" height="' + (ph / 2) + '" rx="8" fill="rgba(217,119,6,0.18)"></rect>' +
                    '<rect x="' + mx + '" y="' + my + '" width="' + (pw / 2) + '" height="' + (ph / 2) + '" rx="8" fill="rgba(79,70,229,0.24)"></rect>' +
                    '<rect x="' + x0 + '" y="' + y0 + '" width="' + pw + '" height="' + ph + '" rx="10" fill="none" stroke="rgba(148,163,255,0.42)" stroke-width="1.8"></rect>' +
                    '<line x1="' + mx + '" y1="' + y0 + '" x2="' + mx + '" y2="' + (y0 + ph) + '" stroke="rgba(148,163,255,0.35)" stroke-width="1.4" stroke-dasharray="5 5"></line>' +
                    '<line x1="' + x0 + '" y1="' + my + '" x2="' + (x0 + pw) + '" y2="' + my + '" stroke="rgba(148,163,255,0.35)" stroke-width="1.4" stroke-dasharray="5 5"></line>' +
                    '<text x="' + (x0 + 10) + '" y="' + (y0 + 22) + '" font-size="11.5" font-weight="700" fill="#5eead4">💬 Charisma Pro</text>' +
                    '<text x="' + (x0 + pw - 10) + '" y="' + (y0 + 22) + '" text-anchor="end" font-size="11.5" font-weight="700" fill="#d8b4fe">🌟 Balanced Hybrid</text>' +
                    '<text x="' + (x0 + 10) + '" y="' + (y0 + ph - 12) + '" font-size="11.5" font-weight="700" fill="#fcd34d">🎨 Creative Explorer</text>' +
                    '<text x="' + (x0 + pw - 10) + '" y="' + (y0 + ph - 12) + '" text-anchor="end" font-size="11.5" font-weight="700" fill="#a5b4fc">⚙️ Logic Specialist</text>' +
                    '<text x="' + mx + '" y="352" text-anchor="middle" font-size="11.5" font-weight="700" fill="#cbd5e1">Logic Cortex (0% → 100%)</text>' +
                    '<text x="16" y="' + my + '" text-anchor="middle" font-size="11.5" font-weight="700" fill="#cbd5e1" transform="rotate(-90 16 ' + my + ')">Social Cortex (0% → 100%)</text>' +
                    '<line x1="' + dx + '" y1="' + dy + '" x2="' + dx + '" y2="' + (y0 + ph) + '" stroke="#818cf8" stroke-width="2" stroke-dasharray="4 4"></line>' +
                    '<line x1="' + x0 + '" y1="' + dy + '" x2="' + dx + '" y2="' + dy + '" stroke="#2dd4bf" stroke-width="2" stroke-dasharray="4 4"></line>' +
                    '<rect x="' + (dx - 24) + '" y="' + (y0 + ph + 8) + '" width="48" height="22" rx="11" fill="#4f46e5" stroke="#a5b4fc" stroke-width="1"></rect>' +
                    '<text x="' + dx + '" y="' + (y0 + ph + 23) + '" text-anchor="middle" font-size="11" font-weight="700" fill="#ffffff">' + logicPct + '%</text>' +
                    '<rect x="' + (x0 - 50) + '" y="' + (dy - 11) + '" width="44" height="22" rx="11" fill="#0d9488" stroke="#5eead4" stroke-width="1"></rect>' +
                    '<text x="' + (x0 - 28) + '" y="' + (dy + 4) + '" text-anchor="middle" font-size="11" font-weight="700" fill="#ffffff">' + socialPct + '%</text>' +
                    '<circle cx="' + dx + '" cy="' + dy + '" r="10" fill="#2dd4bf" class="you-pulse-ring"></circle>' +
                    '<circle cx="' + dx + '" cy="' + dy + '" r="9" fill="#818cf8" stroke="#ffffff" stroke-width="3"></circle>' +
                    '<text x="' + lblX + '" y="' + lblY + '" text-anchor="' + anchor + '" font-size="12" font-weight="800" fill="#f8fafc">YOU ✨</text>' +
                    '</svg>';

                const arch = ARCHETYPES[archKey];
                document.getElementById('coord-guide').innerHTML =
                    'Your dot sits in the <strong>' + arch.emoji + ' ' + arch.short + '</strong> zone: <strong>' + logicPct + '% Logic</strong> × <strong>' + socialPct + '% Social</strong>.';
            }

            function renderSpiderWebSVG(traits) {
                const cx = 250, cy = 185, maxR = 90, lblR = 122;
                const angles = traits.map((_, i) => -Math.PI / 2 + (Math.PI * 2 * i) / traits.length);
                const pts = (radii) => radii.map((r, i) => (cx + Math.cos(angles[i]) * r).toFixed(1) + ',' + (cy + Math.sin(angles[i]) * r).toFixed(1)).join(' ');

                const ringFills = ['rgba(79,70,229,0.14)', 'rgba(99,102,241,0.11)', 'rgba(13,148,136,0.10)', 'rgba(124,58,237,0.11)', 'rgba(15,23,52,0.32)'];
                let rings = '';
                [1, 0.8, 0.6, 0.4, 0.2].forEach((sc, idx) => {
                    rings += '<polygon points="' + pts(angles.map(() => maxR * sc)) + '" fill="' + ringFills[idx] + '" stroke="rgba(148,163,255,0.28)" stroke-width="1"></polygon>';
                });

                let spokes = '';
                angles.forEach((a) => {
                    spokes += '<line x1="' + cx + '" y1="' + cy + '" x2="' + (cx + Math.cos(a) * maxR).toFixed(1) + '" y2="' + (cy + Math.sin(a) * maxR).toFixed(1) + '" stroke="rgba(148,163,255,0.25)" stroke-width="1"></line>';
                });

                let labels = '';
                traits.forEach((tr, i) => {
                    const a = angles[i];
                    const lx = cx + Math.cos(a) * lblR;
                    const ly = cy + Math.sin(a) * lblR;
                    const cosA = Math.cos(a);
                    const anchor = Math.abs(cosA) < 0.2 ? 'middle' : cosA > 0 ? 'start' : 'end';
                    const dy = i === 0 ? -6 : i === 3 ? 10 : 0;
                    labels +=
                        '<text x="' + lx.toFixed(1) + '" y="' + (ly + dy - 3).toFixed(1) + '" text-anchor="' + anchor + '" font-size="11" font-weight="700" fill="#e2e8f0">' + tr.emoji + ' ' + tr.name + '</text>' +
                        '<text x="' + lx.toFixed(1) + '" y="' + (ly + dy + 12).toFixed(1) + '" text-anchor="' + anchor + '" font-size="11.5" font-weight="800" fill="' + tr.color + '">' + tr.pct + '%</text>';
                });

                let dots = '';
                traits.forEach((tr, i) => {
                    const r = Math.max(8, (tr.pct / 100) * maxR);
                    dots += '<circle cx="' + (cx + Math.cos(angles[i]) * r).toFixed(1) + '" cy="' + (cy + Math.sin(angles[i]) * r).toFixed(1) + '" r="5.5" fill="' + tr.color + '" stroke="#050817" stroke-width="2"></circle>';
                });

                const finalPts = pts(traits.map((tr) => Math.max(8, (tr.pct / 100) * maxR)));

                document.getElementById('svg-spider-web').innerHTML =
                    '<svg viewBox="0 0 500 370" style="width:100%; height:auto; display:block;" role="img" aria-label="6-Trait Power Web">' +
                    '<defs><linearGradient id="webGrad" x1="0%" y1="0%" x2="100%" y2="100%">' +
                    '<stop offset="0%" stop-color="#818cf8" stop-opacity="0.54"></stop>' +
                    '<stop offset="55%" stop-color="#c084fc" stop-opacity="0.40"></stop>' +
                    '<stop offset="100%" stop-color="#2dd4bf" stop-opacity="0.54"></stop>' +
                    '</linearGradient></defs>' +
                    rings + spokes +
                    '<polygon points="' + finalPts + '" fill="url(#webGrad)" stroke="#2dd4bf" stroke-width="2.6" stroke-linejoin="round"></polygon>' +
                    dots + labels +
                    '</svg>';

                document.getElementById('spider-stats').innerHTML = traits.map((tr) =>
                    '<div class="spider-stat-chip">' +
                    '<span>' + tr.emoji + ' ' + tr.name + '</span>' +
                    '<span class="spider-stat-val" style="background:' + tr.color + ';">' + tr.pct + '%</span>' +
                    '</div>'
                ).join('');
            }

            /* =========================================================
               9. RESEARCH LAB DASHBOARD RENDERING
               ========================================================= */
            function renderDashboard() {
                const real = loadRealResponses();
                const all = includeDemo ? real.concat(generateDemoData()) : real.slice();
                const filtered = activeBracketFilter === 'All' ? all : all.filter((r) => r.ageBracket === activeBracketFilter);

                document.getElementById('dash-demo-dot').style.background = includeDemo ? '#34d399' : '#64748b';
                document.getElementById('btn-dash-demo').classList.toggle('is-active', includeDemo);
                document.getElementById('kpi-mode-sub').textContent = includeDemo ? 'Real + 36 Demo samples' : 'Real local entries only';

                ['All', '12-15', '16-18', '19-22', '23-30'].forEach((b) => {
                    document.getElementById('filter-' + b).classList.toggle('is-active', activeBracketFilter === b);
                });

                document.getElementById('kpi-total').textContent = filtered.length;
                if (filtered.length > 0) {
                    const xs = filtered.map((d) => d.logicPct);
                    const ys = filtered.map((d) => d.socialPct);
                    document.getElementById('kpi-logic').textContent = Math.round(mean(xs)) + '%';
                    document.getElementById('kpi-social').textContent = Math.round(mean(ys)) + '%';
                    const r = pearsonR(xs, ys);
                    if (r === null) {
                        document.getElementById('kpi-r').textContent = '—';
                        document.getElementById('kpi-r-desc').textContent = 'Need 3+ responses';
                    } else {
                        document.getElementById('kpi-r').textContent = r.toFixed(2);
                        document.getElementById('kpi-r-desc').textContent =
                            r <= -0.35 ? 'Strong trade-off trend' : r < -0.1 ? 'Mild negative trade-off' : r <= 0.15 ? 'Balanced / independent' : 'Positive co-growth';
                    }
                } else {
                    document.getElementById('kpi-logic').textContent = '—';
                    document.getElementById('kpi-social').textContent = '—';
                    document.getElementById('kpi-r').textContent = '—';
                    document.getElementById('kpi-r-desc').textContent = 'Toggle Demo Preview or submit quiz';
                }

                renderScatterSVG(filtered);
                renderGroupedBarSVG(all);
            }

            function renderScatterSVG(rows) {
                const x0 = 54, y0 = 18, w = 362, h = 216;
                const mapX = (v) => x0 + (v / 100) * w;
                const mapY = (v) => y0 + (1 - v / 100) * h;

                let grid = '';
                [0, 25, 50, 75, 100].forEach((val) => {
                    const gx = mapX(val), gy = mapY(val);
                    grid += '<line x1="' + gx + '" y1="' + y0 + '" x2="' + gx + '" y2="' + (y0 + h) + '" stroke="rgba(148,163,255,0.12)"></line>';
                    grid += '<line x1="' + x0 + '" y1="' + gy + '" x2="' + (x0 + w) + '" y2="' + gy + '" stroke="rgba(148,163,255,0.12)"></line>';
                    grid += '<text x="' + gx + '" y="' + (y0 + h + 15) + '" text-anchor="middle" font-size="9.5" fill="#94a3b8">' + val + '</text>';
                    grid += '<text x="' + (x0 - 8) + '" y="' + (gy + 3) + '" text-anchor="end" font-size="9.5" fill="#94a3b8">' + val + '</text>';
                });

                let trend = '';
                if (rows.length >= 3) {
                    const xs = rows.map((d) => d.logicPct);
                    const ys = rows.map((d) => d.socialPct);
                    const mx = mean(xs), my = mean(ys);
                    let num = 0, den = 0;
                    for (let i = 0; i < rows.length; i++) {
                        num += (xs[i] - mx) * (ys[i] - my);
                        den += (xs[i] - mx) * (xs[i] - mx);
                    }
                    if (den > 0) {
                        const slope = num / den;
                        const yA = Math.max(0, Math.min(100, my + slope * (0 - mx)));
                        const yB = Math.max(0, Math.min(100, my + slope * (100 - mx)));
                        trend = '<line x1="' + mapX(0) + '" y1="' + mapY(yA) + '" x2="' + mapX(100) + '" y2="' + mapY(yB) + '" stroke="#fbbf24" stroke-width="2.2" stroke-dasharray="6 5"></line>';
                    }
                }

                const dots = rows.map((d) =>
                    '<circle cx="' + mapX(d.logicPct).toFixed(1) + '" cy="' + mapY(d.socialPct).toFixed(1) + '" r="' + (d.isDemo ? 5 : 6.5) + '" fill="' + (d.isDemo ? '#2dd4bf' : '#818cf8') + '" stroke="#050817" stroke-width="1.5"></circle>'
                ).join('');

                document.getElementById('svg-scatter').innerHTML =
                    '<svg viewBox="0 0 440 285" style="width:100%; height:auto; display:block;" role="img" aria-label="Scatter plot">' +
                    '<rect x="' + x0 + '" y="' + y0 + '" width="' + w + '" height="' + h + '" rx="8" fill="rgba(8,14,34,0.82)" stroke="rgba(148,163,255,0.28)"></rect>' +
                    grid + trend + dots +
                    '<text x="' + (x0 + w / 2) + '" y="274" text-anchor="middle" font-size="11" font-weight="700" fill="#cbd5e1">Logic Cortex %</text>' +
                    '<text x="12" y="' + (y0 + h / 2) + '" text-anchor="middle" font-size="11" font-weight="700" fill="#cbd5e1" transform="rotate(-90 12 ' + (y0 + h / 2) + ')">Social Cortex %</text>' +
                    '</svg>';
            }

            function renderGroupedBarSVG(rows) {
                const brackets = ['12-15', '16-18', '19-22', '23-30'];
                const baseY = 152, maxH = 112;
                let bars = '';
                brackets.forEach((b, i) => {
                    const grp = rows.filter((r) => r.ageBracket === b);
                    const avgL = grp.length ? Math.round(mean(grp.map((r) => r.logicPct))) : 0;
                    const avgS = grp.length ? Math.round(mean(grp.map((r) => r.socialPct))) : 0;
                    const hL = grp.length ? Math.max(8, (avgL / 100) * maxH) : 0;
                    const hS = grp.length ? Math.max(8, (avgS / 100) * maxH) : 0;
                    const gx = 42 + i * 86;

                    bars +=
                        '<rect x="' + gx + '" y="' + (baseY - hL) + '" width="26" height="' + hL + '" rx="5" fill="#818cf8"></rect>' +
                        '<text x="' + (gx + 13) + '" y="' + (baseY - hL - 5) + '" text-anchor="middle" font-size="9.5" font-weight="700" fill="#c7d2fe">' + (grp.length ? avgL + '%' : '') + '</text>' +
                        '<rect x="' + (gx + 30) + '" y="' + (baseY - hS) + '" width="26" height="' + hS + '" rx="5" fill="#2dd4bf"></rect>' +
                        '<text x="' + (gx + 43) + '" y="' + (baseY - hS - 5) + '" text-anchor="middle" font-size="9.5" font-weight="700" fill="#99f6e4">' + (grp.length ? avgS + '%' : '') + '</text>' +
                        '<text x="' + (gx + 28) + '" y="170" text-anchor="middle" font-size="11" font-weight="700" fill="#e2e8f0">' + b + '</text>' +
                        '<text x="' + (gx + 28) + '" y="185" text-anchor="middle" font-size="9.5" fill="#94a3b8">n=' + grp.length + '</text>';
                });

                document.getElementById('svg-grouped-bar').innerHTML =
                    '<svg viewBox="0 0 400 200" style="width:100%; height:auto; display:block;" role="img" aria-label="Grouped Bar Chart by Age Bracket">' +
                    '<line x1="26" y1="' + baseY + '" x2="378" y2="' + baseY + '" stroke="rgba(148,163,255,0.38)" stroke-width="1.5"></line>' +
                    bars +
                    '</svg>';
            }

            function exportRealCSV() {
                const real = loadRealResponses();
                if (!real.length) {
                    showToast('No real responses saved on this device yet.');
                    return;
                }
                const esc = (v) => '"' + String(v == null ? '' : v).replace(/"/g, '""') + '"';
                const headers = ['Timestamp', 'Age', 'AgeBracket', 'Stage', 'LogicPct', 'SocialPct', 'BonusPct', 'Archetype', 'RawAnswers'];
                const lines = [headers.join(',')];
                real.forEach((r) => {
                    const raw = [];
                    for (let i = 1; i <= 15; i++) raw.push((r.answers && r.answers['Q' + i]) || '');
                    lines.push([r.timestamp, r.age, r.ageBracket, r.stage, r.logicPct, r.socialPct, r.bonusPct, (ARCHETYPES[r.archetypeKey] || {}).name || '', raw.join(',')].map(esc).join(','));
                });
                try {
                    const blob = new Blob([lines.join('\n')], { type: 'text/csv;charset=utf-8;' });
                    const url = URL.createObjectURL(blob);
                    const a = document.createElement('a');
                    a.href = url;
                    a.download = 'cognitive_tradeoff_real_data.csv';
                    document.body.appendChild(a);
                    a.click();
                    document.body.removeChild(a);
                    setTimeout(() => URL.revokeObjectURL(url), 1000);
                    showToast('⬇️ Exported ' + real.length + ' real responses as CSV!');
                } catch (e) {
                    showToast('Could not download CSV in this browser.');
                }
            }

            /* =========================================================
               10. LAG-FREE 60FPS FLOATING BRAIN CELL & BIG BANG CANVAS
               Pre-baked glow sprites — zero ctx.shadowBlur!
               ========================================================= */
            function initNeuralBackground() {
                const canvas = document.getElementById('neural-canvas');
                if (!canvas) return;
                const ctx = canvas.getContext('2d', { alpha: false });
                if (!ctx) return;

                let w = window.innerWidth;
                let h = window.innerHeight;
                let cells = [];
                let dustMotes = [];
                let bgCache = null;
                const haloSprites = {};
                const tethers = [];
                const bigBangs = [];
                const sparks = [];
                const floatLabels = [];
                const ripples = [];
                let activeCategory = 'all';
                let lastCaptureTime = 0;

                const CATEGORIES = {
                    logic: { color: '#818cf8', hot: '#c7d2fe', shape: 'hex', words: ['⚡ SYNAPSE!', '⚙️ LOGIC SPARK!'] },
                    social: { color: '#2dd4bf', hot: '#ccfbf1', shape: 'orb', words: ['✨ EMPATHY PULSE!', '💬 BOND LINK!'] },
                    explorer: { color: '#fbbf24', hot: '#fef3c7', shape: 'star', words: ['💥 BIG BANG!', '🚀 DISCOVERY!'] },
                    memory: { color: '#c084fc', hot: '#f3e8ff', shape: 'ring', words: ['💥 BIG BANG!', '🔮 CORE FLASH!'] }
                };
                const CAT_KEYS = Object.keys(CATEGORIES);

                function makeRadialSprite(size, innerColor, midColor) {
                    const c = document.createElement('canvas');
                    c.width = size;
                    c.height = size;
                    const gctx = c.getContext('2d');
                    const half = size / 2;
                    const g = gctx.createRadialGradient(half, half, 0, half, half, half);
                    g.addColorStop(0, innerColor);
                    if (midColor) g.addColorStop(0.38, midColor);
                    g.addColorStop(1, 'rgba(5, 8, 23, 0)');
                    gctx.fillStyle = g;
                    gctx.fillRect(0, 0, size, size);
                    return c;
                }

                function buildCaches() {
                    bgCache = document.createElement('canvas');
                    bgCache.width = Math.max(1, w);
                    bgCache.height = Math.max(1, h);
                    const bctx = bgCache.getContext('2d');
                    const bg = bctx.createRadialGradient(w * 0.5, h * 0.35, 20, w * 0.5, h * 0.5, Math.max(w, h) * 0.9);
                    bg.addColorStop(0, '#17255a');
                    bg.addColorStop(0.52, '#0b1332');
                    bg.addColorStop(1, '#050817');
                    bctx.fillStyle = bg;
                    bctx.fillRect(0, 0, w, h);

                    if (!haloSprites.white) {
                        haloSprites.white = makeRadialSprite(64, 'rgba(255,255,255,0.92)', 'rgba(255,255,255,0.28)');
                        CAT_KEYS.forEach((k) => {
                            haloSprites[k] = makeRadialSprite(64, CATEGORIES[k].color, 'rgba(13,21,48,0)');
                        });
                    }
                }

                function createCell(cat) {
                    return {
                        cat: cat || CAT_KEYS[Math.floor(Math.random() * CAT_KEYS.length)],
                        x: Math.random() * w,
                        y: Math.random() * h,
                        vx: (Math.random() - 0.5) * 0.65,
                        vy: (Math.random() - 0.5) * 0.65,
                        r: 5.5 + Math.random() * 4.5,
                        angle: Math.random() * Math.PI * 2,
                        spin: (Math.random() - 0.5) * 0.015,
                        phase: Math.random() * Math.PI * 2,
                        captured: false
                    };
                }

                function initScene() {
                    const count = w >= 900 ? 38 : 28;
                    cells = [];
                    for (let i = 0; i < count; i++) cells.push(createCell(CAT_KEYS[i % CAT_KEYS.length]));
                    dustMotes = [];
                    for (let i = 0; i < 24; i++) {
                        dustMotes.push({
                            x: Math.random() * w,
                            y: Math.random() * h,
                            vy: -0.18 - Math.random() * 0.25,
                            r: 1.4 + Math.random() * 1.6,
                            phase: Math.random() * Math.PI * 2,
                            color: CATEGORIES[CAT_KEYS[i % CAT_KEYS.length]].hot
                        });
                    }
                }

                function isFocused(cat) {
                    if (activeCategory === 'all') return true;
                    if (activeCategory === 'explorer') return cat === 'explorer' || cat === 'memory';
                    return cat === activeCategory;
                }

                function spawnBigBang(x, y, c1, c2, label) {
                    bigBangs.push({ x: x, y: y, r: 10, maxR: 118 + Math.random() * 40, alpha: 0.94, c1: c1, c2: c2 });
                    for (let i = 0; i < 20; i++) {
                        const ang = (Math.PI * 2 * i) / 20 + (Math.random() - 0.5) * 0.2;
                        const spd = 2.6 + Math.random() * 4.8;
                        sparks.push({
                            x: x, y: y, px: x, py: y,
                            vx: Math.cos(ang) * spd, vy: Math.sin(ang) * spd,
                            life: 1, decay: 0.024 + Math.random() * 0.016,
                            size: 2.2 + Math.random() * 1.8,
                            color: i % 3 === 0 ? '#ffffff' : (i % 2 === 0 ? c1 : c2)
                        });
                    }
                    if (label) floatLabels.push({ x: x, y: y - 10, text: label, alpha: 1 });
                }

                function triggerCapturePair() {
                    if (cells.length < 4 || tethers.length >= 2) return;
                    for (let tries = 0; tries < 10; tries++) {
                        const i = Math.floor(Math.random() * cells.length);
                        const a = cells[i];
                        if (a.captured) continue;
                        let best = null, bestDist = 220;
                        for (let j = 0; j < cells.length; j++) {
                            if (i === j || cells[j].captured) continue;
                            const d = Math.hypot(a.x - cells[j].x, a.y - cells[j].y);
                            if (d > 46 && d < bestDist) { bestDist = d; best = cells[j]; }
                        }
                        if (best) {
                            a.captured = true;
                            best.captured = true;
                            tethers.push({ a: a, b: best, progress: 0 });
                            return;
                        }
                    }
                }

                function resize() {
                    const dpr = Math.min(window.devicePixelRatio || 1, 1.5);
                    w = window.innerWidth;
                    h = window.innerHeight;
                    canvas.width = Math.floor(w * dpr);
                    canvas.height = Math.floor(h * dpr);
                    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
                    buildCaches();
                    initScene();
                }

                let t = 0;
                function frame(now) {
                    requestAnimationFrame(frame);
                    if (document.hidden) return;
                    t += 0.016;

                    if (now - lastCaptureTime > 2600) {
                        lastCaptureTime = now;
                        triggerCapturePair();
                    }

                    if (bgCache) ctx.drawImage(bgCache, 0, 0, w, h);

                    /* Faint dual-hemisphere holographic brain wireframe */
                    const cx = w * 0.5, cy = h * 0.48, rx = Math.min(w, h) * 0.28, ry = rx * 0.72;
                    ctx.save();
                    ctx.globalAlpha = 0.08;
                    ctx.lineWidth = 1.4;
                    ctx.setLineDash([7, 9]);
                    ctx.strokeStyle = '#818cf8';
                    ctx.beginPath();
                    ctx.ellipse(cx - rx * 0.42, cy, rx * 0.52, ry, Math.sin(t * 0.2) * 0.04, 0, Math.PI * 2);
                    ctx.stroke();
                    ctx.strokeStyle = '#2dd4bf';
                    ctx.beginPath();
                    ctx.ellipse(cx + rx * 0.42, cy, rx * 0.52, ry, -Math.sin(t * 0.2) * 0.04, 0, Math.PI * 2);
                    ctx.stroke();
                    ctx.restore();

                    /* Drifting dust motes */
                    for (let i = 0; i < dustMotes.length; i++) {
                        const m = dustMotes[i];
                        m.y += m.vy;
                        if (m.y < -10) { m.y = h + 10; m.x = Math.random() * w; }
                        ctx.globalAlpha = 0.45 + Math.sin(t * 2 + m.phase) * 0.25;
                        ctx.fillStyle = m.color;
                        ctx.beginPath();
                        ctx.arc(m.x, m.y, m.r, 0, Math.PI * 2);
                        ctx.fill();
                    }

                    /* Update cells */
                    for (let i = 0; i < cells.length; i++) {
                        const c = cells[i];
                        if (!c.captured) {
                            c.x += c.vx;
                            c.y += c.vy;
                            if (c.x < -25) c.x = w + 20;
                            if (c.x > w + 25) c.x = -20;
                            if (c.y < -25) c.y = h + 20;
                            if (c.y > h + 25) c.y = -20;
                        }
                        c.angle += c.spin;
                    }

                    /* Synapse links */
                    const maxLink = w >= 760 ? 150 : 115;
                    for (let i = 0; i < cells.length; i++) {
                        const a = cells[i];
                        const aFoc = isFocused(a.cat);
                        for (let j = i + 1; j < cells.length; j++) {
                            const b = cells[j];
                            const dx = a.x - b.x, dy = a.y - b.y;
                            const d2 = dx * dx + dy * dy;
                            if (d2 < maxLink * maxLink) {
                                const d = Math.sqrt(d2);
                                ctx.globalAlpha = (1 - d / maxLink) * (aFoc || isFocused(b.cat) ? 0.36 : 0.12);
                                ctx.strokeStyle = CATEGORIES[a.cat].color;
                                ctx.lineWidth = 1.2;
                                ctx.beginPath();
                                ctx.moveTo(a.x, a.y);
                                ctx.lineTo(b.x, b.y);
                                ctx.stroke();
                            }
                        }
                    }

                    /* Capture tethers -> Big Bang collision */
                    for (let i = tethers.length - 1; i >= 0; i--) {
                        const tr = tethers[i];
                        const ia = cells.indexOf(tr.a), ib = cells.indexOf(tr.b);
                        if (ia === -1 || ib === -1) { tethers.splice(i, 1); continue; }
                        tr.progress += 0.016;
                        const mx = (tr.a.x + tr.b.x) / 2, my = (tr.a.y + tr.b.y) / 2;
                        const dx = tr.b.x - tr.a.x, dy = tr.b.y - tr.a.y;
                        const dist = Math.hypot(dx, dy) || 1;
                        const pull = 0.065 + tr.progress * 0.085;
                        tr.a.x += (mx - tr.a.x) * pull - (dy / dist) * 1.2;
                        tr.a.y += (my - tr.a.y) * pull + (dx / dist) * 1.2;
                        tr.b.x += (mx - tr.b.x) * pull + (dy / dist) * 1.2;
                        tr.b.y += (my - tr.b.y) * pull - (dx / dist) * 1.2;

                        const jx = mx + (Math.random() - 0.5) * 12;
                        const jy = my + (Math.random() - 0.5) * 12;
                        ctx.globalAlpha = 0.92;
                        ctx.strokeStyle = '#ffffff';
                        ctx.lineWidth = 1.8 + tr.progress * 1.8;
                        ctx.beginPath();
                        ctx.moveTo(tr.a.x, tr.a.y);
                        ctx.quadraticCurveTo(jx, jy, tr.b.x, tr.b.y);
                        ctx.stroke();

                        if (dist < 18 || tr.progress >= 1.0) {
                            const words = CATEGORIES[tr.a.cat].words;
                            spawnBigBang(mx, my, CATEGORIES[tr.a.cat].color, CATEGORIES[tr.b.cat].color, words[Math.floor(Math.random() * words.length)]);
                            cells.splice(Math.max(ia, ib), 1);
                            cells.splice(Math.min(ia, ib), 1);
                            cells.push(createCell(tr.a.cat));
                            cells.push(createCell(tr.b.cat));
                            tethers.splice(i, 1);
                        }
                    }

                    /* Draw categorized cells */
                    for (let i = 0; i < cells.length; i++) {
                        const c = cells[i];
                        const cfg = CATEGORIES[c.cat];
                        const rad = c.r * (1 + Math.sin(t * 2.2 + c.phase) * 0.1 + (c.captured ? 0.3 : 0));
                        ctx.globalAlpha = isFocused(c.cat) ? 0.94 : 0.34;
                        const hr = rad * 2.8;
                        ctx.drawImage(c.captured ? haloSprites.white : haloSprites[c.cat], c.x - hr, c.y - hr, hr * 2, hr * 2);

                        ctx.fillStyle = '#0c1535';
                        ctx.strokeStyle = c.captured ? '#ffffff' : cfg.color;
                        ctx.lineWidth = 1.8;
                        ctx.beginPath();
                        if (cfg.shape === 'hex') {
                            for (let s = 0; s < 6; s++) {
                                const sa = (Math.PI * 2 * s) / 6 + c.angle;
                                if (s === 0) ctx.moveTo(c.x + Math.cos(sa) * rad, c.y + Math.sin(sa) * rad);
                                else ctx.lineTo(c.x + Math.cos(sa) * rad, c.y + Math.sin(sa) * rad);
                            }
                            ctx.closePath();
                        } else if (cfg.shape === 'star') {
                            for (let s = 0; s < 8; s++) {
                                const sa = (Math.PI * 2 * s) / 8 + c.angle;
                                const sr = s % 2 === 0 ? rad * 1.25 : rad * 0.55;
                                if (s === 0) ctx.moveTo(c.x + Math.cos(sa) * sr, c.y + Math.sin(sa) * sr);
                                else ctx.lineTo(c.x + Math.cos(sa) * sr, c.y + Math.sin(sa) * sr);
                            }
                            ctx.closePath();
                        } else {
                            ctx.arc(c.x, c.y, rad, 0, Math.PI * 2);
                        }
                        ctx.fill();
                        ctx.stroke();

                        ctx.fillStyle = cfg.hot;
                        ctx.beginPath();
                        ctx.arc(c.x, c.y, Math.max(2, rad * 0.4), 0, Math.PI * 2);
                        ctx.fill();
                    }

                    /* Big Bang shockwaves */
                    for (let i = bigBangs.length - 1; i >= 0; i--) {
                        const bb = bigBangs[i];
                        bb.r += (bb.maxR - bb.r) * 0.085 + 2.4;
                        bb.alpha -= 0.022;
                        if (bb.alpha <= 0) { bigBangs.splice(i, 1); continue; }
                        ctx.globalAlpha = bb.alpha;
                        ctx.strokeStyle = bb.c2;
                        ctx.lineWidth = 3 * bb.alpha;
                        ctx.beginPath();
                        ctx.arc(bb.x, bb.y, bb.r, 0, Math.PI * 2);
                        ctx.stroke();
                    }

                    /* Comet sparks */
                    ctx.lineCap = 'round';
                    for (let i = sparks.length - 1; i >= 0; i--) {
                        const sp = sparks[i];
                        sp.px = sp.x; sp.py = sp.y;
                        sp.x += sp.vx; sp.y += sp.vy;
                        sp.vx *= 0.955; sp.vy *= 0.955;
                        sp.life -= sp.decay;
                        if (sp.life <= 0) { sparks.splice(i, 1); continue; }
                        ctx.globalAlpha = Math.max(0, sp.life);
                        ctx.strokeStyle = sp.color;
                        ctx.lineWidth = sp.size * sp.life + 0.8;
                        ctx.beginPath();
                        ctx.moveTo(sp.px, sp.py);
                        ctx.lineTo(sp.x, sp.y);
                        ctx.stroke();
                    }

                    /* Floating callout labels */
                    if (floatLabels.length) {
                        ctx.font = '800 12px system-ui, sans-serif';
                        ctx.textAlign = 'center';
                        ctx.strokeStyle = 'rgba(5,8,23,0.88)';
                        ctx.lineWidth = 3;
                        for (let i = floatLabels.length - 1; i >= 0; i--) {
                            const fl = floatLabels[i];
                            fl.y -= 0.75;
                            fl.alpha -= 0.017;
                            if (fl.alpha <= 0) { floatLabels.splice(i, 1); continue; }
                            ctx.globalAlpha = fl.alpha;
                            ctx.strokeText(fl.text, fl.x, fl.y);
                            ctx.fillStyle = '#fef3c7';
                            ctx.fillText(fl.text, fl.x, fl.y);
                        }
                    }

                    /* Click ripples */
                    for (let i = ripples.length - 1; i >= 0; i--) {
                        const rp = ripples[i];
                        rp.r += 4;
                        rp.alpha -= 0.03;
                        if (rp.alpha <= 0) { ripples.splice(i, 1); continue; }
                        ctx.globalAlpha = rp.alpha;
                        ctx.strokeStyle = rp.color;
                        ctx.lineWidth = 2;
                        ctx.beginPath();
                        ctx.arc(rp.x, rp.y, rp.r, 0, Math.PI * 2);
                        ctx.stroke();
                    }

                    ctx.globalAlpha = 1;
                }

                window.addEventListener('resize', resize);
                neuralCtrl = {
                    setCategory: function (cat) { activeCategory = cat || 'all'; },
                    triggerBurst: function (x, y, cat) {
                        const col = (CATEGORIES[cat] || CATEGORIES.logic).color;
                        ripples.push({ x: x, y: y, r: 8, alpha: 0.9, color: col });
                    },
                    triggerBigBangAt: function (x, y, cat) {
                        const cfg = CATEGORIES[cat] || CATEGORIES.explorer;
                        spawnBigBang(x, y, cfg.color, '#2dd4bf', cfg.words[Math.floor(Math.random() * cfg.words.length)]);
                    }
                };

                resize();
                setTimeout(() => spawnBigBang(w * 0.72, h * 0.24, '#818cf8', '#2dd4bf', '⚡ SYNAPSE!'), 650);
                requestAnimationFrame(frame);
            }

            /* =========================================================
               11. EVENT BINDING & SAFE STARTUP
               ========================================================= */
            function bindEvents() {
                document.getElementById('btn-brand-home').addEventListener('click', () => { playPopSound(false); switchView('welcome'); });
                document.getElementById('btn-hdr-music').addEventListener('click', () => toggleMusic());
                document.getElementById('btn-music-main').addEventListener('click', () => toggleMusic());
                document.getElementById('btn-hdr-sfx').addEventListener('click', () => {
                    sfxOn = !sfxOn;
                    document.getElementById('btn-hdr-sfx').classList.toggle('is-active', sfxOn);
                    document.getElementById('hdr-sfx-text').textContent = sfxOn ? 'Pop SFX On' : 'Pop SFX Off';
                    if (sfxOn) playPopSound(true);
                });
                document.getElementById('btn-hdr-lab').addEventListener('click', () => { playPopSound(false); switchView('dashboard'); });

                document.getElementById('style-kalimba').addEventListener('click', () => selectMusicStyle('kalimba'));
                document.getElementById('style-musicbox').addEventListener('click', () => selectMusicStyle('musicbox'));
                document.getElementById('style-cinematic').addEventListener('click', () => selectMusicStyle('cinematic'));

                document.getElementById('btn-load-track').addEventListener('click', () => document.getElementById('input-custom-track').click());
                document.getElementById('input-custom-track').addEventListener('change', (e) => {
                    const file = e.target.files && e.target.files[0];
                    if (!file) return;
                    if (customObjectUrl) { try { URL.revokeObjectURL(customObjectUrl); } catch (err) {} }
                    customObjectUrl = URL.createObjectURL(file);
                    setupCustomAudio(customObjectUrl, file.name, true);
                    showToast('🎧 Playing your track on loop!');
                });

                document.getElementById('volume-slider').addEventListener('input', (e) => {
                    musicVolume = Number(e.target.value) / 100;
                    document.getElementById('volume-pct').textContent = e.target.value + '%';
                    if (masterGain && audioCtx) masterGain.gain.setTargetAtTime(musicVolume * 0.55, audioCtx.currentTime, 0.04);
                    if (customAudioEl) customAudioEl.volume = musicVolume;
                });

                document.getElementById('btn-start-quiz').addEventListener('click', (e) => {
                    playPopSound(true);
                    spawnEmojiBurst(e.clientX || window.innerWidth / 2, e.clientY || window.innerHeight / 2, ['🚀', '🧠', '✨']);
                    neuralCtrl.triggerBigBangAt(window.innerWidth * 0.5, window.innerHeight * 0.3, 'logic');
                    switchView('survey');
                    goToStep(0);
                });
                document.getElementById('btn-open-lab').addEventListener('click', () => { playPopSound(false); switchView('dashboard'); });

                document.getElementById('input-age').addEventListener('input', (e) => {
                    userAge = e.target.value.trim();
                    const n = Number(userAge);
                    const ok = userAge !== '' && Number.isFinite(n) && n >= 12 && n <= 30;
                    document.getElementById('card-age').classList.toggle('is-answered', ok);
                    document.getElementById('badge-age').textContent = ok ? '✓ Age ' + n + ' (' + getAgeBracket(n) + ')' : '12–30 only';
                    updateSurveyProgress();
                });

                for (let i = 0; i < 4; i++) {
                    document.getElementById('step-jump-' + i).addEventListener('click', () => { playPopSound(false); goToStep(i); });
                }

                document.getElementById('btn-prev-step').addEventListener('click', () => {
                    playPopSound(false);
                    if (currentStep === 0) switchView('welcome');
                    else goToStep(currentStep - 1);
                });
                document.getElementById('btn-next-step').addEventListener('click', () => {
                    if (!validateStep(currentStep)) return;
                    playPopSound(true);
                    goToStep(currentStep + 1);
                });
                document.getElementById('btn-submit-quiz').addEventListener('click', () => submitSurvey());

                document.getElementById('btn-retry-sync').addEventListener('click', () => {
                    if (latestResult) syncResultToSheetMonkey(latestResult);
                });

                document.getElementById('btn-retake-quiz').addEventListener('click', () => {
                    answers = {};
                    userAge = '';
                    userStage = '';
                    document.getElementById('input-age').value = '';
                    document.getElementById('card-age').classList.remove('is-answered');
                    document.getElementById('badge-age').textContent = 'Required';
                    document.getElementById('card-stage').classList.remove('is-answered');
                    document.getElementById('badge-stage').textContent = 'Pick 1';
                    renderStageButtons();
                    renderLikertList('questions-logic', LOGIC_QUESTIONS, 'logic');
                    renderLikertList('questions-social', SOCIAL_QUESTIONS, 'social');
                    renderLikertList('questions-bonus', BONUS_QUESTIONS, 'explorer');
                    playPopSound(false);
                    switchView('survey');
                    goToStep(0);
                });
                document.getElementById('btn-res-lab').addEventListener('click', () => { playPopSound(false); switchView('dashboard'); });

                document.getElementById('btn-dash-back').addEventListener('click', () => { playPopSound(false); switchView('welcome'); });
                document.getElementById('btn-dash-demo').addEventListener('click', () => {
                    includeDemo = !includeDemo;
                    playPopSound(false);
                    renderDashboard();
                });
                document.getElementById('btn-dash-export').addEventListener('click', () => exportRealCSV());

                ['All', '12-15', '16-18', '19-22', '23-30'].forEach((b) => {
                    document.getElementById('filter-' + b).addEventListener('click', () => {
                        activeBracketFilter = b;
                        playPopSound(false);
                        renderDashboard();
                    });
                });
            }

            function bootApp() {
                try {
                    renderStageButtons();
                    renderLikertList('questions-logic', LOGIC_QUESTIONS, 'logic');
                    renderLikertList('questions-social', SOCIAL_QUESTIONS, 'social');
                    renderLikertList('questions-bonus', BONUS_QUESTIONS, 'explorer');
                    bindEvents();
                    syncMusicUI();
                    updateSurveyProgress();
                    initNeuralBackground();
                    probeLocalTrack();
                } catch (err) {
                    console.error('Boot error:', err);
                }
            }

            if (document.readyState === 'loading') {
                window.addEventListener('DOMContentLoaded', bootApp);
            } else {
                bootApp();
            }
        })();
    </script>
</body>
</html>
```