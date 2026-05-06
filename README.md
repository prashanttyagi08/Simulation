<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ICICI Bank — Quantum Cybersecurity Business Impact Simulator v2</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg:#020c1b;--surface:#071628;--surface2:#0c1f36;--surface3:#112540;
    --border:rgba(0,48,135,0.35);--border-hi:rgba(243,106,31,0.3);
    --icici-orange:#F36A1F;--icici-orange-light:#FF8C42;--icici-orange-dim:rgba(243,106,31,0.15);
    --icici-blue:#003087;--icici-blue-mid:#0050c8;--icici-blue-light:#4d8eff;
    --danger:#ff3d5a;--warning:#FFB020;--good:#00cc6a;
    --text:#ddeeff;--muted:#5a7fa0;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  body{background:var(--bg);color:var(--text);font-family:'DM Sans',sans-serif;min-height:100vh;overflow-x:hidden;}
  body::before{content:'';position:fixed;inset:0;background:radial-gradient(ellipse 70% 50% at 5% 15%,rgba(0,48,135,0.18) 0%,transparent 60%),radial-gradient(ellipse 50% 40% at 95% 85%,rgba(243,106,31,0.10) 0%,transparent 55%),repeating-linear-gradient(0deg,transparent,transparent 64px,rgba(0,48,135,0.06) 64px,rgba(0,48,135,0.06) 65px),repeating-linear-gradient(90deg,transparent,transparent 64px,rgba(0,48,135,0.06) 64px,rgba(0,48,135,0.06) 65px);pointer-events:none;z-index:0;}
  header{position:relative;z-index:10;padding:0 40px;display:flex;align-items:stretch;justify-content:space-between;border-bottom:1px solid rgba(243,106,31,0.25);background:rgba(2,12,27,0.96);backdrop-filter:blur(24px);min-height:72px;}
  .header-left{display:flex;align-items:center;border-right:1px solid rgba(243,106,31,0.2);padding-right:28px;margin-right:28px;}
  .icici-logo{display:flex;flex-direction:column;align-items:center;justify-content:center;background:linear-gradient(135deg,var(--icici-orange),#d4540f);padding:10px 18px;border-radius:8px;box-shadow:0 0 24px rgba(243,106,31,0.3);}
  .icici-logo-text{font-family:'Playfair Display',serif;font-weight:900;font-size:15px;letter-spacing:3px;color:#fff;}
  .icici-logo-sub{font-size:9px;letter-spacing:2px;color:rgba(255,255,255,0.8);margin-top:2px;}
  .header-title{font-family:'Playfair Display',serif;font-size:17px;font-weight:700;color:var(--text);}
  .header-sub{font-size:10px;color:var(--muted);letter-spacing:1.5px;margin-top:3px;text-transform:uppercase;}
  .header-right{display:flex;align-items:center;gap:28px;}
  .live-badge{display:flex;align-items:center;gap:8px;font-size:11px;color:var(--good);letter-spacing:1px;font-family:'DM Mono',monospace;}
  .pulse{width:8px;height:8px;border-radius:50%;background:var(--good);animation:pulse 2s infinite;}
  @keyframes pulse{0%,100%{box-shadow:0 0 0 0 rgba(0,204,106,0.5)}50%{box-shadow:0 0 0 8px rgba(0,204,106,0)}}
  .header-tagline{font-size:11px;color:var(--icici-orange);letter-spacing:0.5px;font-style:italic;border-left:2px solid var(--icici-orange);padding-left:12px;opacity:0.85;}
  .accent-bar{height:3px;background:linear-gradient(90deg,var(--icici-orange),var(--icici-blue-mid),var(--icici-orange));background-size:200% 100%;animation:shimmer 4s linear infinite;}
  @keyframes shimmer{0%{background-position:0% 0}100%{background-position:200% 0}}

  /* TABS */
  .tab-nav{position:relative;z-index:9;display:flex;gap:0;padding:0 40px;background:rgba(7,22,40,0.95);border-bottom:1px solid var(--border);}
  .tab-btn{padding:14px 28px;font-size:12px;font-weight:600;color:var(--muted);cursor:pointer;border:none;background:none;border-bottom:2px solid transparent;transition:all 0.25s;font-family:'DM Sans',sans-serif;text-transform:uppercase;letter-spacing:1px;}
  .tab-btn:hover{color:var(--text);}
  .tab-btn.active{color:var(--icici-orange);border-bottom-color:var(--icici-orange);}
  .tab-badge{display:inline-block;background:var(--icici-orange);color:#fff;font-size:9px;padding:1px 6px;border-radius:10px;margin-left:6px;font-weight:700;}
  .tab-panel{display:none;}
  .tab-panel.active{display:block;}
  .main{position:relative;z-index:5;padding:28px 40px;}

  .section-label{font-family:'DM Mono',monospace;font-size:10px;letter-spacing:3px;text-transform:uppercase;color:var(--icici-blue-light);margin-bottom:18px;display:flex;align-items:center;gap:10px;}
  .section-label::after{content:'';flex:1;height:1px;background:linear-gradient(90deg,var(--icici-blue-light),transparent);opacity:0.3;}
  .section-label.orange{color:var(--icici-orange);}
  .section-label.orange::after{background:linear-gradient(90deg,var(--icici-orange),transparent);}

  /* SCENARIOS */
  .scenario-btns{display:flex;gap:12px;margin-bottom:24px;}
  .scen-btn{flex:1;padding:14px 16px;font-size:12px;font-weight:600;border-radius:12px;border:1px solid var(--border);background:var(--surface);color:var(--muted);cursor:pointer;transition:all 0.25s;font-family:'DM Sans',sans-serif;text-align:center;}
  .scen-btn:hover{border-color:rgba(243,106,31,0.3);transform:translateY(-1px);}
  .scen-btn.active-danger{background:rgba(243,106,31,0.12);border-color:var(--icici-orange);color:var(--icici-orange);box-shadow:0 0 20px rgba(243,106,31,0.15);}
  .scen-btn.active-delayed{background:rgba(255,176,32,0.1);border-color:var(--warning);color:var(--warning);}
  .scen-btn.active-safe{background:rgba(0,204,106,0.1);border-color:var(--good);color:var(--good);}
  .scen-icon{font-size:20px;margin-bottom:5px;}
  .scen-sub{font-size:10px;opacity:0.7;font-weight:400;margin-top:3px;}

  /* KPI STRIP */
  .kpi-strip{display:grid;grid-template-columns:repeat(5,1fr);gap:14px;margin-bottom:28px;}
  .kpi-card{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:18px 20px;position:relative;overflow:hidden;transition:transform 0.2s;}
  .kpi-card:hover{transform:translateY(-2px);}
  .kpi-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;}
  .kpi-card.kpi-danger::before{background:linear-gradient(90deg,var(--danger),transparent);}
  .kpi-card.kpi-danger{border-color:rgba(255,61,90,0.25);}
  .kpi-card.kpi-warning::before{background:linear-gradient(90deg,var(--warning),transparent);}
  .kpi-card.kpi-warning{border-color:rgba(255,176,32,0.25);}
  .kpi-card.kpi-good::before{background:linear-gradient(90deg,var(--good),transparent);}
  .kpi-card.kpi-good{border-color:rgba(0,204,106,0.25);}
  .kpi-card.kpi-blue::before{background:linear-gradient(90deg,var(--icici-blue-light),transparent);}
  .kpi-card.kpi-blue{border-color:rgba(77,142,255,0.25);}
  .kpi-card.kpi-orange::before{background:linear-gradient(90deg,var(--icici-orange),transparent);}
  .kpi-card.kpi-orange{border-color:rgba(243,106,31,0.3);}
  .kpi-label{font-size:10px;color:var(--muted);letter-spacing:1px;text-transform:uppercase;margin-bottom:8px;}
  .kpi-value{font-family:'Playfair Display',serif;font-size:24px;font-weight:700;line-height:1;}
  .kv-danger{color:var(--danger);}.kv-warning{color:var(--warning);}.kv-good{color:var(--good);}.kv-blue{color:var(--icici-blue-light);}.kv-orange{color:var(--icici-orange);}
  .kpi-note{font-size:10px;color:var(--muted);margin-top:6px;}

  /* SIM GRID */
  .sim-grid{display:grid;grid-template-columns:350px 1fr;gap:22px;margin-bottom:22px;}
  .controls-panel{background:var(--surface);border:1px solid var(--border);border-top:2px solid var(--icici-orange);border-radius:14px;padding:22px;display:flex;flex-direction:column;gap:18px;}
  .ctrl-label{font-size:10px;color:var(--muted);letter-spacing:1px;text-transform:uppercase;display:flex;justify-content:space-between;margin-bottom:8px;}
  .ctrl-val{font-family:'DM Mono',monospace;font-size:13px;color:var(--icici-orange);font-weight:500;}
  input[type=range]{-webkit-appearance:none;width:100%;height:4px;background:var(--surface2);border-radius:4px;outline:none;cursor:pointer;}
  input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:16px;height:16px;border-radius:50%;background:var(--icici-orange);box-shadow:0 0 10px rgba(243,106,31,0.5);cursor:pointer;}
  .toggle-group{display:flex;gap:8px;flex-wrap:wrap;}
  .toggle-btn{padding:5px 13px;font-size:11px;border-radius:20px;border:1px solid var(--border);background:var(--surface2);color:var(--muted);cursor:pointer;transition:all 0.2s;font-family:'DM Sans',sans-serif;}
  .toggle-btn.on-orange{background:rgba(243,106,31,0.15);border-color:var(--icici-orange);color:var(--icici-orange);}
  .toggle-btn.on-blue{background:rgba(77,142,255,0.12);border-color:var(--icici-blue-light);color:var(--icici-blue-light);}
  hr.divider{border:none;border-top:1px solid var(--border);}
  .conf-box{display:flex;align-items:flex-start;gap:10px;padding:12px 14px;background:var(--surface2);border:1px solid var(--border-hi);border-left:3px solid var(--icici-orange);border-radius:8px;font-size:12px;line-height:1.5;}

  .chart-area{display:flex;flex-direction:column;gap:18px;}
  .chart-card{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:20px 22px;position:relative;overflow:hidden;}
  .chart-card::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;background:linear-gradient(90deg,var(--icici-orange),var(--icici-blue-light),transparent);opacity:0.6;}
  .chart-title{font-size:13px;font-weight:600;margin-bottom:14px;display:flex;align-items:center;justify-content:space-between;color:var(--text);}
  .chart-title span{color:var(--muted);font-size:11px;font-family:'DM Mono',monospace;}
  canvas{width:100% !important;}
  .bottom-grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:18px;}

  .risk-table{width:100%;border-collapse:collapse;font-size:12px;}
  .risk-table th{font-size:10px;letter-spacing:1px;text-transform:uppercase;color:var(--muted);text-align:left;padding:6px 0;border-bottom:1px solid var(--border);}
  .risk-table td{padding:9px 0;border-bottom:1px solid rgba(0,48,135,0.15);vertical-align:middle;}
  .rpill{display:inline-block;padding:2px 10px;border-radius:20px;font-size:10px;font-family:'DM Mono',monospace;font-weight:500;}
  .rp-crit{background:rgba(255,61,90,0.18);color:var(--danger);}
  .rp-high{background:rgba(255,176,32,0.18);color:var(--warning);}
  .rp-med{background:rgba(77,142,255,0.18);color:var(--icici-blue-light);}
  .ibar-bg{background:var(--surface2);border-radius:4px;height:5px;width:100px;overflow:hidden;}
  .ibar{height:100%;border-radius:4px;transition:width 0.8s ease;}

  .fin-item{background:var(--surface2);border-radius:8px;padding:12px 14px;margin-bottom:8px;}
  .fin-row{display:flex;justify-content:space-between;align-items:center;margin-bottom:5px;}
  .fin-name{font-size:12px;}
  .fin-amt{font-family:'DM Mono',monospace;font-size:12px;font-weight:500;}
  .fin-note-text{font-size:10px;color:var(--muted);margin-bottom:5px;}
  .fin-bar-bg{background:var(--surface);border-radius:4px;height:5px;overflow:hidden;}
  .fin-bar-fill{height:100%;border-radius:4px;transition:width 0.9s cubic-bezier(0.34,1.56,0.64,1);}
  .fin-total{display:flex;justify-content:space-between;align-items:center;padding:10px 0;border-top:1px solid var(--border);margin-top:4px;}

  .tl-item{display:grid;grid-template-columns:72px 16px 1fr;gap:10px;align-items:start;padding-bottom:14px;position:relative;}
  .tl-item:not(:last-child)::after{content:'';position:absolute;left:84px;top:18px;bottom:0;width:1px;background:linear-gradient(180deg,rgba(0,48,135,0.4),transparent);}
  .tl-time{font-family:'DM Mono',monospace;font-size:10px;color:var(--muted);text-align:right;padding-top:2px;}
  .tl-dot{width:12px;height:12px;border-radius:50%;margin-top:3px;flex-shrink:0;border:2px solid rgba(255,255,255,0.15);}
  .tl-event{font-weight:600;font-size:12px;margin-bottom:2px;}
  .tl-desc{font-size:11px;color:var(--muted);line-height:1.4;}

  /* ── PEER TAB ── */
  .peer-kpi-row{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:22px;}
  .peer-kpi{background:var(--surface2);border-radius:10px;padding:14px 16px;border:1px solid var(--border);}
  .peer-kpi-label{font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:0.8px;margin-bottom:6px;}
  .peer-kpi-val{font-family:'Playfair Display',serif;font-size:20px;font-weight:700;}
  .peer-kpi-sub{font-size:10px;color:var(--muted);margin-top:3px;}
  .peer-grid{display:grid;grid-template-columns:1fr 1fr;gap:22px;margin-bottom:22px;}
  .peer-table-wrap{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:22px;}
  .peer-table{width:100%;border-collapse:collapse;font-size:12px;}
  .peer-table th{font-size:10px;letter-spacing:1px;color:var(--muted);text-transform:uppercase;text-align:left;padding:8px 10px;border-bottom:1px solid var(--border);}
  .peer-table td{padding:11px 10px;border-bottom:1px solid rgba(0,48,135,0.12);vertical-align:middle;}
  .peer-table tr:hover td{background:rgba(0,48,135,0.1);}
  .peer-table tr.icici-row td{background:rgba(243,106,31,0.05);}
  .peer-table tr.icici-row td:first-child{border-left:3px solid var(--icici-orange);}
  .bank-badge{display:inline-flex;align-items:center;gap:7px;font-weight:600;font-size:12px;}
  .bank-dot{width:8px;height:8px;border-radius:50%;flex-shrink:0;}
  .readiness-bar-bg{background:var(--surface2);border-radius:4px;height:6px;width:70px;overflow:hidden;display:inline-block;vertical-align:middle;margin-left:6px;}
  .readiness-bar{height:100%;border-radius:4px;transition:width 0.8s ease;}
  .peer-radar-wrap{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:22px;}
  .peer-insight{background:var(--surface2);border:1px solid rgba(77,142,255,0.3);border-left:3px solid var(--icici-blue-light);border-radius:8px;padding:14px 16px;font-size:12px;line-height:1.7;margin-top:14px;}

  /* ── PLANNER TAB ── */
  .planner-layout{display:grid;grid-template-columns:310px 1fr;gap:22px;}
  .planner-controls{background:var(--surface);border:1px solid var(--border);border-top:2px solid var(--icici-orange);border-radius:14px;padding:22px;display:flex;flex-direction:column;gap:14px;}
  .phase-card{background:var(--surface2);border:1px solid var(--border);border-radius:10px;padding:14px 16px;transition:all 0.25s;}
  .phase-card.phase-active{border-color:var(--icici-orange);box-shadow:0 0 16px rgba(243,106,31,0.12);}
  .phase-header{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:6px;}
  .phase-name{font-size:12px;font-weight:600;line-height:1.3;}
  .phase-cost{font-family:'DM Mono',monospace;font-size:13px;color:var(--icici-orange);font-weight:500;white-space:nowrap;margin-left:8px;}
  .phase-desc{font-size:11px;color:var(--muted);line-height:1.4;margin-bottom:8px;}
  .quarter-btns{display:flex;gap:4px;flex-wrap:wrap;}
  .qbtn{padding:3px 7px;font-size:10px;border-radius:4px;border:1px solid var(--border);background:var(--surface);color:var(--muted);cursor:pointer;font-family:'DM Mono',monospace;transition:all 0.2s;}
  .qbtn.selected{background:rgba(243,106,31,0.2);border-color:var(--icici-orange);color:var(--icici-orange);}
  .qbtn:hover{border-color:rgba(243,106,31,0.3);}
  .planner-right{display:flex;flex-direction:column;gap:18px;}
  .gantt-wrap{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:22px;}
  .gantt-row{display:flex;align-items:center;margin-bottom:8px;}
  .gantt-label{width:110px;flex-shrink:0;font-size:11px;font-weight:500;color:var(--text);}
  .gantt-track{flex:1;height:26px;background:var(--surface2);border-radius:6px;position:relative;overflow:hidden;}
  .gantt-bar{position:absolute;top:3px;height:20px;border-radius:4px;transition:all 0.5s cubic-bezier(0.34,1.1,0.64,1);display:flex;align-items:center;padding:0 8px;font-size:10px;font-weight:600;color:rgba(255,255,255,0.9);white-space:nowrap;overflow:hidden;}
  .gantt-tick-line{position:absolute;top:0;bottom:0;width:1px;background:rgba(0,48,135,0.25);}
  .planner-kpis{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;}
  .planner-kpi{background:var(--surface);border:1px solid var(--border);border-radius:12px;padding:16px 18px;text-align:center;transition:all 0.3s;}
  .planner-kpi-label{font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;margin-bottom:8px;}
  .planner-kpi-val{font-family:'Playfair Display',serif;font-size:22px;font-weight:700;line-height:1;}
  .planner-kpi-sub{font-size:10px;color:var(--muted);margin-top:5px;}
  .planner-breakdown{background:var(--surface);border:1px solid var(--border);border-radius:14px;padding:22px;}
  .pb-row{display:flex;align-items:center;gap:10px;padding:10px 0;border-bottom:1px solid rgba(0,48,135,0.12);}
  .pb-row:last-child{border-bottom:none;}
  .pb-phase{font-size:12px;font-weight:600;flex:1;}
  .pb-timeline{font-family:'DM Mono',monospace;font-size:11px;color:var(--icici-blue-light);width:110px;}
  .pb-cost{font-family:'DM Mono',monospace;font-size:12px;color:var(--good);font-weight:500;width:70px;text-align:right;}
  .pb-status{font-size:10px;padding:2px 10px;border-radius:10px;white-space:nowrap;}
  .pb-status.on-track{background:rgba(0,204,106,0.15);color:var(--good);}
  .pb-status.at-risk{background:rgba(255,176,32,0.15);color:var(--warning);}
  .pb-status.critical{background:rgba(255,61,90,0.15);color:var(--danger);}
  .compliance-bar{display:flex;gap:8px;margin-top:12px;}
  .comp-item{flex:1;padding:10px;background:var(--surface2);border-radius:8px;text-align:center;border:1px solid var(--border);transition:all 0.4s;}
  .comp-item.met{border-color:var(--good);background:rgba(0,204,106,0.08);}
  .comp-item.missed{border-color:var(--danger);background:rgba(255,61,90,0.08);}
  .comp-item.pending{border-color:var(--warning);background:rgba(255,176,32,0.06);}
  .comp-label{font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:0.8px;margin-bottom:4px;}
  .comp-status{font-size:11px;font-weight:600;}

  footer{position:relative;z-index:5;padding:12px 40px;border-top:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;font-size:11px;color:var(--muted);font-family:'DM Mono',monospace;background:rgba(2,12,27,0.9);}
  .footer-left{display:flex;gap:20px;align-items:center;}
  .footer-logo{font-weight:700;color:var(--icici-orange);letter-spacing:2px;font-size:10px;}
  @keyframes fadeUp{from{opacity:0;transform:translateY(12px)}to{opacity:1;transform:translateY(0)}}
  .kpi-card,.controls-panel,.chart-card,.bottom-grid>*,.peer-table-wrap,.peer-radar-wrap,.planner-kpi,.planner-breakdown,.gantt-wrap{animation:fadeUp 0.45s ease both;}
