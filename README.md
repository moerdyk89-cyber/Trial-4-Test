<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#1A2E4A">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="CG Trial 4">
<title>CGFFU · Trial 4 2026</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cambria:ital,wght@0,400;0,700;1,400&family=Calibri:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
  :root {
    --navy:    #1A2E4A;
    --navy-2:  #2C3E50;
    --gold:    #C9A84C;
    --mist:    #6B7C93;
    --bg-blue: #F4F7FA;
    --bg-blue-card: #EBF2F9;
    --white:   #FFFFFF;
    --ink:     #1A1A2E;

    --warn-bg:   #FFF3CD;
    --warn-text: #856404;
    --danger-bg: #FEE2E2;
    --danger-text: #991B1B;
    --danger-strong: #7F1D1D;
    --success-bg: #D1E7DD;
    --success-text: #0A5232;

    --r-sm: 6px;
    --r-md: 12px;
    --r-lg: 18px;
    --shadow: 0 2px 10px rgba(26,46,74,0.10);
    --shadow-lg: 0 8px 28px rgba(26,46,74,0.16);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; -webkit-text-size-adjust: 100%; }
  body {
    font-family: 'Calibri', 'Segoe UI', sans-serif;
    background: var(--bg-blue);
    color: var(--ink);
    min-height: 100vh;
  }
  a { color: inherit; text-decoration: none; }
  button { cursor: pointer; border: none; background: none; font: inherit; }
  img { display: block; max-width: 100%; }

  /* ── Header ─────────────────────────────────────────── */
  .site-header {
    background: var(--navy);
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 14px rgba(0,0,0,0.25);
  }
  .header-inner {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 12px 18px;
  }
  .header-brand { display: flex; align-items: center; gap: 10px; }
  .header-crest {
    width: 38px; height: 38px;
    border-radius: 50%;
    background: var(--white);
    display: flex;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    flex-shrink: 0;
    border: 2px solid var(--gold);
  }
  .header-crest img { width: 30px; height: auto; }
  .header-titles { line-height: 1.25; }
  .header-union {
    font-size: 9px;
    letter-spacing: 0.12em;
    color: var(--gold);
    text-transform: uppercase;
    font-weight: 700;
  }
  .header-event {
    font-family: 'Cambria', serif;
    font-size: 16px;
    color: var(--white);
    font-weight: 700;
  }
  .offline-pill {
    font-size: 9px;
    letter-spacing: 0.06em;
    font-weight: 600;
    background: rgba(201,168,76,0.18);
    color: var(--gold);
    border: 1px solid rgba(201,168,76,0.4);
    border-radius: 20px;
    padding: 4px 10px;
    display: flex;
    align-items: center;
    gap: 5px;
    text-transform: uppercase;
  }
  .offline-pill::before {
    content: '';
    width: 6px; height: 6px;
    border-radius: 50%;
    background: var(--gold);
  }

  /* ── Hero ───────────────────────────────────────────── */
  .hero {
    background: var(--navy);
    padding: 22px 18px 26px;
    text-align: center;
    border-bottom: 3px solid var(--gold);
  }
  .hero-eyebrow {
    font-size: 11px;
    letter-spacing: 0.18em;
    color: var(--gold);
    text-transform: uppercase;
    font-weight: 700;
    margin-bottom: 6px;
  }
  .hero-title {
    font-family: 'Cambria', serif;
    font-size: clamp(26px, 7vw, 36px);
    color: var(--white);
    font-weight: 700;
    line-height: 1.15;
    margin-bottom: 4px;
  }
  .hero-sub {
    font-size: 13px;
    color: #C9D6E5;
    margin-bottom: 14px;
  }
  .hero-meta { display: flex; justify-content: center; flex-wrap: wrap; gap: 8px; }
  .meta-chip {
    font-size: 11px;
    font-weight: 600;
    background: rgba(255,255,255,0.08);
    border: 1px solid rgba(255,255,255,0.16);
    border-radius: 20px;
    padding: 5px 12px;
    color: #DCE6F0;
  }

  /* ── Tabs ───────────────────────────────────────────── */
  .tab-nav {
    background: var(--navy-2);
    display: flex;
    overflow-x: auto;
    scrollbar-width: none;
    -webkit-overflow-scrolling: touch;
  }
  .tab-nav::-webkit-scrollbar { display: none; }
  .tab-btn {
    flex-shrink: 0;
    padding: 12px 15px;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.05em;
    text-transform: uppercase;
    color: #A9B7C9;
    border-bottom: 3px solid transparent;
    margin-bottom: -1px;
    white-space: nowrap;
  }
  .tab-btn.active { color: var(--gold); border-bottom-color: var(--gold); }

  /* ── Panels ─────────────────────────────────────────── */
  .tab-panel { display: none; padding: 16px; }
  .tab-panel.active { display: block; }

  .card {
    background: var(--white);
    border-radius: var(--r-lg);
    box-shadow: var(--shadow);
    overflow: hidden;
    margin-bottom: 14px;
  }
  .card-header {
    background: var(--navy);
    padding: 13px 16px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 10px;
  }
  .card-header h3 {
    font-family: 'Cambria', serif;
    font-size: 15px;
    color: var(--white);
    font-weight: 700;
  }
  .card-header-tag {
    font-size: 9px;
    letter-spacing: 0.06em;
    text-transform: uppercase;
    color: var(--navy);
    background: var(--gold);
    border-radius: 4px;
    padding: 2px 7px;
    font-weight: 700;
    flex-shrink: 0;
  }
  .card-body { padding: 15px 16px; }

  /* ── Alert boxes (matches deck's warning/danger/success colors) ── */
  .alert {
    border-radius: var(--r-md);
    padding: 11px 14px;
    font-size: 13px;
    line-height: 1.5;
    margin-bottom: 12px;
    font-weight: 500;
  }
  .alert:last-child { margin-bottom: 0; }
  .alert-warn   { background: var(--warn-bg);   color: var(--warn-text); }
  .alert-danger { background: var(--danger-bg); color: var(--danger-strong); }
  .alert-success{ background: var(--success-bg);color: var(--success-text); }
  .alert-info   { background: var(--bg-blue-card); color: var(--navy-2); }
  .alert b { font-weight: 700; }

  /* ── Day blocks (Programme) ──────────────────────────── */
  .day-block { margin-bottom: 18px; }
  .day-block:last-child { margin-bottom: 0; }
  .day-label {
    font-family: 'Cambria', serif;
    font-size: 14px;
    font-weight: 700;
    color: var(--navy);
    margin-bottom: 8px;
    padding-bottom: 6px;
    border-bottom: 2px solid var(--bg-blue-card);
  }
  .event-row {
    display: grid;
    grid-template-columns: 64px 1fr;
    gap: 10px;
    padding: 7px 0;
    font-size: 13px;
    align-items: start;
  }
  .event-time { font-weight: 700; color: var(--navy-2); font-size: 12px; padding-top: 1px; }
  .event-text { color: var(--ink); line-height: 1.45; }
  .event-text a { color: var(--navy-2); text-decoration: underline; font-weight: 600; }
  .bullet-list { margin: 4px 0 0 0; padding-left: 18px; font-size: 12.5px; color: var(--mist); line-height: 1.6; }
  .bullet-list li { margin-bottom: 2px; }

  /* ── Rotation table ───────────────────────────────────── */
  .data-table { width: 100%; border-collapse: collapse; font-size: 13px; margin-bottom: 12px; }
  .data-table th {
    background: var(--navy);
    color: var(--white);
    text-align: left;
    padding: 8px 10px;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.03em;
  }
  .data-table td { padding: 8px 10px; border-bottom: 1px solid var(--bg-blue-card); color: var(--ink); }
  .data-table tr:last-child td { border-bottom: none; }
  .data-table tr:nth-child(even) td { background: var(--bg-blue); }

  .stat-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 4px; }
  .stat-box {
    background: var(--bg-blue-card);
    border-radius: var(--r-md);
    padding: 12px 14px;
  }
  .stat-box h4 { font-size: 11px; font-weight: 700; color: var(--navy); text-transform: uppercase; letter-spacing: 0.04em; margin-bottom: 6px; }
  .stat-box p { font-size: 12.5px; color: var(--navy-2); line-height: 1.5; }

  /* ── Numbered steps (Competition Format / Scoring) ────── */
  .step-row {
    display: grid;
    grid-template-columns: 32px 1fr;
    gap: 12px;
    padding: 10px 0;
    border-bottom: 1px solid var(--bg-blue-card);
  }
  .step-row:last-child { border-bottom: none; }
  .step-num {
    width: 30px; height: 30px;
    border-radius: 50%;
    background: var(--navy);
    color: var(--gold);
    font-weight: 700;
    font-size: 13px;
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }
  .step-title { font-weight: 700; font-size: 13.5px; color: var(--ink); margin-bottom: 2px; }
  .step-desc { font-size: 12.5px; color: var(--mist); line-height: 1.5; }

  .tag-badge {
    display: inline-block;
    background: var(--warn-bg);
    color: var(--warn-text);
    font-size: 10px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.04em;
    border-radius: 4px;
    padding: 3px 8px;
    margin-bottom: 10px;
  }

  /* ── Beat draw ─────────────────────────────────────────── */
  .draw-summary {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    margin-bottom: 4px;
  }
  .draw-stat {
    background: var(--bg-blue-card);
    border-radius: var(--r-md);
    padding: 10px 6px;
    text-align: center;
  }
  .draw-stat .num { font-family: 'Cambria', serif; font-size: 20px; font-weight: 700; color: var(--navy); display: block; }
  .draw-stat .lbl { font-size: 9.5px; color: var(--mist); text-transform: uppercase; letter-spacing: 0.04em; font-weight: 700; }

  .group-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 11px 14px;
    border-radius: var(--r-md) var(--r-md) 0 0;
    margin-top: 4px;
  }
  .group-header.A { background: var(--navy); }
  .group-header.B { background: #4A3B6B; }
  .group-header.C { background: #3D5A4C; }
  .group-name { font-family: 'Cambria', serif; font-size: 14.5px; font-weight: 700; color: var(--white); }
  .group-rotation { font-size: 10.5px; color: rgba(255,255,255,0.75); margin-top: 2px; }
  .group-count {
    font-size: 9px;
    font-weight: 700;
    text-transform: uppercase;
    background: rgba(255,255,255,0.18);
    color: var(--white);
    border-radius: 4px;
    padding: 3px 7px;
    flex-shrink: 0;
  }

  .draw-table-wrap { overflow-x: auto; -webkit-overflow-scrolling: touch; margin-bottom: 0; position: relative; }
  .draw-table-wrap::after {
    content: '';
    position: absolute;
    top: 0; right: 0; bottom: 0;
    width: 18px;
    background: linear-gradient(to right, transparent, rgba(0,0,0,0.06));
    pointer-events: none;
  }
  .scroll-hint {
    font-size: 10px;
    color: var(--mist);
    text-align: right;
    padding: 4px 14px 8px;
    background: var(--white);
  }
  .draw-table { width: 100%; border-collapse: collapse; font-size: 12px; min-width: 480px; }
  .draw-table th {
    background: var(--bg-blue);
    color: var(--navy-2);
    text-align: left;
    padding: 7px 9px;
    font-size: 10px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.02em;
    white-space: nowrap;
    border-bottom: 2px solid var(--bg-blue-card);
  }
  .draw-table th.rank-col { width: 30px; text-align: center; }
  .draw-table td { padding: 7px 9px; border-bottom: 1px solid var(--bg-blue-card); color: var(--ink); white-space: nowrap; }
  .draw-table td.rank-col { text-align: center; color: var(--mist); font-weight: 700; font-size: 11px; }
  .draw-table td.beat-cell { font-weight: 700; color: var(--navy-2); text-align: center; }
  .draw-table tr:last-child td { border-bottom: none; }
  .draw-table tr.seeded td.name-col { font-weight: 700; }
  .seeded-star { color: var(--gold); font-size: 10px; margin-left: 4px; }
  .draw-card-bottom { border-radius: 0 0 var(--r-lg) var(--r-lg); overflow: hidden; box-shadow: var(--shadow); margin-bottom: 18px; }
  .draw-table-inner { background: var(--white); padding: 0 0 4px; }

  /* ── Scoring summary list ─────────────────────────────── */
  .summary-list { list-style: none; }
  .summary-list li {
    font-size: 13px;
    color: var(--ink);
    padding: 6px 0 6px 22px;
    position: relative;
    border-bottom: 1px solid var(--bg-blue-card);
  }
  .summary-list li:last-child { border-bottom: none; }
  .summary-list li::before {
    content: '✓';
    position: absolute;
    left: 0;
    color: var(--gold);
    font-weight: 700;
  }

  /* ── Icon grid (Scoring a Fish) ────────────────────────── */
  .icon-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .icon-card {
    background: var(--bg-blue);
    border-radius: var(--r-md);
    padding: 14px 12px;
    text-align: center;
  }
  .icon-card .emoji { font-size: 26px; margin-bottom: 6px; }
  .icon-card h4 { font-size: 12.5px; font-weight: 700; color: var(--navy); margin-bottom: 4px; }
  .icon-card p { font-size: 11.5px; color: var(--mist); line-height: 1.4; }

  /* ── Scorecard ─────────────────────────────────────────── */
  .scorecard-table { width: 100%; border-collapse: collapse; font-size: 12.5px; margin: 10px 0; }
  .scorecard-table th, .scorecard-table td {
    border: 1px solid var(--bg-blue-card);
    padding: 7px 8px;
    text-align: left;
  }
  .scorecard-table th { background: var(--bg-blue); font-weight: 700; color: var(--navy); }
  .scorecard-total td { font-weight: 700; background: var(--bg-blue-card); }

  /* ── What to bring ─────────────────────────────────────── */
  .bring-section { margin-bottom: 16px; }
  .bring-section:last-child { margin-bottom: 0; }
  .bring-header { display: flex; align-items: center; gap: 8px; margin-bottom: 8px; }
  .bring-header .emoji { font-size: 18px; }
  .bring-header h4 { font-size: 13.5px; font-weight: 700; color: var(--navy); }

  /* ── Maps ──────────────────────────────────────────────── */
  .map-link-card {
    display: flex;
    align-items: center;
    gap: 13px;
    padding: 14px 16px;
    background: var(--white);
    border-radius: var(--r-lg);
    box-shadow: var(--shadow);
    margin-bottom: 11px;
    border: 1.5px solid transparent;
  }
  .map-link-card:active { border-color: var(--gold); }
  .map-link-icon {
    width: 42px; height: 42px;
    background: var(--navy);
    border-radius: var(--r-md);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
  }
  .map-link-icon svg { width: 19px; height: 19px; color: var(--gold); }
  .map-link-text { flex: 1; }
  .map-link-title { font-size: 13.5px; font-weight: 700; color: var(--ink); }
  .map-link-sub { font-size: 11.5px; color: var(--mist); margin-top: 1px; }
  .map-link-arrow { color: var(--gold); font-size: 18px; }

  .legend-list { margin-top: 4px; }
  .legend-row { display: flex; align-items: center; gap: 8px; padding: 5px 0; font-size: 12.5px; color: var(--ink); }
  .legend-dot { width: 11px; height: 11px; border-radius: 50%; flex-shrink: 0; }

  /* ── Documents tab placeholder ─────────────────────────── */
  .doc-link {
    display: flex;
    align-items: center;
    gap: 13px;
    padding: 13px 16px;
    background: var(--white);
    border-radius: var(--r-lg);
    box-shadow: var(--shadow);
    margin-bottom: 11px;
  }
  .doc-icon {
    width: 38px; height: 38px;
    border-radius: var(--r-sm);
    display: flex;
    align-items: center;
    justify-content: center;
    flex-shrink: 0;
    font-size: 9px;
    font-weight: 700;
    color: var(--white);
  }
  .doc-icon.pdf { background: var(--danger-text); }
  .doc-text { flex: 1; }
  .doc-title { font-size: 13.5px; font-weight: 700; color: var(--ink); }
  .doc-meta { font-size: 11.5px; color: var(--mist); margin-top: 1px; }
  .doc-arrow { color: var(--gold); font-size: 16px; }

  /* ── Contacts ──────────────────────────────────────────── */
  .contact-card {
    display: flex;
    align-items: center;
    gap: 13px;
    padding: 13px 16px;
    background: var(--white);
    border-radius: var(--r-lg);
    box-shadow: var(--shadow);
    margin-bottom: 11px;
  }
  .contact-avatar {
    width: 42px; height: 42px;
    border-radius: 50%;
    background: var(--navy);
    border: 2px solid var(--gold);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Cambria', serif;
    font-size: 15px;
    color: var(--gold);
    font-weight: 700;
    flex-shrink: 0;
  }
  .contact-info { flex: 1; }
  .contact-name { font-size: 13.5px; font-weight: 700; color: var(--ink); }
  .contact-role { font-size: 11.5px; color: var(--mist); margin-top: 1px; }
  .contact-actions { display: flex; gap: 7px; }
  .contact-btn {
    width: 34px; height: 34px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
  }
  .contact-btn.call { background: rgba(26,46,74,0.08); }
  .contact-btn.sms  { background: rgba(201,168,76,0.15); }
  .contact-btn svg { width: 15px; height: 15px; }
  .contact-btn.call svg { color: var(--navy); }
  .contact-btn.sms svg { color: var(--gold); }

  .section-label {
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--mist);
    margin: 0 0 10px;
  }

  /* ── Status notices ────────────────────────────────────── */
  #offline-notice, #cache-notice {
    display: none;
    text-align: center;
    padding: 8px 16px;
    font-size: 11.5px;
    font-weight: 600;
  }
  #offline-notice.visible, #cache-notice.visible { display: block; }
  #offline-notice { background: var(--danger-strong); color: var(--white); }
  #cache-notice { background: var(--navy-2); color: var(--gold); }

  .site-footer {
    padding: 22px 18px;
    text-align: center;
    font-size: 11px;
    color: var(--mist);
    border-top: 1px solid var(--bg-blue-card);
    margin-top: 6px;
  }
  .footer-badge { width: 64px; margin: 0 auto 8px; opacity: 0.85; }
