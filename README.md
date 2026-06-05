<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ニュース動画制作ツール ── 音合わせをAIに任せる仕組み</title>
  <meta name="description" content="毎月5本のニュース解説動画を作るための社内ツール。最大のボトルネック「音合わせ」をAIで自動化する仕組みを、画面・課題・工夫・苦戦の4視点で解説します。" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;900&family=Noto+Sans+JP:wght@400;700;900&display=swap" rel="stylesheet">
  <script src="https://unpkg.com/lucide@latest"></script>
  <style>
    /* ─── Light warm design system ─────────────────────────── */
    :root {
      --bg:         #F4F4EE;
      --surface:    #EEEEE7;
      --card:       #FFFFFF;
      --card-2:     #F8F8F3;
      --border:     #E4E4DB;
      --border-2:   #CECEC4;
      --text:       #1A1A2C;
      --text-2:     #52526A;
      --text-3:     #9898AA;
      --blue:       #2563EB;  --blue-d:    #1D4ED8;
      --blue-dim:   rgba(37,99,235,0.09);
      --blue-glow:  rgba(37,99,235,0.18);
      --violet:     #7C3AED;  --violet-d:  #6D28D9;
      --violet-dim: rgba(124,58,237,0.09);
      --green:      #059669;  --green-d:   #047857;
      --green-dim:  rgba(5,150,105,0.09);
      --green-glow: rgba(5,150,105,0.18);
      --red:        #DC2626;  --red-d:     #B91C1C;
      --red-dim:    rgba(220,38,38,0.09);
      --amber:      #D97706;  --amber-d:   #B45309;
      --amber-dim:  rgba(217,119,6,0.10);
      --r: 14px;  --r-lg: 20px;  --r-xl: 28px;
    }
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: 'Noto Sans JP', 'Hiragino Kaku Gothic ProN', Meiryo, sans-serif;
      background: var(--bg); color: var(--text);
      line-height: 1.75; -webkit-font-smoothing: antialiased; overflow-x: hidden;
    }
    /* very subtle dot-grid on warm background */
    body::before {
      content: ''; position: fixed; inset: 0;
      background-image: radial-gradient(circle, rgba(0,0,0,0.045) 1px, transparent 1px);
      background-size: 28px 28px; pointer-events: none; z-index: 0;
    }
    .wrap { position: relative; z-index: 1; max-width: 1040px; margin: 0 auto; padding: 0 28px; }
    .section { padding: 96px 0 0; }
    .reveal { opacity: 0; transform: translateY(22px); transition: opacity 0.6s ease, transform 0.6s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }
    .d1 { transition-delay: 0.08s; } .d2 { transition-delay: 0.16s; }
    .d3 { transition-delay: 0.24s; } .d4 { transition-delay: 0.32s; }

    /* ── Section header: icon badge + number + title ── */
    .s-head { display: flex; align-items: center; gap: 16px; margin-bottom: 18px; }
    .s-badge {
      width: 52px; height: 52px; border-radius: 15px; flex-shrink: 0;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
    }
    .sb-violet { background: #EDE9FE; color: #7C3AED; }
    .sb-red    { background: #FEE2E2; color: #DC2626; }
    .sb-blue   { background: #DBEAFE; color: #2563EB; }
    .sb-amber  { background: #FEF3C7; color: #D97706; }
    .s-number { font-family: 'Inter', sans-serif; font-size: 11px; font-weight: 800; letter-spacing: 0.12em; text-transform: uppercase; color: var(--text-3); margin-bottom: 3px; }
    .s-title  { font-size: clamp(1.6rem, 4vw, 2.2rem); font-weight: 900; line-height: 1.22; letter-spacing: -0.025em; color: var(--text); }
    .s-lead   { font-size: 0.975rem; color: var(--text-2); max-width: 640px; line-height: 1.9; margin-bottom: 36px; }
    .term     { font-weight: 700; color: var(--text); }

    /* ─────────── HERO ─────────── */
    .hero {
      min-height: 100vh; display: flex; flex-direction: column;
      justify-content: center; padding: 88px 0 68px; position: relative; overflow: hidden;
    }
    .hero::after {
      content: ''; position: absolute; top: 30%; left: 0; width: 640px; height: 480px;
      background: radial-gradient(ellipse, rgba(37,99,235,0.055) 0%, transparent 65%);
      pointer-events: none; z-index: 0;
    }
    .hero-badge {
      position: relative; z-index: 1;
      display: inline-flex; align-items: center; gap: 7px; font-size: 12px; font-weight: 700;
      color: var(--blue); background: #DBEAFE; border: 1px solid #BFDBFE;
      border-radius: 999px; padding: 6px 15px; margin-bottom: 28px; letter-spacing: 0.05em;
    }
    .hero-title {
      position: relative; z-index: 1;
      font-size: clamp(2.1rem, 5.5vw, 3.4rem); font-weight: 900;
      line-height: 1.18; letter-spacing: -0.03em; margin-bottom: 26px; color: var(--text);
    }
    .hero-title .c-red  { color: var(--red); }
    .hero-title .c-blue { color: var(--blue); }
    .hero-desc {
      position: relative; z-index: 1;
      font-size: 1.05rem; color: var(--text-2); max-width: 620px; line-height: 1.9; margin-bottom: 52px;
    }
    .hero-desc strong { color: var(--text); font-weight: 700; }

    /* core flow diagram */
    .core-flow {
      position: relative; z-index: 1;
      display: grid; grid-template-columns: 1.1fr 68px 1fr 68px 1.1fr;
      align-items: center; gap: 0; margin-bottom: 48px;
    }
    .cf-inputs { display: flex; flex-direction: column; gap: 12px; }
    .cf-box {
      display: flex; align-items: center; gap: 13px;
      background: var(--card); border: 1px solid var(--border-2);
      border-radius: var(--r); padding: 15px 17px;
      box-shadow: 0 1px 4px rgba(0,0,0,0.07), 0 3px 10px rgba(0,0,0,0.04);
    }
    .cf-icon { width: 38px; height: 38px; border-radius: 10px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
    .cf-icon.v { background: #F5F3FF; color: #7C3AED; }
    .cf-icon.a { background: #FEF3C7; color: #D97706; }
    .cf-lbl { font-weight: 700; font-size: 0.875rem; color: var(--text); }
    .cf-sub { font-size: 0.7rem; color: var(--text-3); }
    .cf-arrow { display: flex; align-items: center; justify-content: center; }
    .cf-arrow-line {
      width: 100%; height: 2px;
      background: linear-gradient(90deg, transparent, rgba(37,99,235,0.30), transparent);
      position: relative; overflow: visible;
    }
    .cf-dot {
      position: absolute; width: 7px; height: 7px; border-radius: 50%;
      background: var(--blue); top: -2.5px; left: 0;
      animation: dot-flow 2.4s ease-in-out infinite;
      box-shadow: 0 0 6px rgba(37,99,235,0.55);
    }
    .cf-dot.d2 { animation-delay: 0.9s; opacity: 0.5; }
    @keyframes dot-flow {
      0%   { left: -7px; opacity: 0; }  8%  { opacity: 1; }
      92%  { opacity: 1; }  100% { left: calc(100% + 7px); opacity: 0; }
    }
    .cf-arrowhead { position: absolute; right: -6px; top: -6px; color: var(--blue); opacity: 0.45; }
    /* AI box stays dark — intentional contrast focal point */
    .cf-ai {
      background: linear-gradient(155deg, #1E3A6E 0%, #0F2044 100%);
      border: 1px solid rgba(79,158,255,0.38); border-radius: var(--r-lg);
      padding: 26px 20px; text-align: center;
      box-shadow: 0 8px 32px rgba(37,99,235,0.22), 0 0 0 1px rgba(79,158,255,0.08);
    }
    .cf-ai-icon {
      width: 50px; height: 50px; border-radius: 14px;
      background: linear-gradient(135deg, #4F9EFF, #2563EB);
      display: flex; align-items: center; justify-content: center;
      margin: 0 auto 12px; color: #fff; box-shadow: 0 6px 18px rgba(37,99,235,0.42);
    }
    .cf-ai-lbl { font-weight: 900; font-size: 1rem; color: #EDF2FF; margin-bottom: 6px; }
    .cf-ai-sub { font-size: 0.72rem; color: #9BAEC8; line-height: 1.6; }
    /* Output box — light green */
    .cf-out {
      background: #F0FDF4; border: 1px solid #A7F3D0;
      border-radius: var(--r-lg); padding: 26px 20px; text-align: center;
      box-shadow: 0 2px 12px rgba(5,150,105,0.10);
    }
    .cf-out-icon {
      width: 50px; height: 50px; border-radius: 14px;
      background: linear-gradient(135deg, #10B981, #047857);
      display: flex; align-items: center; justify-content: center;
      margin: 0 auto 12px; color: #fff;
    }
    .cf-out-lbl { font-weight: 900; font-size: 1rem; color: var(--green); margin-bottom: 6px; }
    .cf-out-sub { font-size: 0.72rem; color: #065F46; line-height: 1.6; }
    /* pills */
    .hero-pills { position: relative; z-index: 1; display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
    .hero-pill-lbl { font-size: 0.75rem; color: var(--text-3); font-weight: 600; }
    .pill {
      display: inline-flex; align-items: center; gap: 6px;
      font-size: 0.78rem; font-weight: 600; color: var(--text-2);
      background: var(--card); border: 1px solid var(--border-2);
      border-radius: 999px; padding: 7px 14px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.06);
    }

    /* ─────────────── SECTION 1 — SCREEN ──────────────── */
    .browser-scroll { overflow-x: auto; }
    .browser {
      min-width: 700px; background: #fff; border-radius: 16px; overflow: hidden;
      box-shadow: 0 2px 6px rgba(0,0,0,0.05), 0 12px 40px rgba(0,0,0,0.11), 0 0 0 1px rgba(0,0,0,0.06);
    }
    .browser-bar {
      background: #E5E7EB; padding: 11px 18px;
      display: flex; align-items: center; gap: 12px; border-bottom: 1px solid #CDD0D8;
    }
    .b-dots { display: flex; gap: 7px; }
    .b-dots span { width: 12px; height: 12px; border-radius: 50%; }
    .bd-r { background: #FF5F57; } .bd-y { background: #FFBD2E; } .bd-g { background: #28C840; }
    .b-url {
      max-width: 380px; flex: 1; background: #F9FAFB; border: 1px solid #D1D5DB;
      border-radius: 8px; padding: 5px 13px; font-size: 12px; color: #6B7280;
      font-family: 'Inter', sans-serif; display: flex; align-items: center; gap: 6px;
    }
    .browser-body { display: flex; color: #1E293B; }
    .pane-l { width: 230px; flex-shrink: 0; background: #F8FAFC; border-right: 1px solid #E2E8F0; padding: 16px 14px; }
    .pane-h { display: flex; align-items: center; gap: 7px; font-size: 11px; font-weight: 700; color: #64748B; margin-bottom: 14px; letter-spacing: 0.05em; text-transform: uppercase; }
    .proj-card { background: #fff; border: 1px solid #E2E8F0; border-radius: 11px; padding: 11px 12px; margin-bottom: 8px; }
    .proj-card.sel { border-color: #3B82F6; box-shadow: 0 0 0 3px rgba(59,130,246,0.10); }
    .proj-title { font-size: 12.5px; font-weight: 700; line-height: 1.4; margin-bottom: 8px; color: #1E293B; }
    .proj-card.dim .proj-title { color: #94A3B8; }
    .proj-foot { display: flex; justify-content: space-between; align-items: center; }
    .badge { font-size: 10px; font-weight: 700; padding: 2px 8px; border-radius: 999px; }
    .b-act  { background: #EFF6FF; color: #2563EB; }
    .b-done { background: #F0FDF4; color: #16A34A; }
    .b-pend { background: #F1F5F9; color: #64748B; }
    .proj-date { font-size: 10.5px; color: #94A3B8; }
    .new-proj-btn {
      width: 100%; margin-top: 10px; padding: 9px; border: 1.5px dashed #CBD5E1;
      border-radius: 10px; background: transparent; color: #3B82F6;
      font-size: 12px; font-weight: 700; display: flex; align-items: center; justify-content: center; gap: 5px;
      cursor: pointer; font-family: inherit;
    }
    .pane-c { flex: 1; background: #fff; padding: 16px 18px; border-right: 1px solid #E2E8F0; }
    .tabs { display: flex; gap: 4px; margin-bottom: 20px; flex-wrap: wrap; }
    .tab { font-size: 11.5px; font-weight: 700; padding: 6px 12px; border-radius: 8px; color: #64748B; background: #F1F5F9; cursor: pointer; font-family: inherit; border: none; }
    .tab.on { background: #2563EB; color: #fff; }
    .upload-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; margin-bottom: 16px; }
    .upload-z { border: 2px dashed #CBD5E1; border-radius: 13px; padding: 26px 12px; text-align: center; }
    .uz-icon { width: 42px; height: 42px; border-radius: 12px; display: flex; align-items: center; justify-content: center; margin: 0 auto 10px; }
    .uz-icon.vi { background: #F5F3FF; color: #7C3AED; }
    .uz-icon.am { background: #FEF3C7; color: #D97706; }
    .uz-lbl { font-size: 12.5px; font-weight: 700; color: #334155; }
    .uz-sub { font-size: 10.5px; color: #94A3B8; }
    .ai-run-btn {
      width: 100%; padding: 13px; border: none; border-radius: 11px;
      background: linear-gradient(135deg, #2563EB 0%, #1D4ED8 100%);
      color: #fff; font-size: 13.5px; font-weight: 700; cursor: pointer;
      display: flex; align-items: center; justify-content: center; gap: 8px;
      font-family: inherit; box-shadow: 0 5px 16px rgba(37,99,235,0.32);
    }
    .pane-r { width: 220px; flex-shrink: 0; background: #F8FAFC; padding: 16px 14px; }
    .timing-box { background: #fff; border: 1px solid #E2E8F0; border-radius: 11px; padding: 13px 12px; margin-bottom: 10px; }
    .timing-ttl { font-size: 11px; font-weight: 700; color: #475569; display: flex; align-items: center; gap: 5px; margin-bottom: 11px; }
    .audio-row { display: flex; align-items: center; gap: 9px; margin-bottom: 12px; }
    .play-btn { width: 26px; height: 26px; border-radius: 50%; background: #EFF6FF; color: #2563EB; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
    .prog-bar { flex: 1; height: 4px; background: #E2E8F0; border-radius: 99px; position: relative; overflow: hidden; }
    .prog-fill { position: absolute; left: 0; top: 0; height: 100%; width: 38%; background: #2563EB; border-radius: 99px; }
    .audio-t { font-size: 10px; color: #94A3B8; font-family: 'Inter', sans-serif; white-space: nowrap; }
    .timing-row { display: flex; justify-content: space-between; align-items: center; padding: 5px 0; font-size: 11.5px; border-bottom: 1px solid #F1F5F9; }
    .timing-row:last-child { border-bottom: none; }
    .t-name { color: #64748B; } .t-time { font-family: 'Inter', sans-serif; font-weight: 600; color: #334155; font-size: 11px; }
    .make-btn {
      width: 100%; padding: 11px; border: none; border-radius: 10px;
      background: linear-gradient(135deg, #059669 0%, #047857 100%);
      color: #fff; font-size: 12.5px; font-weight: 700; cursor: pointer;
      display: flex; align-items: center; justify-content: center; gap: 7px;
      margin-bottom: 10px; font-family: inherit; box-shadow: 0 4px 14px rgba(5,150,105,0.28);
    }
    .out-mini-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }
    .out-mini { background: #fff; border: 1px solid #E2E8F0; border-radius: 10px; padding: 13px 8px; text-align: center; }
    .out-mini-lbl { font-size: 10.5px; font-weight: 700; color: #475569; margin-top: 6px; }
    .screen-note { text-align: center; font-size: 12.5px; color: var(--text-3); margin-top: 12px; }

    /* ─────────────── SECTION 2 — PROBLEMS ────────────── */
    .workflow-card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: var(--r-xl); padding: 26px 26px 22px; margin-bottom: 24px;
      box-shadow: 0 1px 6px rgba(0,0,0,0.05);
    }
    .wf-lbl { font-size: 11.5px; font-weight: 700; color: var(--text-3); letter-spacing: 0.06em; text-transform: uppercase; display: flex; align-items: center; gap: 7px; margin-bottom: 18px; }
    .wf-steps { display: flex; flex-wrap: wrap; align-items: center; gap: 8px; }
    .step { font-size: 13px; font-weight: 700; padding: 7px 13px; border-radius: 10px; background: var(--card-2); color: var(--text-2); border: 1px solid var(--border); }
    .step.hot { background: #FEF2F2; color: var(--red); border-color: #FECACA; animation: pulse-hot 2.2s ease-in-out infinite; }
    @keyframes pulse-hot {
      0%,100% { box-shadow: 0 0 0 0 rgba(220,38,38,0.18); }
      50%      { box-shadow: 0 0 0 7px rgba(220,38,38,0.00); }
    }
    .step-sep { color: var(--text-3); font-size: 16px; }
    .hot-note { margin-top: 16px; font-size: 13px; font-weight: 700; color: var(--red); display: flex; align-items: center; gap: 8px; }
    .prob-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 24px; }
    .prob-card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: var(--r-lg); padding: 24px 22px;
      box-shadow: 0 1px 6px rgba(0,0,0,0.05);
    }
    .prob-icon { width: 44px; height: 44px; border-radius: 13px; background: #FEE2E2; color: var(--red); display: flex; align-items: center; justify-content: center; margin-bottom: 15px; }
    .prob-card h3 { font-size: 1rem; font-weight: 700; margin-bottom: 10px; color: var(--text); }
    .prob-card p  { font-size: 0.875rem; color: var(--text-2); line-height: 1.85; }
    /* Before / After */
    .ba {
      display: grid; grid-template-columns: 1fr 72px 1fr;
      border-radius: var(--r-xl); overflow: hidden; border: 1px solid var(--border);
      box-shadow: 0 2px 10px rgba(0,0,0,0.06);
    }
    .ba-l, .ba-r { padding: 30px 26px; }
    .ba-l {
      background: #FEF2F2;
      background-image: repeating-linear-gradient(-45deg, transparent, transparent 10px, rgba(220,38,38,0.03) 10px, rgba(220,38,38,0.03) 11px);
      border-right: 1px solid #FECACA;
    }
    .ba-r {
      background: #F0FDF4;
      background-image: repeating-linear-gradient(45deg, transparent, transparent 10px, rgba(5,150,105,0.04) 10px, rgba(5,150,105,0.04) 11px);
    }
    .ba-tag { display: flex; align-items: center; gap: 8px; font-size: 10.5px; font-weight: 800; letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 12px; }
    .ba-tag.bef { color: var(--red); }
    .ba-tag.aft { color: var(--green); }
    .ba-main { font-size: 1rem; font-weight: 700; line-height: 1.5; margin-bottom: 10px; color: var(--text); }
    .ba-sub  { font-size: 0.83rem; color: var(--text-2); line-height: 1.82; }
    .ba-mid { display: flex; align-items: center; justify-content: center; background: #F4F4EE; border-left: 1px solid #DDD8CC; border-right: 1px solid #DDD8CC; }
    .ba-circle { width: 44px; height: 44px; border-radius: 50%; background: linear-gradient(135deg, #2563EB, #1D4ED8); display: flex; align-items: center; justify-content: center; color: #fff; box-shadow: 0 4px 16px rgba(37,99,235,0.28); }

    /* ─────────────── SECTION 3 — CRAFTSMANSHIP ───────── */
    .feat-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; }
    .feat-card {
      background: var(--card); border: 1px solid var(--border);
      border-radius: var(--r-lg); padding: 26px 22px;
      box-shadow: 0 1px 6px rgba(0,0,0,0.05);
      transition: border-color 0.2s, box-shadow 0.2s, transform 0.2s;
    }
    .feat-card:hover { border-color: var(--border-2); box-shadow: 0 4px 20px rgba(0,0,0,0.10); transform: translateY(-2px); }
    .feat-icon { width: 48px; height: 48px; border-radius: 14px; display: flex; align-items: center; justify-content: center; margin-bottom: 18px; }
    .fi-b { background: #DBEAFE; color: #2563EB; }
    .fi-a { background: #FEF3C7; color: #D97706; }
    .fi-v { background: #EDE9FE; color: #7C3AED; }
    .fi-g { background: #D1FAE5; color: #059669; }
    .feat-card h3 { font-size: 1.05rem; font-weight: 700; margin-bottom: 10px; color: var(--text); }
    .feat-card p  { font-size: 0.875rem; color: var(--text-2); line-height: 1.88; }
    .flow-pills { display: flex; flex-wrap: wrap; align-items: center; gap: 6px; margin-top: 16px; }
    .fp { font-size: 11px; font-weight: 700; padding: 5px 11px; border-radius: 8px; background: var(--card-2); border: 1px solid var(--border-2); color: var(--text-2); }
    .fp.final { background: #D1FAE5; border-color: #6EE7B7; color: #059669; }
    .fp-arrow { color: var(--text-3); font-size: 14px; }
    .pane-vis { display: flex; align-items: center; gap: 18px; margin-top: 16px; }
    .pv-boxes { display: flex; gap: 4px; }
    .pv-b { width: 17px; height: 38px; border-radius: 5px; }
    .pv-b.off { background: #E0E0D6; }
    .pv-b.on  { background: var(--blue); }
    .pv-lbl { font-size: 11px; color: var(--text-3); margin-bottom: 5px; }
    .pipe-tabs { display: flex; flex-wrap: wrap; align-items: center; gap: 5px; margin-top: 16px; }
    .pt { font-size: 11px; font-weight: 700; padding: 5px 11px; border-radius: 8px; background: var(--card-2); border: 1px solid var(--border); color: var(--text-2); }
    .pt.on { background: #DBEAFE; border-color: #93C5FD; color: #2563EB; }
    .pt-sep { color: var(--text-3); font-size: 12px; }
    .green-btn {
      display: inline-flex; align-items: center; gap: 7px;
      background: linear-gradient(135deg, #10B981, #047857);
      color: #fff; border: none; border-radius: 10px;
      padding: 11px 22px; font-size: 13px; font-weight: 700;
      cursor: pointer; font-family: inherit; margin-top: 16px;
      box-shadow: 0 3px 10px rgba(5,150,105,0.25);
    }

    /* ─────────────── SECTION 4 — STRUGGLES ─────────── */
    .str-list { display: flex; flex-direction: column; gap: 18px; }
    .str-item {
      display: grid; grid-template-columns: 1fr 58px 1fr;
      border-radius: var(--r-xl); overflow: hidden;
      border: 1px solid var(--border); box-shadow: 0 2px 10px rgba(0,0,0,0.05);
    }
    .str-prob { padding: 28px 24px; background: #FEF2F2; }
    .str-sol  { padding: 28px 24px; background: #F0FDF4; }
    .str-lbl { display: flex; align-items: center; gap: 7px; font-size: 10.5px; font-weight: 800; letter-spacing: 0.1em; text-transform: uppercase; margin-bottom: 10px; }
    .str-lbl.p { color: var(--red); }
    .str-lbl.s { color: var(--green); }
    .str-ttl { font-size: 0.975rem; font-weight: 700; margin-bottom: 10px; color: var(--text); }
    .str-body { font-size: 0.85rem; color: var(--text-2); line-height: 1.88; }
    .str-mid { display: flex; align-items: center; justify-content: center; background: #F4F4EE; border-left: 1px solid #DDD8CC; border-right: 1px solid #DDD8CC; }
    .str-arrow { width: 36px; height: 36px; border-radius: 50%; background: linear-gradient(135deg, var(--red), #F97316, var(--green)); display: flex; align-items: center; justify-content: center; color: #fff; box-shadow: 0 2px 8px rgba(0,0,0,0.15); }

    /* ─────────────── FOOTER ──────────────────────────── */
    .footer { padding: 80px 0 64px; text-align: center; border-top: 1px solid var(--border); margin-top: 96px; }
    .footer-main { font-size: 1.05rem; font-weight: 700; line-height: 1.8; margin-bottom: 10px; color: var(--text); }
    .footer-sub  { font-size: 0.85rem; color: var(--text-3); }

    /* ─────────────── Responsive ──────────────────────── */
    @media (max-width: 900px) {
      .core-flow { grid-template-columns: 1fr; max-width: 380px; margin: 0 auto 48px; }
      .cf-arrow  { height: 36px; transform: rotate(90deg); }
      .ba { grid-template-columns: 1fr; }
      .ba-l { border-right: none; border-bottom: 1px solid #FECACA; }
      .ba-mid { height: 60px; border-left: none; border-right: none; border-top: 1px solid #DDD8CC; border-bottom: 1px solid #DDD8CC; }
    }
    @media (max-width: 720px) {
      .prob-grid { grid-template-columns: 1fr; }
      .feat-grid { grid-template-columns: 1fr; }
      .str-item  { grid-template-columns: 1fr; }
      .str-mid   { height: 54px; border-left: none; border-right: none; border-top: 1px solid #DDD8CC; border-bottom: 1px solid #DDD8CC; }
    }
  </style>
</head>
<body>

<!-- ═══════════════════ HERO ═══════════════════ -->
<section class="hero">
  <div class="wrap">
    <div class="hero-badge reveal">
      <i data-lucide="wrench" style="width:14px;height:14px;"></i>
      開発ツール
    </div>
    <h1 class="hero-title reveal d1">
      ニュース動画づくりで<br>
      一番面倒な<span class="c-red">「音合わせ」</span>を<br>
      <span class="c-blue">AIに任せる</span>制作ツール
    </h1>
    <p class="hero-desc reveal d2">
      毎月5本のニュース解説動画（YouTube向け）を作るための社内ツールです。
      音声ファイルとスライドをアップロードするだけで、
      <strong>「どのスライドを何秒から映すか」をAIが自動で割り出し</strong>、
      ナレーション付きの動画を1ボタンで書き出します。
    </p>

    <!-- ─── Core flow diagram ─── -->
    <div class="core-flow reveal d3">
      <!-- inputs -->
      <div class="cf-inputs">
        <div class="cf-box">
          <span class="cf-icon v"><i data-lucide="audio-lines" style="width:19px;height:19px;"></i></span>
          <div>
            <div class="cf-lbl">音声ファイル</div>
            <div class="cf-sub">mp3 / wav のナレーション</div>
          </div>
        </div>
        <div class="cf-box">
          <span class="cf-icon a"><i data-lucide="presentation" style="width:19px;height:19px;"></i></span>
          <div>
            <div class="cf-lbl">スライド（PPTX）</div>
            <div class="cf-sub">PowerPoint ファイル</div>
          </div>
        </div>
      </div>

      <!-- arrow 1 -->
      <div class="cf-arrow">
        <div class="cf-arrow-line">
          <div class="cf-dot"></div>
          <div class="cf-dot d2"></div>
          <span class="cf-arrowhead"><i data-lucide="chevron-right" style="width:14px;height:14px;"></i></span>
        </div>
      </div>

      <!-- AI box -->
      <div class="cf-ai">
        <div class="cf-ai-icon">
          <i data-lucide="wand-sparkles" style="width:24px;height:24px;"></i>
        </div>
        <div class="cf-ai-lbl">AI マッチング</div>
        <div class="cf-ai-sub">話した内容とスライドを照合<br>切り替わる秒数を自動算出</div>
      </div>

      <!-- arrow 2 -->
      <div class="cf-arrow">
        <div class="cf-arrow-line">
          <div class="cf-dot"></div>
          <div class="cf-dot d2"></div>
          <span class="cf-arrowhead"><i data-lucide="chevron-right" style="width:14px;height:14px;"></i></span>
        </div>
      </div>

      <!-- output -->
      <div class="cf-out">
        <div class="cf-out-icon">
          <i data-lucide="film" style="width:24px;height:24px;"></i>
        </div>
        <div class="cf-out-lbl">動画（MP4）</div>
        <div class="cf-out-sub">ナレーション付き<br>1ボタンで書き出し</div>
      </div>
    </div>

    <!-- pills -->
    <div class="hero-pills reveal d4">
      <span class="hero-pill-lbl">あなたも見たことがあるはず —</span>
      <span class="pill"><i data-lucide="youtube"       style="width:13px;height:13px;color:var(--red);"></i>ニュース解説動画</span>
      <span class="pill"><i data-lucide="presentation"  style="width:13px;height:13px;color:var(--amber);"></i>スライド解説</span>
      <span class="pill"><i data-lucide="mic"           style="width:13px;height:13px;color:var(--violet);"></i>ナレーション収録</span>
    </div>
  </div>
</section>


<!-- ═════════════ SECTION 1 — SCREEN ════════════ -->
<section class="section">
  <div class="wrap">
    <div class="s-head reveal">
      <div class="s-badge sb-violet"><i data-lucide="monitor" style="width:24px;height:24px;"></i></div>
      <div><div class="s-number">01</div><h2 class="s-title">実際の画面はこう見える</h2></div>
    </div>
    <p class="s-lead reveal d2">
      画面は左から「プロジェクト一覧」「作業エリア（5タブ）」「アウトプット」の3ペイン構成。
      制作の流れが左から右へ流れるように設計されています。
      以下は<span class="term">「音合わせ」タブを選んだ状態</span>の画面です。
    </p>

    <div class="browser-scroll reveal d3">
      <div class="browser">
        <!-- Browser chrome -->
        <div class="browser-bar">
          <div class="b-dots">
            <span class="bd-r"></span><span class="bd-y"></span><span class="bd-g"></span>
          </div>
          <div class="b-url">
            <i data-lucide="lock" style="width:10px;height:10px;"></i>
            news-video-studio.app
          </div>
        </div>

        <!-- 3-pane body -->
        <div class="browser-body">

          <!-- Left: Project list -->
          <div class="pane-l">
            <div class="pane-h">
              <i data-lucide="folder" style="width:12px;height:12px;"></i>プロジェクト一覧
            </div>
            <div class="proj-card sel">
              <div class="proj-title">5月第2週 経済動向</div>
              <div class="proj-foot">
                <span class="badge b-act">作業中</span>
                <span class="proj-date">5/12</span>
              </div>
            </div>
            <div class="proj-card dim">
              <div class="proj-title">5月第1週 国際ニュース</div>
              <div class="proj-foot">
                <span class="badge b-done">完了</span>
                <span class="proj-date">5/5</span>
              </div>
            </div>
            <div class="proj-card dim">
              <div class="proj-title">5月第3週 テック動向</div>
              <div class="proj-foot">
                <span class="badge b-pend">未着手</span>
                <span class="proj-date">5/19</span>
              </div>
            </div>
            <div class="proj-card dim">
              <div class="proj-title">5月第4週 経済指標</div>
              <div class="proj-foot">
                <span class="badge b-pend">未着手</span>
                <span class="proj-date">5/26</span>
              </div>
            </div>
            <button class="new-proj-btn">
              <i data-lucide="plus" style="width:13px;height:13px;"></i>新規作成
            </button>
          </div>

          <!-- Center: Work area -->
          <div class="pane-c">
            <div class="pane-h">
              <i data-lucide="layout-dashboard" style="width:12px;height:12px;"></i>作業エリア
            </div>
            <div class="tabs">
              <button class="tab">Deep Research</button>
              <button class="tab">構成生成</button>
              <button class="tab">土台・編集</button>
              <button class="tab on">音合わせ</button>
              <button class="tab">概要欄</button>
            </div>
            <div class="upload-grid">
              <div class="upload-z">
                <div class="uz-icon am">
                  <i data-lucide="audio-lines" style="width:20px;height:20px;"></i>
                </div>
                <div class="uz-lbl">音声ファイル</div>
                <div class="uz-sub">mp3 / wav</div>
              </div>
              <div class="upload-z">
                <div class="uz-icon vi">
                  <i data-lucide="presentation" style="width:20px;height:20px;"></i>
                </div>
                <div class="uz-lbl">スライド</div>
                <div class="uz-sub">pptx</div>
              </div>
            </div>
            <button class="ai-run-btn">
              <i data-lucide="wand-sparkles" style="width:16px;height:16px;"></i>
              AIマッチングを実行
            </button>
          </div>

          <!-- Right: Output -->
          <div class="pane-r">
            <div class="pane-h">
              <i data-lucide="package" style="width:12px;height:12px;"></i>アウトプット
            </div>
            <div class="timing-box">
              <div class="timing-ttl">
                <i data-lucide="clock" style="width:12px;height:12px;color:#2563EB;"></i>
                タイミング確認
              </div>
              <div class="audio-row">
                <div class="play-btn">
                  <i data-lucide="play" style="width:10px;height:10px;"></i>
                </div>
                <div class="prog-bar"><div class="prog-fill"></div></div>
                <span class="audio-t">1:24 / 3:48</span>
              </div>
              <div class="timing-row"><span class="t-name">スライド 1</span><span class="t-time">0:00</span></div>
              <div class="timing-row"><span class="t-name">スライド 2</span><span class="t-time">0:28</span></div>
              <div class="timing-row"><span class="t-name">スライド 3</span><span class="t-time">1:14</span></div>
              <div class="timing-row"><span class="t-name">スライド 4</span><span class="t-time">2:05</span></div>
            </div>
            <button class="make-btn">
              <i data-lucide="film" style="width:14px;height:14px;"></i>動画を作成
            </button>
            <div class="out-mini-grid">
              <div class="out-mini">
                <i data-lucide="file-text" style="width:18px;height:18px;color:#64748B;"></i>
                <div class="out-mini-lbl">概要欄</div>
              </div>
              <div class="out-mini">
                <i data-lucide="image" style="width:18px;height:18px;color:#64748B;"></i>
                <div class="out-mini-lbl">サムネ案</div>
              </div>
            </div>
          </div>
        </div><!-- /browser-body -->
      </div><!-- /browser -->
    </div>
    <p class="screen-note">※ 実際の画面をもとにしたイメージです。「音合わせ」タブ選択時の状態を示しています。</p>
  </div>
</section>


<!-- ══════════ SECTION 2 — PROBLEMS ════════════ -->
<section class="section">
  <div class="wrap">
    <div class="s-head reveal">
      <div class="s-badge sb-red"><i data-lucide="triangle-alert" style="width:24px;height:24px;"></i></div>
      <div><div class="s-number">02</div><h2 class="s-title">このツールが生まれるまで</h2></div>
    </div>
    <p class="s-lead reveal d2">
      動画制作は全10工程。そのうち最も時間がかかるのが、音声とスライドのタイミングを合わせる
      <span class="term">「音合わせ」</span>（しゃべりに合わせてスライドを切り替える工程）でした。
      ボトルネックになっていた根本的な問題が2つあります。
    </p>

    <!-- Workflow pills -->
    <div class="workflow-card reveal d3">
      <div class="wf-lbl">
        <i data-lucide="workflow" style="width:13px;height:13px;"></i>動画制作の全10工程
      </div>
      <div class="wf-steps">
        <span class="step">①企画</span><span class="step-sep">›</span>
        <span class="step">②調査</span><span class="step-sep">›</span>
        <span class="step">③構成</span><span class="step-sep">›</span>
        <span class="step">④原稿</span><span class="step-sep">›</span>
        <span class="step">⑤スライド</span><span class="step-sep">›</span>
        <span class="step hot">⑥音編集・アニメ</span><span class="step-sep">›</span>
        <span class="step hot">⑦録画</span><span class="step-sep">›</span>
        <span class="step hot">⑧音と動画を合わせる</span><span class="step-sep">›</span>
        <span class="step">⑨書き出し</span><span class="step-sep">›</span>
        <span class="step">⑩公開</span>
      </div>
      <div class="hot-note">
        <i data-lucide="triangle-alert" style="width:15px;height:15px;"></i>
        ⑥〜⑧がボトルネック。手作業で時間が集中的にかかっていた
      </div>
    </div>

    <!-- Problem cards -->
    <div class="prob-grid">
      <div class="prob-card reveal d1">
        <div class="prob-icon"><i data-lucide="file-x" style="width:22px;height:22px;"></i></div>
        <h3>台本がない</h3>
        <p>
          スライドを見ながら感覚で話すスタイルのため、決まった原稿がありません。だから一般的な
          <span class="term">テキストハイライト方式</span>（話す音声と原稿テキストを1語ずつ対応づけて同期させる手法）が使えませんでした。
        </p>
      </div>
      <div class="prob-card reveal d2">
        <div class="prob-icon"><i data-lucide="timer" style="width:22px;height:22px;"></i></div>
        <h3>手作業の同期がつらい</h3>
        <p>
          音声とスライドのタイミングを手作業で合わせる作業は煩雑で、何度も再生しては数秒ずつ調整……
          という繰り返しで、毎回多くの時間を消費していました。
        </p>
      </div>
    </div>

    <!-- Before / After -->
    <div class="ba reveal d3">
      <div class="ba-l">
        <div class="ba-tag bef">
          <i data-lucide="circle-x" style="width:14px;height:14px;"></i>Before
        </div>
        <div class="ba-main">何度も再生して、手でタイミングを微調整</div>
        <div class="ba-sub">
          音声を聞きながら「ここでスライドを切り替える」と逐一設定。
          数ページのスライドでも相当な時間がかかっていた。
        </div>
      </div>
      <div class="ba-mid">
        <div class="ba-circle">
          <i data-lucide="arrow-right" style="width:18px;height:18px;"></i>
        </div>
      </div>
      <div class="ba-r">
        <div class="ba-tag aft">
          <i data-lucide="circle-check" style="width:14px;height:14px;"></i>After
        </div>
        <div class="ba-main">AIがタイミングを自動算出。確認するだけ。</div>
        <div class="ba-sub">
          音声を文字起こしし、スライドの内容と照合して秒数を自動計算。
          右ペインのリストで確認・手直しできる。
        </div>
      </div>
    </div>
  </div>
</section>


<!-- ════════ SECTION 3 — CRAFTSMANSHIP ══════════ -->
<section class="section">
  <div class="wrap">
    <div class="s-head reveal">
      <div class="s-badge sb-blue"><i data-lucide="sparkles" style="width:24px;height:24px;"></i></div>
      <div><div class="s-number">03</div><h2 class="s-title">設計で頭をひねった4つのこと</h2></div>
    </div>
    <p class="s-lead reveal d2">「シンプルに見えるが、中身はちゃんとある」ツールを目指して工夫した点です。</p>

    <div class="feat-grid">
      <!-- 1 -->
      <div class="feat-card reveal d1">
        <div class="feat-icon fi-b"><i data-lucide="wand-sparkles" style="width:23px;height:23px;"></i></div>
        <h3>スマートマッチング</h3>
        <p>
          音声を文字起こしし、各スライドの内容と照合して、切り替わる秒数を自動で割り出します。
          スライドのアニメーションを保ったまま
          <span class="term">タイミング入りPPTX</span>（PowerPointファイル）を出力します。
        </p>
        <div class="flow-pills">
          <span class="fp">文字起こし</span><span class="fp-arrow">›</span>
          <span class="fp">スライドと照合</span><span class="fp-arrow">›</span>
          <span class="fp">秒数を算出</span><span class="fp-arrow">›</span>
          <span class="fp final">タイミング入りPPTX</span>
        </div>
      </div>

      <!-- 2 -->
      <div class="feat-card reveal d2">
        <div class="feat-icon fi-a"><i data-lucide="layout-dashboard" style="width:23px;height:23px;"></i></div>
        <h3>4ペイン → 3ペインに整理</h3>
        <p>
          当初は4ペイン構成でしたが、出力系（タイミング確認・動画作成・概要欄・サムネ案）を
          右の1ペインに集約。重複をなくして画面をシンプルにしました。
        </p>
        <div class="pane-vis">
          <div>
            <div class="pv-lbl">Before（4ペイン）</div>
            <div class="pv-boxes">
              <div class="pv-b off"></div><div class="pv-b off"></div>
              <div class="pv-b off"></div><div class="pv-b off"></div>
            </div>
          </div>
          <i data-lucide="arrow-right" style="width:16px;height:16px;color:var(--text-3);"></i>
          <div>
            <div class="pv-lbl">After（3ペイン）</div>
            <div class="pv-boxes">
              <div class="pv-b on"></div><div class="pv-b on"></div><div class="pv-b on"></div>
            </div>
          </div>
        </div>
      </div>

      <!-- 3 -->
      <div class="feat-card reveal d3">
        <div class="feat-icon fi-v"><i data-lucide="route" style="width:23px;height:23px;"></i></div>
        <h3>タブ＝制作パイプライン</h3>
        <p>
          作業エリアのタブを制作の流れ順に並べ、各工程の出力が次工程の入力に自動で流れる設計にしました。
          タブを左から順に進めるだけで動画が完成します。
        </p>
        <div class="pipe-tabs">
          <span class="pt">Deep Research</span><span class="pt-sep">›</span>
          <span class="pt">構成生成</span><span class="pt-sep">›</span>
          <span class="pt">土台・編集</span><span class="pt-sep">›</span>
          <span class="pt on">音合わせ</span><span class="pt-sep">›</span>
          <span class="pt">概要欄</span>
        </div>
      </div>

      <!-- 4 -->
      <div class="feat-card reveal d4">
        <div class="feat-icon fi-g"><i data-lucide="film" style="width:23px;height:23px;"></i></div>
        <h3>動画は1ボタンでMP4出力</h3>
        <p>
          書き出しの手作業をすべて自動化。ボタン1つで、ナレーション付きの動画ファイル
          <span class="term">MP4</span>（動画の標準的なファイル形式）が完成します。
        </p>
        <button class="green-btn">
          <i data-lucide="film" style="width:15px;height:15px;"></i>
          動画を作成
        </button>
      </div>
    </div>
  </div>
</section>


<!-- ════════ SECTION 4 — STRUGGLES ══════════════ -->
<section class="section">
  <div class="wrap">
    <div class="s-head reveal">
      <div class="s-badge sb-amber"><i data-lucide="hammer" style="width:24px;height:24px;"></i></div>
      <div><div class="s-number">04</div><h2 class="s-title">開発で詰まった3つの壁</h2></div>
    </div>
    <p class="s-lead reveal d2">それぞれ「何が問題で」「どう解決したか」を正直に記録します。</p>

    <div class="str-list">

      <!-- 1 -->
      <div class="str-item reveal d1">
        <div class="str-prob">
          <div class="str-lbl p"><i data-lucide="circle-x" style="width:13px;height:13px;"></i>問題</div>
          <div class="str-ttl">マッチング精度</div>
          <div class="str-body">
            AIの照合がときどき外れて、スライドの切り替わりがズレることがある。
            完全自動では品質が保証できないという根本的な課題があった。
          </div>
        </div>
        <div class="str-mid">
          <div class="str-arrow"><i data-lucide="arrow-right" style="width:16px;height:16px;"></i></div>
        </div>
        <div class="str-sol">
          <div class="str-lbl s"><i data-lucide="circle-check" style="width:13px;height:13px;"></i>解決</div>
          <div class="str-ttl">「人が最後に救う」導線</div>
          <div class="str-body">
            右ペインに「タイミング確認」を設け、ズレを人が1件ずつ手で直せるようにした。
            最後は人の確認で必ず救える設計にすることで、精度が低くても使えるツールになった。
          </div>
        </div>
      </div>

      <!-- 2 -->
      <div class="str-item reveal d2">
        <div class="str-prob">
          <div class="str-lbl p"><i data-lucide="circle-x" style="width:13px;height:13px;"></i>問題</div>
          <div class="str-ttl">Mac特有の動画書き出し</div>
          <div class="str-body">
            <span class="term">AppleScript</span>（Macのアプリを自動操作するプログラム言語）でPowerPointを
            直接書き出そうとすると、ファイルが0バイトになる不具合が発生。
          </div>
        </div>
        <div class="str-mid">
          <div class="str-arrow"><i data-lucide="arrow-right" style="width:16px;height:16px;"></i></div>
        </div>
        <div class="str-sol">
          <div class="str-lbl s"><i data-lucide="circle-check" style="width:13px;height:13px;"></i>解決</div>
          <div class="str-ttl">画面操作を自動化して迂回</div>
          <div class="str-body">
            <span class="term">System Events / UIスクリプティング</span>（画面上のボタンやメニューを
            "人が押すように"自動操作する仕組み）でメニューを操作して回避。
            アクセシビリティ権限が必要で、失敗時は手動書き出しにフォールバック。
          </div>
        </div>
      </div>

      <!-- 3 -->
      <div class="str-item reveal d3">
        <div class="str-prob">
          <div class="str-lbl p"><i data-lucide="circle-x" style="width:13px;height:13px;"></i>問題</div>
          <div class="str-ttl">アニメーションを保った動画化</div>
          <div class="str-body">
            簡易な変換ツールを使うと、スライドのアニメや同期タイミングが崩れてしまう。
            品質を保ちながら動画化する方法が必要だった。
          </div>
        </div>
        <div class="str-mid">
          <div class="str-arrow"><i data-lucide="arrow-right" style="width:16px;height:16px;"></i></div>
        </div>
        <div class="str-sol">
          <div class="str-lbl s"><i data-lucide="circle-check" style="width:13px;height:13px;"></i>解決</div>
          <div class="str-ttl">PowerPoint本体に書き出させる</div>
          <div class="str-body">
            自前で変換せず、PowerPointアプリ本体に書き出しを担当させる方式を採用。
            アニメーションの品質を損なわず、確実に動作する方法に落ち着いた。
          </div>
        </div>
      </div>

    </div>
  </div>
</section>


<!-- ════════════════ FOOTER ═════════════════════ -->
<footer class="footer">
  <div class="wrap">
    <div class="footer-main reveal">
      音声＋スライドを入れると、AIがタイミングを算出 → 人が確認 → 1ボタンで動画。<br>
      「音合わせ」を、確認するだけの作業に変えるツールです。
    </div>
    <div class="footer-sub reveal d1">個人開発ツール — 毎月5本のニュース解説動画のために</div>
  </div>
</footer>

<script>
  lucide.createIcons();

  // Scroll reveal
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
  }, { threshold: 0.08, rootMargin: '0px 0px -32px 0px' });
  document.querySelectorAll('.reveal').forEach(el => io.observe(el));

  // Hero elements are above the fold — make them visible immediately
  document.querySelectorAll('.hero .reveal').forEach(el => el.classList.add('visible'));
</script>
</body>
</html>