</style>
</head>
<body>
<div class="accent-bar"></div>
<header>
  <div style="display:flex;align-items:center;gap:22px">
    <div class="header-left">
      <div class="icici-logo"><div class="icici-logo-text">ICICI</div><div class="icici-logo-sub">BANK</div></div>
    </div>
    <div><div class="header-title">Quantum Cybersecurity Business Impact Simulator</div><div class="header-sub">Board-Level Simulation · Quantum Co. Consulting · March 2026 · v2.0</div></div>
  </div>
  <div class="header-right">
    <div class="header-tagline">"Hum Hain Na — Quantum-Ready"</div>
    <div class="live-badge"><div class="pulse"></div>LIVE SIM</div>
  </div>
</header>

<nav class="tab-nav">
  <button class="tab-btn active" onclick="switchTab('simulator',this)">📊 Impact Simulator</button>
  <button class="tab-btn" onclick="switchTab('peer',this)">🏦 Peer Comparison <span class="tab-badge">NEW</span></button>
  <button class="tab-btn" onclick="switchTab('planner',this)">🗓️ PQC Phasing Planner <span class="tab-badge">NEW</span></button>
</nav>

<!-- ══ TAB 1: IMPACT SIMULATOR ══ -->
<div id="tab-simulator" class="tab-panel active">
<div class="main">
  <div class="scenario-btns">
    <div class="scen-btn active-danger" onclick="setScenario('breach')" id="scen-breach"><div class="scen-icon">⚠️</div><div>Quantum Breach</div><div class="scen-sub">No PQC action taken</div></div>
    <div class="scen-btn" onclick="setScenario('delayed')" id="scen-delayed"><div class="scen-icon">⏳</div><div>Delayed Response</div><div class="scen-sub">Action in 2029+</div></div>
    <div class="scen-btn" onclick="setScenario('proactive')" id="scen-proactive"><div class="scen-icon">🛡️</div><div>Proactive PQC</div><div class="scen-sub">Action from 2026</div></div>
  </div>
  <div class="section-label orange">Real-Time Business Impact Metrics</div>
  <div class="kpi-strip">
    <div class="kpi-card kpi-blue"><div class="kpi-label">Assets at Risk</div><div class="kpi-value kv-blue">₹21.18T</div><div class="kpi-note">Total standalone FY2025</div></div>
    <div class="kpi-card kpi-danger"><div class="kpi-label">DPDP Penalty Exposure</div><div class="kpi-value kv-danger" id="kpiPenalty">—</div><div class="kpi-note" id="kpiPenaltyNote">Per violation event</div></div>
    <div class="kpi-card kpi-warning"><div class="kpi-label">Market Cap at Risk</div><div class="kpi-value kv-warning" id="kpiMktCap">—</div><div class="kpi-note" id="kpiMktCapNote">Breach-comp calibrated</div></div>
    <div class="kpi-card kpi-orange"><div class="kpi-label">PQC Investment</div><div class="kpi-value kv-orange" id="kpiInvest">₹150 Cr</div><div class="kpi-note" id="kpiInvestNote">3-phase programme</div></div>
    <div class="kpi-card kpi-good"><div class="kpi-label">ROI (Saved ÷ Spent)</div><div class="kpi-value kv-good" id="kpiROI">—</div><div class="kpi-note">Risk avoided ÷ PQC investment</div></div>
  </div>
  <div class="sim-grid">
    <div class="controls-panel">
      <div class="section-label orange" style="margin-bottom:4px">Simulation Controls</div>
      <div><div class="ctrl-label">Q-Day Probability (5 yr) <span class="ctrl-val" id="qDayVal">70%</span></div><input type="range" min="20" max="95" value="70" id="qDaySlider" oninput="updateSim()"></div>
      <div><div class="ctrl-label">HNDL Data Harvested (years) <span class="ctrl-val" id="hndlVal">3 yrs</span></div><input type="range" min="1" max="10" value="3" id="hndlSlider" oninput="updateSim()"></div>
      <div><div class="ctrl-label">Digital Transaction Exposure <span class="ctrl-val" id="txnVal">95%</span></div><input type="range" min="50" max="100" value="95" id="txnSlider" oninput="updateSim()"></div>
      <div><div class="ctrl-label">Regulatory Readiness Score <span class="ctrl-val" id="regVal">28%</span></div><input type="range" min="5" max="100" value="28" id="regSlider" oninput="updateSim()"></div>
      <div><div class="ctrl-label">Customer Trust Erosion Factor <span class="ctrl-val" id="trustVal">0.6×</span></div><input type="range" min="1" max="10" value="6" id="trustSlider" oninput="updateSim()"></div>
      <hr class="divider">
      <div><div class="ctrl-label" style="margin-bottom:9px">Active Attack Vectors</div>
        <div class="toggle-group">
          <div class="toggle-btn on-orange" id="t-hndl" onclick="toggleThreat('hndl',this)">⚛️ HNDL</div>
          <div class="toggle-btn on-orange" id="t-swift" onclick="toggleThreat('swift',this)">🏦 SWIFT</div>
          <div class="toggle-btn on-blue" id="t-api" onclick="toggleThreat('api',this)">🔗 5500+ APIs</div>
          <div class="toggle-btn on-blue" id="t-imobile" onclick="toggleThreat('imobile',this)">📱 iMobile</div>
          <div class="toggle-btn" id="t-atm" onclick="toggleThreat('atm',this)">🏧 ATM/Branch</div>
        </div>
      </div>
      <hr class="divider">
      <div><div class="ctrl-label" style="margin-bottom:9px">Regulatory Pressure</div>
        <div class="toggle-group">
          <div class="toggle-btn on-orange" id="r-dpdp" onclick="toggleReg('dpdp',this)">DPDP 2023</div>
          <div class="toggle-btn on-orange" id="r-rbi" onclick="toggleReg('rbi',this)">RBI Framework</div>
          <div class="toggle-btn on-blue" id="r-dst" onclick="toggleReg('dst',this)">DST 2027</div>
          <div class="toggle-btn" id="r-nist" onclick="toggleReg('nist',this)">NIST PQC</div>
        </div>
      </div>
      <div class="conf-box"><div style="font-size:16px;flex-shrink:0">⚡</div><div id="confText">Loading…</div></div>
    </div>
    <div class="chart-area">
      <div class="chart-card" style="height:260px">
        <div class="chart-title">Segment-Adjusted PAT Projection (₹ Crore) <span id="projLabel">FY26–FY31 · 4-Segment Model</span></div>
        <canvas id="revenueChart" height="185"></canvas>
      </div>
      <div class="chart-card" style="height:215px">
        <div class="chart-title">Cumulative Risk Exposure vs. PQC Investment <span>₹ Crore</span></div>
        <canvas id="riskChart" height="150"></canvas>
      </div>
    </div>
  </div>
  <div class="bottom-grid">
    <div class="chart-card"><div class="section-label" style="margin-bottom:12px">Risk Matrix — Business Objectives</div><table class="risk-table"><thead><tr><th>Threat</th><th>Level</th><th style="min-width:110px">Impact</th></tr></thead><tbody id="riskTableBody"></tbody></table></div>
    <div class="chart-card"><div class="section-label" style="margin-bottom:12px">Financial Impact Breakdown</div><div id="finBreakdown"></div></div>
    <div class="chart-card"><div class="section-label" style="margin-bottom:12px">Quantum Risk Timeline</div><div id="timeline"></div></div>
  </div>