</style>
</head>
<body>

<div id="offline-notice">⚠ You're offline — showing cached content</div>
<div id="cache-notice">✓ Saved for offline use</div>

<header class="site-header">
  <div class="header-inner">
    <div class="header-brand">
      <div class="header-crest"><img id="crest-img" src="data:image/jpeg;base64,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" alt="CGFFU crest"></div>
      <div class="header-titles">
        <div class="header-union">CGFFU</div>
        <div class="header-event">CG Trial 4</div>
      </div>
    </div>
    <div class="offline-pill">Offline ready</div>
  </div>
</header>

<section class="hero">
  <div class="hero-eyebrow">19 – 21 June 2026</div>
  <h1 class="hero-title">Trial 4 · 2026</h1>
  <div class="hero-sub">Nooitgedacht &amp; Rivendell</div>
  <div class="hero-meta">
    <span class="meta-chip">3 Sessions</span>
    <span class="meta-chip">3 Groups</span>
    <span class="meta-chip">River &amp; Lake</span>
  </div>
</section>

<nav class="tab-nav" role="tablist">
  <button class="tab-btn active" onclick="switchTab('programme', this)">Programme</button>
  <button class="tab-btn" onclick="switchTab('rotation', this)">Rotation</button>
  <button class="tab-btn" onclick="switchTab('draw', this)">Beat Draw</button>
  <button class="tab-btn" onclick="switchTab('format', this)">Format</button>
  <button class="tab-btn" onclick="switchTab('scoring', this)">Scoring</button>
  <button class="tab-btn" onclick="switchTab('rules', this)">Rules</button>
  <button class="tab-btn" onclick="switchTab('bring', this)">Bring</button>
  <button class="tab-btn" onclick="switchTab('maps', this)">Maps</button>
  <button class="tab-btn" onclick="switchTab('contacts', this)">Contacts</button>
