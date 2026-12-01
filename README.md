<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<title>Report Operation - ITBL Report Regenerator</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
:root{--primary:#e3b400;--primary-dark:#b58b00;--dark:#202b45;--muted:#718096;--border:#e1e7f0;--background:#f7f8fc;--success:#16834a;--danger:#d04444;--warning:#c58a00;--yellow-light:#fff8d9;color-scheme:light}
*{box-sizing:border-box;font-family:'Times New Roman',Times,serif!important}
body{margin:0;background:var(--background);color:var(--dark);font-size:15px}
button,input,select,textarea{font:inherit}
.app{display:flex;min-height:100vh}
.sidebar{width:220px;background:#fff;border-right:1px solid var(--border);padding:24px 14px;flex-shrink:0}
.brand{color:#202b45;font-size:19px;font-weight:800;line-height:1.4;margin:0 10px 35px;border-left:5px solid var(--primary);padding-left:10px}
.nav{padding:13px 12px;border-radius:8px;margin-bottom:5px;color:#586780;cursor:pointer}
.nav.active{background:var(--yellow-light);color:#8c6a00;font-weight:bold;border-left:3px solid var(--primary)}
.main{flex:1;min-width:0}
.home-dashboard{min-height:calc(100vh - 78px);padding:clamp(24px,5vw,70px);display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;background:linear-gradient(135deg,#fffdf2 0%,#f4f7fc 55%,#fff8d9 100%)}
.home-branding{width:min(100%,1000px);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:18px;text-align:center}
.home-logo{width:min(300px,80vw);max-height:125px;object-fit:contain;display:block}
.home-branding h1{font-size:clamp(25px,3vw,42px);margin:0;color:#202b45}
.home-time{background:#202b45;color:#fff;border:2px solid var(--primary);border-radius:14px;padding:15px 22px;min-width:220px}
.home-time strong{display:block;font-size:25px;margin:5px 0}
.home-time span{display:block;font-size:12px;margin-top:4px;color:#dce2ed}
.home-time .clock-label{color:#ffdf63;font-size:10px}
.home-welcome{font-size:clamp(20px,2.4vw,30px);font-weight:700;color:#927000;margin:42px 0 0}
.topbar{background:white;border-bottom:1px solid var(--border);padding:14px 25px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.clock-wrap{background:#202b45;color:white;border:2px solid var(--primary);border-radius:12px;padding:9px 15px;min-width:235px;text-align:center;box-shadow:0 3px 10px rgba(0,0,0,.10)}
.clock-label{display:block;color:#ffdf63;font-size:10px;font-weight:bold;letter-spacing:1.5px;margin-bottom:5px}
.clock-main{font-size:20px;font-weight:bold;letter-spacing:1px}
.clock-sub{display:block;color:#dce2ed;font-size:11px;margin-top:4px}
.tabs{background:white;border-bottom:1px solid var(--border);display:flex;gap:25px;padding:15px 25px;overflow-x:auto}
.tabs span{white-space:nowrap;color:#65728a;cursor:pointer}
.tabs .active{color:#927000;font-weight:bold;border-bottom:3px solid var(--primary);padding-bottom:10px}
.content{max-width:1350px;margin:auto;padding:25px}
.page-title{font-size:25px;margin:0 0 22px}
.card{background:white;border:1px solid var(--border);border-radius:12px;margin-bottom:20px;overflow:hidden;box-shadow:0 3px 12px rgba(30,50,90,.035)}
.card-title{padding:17px 22px;border-bottom:1px solid #edf0f5;border-left:4px solid var(--primary);font-weight:bold;font-size:15px;display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.card-body{padding:22px}
.card-body.compact{padding:12px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.field label{display:block;margin-bottom:8px;color:var(--muted);font-size:12px;font-weight:bold}
.field input,.field select{width:100%;padding:12px;border:1px solid #ccd5e4;border-radius:7px;background:white;color:var(--dark)}
.field input:focus,.field select:focus{outline:none;border-color:var(--primary-dark);box-shadow:0 0 0 3px rgba(227,180,0,.14)}
.upload-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.upload-box{text-align:center;padding:25px 18px;border:1px dashed #bdc9dd;border-radius:10px;background:#fffdf4}
.upload-box h3{margin:0 0 10px}
.upload-box input{width:100%;margin-top:12px}
.file-status{color:var(--muted);font-size:12px;margin-top:12px;overflow-wrap:anywhere}
.file-status.ok{color:var(--success);font-weight:bold}
.btn{padding:11px 16px;border:none;border-radius:7px;background:var(--primary);color:#202b45;font-weight:bold;cursor:pointer;transition:.2s}
.btn:hover{background:#f0c72c;transform:translateY(-1px)}
.btn.secondary{background:#edf0f7;color:#34425e}
.btn.secondary:hover{background:#fff0b8}
.btn.secondary.done{background:#e4f5eb;color:var(--success)}
.btn.small{padding:8px 12px;font-size:11px}
.actions{display:flex;flex-wrap:wrap;gap:9px;margin-top:15px}
.status-message{color:var(--muted);margin:15px 0 0;line-height:1.5}
.small-note{color:var(--muted);font-size:12px;line-height:1.6}
.report{background:white;color:#1c2433;padding:32px;border:1px solid #e0e5ed}
.report-header{display:flex;justify-content:space-between;align-items:center;gap:15px;margin-bottom:25px}
.report-logo{max-width:180px;max-height:55px;object-fit:contain}
.report-company{color:#63718a;font-size:12px;letter-spacing:1.5px;font-weight:bold}
.report h2{font-family:Georgia,serif;font-size:34px;font-weight:normal;margin:0 0 10px}
.period{color:#77839a;font-size:14px;margin-bottom:25px;overflow-wrap:anywhere}
.summary{display:flex;flex-wrap:wrap;gap:28px;margin:22px 0;font-family:monospace;font-size:16px}
.summary strong{color:#1d2d4b}
.report table{width:100%;border-collapse:collapse;font-family:monospace}
.report th,.report td{padding:12px;border:1px solid #d8deea;text-align:left}
.report th{background:#fff2b8;font-weight:bold}
.report td:nth-child(3),.report th:nth-child(3),.report td:nth-child(4),.report th:nth-child(4){text-align:right}
.report td:nth-child(4){color:#927000;font-weight:bold}
.report-meta{margin-top:28px;padding-top:15px;border-top:2px solid #e7c54e;font-family:monospace;font-weight:bold;line-height:2;overflow-wrap:anywhere}
.report-status{color:var(--success)}
/* 4xx/5xx report text: monospace + white-space:pre keeps ":" aligned, format never breaks */
.http-report-text{font-family:'Courier New',Consolas,monospace!important;font-size:14px;line-height:1.7;white-space:pre;overflow-x:auto;background:#fffdf4;color:#1c2433;padding:28px;border:1px solid #e0e5ed;border-radius:8px;margin:0}
.empty-row{text-align:center!important;color:#8993a5}
.reporter-grid{display:grid;grid-template-columns:repeat(6,minmax(0,1fr));gap:6px}
.reporter-item{display:flex;align-items:center;gap:5px;padding:5px;border:1px solid var(--border);border-radius:8px;background:#fff}
.reporter-item.selected{background:var(--yellow-light);border-color:var(--primary-dark)}
.reporter-item input[type=checkbox]{width:17px;height:17px;accent-color:#c49a00;flex-shrink:0;cursor:pointer}
.reporter-item input[type=text]{width:100%;min-width:0;padding:5px;border:1px solid #d6dce6;border-radius:6px;font-size:12px}
.dashboard-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:12px}
.stat-card{padding:16px;border:1px solid var(--border);border-top:4px solid var(--primary);border-radius:9px;background:#fff}
.stat-card small{display:block;color:var(--muted);font-size:11px;font-weight:bold}
.stat-card strong{display:block;margin-top:8px;font-size:25px}
.stat-card.success{border-top-color:var(--success)}
.stat-card.error{border-top-color:var(--danger)}
.stat-card.warning{border-top-color:var(--warning)}
.flow-wrap{display:flex;flex-direction:column;gap:8px;width:100%}
.frow{display:flex;align-items:center;gap:10px;flex-wrap:wrap;padding:8px 10px;border:1px solid var(--border);border-radius:8px;background:#fff;font-size:12px;text-align:left}
.fname{font-weight:bold;min-width:84px}
.fsteps{display:flex;align-items:center;gap:5px}
.fnode{padding:3px 9px;border-radius:14px;background:#edf0f7;color:#8993a5;font-size:11px;font-weight:bold;white-space:nowrap}
.fnode.on{background:#e4f5eb;color:var(--success)}
.farrow{color:#b0b8c6;font-style:normal}
.fchips{display:flex;gap:6px;flex-wrap:wrap;margin-left:auto;align-items:center}
.fchip{padding:2px 8px;border-radius:6px;background:#f7f8fc;font-size:11px}
.fchip small{color:var(--muted);margin-right:4px}
.fchip.good b{color:var(--success)}.fchip.warn b{color:var(--warning)}.fchip.bad b{color:var(--danger)}
.fpill{padding:3px 10px;border-radius:14px;border:1px solid;font-size:11px;font-weight:bold}
.ffile{display:block;font-weight:normal;color:#8993a5;font-size:10px;max-width:150px;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.home-graphs{display:grid;grid-template-columns:repeat(auto-fit,minmax(270px,1fr));gap:10px;width:100%;max-width:900px;margin-top:12px;text-align:left}
.gcard{background:#fff;border:1px solid var(--border);border-radius:9px;padding:10px 12px}
.gcard h4{margin:0 0 8px;font-size:13px;color:#202b45}
.gb{margin-bottom:6px}
.gl{display:flex;justify-content:space-between;font-size:11px;margin-bottom:2px;gap:8px}
.gt{height:9px;background:#edf0f7;border-radius:5px;overflow:hidden}
.gt div{height:100%;border-radius:5px}
.gs{display:flex;height:16px;border-radius:6px;overflow:hidden;background:#edf0f7}
.gleg{display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap;font-size:11px;margin-top:5px;font-weight:bold}
.gempty{font-size:11px;color:#8993a5}
.home-flow{margin-top:26px;max-width:900px}
@media(max-width:950px){.dashboard-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:850px){.sidebar{display:none}.content{padding:14px}.grid,.upload-grid{grid-template-columns:1fr}.report{padding:18px}.report h2{font-size:25px}.report th,.report td{padding:8px 5px;font-size:11px}.summary{gap:13px;font-size:13px}.clock-wrap{min-width:200px}}
@media(max-width:560px){.reporter-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}

/* ===== compact size ===== */
body{font-size:13px}
.content{padding:14px}
.page-title{font-size:20px;margin:0 0 12px}
.card{margin-bottom:12px}
.card-title{padding:9px 14px;font-size:13px}
.card-body{padding:12px 14px}
.btn{padding:7px 12px;font-size:12px}
.btn.small{padding:5px 9px;font-size:11px}
.actions{margin-top:9px}
.field label{font-size:11px;margin-bottom:5px}
.field input,.field select{padding:7px 9px;font-size:12px}
.upload-box{padding:12px}
.upload-box h3{font-size:14px;margin:0 0 6px}
.status-message{margin:9px 0 0}
.tabs{padding:9px 20px;gap:18px}
.topbar{padding:8px 20px}
.clock-wrap{padding:5px 12px;min-width:190px}.clock-main{font-size:16px}
.stat-card{padding:10px}.stat-card strong{font-size:20px;margin-top:4px}
.http-report-text{font-size:12px;padding:14px;line-height:1.5}
.reporter-item input[type=text]{font-size:11px;padding:4px}
.home-dashboard{padding:clamp(14px,3vw,36px)}
.home-branding h1{font-size:clamp(20px,2.2vw,30px)}
.home-welcome{font-size:clamp(16px,1.8vw,22px);margin:20px 0 0}
/* ===== OFF-WHITE THEME: off-white background, black text, green = OK, red = error ===== */
:root{--primary:#15803d;--primary-dark:#166534;--dark:#111111;--muted:#555555;--border:#d6d3c8;--background:#f5f3ec;--yellow-light:#e6efe3;--success:#15803d;--danger:#dc2626;--warning:#111111;color-scheme:light}
body{background:#f5f3ec;color:#111}
.sidebar{background:#fbfaf6;border-color:#d6d3c8}
.brand{color:#111;border-left-color:#15803d}
.nav{color:#222}.nav:hover{background:#ecebe3}
.nav.active{background:#e6efe3;color:#111;border-left-color:#15803d}
.topbar,.tabs{background:#fbfaf6;border-color:#d6d3c8;color:#111}
.tabs span{color:#555}.tabs .active{color:#15803d;border-bottom-color:#15803d}
.page-title{color:#111}.page-title span{color:#15803d!important}
.card{background:#fbfaf6;border-color:#d6d3c8;box-shadow:none}
.card-title{border-bottom-color:#e2dfd3;border-left-color:#15803d;color:#111}
.card-body{color:#111}
input[type=text],input:not([type]),select,textarea{background:#fff!important;color:#111!important;border-color:#bdb9aa!important}
input:focus,select:focus,textarea:focus{border-color:#15803d!important;box-shadow:0 0 0 3px rgba(21,128,61,.18)!important;outline:none}
input::placeholder,textarea::placeholder{color:#888}
.field label{color:#444}
.upload-box{background:#fff;border-color:#a9a595}
.upload-box h3{color:#111}
.btn{background:#111;color:#fff}.btn:hover{background:#15803d}
.btn.secondary{background:#e8e6dc;color:#111}.btn.secondary:hover{background:#d9d6c8}
.btn.secondary.done{background:#dcfce7;color:#15803d}
.small-note,.status-message,.file-status{color:#555}
.file-status.ok{color:#15803d}
.reporter-item{background:#fff;border-color:#d6d3c8}
.reporter-item.selected{background:#e6efe3;border-color:#15803d}
.reporter-item input[type=checkbox]{accent-color:#15803d}
.report{background:#faf8f2;color:#111;border-color:#d6d3c8}
.report h2{color:#111}.report-company,.period{color:#444}
.summary strong{color:#111}
.report th{background:#e6e3d6;color:#111}
.report th,.report td{border-color:#cfcbbd}
.report td:nth-child(4){color:#15803d}
.report-meta{border-top-color:#15803d;color:#111}
.http-report-text{background:#faf8f2;color:#111;border-color:#d6d3c8}
.frow,.gcard,.stat-card{background:#fff;border-color:#d6d3c8;color:#111}
.gcard h4,.stat-card small{color:#111}
.stat-card{border-top-color:#111}
.stat-card.error{border-top-color:#15803d}
.stat-card.warning{border-top-color:#dc2626}
.stat-card.success{border-top-color:#111}
.fnode{background:#ecebe4;color:#555}.fnode.on{background:#dcfce7;color:#15803d}
.fchip{background:#f0eee6;color:#111}.fchip small,.ffile{color:#555}
.fchip.good b{color:#15803d}.fchip.warn b{color:#111}.fchip.bad b{color:#dc2626}
.gt,.gs{background:#e7e5dc}
.clock-wrap{background:#fff;color:#111;border-color:#15803d}
.clock-label,.home-time .clock-label{color:#15803d}
.clock-sub{color:#555}
.home-dashboard{background:#f5f3ec;color:#111}
.home-branding h1{color:#111}
.home-welcome{color:#15803d}
.home-time{background:#fff;color:#111;border-color:#15803d}
.home-time span{color:#555}
.dark-dash{background:#fbfaf6;border-color:#d6d3c8}
.dark-dash .card-title{background:#f0eee6;color:#111;border-left-color:#15803d;border-bottom-color:#d6d3c8}
.dark-dash .card-body{background:#fbfaf6;color:#111}
.dark-dash #httpChart div[style*="color:#64748b"]{color:#555!important}
.dark-dash #httpChart div[style*="background:#edf0f7"]{background:#e7e5dc!important}
.dark-dash #httpChart strong,.dark-dash #httpChart span{color:#111}
/* ---- clearer / brighter text inside report boxes (also appears in copied image) ---- */
.report{background:#fff!important;color:#000!important;border:2px solid #9a9686!important}
.report h2{color:#000!important;font-weight:bold!important}
.report-company{color:#000!important;font-weight:800!important}
.period{color:#000!important;font-weight:700!important;font-size:15px!important}
.report .summary,.report .summary *{color:#000!important}
.report .summary{font-size:16px!important;font-weight:600}
.report .summary strong{color:#000!important;font-weight:900!important}
.report table{font-size:15px}
.report th{background:#ffe680!important;color:#000!important;font-weight:900!important;border:1.5px solid #6b6757!important}
.report td{color:#000!important;font-weight:700!important;border:1.5px solid #6b6757!important;background:#fff}
.report td:nth-child(4){color:#0b6b2f!important;font-weight:900!important}
.report-meta{color:#000!important;font-size:15px!important;font-weight:800!important;border-top:3px solid #15803d!important}
.report-status{color:#0b6b2f!important;font-weight:900!important}
.empty-row{color:#333!important}
.stat-card{background:#fff!important;border-color:#9a9686!important}
.stat-card small{color:#000!important;font-size:12px!important;font-weight:800!important}
.stat-card strong{color:#000!important;font-weight:900!important}
.http-report-text{background:#fff!important;color:#000!important;font-weight:700;border:2px solid #9a9686!important}
.small-note,.status-message,.file-status{color:#222!important}
/* ---- DLR report table: box fits the content instead of stretching ---- */
.report{width:fit-content;min-width:min(100%,640px);max-width:100%}
.report table{width:auto;margin-right:auto}
.report td:nth-child(2),.report th:nth-child(2){white-space:nowrap}
.report.no-desc th:nth-child(2),.report.no-desc td:nth-child(2){display:none}
@media(max-width:850px){.report{width:100%;min-width:0}.report table{width:100%}.report td:nth-child(2),.report th:nth-child(2){white-space:normal}}

/* ===== FULL-PAGE FIX: page always fills the whole screen (no side gaps, even inside a GitHub Pages theme) ===== */
html,body{width:100%;max-width:none!important;margin:0!important;padding:0!important;background:#f5f3ec!important;overflow:hidden}
.app{position:fixed;top:0;left:0;right:0;bottom:0;width:100%;height:100%;max-width:none;margin:0;z-index:9000;background:#f5f3ec;overflow-y:auto;overflow-x:hidden;-webkit-overflow-scrolling:touch}
.sidebar{position:sticky;top:0;align-self:flex-start;height:100vh;height:100dvh;overflow-y:auto}
.main{width:100%;min-width:0}
.content{max-width:none!important;width:100%;margin:0!important}
/* ===== MOBILE ===== */
@media(max-width:850px){
  .app{display:block}
  .sidebar{display:none}
  .main{width:100%}
  .content{padding:12px!important}
  .topbar{padding:8px 12px!important}
  .tabs{padding:9px 12px!important;gap:16px!important}
  .clock-wrap{min-width:0!important;width:100%}
  .card-title{padding:9px 12px}
  .card-body{padding:10px 12px}
  .report,.report table{max-width:100%}
  .report{overflow-x:auto}
}
/* ===== UNDER CONSTRUCTION / CONTACT ===== */
.tabs{flex-wrap:wrap;row-gap:8px}
.tabs span{cursor:pointer;white-space:nowrap}
.uc-box{text-align:center;padding:50px 18px!important}
.uc-box h2{margin:8px 0;font-size:24px;color:#15803d}
.uc-icon{font-size:42px}
.contact-body p{margin:8px 0;font-size:15px;overflow-wrap:anywhere}
.contact-body a{color:#15803d;font-weight:bold}
.side-brand{margin:0 4px 22px;padding-bottom:12px;border-bottom:2px solid #15803d;text-align:center}
.side-brand img{width:100%;height:auto;display:block}
.side-brand div{margin-top:8px;font-size:13px;font-weight:bold;color:#111}
.home-dashboard{min-height:100vh;min-height:100dvh;padding-bottom:10px!important}
.kpi-row{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px;width:100%;max-width:900px;margin-top:18px}
.kpi{background:#fff;border:1px solid #d6d3c8;border-radius:9px;padding:10px 12px;text-align:left}
.kpi small{display:block;font-size:10px;color:#555;text-transform:uppercase;letter-spacing:.4px}
.kpi b{display:block;font-size:22px;margin-top:4px;color:#111}
.kpi.good b{color:#15803d}.kpi.bad b{color:#dc2626}
.sect-title{width:100%;max-width:900px;margin:22px 0 8px;text-align:left;font-size:13px;font-weight:800;color:#111;border-left:4px solid #15803d;padding-left:8px}
.livedot{color:#dc2626;font-size:10px;margin-left:8px;animation:livepulse 1.2s infinite}
@keyframes livepulse{50%{opacity:.25}}
.gdonuts{display:flex;gap:14px;justify-content:space-around;flex-wrap:wrap}
.gdonut{text-align:center;font-size:11px;font-weight:bold}
.act{font-size:11px;padding:4px 0;border-bottom:1px dashed #d6d3c8;display:flex;gap:8px}
.act span{color:#15803d;font-weight:bold;white-space:nowrap}
.win{font-size:11px;margin-bottom:6px}.win b{display:block;color:#111}
.imgfb{position:fixed;inset:0;background:rgba(0,0,0,.55);z-index:99999;display:flex;align-items:center;justify-content:center;padding:14px}
.imgfb>div{background:#fff;border:2px solid #15803d;border-radius:12px;padding:14px;max-width:min(96vw,900px);max-height:92vh;overflow:auto}
.imgfb img{max-width:100%;display:block;border:1px solid #ccc;margin:10px 0}
.home-footer{margin-top:auto;padding-top:24px;font-size:10px;color:#555;text-align:center}

/* ---- bold menu, tabs, buttons, titles, labels ---- */
.nav,.tabs span,.btn,button,.card-title,.page-title,.sect-title,.field label,.upload-box h3,.kpi,.kpi *,.stat-card small,.fname,.fnode,.fpill,.win b,.home-welcome,.brand,.clock-label,.small-note b,.file-status,th,label,select,.tabs .active{font-weight:700!important}
</style>
</head>
<body>
<div class="app">

<aside class="sidebar">
    <div class="side-brand"><img data-logo alt="Infozillion Teletech BD logo"></div>
    <div class="nav active" data-view="dashboard" onclick="showDashboard()">Dashboard</div>
    <div class="nav" data-view="shift" onclick="showPage('shift')">Daily Shift Report</div>
    <div class="nav" data-view="r9" onclick="showPage('r9')">9xxx Report</div>
    <div class="nav" data-view="r1" onclick="showPage('r1')">1xxx Report</div>
    <div class="nav" data-view="http" onclick="switchReportTab('http')">4xx/5xx Report</div>
    <div class="nav" data-view="dlr" onclick="switchReportTab('dlr')">DLR Report</div>
    <div class="nav" data-view="delay" onclick="showPage('delay')">Delay Report</div>
    <div class="nav" data-view="mnp" onclick="showPage('mnp')">MNP Status Report</div>
    <div class="nav" data-view="others" onclick="showPage('others')">FAQ</div>
    <div class="nav" data-view="contact" onclick="showPage('contact')">Contact</div>
</aside>

<div class="main">
<header class="topbar">
    <div>Dashboard / <strong>DLR Report</strong></div>
    <div class="clock-wrap">
        <span class="clock-label">BANGLADESH TIME · UTC+6</span>
        <div class="clock-main" id="clock12">--:--:-- --</div>
        <span class="clock-sub" id="clock24">--:--:--</span>
        <span class="clock-sub" id="clockDate"></span>
    </div>
</header>

<div class="tabs">
    <span data-tab="shift" onclick="showPage('shift')">Daily Shift Report</span><span data-tab="r9" onclick="showPage('r9')">9xxx Report</span><span data-tab="r1" onclick="showPage('r1')">1xxx Report</span>
    <span id="tabHttp" onclick="switchReportTab('http')">4xx/5xx Report</span><span id="tabDLR" class="active" onclick="switchReportTab('dlr')">DLR Report</span>
    <span data-tab="delay" onclick="showPage('delay')">Delay Report</span><span data-tab="mnp" onclick="showPage('mnp')">MNP Status Report</span><span data-tab="others" onclick="showPage('others')">FAQ</span><span data-tab="contact" onclick="showPage('contact')">Contact</span>
</div>

<section id="homeDashboard" class="home-dashboard">
  <div class="home-branding">
    <img class="home-logo" data-logo alt="Infozillion Teletech BD logo">
    <div class="home-time"><span class="clock-label">BANGLADESH TIME · UTC+6</span><strong id="homeClock12">--:--:-- --</strong><span id="homeClock24">--:--:--</span><span id="homeClockDate"></span></div>
  </div>
  <p class="home-welcome">Welcome to ITBL</p>
  <div class="kpi-row" id="homeKpis"></div>
  <div class="sect-title">Live Flow Statistics<span class="livedot">● LIVE</span></div>
  <div class="flow-wrap home-flow" id="flowHome" style="margin-top:0"></div>
  <div class="home-graphs" id="homeGraphs"></div>
  <footer class="home-footer">© 2027 Ferdous Rahman, Senior Engineer, Service Assurance Department · Infozillion Teletech BD Ltd.</footer>
</section>

<!-- DAILY SHIFT REPORT : future report generator tool goes inside this section -->
<main class="content extra-page" id="page-shift" data-title="Daily Shift Report" style="display:none">
  <h1 class="page-title">Daily Shift Report</h1>
  <section class="card"><div class="card-body uc-box">
    <div class="uc-icon">🚧</div><h2>Under Construction</h2>
    <p>Daily Shift Report generator is coming soon.</p>
  </div></section>
</main>

<!-- 9XXX REPORT : future report generator tool goes inside this section -->
<main class="content extra-page" id="page-r9" data-title="9xxx Report" style="display:none">
  <h1 class="page-title">9xxx Report</h1>
  <section class="card"><div class="card-body uc-box">
    <div class="uc-icon">🚧</div><h2>Under Construction</h2>
    <p>9xxx Report generator is coming soon.</p>
  </div></section>
</main>

<!-- 1XXX REPORT : future report generator tool goes inside this section -->
<main class="content extra-page" id="page-r1" data-title="1xxx Report" style="display:none">
  <h1 class="page-title">1xxx Report</h1>
  <section class="card"><div class="card-body uc-box">
    <div class="uc-icon">🚧</div><h2>Under Construction</h2>
    <p>1xxx Report generator is coming soon.</p>
  </div></section>
</main>

<!-- DELAY REPORT : future report generator tool goes inside this section -->
<main class="content extra-page" id="page-delay" data-title="Delay Report" style="display:none">
  <h1 class="page-title">Delay Report</h1>
  <section class="card"><div class="card-body uc-box">
    <div class="uc-icon">🚧</div><h2>Under Construction</h2>
    <p>Delay Report generator is coming soon.</p>
  </div></section>
</main>

<!-- MNP STATUS REPORT : future report generator tool goes inside this section -->
<main class="content extra-page" id="page-mnp" data-title="MNP Status Report" style="display:none">
  <h1 class="page-title">MNP Status Report</h1>
  <section class="card"><div class="card-body uc-box">
    <div class="uc-icon">🚧</div><h2>Under Construction</h2>
    <p>MNP Status Report generator is coming soon.</p>
  </div></section>
</main>

<!-- OTHERS : future report generator tool goes inside this section -->
<main class="content extra-page" id="page-others" data-title="FAQ" style="display:none">
  <h1 class="page-title">FAQ</h1>
  <section class="card">
    <div class="card-title"><span>Frequently Asked Questions</span>
      <span id="faqBtns"><button class="btn small" id="faqOpenBtn" onclick="faqOpen()">Open FAQ (Password)</button></span></div>
    <div class="card-body">
      <div id="faqLocked" class="small-note">FAQ is locked. Click <b>Open FAQ (Password)</b> and enter the password.</div>
      <div id="faqPanel" style="display:none">
        <div class="actions" style="margin:0 0 10px;display:flex;gap:8px;flex-wrap:wrap;align-items:center">
          <button class="btn small secondary" onclick="document.execCommand('bold')">B</button>
          <button class="btn small secondary" onclick="document.execCommand('insertUnorderedList')">List</button>
          <button class="btn small" onclick="faqDownloadWord()">Download Word File</button>
          <button class="btn small secondary" onclick="faqLock()">Lock</button>
          <span id="faqState" class="small-note" style="margin:0">Saved automatically</span>
        </div>
        <div id="faqEditor" contenteditable="true" style="min-height:320px;border:1px solid #bdb9aa;border-radius:8px;padding:14px;background:#fff;line-height:1.6;outline:none"></div>
        <p class="small-note" style="margin-top:8px">Admin: type or edit here. Every change is saved automatically in this browser. Use <b>Download Word File</b> to get the FAQ as a Word document.</p>
      </div>
    </div>
  </section>
</main>

<!-- CONTACT -->
<main class="content extra-page" id="page-contact" data-title="Contact" style="display:none">
  <h1 class="page-title">Contact</h1>
  <section class="card">
    <div class="card-title">Service Assurance Team, ITBL</div>
    <div class="card-body contact-body">
      <p><strong>Phone:</strong> <a href="tel:+8801303446670">01303446670</a></p>
      <p><strong>Email:</strong> <a href="mailto:ferdous.frz.it@gmail.com">ferdous.frz.it@gmail.com</a></p>
    </div>
  </section>
</main>

<main class="content" id="reportContent" style="display:none">
<h1 class="page-title" id="pageTitle" style="display:none"></h1>

<!-- REPORTER NAMES -->
<section class="card" id="reporterSection">
    <div class="card-title"><span>Report Prepared By – 11 Persons</span><button class="btn small" onclick="saveSettings()">Save Names</button></div>
    <div class="card-body">
        <div class="reporter-grid" id="reporterGrid"></div>
        <p class="small-note">Select only the person who prepared the report. Names are saved automatically.</p>
    </div>
</section>

<!-- DLR REPORT STATUS -->
<section class="card" id="statusSection">
    <div class="card-title"><span>Report Status</span><button class="btn small" onclick="saveSettings()">Save</button></div>
    <div class="card-body">
        <div class="grid">
            <div class="field"><label>MNO Report Status (editable)</label><input id="dlrStatusMno" type="text" value="Normal" placeholder="Normal / Resolved / Monitoring"></div>
            <div class="field"><label>IPTSP Report Status (editable)</label><input id="dlrStatusIptsp" type="text" value="Normal" placeholder="Normal / Resolved / Monitoring"></div>
        </div>
    </div>
</section>

<!-- STATISTICS FLOW -->
<section class="card" id="statsSection">
    <div class="card-title">Statistics — Live Flow</div>
    <div class="card-body compact"><div class="flow-wrap" id="flowDlr"></div></div>
</section>

<!-- UPLOAD -->
<section class="card">
    <div class="card-title">Upload DLR CSV Files</div>
    <div class="card-body upload-grid">
        <div class="upload-box">
            <h3>DLR MNO</h3>
            <p class="small-note">Upload MNO CSV file</p>
            <input type="file" id="mnoFile" accept=".csv">
            <div class="file-status" id="mnoFileStatus">No file selected</div>
        </div>
        <div class="upload-box">
            <h3>DLR IPTSP</h3>
            <p class="small-note">Upload IPTSP CSV file</p>
            <input type="file" id="iptspFile" accept=".csv">
            <div class="file-status" id="iptspFileStatus">No file selected</div>
        </div>
    </div>
    <div class="card-body" style="padding-top:0">
        <div class="actions" style="margin:0 0 10px"><button class="btn small secondary" id="dlrAdvBtn" onclick="toggleDlrAdv()">View Settings (Report Type / CSV Columns / Mapping)</button></div>
        <div id="dlrAdvanced" style="display:none">
            <div class="field" style="max-width:420px;margin-bottom:14px">
                <label for="dlrDetailMode">Report Type (optional)</label>
                <select id="dlrDetailMode">
                    <option value="with">With error description (default)</option>
                    <option value="without">Without error description</option>
                </select>
            </div>
            <div class="card" style="margin-bottom:14px"><div class="card-title">CSV Columns Used (editable)</div>
                <div class="card-body">
                    <p class="small-note">The report reads data from these CSV columns. If a column name changes in future, add/edit it here (comma separated, case does not matter).</p>
                    <div class="grid">
                        <div class="field"><label>Time column(s) → Start/End time</label><input id="dlrColTime" type="text"></div>
                        <div class="field"><label>Status code column(s)</label><input id="dlrColStatus" type="text"></div>
                    </div>
                    <div class="field" style="margin-top:12px"><label>Message column(s) → used when no status column exists (code is read from the message)</label><input id="dlrColMsg" type="text"></div>
                </div>
            </div>
            <div class="card" style="margin-bottom:14px"><div class="card-title"><span>DLR Error Mapping (editable)</span>
                <span><button class="btn small" onclick="saveDlrSettings()">Save Mapping</button> <button class="btn small secondary" onclick="resetDlrMapping()">Reset Default</button> <button class="btn small secondary" onclick="copyDlrMappingCode()">Copy as Code (Admin)</button></span></div>
                <div class="card-body">
                    <p class="small-note">Format: <b>code=description</b> (one per line). Changes are saved in this browser and the report updates immediately. <b>Admin:</b> to change the default for everyone, click <i>Copy as Code</i> and paste it over <code>DLR_ERROR_DESCRIPTIONS</code> in the file on GitHub.</p>
                    <textarea id="dlrMapping" rows="10" style="width:100%;padding:10px;border:1px solid #ccd5e4;border-radius:7px;font-family:'Courier New',monospace!important;font-size:12px"></textarea>
                </div>
            </div>
        </div>
    </div>
</section>

<!-- GENERATE / EXPORT -->
<section class="card">
    <div class="card-title">Generate and Export Reports</div>
    <div class="card-body">
        <div class="actions">
            <button class="btn" onclick="generateReport('mno')">Generate MNO Report</button>
            <button class="btn" onclick="generateReport('iptsp')">Generate IPTSP Report</button>
        </div>
        <div class="actions">
            <button class="btn secondary" onclick="downloadCSV('mno')">MNO Summary CSV</button>
            <button class="btn secondary" id="copyBtn-mno" onclick="copyImage('mno')">Copy MNO Image</button>
            <button class="btn secondary" onclick="copyDlrText('mno')">Copy MNO Text</button>
        </div>
        <div class="actions">
            <button class="btn secondary" onclick="downloadCSV('iptsp')">IPTSP Summary CSV</button>
            <button class="btn secondary" id="copyBtn-iptsp" onclick="copyImage('iptsp')">Copy IPTSP Image</button>
            <button class="btn secondary" onclick="copyDlrText('iptsp')">Copy IPTSP Text</button>
        </div>
        <p class="small-note" id="workingFiles" style="margin:14px 0 0">Working files: none uploaded yet.</p>
        <p id="message" class="status-message">Upload a CSV file to generate a report.</p>
    </div>
</section>

<!-- HTTP 4xx/5xx REPORT -->
<section class="card" id="httpReportSection" style="display:none">
 <div class="card-title">HTTP 4xx / 5xx Report</div>
 <div class="card-body">
  <p class="small-note">Upload the HTTP 4xx/5xx CSV. Start/end time are read from the time column. Settings below are saved automatically.</p>

  <div class="actions" style="margin:0 0 10px"><button class="btn small secondary" id="httpAdvBtn" onclick="toggleHttpAdv()">View Settings (Report Type / CSV Columns / Mapping)</button></div>
  <div id="httpAdvanced" style="display:none">
  <!-- FIELD 1: Report type -->
  <div class="field" style="max-width:420px;margin-bottom:14px">
    <label for="httpDetailMode">Report Type (optional)</label>
    <select id="httpDetailMode">
      <option value="with">With HTTP code status details (default)</option>
      <option value="without">Without HTTP code status details</option>
    </select>
  </div>

  <!-- FIELD 2: CSV columns (edit here when the CSV column names change) -->
  <div class="card" style="margin-bottom:14px"><div class="card-title">CSV Columns Used (editable)</div>
   <div class="card-body">
    <p class="small-note">The report reads data from these CSV columns. If a column name changes in future, add/edit it here (comma separated, case does not matter).</p>
    <div class="grid">
     <div class="field"><label>Time column(s) → Start/End time</label><input id="httpColTime" type="text"></div>
     <div class="field"><label>Status column(s) → HTTP code (4xx/5xx only)</label><input id="httpColStatus" type="text"></div>
    </div>
    <div class="grid" style="margin-top:12px">
     <div class="field"><label>Operator column(s) → GP, RB, BL...</label><input id="httpColOp" type="text"></div>
     <div class="field"><label>Log/message column(s) → used when no status column exists (HTTP code is read from the log line)</label><input id="httpColMsg" type="text"></div>
    </div>
    <div class="field" style="margin-top:12px"><label>Operators in report (comma separated, report order) – add new operator here</label><input id="httpOperators" type="text"></div>
    <div class="grid" style="margin-top:12px">
     <div class="field"><label>Start time override (optional, e.g. Dec 1, 2026 @ 15:50:00.000)</label><input id="httpStartOv" type="text" placeholder="auto: first log time, seconds = 00"></div>
     <div class="field"><label>End time override (optional)</label><input id="httpEndOv" type="text" placeholder="auto: last log time, seconds = 00"></div>
    </div>
   </div>
  </div>

  <!-- FIELD 3: 4xx/5xx mapping -->
  <div class="card" style="margin-bottom:14px"><div class="card-title"><span>4xx/5xx Mapping (editable)</span>
   <span><button class="btn small" onclick="saveHttpSettings()">Save Mapping</button> <button class="btn small secondary" onclick="resetHttpMapping()">Reset Default</button></span></div>
   <div class="card-body">
    <p class="small-note">Format: <b>code=description</b> (one per line). Description shows in chart/dashboard. Report text shows only the code.</p>
    <textarea id="httpMapping" rows="8" style="width:100%;padding:10px;border:1px solid #ccd5e4;border-radius:7px;font-family:'Courier New',monospace!important;font-size:12px"></textarea>
   </div>
  </div>

  </div>

  <div class="upload-box"><h3>HTTP 4xx / 5xx CSV</h3><input type="file" id="httpFile" accept=".csv"><div class="file-status" id="httpFileStatus">No file selected</div><div class="small-note" id="httpFields" style="margin-top:6px"></div></div>
  <label for="httpReportStatus"><strong>Report Status</strong> (default: Normal; editable):</label><input id="httpReportStatus" type="text" value="Normal" placeholder="Normal" style="max-width:420px;margin:8px 0 14px;width:100%;padding:10px;border:1px solid #ccd5e4;border-radius:7px;display:block">
  <div class="actions"><button class="btn" onclick="generateHTTPReport()">Generate 4xx/5xx Report</button></div>
  <p id="httpMessage" class="status-message">Upload the CSV and click Generate.</p>
  <section class="card dark-dash" style="margin-top:14px"><div class="card-title">4xx/5xx Dashboard — Chart</div><div class="card-body"><div class="dashboard-grid"><div class="stat-card"><small>TOTAL 4xx/5xx HITS</small><strong id="httpTotal">0</strong></div><div class="stat-card error"><small>4xx HITS</small><strong id="http4xx">0</strong></div><div class="stat-card warning"><small>5xx HITS</small><strong id="http5xx">0</strong></div><div class="stat-card success"><small>OPERATORS</small><strong id="httpOperatorsCount">0</strong></div></div><div id="httpChart" style="margin-top:18px;display:grid;gap:10px"></div></div></section>
  <pre id="httpReportPreview" class="http-report-text">Report not generated yet.</pre>
  <div class="actions" id="httpReportExportActions" style="display:none;margin-top:14px"><button class="btn secondary" id="copyHttpBtn" onclick="copyHTTPReport()">Copy Report</button><button class="btn secondary" onclick="downloadHTTPReport()">Download Report TXT</button></div>
 </div>
</section>

<!-- MNO PREVIEW -->
<section class="card">
    <div class="card-title">DLR MNO Report Preview</div>
    <div class="card-body">
        <div class="report" id="mnoReport">
            <div class="report-header">
                <div class="report-company"><span class="company-report-name">Infozillion Teletech BD Ltd.</span>, Service Assurance Department</div>
                <img class="report-logo" data-logo alt="Infozillion Teletech BD logo">
            </div>
            <h2>DLR Report — MNO</h2>
            <div class="period" id="mnoPeriod">Monitoring Window: Not available</div>
            <div class="summary">
                <span>Total: <strong id="mnoTotal">0</strong></span>
                <span>Success: <strong id="mnoSuccess">0</strong></span>
                <span>Error: <strong id="mnoErrors">0</strong></span>
            </div>
            <table>
                <thead><tr><th>Status Code</th><th>Error Description</th><th>Count</th><th>Percentage</th></tr></thead>
                <tbody id="mnoRows"><tr><td colspan="4" class="empty-row">No data loaded</td></tr></tbody>
            </table>
            <div class="report-meta">
                Reporter: <span class="reporter-name">Not specified</span><br>
                Status: <span class="report-status">Normal</span>
            </div>
        </div>
    </div>
</section>

<!-- IPTSP PREVIEW -->
<section class="card">
    <div class="card-title">DLR IPTSP Report Preview</div>
    <div class="card-body">
        <div class="report" id="iptspReport">
            <div class="report-header">
                <div class="report-company"><span class="company-report-name">Infozillion Teletech BD Ltd.</span>, Service Assurance Department</div>
                <img class="report-logo" data-logo alt="Infozillion Teletech BD logo">
            </div>
            <h2>DLR Report — IPTSP</h2>
            <div class="period" id="iptspPeriod">Monitoring Window: Not available</div>
            <div class="summary">
                <span>Total: <strong id="iptspTotal">0</strong></span>
                <span>Success: <strong id="iptspSuccess">0</strong></span>
                <span>Error: <strong id="iptspErrors">0</strong></span>
            </div>
            <table>
                <thead><tr><th>Status Code</th><th>Error Description</th><th>Count</th><th>Percentage</th></tr></thead>
                <tbody id="iptspRows"><tr><td colspan="4" class="empty-row">No data loaded</td></tr></tbody>
            </table>
            <div class="report-meta">
                Reporter: <span class="reporter-name">Not specified</span><br>
                Status: <span class="report-status">Normal</span>
            </div>
        </div>
    </div>
</section>

</main>
</div>
</div>

<script>
/* ============================================================
 * SECTION 0: LOGO
 * Paste your logo data URI between the quotes below, e.g.
 *   const LOGO_SRC="data:image/webp;base64,UklGR...";
 * It is used for the home page and both DLR reports.
 * If left empty, the logo images are simply hidden.
 * ============================================================ */
const LOGO_SRC="data:image/png;base64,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/GMzLdsAADoyaVRYdFhNTDpjb20uYWRvYmUueG1wAAAAAAA8P3hwYWNrZXQgYmVnaW49Iu+7vyIgaWQ9Ilc1TTBNcENlaGlIenJlU3pOVGN6a2M5ZCI/Pgo8eDp4bXBtZXRhIHhtbG5zOng9ImFkb2JlOm5zOm1ldGEvIiB4OnhtcHRrPSJBZG9iZSBYTVAgQ29yZSA1LjYtYzExMSA3OS4xNTgzMjUsIDIwMTUvMDkvMTAtMDE6MTA6MjAgICAgICAgICI+CiAgIDxyZGY6UkRGIHhtbG5zOnJkZj0iaHR0cDovL3d3dy53My5vcmcvMTk5OS8wMi8yMi1yZGYtc3ludGF4LW5zIyI+CiAgICAgIDxyZGY6RGVzY3JpcHRpb24gcmRmOmFib3V0PSIiCiAgICAgICAgICAgIHhtbG5zOnhtcD0iaHR0cDovL25zLmFkb2JlLmNvbS94YXAvMS4wLyIKICAgICAgICAgICAgeG1sbnM6eG1wTU09Imh0dHA6Ly9ucy5hZG9iZS5jb20veGFwLzEuMC9tbS8iCiAgICAgICAgICAgIHhtbG5zOnN0RXZ0PSJodHRwOi8vbnMuYWRvYmUuY29tL3hhcC8xLjAvc1R5cGUvUmVzb3VyY2VFdmVudCMiCiAgICAgICAgICAgIHhtbG5zOmRjPSJodHRwOi8vcHVybC5vcmcvZGMvZWxlbWVudHMvMS4xLyIKICAgICAgICAgICAgeG1sbnM6cGhvdG9zaG9wPSJodHRwOi8vbnMuYWRvYmUuY29tL3Bob3Rvc2hvcC8xLjAvIgogICAgICAgICAgICB4bWxuczp0aWZmPSJodHRwOi8vbnMuYWRvYmUuY29tL3RpZmYvMS4wLyIKICAgICAgICAgICAgeG1sbnM6ZXhpZj0iaHR0cDovL25zLmFkb2JlLmNvbS9leGlmLzEuMC8iPgogICAgICAgICA8eG1wOkNyZWF0b3JUb29sPkFkb2JlIFBob3Rvc2hvcCBDQyAyMDE1IChXaW5kb3dzKTwveG1wOkNyZWF0b3JUb29sPgogICAgICAgICA8eG1wOkNyZWF0ZURhdGU+MjAxOC0wMy0xOVQwODo0NzoyMyswNjowMDwveG1wOkNyZWF0ZURhdGU+CiAgICAgICAgIDx4bXA6TWV0YWRhdGFEYXRlPjIwMTgtMDMtMTlUMDg6NDc6MjQrMDY6MDA8L3htcDpNZXRhZGF0YURhdGU+CiAgICAgICAgIDx4bXA6TW9kaWZ5RGF0ZT4yMDE4LTAzLTE5VDA4OjQ3OjI0KzA2OjAwPC94bXA6TW9kaWZ5RGF0ZT4KICAgICAgICAgPHhtcE1NOkluc3RhbmNlSUQ+eG1wLmlpZDoyMjYxMmZlNC0zOWIwLWU3NDItYjM2YS04ODViYzQyMmVhYTI8L3htcE1NOkluc3RhbmNlSUQ+CiAgICAgICAgIDx4bXBNTTpEb2N1bWVudElEPmFkb2JlOmRvY2lkOnBob3Rvc2hvcDpkYTIxOTc1Yy0yYjFmLTExZTgtYmQyZC1jNzY1NThkYzM1YTM8L3htcE1NOkRvY3VtZW50SUQ+CiAgICAgICAgIDx4bXBNTTpPcmlnaW5hbERvY3VtZW50SUQ+eG1wLmRpZDozZjVhN2RlNi05ZDJiLTlhNDctYjFjNy0xNDdlNDk5NWU0Njc8L3htcE1NOk9yaWdpbmFsRG9jdW1lbnRJRD4KICAgICAgICAgPHhtcE1NOkhpc3Rvcnk+CiAgICAgICAgICAgIDxyZGY6U2VxPgogICAgICAgICAgICAgICA8cmRmOmxpIHJkZjpwYXJzZVR5cGU9IlJlc291cmNlIj4KICAgICAgICAgICAgICAgICAgPHN0RXZ0OmFjdGlvbj5jcmVhdGVkPC9zdEV2dDphY3Rpb24+CiAgICAgICAgICAgICAgICAgIDxzdEV2dDppbnN0YW5jZUlEPnhtcC5paWQ6M2Y1YTdkZTYtOWQyYi05YTQ3LWIxYzctMTQ3ZTQ5OTVlNDY3PC9zdEV2dDppbnN0YW5jZUlEPgogICAgICAgICAgICAgICAgICA8c3RFdnQ6d2hlbj4yMDE4LTAzLTE5VDA4OjQ3OjIzKzA2OjAwPC9zdEV2dDp3aGVuPgogICAgICAgICAgICAgICAgICA8c3RFdnQ6c29mdHdhcmVBZ2VudD5BZG9iZSBQaG90b3Nob3AgQ0MgMjAxNSAoV2luZG93cyk8L3N0RXZ0OnNvZnR3YXJlQWdlbnQ+CiAgICAgICAgICAgICAgIDwvcmRmOmxpPgogICAgICAgICAgICAgICA8cmRmOmxpIHJkZjpwYXJzZVR5cGU9IlJlc291cmNlIj4KICAgICAgICAgICAgICAgICAgPHN0RXZ0OmFjdGlvbj5zYXZlZDwvc3RFdnQ6YWN0aW9uPgogICAgICAgICAgICAgICAgICA8c3RFdnQ6aW5zdGFuY2VJRD54bXAuaWlkOjIyNjEyZmU0LTM5YjAtZTc0Mi1iMzZhLTg4NWJjNDIyZWFhMjwvc3RFdnQ6aW5zdGFuY2VJRD4KICAgICAgICAgICAgICAgICAgPHN0RXZ0OndoZW4+MjAxOC0wMy0xOVQwODo0NzoyNCswNjowMDwvc3RFdnQ6d2hlbj4KICAgICAgICAgICAgICAgICAgPHN0RXZ0OnNvZnR3YXJlQWdlbnQ+QWRvYmUgUGhvdG9zaG9wIENDIDIwMTUgKFdpbmRvd3MpPC9zdEV2dDpzb2Z0d2FyZUFnZW50PgogICAgICAgICAgICAgICAgICA8c3RFdnQ6Y2hhbmdlZD4vPC9zdEV2dDpjaGFuZ2VkPgogICAgICAgICAgICAgICA8L3JkZjpsaT4KICAgICAgICAgICAgPC9yZGY6U2VxPgogICAgICAgICA8L3htcE1NOkhpc3Rvcnk+CiAgICAgICAgIDxkYzpmb3JtYXQ+aW1hZ2UvcG5nPC9kYzpmb3JtYXQ+CiAgICAgICAgIDxwaG90b3Nob3A6Q29sb3JNb2RlPjM8L3Bob3Rvc2hvcDpDb2xvck1vZGU+CiAgICAgICAgIDxwaG90b3Nob3A6SUNDUHJvZmlsZT5zUkdCIElFQzYxOTY2LTIuMTwvcGhvdG9zaG9wOklDQ1Byb2ZpbGU+CiAgICAgICAgIDx0aWZmOk9yaWVudGF0aW9uPjE8L3RpZmY6T3JpZW50YXRpb24+CiAgICAgICAgIDx0aWZmOlhSZXNvbHV0aW9uPjcyMDAwMC8xMDAwMDwvdGlmZjpYUmVzb2x1dGlvbj4KICAgICAgICAgPHRpZmY6WVJlc29sdXRpb24+NzIwMDAwLzEwMDAwPC90aWZmOllSZXNvbHV0aW9uPgogICAgICAgICA8dGlmZjpSZXNvbHV0aW9uVW5pdD4yPC90aWZmOlJlc29sdXRpb25Vbml0PgogICAgICAgICA8ZXhpZjpDb2xvclNwYWNlPjE8L2V4aWY6Q29sb3JTcGFjZT4KICAgICAgICAgPGV4aWY6UGl4ZWxYRGltZW5zaW9uPjM1MDwvZXhpZjpQaXhlbFhEaW1lbnNpb24+CiAgICAgICAgIDxleGlmOlBpeGVsWURpbWVuc2lvbj4xMDI8L2V4aWY6UGl4ZWxZRGltZW5zaW9uPgogICAgICA8L3JkZjpEZXNjcmlwdGlvbj4KICAgPC9yZGY6UkRGPgo8L3g6eG1wbWV0YT4KICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAKICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgIAogICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgICAgCiAgICAgICAgICAgICAgICAgICAgICAgICAgICAKPD94cGFja2V0IGVuZD0idyI/PqavH9AAAAAgY0hSTQAAeiUAAICDAAD5/wAAgOkAAHUwAADqYAAAOpgAABdvkl/FRgAAI5hJREFUeNrsfWl0HNW57a6hq2fNsgZsDMhSQSUvkOkubrAvkBAgtjEZHy9g4wSwgVABA4GQmSEvhBBiG1cekAQCYTbENlOmm8F2SGJyVxKThIICt2R51GRLrZZaPdTwflRJbstdPVer1T57LS1J1VXnnPqqzu7vnPOd/VEgICgjIrf9bz+AupSf2iz/1yVjasPoQKTB0PQ/GQa+csrG371BLEkwm8ESExDkSZy16cgxx2O1ub5ziYkkwn2jGO0bNSia2uWt8X6i64Vt28kTIKgGUMQExxVp0vl6m2mOO4ZYJI5wXxjhvggmwhMINPr3+Oq813a9sP0X5OkREOIlmCni5PLwLNOdE6y0e4oORxHuiyDcF0Z8PAEA8Df4+3x13jX8i9ufJU+dgBAvQbHE6c1zaD79mHe228AwDIwfGke4bxThvlEkY+rUZ7467yF/ve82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";


/* ============================================================
 * SETTINGS PASSWORD (DLR + 4xx/5xx "View Settings")
 * Password: fr  (small letters). Change SETTINGS_PASSWORD to update.
 * ============================================================ */
const SETTINGS_PASSWORD="fr";
function askSettingsPassword(onOk){
  if(document.getElementById("pwOverlay"))return;
  const ov=document.createElement("div");ov.id="pwOverlay";
  ov.style.cssText="position:fixed;inset:0;background:rgba(0,0,0,.45);z-index:99999;display:flex;align-items:center;justify-content:center";
  ov.innerHTML='<div style="background:#fff;border:2px solid #15803d;border-radius:12px;padding:20px 22px;width:min(92vw,340px);box-shadow:0 8px 30px rgba(0,0,0,.3)">'
   +'<div style="font-weight:bold;font-size:15px;margin-bottom:10px">Settings Locked</div>'
   +'<input id="pwInput" type="password" autocomplete="off" placeholder="Enter password" style="width:100%;padding:9px;border:1px solid #bdb9aa;border-radius:7px;font-size:14px">'
   +'<div id="pwErr" style="color:#dc2626;font-size:12px;margin-top:6px;min-height:16px"></div>'
   +'<div style="display:flex;gap:8px;justify-content:flex-end;margin-top:8px"><button class="btn small secondary" id="pwCancel">Cancel</button><button class="btn small" id="pwOk">Unlock</button></div></div>';
  document.body.appendChild(ov);
  const inp=document.getElementById("pwInput");inp.focus();
  const close=()=>ov.remove();
  const submit=()=>{
    if(inp.value===SETTINGS_PASSWORD){close();onOk();}
    else{document.getElementById("pwErr").textContent="Wrong password.";inp.value="";inp.focus();}
  };
  document.getElementById("pwOk").onclick=submit;
  document.getElementById("pwCancel").onclick=close;
  inp.addEventListener("keydown",e=>{if(e.key==="Enter")submit();if(e.key==="Escape")close();});
}


/* ============================================================
 * FAQ (Others page) - password protected, auto-saved, Word export
 * ============================================================ */
const FAQ_KEY="itbl_faq_html";
const FAQ_DEFAULT="<h3>Frequently Asked Questions</h3><p><b>Q1. How do I generate a DLR report?</b><br>Upload the CSV, click Generate, then use Copy Image or Copy Text.</p><p><b>Q2. Image copied but not pasting?</b><br>Click Copy Image again, then press Ctrl+V in WhatsApp / Teams / Word.</p>";
let faqTimer=null;
function faqOpen(){
  askSettingsPassword(()=>{
    const ed=document.getElementById("faqEditor");
    ed.innerHTML=lsGet(FAQ_KEY)||FAQ_DEFAULT;
    document.getElementById("faqPanel").style.display="block";
    document.getElementById("faqLocked").style.display="none";
    document.getElementById("faqOpenBtn").style.display="none";
    ed.oninput=()=>{
      document.getElementById("faqState").textContent="Saving ...";
      clearTimeout(faqTimer);
      faqTimer=setTimeout(()=>{lsSet(FAQ_KEY,ed.innerHTML);document.getElementById("faqState").textContent="Saved automatically";},500);
    };
  });
}
function faqLock(){
  const ed=document.getElementById("faqEditor");lsSet(FAQ_KEY,ed.innerHTML);
  document.getElementById("faqPanel").style.display="none";
  document.getElementById("faqLocked").style.display="block";
  document.getElementById("faqOpenBtn").style.display="";
}
function faqDownloadWord(){
  const html=document.getElementById("faqEditor").innerHTML;
  const doc='<html xmlns:o="urn:schemas-microsoft-com:office:office" xmlns:w="urn:schemas-microsoft-com:office:word" xmlns="http://www.w3.org/TR/REC-html40"><head><meta charset="utf-8"><title>ITBL FAQ</title></head><body style="font-family:Times New Roman;font-size:12pt">'+html+'</body></html>';
  const blob=new Blob(["\ufeff",doc],{type:"application/msword"});
  const a=document.createElement("a");a.href=URL.createObjectURL(blob);a.download="ITBL-FAQ.doc";
  document.body.appendChild(a);a.click();setTimeout(()=>{URL.revokeObjectURL(a.href);a.remove();},500);
}

/* ============================================================
 * SECTION 1: CONFIGURATION & ERROR CODE MAPPINGS
 * ============================================================ */
const COMPANY_NAME="Infozillion Teletech BD Ltd.";

/* DLR error codes (MNO & IPTSP reports) */
const DLR_ERROR_DESCRIPTIONS={
"1000":"Success","1001":"IP Blacklist","1002":"Invalid Username","1003":"Invalid Password",
"1004":"Parameter missing","1005":"Invalid Parameter","1006":"CLI/Masking Invalid","1007":"Account Barred",
"1008":"Insufficient Balance","1009":"DND User","1010":"Invalid MSISDN","1011":"Duplicate Transaction ID",
"1012":"Message lengths exceed","1013":"No Request found","1014":"Delivery pending","1015":"TPS Limit Exceeded",
"1016":"Number Barred","1017":"API is not allowed for user","1018":"No Live Campaign","1019":"Messagebody Invalid",
"1020":"Internal Server Error","1021":"CLI/Masking Already Exists","1050":"Allowed campaigns limit exceeded",
"1051":"Allowed SMS quota is completed","1052":"Submission record not found","1053":"Invalid Transaction Id",
"1054":"MSISDN Limit Exceeded","1429":"Too Many Request. Try in a Minute."
};

/* Default HTTP 4xx/5xx descriptions (editable in the UI mapping field) */
const HTTP_STATUS_DESCRIPTIONS={
"400":"Bad Request","401":"Unauthorized","402":"Payment Required","403":"Forbidden","404":"Not Found",
"405":"Method Not Allowed","406":"Not Acceptable","407":"Proxy Authentication Required","408":"Request Timeout",
"409":"Conflict","410":"Gone","411":"Length Required","412":"Precondition Failed","413":"Payload Too Large",
"414":"URI Too Long","415":"Unsupported Media Type","416":"Range Not Satisfiable","417":"Expectation Failed",
"418":"I'm a teapot","421":"Misdirected Request","422":"Unprocessable Entity","423":"Locked","424":"Failed Dependency",
"425":"Too Early","426":"Upgrade Required","428":"Precondition Required","429":"Too Many Requests",
"431":"Request Header Fields Too Large","451":"Unavailable For Legal Reasons","500":"Internal Server Error",
"501":"Not Implemented","502":"Bad Gateway","503":"Service Unavailable","504":"Gateway Timeout",
"505":"HTTP Version Not Supported","506":"Variant Also Negotiates","507":"Insufficient Storage",
"508":"Loop Detected","510":"Not Extended","511":"Network Authentication Required"
};

/* Operators listed (in this order) in the 4xx/5xx report */
/* >>> NEW OPERATOR? Just add its code to this ONE line (order = report order). Or type it in the "Operators" field in the UI. <<< */
const REPORT_OPERATORS="GP,RB,BL,TT,ADN,FN,MN,BR,RT,AIT,MTN,PRM,RCO,BN,WBL,RDT,BOS,BTC,LNK,ICO,AGI,ICC,RGI,TIL".split(",");
function getOperators(){const el=document.getElementById("httpOperators");const v=el?el.value.split(/[,\s]+/).map(x=>x.trim().toUpperCase()).filter(Boolean):[];return [...new Set(v.length?v:REPORT_OPERATORS)];}

/* Aliases so full names (Grameenphone, Robi...) are also detected */
const OPERATOR_ALIASES={
"GP":["grameenphone","grameen","gp"],"RB":["robi","axiata","rb"],"BL":["banglalink","bl"],"TT":["teletalk","tt"],
"MTN":["mtn"],"ADN":["adn"],"FN":["fn"],"MN":["mn"],"BR":["br"],"RT":["rt"],"AIT":["ait"],"PRM":["prm"],
"RCO":["rco"],"BN":["bn"],"WBL":["wbl"],"RDT":["rdt"],"BOS":["bos"],"BTC":["btc"],"LNK":["lnk"],"ICO":["ico"],
"AGI":["agi"],"ICC":["icc"],"RGI":["rgi"],"TIL":["til"]
};

/* ============================================================
 * SECTION 2: GLOBAL STATE & HELPERS
 * ============================================================ */
const $=id=>document.getElementById(id);
const reportData={mno:null,iptsp:null,http:null};
const flow={mno:{up:false,gen:false,copied:false,name:""},iptsp:{up:false,gen:false,copied:false,name:""},http:{up:false,gen:false,copied:false,name:""}};
const activity=[];
function logActivity(t){
    const ts=new Intl.DateTimeFormat("en-GB",{timeZone:"Asia/Dhaka",hour:"2-digit",minute:"2-digit",second:"2-digit",hour12:false}).format(new Date());
    activity.unshift({ts,t});if(activity.length>8)activity.pop();
    if(typeof renderGraphs==="function")renderGraphs();
}
/* Copy text: modern API first, then textarea+execCommand (works where the Clipboard API is blocked) */
function copyTextSmart(text){
    return new Promise(resolve=>{
        const fb=()=>{const a=document.createElement("textarea");a.value=text;a.style.cssText="position:fixed;left:0;top:0;opacity:0";document.body.appendChild(a);a.focus();a.select();let ok=false;try{ok=document.execCommand("copy");}catch(e){}a.remove();resolve(ok);};
        try{
            if(navigator.clipboard&&navigator.clipboard.writeText&&window.isSecureContext)navigator.clipboard.writeText(text).then(()=>resolve(true)).catch(fb);
            else fb();
        }catch(e){fb();}
    });
}

/* safe localStorage */
function lsGet(k){try{return localStorage.getItem(k);}catch(e){return null;}}
function lsSet(k,v){try{localStorage.setItem(k,v);}catch(e){}}

function escapeHTML(v){return String(v??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));}
function statusColor(t){return /resolved|normal|completed|stable/i.test(t)?"#16834a":/fail|error|critical|persist/i.test(t)?"#d04444":"#111111";}
function getStatus(type){const id=type==="mno"?"dlrStatusMno":type==="iptsp"?"dlrStatusIptsp":"httpReportStatus";return ($(id).value||"").trim()||"Normal";}

/* apply logo */
document.querySelectorAll("img[data-logo]").forEach(i=>{if(LOGO_SRC)i.src=LOGO_SRC;else i.style.display="none";});

function setFileStatus(type){
    const f=flow[type],el=$(type+"FileStatus");
    el.classList.toggle("ok",f.up);
    el.innerHTML=f.up?"Uploaded: "+escapeHTML(f.name)+(f.gen?" &nbsp;·&nbsp; Generated":""):"No file selected";
}
function setCopyBtn(type){
    const b=$("copyBtn-"+type);if(!b)return;
    b.classList.toggle("done",flow[type].copied);
    b.textContent=flow[type].copied?"Copied":"Copy "+type.toUpperCase()+" Image";
}
function flowRow(key,label){
    const f=flow[key],d=reportData[key],st=getStatus(key),col=statusColor(st);
    const node=(t,on)=>`<span class="fnode ${on?"on":""}">${t}</span>`;
    const chip=(l,v,c)=>`<span class="fchip ${c||""}"><small>${l}</small><b>${v}</b></span>`;
    let chips="";
    if(key==="http"){
        if(d&&d.hits!==undefined)chips=chip("Total",d.hits)+chip("4xx",d.t4,"warn")+chip("5xx",d.t5,"bad");
    }else if(d){
        const rate=d.total?d.success/d.total*100:0;
        chips=chip("Total",d.total.toLocaleString())+chip("Success",d.success.toLocaleString(),"good")+chip("Error",d.errors.toLocaleString(),d.errors?"bad":"")+chip("Rate",rate.toFixed(1)+"%",rate>=95?"good":rate>=80?"warn":"bad");
    }
    if(!chips)chips='<span class="fchip"><small>No report yet</small></span>';
    return `<div class="frow"><div class="fname">${label}${f.up?`<small class="ffile" title="${escapeHTML(f.name)}">${escapeHTML(f.name)}</small>`:""}</div><div class="fsteps">${node("Upload",f.up)}<i class="farrow">→</i>${node("Generate",f.gen)}<i class="farrow">→</i>${node("Copied",f.copied)}</div><div class="fchips">${chips}<span class="fpill" style="color:${col};border-color:${col}">${escapeHTML(st)}</span></div></div>`;
}
function hbars(items,color){
    const max=Math.max(1,...items.map(i=>i.v));
    return items.length?items.map(i=>`<div class="gb"><div class="gl"><span>${escapeHTML(i.l)}</span><b>${i.v.toLocaleString()}</b></div><div class="gt"><div style="width:${i.v/max*100}%;background:${i.c||color}"></div></div></div>`).join(""):'<div class="gempty">No data yet</div>';
}
function stack(a,b,ca,cb,la,lb){
    const t=a+b;if(!t)return '<div class="gempty">No data yet</div>';
    return `<div class="gs"><div style="width:${a/t*100}%;background:${ca}"></div><div style="width:${b/t*100}%;background:${cb}"></div></div><div class="gleg"><span style="color:${ca}">■ ${la} ${a.toLocaleString()} (${(a/t*100).toFixed(1)}%)</span><span style="color:${cb}">■ ${lb} ${b.toLocaleString()} (${(b/t*100).toFixed(1)}%)</span></div>`;
}
function donut(pct,color,label,sub){
    const r=34,c=2*Math.PI*r,off=c*(1-Math.max(0,Math.min(100,pct))/100);
    return `<div class="gdonut"><svg viewBox="0 0 90 90" width="92" height="92"><circle cx="45" cy="45" r="${r}" fill="none" stroke="#e7e5dc" stroke-width="10"/><circle cx="45" cy="45" r="${r}" fill="none" stroke="${color}" stroke-width="10" stroke-dasharray="${c}" stroke-dashoffset="${off}" transform="rotate(-90 45 45)"/><text x="45" y="50" text-anchor="middle" font-size="15" font-weight="700" fill="#111">${label}</text></svg><div>${sub}</div></div>`;
}
function renderKpis(){
    const el=$("homeKpis");if(!el)return;
    const k=(l,v,c)=>`<div class="kpi ${c||""}"><small>${l}</small><b>${v}</b></div>`;
    const keys=["mno","iptsp","http"];
    const gen=keys.filter(x=>flow[x].gen).length,cop=keys.filter(x=>flow[x].copied).length;
    const dl=["mno","iptsp"].map(x=>reportData[x]).filter(Boolean);
    const tot=dl.reduce((a,d)=>a+d.total,0),suc=dl.reduce((a,d)=>a+d.success,0);
    const rate=tot?suc/tot*100:null;
    const h=reportData.http;
    el.innerHTML=k("Reports Generated",gen+" / 3",gen===3?"good":"")+k("Reports Copied",cop+" / 3",cop===3?"good":"")
      +k("DLR Records",tot.toLocaleString())
      +k("DLR Success Rate",rate===null?"—":rate.toFixed(1)+"%",rate===null?"":rate>=95?"good":"bad")
      +k("4xx/5xx Hits",h&&h.hits!==undefined?h.hits.toLocaleString():"—",h&&h.hits?"bad":"")
      +k("Operators Affected",h&&h.opHits?Object.keys(h.opHits).filter(o=>o!=="UNKNOWN").length:"—");
}
function renderGraphs(){
    renderKpis();
    const g=$("homeGraphs");if(!g)return;
    const card=(t,body)=>`<div class="gcard"><h4>${t}</h4>${body}</div>`;
    const dl=k=>{const d=reportData[k];return d?stack(d.success,d.errors,"#16834a","#d04444","Success","Error"):stack(0,0);};
    const top=k=>{const d=reportData[k];return d?hbars(d.counts.filter(c=>c.code!=="1000").sort((a,b)=>b.count-a.count).slice(0,5).map(c=>({l:c.code+" "+c.description,v:c.count})),"#d04444"):hbars([]);};
    const h=reportData.http,ok=h&&h.counts;
    const dRate=k=>{const d=reportData[k];if(!d||!d.total)return donut(0,"#9ca3af","—",k.toUpperCase());const r=d.success/d.total*100;return donut(r,r>=95?"#16834a":r>=80?"#c58a00":"#d04444",r.toFixed(1)+"%",k.toUpperCase()+" success");};
    const httpDonut=ok&&h.hits?donut(h.t5/h.hits*100,"#d04444",(h.t5/h.hits*100).toFixed(0)+"%","5xx share"):donut(0,"#9ca3af","—","5xx share");
    const wins=["mno","iptsp","http"].map(k=>{const d=reportData[k];return d&&d.start?`<div class="win"><b>${k==="http"?"4xx/5xx":"DLR "+k.toUpperCase()}</b>${escapeHTML(formatTimestampNoMs(d.start))} → ${escapeHTML(formatTimestampNoMs(d.end))}</div>`:"";}).join("")||'<div class="gempty">No report yet</div>';
    const acts=activity.length?activity.map(a=>`<div class="act"><span>${a.ts}</span>${escapeHTML(a.t)}</div>`).join(""):'<div class="gempty">No activity yet</div>';
    g.innerHTML=card("DLR Success Rate",`<div class="gdonuts">${dRate("mno")}${dRate("iptsp")}${httpDonut}</div>`)
      +card("Monitoring Windows",wins)
      +card("Live Activity (BD time)",acts)
      +card("DLR MNO — Success vs Error",dl("mno"))+card("DLR IPTSP — Success vs Error",dl("iptsp"))
      +card("MNO — Top Error Codes",top("mno"))+card("IPTSP — Top Error Codes",top("iptsp"))
      +card("4xx vs 5xx",ok?stack(h.t4,h.t5,"#16a34a","#d04444","4xx","5xx"):stack(0,0))
      +card("4xx/5xx by Status Code",ok?hbars(Object.entries(h.counts).sort((a,b)=>b[1]-a[1]).map(([c,n])=>({l:c+" "+getHttpDesc(c,""),v:n,c:c[0]==="5"?"#d04444":"#16a34a"})),"#16a34a"):hbars([]))
      +card("Operator Hits (4xx/5xx)",ok?hbars(Object.entries(h.opHits).sort((a,b)=>b[1]-a[1]).map(([o,n])=>({l:o,v:n})),"#111827"):hbars([]));
}
function renderFlow(){
    const hb=$("copyHttpBtn");
    if(hb){hb.classList.toggle("done",flow.http.copied);hb.textContent=flow.http.copied?"Copied":"Copy Report";}
    const wf=$("workingFiles");
    if(wf){
        const parts=["mno","iptsp"].filter(t=>flow[t].up).map(t=>{const f=flow[t];return t.toUpperCase()+": "+f.name+(f.gen?" - "+(f.records||0).toLocaleString()+" records processed":" (ready to generate)");});
        wf.textContent=parts.length?"Working files — "+parts.join("  |  "):"Working files: none uploaded yet.";
    }
    if($("flowDlr"))$("flowDlr").innerHTML=flowRow("mno","DLR MNO")+flowRow("iptsp","DLR IPTSP");
    if($("flowHome"))$("flowHome").innerHTML=flowRow("mno","DLR MNO")+flowRow("iptsp","DLR IPTSP")+flowRow("http","4xx / 5xx");
    renderGraphs();
}

/* Bangladesh live clock */
function updateClock(){
    const now=new Date(),o={timeZone:"Asia/Dhaka",hour:"2-digit",minute:"2-digit",second:"2-digit"};
    $("clock12").textContent=new Intl.DateTimeFormat("en-US",{...o,hour12:true}).format(now);
    $("clock24").textContent="24-hour: "+new Intl.DateTimeFormat("en-GB",{...o,hour12:false}).format(now);
    $("clockDate").textContent=new Intl.DateTimeFormat("en-GB",{timeZone:"Asia/Dhaka",weekday:"short",day:"2-digit",month:"short",year:"numeric"}).format(now);
}
updateClock();setInterval(updateClock,1000);

/* ---- Settings (DLR) ---- */
function getSettings(){try{return JSON.parse(lsGet("opshubDLRSettings_v2")||"{}");}catch(e){return {};}}
function saveSettings(){
    const names=[...document.querySelectorAll(".reporter-name-input")].map(x=>x.value);
    const selected=document.querySelector('input[name="reporterSelect"]:checked');
    lsSet("opshubDLRSettings_v2",JSON.stringify({dlrStatusMno:$("dlrStatusMno").value,dlrStatusIptsp:$("dlrStatusIptsp").value,reporterNames:names,selectedReporter:selected?Number(selected.value):-1}));
    updateReportInformation();
    $("message").textContent="Settings saved successfully.";
}
function loadSettings(){
    const s=getSettings();
    $("dlrStatusMno").value=s.dlrStatusMno||s.dlrReportStatus||"Normal";
    $("dlrStatusIptsp").value=s.dlrStatusIptsp||s.dlrReportStatus||"Normal";
    renderReporterNames(s.reporterNames&&s.reporterNames.some(Boolean)?s.reporterNames:["Ferdous","Shuvo","Borhan","Mamun","Imtiaj","Nazmul","Mosahid","Apu","Rahim","",""],s.selectedReporter??-1);
    updateReportInformation();
}
function renderReporterNames(names,selectedIndex){
    $("reporterGrid").innerHTML="";
    for(let i=0;i<11;i++){
        const item=document.createElement("div");
        item.className="reporter-item";
        item.innerHTML=`<input type="checkbox" name="reporterSelect" value="${i}" aria-label="Select reporter"><input type="text" class="reporter-name-input" placeholder="Person ${i+1}" aria-label="Person ${i+1} name">`;
        const checkbox=item.querySelector('input[type="checkbox"]'),text=item.querySelector('input[type="text"]');
        text.value=names[i]||"";
        checkbox.checked=selectedIndex===i;
        checkbox.addEventListener("change",()=>{
            if(checkbox.checked)document.querySelectorAll('input[name="reporterSelect"]').forEach(x=>{if(x!==checkbox)x.checked=false;});
            updateReporterHighlight();saveSettings();
        });
        text.addEventListener("input",saveSettings);
        $("reporterGrid").appendChild(item);
    }
    updateReporterHighlight();
}
function updateReporterHighlight(){
    document.querySelectorAll(".reporter-item").forEach(item=>item.classList.toggle("selected",item.querySelector('input[type="checkbox"]').checked));
}
function getSelectedReporter(){
    const selected=document.querySelector('input[name="reporterSelect"]:checked');
    if(!selected)return "Not specified";
    const name=selected.closest(".reporter-item").querySelector("input[type=text]").value.trim();
    return name||"Name not entered";
}
function updateReportInformation(){
    const reporter=getSelectedReporter();
    document.querySelectorAll(".company-report-name").forEach(x=>x.textContent=COMPANY_NAME);
    document.querySelectorAll(".reporter-name").forEach(x=>x.textContent=reporter);
    ["mno","iptsp"].forEach(t=>{
        const st=getStatus(t);
        document.querySelectorAll("#"+t+"Report .report-status").forEach(x=>{x.textContent=st;x.style.color=statusColor(st);});
    });
    refreshHttpText();
    renderFlow();
}
["dlrStatusMno","dlrStatusIptsp"].forEach(id=>$(id).addEventListener("input",()=>{updateReportInformation();saveSettings();}));

/* ============================================================
 * SECTION 3: CSV / TIMESTAMP HELPERS
 * ============================================================ */
function parseCSV(text){
    text=text.replace(/^\uFEFF/,"");
    const firstLine=text.split(/\r?\n/)[0]||"";
    const delimiter=[",",";","\t","|"].reduce((b,c)=>firstLine.split(c).length>firstLine.split(b).length?c:b,",");
    const rows=[];let row=[],cell="",quoted=false;
    for(let i=0;i<text.length;i++){
        const ch=text[i];
        if(ch==='"'&&quoted&&text[i+1]==='"'){cell+='"';i++;}
        else if(ch==='"'){quoted=!quoted;}
        else if(ch===delimiter&&!quoted){row.push(cell);cell="";}
        else if((ch==="\n"||ch==="\r")&&!quoted){
            if(ch==="\r"&&text[i+1]==="\n")i++;
            row.push(cell);
            if(row.some(v=>v.trim()!==""))rows.push(row);
            row=[];cell="";
        }else cell+=ch;
    }
    row.push(cell);
    if(row.some(v=>v.trim()!==""))rows.push(row);
    return rows;
}
function findColumn(headers,names){return headers.findIndex(h=>names.includes(h.toLowerCase().trim()));}

function extractStatusCode(row,headers,messageIndex,statusNames){
    const si=findColumn(headers,statusNames||["statuscode","status_code","status code","errorcode","error_code","error code","responsecode","response_code","response code","ansresponsecode","ans_response_code","ans response code"]);
    if(si>=0){const v=(row[si]||"").trim();if(/^\d{3,5}$/.test(v))return v;}
    const message=messageIndex>=0?(row[messageIndex]||"").trim():"";
    if(!message)return "Unknown";
    const patterns=[
        /"(?:statusCode|status_code|errorCode|error_code|responseCode|response_code|ansResponseCode|code|status)"\s*:\s*["']?(\d{3,5})/i,
        /(?:statusCode|status_code|errorCode|error_code|responseCode|response_code|ansResponseCode|code|status)\s*[=:]\s*["']?(\d{3,5})/i,
        /^\s*(\d{3,5})(?:\s*[:\-]|$)/,
        /(?:HTTP|http)\s+(\d{3,5})\b/
    ];
    for(const p of patterns){const m=message.match(p);if(m)return m[1];}
    return "Unknown";
}
function parseTimestamp(value){
    if(!value)return null;
    value=value.trim();
    const m=value.match(/^([A-Za-z]{3})\s+(\d{1,2}),\s*(\d{4})\s*@\s*(\d{1,2}):(\d{2}):(\d{2})(?:\.(\d{1,3}))?$/);
    if(m){
        const mo={Jan:0,Feb:1,Mar:2,Apr:3,May:4,Jun:5,Jul:6,Aug:7,Sep:8,Oct:9,Nov:10,Dec:11};
        return new Date(Number(m[3]),mo[m[1]],Number(m[2]),Number(m[4]),Number(m[5]),Number(m[6]),Number((m[7]||"0").padEnd(3,"0")));
    }
    const p=new Date(value);
    return isNaN(p.getTime())?null:p;
}
function formatTimestampNoMs(d){return formatTimestamp(d).replace(/\.\d{3}$/,"");}
function formatTimestamp(d){
    const p=(n,l=2)=>String(n).padStart(l,"0");
    return `${d.toLocaleString("en-US",{month:"short"})} ${p(d.getDate())}, ${d.getFullYear()} @ ${p(d.getHours())}:${p(d.getMinutes())}:${p(d.getSeconds())}.${p(d.getMilliseconds(),3)}`;
}

/* ---- DLR view settings (report type / CSV columns / mapping), saved in this browser ---- */
const DLR_DEFAULT_COLS={
  time:"@timestamp, timestamp",
  status:"statuscode, status_code, status code, errorcode, error_code, error code, responsecode, response_code, response code, ansresponsecode, ans_response_code, ans response code",
  msg:"message, response, responsemessage, response_message, ansresponsemessage, ans_response_message"
};
let dlrMap={...DLR_ERROR_DESCRIPTIONS};
const dlrMappingToText=o=>Object.entries(o).map(([k,v])=>k+"="+v).join("\n");
function dlrTextToMapping(t){const o={};t.split(/\r?\n/).forEach(l=>{const m=l.match(/^\s*(\d{3,5})\s*[=:\-]\s*(.+?)\s*$/);if(m)o[m[1]]=m[2];});return o;}
function dlrCols(k){
  const el={time:"dlrColTime",status:"dlrColStatus",msg:"dlrColMsg"}[k];
  const v=($(el)?$(el).value:"").split(",").map(x=>x.trim().toLowerCase()).filter(Boolean);
  return v.length?v:DLR_DEFAULT_COLS[k].split(",").map(x=>x.trim().toLowerCase());
}
function toggleDlrAdv(){const d=$("dlrAdvanced"),show=d.style.display==="none";
  if(show){askSettingsPassword(()=>{d.style.display="block";$("dlrAdvBtn").textContent="Hide Settings";});return;}
  d.style.display="none";$("dlrAdvBtn").textContent="View Settings (Report Type / CSV Columns / Mapping)";}
function applyDlrView(){
  const without=$("dlrDetailMode").value==="without";
  ["mnoReport","iptspReport"].forEach(id=>{const r=$(id);if(r)r.classList.toggle("no-desc",without);});
}
function saveDlrSettings(){
  dlrMap=dlrTextToMapping($("dlrMapping").value);
  lsSet("opshubDlrSettings",JSON.stringify({mode:$("dlrDetailMode").value,time:$("dlrColTime").value,status:$("dlrColStatus").value,msg:$("dlrColMsg").value,mapping:$("dlrMapping").value}));
  applyDlrView();
  ["mno","iptsp"].forEach(t=>{const d=reportData[t];if(d){d.counts.forEach(c=>{c.description=dlrMap[c.code]||"Unknown Error Code";});renderReport(t,d);}});
}
function resetDlrMapping(){$("dlrMapping").value=dlrMappingToText(DLR_ERROR_DESCRIPTIONS);saveDlrSettings();}
function loadDlrSettings(){
  let s={};try{s=JSON.parse(lsGet("opshubDlrSettings")||"{}");}catch(e){}
  $("dlrDetailMode").value=s.mode==="without"?"without":"with";
  $("dlrColTime").value=s.time||DLR_DEFAULT_COLS.time;
  $("dlrColStatus").value=s.status||DLR_DEFAULT_COLS.status;
  $("dlrColMsg").value=s.msg||DLR_DEFAULT_COLS.msg;
  $("dlrMapping").value=s.mapping||dlrMappingToText(DLR_ERROR_DESCRIPTIONS);
  dlrMap=dlrTextToMapping($("dlrMapping").value);
  applyDlrView();
}
function copyDlrMappingCode(){
  const m=dlrTextToMapping($("dlrMapping").value);
  const code="const DLR_ERROR_DESCRIPTIONS={\n"+Object.entries(m).map(([k,v])=>JSON.stringify(k)+":"+JSON.stringify(v)).join(",\n")+"\n};";
  const done=()=>{$("message").textContent="Mapping code copied. Admin: paste it over DLR_ERROR_DESCRIPTIONS in the GitHub file.";};
  if(navigator.clipboard&&navigator.clipboard.writeText)navigator.clipboard.writeText(code).then(done).catch(()=>window.prompt("Copy this code:",code));
  else window.prompt("Copy this code:",code);
}
["dlrDetailMode","dlrColTime","dlrColStatus","dlrColMsg"].forEach(id=>$(id).addEventListener("input",saveDlrSettings));

/* ============================================================
 * SECTION 4: DLR REPORTS (MNO / IPTSP)
 * ============================================================ */
function analyzeCSV(text){
    const rows=parseCSV(text);
    if(rows.length<2)throw new Error("CSV file has no data rows.");
    const headers=rows[0].map(h=>h.trim().toLowerCase());
    const messageIndex=findColumn(headers,dlrCols("msg"));
    const timestampIndex=findColumn(headers,dlrCols("time"));
    if(timestampIndex<0)throw new Error('The CSV file must contain a time column ("'+dlrCols("time").join('" / "')+'"). Check View Settings > CSV Columns.');
    const counts={},timestamps=[];
    for(let i=1;i<rows.length;i++){
        const row=rows[i];
        if(!row||row.every(v=>!v.trim()))continue;
        const code=extractStatusCode(row,headers,messageIndex,dlrCols("status"));
        if(!counts[code])counts[code]={code,description:dlrMap[code]||"Unknown Error Code",count:0};
        counts[code].count++;
        const t=parseTimestamp(row[timestampIndex]);if(t)timestamps.push(t);
    }
    if(!Object.keys(counts).length)throw new Error("No valid records found in CSV.");
    if(!timestamps.length)throw new Error('No valid timestamps found in "@timestamp".');
    timestamps.sort((a,b)=>a-b);
    const list=Object.values(counts);
    const total=list.reduce((s,i)=>s+i.count,0);
    const success=counts["1000"]?counts["1000"].count:0;
    return {counts:list,total,success,errors:total-success,start:timestamps[0],end:timestamps[timestamps.length-1]};
}
["mno","iptsp"].forEach(type=>{
    $(type+"File").addEventListener("change",function(){
        const f=this.files[0];
        Object.assign(flow[type],{up:!!f,gen:false,copied:false,name:f?f.name:""});
        reportData[type]=null;
        setFileStatus(type);setCopyBtn(type);renderFlow();
        if(f)logActivity(type.toUpperCase()+" CSV uploaded: "+f.name);
    });
});
async function generateReport(type){
    const fi=$(type+"File");
    try{
        if(!fi.files.length)throw new Error("Please select the "+type.toUpperCase()+" CSV file first.");
        $("message").textContent="Processing "+fi.files[0].name+" ...";
        const result=analyzeCSV(await fi.files[0].text());
        reportData[type]=result;
        renderReport(type,result);
        Object.assign(flow[type],{gen:true,records:result.total,copied:false});
        setFileStatus(type);setCopyBtn(type);renderFlow();
        $("message").textContent=""+type.toUpperCase()+" report generated successfully.";
        logActivity(type.toUpperCase()+" report generated ("+result.total.toLocaleString()+" records)");
    }catch(error){$("message").textContent="Error: "+error.message;}
}
function renderReport(type,data){
    const tbody=$(type+"Rows");tbody.innerHTML="";
    const sorted=[...data.counts].sort((a,b)=>a.code==="1000"?-1:b.code==="1000"?1:a.code.localeCompare(b.code,undefined,{numeric:true}));
    sorted.forEach(item=>{
        const tr=document.createElement("tr");
        const pct=data.total?(item.count/data.total*100).toFixed(2):"0.00";
        [item.code,item.description,item.count.toLocaleString(),pct+"%"].forEach((v,i)=>{
            const td=document.createElement("td");td.textContent=v;
            if(i===3){td.style.color="#927000";td.style.fontWeight="bold";}
            tr.appendChild(td);
        });
        tbody.appendChild(tr);
    });
    $(type+"Total").textContent=data.total.toLocaleString();
    $(type+"Success").textContent=data.success.toLocaleString();
    $(type+"Errors").textContent=data.errors.toLocaleString();
    $(type+"Period").textContent=formatTimestamp(data.start)+" - "+formatTimestamp(data.end);
    updateReportInformation();
}

/* ---- Export (image / pdf / csv / clipboard) ---- */
async function createReportCanvas(type){
    if(!reportData[type])throw new Error("Please generate the "+type.toUpperCase()+" report first.");
    updateReportInformation();
    /* Draws the report straight onto a canvas (no external library, no CDN, no CSS parsing) so the image is always created. */
    const src=$(type+"Report");
    const txt=sel=>{const e=src.querySelector(sel);return e?e.textContent.trim():"";};
    const noDesc=src.classList.contains("no-desc");
    const headersAll=[...src.querySelectorAll("thead th")].map(t=>t.textContent.trim());
    const rowsAll=[...src.querySelectorAll("tbody tr")].map(tr=>[...tr.children].map(td=>td.textContent.trim())).filter(r=>r.length===headersAll.length);
    const keep=headersAll.map((_,i)=>!(noDesc&&i===1));
    const H=headersAll.filter((_,i)=>keep[i]);
    const R=rowsAll.map(r=>r.filter((_,i)=>keep[i]));
    const SANS="'Segoe UI',Arial,sans-serif",MONO="Consolas,'Courier New',monospace",SERIF="Georgia,'Times New Roman',serif";
    const mctx=document.createElement("canvas").getContext("2d");
    const tw=(t,f)=>{mctx.font=f;return mctx.measureText(t).width;};
    const PAD=32,CP=14,ROWH=42,S=2;
    const FT="bold 15px "+MONO;
    const colW=H.map((h,i)=>Math.max(tw(h,FT),...R.map(r=>tw(r[i],FT)))+CP*2);
    const tableW=colW.reduce((x,y)=>x+y,0);
    const company=txt(".report-company"),title=txt("h2"),period=txt(".period");
    const logo=src.querySelector("img.report-logo");
    const hasLogo=!!(logo&&logo.complete&&logo.naturalWidth&&logo.getAttribute("src"));
    let lw=0,lh=0;
    if(hasLogo){const k=Math.min(180/logo.naturalWidth,55/logo.naturalHeight,1);lw=logo.naturalWidth*k;lh=logo.naturalHeight*k;}
    const sum=[["Total",$(type+"Total").textContent],["Success",$(type+"Success").textContent],["Error",$(type+"Errors").textContent]];
    const FS="16px "+SANS,FSB="bold 16px "+SANS;
    const sumW=sum.reduce((x,[l,v])=>x+tw(l+": ",FS)+tw(v,FSB),0)+28*(sum.length-1);
    const reporter=txt(".reporter-name"),status=txt(".report-status");
    const FM="bold 15px "+MONO;
    const contentW=Math.ceil(Math.max(tableW,tw(company,"bold 14px "+SANS)+(hasLogo?lw+30:0),tw(title,"34px "+SERIF),tw(period,"bold 15px "+SANS),sumW,tw("Reporter: "+reporter,FM),520));
    const W=contentW+PAD*2;
    const hh=Math.max(lh,20);
    const Ht=PAD+hh+25+44+22+25+24+25+ROWH*(R.length+1)+28+3+15+60+PAD;
    const c=document.createElement("canvas");c.width=W*S;c.height=Ht*S;
    const g=c.getContext("2d");g.scale(S,S);
    g.fillStyle="#fff";g.fillRect(0,0,W,Ht);
    g.strokeStyle="#9a9686";g.lineWidth=2;g.strokeRect(1,1,W-2,Ht-2);
    g.textBaseline="middle";
    let y=PAD;
    g.fillStyle="#000";g.font="bold 14px "+SANS;g.textAlign="left";g.fillText(company,PAD,y+hh/2);
    if(hasLogo)g.drawImage(logo,W-PAD-lw,y,lw,lh);
    y+=hh+25;
    g.font="34px "+SERIF;g.fillText(title,PAD,y+22);y+=44;
    g.font="bold 15px "+SANS;g.fillText(period,PAD,y+11);y+=22+25;
    let x=PAD;
    sum.forEach(([l,v])=>{g.font=FS;g.fillStyle="#000";g.fillText(l+": ",x,y+12);x+=tw(l+": ",FS);g.font=FSB;g.fillText(v,x,y+12);x+=tw(v,FSB)+28;});
    y+=24+25;
    const drawRow=(cells,isHead)=>{
        let cx=PAD;
        cells.forEach((t,i)=>{
            g.fillStyle=isHead?"#ffe680":"#fff";g.fillRect(cx,y,colW[i],ROWH);
            g.strokeStyle="#6b6757";g.lineWidth=1.5;g.strokeRect(cx,y,colW[i],ROWH);
            const right=i>=H.length-2;
            g.font=FT;g.textAlign=right?"right":"left";
            g.fillStyle=(!isHead&&i===H.length-1)?"#0b6b2f":"#000";
            g.fillText(t,right?cx+colW[i]-CP:cx+CP,y+ROWH/2);
            cx+=colW[i];
        });
        y+=ROWH;
    };
    drawRow(H,true);R.forEach(r=>drawRow(r,false));
    y+=28;
    g.fillStyle="#15803d";g.fillRect(PAD,y,contentW,3);y+=3+15;
    g.textAlign="left";g.font=FM;
    g.fillStyle="#000";g.fillText("Reporter: "+reporter,PAD,y+15);
    g.fillText("Status: ",PAD,y+45);
    g.fillStyle="#0b6b2f";g.fillText(status,PAD+tw("Status: ",FM),y+45);
    return c;
}
async function downloadImage(type,format){
    try{
        const canvas=await createReportCanvas(type);
        const a=document.createElement("a");
        a.download=type.toUpperCase()+"-DLR-Report."+format;
        a.href=canvas.toDataURL(format==="jpg"?"image/jpeg":"image/png",0.95);
        a.click();
    }catch(e){alert(e.message);}
}
async function downloadPDF(type){
    try{
        const canvas=await createReportCanvas(type);
        const {jsPDF}=window.jspdf;
        const pdf=new jsPDF("p","mm","a4");
        const pw=190,ph=277,ih=canvas.height*pw/canvas.width,img=canvas.toDataURL("image/png");
        if(ih<=ph)pdf.addImage(img,"PNG",10,10,pw,ih);
        else{let rem=ih,pos=0;while(rem>0){pdf.addImage(img,"PNG",10,10-pos,pw,ih);rem-=ph;pos+=ph;if(rem>0)pdf.addPage();}}
        pdf.save(type.toUpperCase()+"-DLR-Report.pdf");
    }catch(e){alert(e.message);}
}
function downloadCSV(type){
    const data=reportData[type];
    if(!data){alert("Please generate the report first.");return;}
    const rows=[["Status Code","Error Description","Count","Percentage"]];
    data.counts.forEach(i=>rows.push([i.code,i.description,i.count,(i.count/data.total*100).toFixed(2)+"%"]));
    rows.push([]);
    rows.push(["Total",data.total],["Success",data.success],["Error",data.errors],["Reporter",getSelectedReporter()],["Report Status",getStatus(type)],["Monitoring Start",formatTimestamp(data.start)],["Monitoring End",formatTimestamp(data.end)]);
    const csv=rows.map(r=>r.map(v=>'"'+String(v??"").replace(/"/g,'""')+'"').join(",")).join("\r\n");
    const url=URL.createObjectURL(new Blob(["\uFEFF"+csv],{type:"text/csv;charset=utf-8"}));
    const a=document.createElement("a");a.href=url;a.download=type.toUpperCase()+"-DLR-Summary.csv";a.click();
    setTimeout(()=>URL.revokeObjectURL(url),1000);
}
function canvasToBlob(canvas){
    return new Promise((res,rej)=>canvas.toBlob(b=>b?res(b):rej(new Error("Image creation failed")),"image/png"));
}
/* Legacy copy: real <img> inside a visible-to-browser (but invisible to the eye) editable box, selected, then execCommand("copy"). */
async function legacyCopyImage(canvas){
  const img=new Image();img.src=canvas.toDataURL("image/png");
  try{await img.decode();}catch(e){}
  const w=canvas.width/2,h=canvas.height/2;
  img.width=w;img.height=h;img.style.cssText="display:block;width:"+w+"px;height:"+h+"px;max-width:none";
  const box=document.createElement("div");box.contentEditable="true";
  box.style.cssText="position:fixed;left:0;top:0;width:"+w+"px;height:"+h+"px;opacity:0;pointer-events:none;z-index:-1;background:#fff;user-select:text;-webkit-user-select:text";
  box.appendChild(img);document.body.appendChild(box);
  box.focus();
  const range=document.createRange();range.selectNode(img);
  const sel=window.getSelection();sel.removeAllRanges();sel.addRange(range);
  let ok=false;try{ok=document.execCommand("copy");}catch(e){}
  sel.removeAllRanges();box.remove();return ok;
}
function buildDlrText(type){
    const d=reportData[type];if(!d)return "";
    const noDesc=$(type+"Report").classList.contains("no-desc");
    const sorted=[...d.counts].sort((a,b)=>a.code==="1000"?-1:b.code==="1000"?1:a.code.localeCompare(b.code,undefined,{numeric:true}));
    const rows=sorted.map(i=>[i.code,i.description,i.count.toLocaleString(),(d.total?(i.count/d.total*100).toFixed(2):"0.00")+"%"]);
    const head=["Code","Description","Count","Percent"];
    const keep=[0,1,2,3].filter(i=>!(noDesc&&i===1));
    const all=[head,...rows].map(r=>keep.map(i=>r[i]));
    const w=keep.map((_,c)=>Math.max(...all.map(r=>String(r[c]).length)));
    const fmt=r=>r.map((v,c)=>{const right=c>=r.length-2;return right?String(v).padStart(w[c]):String(v).padEnd(w[c]);}).join(" | ");
    const sep=w.map(x=>"-".repeat(x)).join("-+-");
    return ["DLR Report - "+type.toUpperCase(),
        formatTimestamp(d.start)+" - "+formatTimestamp(d.end),"",
        "Total: "+d.total.toLocaleString()+"   Success: "+d.success.toLocaleString()+"   Error: "+d.errors.toLocaleString(),"",
        fmt(all[0]),sep,...all.slice(1).map(fmt),"",
        "Reporter: "+getSelectedReporter(),"Status  : "+getStatus(type)].join("\n");
}
async function copyDlrText(type){
    const msg=$("message");
    if(!reportData[type]){msg.textContent="Error: Please generate the "+type.toUpperCase()+" report first.";return;}
    updateReportInformation();
    const ok=await copyTextSmart(whatsappText(buildDlrText(type)));
    if(ok){
        flow[type].copied=true;setCopyBtn(type);renderFlow();
        msg.textContent=""+type.toUpperCase()+" report text copied. Paste anywhere (Ctrl+V).";
        logActivity(type.toUpperCase()+" report text copied");
    }else msg.textContent="Copy blocked by the browser. Use Download CSV or the image preview instead.";
}
function showImageFallback(canvas,type,why){
    const old=document.getElementById("imgFallback");if(old)old.remove();
    const ov=document.createElement("div");ov.id="imgFallback";ov.className="imgfb";
    const url=canvas.toDataURL("image/png");
    ov.innerHTML='<div><b>'+type.toUpperCase()+' report image</b><div style="font-size:12px;color:#b91c1c;margin-top:4px">'+(why||"")+'</div><div style="font-size:12px;color:#555;margin-top:4px">Click <b>Copy Image</b> below. If it is still blocked, <b>right-click (or long-press) the image and choose Copy image</b>.</div><img src="'+url+'" alt="report"><div style="display:flex;gap:8px;flex-wrap:wrap"><button class="btn small" id="imgFbCopy">Copy Image</button><a class="btn small secondary" style="text-decoration:none" download="'+type.toUpperCase()+'-DLR-Report.png" href="'+url+'">Download PNG</a><button class="btn small secondary" id="imgFbHtml">Copy for Word / Email</button><button class="btn small secondary" id="imgFbText">Copy Text instead</button><button class="btn small secondary" id="imgFbClose">Close</button></div><div id="imgFbMsg" style="font-size:12px;margin-top:6px;min-height:16px"></div></div>';
    document.body.appendChild(ov);
    document.getElementById("imgFbClose").onclick=()=>ov.remove();
    document.getElementById("imgFbText").onclick=async()=>{await copyDlrText(type);ov.remove();};
    document.getElementById("imgFbHtml").onclick=async()=>{
        const m=document.getElementById("imgFbMsg");let ok=false;
        try{ok=await legacyCopyImage(canvas);}catch(e){}
        m.style.color=ok?"#15803d":"#dc2626";
        m.textContent=ok?"Copied. Paste into Word, Outlook, Teams or Gmail. (WhatsApp will not accept this - use right-click Copy image or Download PNG.)":"Blocked. Use right-click on the image, then Copy image.";
    };
    document.getElementById("imgFbCopy").onclick=async()=>{
        const m=document.getElementById("imgFbMsg");
        try{
            const blob=await canvasToBlob(canvas);
            await navigator.clipboard.write([new ClipboardItem({"image/png":blob})]);
            flow[type].copied=true;setCopyBtn(type);renderFlow();
            $("message").textContent=type.toUpperCase()+" report image copied. Now paste (Ctrl+V).";
            logActivity(type.toUpperCase()+" report image copied");
            ov.remove();
        }catch(e){m.style.color="#dc2626";m.textContent="Browser still blocks it. Please right-click the image and choose Copy image.";}
    };
}
async function copyImage(type){
    const msg=$("message");
    try{
        if(!reportData[type])throw new Error("Please generate the "+type.toUpperCase()+" report first.");
        updateReportInformation();
        msg.textContent="Copying "+type.toUpperCase()+" image ...";
        let canvas=null;
        const blobPromise=createReportCanvas(type).then(c=>{canvas=c;return canvasToBlob(c);}).then(bl=>{
            if(!bl||bl.size<3000)throw new Error("Image was created empty. Please click Generate again, then Copy.");
            return bl;
        });
        let done=false,why="";
        /* Real image copy = Clipboard API only. (The old execCommand trick copies HTML, not an image, so paste showed nothing - removed.) */
        if(!window.isSecureContext){
            why="This page is opened over plain http. Browsers block image copy on http; open it with https:// (e.g. GitHub Pages) or localhost.";
        }else if(!(window.ClipboardItem&&navigator.clipboard&&navigator.clipboard.write)){
            why="This browser does not support image copy. Please update Chrome/Edge.";
        }else{
            try{await navigator.clipboard.write([new ClipboardItem({"image/png":blobPromise})]);done=true;}
            catch(e){
                if(e&&/empty/i.test(e.message||""))throw e;
                try{const bl=await blobPromise;await navigator.clipboard.write([new ClipboardItem({"image/png":bl})]);done=true;}
                catch(e2){why="Browser refused clipboard access ("+((e2&&e2.name)||"error")+"). If this page is inside another page (iframe/embed), open it directly in its own tab.";}
            }
        }
        await blobPromise;
        if(!done){
            showImageFallback(canvas,type,why);
            msg.textContent="Image NOT copied. "+why;
            return;
        }
        flow[type].copied=true;setCopyBtn(type);renderFlow();
        msg.textContent=type.toUpperCase()+" report image copied. Now paste (Ctrl+V).";
        logActivity(type.toUpperCase()+" report image copied");
    }catch(error){msg.textContent="Error: "+error.message;}
}

/* ============================================================
 * SECTION 5: HTTP 4xx/5xx REPORT
 * ------------------------------------------------------------
 * - CSV columns used are editable in the "CSV Columns Used"
 *   field (defaults in HTTP_DEFAULT_COLS below).
 * - Mapping (code=description) is editable; used for chart and
 *   dashboard only. The report text shows only codes.
 * - Report Type: with / without HTTP code status details.
 * - Report format is built by buildHttpText() so it never breaks.
 * ============================================================ */
const HTTP_DEFAULT_COLS={
  time:"@timestamp, timestamp",
  status:"status, status.keyword, http.status_code, http_status",
  op:"ans_type, ans_type.keyword, operator, mno, op, carrier, provider, ans type",
  msg:"event.original, message, log, request"
};
let httpMap={...HTTP_STATUS_DESCRIPTIONS};
const mappingToText=o=>Object.entries(o).map(([k,v])=>k+"="+v).join("\n");
function textToMapping(t){const o={};t.split(/\r?\n/).forEach(l=>{const m=l.match(/^\s*(\d{3})\s*[=:\-]\s*(.+?)\s*$/);if(m)o[m[1]]=m[2];});return o;}
function getHttpDesc(code,fb="Unknown"){return httpMap[code]||fb;}
function httpCols(k){
  const el={time:"httpColTime",status:"httpColStatus",op:"httpColOp",msg:"httpColMsg"}[k];
  const v=$(el).value.split(",").map(x=>x.trim().toLowerCase()).filter(Boolean);
  return v.length?v:HTTP_DEFAULT_COLS[k].split(",").map(x=>x.trim().toLowerCase());
}
function toggleHttpAdv(){const d=$("httpAdvanced"),show=d.style.display==="none";
  if(show){askSettingsPassword(()=>{d.style.display="block";$("httpAdvBtn").textContent="Hide Settings";});return;}
  d.style.display="none";$("httpAdvBtn").textContent="View Settings (Report Type / CSV Columns / Mapping)";}
function hits0(c){return Object.keys(c).length;}
function saveHttpSettings(){
  httpMap=textToMapping($("httpMapping").value);
  lsSet("opshubHttpSettings",JSON.stringify({mode:$("httpDetailMode").value,time:$("httpColTime").value,status:$("httpColStatus").value,op:$("httpColOp").value,msg:$("httpColMsg").value,ops:$("httpOperators").value,startOv:$("httpStartOv").value,endOv:$("httpEndOv").value,mapping:$("httpMapping").value}));
  refreshHttpText();renderHttpChart();renderGraphs();
}
function resetHttpMapping(){$("httpMapping").value=mappingToText(HTTP_STATUS_DESCRIPTIONS);saveHttpSettings();}
function loadHttpSettings(){
  let s={};try{s=JSON.parse(lsGet("opshubHttpSettings")||"{}");}catch(e){}
  $("httpDetailMode").value=s.mode==="without"?"without":"with";
  $("httpColTime").value=s.time||HTTP_DEFAULT_COLS.time;
  $("httpColStatus").value=s.status||HTTP_DEFAULT_COLS.status;
  $("httpColOp").value=s.op||HTTP_DEFAULT_COLS.op;
  $("httpColMsg").value=s.msg||HTTP_DEFAULT_COLS.msg;
  $("httpOperators").value=s.ops||REPORT_OPERATORS.join(", ");
  $("httpStartOv").value=s.startOv||"";$("httpEndOv").value=s.endOv||"";
  $("httpMapping").value=s.mapping||mappingToText(HTTP_STATUS_DESCRIPTIONS);
  httpMap=textToMapping($("httpMapping").value);
}
["httpDetailMode","httpColTime","httpColStatus","httpColOp","httpColMsg","httpOperators","httpStartOv","httpEndOv"].forEach(id=>$(id).addEventListener("input",saveHttpSettings));

/* Detect operator code from a raw value */
function detectOperator(raw){
    if(!raw)return null;
    const lower=String(raw).toLowerCase().trim();
    if(!lower)return null;
    const ops=getOperators(),toks=lower.split(/[^a-z0-9]+/).filter(Boolean);
    /* 1) first word equals an operator code: "rb", "bl-proxy", "mtn/txn", "rb-proxy" */
    if(toks.length){const c=ops.find(o=>o.toLowerCase()===toks[0]);if(c)return c;}
    /* 2) full names (Grameenphone, Robi ...) */
    for(const [c,al] of Object.entries(OPERATOR_ALIASES))if(ops.includes(c))for(const a of al)if(a.length>3&&lower.includes(a))return c;
    /* 3) any word equals an operator code */
    for(const t of toks){const c=ops.find(o=>o.toLowerCase()===t);if(c)return c;}
    return null;
}

/* HTTP status: from status column, else read from the log line:  "POST /x HTTP/1.1" 400 151 */
function httpStatusOf(r,si,mis){
    if(si>=0){const v=String(r[si]||"").trim();if(/^[45]\d\d$/.test(v))return v;}
    for(const mi of mis){
        const t=String(r[mi]||"");
        let m=t.match(/HTTP\/\d(?:\.\d)?"?\s+(\d{3})\b/i)||t.match(/"\s+(\d{3})\s+\d+/)||t.match(/\bstatus[=: "]+(\d{3})\b/i);
        if(m)return m[1];
    }
    return "";
}
function floorMin(d){const x=new Date(d);x.setSeconds(0,0);return x;}

/* Report text. Line: "GP   : 15 hits (400-5, 404-10)"  (codes only, colons aligned) */
function buildHttpText(){
  const h=reportData.http;if(!h||!h.ops)return "";
  const withDetail=$("httpDetailMode").value!=="without";
  const base=getOperators();
  const names=[...base,...Object.keys(h.ops).filter(o=>o!=="UNKNOWN"&&!base.includes(o))];
  if(h.ops.UNKNOWN)names.push("UNKNOWN");
  const w=Math.max(4,...names.map(n=>n.length));
  const line=op=>{
    const n=h.ops[op]||0;
    const d=Object.entries(h.opStatus[op]||{}).sort((a,b)=>a[0].localeCompare(b[0],undefined,{numeric:true})).map(([c,v])=>`${c}-${v}`).join(", ");
    return `${op.padEnd(w)} : ${n} hits${n&&withDetail?` (${d})`:""}`;
  };
  const sOv=parseTimestamp($("httpStartOv").value),eOv=parseTimestamp($("httpEndOv").value);
  return [`${formatTimestampNoMs(sOv||floorMin(h.start))} - ${formatTimestampNoMs(eOv||floorMin(h.end))}`,"",...names.map(line),"",`Reporter: ${getSelectedReporter()}`,`Status  : ${getStatus("http")}`].join("\n");
}
function refreshHttpText(){
  if(!reportData.http||!reportData.http.ops)return;
  reportData.http.text=buildHttpText();
  $("httpReportPreview").textContent=reportData.http.text;
}
function renderHttpChart(){
  const h=reportData.http;
  if(!h||!h.counts){$("httpChart").innerHTML="";return;}
  const items=Object.entries(h.counts).sort((a,b)=>b[1]-a[1]);
  const max=Math.max(1,...items.map(x=>x[1]));
  $("httpChart").innerHTML=items.map(([code,count])=>`<div style="display:grid;grid-template-columns:55px 1fr 55px;align-items:center;gap:10px">
    <strong>${escapeHTML(code)}</strong>
    <div><div style="font-size:11px;color:#64748b;margin-bottom:3px">${escapeHTML(getHttpDesc(code))}</div>
    <div style="height:18px;background:#edf0f7;border-radius:5px;overflow:hidden"><div style="height:100%;width:${count/max*100}%;background:${code[0]==="5"?"#d04444":"#16a34a"};border-radius:5px"></div></div></div>
    <span style="text-align:right;font-weight:bold">${count}</span></div>`).join("")||"No 4xx/5xx data";
}

/* Reset all 4xx/5xx output to empty (no file selected) */
function resetHttpOutput(msg){
  reportData.http=null;
  flow.http.gen=false;flow.http.copied=false;
  $("httpTotal").textContent="0";$("http4xx").textContent="0";$("http5xx").textContent="0";$("httpOperatorsCount").textContent="0";
  $("httpChart").innerHTML="";
  $("httpReportPreview").textContent="Report not generated yet.";
  $("httpReportExportActions").style.display="none";
  $("httpMessage").textContent=msg||"Upload the CSV and click Generate.";
  renderFlow();
}

/* Show which CSV fields are used */
async function describeHttpFields(f){
  const el=$("httpFields");
  if(!f){el.textContent="";return;}
  try{
    const rows=parseCSV(await f.text());
    const h=rows[0].map(x=>x.trim().toLowerCase());
    const pick=n=>{const i=findColumn(h,n);return i>=0?rows[0][i].trim():null;};
    const t=pick(httpCols("time")),st=pick(httpCols("status")),op=pick(httpCols("op")),ms=pick(httpCols("msg"));
    const f2=v=>v?`<b>${escapeHTML(v)}</b>`:'<b style="color:#d04444">not found</b>';
    el.innerHTML=`Fields used → time: ${f2(t)} · status: ${st?f2(st):(ms?`<b>from log line (${escapeHTML(ms)})</b>`:f2(null))} · operator: ${f2(op)} · ${rows.length-1} rows`;
  }catch(e){el.textContent="Could not read file fields.";}
}
$("httpFile").addEventListener("change",function(){
  const f=this.files[0];
  Object.assign(flow.http,{up:!!f,gen:false,copied:false,name:f?f.name:""});
  $("httpFileStatus").textContent=f?`Uploaded: ${f.name}`:"No file selected";
  resetHttpOutput(f?"File selected. Click Generate.":"Upload the CSV and click Generate.");
  describeHttpFields(f);
  if(f)logActivity("4xx/5xx CSV uploaded: "+f.name);
});

async function generateHTTPReport(){
  try{
    const file=$("httpFile").files[0];
    if(!file){
      /* No CSV uploaded -> generate a BLANK report (all operators 0 hits) */
      const now=new Date();
      reportData.http={ops:{},opStatus:{},counts:{},hits:0,t4:0,t5:0,opHits:{},start:now,end:now,text:""};
      refreshHttpText();
      $("httpReportExportActions").style.display="flex";
      $("httpTotal").textContent="0";$("http4xx").textContent="0";$("http5xx").textContent="0";$("httpOperatorsCount").textContent="0";
      renderHttpChart();
      flow.http.gen=true;flow.http.copied=false;renderFlow();
      $("httpMessage").textContent="Blank 4xx/5xx report generated (no CSV uploaded).";
      return;
    }
    const rows=parseCSV(await file.text());
    if(rows.length<2)throw Error("CSV has no data rows.");
    const headers=rows[0].map(x=>x.trim().toLowerCase());
    const ti=findColumn(headers,httpCols("time")),si=findColumn(headers,httpCols("status")),oi=findColumn(headers,httpCols("op"));
    const mis=httpCols("msg").map(n=>headers.indexOf(n)).filter(i=>i>=0);
    if(ti<0)throw Error("Time column not found (see 'CSV Columns Used'). CSV headers: "+rows[0].join(", "));
    if(si<0&&!mis.length)throw Error("No status or log/message column found (see 'CSV Columns Used'). CSV headers: "+rows[0].join(", "));

    const counts={},ops={},opStatus={},times=[];
    rows.slice(1).forEach(r=>{
      const status=httpStatusOf(r,si,mis);
      if(!status)return;
      counts[status]=(counts[status]||0)+1;
      const op=detectOperator(oi>=0?String(r[oi]||"").trim():"")||"UNKNOWN";
      ops[op]=(ops[op]||0)+1;
      opStatus[op]=opStatus[op]||{};
      opStatus[op][status]=(opStatus[op][status]||0)+1;
      const d=parseTimestamp(r[ti]);if(d)times.push(d);
    });
    if(!hits0(counts))throw Error("No 4xx/5xx status found in the file.");
    if(!times.length)throw Error("No valid time values found in the time column.");
    times.sort((a,b)=>a-b);

    const hits=Object.values(counts).reduce((a,b)=>a+b,0);
    const t4=Object.entries(counts).filter(([c])=>c[0]==="4").reduce((a,[,n])=>a+n,0);
    reportData.http={ops,opStatus,counts,hits,t4,t5:hits-t4,opHits:{...ops},start:times[0],end:times[times.length-1],text:""};
    refreshHttpText();
    $("httpReportExportActions").style.display="flex";
    $("httpTotal").textContent=hits;$("http4xx").textContent=t4;$("http5xx").textContent=hits-t4;
    $("httpOperatorsCount").textContent=Object.keys(ops).filter(o=>o!=="UNKNOWN").length;
    renderHttpChart();
    $("httpFields").innerHTML=$("httpFields").innerHTML.replace(/ · Processed.*$/,"")+` · Processed: ${hits} of ${rows.length-1} rows are 4xx/5xx`;
    flow.http.gen=true;flow.http.copied=false;renderFlow();
    $("httpFileStatus").textContent=`Uploaded: ${file.name}  ·  Generated`;
    $("httpMessage").textContent="HTTP 4xx/5xx report generated.";
    logActivity("4xx/5xx report generated ("+hits.toLocaleString()+" hits)");
  }catch(e){$("httpMessage").textContent="Error: "+e.message;}
}

$("httpReportStatus").addEventListener("input",()=>{renderFlow();refreshHttpText();});

/* WhatsApp uses a proportional font; ``` shows the text in monospace so ":" stays aligned */
function whatsappText(t){return "```"+t+"```";}
async function copyHTTPReport(){
  if(!reportData.http){alert("Generate the HTTP report first.");return;}
  const ok=await copyTextSmart(whatsappText(reportData.http.text));
  if(ok){flow.http.copied=true;renderFlow();$("httpMessage").textContent="Copied: 4xx/5xx report copied to clipboard.";logActivity("4xx/5xx report copied");}
  else $("httpMessage").textContent="Copy failed. Please select and copy the report manually.";
}
function downloadHTTPReport(){
  if(!reportData.http){alert("Generate the HTTP report first.");return;}
  const url=URL.createObjectURL(new Blob([reportData.http.text],{type:"text/plain;charset=utf-8"}));
  const a=document.createElement("a");a.href=url;a.download="HTTP-4xx-5xx-Report.txt";a.click();
  URL.revokeObjectURL(url);
}

/* ============================================================
 * SECTION 6: NAVIGATION
 * ============================================================ */
function setNavActive(view){document.querySelectorAll('.sidebar .nav').forEach(n=>n.classList.toggle('active',n.dataset.view===view));}
function hideExtraPages(){
  document.querySelectorAll('.extra-page').forEach(p=>p.style.display='none');
  document.querySelectorAll('.tabs span').forEach(t=>t.classList.remove('active'));
}
function showPage(key){
  const page=$('page-'+key);
  if(!page)return;
  hideExtraPages();
  $('homeDashboard').style.display='none';
  $('reportContent').style.display='none';
  page.style.display='block';
  document.querySelector('.tabs').style.display='flex';
  document.querySelector('.topbar').style.display='flex';
  document.querySelector('.topbar strong').textContent=page.dataset.title;
  const t=document.querySelector('.tabs [data-tab="'+key+'"]');
  if(t)t.classList.add('active');
  setNavActive(key);
}
function showDashboard(){
  hideExtraPages();
  $('homeDashboard').style.display='flex';
  $('reportContent').style.display='none';
  document.querySelector('.tabs').style.display='none';
  document.querySelector('.topbar').style.display='none';
  setNavActive('dashboard');renderFlow();
}
function switchReportTab(tab){
  hideExtraPages();
  $('homeDashboard').style.display='none';
  $('reportContent').style.display='block';
  document.querySelector('.tabs').style.display='flex';
  document.querySelector('.topbar').style.display='flex';
  const content=$('reportContent'),http=$('httpReportSection');
  [...content.children].forEach(el=>{
    if(el===http)el.style.display=tab==='http'?'block':'none';
    else if(el.id==='reporterSection')el.style.display='';
    else el.style.display=tab==='http'?'none':'';
  });
  $('tabHttp').classList.toggle('active',tab==='http');
  $('tabDLR').classList.toggle('active',tab==='dlr');
  $('pageTitle').innerHTML='';
  $('pageTitle').style.display='none';
  document.querySelector('.topbar strong').textContent=tab==='http'?'4xx/5xx Report':'DLR Report';
  setNavActive(tab);
}
function updateHomeClock(){
  const now=new Date(),o={timeZone:'Asia/Dhaka'};
  $('homeClock12').textContent=new Intl.DateTimeFormat('en-US',{...o,hour:'2-digit',minute:'2-digit',second:'2-digit',hour12:true}).format(now);
  $('homeClock24').textContent=new Intl.DateTimeFormat('en-GB',{...o,hour:'2-digit',minute:'2-digit',second:'2-digit',hour12:false}).format(now);
  $('homeClockDate').textContent=new Intl.DateTimeFormat('en-GB',{...o,weekday:'long',day:'2-digit',month:'long',year:'numeric'}).format(now);
}
updateHomeClock();setInterval(updateHomeClock,1000);

/* ============================================================
 * SECTION 7: INITIALISE
 * ============================================================ */
loadHttpSettings();
loadDlrSettings();
resetHttpOutput();
loadSettings();
updateReportInformation();
showDashboard();

/* Remove any stray "<!DOCTYPE html>" text that might show on the page */
(function(){
  const w=document.createTreeWalker(document.body,NodeFilter.SHOW_TEXT),bad=[];
  while(w.nextNode()){
    const n=w.currentNode,p=n.parentNode.nodeName;
    if(p!=="SCRIPT"&&p!=="STYLE"&&p!=="TEXTAREA"&&/doctype\s+html/i.test(n.nodeValue))bad.push(n);
  }
  bad.forEach(n=>n.remove());
})();
</script>
</body>
</html>