</div>
</div>

<!-- ══ TAB 2: PEER COMPARISON ══ -->
<div id="tab-peer" class="tab-panel">
<div class="main">
  <div class="section-label orange" style="margin-bottom:22px">India's Top Banks — Quantum Readiness Intelligence</div>
  <div class="peer-kpi-row">
    <div class="peer-kpi"><div class="peer-kpi-label">ICICI Readiness Rank</div><div class="peer-kpi-val" style="color:var(--warning)">#3 of 5</div><div class="peer-kpi-sub">Behind HDFC & Kotak</div></div>
    <div class="peer-kpi"><div class="peer-kpi-label">Sector Avg. Readiness</div><div class="peer-kpi-val" style="color:var(--icici-blue-light)">31%</div><div class="peer-kpi-sub">ICICI at 28% — below avg.</div></div>
    <div class="peer-kpi"><div class="peer-kpi-label">First-Mover Gap</div><div class="peer-kpi-val" style="color:var(--icici-orange)">10 pts</div><div class="peer-kpi-sub">vs. Kotak (38%) — closeable</div></div>
    <div class="peer-kpi"><div class="peer-kpi-label">Sector MCap at Risk</div><div class="peer-kpi-val" style="color:var(--danger)" id="sectorMcap">—</div><div class="peer-kpi-sub">If no bank acts by Q-Day</div></div>
  </div>
  <div class="peer-grid">
    <div class="peer-table-wrap">
      <div class="section-label" style="margin-bottom:16px">Quantum Readiness Benchmarking</div>
      <table class="peer-table"><thead><tr><th>Bank</th><th>Q-Readiness</th><th>MCap</th><th>MCap @ Risk</th><th>PQC Est.</th><th>Status</th></tr></thead><tbody id="peerTableBody"></tbody></table>
      <div class="peer-insight" id="peerInsight">Loading…</div>
    </div>
    <div class="peer-radar-wrap">
      <div class="section-label" style="margin-bottom:14px">Multi-Dimension Risk Radar</div>
      <canvas id="radarChart" height="290"></canvas>
    </div>
  </div>
  <div class="chart-card"><div class="chart-title">MCap at Risk — All Banks <span>Calibrated on Equifax (−35%), Capital One (−14%) breach comps · Quantum multiplier 1.8×</span></div><canvas id="peerBarChart" height="110"></canvas></div>