</nav>

<!-- ── PROGRAMME ─────────────────────────────────────── -->
<section id="tab-programme" class="tab-panel active">

  <div class="card">
    <div class="card-header"><h3>Friday 19 June</h3><span class="card-header-tag">Arrival</span></div>
    <div class="card-body">
      <div class="event-row"><div class="event-text" style="grid-column:1/-1">Anglers arrive at venues</div></div>
      <div class="event-row">
        <div></div>
        <div class="event-text">
          <a href="https://maps.app.goo.gl/qmSPpELW64wrFGoaA" target="_blank">📍 Nooitgedacht</a> &nbsp;·&nbsp;
          <a href="https://maps.app.goo.gl/KqYef8S7Hno68WBN6" target="_blank">📍 Rivendell</a>
        </div>
      </div>
      <div class="event-row"><div></div><div class="event-text">Practice waters available — see Maps tab</div></div>
      <div class="event-row"><div class="event-time">16:30</div><div class="event-text">Stillwater tutorial &amp; casting competition</div></div>
      <div class="event-row"><div class="event-time">19:00</div><div class="event-text">Beat draw, briefing &amp; braai at the Croft</div></div>
      <div class="alert alert-danger" style="margin-top:10px">⚠️ Do not fish competition waters — DQ applies. Beat markers on the river: keep out.</div>
      <div class="alert alert-info">Bring: meat, drinks, and charcoal</div>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Saturday 20 June</h3></div>
    <div class="card-body">
      <div class="event-row"><div class="event-time">06:30</div><div class="event-text">Meet for briefing at Nooitgedacht lodge — cars available for lifts</div></div>
      <div class="event-row"><div class="event-time">08:00–11:30</div><div class="event-text">Session 1 (river &amp; lake rotations explained)</div></div>
      <div class="event-row"><div class="event-time">—</div><div class="event-text">Lunch break — pre-pack a lunch, short turnaround</div></div>
      <div class="event-row"><div class="event-time">13:00</div><div class="event-text">Meet for briefing at Nooitgedacht lodge — cars available for lifts</div></div>
      <div class="event-row"><div class="event-time">14:00–17:30</div><div class="event-text">Session 2 (same rotation format)</div></div>
      <div class="alert alert-warn" style="margin-top:10px">All competitors: fully charged phone required for fish recording</div>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Sunday 21 June</h3></div>
    <div class="card-body">
      <div class="event-row"><div class="event-time">06:30</div><div class="event-text">Meet for briefing at Nooitgedacht lodge — cars available for lifts</div></div>
      <div class="event-row"><div class="event-time">08:00–11:30</div><div class="event-text">Session 3 (same rotation format)</div></div>
      <div class="event-row"><div class="event-time">—</div><div class="event-text">Collect ALL beat markers and return to central meeting point</div></div>
      <div class="alert alert-warn" style="margin-top:10px">All competitors: fully charged phone required for fish recording</div>
    </div>
  </div>

</section>

<!-- ── ROTATION ──────────────────────────────────────── -->
<section id="tab-rotation" class="tab-panel">

  <div class="card">
    <div class="card-header"><h3>Session Schedule</h3></div>
    <div class="card-body">
      <table class="data-table">
        <tr><th>Session</th><th>Time</th><th>Day</th></tr>
        <tr><td>Session 1</td><td>08:00 – 11:30</td><td>Saturday morning</td></tr>
        <tr><td>Session 2</td><td>14:00 – 17:30</td><td>Saturday afternoon</td></tr>
        <tr><td>Session 3</td><td>08:00 – 11:30</td><td>Sunday morning</td></tr>
      </table>

      <div class="stat-grid">
        <div class="stat-box">
          <h4>Groups &amp; Sections</h4>
          <p>3 Groups<br>2 River sections<br>1 Lake section</p>
        </div>
        <div class="stat-box">
          <h4>Fish Recording</h4>
          <p>All fish must be videoed being released to count. Dingis must be visible in all videos.</p>
        </div>
      </div>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Morning Routine</h3></div>
    <div class="card-body">
      <ul class="summary-list">
        <li>Meet 06:30 outside Nooitgedacht lodge</li>
        <li>At beats by 07:00</li>
        <li>Allow 60 min to prep &amp; walk beat</li>
      </ul>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Scoring — Important</h3></div>
    <div class="card-body">
      <div class="alert alert-warn">⚠️ Total scores must be calculated and verified with your rotation partner <b>directly after each session</b>. All scores completed on a signed scorecard.</div>
    </div>
  </div>

</section>