</div>
</div>

<!-- ══ TAB 3: PQC PLANNER ══ -->
<div id="tab-planner" class="tab-panel">
<div class="main">
  <div class="section-label orange" style="margin-bottom:22px">PQC Migration Phasing Planner</div>
  <div class="planner-kpis" id="plannerKpis"></div>
  <div style="height:18px"></div>
  <div class="planner-layout">
    <div class="planner-controls">
      <div class="section-label orange" style="margin-bottom:4px">Phase Configuration</div>
      <div class="phase-card phase-active" id="phaseCard0">
        <div class="phase-header"><span class="phase-name">🔍 Phase 1 — Crypto Inventory</span><span class="phase-cost" id="pCost0">₹12 Cr</span></div>
        <div class="phase-desc">Full cryptographic audit: map all RSA/ECC instances across 5,500+ APIs, core banking, SWIFT, and iMobile.</div>
        <div style="font-size:10px;color:var(--muted);margin-bottom:6px;text-transform:uppercase;letter-spacing:0.8px">Start Quarter</div>
        <div class="quarter-btns" id="qBtns0"></div>
      </div>
      <div class="phase-card" id="phaseCard1">
        <div class="phase-header"><span class="phase-name">🧪 Phase 2 — Hybrid PQC Pilot</span><span class="phase-cost" id="pCost1">₹45 Cr</span></div>
        <div class="phase-desc">Deploy hybrid classical+PQC on iMobile (30M users) and SWIFT corridors. Achieve DST CII 2027 compliance.</div>
        <div style="font-size:10px;color:var(--muted);margin-bottom:6px;text-transform:uppercase;letter-spacing:0.8px">Start Quarter</div>
        <div class="quarter-btns" id="qBtns1"></div>
      </div>
      <div class="phase-card" id="phaseCard2">
        <div class="phase-header"><span class="phase-name">🏗️ Phase 3 — Core Migration</span><span class="phase-cost" id="pCost2">₹63 Cr</span></div>
        <div class="phase-desc">Full PQC rollout across core banking, ATM network, API ecosystem, and corporate treasury systems.</div>
        <div style="font-size:10px;color:var(--muted);margin-bottom:6px;text-transform:uppercase;letter-spacing:0.8px">Start Quarter</div>
        <div class="quarter-btns" id="qBtns2"></div>
      </div>
      <div class="phase-card" id="phaseCard3">
        <div class="phase-header"><span class="phase-name">✅ Phase 4 — Full Deployment</span><span class="phase-cost" id="pCost3">₹30 Cr</span></div>
        <div class="phase-desc">Insurance, wealth management, international corridors, and continuous quantum compliance monitoring.</div>
        <div style="font-size:10px;color:var(--muted);margin-bottom:6px;text-transform:uppercase;letter-spacing:0.8px">Start Quarter</div>
        <div class="quarter-btns" id="qBtns3"></div>
      </div>
      <div class="conf-box"><div style="font-size:16px;flex-shrink:0">🎯</div><div id="plannerConf" style="font-size:12px;line-height:1.5">Select start quarters for each phase to build your migration plan.</div></div>
    </div>
    <div class="planner-right">
      <div class="gantt-wrap">
        <div class="section-label" style="margin-bottom:14px">Migration Gantt Timeline</div>
        <div id="ganttContainer"></div>
        <div style="font-size:10px;color:var(--muted);margin-top:10px;display:flex;gap:16px;font-family:'DM Mono',monospace;">
          <span style="color:var(--icici-orange)">■ ICICI Plan</span>
          <span style="color:var(--warning)">⚡ DST Deadline: Q3 2027</span>
          <span style="color:var(--danger)">⚠ Q-Day Window: 2028–2030</span>
        </div>
      </div>
      <div class="planner-breakdown">
        <div class="section-label" style="margin-bottom:14px">Phase Investment & Status</div>
        <div id="plannerBreakdownRows"></div>
        <hr class="divider" style="margin:14px 0">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:14px">
          <div><div style="font-size:11px;color:var(--muted);margin-bottom:3px">TOTAL INVESTMENT</div><div style="font-family:'Playfair Display',serif;font-size:26px;font-weight:700;color:var(--good)" id="plannerTotal">₹150 Cr</div></div>
          <div style="text-align:center"><div style="font-size:11px;color:var(--muted);margin-bottom:3px">BREACH COST</div><div style="font-family:'DM Mono',monospace;font-size:15px;color:var(--danger)" id="plannerBreachCost">—</div></div>
          <div style="text-align:right"><div style="font-size:11px;color:var(--muted);margin-bottom:3px">PLAN ROI</div><div style="font-family:'Playfair Display',serif;font-size:26px;font-weight:700;color:var(--icici-orange)" id="plannerROI">—</div></div>
        </div>
        <div style="font-size:11px;color:var(--muted);margin-bottom:8px;text-transform:uppercase;letter-spacing:1px">Regulatory Compliance Status</div>
        <div class="compliance-bar" id="complianceBar"></div>
      </div>
    </div>
  </div>
</div>
</div>

<footer>
  <div class="footer-left">
    <span class="footer-logo">ICICI BANK</span>
    <span>© 2026 Quantum Co. Consulting · Confidential</span>
    <span>Sources: ICICI FY2025 AR · RBI · India DST Task Force · Equifax/CapOne breach comps</span>
  </div>
  <span id="footerTime">—</span>