<!-- ── FORMAT ────────────────────────────────────────── -->
<section id="tab-draw" class="tab-panel">

  <div class="card">
    <div class="card-header"><h3>Beat Draw Summary</h3></div>
    <div class="card-body">
      <div class="draw-summary">
        <div class="draw-stat"><span class="num">27</span><span class="lbl">Anglers</span></div>
        <div class="draw-stat"><span class="num">3</span><span class="lbl">Groups</span></div>
        <div class="draw-stat"><span class="num">3</span><span class="lbl">Sectors</span></div>
      </div>
      <p style="font-size:12px; color:var(--mist); margin-top:10px; line-height:1.5;">10 beats per sector · 9 seeded anglers, snake-drafted into groups. Beats within a group are randomly reshuffled and dealt out each session — no fixed rotation pattern.</p>
    </div>
  </div>

  <div class="group-header A">
    <div>
      <div class="group-name">Group A</div>
      <div class="group-rotation">Sector 1 → Sector 2 → Sector 3</div>
    </div>
    <div class="group-count">9 Anglers</div>
  </div>
  <div class="draw-card-bottom">
    <div class="draw-table-inner">
      <div class="draw-table-wrap">
        <table class="draw-table">
          <tr>
            <th class="rank-col">#</th>
            <th>Angler</th>
            <th>Session 1 Sector 1</th>
            <th>Session 2 Sector 2</th>
            <th>Session 3 Sector 3</th>
          </tr>
          <tr class="seeded">
            <td class="rank-col">1</td>
            <td class="name-col">Luke Hinton<span class="seeded-star">★</span></td>
            <td class="beat-cell">B9</td>
            <td class="beat-cell">B2</td>
            <td class="beat-cell">B3</td>
          </tr>
          <tr class="seeded">
            <td class="rank-col">4</td>
            <td class="name-col">Sheldon Barnett<span class="seeded-star">★</span></td>
            <td class="beat-cell">B1</td>
            <td class="beat-cell">B4</td>
            <td class="beat-cell">B4</td>
          </tr>
          <tr class="seeded">
            <td class="rank-col">7</td>
            <td class="name-col">Matty Burgess<span class="seeded-star">★</span></td>
            <td class="beat-cell">B10</td>
            <td class="beat-cell">B5</td>
            <td class="beat-cell">B2</td>
          </tr>
          <tr>
            <td class="rank-col">11</td>
            <td class="name-col">Byron Tewson</td>
            <td class="beat-cell">B2</td>
            <td class="beat-cell">B1</td>
            <td class="beat-cell">B7</td>
          </tr>
          <tr>
            <td class="rank-col">12</td>
            <td class="name-col">Gary Cloete</td>
            <td class="beat-cell">B3</td>
            <td class="beat-cell">B6</td>
            <td class="beat-cell">B6</td>
          </tr>
          <tr>
            <td class="rank-col">15</td>
            <td class="name-col">Neil van der Westhuiszen</td>
            <td class="beat-cell">B7</td>
            <td class="beat-cell">B3</td>
            <td class="beat-cell">B5</td>
          </tr>
          <tr>
            <td class="rank-col">23</td>
            <td class="name-col">Maureen Brits</td>
            <td class="beat-cell">B6</td>
            <td class="beat-cell">B7</td>
            <td class="beat-cell">B10</td>
          </tr>
          <tr>
            <td class="rank-col">24</td>
            <td class="name-col">Duane Voigt</td>
            <td class="beat-cell">B8</td>
            <td class="beat-cell">B10</td>
            <td class="beat-cell">B9</td>
          </tr>
          <tr>
            <td class="rank-col">27</td>
            <td class="name-col">Christoff</td>
            <td class="beat-cell">B5</td>
            <td class="beat-cell">B9</td>
            <td class="beat-cell">B8</td>
          </tr>
        </table>
      </div>
      <div class="scroll-hint">← swipe for Session 3 →</div>
    </div>
  </div>

  <div class="group-header B">
    <div>
      <div class="group-name">Group B</div>
      <div class="group-rotation">Sector 2 → Sector 3 → Sector 1</div>
    </div>
    <div class="group-count">9 Anglers</div>
  </div>
  <div class="draw-card-bottom">
    <div class="draw-table-inner">
      <div class="draw-table-wrap">
        <table class="draw-table">
          <tr>
            <th class="rank-col">#</th>
            <th>Angler</th>
            <th>Session 1 Sector 2</th>
            <th>Session 2 Sector 3</th>
            <th>Session 3 Sector 1</th>
          </tr>
          <tr class="seeded">
            <td class="rank-col">5</td>
            <td class="name-col">Sean Orr<span class="seeded-star">★</span></td>
            <td class="beat-cell">B6</td>
            <td class="beat-cell">B10</td>
            <td class="beat-cell">B4</td>
          </tr>
          <tr class="seeded">
            <td class="rank-col">6</td>
            <td class="name-col">Luke Moerdyk<span class="seeded-star">★</span></td>
            <td class="beat-cell">B1</td>
            <td class="beat-cell">B7</td>
            <td class="beat-cell">B6</td>
          </tr>
          <tr class="seeded">
            <td class="rank-col">9</td>
            <td class="name-col">Luit de Haan<span class="seeded-star">★</span></td>
            <td class="beat-cell">B9</td>
            <td class="beat-cell">B4</td>
            <td class="beat-cell">B8</td>
          </tr>
          <tr>
            <td class="rank-col">14</td>
            <td class="name-col">Richard Bailey</td>
            <td class="beat-cell">B4</td>
            <td class="beat-cell">B9</td>
            <td class="beat-cell">B10</td>
          </tr>
          <tr>
            <td class="rank-col">16</td>
            <td class="name-col">Johan Van Zyl</td>
            <td class="beat-cell">B5</td>
            <td class="beat-cell">B8</td>
            <td class="beat-cell">B9</td>
          </tr>
          <tr>
            <td class="rank-col">18</td>
            <td class="name-col">Michael Mares</td>
            <td class="beat-cell">B10</td>
            <td class="beat-cell">B5</td>
            <td class="beat-cell">B7</td>
          </tr>
          <tr>
            <td class="rank-col">21</td>
            <td class="name-col">Geoffrey Filby</td>
            <td class="beat-cell">B2</td>
            <td class="beat-cell">B6</td>
            <td class="beat-cell">B2</td>
          </tr>
          <tr>
            <td class="rank-col">22</td>
            <td class="name-col">Benno Swart</td>
            <td class="beat-cell">B7</td>
            <td class="beat-cell">B1</td>
            <td class="beat-cell">B3</td>
          </tr>
          <tr>
            <td class="rank-col">25</td>
            <td class="name-col">Alex Beckett</td>
            <td class="beat-cell">B3</td>
            <td class="beat-cell">B2</td>
            <td class="beat-cell">B5</td>
          </tr>
        </table>
      </div>
      <div class="scroll-hint">← swipe for Session 3 →</div>
    </div>
  </div>

  <div class="group-header C">
    <div>
      <div class="group-name">Group C</div>
      <div class="group-rotation">Sector 3 → Sector 1 → Sector 2</div>
    </div>
    <div class="group-count">9 Anglers</div>
  </div>
  <div class="draw-card-bottom">
    <div class="draw-table-inner">
      <div class="draw-table-wrap">
        <table class="draw-table">
          <tr>
            <th class="rank-col">#</th>
            <th>Angler</th>
            <th>Session 1 Sector 3</th>
            <th>Session 2 Sector 1</th>
            <th>Session 3 Sector 2</th>
          </tr>
          <tr class="seeded">
            <td class="rank-col">2</td>
            <td class="name-col">Tamir Sacks<span class="seeded-star">★</span></td>
            <td class="beat-cell">B10</td>
            <td class="beat-cell">B9</td>
            <td class="beat-cell">B8</td>
          </tr>
          <tr class="seeded">
            <td class="rank-col">3</td>
            <td class="name-col">Amy Visser<span class="seeded-star">★</span></td>
            <td class="beat-cell">B9</td>
            <td class="beat-cell">B1</td>
            <td class="beat-cell">B4</td>
          </tr>
          <tr class="seeded">
            <td class="rank-col">8</td>
            <td class="name-col">Simon Bromfield<span class="seeded-star">★</span></td>
            <td class="beat-cell">B1</td>
            <td class="beat-cell">B8</td>
            <td class="beat-cell">B6</td>
          </tr>
          <tr>
            <td class="rank-col">10</td>
            <td class="name-col">Graham Van der Berg</td>
            <td class="beat-cell">B7</td>
            <td class="beat-cell">B10</td>
            <td class="beat-cell">B7</td>
          </tr>
          <tr>
            <td class="rank-col">13</td>
            <td class="name-col">David Jones</td>
            <td class="beat-cell">B4</td>
            <td class="beat-cell">B7</td>
            <td class="beat-cell">B1</td>
          </tr>
          <tr>
            <td class="rank-col">17</td>
            <td class="name-col">Mike Geyser</td>
            <td class="beat-cell">B8</td>
            <td class="beat-cell">B2</td>
            <td class="beat-cell">B9</td>
          </tr>
          <tr>
            <td class="rank-col">19</td>
            <td class="name-col">Ally Geyser</td>
            <td class="beat-cell">B2</td>
            <td class="beat-cell">B5</td>
            <td class="beat-cell">B3</td>
          </tr>
          <tr>
            <td class="rank-col">20</td>
            <td class="name-col">Dirk Herbst</td>
            <td class="beat-cell">B6</td>
            <td class="beat-cell">B4</td>
            <td class="beat-cell">B2</td>
          </tr>
          <tr>
            <td class="rank-col">26</td>
            <td class="name-col">Franco Ciirone</td>
            <td class="beat-cell">B5</td>
            <td class="beat-cell">B6</td>
            <td class="beat-cell">B10</td>
          </tr>
        </table>
      </div>
      <div class="scroll-hint">← swipe for Session 3 →</div>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Sector Rotation by Group</h3></div>
    <div class="card-body">
      <ul class="summary-list">
        <li><b>Group A:</b> Sector 1 → Sector 2 → Sector 3</li>
        <li><b>Group B:</b> Sector 2 → Sector 3 → Sector 1</li>
        <li><b>Group C:</b> Sector 3 → Sector 1 → Sector 2</li>
      </ul>
      <div class="alert alert-info" style="margin-top:12px"><span class="seeded-star">★</span> marks seeded anglers (top 9, snake-drafted into groups).</div>
    </div>
  </div>

</section>

<section id="tab-format" class="tab-panel">

  <div class="card">
    <div class="card-header"><h3>River Format</h3><span class="card-header-tag">Beats</span></div>
    <div class="card-body">
      <span class="tag-badge">Regular System</span>
      <p style="font-size:12.5px; color:var(--mist); margin-bottom:10px;">Anglers fish separately and record fish by video (WhatsApp). Photo + WhatsApp scoring.</p>

      <div class="step-row">
        <div class="step-num">1</div>
        <div><div class="step-title">Head to your beat</div><div class="step-desc">Walk the entire beat together to confirm top and bottom markers.</div></div>
      </div>
      <div class="step-row">
        <div class="step-num">2</div>
        <div><div class="step-title">Fish — 90 minutes</div><div class="step-desc">Fish your first beat for 90 minutes (rivers only).</div></div>
      </div>
      <div class="step-row">
        <div class="step-num">3</div>
        <div><div class="step-title">Rotate — 20 minutes</div><div class="step-desc">Move to the next beat (e.g. Beat 1 → Beat 2).</div></div>
      </div>
      <div class="step-row">
        <div class="step-num">4</div>
        <div><div class="step-title">Fish — 90 minutes</div><div class="step-desc">Second beat, same rules apply.</div></div>
      </div>
      <div class="step-row">
        <div class="step-num">5</div>
        <div><div class="step-title">Leave river together</div><div class="step-desc">Verify WhatsApp videos and finalise fish count at evening briefing.</div></div>
      </div>

      <p class="section-label" style="margin-top:14px">Scoring Summary</p>
      <ul class="summary-list">
        <li>Clear video of fish released from net</li>
        <li>"Dingis" must be clearly visible in every video</li>
        <li>Every fish = 1 point regardless of size</li>
        <li>Tied fish count → tie in higher position</li>
      </ul>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Lake Format</h3><span class="card-header-tag">Beats</span></div>
    <div class="card-body">
      <span class="tag-badge">Regular System</span>
      <p style="font-size:12.5px; color:var(--mist); margin-bottom:10px;">Anglers fish separately and record fish by video (WhatsApp). Photo + WhatsApp scoring.</p>

      <div class="step-row">
        <div class="step-num">1</div>
        <div><div class="step-title">Head to your beat</div><div class="step-desc">Walk the entire beat/peg together to confirm top and bottom markers.</div></div>
      </div>
      <div class="step-row">
        <div class="step-num">2</div>
        <div><div class="step-title">Fish — 60 min per peg</div><div class="step-desc">Fish each lake beat for 60 minutes.</div></div>
      </div>
      <div class="step-row">
        <div class="step-num">3</div>
        <div><div class="step-title">Rotate — 10 minutes</div><div class="step-desc">Move to the next beat, skip 2, fish 3rd (e.g. Beat 1 → Beat 4 → Beat 7).</div></div>
      </div>
      <div class="step-row">
        <div class="step-num">4</div>
        <div><div class="step-title">Leave lake together</div><div class="step-desc">Verify WhatsApp videos and finalise fish count at the end of the session.</div></div>
      </div>
      <div class="step-row">
        <div class="step-num">5</div>
        <div><div class="step-title">Lake rules</div><div class="step-desc">No wading allowed. Only time you can enter the water is to land a fish (no deeper than knee depth).</div></div>
      </div>

      <p class="section-label" style="margin-top:14px">Scoring Summary</p>
      <ul class="summary-list">
        <li>Clear video of fish released from net</li>
        <li>"Dingis" must be clearly visible in every video</li>
        <li>Every fish = 1 point regardless of size</li>
        <li>Tied fish count → tie in higher position</li>
      </ul>
    </div>
  </div>

</section>

<!-- ── SCORING ───────────────────────────────────────── -->
<section id="tab-scoring" class="tab-panel">

  <div class="card">
    <div class="card-header"><h3>Scoring a Fish</h3></div>
    <div class="card-body">
      <div class="icon-grid">
        <div class="icon-card"><div class="emoji">📹</div><h4>Video release</h4><p>Fish must be clearly released on video from the net</p></div>
        <div class="icon-card"><div class="emoji">🟡</div><h4>Dingis visible</h4><p>The coloured "Dingis" must be clearly visible in every video</p></div>
        <div class="icon-card"><div class="emoji">📱</div><h4>Send to partner</h4><p>Video sent to rotation partner via WhatsApp for timestamp &amp; tracking</p></div>
        <div class="icon-card"><div class="emoji">✅</div><h4>Verify &amp; sign</h4><p>Scores verified with rotation partner — scorecard signed off</p></div>
      </div>
      <div class="alert alert-info" style="margin-top:12px"><b>For this trial only:</b> total number of fish caught will count. All fish = 1 point, regardless of size.</div>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Scoring System (WhatsApp)</h3></div>
    <div class="card-body">
      <div class="step-row"><div class="step-num">1</div><div><div class="step-title">Record the fish</div><div class="step-desc">Catch fish in net, remove hook, record video of release with Dingis visible.</div></div></div>
      <div class="step-row"><div class="step-num">2</div><div><div class="step-title">Each group = different Dingis</div><div class="step-desc">Randomly assigned coloured Dingis per session. Must be visible in every video.</div></div></div>
      <div class="step-row"><div class="step-num">3</div><div><div class="step-title">Send via WhatsApp</div><div class="step-desc">Send video to rotation partner. Include fish size in comments per fish.</div></div></div>
      <div class="step-row"><div class="step-num">4</div><div><div class="step-title">Partner verifies</div><div class="step-desc">Rotation partner verifies videos and scoring before leaving the water. Both must agree.</div></div></div>
      <div class="step-row"><div class="step-num">5</div><div><div class="step-title">Sector controllers check</div><div class="step-desc">Sector controllers will also review videos after the session.</div></div></div>
      <div class="step-row"><div class="step-num">6</div><div><div class="step-title">Hand in scorecard</div><div class="step-desc">Hand signed scorecard to scoring director BEFORE starting the next session.</div></div></div>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Example Scorecard</h3></div>
    <div class="card-body">
      <table class="scorecard-table">
        <tr><th>Metric</th><th>Count</th><th>×</th><th>Points</th></tr>
        <tr><td>Total Fish Caught</td><td>[X]</td><td>×1</td><td>=[X]</td></tr>
        <tr><td>Total 1's</td><td>[X]</td><td>×1</td><td>=[X]</td></tr>
        <tr><td>Total 2's</td><td>[X]</td><td>×2</td><td>=[X]</td></tr>
        <tr><td>Total 3's</td><td>[X]</td><td>×3</td><td>=[X]</td></tr>
        <tr class="scorecard-total"><td colspan="3">TOTAL SCORE</td><td>[Score]</td></tr>
      </table>
      <p class="section-label" style="margin-top:14px">How to Score</p>
      <div class="step-row"><div class="step-num">1</div><div class="step-desc">All fish count for 1 point in this competition.</div></div>
      <div class="step-row"><div class="step-num">2</div><div class="step-desc">Total fish points must be calculated and signed off after each session.</div></div>
      <div class="step-row"><div class="step-num">3</div><div class="step-desc">Any scoring conflicts go to the CG committee for a final decision.</div></div>
      <div class="step-row"><div class="step-num">4</div><div class="step-desc">Hand in scorecards to the scoring director before starting the next session.</div></div>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Friday Casting Competition</h3></div>
    <div class="card-body">
      <p class="section-label">Stillwater tutorial — hosted by Matty Burgess</p>
      <p style="font-size:12.5px; color:var(--ink); margin-bottom:10px;">16:30 at the Nooitgedacht lodge · Topic: fishing the washing line</p>
      <ul class="summary-list" style="margin-bottom:14px">
        <li>How to fish columns</li>
        <li>Fly combinations</li>
        <li>Using different lines</li>
        <li>Static vs pulling tactics</li>
      </ul>
      <p class="section-label">Casting Competition</p>
      <div class="stat-grid">
        <div class="stat-box"><h4>Distance casting</h4><p>2 practice casts<br>3 attempts, best 1 counts</p></div>
        <div class="stat-box"><h4>Accuracy casting</h4><p>3 practice casts<br>5 targets<br>Outer ring: 1pt · Bullseye: 2pts</p></div>
      </div>
    </div>
  </div>