</footer>

<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<script>
// ─── STATE ───────────────────────────────────────────────────
let state = {
  scenario:'breach', qDay:70, hndl:3, txnExp:95, regReady:28, trust:6,
  threats:{hndl:true,swift:true,api:true,imobile:true,atm:false},
  regs:{dpdp:true,rbi:true,dst:true,nist:false}
};

const ICICI_MCAP = 700000; // ₹Cr

// 4-segment PAT model (FY2025 base: ₹47,227 Cr)
const SEGMENTS = [
  {name:'Retail Banking',  share:0.45, growth:0.14, breachHit:{breach:0.35,delayed:0.18,proactive:0}},
  {name:'Corporate',       share:0.30, growth:0.11, breachHit:{breach:0.28,delayed:0.12,proactive:0}},
  {name:'Treasury',        share:0.15, growth:0.08, breachHit:{breach:0.18,delayed:0.08,proactive:0}},
  {name:'Insurance/Wealth',share:0.10, growth:0.18, breachHit:{breach:0.22,delayed:0.10,proactive:0}}
];

// Market cap erosion calibrated from:
// Equifax 2017: -35% in 3 months | Capital One 2019: -14% | Indian bank avg: -8-15%
// Quantum breach severity multiplier = 1.8x (complete historical decryption vs. partial)
function calcMcapErosion(qP, tF, regReady) {
  const base    = 0.08;
  const trustAdj = (tF - 1) * 0.018;
  const regAdj   = (1 - regReady/100) * 0.045;
  const rate     = Math.min((base + trustAdj + regAdj) * 1.8 * qP, 0.28);
  return Math.round(ICICI_MCAP * rate);
}

Chart.defaults.color = '#5a7fa0';
Chart.defaults.font.family = 'DM Sans';

const revenueChart = new Chart(document.getElementById('revenueChart').getContext('2d'), {
  type:'line', data:{labels:[],datasets:[]},
  options:{responsive:true,maintainAspectRatio:false,
    plugins:{legend:{position:'top',labels:{boxWidth:12,font:{size:11}}},tooltip:{mode:'index'}},
    scales:{x:{grid:{color:'rgba(0,48,135,0.12)'},ticks:{font:{size:11}}},
      y:{grid:{color:'rgba(0,48,135,0.12)'},ticks:{font:{size:11},callback:v=>'₹'+Math.round(v).toLocaleString()}}},
    animation:{duration:600,easing:'easeInOutQuart'}}
});

const riskChart = new Chart(document.getElementById('riskChart').getContext('2d'), {
  type:'bar', data:{labels:[],datasets:[]},
  options:{responsive:true,maintainAspectRatio:false,
    plugins:{legend:{position:'top',labels:{boxWidth:12,font:{size:11}}},tooltip:{mode:'index'}},
    scales:{x:{grid:{color:'rgba(0,48,135,0.12)'},stacked:true,ticks:{font:{size:11}}},
      y:{grid:{color:'rgba(0,48,135,0.12)'},stacked:true,ticks:{font:{size:11},callback:v=>'₹'+v.toLocaleString()}}},
    animation:{duration:600}}
});

// ─── FINANCIAL MODEL ─────────────────────────────────────────
function calcMetrics() {
  const {scenario,qDay,hndl,txnExp,regReady,trust,threats,regs} = state;
  const qP = qDay/100, tF = trust/10;

  let tM=0;
  if(threats.hndl)   tM+=0.30;
  if(threats.swift)  tM+=0.25;
  if(threats.api)    tM+=0.15;
  if(threats.imobile)tM+=0.20;
  if(threats.atm)    tM+=0.10;
  let rM=0;
  if(regs.dpdp) rM+=0.35;
  if(regs.rbi)  rM+=0.30;
  if(regs.dst)  rM+=0.20;
  if(regs.nist) rM+=0.15;

  const cR = qP * tM * (1 - regReady/100);
  const years = ['FY26','FY27','FY28','FY29','FY30','FY31'];
  const BASE_PAT = 47227;

  // Segment-based PAT
  const base = years.map((_,yr) =>
    SEGMENTS.reduce((s,seg) => s + BASE_PAT*seg.share*Math.pow(1+seg.growth,yr), 0)
  );

  let scen;
  if(scenario==='breach') {
    scen = years.map((_,yr) => {
      if(yr===0) return BASE_PAT;
      return SEGMENTS.reduce((s,seg) => {
        const g = BASE_PAT*seg.share*Math.pow(1+seg.growth,yr);
        const scale = Math.min(yr*0.3, 1.0);
        return s + Math.max(g*(1 - seg.breachHit.breach*cR*tF*scale), 0);
      }, 0);
    });
  } else if(scenario==='delayed') {
    scen = years.map((_,yr) => {
      return SEGMENTS.reduce((s,seg) => {
        const g = BASE_PAT*seg.share*Math.pow(1+seg.growth,yr);
        const scale = Math.max(0, yr<=3 ? yr*0.12 : (3-yr)*0.05);
        return s + g*(1 - seg.breachHit.delayed*cR*tF*Math.max(scale,0));
      }, 0);
    });
  } else {
    scen = base.map(v => v*1.016);
  }

  // DPDP: ₹250Cr per breach event, per DPDP Act 2023 caps
  const dpdpEvents = regs.dpdp ? Math.max(1, Math.round(hndl*0.7*qP)) : 0;
  const dpdpR = Math.min(dpdpEvents*250*qP, 750);

  // RBI fines: ₹1Cr–₹100Cr + license risk premium
  const rbiR = regs.rbi ? Math.round((40 + 60*qP)*qP) : 0;

  // Reputational churn: 30M iMobile users, avg ₹8,000/yr LTV
  const churnRate = threats.imobile ? 0.075*tF*qP : 0.02*qP;
  const repR = Math.round(30000000*churnRate*8000/10000000);

  const mktCapRisk = calcMcapErosion(qP, tF, regReady);
  const opR = Math.round(350*qP*tM);
  const swiftR = threats.swift ? Math.round(200*qP*0.6) : 0;

  // For ROI, use operational/regulatory costs (MCap erosion is unrealized loss)
  const operationalTotal = dpdpR + rbiR + repR + opR + swiftR;
  const pqcCost = scenario==='proactive' ? 150 : scenario==='delayed' ? 215 : 0;
  const roi = pqcCost>0 ? (operationalTotal/pqcCost).toFixed(1) : '—';

  return {years,base,scen,dpdpR,rbiR,repR,mktCapRisk,opR,swiftR,
          operationalTotal,pqcCost,cR,tM,roi,qP,tF,dpdpEvents};
}