</section>

<!-- ── RULES ─────────────────────────────────────────── -->
<section id="tab-rules" class="tab-panel">

  <div class="card">
    <div class="card-header"><h3>Rule Modifications</h3></div>
    <div class="card-body">
      <p class="section-label">Fish Species</p>
      <p style="font-size:13px; margin-bottom:12px;">Target species: Rainbow and Brown Trout<br>Minimum size limit: no size limit for this trial</p>

      <p class="section-label">Interrupted / Incomplete Sessions</p>
      <ul class="summary-list" style="margin-bottom:12px">
        <li>Anglers may leave water if concerned about lightning</li>
        <li>Committee must be notified</li>
        <li>Session counts only if both anglers complete the first half</li>
        <li>If suspended in first half → session scrapped</li>
      </ul>

      <p class="section-label">Scorecard Completion</p>
      <div class="alert alert-info">All scores to CG standards. Videos must show clear release + coloured "Dingis". Fish not counted if no clear release video on WhatsApp.</div>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Very Important</h3><span class="card-header-tag">Read carefully</span></div>
    <div class="card-body">
      <div class="alert alert-danger" style="margin-bottom:8px">Study this document and know CG and SAFFA rules. Committee may inspect flies, leader and tippet for compliance.</div>
      <ul class="summary-list">
        <li>SAFFA Rule 24.5: landing net AND fish must be in water at point of netting</li>
        <li>SAFFA Rule 20.7: controllers warn verbally first; serious/repeated offences recorded in writing</li>
        <li>Barbless hooks must be used at all times</li>
        <li>Fish caught outside beat markers = DQ</li>
        <li>Cheating / integrity breach → disciplinary hearing → membership terminated</li>
      </ul>
    </div>
  </div>

  <div class="card">
    <div class="card-header"><h3>Trial Administrators</h3></div>
    <div class="card-body">
      <p style="font-size:13px; line-height:1.7;">
        <b>Trial Director:</b> Tamir Sacks<br>
        <b>Trial Committee:</b> Tamir Sacks, Amy Visser, Matt Burgess, Luke Moerdyk, Gary Cloete<br>
        <b>Score Keeping:</b> Amy Visser
      </p>
    </div>
  </div>

</section>

<!-- ── BRING ─────────────────────────────────────────── -->
<section id="tab-bring" class="tab-panel">

  <div class="card">
    <div class="card-body">

      <div class="bring-section">
        <div class="bring-header"><span class="emoji">🎣</span><h4>Fishing Equipment</h4></div>
        <ul class="bullet-list">
          <li>River rods and reels</li>
          <li>Nymphing, dry dropper, dry fly setups</li>
          <li>River flies (selection)</li>
          <li>Waders and wading boots (or good hiking shoes — they WILL get wet)</li>
          <li>Tights and socks for under waders</li>
          <li>Dry fly and nymphing lines</li>
          <li>Terminal tackle: tippet and leaders</li>
          <li>Nippers</li>
          <li>Floatant / powder for dry flies</li>
          <li>Fishing net (bring a spare if possible — very important)</li>
          <li>Fly tying vice and materials (demos in the evenings)</li>
        </ul>
      </div>

      <div class="bring-section">
        <div class="bring-header"><span class="emoji">🥾</span><h4>General Kit</h4></div>
        <ul class="bullet-list">
          <li>Sunscreen and sunglasses</li>
          <li>Long-sleeve fishing shirt and buff / neck protection</li>
          <li>Sun hat</li>
          <li>Warm clothes, thick socks, warm jersey</li>
          <li>Rain jacket</li>
          <li>Towel and soap / shower gel</li>
          <li>Wet bag for wet clothes and shoes</li>
          <li>Charcoal for the braai</li>
        </ul>
      </div>

      <div class="bring-section">
        <div class="bring-header"><span class="emoji">🍱</span><h4>Food &amp; Drinks</h4></div>
        <ul class="bullet-list">
          <li>Meat for the Friday evening braai</li>
          <li>Quick breakfasts (short mornings)</li>
          <li>Pre-packed lunches for between sessions</li>
          <li>Snacks and sweets for on the water</li>
          <li>Plenty of water (can get very hot)</li>
          <li>Alcohol of your choice — bring your own</li>
        </ul>
      </div>

    </div>
  </div>

</section>