// ─── UPDATE SIMULATOR ────────────────────────────────────────
function updateSim() {
  state.qDay    = +document.getElementById('qDaySlider').value;
  state.hndl    = +document.getElementById('hndlSlider').value;
  state.txnExp  = +document.getElementById('txnSlider').value;
  state.regReady= +document.getElementById('regSlider').value;
  state.trust   = +document.getElementById('trustSlider').value;
  document.getElementById('qDayVal').textContent  = state.qDay+'%';
  document.getElementById('hndlVal').textContent  = state.hndl+' yrs';
  document.getElementById('txnVal').textContent   = state.txnExp+'%';
  document.getElementById('regVal').textContent   = state.regReady+'%';
  document.getElementById('trustVal').textContent = (state.trust/10).toFixed(1)+'×';

  const m = calcMetrics();

  document.getElementById('kpiPenalty').textContent     = '₹'+Math.round(m.dpdpR)+' Cr';
  document.getElementById('kpiPenaltyNote').textContent = m.dpdpEvents+' breach events × ₹250Cr';
  document.getElementById('kpiMktCap').textContent      = '₹'+(m.mktCapRisk>1000?(m.mktCapRisk/1000).toFixed(0)+'K':m.mktCapRisk)+' Cr';
  document.getElementById('kpiMktCapNote').textContent  = Math.round(m.mktCapRisk/ICICI_MCAP*100)+'% of MCap · 1.8× quantum multiplier';
  const investEl = document.getElementById('kpiInvest');
  investEl.textContent = m.pqcCost>0 ? '₹'+m.pqcCost+' Cr' : 'NOT PLANNED';
  investEl.className   = 'kpi-value '+(state.scenario==='proactive'?'kv-good':state.scenario==='delayed'?'kv-warning':'kv-orange');
  document.getElementById('kpiInvestNote').textContent  = state.scenario==='proactive'
    ? 'Audit ₹12 + Pilot ₹45 + Core ₹63 + Deploy ₹30' : state.scenario==='delayed'
    ? 'Rushed migration (+43% vs. proactive)' : 'Reactive est.: ₹350–500 Cr post-breach';
  document.getElementById('kpiROI').textContent = m.roi+(m.roi!=='—'?'×':'');

  // Revenue chart
  const sLabel = state.scenario==='breach'?'Breach Scenario PAT':state.scenario==='delayed'?'Delayed Response PAT':'Proactive PQC PAT';
  const sColor = state.scenario==='breach'?'#F36A1F':state.scenario==='delayed'?'#FFB020':'#00cc6a';
  revenueChart.data.labels   = m.years;
  revenueChart.data.datasets = [
    {label:'Baseline PAT (Segment Model)',data:m.base.map(v=>Math.round(v)),borderColor:'#4d8eff',backgroundColor:'rgba(77,142,255,0.07)',borderWidth:2,fill:true,tension:0.4,pointRadius:4,pointBackgroundColor:'#4d8eff'},
    {label:sLabel,data:m.scen.map(v=>Math.round(v)),borderColor:sColor,backgroundColor:sColor+'18',borderWidth:2.5,fill:true,tension:0.4,pointRadius:4,pointBackgroundColor:sColor,borderDash:state.scenario==='breach'?[5,3]:[]}
  ];
  revenueChart.update();

  riskChart.data.labels   = m.years;
  riskChart.data.datasets = [
    {label:'DPDP Penalties',data:m.years.map((_,i)=>i===0?0:Math.round(m.dpdpR*(i/5))),backgroundColor:'rgba(255,61,90,0.7)',stack:'r'},
    {label:'RBI Non-compliance',data:m.years.map((_,i)=>i===0?0:Math.round(m.rbiR*(i/5))),backgroundColor:'rgba(243,106,31,0.7)',stack:'r'},
    {label:'Reputational Damage',data:m.years.map((_,i)=>i===0?0:Math.round(m.repR*(i/5))),backgroundColor:'rgba(255,176,32,0.7)',stack:'r'},
    {label:'Operational Recovery',data:m.years.map((_,i)=>i===0?0:Math.round(m.opR*(i/5))),backgroundColor:'rgba(0,80,200,0.6)',stack:'r'},
    {label:'PQC Investment',data:m.years.map((_,i)=>i===0?0:-Math.round(m.pqcCost/3*Math.min(i,3))),backgroundColor:'rgba(0,204,106,0.7)',stack:'inv'}
  ];
  riskChart.update();

  // Risk table
  const risks=[
    {n:'RSA-2048 / CRQC',l:'CRITICAL',o:`${state.txnExp}% digital txns at risk`,imp:m.cR*100},
    {n:'HNDL Data Harvest',l:'CRITICAL',o:`₹${Math.round(m.dpdpR)} Cr DPDP — ${m.dpdpEvents} events`,imp:(state.threats.hndl?state.hndl/10:0.05)*100},
    {n:'No PQC Roadmap',l:'HIGH',o:'CII Mandate 2027 deadline',imp:(1-state.regReady/100)*70},
    {n:'API Ecosystem',l:'HIGH',o:'₹2,634 Bn B2B at risk',imp:(state.threats.api?0.7:0.1)*100},
    {n:'iMobile 30M Users',l:'HIGH',o:'Trust & retention loss',imp:(state.threats.imobile?0.65:0.1)*100},
    {n:'ATM/Branch Crypto',l:'MEDIUM',o:'Retail network exposure',imp:(state.threats.atm?0.45:0.15)*100}
  ];
  document.getElementById('riskTableBody').innerHTML=risks.map(r=>{
    const c=r.l==='CRITICAL'?'#ff3d5a':r.l==='HIGH'?'#FFB020':'#4d8eff';
    const pc=r.l==='CRITICAL'?'rp-crit':r.l==='HIGH'?'rp-high':'rp-med';
    return `<tr><td><div style="font-weight:600;font-size:12px">${r.n}</div><div style="font-size:10px;color:var(--muted)">${r.o}</div></td><td><span class="rpill ${pc}">${r.l}</span></td><td><div style="font-size:10px;color:var(--muted);margin-bottom:3px">${Math.round(r.imp)}%</div><div class="ibar-bg"><div class="ibar" style="width:${Math.min(r.imp,100)}%;background:${c}"></div></div></td></tr>`;
  }).join('');

  // Financial breakdown
  const fins=[
    {n:'DPDP Violation Penalties',v:Math.round(m.dpdpR),max:750,c:'#ff3d5a',note:`${m.dpdpEvents} events × ₹250Cr cap · DPDP Act 2023`},
    {n:'RBI Non-Compliance Fines', v:Math.round(m.rbiR),max:200,c:'#F36A1F',note:'Tiered fines + audit cost'},
    {n:'Reputational / Churn Loss',v:Math.round(m.repR),max:2000,c:'#FFB020',note:'30M users × churn rate × LTV model'},
    {n:'Operational Recovery',     v:Math.round(m.opR),max:500,c:'#4d8eff',note:'IR, forensics, re-encryption effort'},
    {n:'SWIFT / Legal Liability',  v:Math.round(m.swiftR),max:300,c:'#003087',note:'Correspondent bank + legal exposure'}
  ];
  document.getElementById('finBreakdown').innerHTML=fins.map(f=>`
    <div class="fin-item">
      <div class="fin-row"><span class="fin-name">${f.n}</span><span class="fin-amt" style="color:${f.c}">₹${f.v.toLocaleString()} Cr</span></div>
      <div class="fin-note-text">${f.note}</div>
      <div class="fin-bar-bg"><div class="fin-bar-fill" style="width:${Math.min(f.v/f.max*100,100)}%;background:${f.c}"></div></div>
    </div>`).join('')+`
    <div class="fin-total"><span style="font-size:12px;font-weight:600">Operational Cost of Inaction</span><span style="font-family:'DM Mono',monospace;font-size:14px;color:var(--danger);font-weight:700">₹${Math.round(m.operationalTotal).toLocaleString()} Cr</span></div>
    <div style="display:flex;justify-content:space-between;align-items:center;padding:4px 0"><span style="font-size:12px;font-weight:600;color:var(--warning)">+ MCap Erosion Risk</span><span style="font-family:'DM Mono',monospace;font-size:13px;color:var(--warning)">₹${(m.mktCapRisk/1000).toFixed(0)}K Cr</span></div>
    <div style="display:flex;justify-content:space-between;align-items:center;padding:4px 0"><span style="font-size:12px;font-weight:600;color:var(--good)">PQC Investment</span><span style="font-family:'DM Mono',monospace;font-size:13px;color:var(--good)">₹${m.pqcCost>0?m.pqcCost:'—'} Cr</span></div>`;

  // Timeline
  const tl=getTimeline(m);
  document.getElementById('timeline').innerHTML=tl.map(t=>`
    <div class="tl-item"><div class="tl-time">${t.time}</div><div class="tl-dot" style="background:${t.color};box-shadow:0 0 6px ${t.color}88"></div>
    <div><div class="tl-event" style="color:${t.color}">${t.event}</div><div class="tl-desc">${t.desc}</div></div></div>`).join('');

  // Confidence
  const conf=document.getElementById('confText');
  if(state.scenario==='proactive'){
    conf.innerHTML=`Proactive: ICICI becomes <strong style="color:var(--good)">India's First Quantum-Resilient Bank</strong>. ₹${m.pqcCost}Cr investment → <strong style="color:var(--good)">${m.roi}× ROI</strong>. MCap erosion: near zero.`;
  } else if(m.cR>0.3){
    conf.innerHTML=`<strong style="color:var(--icici-orange)">CRITICAL.</strong> ${m.dpdpEvents} DPDP events projected. MCap erosion: ₹${(m.mktCapRisk/1000).toFixed(0)}K Cr. PQC ROI available: <strong style="color:var(--icici-orange)">${m.roi}×</strong>.`;
  } else if(m.cR>0.15){
    conf.innerHTML=`<strong style="color:var(--warning)">ELEVATED RISK.</strong> DST CII 2027 deadline at risk. Churn: ₹${Math.round(m.repR)}Cr. ROI: ${m.roi}×.`;
  } else {
    conf.innerHTML=`<strong style="color:var(--good)">MANAGEABLE.</strong> Regulatory readiness improving. Maintain PQC momentum.`;
  }
  document.getElementById('footerTime').textContent='Updated: '+new Date().toLocaleTimeString();
}

function getTimeline(m){
  const s=state.scenario;
  if(s==='breach') return [
    {time:'TODAY',color:'#F36A1F',event:'HNDL Active',desc:`Adversaries harvesting encrypted data (${state.hndl}-yr window)`},
    {time:'2027',color:'#FFB020',event:'DST Deadline Missed',desc:'CII mandate triggers regulatory action'},
    {time:'Q-Day',color:'#ff3d5a',event:'Cryptographic Breach',desc:`RSA-2048 broken — ${state.hndl}yrs decrypted instantly`},
    {time:'Post-Q',color:'#ff3d5a',event:'DPDP Violations',desc:`₹${Math.round(m.dpdpR)} Cr exposure · ${m.dpdpEvents} events`},
    {time:'Post-Q',color:'#ff1744',event:'MCap Erosion',desc:`${Math.round(m.mktCapRisk/ICICI_MCAP*100)}% MCap loss · breach-comp model`}
  ];
  if(s==='delayed') return [
    {time:'TODAY',color:'#FFB020',event:'Risk Accumulating',desc:'HNDL ongoing, no PQC action taken'},
    {time:'2027',color:'#FFB020',event:'Partial Compliance',desc:'Rushed response — 43% costlier'},
    {time:'2029',color:'#4d8eff',event:'PQC Begins (Late)',desc:'Migration starts with legacy complexity'},
    {time:'2031',color:'#00cc6a',event:'Near-Safety',desc:'Most systems secure, reputational gap remains'}
  ];
  return [
    {time:'Q2 2026',color:'#F36A1F',event:'Phase 1 — Inventory',desc:'Cryptographic map & HNDL audit. ₹12 Cr'},
    {time:'Q4 2026',color:'#4d8eff',event:'Phase 2 — Pilot PQC',desc:'iMobile & SWIFT hybrid PQC. ₹45 Cr'},
    {time:'2027 🏆',color:'#F36A1F',event:'First-Mover Status',desc:"India's first Quantum-Resilient Bank"},
    {time:'Q1 2028',color:'#00cc6a',event:'Phase 3 — Core Migration',desc:'All critical systems quantum-safe. ₹63 Cr'},
    {time:'2031+',color:'#00cc6a',event:'Quantum Leadership',desc:'Continuous compliance, NPS uplift, moat'}
  ];
}

function setScenario(s){
  state.scenario=s;
  document.querySelectorAll('.scen-btn').forEach(b=>b.className='scen-btn');
  document.getElementById('scen-'+s).classList.add(s==='breach'?'active-danger':s==='delayed'?'active-delayed':'active-safe');
  updateSim();
}
function toggleThreat(k,el){state.threats[k]=!state.threats[k];el.classList.remove('on-orange','on-blue');if(state.threats[k])el.classList.add(['hndl','swift'].includes(k)?'on-orange':'on-blue');updateSim();}
function toggleReg(k,el){state.regs[k]=!state.regs[k];el.classList.remove('on-orange','on-blue');if(state.regs[k])el.classList.add(['dpdp','rbi'].includes(k)?'on-orange':'on-blue');updateSim();}

// ─── PEER COMPARISON ─────────────────────────────────────────
const PEERS=[
  {name:'ICICI Bank',color:'#F36A1F',mcap:700000,readiness:28,digital:95,pqcEst:150,isIcici:true},
  {name:'HDFC Bank', color:'#005BAA',mcap:1200000,readiness:35,digital:92,pqcEst:220},
  {name:'SBI',       color:'#22577A',mcap:750000, readiness:22,digital:78,pqcEst:380},
  {name:'Axis Bank', color:'#97144D',mcap:350000, readiness:31,digital:88,pqcEst:130},
  {name:'Kotak Bank',color:'#ED3237',mcap:360000, readiness:38,digital:85,pqcEst:110}
];

let radarChart=null, peerBarChart=null;

function updatePeerComparison(){
  const qP=state.qDay/100, tF=state.trust/10;

  const mktRisks=PEERS.map(p=>{
    const base=0.08+(1-p.readiness/100)*0.04;
    return Math.round(p.mcap*Math.min(base*1.8*qP,0.28));
  });
  const sectorTotal=mktRisks.reduce((s,v)=>s+v,0);
  document.getElementById('sectorMcap').textContent='₹'+(sectorTotal/1000).toFixed(0)+'K Cr';

  document.getElementById('peerTableBody').innerHTML=PEERS.map((p,i)=>{
    const risk=mktRisks[i];
    const riskPct=(risk/p.mcap*100).toFixed(1);
    const rc=p.readiness>=35?'var(--good)':p.readiness>=28?'var(--warning)':'var(--danger)';
    return `<tr class="${p.isIcici?'icici-row':''}">
      <td><div class="bank-badge"><div class="bank-dot" style="background:${p.color}"></div>${p.name}${p.isIcici?' ★':''}</div></td>
      <td><span style="font-family:'DM Mono',monospace;font-size:11px;color:${rc}">${p.readiness}%</span>
          <div class="readiness-bar-bg"><div class="readiness-bar" style="width:${p.readiness}%;background:${rc}"></div></div></td>
      <td style="font-family:'DM Mono',monospace;font-size:11px">₹${(p.mcap/100000).toFixed(1)}L Cr</td>
      <td style="font-size:11px"><span style="font-family:'DM Mono',monospace;color:var(--warning)">₹${(risk/1000).toFixed(0)}K Cr</span><br><span style="font-size:10px;color:var(--muted)">${riskPct}%</span></td>
      <td style="font-family:'DM Mono',monospace;font-size:11px;color:var(--good)">₹${p.pqcEst} Cr</td>
      <td><span class="rpill ${p.readiness>=35?'rp-med':p.readiness>=28?'rp-high':'rp-crit'}">${p.readiness>=35?'ADEQUATE':p.readiness>=28?'AT RISK':'EXPOSED'}</span></td>
    </tr>`;
  }).join('');

  const leader=PEERS.reduce((a,b)=>a.readiness>b.readiness?a:b);
  const icici=PEERS.find(p=>p.isIcici);
  document.getElementById('peerInsight').innerHTML=
    `<strong>${leader.name}</strong> leads at ${leader.readiness}% readiness — <strong style="color:var(--icici-orange)">${leader.readiness-icici.readiness} pts ahead of ICICI</strong>. 
    At ${state.qDay}% Q-Day probability, sector-wide MCap erosion totals <strong style="color:var(--danger)">₹${(sectorTotal/1000).toFixed(0)}K Cr</strong>. 
    ICICI's ₹150Cr proactive investment is the <strong>lowest cost among all peers</strong> — reflecting its API-first, modern architecture. Acting now secures <strong style="color:var(--good)">first-mover brand advantage</strong> in a sector where no bank has yet acted.`;

  // Radar
  if(radarChart) radarChart.destroy();
  radarChart=new Chart(document.getElementById('radarChart').getContext('2d'),{
    type:'radar',
    data:{
      labels:['Q-Readiness','Digital Safety','Regulatory Posture','Cost Efficiency','First-Mover Potential','Infrastructure'],
      datasets:PEERS.map(p=>{
        const costEff=Math.round((1-p.pqcEst/500)*100);
        const fm=p.readiness>=35?85:p.readiness>=30?62:42;
        return {
          label:p.name,
          data:[p.readiness, Math.round(p.readiness*0.9+5), Math.round(p.readiness*0.85), costEff, fm, Math.round(p.readiness*0.95+4)],
          borderColor:p.color, backgroundColor:p.color+'20', borderWidth:p.isIcici?2.5:1.5,
          pointBackgroundColor:p.color, pointRadius:p.isIcici?4:3
        };
      })
    },
    options:{responsive:true,maintainAspectRatio:false,
      plugins:{legend:{position:'bottom',labels:{boxWidth:10,font:{size:10},padding:10}}},
      scales:{r:{min:0,max:100,grid:{color:'rgba(0,48,135,0.2)'},angleLines:{color:'rgba(0,48,135,0.2)'},
        pointLabels:{font:{size:10},color:'#5a7fa0'},ticks:{display:false}}},
      animation:{duration:600}}
  });

  // Bar chart
  if(peerBarChart) peerBarChart.destroy();
  peerBarChart=new Chart(document.getElementById('peerBarChart').getContext('2d'),{
    type:'bar',
    data:{
      labels:PEERS.map(p=>p.name),
      datasets:[{label:'MCap at Risk (₹K Cr)',data:mktRisks.map(v=>Math.round(v/1000)),
        backgroundColor:PEERS.map(p=>p.color+'bb'),borderColor:PEERS.map(p=>p.color),
        borderWidth:PEERS.map(p=>p.isIcici?2:1),borderRadius:6}]
    },
    options:{responsive:true,maintainAspectRatio:false,
      plugins:{legend:{display:false},tooltip:{callbacks:{label:c=>`₹${c.raw}K Cr at risk`}}},
      scales:{x:{grid:{color:'rgba(0,48,135,0.1)'},ticks:{font:{size:11}}},
        y:{grid:{color:'rgba(0,48,135,0.1)'},ticks:{font:{size:11},callback:v=>'₹'+v+'K Cr'}}},
      animation:{duration:600}}
  });
}

// ─── PQC PLANNER ─────────────────────────────────────────────
const QUARTERS=['Q2\'26','Q3\'26','Q4\'26','Q1\'27','Q2\'27','Q3\'27','Q4\'27','Q1\'28','Q2\'28','Q3\'28','Q4\'28','Q1\'29'];
const PHASE_DURATIONS=[2,3,4,3];
const PHASE_BASE=[12,45,63,30];
const PHASE_COLORS=['#F36A1F','#4d8eff','#00cc6a','#a855f7'];
const PHASE_SHORT=['Inventory','Pilot PQC','Core Migration','Full Deploy'];
let plannerState={starts:[0,2,5,9]};