<!-- ── MAPS ──────────────────────────────────────────── -->
<section id="tab-maps" class="tab-panel">

  <div class="alert alert-danger">⛔ Do NOT fish the marked/reserved river section. Any angler caught fishing competition waters during practice will be disqualified.</div>

  <p class="section-label" style="margin-top:16px">Venues</p>

  <a class="map-link-card" href="https://maps.app.goo.gl/qmSPpELW64wrFGoaA" target="_blank" rel="noopener">
    <div class="map-link-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7z"/><circle cx="12" cy="9" r="2.5"/></svg></div>
    <div class="map-link-text"><div class="map-link-title">Nooitgedacht Trout Lodge</div><div class="map-link-sub">Main venue · briefings · lodge</div></div>
    <div class="map-link-arrow">›</div>
  </a>

  <a class="map-link-card" href="https://maps.app.goo.gl/KqYef8S7Hno68WBN6" target="_blank" rel="noopener">
    <div class="map-link-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7z"/><circle cx="12" cy="9" r="2.5"/></svg></div>
    <div class="map-link-text"><div class="map-link-title">Rivendell</div><div class="map-link-sub">Competition water</div></div>
    <div class="map-link-arrow">›</div>
  </a>

  <p class="section-label" style="margin-top:18px">Practice Waters</p>
  <div class="card">
    <div class="card-body">
      <p style="font-size:13px; margin-bottom:8px;"><b>Nooitgedacht:</b> stillwater below campsite; 1km river section below the lake, until the forest above Mirkwood</p>
      <p style="font-size:13px;"><b>Rivendell:</b> 1km section below the bridge</p>
    </div>
  </div>

  <p class="section-label" style="margin-top:18px">Map Legend Reference</p>
  <div class="card">
    <div class="card-body">
      <div class="legend-list">
        <div class="legend-row"><span class="legend-dot" style="background:#EF4444"></span>Practice waters</div>
        <div class="legend-row"><span class="legend-dot" style="background:#3B82F6"></span>Beat markers (start of beat)</div>
        <div class="legend-row"><span class="legend-dot" style="background:#10B981"></span>Parking / central meeting point</div>
      </div>
      <p style="font-size:12px; color:var(--mist); margin-top:10px;">Applies to Nooitgedacht River, Rivendell River, and Nooitgedacht Lake competition water maps in the original trial document.</p>
    </div>
  </div>

</section>

<!-- ── CONTACTS ──────────────────────────────────────── -->
<section id="tab-contacts" class="tab-panel">

  <p class="section-label">Trial Committee</p>

  <div class="contact-card">
    <div class="contact-avatar">TS</div>
    <div class="contact-info"><div class="contact-name">Tamir Sacks</div><div class="contact-role">Trial Director</div></div>
    <div class="contact-actions">
      <a class="contact-btn call" href="tel:+27000000001"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2A19.86 19.86 0 0 1 3.08 4.18 2 2 0 0 1 5.08 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L9.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg></a>
      <a class="contact-btn sms" href="https://wa.me/27000000001" target="_blank"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg></a>
    </div>
  </div>

  <div class="contact-card">
    <div class="contact-avatar">AV</div>
    <div class="contact-info"><div class="contact-name">Amy Visser</div><div class="contact-role">Score Keeping</div></div>
    <div class="contact-actions">
      <a class="contact-btn call" href="tel:+27000000002"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2A19.86 19.86 0 0 1 3.08 4.18 2 2 0 0 1 5.08 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L9.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg></a>
      <a class="contact-btn sms" href="https://wa.me/27000000002" target="_blank"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg></a>
    </div>
  </div>

  <div class="contact-card">
    <div class="contact-avatar">MB</div>
    <div class="contact-info"><div class="contact-name">Matt Burgess</div><div class="contact-role">Trial Committee</div></div>
    <div class="contact-actions">
      <a class="contact-btn call" href="tel:+27000000003"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2A19.86 19.86 0 0 1 3.08 4.18 2 2 0 0 1 5.08 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L9.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg></a>
      <a class="contact-btn sms" href="https://wa.me/27000000003" target="_blank"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg></a>
    </div>
  </div>

  <div class="contact-card">
    <div class="contact-avatar">LM</div>
    <div class="contact-info"><div class="contact-name">Luke Moerdyk</div><div class="contact-role">Trial Committee</div></div>
    <div class="contact-actions">
      <a class="contact-btn call" href="tel:+27000000004"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2A19.86 19.86 0 0 1 3.08 4.18 2 2 0 0 1 5.08 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L9.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg></a>
      <a class="contact-btn sms" href="https://wa.me/27000000004" target="_blank"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg></a>
    </div>
  </div>

  <div class="contact-card">
    <div class="contact-avatar">GC</div>
    <div class="contact-info"><div class="contact-name">Gary Cloete</div><div class="contact-role">Trial Committee</div></div>
    <div class="contact-actions">
      <a class="contact-btn call" href="tel:+27000000005"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2A19.86 19.86 0 0 1 3.08 4.18 2 2 0 0 1 5.08 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L9.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg></a>
      <a class="contact-btn sms" href="https://wa.me/27000000005" target="_blank"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 15a2 2 0 0 1-2 2H7l-4 4V5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2z"/></svg></a>
    </div>
  </div>

  <p class="section-label" style="margin-top:18px">Emergency</p>
  <div class="contact-card">
    <div class="contact-avatar" style="background:var(--danger-strong); border-color:var(--danger-text); font-size:11px;">SOS</div>
    <div class="contact-info"><div class="contact-name">Emergency Services</div><div class="contact-role">Ambulance / Fire / Police</div></div>
    <div class="contact-actions">
      <a class="contact-btn call" href="tel:112"><svg viewBox="0 0 24 24" fill="none" stroke="#991B1B" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2A19.86 19.86 0 0 1 3.08 4.18 2 2 0 0 1 5.08 2h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L9.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0 1 22 16.92z"/></svg></a>
    </div>
  </div>

</section>

<footer class="site-footer">
  <img class="footer-badge" id="badge-img" src="data:image/jpeg;base64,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" alt="CGFFU">
  Central Gauteng Fly Fishing Union<br>Chasing fish. Catching memories.
</footer>

<script>
function switchTab(name, btn) {
  document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  document.getElementById('tab-' + name).classList.add('active');
  btn.classList.add('active');
  btn.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' });
}

function updateOnlineStatus() {
  document.getElementById('offline-notice').classList.toggle('visible', !navigator.onLine);
}
window.addEventListener('online', updateOnlineStatus);
window.addEventListener('offline', updateOnlineStatus);
updateOnlineStatus();

if ('serviceWorker' in navigator) {
  const swCode = `
    const CACHE = 'cgffu-trial4-v1';
    self.addEventListener('install', e => {
      e.waitUntil(caches.open(CACHE).then(c => c.add(self.location.pathname)).then(() => self.skipWaiting()));
    });
    self.addEventListener('activate', e => {
      e.waitUntil(caches.keys().then(keys => Promise.all(keys.filter(k => k !== CACHE).map(k => caches.delete(k)))).then(() => self.clients.claim()));
    });
    self.addEventListener('fetch', e => {
      e.respondWith(
        caches.match(e.request).then(cached => {
          if (cached) return cached;
          return fetch(e.request).then(res => {
            const clone = res.clone();
            caches.open(CACHE).then(c => c.put(e.request, clone));
            return res;
          }).catch(() => cached);
        })
      );
    });
  `;
  const blob = new Blob([swCode], { type: 'application/javascript' });
  const swUrl = URL.createObjectURL(blob);
  navigator.serviceWorker.register(swUrl, { scope: './' })
    .then(reg => {
      reg.addEventListener('updatefound', () => {
        const w = reg.installing;
        w && w.addEventListener('statechange', () => {
          if (w.state === 'installed' && !navigator.serviceWorker.controller) {
            const notice = document.getElementById('cache-notice');
            notice.classList.add('visible');
            setTimeout(() => notice.classList.remove('visible'), 3500);
          }
        });
      });
    })
    .catch(err => console.warn('SW registration failed:', err));
}
</script>
</body>
</html>