function getPhaseCost(i,startQ){
  return Math.round(PHASE_BASE[i]*(1+Math.max(0,startQ-i*2)*0.04));
}

function initPlanner(){
  [0,1,2,3].forEach(i=>{
    const c=document.getElementById('qBtns'+i);
    c.innerHTML='';
    QUARTERS.forEach((q,qi)=>{
      const b=document.createElement('div');
      b.className='qbtn'+(qi===plannerState.starts[i]?' selected':'');
      b.textContent=q;
      b.onclick=()=>setPhaseStart(i,qi);
      c.appendChild(b);
    });
  });
  updatePlanner();
}

function setPhaseStart(phaseIdx,qi){
  plannerState.starts[phaseIdx]=qi;
  document.getElementById('qBtns'+phaseIdx).querySelectorAll('.qbtn').forEach((b,j)=>{
    b.className='qbtn'+(j===qi?' selected':'');
  });
  [0,1,2,3].forEach(i=>document.getElementById('phaseCard'+i).classList.toggle('phase-active',i===phaseIdx));
  updatePlanner();
}

function updatePlanner(){
  const m=calcMetrics();
  const totalCost=[0,1,2,3].reduce((s,i)=>s+getPhaseCost(i,plannerState.starts[i]),0);
  const breachCost=Math.round(m.operationalTotal);
  const roi=(breachCost/totalCost).toFixed(1);

  [0,1,2,3].forEach(i=>{document.getElementById('pCost'+i).textContent='₹'+getPhaseCost(i,plannerState.starts[i])+' Cr';});

  // Coverage
  const ph3End=plannerState.starts[2]+PHASE_DURATIONS[2];
  const cov=ph3End<=8?94:ph3End<=10?72:ph3End<=11?50:30;

  document.getElementById('plannerKpis').innerHTML=`
    <div class="planner-kpi" style="border-color:rgba(0,204,106,0.3)"><div class="planner-kpi-label">Total Investment</div><div class="planner-kpi-val" style="color:var(--good)">₹${totalCost} Cr</div><div class="planner-kpi-sub">All 4 phases</div></div>
    <div class="planner-kpi" style="border-color:rgba(255,61,90,0.2)"><div class="planner-kpi-label">Breach Cost Avoided</div><div class="planner-kpi-val" style="color:var(--danger)">₹${breachCost.toLocaleString()} Cr</div><div class="planner-kpi-sub">Operational risk exposure</div></div>
    <div class="planner-kpi" style="border-color:rgba(243,106,31,0.3)"><div class="planner-kpi-label">Plan ROI</div><div class="planner-kpi-val" style="color:var(--icici-orange)">${roi}×</div><div class="planner-kpi-sub">Saved ÷ Invested</div></div>
    <div class="planner-kpi" style="border-color:rgba(77,142,255,0.25)"><div class="planner-kpi-label">Risk Coverage</div><div class="planner-kpi-val" style="color:var(--icici-blue-light)">${cov}%</div><div class="planner-kpi-sub">Systems protected by Q-Day</div></div>`;

  // Gantt
  renderGantt();

  // Breakdown rows
  const statuses=[0,1,2,3].map(i=>{
    const end=plannerState.starts[i]+PHASE_DURATIONS[i];
    if(i===1&&end>5) return 'at-risk';
    if(i<=2&&end>9)  return 'critical';
    return 'on-track';
  });
  document.getElementById('plannerBreakdownRows').innerHTML=[0,1,2,3].map(i=>{
    const s=plannerState.starts[i];
    const e=Math.min(s+PHASE_DURATIONS[i]-1,QUARTERS.length-1);
    const sl=statuses[i]==='on-track'?'On Track':statuses[i]==='at-risk'?'DST Risk':'Q-Day Risk';
    return `<div class="pb-row">
      <div style="width:10px;height:10px;border-radius:50%;background:${PHASE_COLORS[i]};flex-shrink:0"></div>
      <div class="pb-phase">${PHASE_SHORT[i]}</div>
      <div class="pb-timeline">${QUARTERS[s]} → ${QUARTERS[e]}</div>
      <div class="pb-cost">₹${getPhaseCost(i,s)} Cr</div>
      <div class="pb-status ${statuses[i]}">${sl}</div>
    </div>`;
  }).join('');

  document.getElementById('plannerTotal').textContent='₹'+totalCost+' Cr';
  document.getElementById('plannerBreachCost').textContent='₹'+breachCost.toLocaleString()+' Cr';
  document.getElementById('plannerROI').textContent=roi+'×';

  // Compliance
  const ph2End=plannerState.starts[1]+PHASE_DURATIONS[1];
  const dstMet=ph2End<=5, rbiMet=ph2End<=6, qdOk=ph3End<=8;
  document.getElementById('complianceBar').innerHTML=`
    <div class="comp-item ${dstMet?'met':'missed'}"><div class="comp-label">DST CII 2027</div><div class="comp-status" style="color:${dstMet?'var(--good)':'var(--danger)'}">${dstMet?'✓ MET':'✗ MISSED'}</div></div>
    <div class="comp-item ${rbiMet?'met':'pending'}"><div class="comp-label">RBI Mandate</div><div class="comp-status" style="color:${rbiMet?'var(--good)':'var(--warning)'}">${rbiMet?'✓ MET':'⚠ PARTIAL'}</div></div>
    <div class="comp-item ${qdOk?'met':'missed'}"><div class="comp-label">Pre-Q-Day Ready</div><div class="comp-status" style="color:${qdOk?'var(--good)':'var(--danger)'}">${qdOk?'✓ SAFE':'✗ EXPOSED'}</div></div>
    <div class="comp-item pending"><div class="comp-label">NIST PQC</div><div class="comp-status" style="color:var(--warning)">⏳ IN PLAN</div></div>`;

  const allMet=dstMet&&rbiMet&&qdOk;
  document.getElementById('plannerConf').innerHTML=allMet
    ?`<strong style="color:var(--good)">Optimal Plan.</strong> All deadlines met. ₹${totalCost}Cr investment → <strong style="color:var(--good)">${roi}× ROI</strong>.`
    :`<strong style="color:var(--warning)">Adjust plan.</strong>${!dstMet?' Phase 2 must end by Q3\'27 for DST compliance.':''}${!qdOk?' Phase 3 must end by Q2\'28 to be pre-Q-Day safe.':''}`;
}

function renderGantt(){
  const N=QUARTERS.length;
  const dstIdx=5, qdStart=8, qdEnd=11;

  let html=`<div style="position:relative">
    <div style="display:flex;padding-left:112px;margin-bottom:6px">
      ${QUARTERS.map(q=>`<div style="flex:1;font-size:9px;color:var(--muted);font-family:'DM Mono',monospace;text-align:center">${q}</div>`).join('')}
    </div>
    <div style="position:absolute;top:0;left:112px;right:0;bottom:0;pointer-events:none">
      <div style="position:absolute;left:${dstIdx/N*100}%;top:0;bottom:0;width:1px;border-left:1px dashed rgba(255,176,32,0.5)"></div>
      <div style="position:absolute;left:${qdStart/N*100}%;width:${(qdEnd-qdStart)/N*100}%;top:0;bottom:0;background:rgba(255,61,90,0.06);border-left:1px dashed rgba(255,61,90,0.45)"></div>
    </div>`;

  [0,1,2,3].forEach(i=>{
    const s=plannerState.starts[i], d=PHASE_DURATIONS[i];
    const left=(s/N*100).toFixed(1), width=(d/N*100).toFixed(1);
    html+=`<div class="gantt-row">
      <div class="gantt-label">${PHASE_SHORT[i]}</div>
      <div class="gantt-track">
        ${QUARTERS.map((_,qi)=>`<div class="gantt-tick-line" style="left:${qi/N*100}%"></div>`).join('')}
        <div class="gantt-bar" style="left:${left}%;width:${width}%;background:${PHASE_COLORS[i]}88;border:1px solid ${PHASE_COLORS[i]}">${PHASE_SHORT[i]}</div>
      </div>
    </div>`;
  });

  html+='</div>';
  document.getElementById('ganttContainer').innerHTML=html;
}

// ─── TAB SWITCHING ───────────────────────────────────────────
function switchTab(tab, btn){
  document.querySelectorAll('.tab-panel').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('tab-'+tab).classList.add('active');
  btn.classList.add('active');
  if(tab==='peer')    updatePeerComparison();
  if(tab==='planner') updatePlanner();
}

// ─── INIT ────────────────────────────────────────────────────
updateSim();
initPlanner();
setInterval(()=>document.getElementById('footerTime').textContent='Updated: '+new Date().toLocaleTimeString(),5000);
</script>
</body>
</html>
