
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Report Operation - ITBL Report Regenerator</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
:root {
    --primary:#e3b400;
    --primary-dark:#b58b00;
    --dark:#202b45;
    --muted:#718096;
    --border:#e1e7f0;
    --background:#f7f8fc;
    --success:#16834a;
    --danger:#d04444;
    --warning:#c58a00;
    --yellow-light:#fff8d9;
}
*{box-sizing:border-box;font-family:'Times New Roman',Times,serif!important}
body{margin:0;background:var(--background);color:var(--dark);font-family:Arial,sans-serif;font-size:15px}
button,input,select{font:inherit}
.app{display:flex;min-height:100vh}
.sidebar{width:220px;background:#fff;border-right:1px solid var(--border);padding:24px 14px;flex-shrink:0}
.brand{color:#202b45;font-size:19px;font-weight:800;line-height:1.4;margin:0 10px 35px;border-left:5px solid var(--primary);padding-left:10px}
.nav{padding:13px 12px;border-radius:8px;margin-bottom:5px;color:#586780}
.nav.active{background:var(--yellow-light);color:#8c6a00;font-weight:bold;border-left:3px solid var(--primary)}
.main{flex:1;min-width:0}
.nav{cursor:pointer}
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
.tabs span{white-space:nowrap;color:#65728a}
.tabs .active{color:#927000;font-weight:bold;border-bottom:3px solid var(--primary);padding-bottom:10px}
.content{max-width:1350px;margin:auto;padding:25px}
.page-title{font-size:25px;margin:0 0 22px}
.card{background:white;border:1px solid var(--border);border-radius:12px;margin-bottom:20px;overflow:hidden;box-shadow:0 3px 12px rgba(30,50,90,.035)}
.card-title{padding:17px 22px;border-bottom:1px solid #edf0f5;border-left:4px solid var(--primary);font-weight:bold;font-size:15px;display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap}
.card-body{padding:22px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.field label{display:block;margin-bottom:8px;color:var(--muted);font-size:12px;font-weight:bold}
.field input,.field select{width:100%;padding:12px;border:1px solid #ccd5e4;border-radius:7px;background:white;color:var(--dark)}
.field input:focus,.field select:focus{outline:none;border-color:var(--primary-dark);box-shadow:0 0 0 3px rgba(227,180,0,.14)}
.upload-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.upload-box{text-align:center;padding:25px 18px;border:1px dashed #bdc9dd;border-radius:10px;background:#fffdf4}
.upload-box h3{margin:0 0 10px}
.upload-box input{width:100%;margin-top:12px}
.file-status{color:var(--muted);font-size:12px;margin-top:12px;overflow-wrap:anywhere}
.btn{padding:11px 16px;border:none;border-radius:7px;background:var(--primary);color:#202b45;font-weight:bold;cursor:pointer;transition:.2s}
.btn:hover{background:#f0c72c;transform:translateY(-1px)}
.btn.secondary{background:#edf0f7;color:#34425e}
.btn.secondary:hover{background:#fff0b8}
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
/* HTTP 4xx/5xx report text - Times New Roman, clean serial layout */
.http-report-text{font-family:'Times New Roman',Times,serif!important;font-size:14px;line-height:1.9;white-space:pre-wrap;background:#fffdf4;color:#1c2433;padding:28px;border:1px solid #e0e5ed;border-radius:8px;overflow-wrap:anywhere}
.empty-row{text-align:center!important;color:#8993a5}
.company-edit{display:flex;gap:9px;align-items:end;flex-wrap:wrap}
.company-edit .field{flex:1;min-width:200px}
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
.dashboard-status{display:grid;grid-template-columns:180px 1fr;gap:15px;margin-top:15px;padding:15px;border:1px solid var(--border);border-radius:9px;background:#fffdf4}
.status-pill{display:inline-block;padding:7px 14px;border-radius:20px;background:#e4f5eb;color:var(--success);font-size:12px;font-weight:bold}
.status-pill.warning{background:#fff1d5;color:#a66c00}
.status-pill.critical{background:#ffe6e6;color:var(--danger)}
.status-detail{font-size:12px;line-height:1.8}
.status-edit{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:10px}
.status-edit input,.status-edit select{width:100%;padding:9px;border:1px solid #ccd5e4;border-radius:7px}
.status-edit label{display:block;font-size:11px;color:var(--muted);font-weight:bold;margin-bottom:6px}
.field input.mini{width:100%}
.btn.secondary.done{background:#e4f5eb;color:var(--success)}
.file-status.ok{color:var(--success);font-weight:bold}
.card-body.compact{padding:12px}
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
@media(max-width:950px){.reporter-grid{grid-template-columns:repeat(6,minmax(0,1fr))}.dashboard-grid{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:850px){.sidebar{display:none}.content{padding:14px}.grid,.upload-grid{grid-template-columns:1fr}.report{padding:18px}.report h2{font-size:25px}.report th,.report td{padding:8px 5px;font-size:11px}.summary{gap:13px;font-size:13px}.clock-wrap{min-width:200px}}
@media(max-width:560px){.reporter-grid{grid-template-columns:repeat(2,minmax(0,1fr))}.dashboard-status{grid-template-columns:1fr}.status-edit{grid-template-columns:1fr}}
</style>
</head>

<body>
<div class="app">

<aside class="sidebar">
    <div class="brand">Report Operations</div>
    <div class="nav active" data-view="dashboard" onclick="showDashboard()">Dashboard</div>
    <div class="nav" onclick="showDashboard()">Daily Shift Report</div>
    <div class="nav" onclick="showDashboard()">9xxx Report</div>
    <div class="nav" onclick="showDashboard()">1xxx Report</div>
    <div class="nav" data-view="http" onclick="switchReportTab('http')">4xx/5xx Report</div>
    <div class="nav" data-view="dlr" onclick="switchReportTab('dlr')">DLR Report</div>
    <div class="nav" onclick="showDashboard()">Delay Report</div>
    <div class="nav" onclick="showDashboard()">MNP Status Report</div>
    <div class="nav" onclick="showDashboard()">Others</div>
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
    <span>9xxx Report</span><span>1xxx Report</span>
    <span id="tabHttp" onclick="switchReportTab('http')">4xx/5xx Report</span><span id="tabDLR" class="active" onclick="switchReportTab('dlr')">DLR Report</span>
    <span>Delay Report</span><span>Others</span>
</div>

<section id="homeDashboard" class="home-dashboard">
  <div class="home-branding">
    <img class="home-logo" src="data:image/webp;base64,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" alt="Infozillion Teletech BD logo">
    <h1>Infozillion Teletech BD Ltd.</h1>
    <div class="home-time"><span class="clock-label">BANGLADESH TIME · UTC+6</span><strong id="homeClock12">--:--:-- --</strong><span id="homeClock24">--:--:--</span><span id="homeClockDate"></span></div>
  </div>
  <p class="home-welcome">Welcome to ITBL Report Regenerator</p>
  <div class="flow-wrap home-flow" id="flowHome"></div>
  <div class="home-graphs" id="homeGraphs"></div>
</section>

<main class="content" id="reportContent" style="display:none">
<h1 class="page-title" id="pageTitle">DLR <span style="color:#c49a00">Report Generator</span></h1>

<!-- REPORTER NAMES (right after status) -->
<section class="card" id="reporterSection">
    <div class="card-title"><span>Report Prepared By – 11 Persons</span><button class="btn small" onclick="saveSettings()">Save Names</button></div>
    <div class="card-body">
        <div class="reporter-grid" id="reporterGrid"></div>
        <p class="small-note">Select only the person who prepared the report. Names are saved automatically.</p>
    </div>
</section>

<!-- REPORT STATUS (MNO & IPTSP separate, one line) -->
<section class="card" id="statusSection">
    <div class="card-title"><span>Report Status</span><button class="btn small" onclick="saveSettings()">Save</button></div>
    <div class="card-body">
        <div class="grid">
            <div class="field"><label>MNO Report Status (editable)</label><input id="dlrStatusMno" type="text" value="Normal" placeholder="Normal / Resolved / Monitoring"></div>
            <div class="field"><label>IPTSP Report Status (editable)</label><input id="dlrStatusIptsp" type="text" value="Normal" placeholder="Normal / Resolved / Monitoring"></div>
        </div>
    </div>
</section>

<!-- STATISTICS FLOW (replaces Monitoring Window) -->
<section class="card" id="statsSection">
    <div class="card-title">Statistics — Live Flow</div>
    <div class="card-body compact"><div class="flow-wrap" id="flowDlr"></div></div>
</section>

<!-- UPLOAD -->
<section class="card">
    <div class="card-title">Upload DLR CSV Files</div>
    <div class="card-body upload-grid">
        <div class="upload-box">
            <h3>📁 DLR MNO</h3>
            <p class="small-note">Upload MNO CSV file</p>
            <input type="file" id="mnoFile" accept=".csv">
            <div class="file-status" id="mnoFileStatus">No file selected</div>
        </div>
        <div class="upload-box">
            <h3>📁 DLR IPTSP</h3>
            <p class="small-note">Upload IPTSP CSV file</p>
            <input type="file" id="iptspFile" accept=".csv">
            <div class="file-status" id="iptspFileStatus">No file selected</div>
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
        </div>
        <div class="actions">
            <button class="btn secondary" onclick="downloadCSV('iptsp')">IPTSP Summary CSV</button>
            <button class="btn secondary" id="copyBtn-iptsp" onclick="copyImage('iptsp')">Copy IPTSP Image</button>
        </div>
        <p class="small-note" id="workingFiles" style="margin:14px 0 0">Working files: none uploaded yet.</p>
        <p id="message" class="status-message">Upload a CSV file to generate a report.</p>
    </div>
</section>

<!-- HTTP 4xx/5xx REPORT -->
<section class="card" id="httpReportSection" style="display:none">
 <div class="card-title">HTTP 4xx / 5xx Report</div>
 <div class="card-body">
  <p class="small-note">Upload the HTTP 4xx/5xx CSV. Start/end time are read from @timestamp. Operator with the highest hit count is shown automatically.</p>
  <div class="upload-box"><h3>📁 HTTP 4xx / 5xx CSV</h3><input type="file" id="httpFile" accept=".csv"><div class="file-status" id="httpFileStatus">No file selected</div><div class="small-note" id="httpFields" style="margin-top:6px"></div></div>
  <label for="httpReportStatus"><strong>Report Status</strong> (default: Normal; editable):</label><input id="httpReportStatus" type="text" value="Normal" placeholder="Normal" style="max-width:420px;margin:8px 0 14px;width:100%">
  <div class="actions"><button class="btn" onclick="generateHTTPReport()">Generate 4xx/5xx Report</button></div>
  <p id="httpMessage" class="status-message">Upload the CSV and click Generate.</p>
  <section class="card" style="margin-top:20px"><div class="card-title">4xx/5xx Dashboard — Chart</div><div class="card-body"><div class="dashboard-grid"><div class="stat-card"><small>TOTAL 4xx/5xx HITS</small><strong id="httpTotal">0</strong></div><div class="stat-card error"><small>4xx HITS</small><strong id="http4xx">0</strong></div><div class="stat-card warning"><small>5xx HITS</small><strong id="http5xx">0</strong></div><div class="stat-card success"><small>OPERATORS</small><strong id="httpOperatorsCount">0</strong></div></div><div id="httpChart" style="margin-top:18px;display:grid;gap:10px"></div></div></section>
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
                <div class="report-company">
                    <span class="company-report-name">Infozillion Teletech BD Ltd.</span>, Service Assurance Department
                </div>
                <img class="report-logo" id="mnoLogo" src="data:image/webp;base64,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" alt="Infozillion Teletech BD logo">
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
                <div class="report-company">
                    <span class="company-report-name">Infozillion Teletech BD Ltd.</span>, Service Assurance Department
                </div>
                <img class="report-logo" id="iptspLogo" src="data:image/webp;base64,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" alt="Infozillion Teletech BD logo">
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
 * SECTION 1: CONFIGURATION & ERROR CODE MAPPINGS
 * ------------------------------------------------------------
 * Edit these dictionaries to add/change code descriptions.
 *   - DLR_ERROR_DESCRIPTIONS  : used by MNO & IPTSP reports (1000-1429)
 *   - HTTP_STATUS_DESCRIPTIONS: used by the 4xx/5xx report
 *   - HTTP_OPERATORS          : operator codes for 4xx/5xx report
 *   - OPERATOR_ALIASES        : full-name aliases (Grameenphone->GP)
 * ============================================================ */

/* Company name shown on every report header (hardcoded - not editable in UI) */
const COMPANY_NAME="Infozillion Teletech BD Ltd.";

/* ---- DLR Error Code Mapping (1000-1429) ----
 * Add or edit entries here when new codes appear. */
const DLR_ERROR_DESCRIPTIONS = {
    "1000":"Success",
    "1001":"IP Blacklist",
    "1002":"Invalid Username",
    "1003":"Invalid Password",
    "1004":"Parameter missing",
    "1005":"Invalid Parameter",
    "1006":"CLI/Masking Invalid",
    "1007":"Account Barred",
    "1008":"Insufficient Balance",
    "1009":"DND User",
    "1010":"Invalid MSISDN",
    "1011":"Duplicate Transaction ID",
    "1012":"Message lengths exceed",
    "1013":"No Request found",
    "1014":"Delivery pending",
    "1015":"TPS Limit Exceeded",
    "1016":"Number Barred",
    "1017":"API is not allowed for user",
    "1018":"No Live Campaign",
    "1019":"Messagebody Invalid",
    "1020":"Internal Server Error",
    "1021":"CLI/Masking Already Exists",
    "1050":"Allowed campaigns limit exceeded",
    "1051":"Allowed SMS quota is completed",
    "1052":"Submission record not found",
    "1053":"Invalid Transaction Id",
    "1054":"MSISDN Limit Exceeded",
    "1429":"Too Many Request. Try in a Minute."
};

/* ---- HTTP 4xx/5xx Status Code Mapping ----
 * Standard HTTP status descriptions. Add/edit entries here when needed.
 * This mapping is used in the 4xx/5xx chart and report text so that
 * every status code shows its meaning automatically. */
const HTTP_STATUS_DESCRIPTIONS = {
    "400":"Bad Request",
    "401":"Unauthorized",
    "402":"Payment Required",
    "403":"Forbidden",
    "404":"Not Found",
    "405":"Method Not Allowed",
    "406":"Not Acceptable",
    "407":"Proxy Authentication Required",
    "408":"Request Timeout",
    "409":"Conflict",
    "410":"Gone",
    "411":"Length Required",
    "412":"Precondition Failed",
    "413":"Payload Too Large",
    "414":"URI Too Long",
    "415":"Unsupported Media Type",
    "416":"Range Not Satisfiable",
    "417":"Expectation Failed",
    "418":"I'm a teapot",
    "421":"Misdirected Request",
    "422":"Unprocessable Entity",
    "423":"Locked",
    "424":"Failed Dependency",
    "425":"Too Early",
    "426":"Upgrade Required",
    "428":"Precondition Required",
    "429":"Too Many Requests",
    "431":"Request Header Fields Too Large",
    "451":"Unavailable For Legal Reasons",
    "500":"Internal Server Error",
    "501":"Not Implemented",
    "502":"Bad Gateway",
    "503":"Service Unavailable",
    "504":"Gateway Timeout",
    "505":"HTTP Version Not Supported",
    "506":"Variant Also Negotiates",
    "507":"Insufficient Storage",
    "508":"Loop Detected",
    "510":"Not Extended",
    "511":"Network Authentication Required"
};

/* Operator codes recognised in the HTTP 4xx/5xx report.
 * Values like "rb-proxy" are normalised to "RB". */
const REPORT_OPERATORS=["GP","RB","BL","TT","ADN","FN","MN","BR","RT","AIT","MTN","PRM","RCO","BN","WBL","RDT","BOS","BTC","LNK","ICO","AGI","ICC","RGI","TIL"];
const HTTP_OPERATORS=["GP","RB","BL","TT","ADN","FN","MN","BR","RT","AIT","MTN","PRM","RCO","BN","WBL","RDT","BOS","BTC","LNK","ICO","AGI","ICC","RGI","TIL"];

/* Full-name aliases so the detector also matches "Grameenphone",
 * "Robi", "Banglalink", etc. - not just short codes. */
const OPERATOR_ALIASES={
    "GP":["grameenphone","grameen","gp"],
    "RB":["robi","axiata","rb"],
    "BL":["banglalink","bl"],
    "TT":["teletalk","tt"],
    "MTN":["mtn"],
    "ADN":["adn"],
    "FN":["fn"],
    "MN":["mn"],
    "BR":["br"],
    "RT":["rt"],
    "AIT":["ait"],
    "PRM":["prm"],
    "RCO":["rco"],
    "BN":["bn"],
    "WBL":["wbl"],
    "RDT":["rdt"],
    "BOS":["bos"],
    "BTC":["btc"],
    "LNK":["lnk"],
    "ICO":["ico"],
    "AGI":["agi"],
    "ICC":["icc"],
    "RGI":["rgi"],
    "TIL":["til"]
};

/* ============================================================
 * SECTION 2: GLOBAL STATE & HELPERS
 * ============================================================ */

/* Shortcut for document.getElementById */
const $ = id => document.getElementById(id);

/* Holds parsed report data for each report type */
const reportData = {mno:null,iptsp:null,http:null};
const flow={mno:{up:false,gen:false,copied:false,name:""},iptsp:{up:false,gen:false,copied:false,name:""},http:{up:false,gen:false,copied:false,name:""}};
function statusColor(t){return /resolved|normal|completed|stable/i.test(t)?"#16834a":/fail|error|critical|persist/i.test(t)?"#d04444":"#a07800";}
function getStatus(type){const id=type==="mno"?"dlrStatusMno":type==="iptsp"?"dlrStatusIptsp":"httpReportStatus";return ($(id).value||"").trim()||"Normal";}
function setFileStatus(type){
    const f=flow[type],el=$(type+"FileStatus");
    el.classList.toggle("ok",f.up);
    el.innerHTML=f.up?"✔ Uploaded: "+escapeHTML(f.name)+(f.gen?" &nbsp;·&nbsp; ✔ Generated":""):"No file selected";
}
function setCopyBtn(type){
    const b=$("copyBtn-"+type);if(!b)return;
    b.classList.toggle("done",flow[type].copied);
    b.textContent=flow[type].copied?"✔ Copied":"Copy "+type.toUpperCase()+" Image";
}
function flowRow(key,label){
    const f=flow[key],d=reportData[key],st=getStatus(key),col=statusColor(st);
    const node=(t,on)=>`<span class="fnode ${on?"on":""}">${on?"✔":"○"} ${t}</span>`;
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
function renderGraphs(){
    const g=$("homeGraphs");if(!g)return;
    const card=(t,body)=>`<div class="gcard"><h4>${t}</h4>${body}</div>`;
    const dl=k=>{const d=reportData[k];return d?stack(d.success,d.errors,"#16834a","#d04444","Success","Error"):stack(0,0);};
    const top=k=>{const d=reportData[k];return d?hbars(d.counts.filter(c=>c.code!=="1000").sort((a,b)=>b.count-a.count).slice(0,5).map(c=>({l:c.code+" "+c.description,v:c.count})),"#d04444"):hbars([]);};
    const h=reportData.http,ok=h&&h.counts;
    g.innerHTML=card("DLR MNO — Success vs Error",dl("mno"))+card("DLR IPTSP — Success vs Error",dl("iptsp"))
      +card("MNO — Top Error Codes",top("mno"))+card("IPTSP — Top Error Codes",top("iptsp"))
      +card("4xx vs 5xx",ok?stack(h.t4,h.t5,"#e3b400","#d04444","4xx","5xx"):stack(0,0))
      +card("4xx/5xx by Status Code",ok?hbars(Object.entries(h.counts).sort((a,b)=>b[1]-a[1]).map(([c,n])=>({l:c+" "+(HTTP_STATUS_DESCRIPTIONS[c]||""),v:n,c:c[0]==="5"?"#d04444":"#e3b400"})),"#e3b400"):hbars([]))
      +card("Operator Hits (4xx/5xx)",ok?hbars(Object.entries(h.opHits).sort((a,b)=>b[1]-a[1]).map(([o,n])=>({l:o,v:n})),"#202b45"):hbars([]));
}
function renderFlow(){
    const hb=$("copyHttpBtn");
    if(hb){hb.classList.toggle("done",flow.http.copied);hb.textContent=flow.http.copied?"✔ Copied":"Copy Report";}
    const wf=$("workingFiles");
    if(wf){
        const parts=["mno","iptsp"].filter(t=>flow[t].up).map(t=>{const f=flow[t];return t.toUpperCase()+": "+f.name+(f.gen?" ✔ "+(f.records||0).toLocaleString()+" records processed":" (ready to generate)");});
        wf.textContent=parts.length?"Working files — "+parts.join("  |  "):"Working files: none uploaded yet.";
    }
    if($("flowDlr"))$("flowDlr").innerHTML=flowRow("mno","DLR MNO")+flowRow("iptsp","DLR IPTSP");
    if($("flowHome"))$("flowHome").innerHTML=flowRow("mno","DLR MNO")+flowRow("iptsp","DLR IPTSP")+flowRow("http","4xx / 5xx");
    renderGraphs();
}

/* ---- Bangladesh live clock (top bar) ---- */
function updateClock(){
    const now=new Date();
    const options={timeZone:"Asia/Dhaka",hour:"2-digit",minute:"2-digit",second:"2-digit"};
    $("clock12").textContent=new Intl.DateTimeFormat("en-US",{...options,hour12:true}).format(now);
    $("clock24").textContent="24-hour: "+new Intl.DateTimeFormat("en-GB",{...options,hour12:false}).format(now);
    $("clockDate").textContent=new Intl.DateTimeFormat("en-GB",{timeZone:"Asia/Dhaka",weekday:"short",day:"2-digit",month:"short",year:"numeric"}).format(now);
}
updateClock();
setInterval(updateClock,1000);

/* SAFE HTML */
function escapeHTML(value){
    return String(value??"").replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));
}

/* SETTINGS SAVE / LOAD */
function getSettings(){
    try{return JSON.parse(localStorage.getItem("opshubDLRSettings")||"{}");}
    catch(e){return {};}
}
function saveSettings(){
    const names=[...document.querySelectorAll(".reporter-name-input")].map(x=>x.value);
    const selected=document.querySelector('input[name="reporterSelect"]:checked');
    const settings={
        dlrStatusMno:$("dlrStatusMno").value,
        dlrStatusIptsp:$("dlrStatusIptsp").value,
        reporterNames:names,
        selectedReporter:selected?Number(selected.value):-1
    };
    localStorage.setItem("opshubDLRSettings",JSON.stringify(settings));
    updateReportInformation();
    $("message").textContent="Settings saved successfully.";
}
function loadSettings(){
    const s=getSettings();
    $("dlrStatusMno").value=s.dlrStatusMno||s.dlrReportStatus||"Normal";
    $("dlrStatusIptsp").value=s.dlrStatusIptsp||s.dlrReportStatus||"Normal";
    renderReporterNames(s.reporterNames&&s.reporterNames.some(Boolean)?s.reporterNames:["Ferdous","Shuvo","Borhan","Apu","Rahim","Nazmul","Mosahid","Mamun","Imtiaj","",""],s.selectedReporter??-1);
    updateReportInformation();
}
function renderReporterNames(names,selectedIndex){
    $("reporterGrid").innerHTML="";
    for(let i=0;i<11;i++){
        const item=document.createElement("div");
        item.className="reporter-item";
        item.innerHTML=`
            <input type="checkbox" name="reporterSelect" value="${i}" aria-label="Select reporter">
            <input type="text" class="reporter-name-input" placeholder="Person ${i+1}" aria-label="Person ${i+1} name">
        `;
        const checkbox=item.querySelector('input[type="checkbox"]');
        const text=item.querySelector('input[type="text"]');
        text.value=names[i]||"";
        checkbox.checked=selectedIndex===i;
        checkbox.addEventListener("change",()=>{
            if(checkbox.checked){
                document.querySelectorAll('input[name="reporterSelect"]').forEach(x=>{
                    if(x!==checkbox)x.checked=false;
                });
            }
            updateReporterHighlight();
            saveSettings();
        });
        text.addEventListener("input",saveSettings);
        $("reporterGrid").appendChild(item);
    }
    updateReporterHighlight();
}
function updateReporterHighlight(){
    document.querySelectorAll(".reporter-item").forEach(item=>{
        item.classList.toggle("selected",item.querySelector('input[type="checkbox"]').checked);
    });
}
function getSelectedReporter(){
    const selected=document.querySelector('input[name="reporterSelect"]:checked');
    if(!selected)return "Not specified";
    const name=selected.closest(".reporter-item").querySelector("input[type=text]").value.trim();
    return name||"Name not entered";
}

/* REPORT INFORMATION - pushes reporter & status into report preview */
function updateReportInformation(){
    const reporter=getSelectedReporter();
    document.querySelectorAll(".company-report-name").forEach(x=>x.textContent=COMPANY_NAME);
    document.querySelectorAll(".reporter-name").forEach(x=>x.textContent=reporter);
    ["mno","iptsp"].forEach(t=>{
        const st=getStatus(t);
        document.querySelectorAll("#"+t+"Report .report-status").forEach(x=>{x.textContent=st;x.style.color=statusColor(st);});
    });
    if(reportData.http&&reportData.http.text){
        reportData.http.text=reportData.http.text.split("\n").map(l=>l.startsWith("Reporter:")?"Reporter: "+reporter:l).join("\n");
        $("httpReportPreview").textContent=reportData.http.text;
    }
    renderFlow();
}
/* Auto-save when user types a status */
["dlrStatusMno","dlrStatusIptsp"].forEach(id=>$(id).addEventListener("input",()=>{updateReportInformation();saveSettings();}));

/* CSV PARSER */
function parseCSV(text){
    text=text.replace(/^\uFEFF/,"");
    const firstLine=text.split(/\r?\n/)[0]||"";
    const delimiters=[",",";","\t","|"];
    const delimiter=delimiters.reduce((best,current)=>firstLine.split(current).length>firstLine.split(best).length?current:best,",");
    const rows=[];let row=[];let cell="";let quoted=false;
    for(let i=0;i<text.length;i++){
        const char=text[i];
        if(char==='"'&&quoted&&text[i+1]==='"'){cell+='"';i++;}
        else if(char==='"'){quoted=!quoted;}
        else if(char===delimiter&&!quoted){row.push(cell);cell="";}
        else if((char==="\n"||char==="\r")&&!quoted){
            if(char==="\r"&&text[i+1]==="\n")i++;
            row.push(cell);
            if(row.some(v=>v.trim()!==""))rows.push(row);
            row=[];cell="";
        }else{cell+=char;}
    }
    row.push(cell);
    if(row.some(v=>v.trim()!==""))rows.push(row);
    return rows;
}

/* COLUMN FINDER */
function findColumn(headers,possibleNames){
    return headers.findIndex(header=>possibleNames.includes(header.toLowerCase().trim()));
}

/* STATUS CODE EXTRACTION */
function extractStatusCode(row,headers,messageIndex){
    const statusIndex=findColumn(headers,[
        "statuscode","status_code","status code","errorcode","error_code",
        "error code","responsecode","response_code","response code",
        "ansresponsecode","ans_response_code","ans response code"
    ]);
    if(statusIndex>=0){
        const value=(row[statusIndex]||"").trim();
        if(/^\d{3,5}$/.test(value))return value;
    }
    const message=messageIndex>=0?(row[messageIndex]||"").trim():"";
    if(!message)return "Unknown";
    const patterns=[
        /"(?:statusCode|status_code|errorCode|error_code|responseCode|response_code|ansResponseCode|code|status)"\s*:\s*["']?(\d{3,5})/i,
        /(?:statusCode|status_code|errorCode|error_code|responseCode|response_code|ansResponseCode|code|status)\s*[=:]\s*["']?(\d{3,5})/i,
        /^\s*(\d{3,5})(?:\s*[:\-]|$)/,
        /(?:HTTP|http)\s+(\d{3,5})\b/
    ];
    for(const pattern of patterns){const match=message.match(pattern);if(match)return match[1];}
    return "Unknown";
}

/* TIMESTAMP PARSER */
function parseTimestamp(value){
    if(!value)return null;
    value=value.trim();
    const match=value.match(/^([A-Za-z]{3})\s+(\d{1,2}),\s*(\d{4})\s*@\s*(\d{1,2}):(\d{2}):(\d{2})(?:\.(\d{1,3}))?$/);
    if(match){
        const months={Jan:0,Feb:1,Mar:2,Apr:3,May:4,Jun:5,Jul:6,Aug:7,Sep:8,Oct:9,Nov:10,Dec:11};
        return new Date(Number(match[3]),months[match[1]],Number(match[2]),Number(match[4]),Number(match[5]),Number(match[6]),Number((match[7]||"0").padEnd(3,"0")));
    }
    const parsed=new Date(value);
    return isNaN(parsed.getTime())?null:parsed;
}
function formatTimestamp(date){
    const month=date.toLocaleString("en-US",{month:"short"});
    const day=String(date.getDate()).padStart(2,"0");
    const year=date.getFullYear();
    const hours=String(date.getHours()).padStart(2,"0");
    const minutes=String(date.getMinutes()).padStart(2,"0");
    const seconds=String(date.getSeconds()).padStart(2,"0");
    const milliseconds=String(date.getMilliseconds()).padStart(3,"0");
    return `${month} ${day}, ${year} @ ${hours}:${minutes}:${seconds}.${milliseconds}`;
}

/* ANALYZE CSV */
function analyzeCSV(text){
    const rows=parseCSV(text);
    if(rows.length<2)throw new Error("CSV file has no data rows.");
    const headers=rows[0].map(h=>h.trim().toLowerCase());
    const messageIndex=findColumn(headers,["message","response","responsemessage","response_message","ansresponsemessage","ans_response_message"]);
    const timestampIndex=findColumn(headers,["@timestamp","timestamp"]);
    if(timestampIndex<0)throw new Error('The CSV file must contain an "@timestamp" column.');

    const counts={};const timestamps=[];
    for(let i=1;i<rows.length;i++){
        const row=rows[i];
        if(!row||row.every(v=>!v.trim()))continue;
        const code=extractStatusCode(row,headers,messageIndex);
        if(!counts[code])counts[code]={code,description:DLR_ERROR_DESCRIPTIONS[code]||"Unknown Error Code",count:0};
        counts[code].count++;
        const timestamp=parseTimestamp(row[timestampIndex]);
        if(timestamp)timestamps.push(timestamp);
    }
    if(!Object.keys(counts).length)throw new Error("No valid records found in CSV.");
    if(!timestamps.length)throw new Error('No valid timestamps found in "@timestamp".');
    timestamps.sort((a,b)=>a-b);

    const list=Object.values(counts);
    const total=list.reduce((sum,item)=>sum+item.count,0);
    const success=counts["1000"]?counts["1000"].count:0;
    return {counts:list,total,success,errors:total-success,start:timestamps[0],end:timestamps[timestamps.length-1]};
}

/* FILE SELECTION - shows "Uploaded" */
["mno","iptsp"].forEach(type=>{
    $(type+"File").addEventListener("change",function(){
        const f=this.files[0];
        Object.assign(flow[type],{up:!!f,gen:false,copied:false,name:f?f.name:""});
        reportData[type]=null;
        setFileStatus(type);setCopyBtn(type);renderFlow();
    });
});

/* GENERATE REPORT */
async function generateReport(type){
    const fileInput=$(type+"File");
    try{
        if(!fileInput.files.length)throw new Error("Please select the "+type.toUpperCase()+" CSV file first.");
        $("message").textContent="⏳ Processing "+fileInput.files[0].name+" ...";
        const text=await fileInput.files[0].text();
        const result=analyzeCSV(text);
        reportData[type]=result;
        renderReport(type,result);
        flow[type].gen=true;flow[type].records=result.total;flow[type].copied=false;setFileStatus(type);setCopyBtn(type);renderFlow();
        $("message").textContent="✔ "+type.toUpperCase()+" report generated successfully.";
    }catch(error){$("message").textContent="Error: "+error.message;}
}

/* RENDER REPORT */
function renderReport(type,data){
    const tbody=$(type+"Rows");
    tbody.innerHTML="";
    const sorted=[...data.counts].sort((a,b)=>{
        if(a.code==="1000")return -1;
        if(b.code==="1000")return 1;
        return a.code.localeCompare(b.code,undefined,{numeric:true});
    });
    sorted.forEach(item=>{
        const tr=document.createElement("tr");
        const pct=data.total?(item.count/data.total*100).toFixed(2):"0.00";
        [item.code,item.description,item.count.toLocaleString(),pct+"%"].forEach((value,index)=>{
            const td=document.createElement("td");
            td.textContent=value;
            if(index===3){td.style.color="#927000";td.style.fontWeight="bold";}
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

/* ============================================================
 * SECTION 8: IMAGE / PDF / CSV EXPORT FOR DLR REPORTS
 * ------------------------------------------------------------
 * The company logo is embedded directly in the report HTML
 * (no upload field anymore). These helpers render the report
 * card to PNG / JPG / PDF / CSV / clipboard.
 * ============================================================ */

/* CREATE CANVAS */
async function createReportCanvas(type){
    if(!reportData[type])throw new Error("Please generate the "+type.toUpperCase()+" report first.");
    updateReportInformation();
    return await html2canvas($(type+"Report"),{scale:2,backgroundColor:"#ffffff",useCORS:true});
}

/* PNG / JPG */
async function downloadImage(type,format){
    try{
        const canvas=await createReportCanvas(type);
        const link=document.createElement("a");
        link.download=type.toUpperCase()+"-DLR-Report."+format;
        link.href=canvas.toDataURL(format==="jpg"?"image/jpeg":"image/png",0.95);
        link.click();
    }catch(error){alert(error.message);}
}

/* PDF */
async function downloadPDF(type){
    try{
        const canvas=await createReportCanvas(type);
        const {jsPDF}=window.jspdf;
        const pdf=new jsPDF("p","mm","a4");
        const pageWidth=190,pageHeight=277;
        const imageHeight=canvas.height*pageWidth/canvas.width;
        const imageData=canvas.toDataURL("image/png");

        if(imageHeight<=pageHeight){
            pdf.addImage(imageData,"PNG",10,10,pageWidth,imageHeight);
        }else{
            let remaining=imageHeight,position=0;
            while(remaining>0){
                pdf.addImage(imageData,"PNG",10,10-position,pageWidth,imageHeight);
                remaining-=pageHeight;
                position+=pageHeight;
                if(remaining>0)pdf.addPage();
            }
        }
        pdf.save(type.toUpperCase()+"-DLR-Report.pdf");
    }catch(error){alert(error.message);}
}

/* SUMMARY CSV */
function downloadCSV(type){
    const data=reportData[type];
    if(!data){alert("Please generate the report first.");return;}
    const rows=[["Status Code","Error Description","Count","Percentage"]];
    data.counts.forEach(item=>{
        rows.push([item.code,item.description,item.count,(item.count/data.total*100).toFixed(2)+"%"]);
    });
    rows.push([]);
    rows.push(["Total",data.total]);
    rows.push(["Success",data.success]);
    rows.push(["Error",data.errors]);
    rows.push(["Reporter",getSelectedReporter()]);
    rows.push(["Report Status",getStatus(type)]);
    rows.push(["Monitoring Start",formatTimestamp(data.start)]);
    rows.push(["Monitoring End",formatTimestamp(data.end)]);
    const csv=rows.map(row=>row.map(value=>'"'+String(value??"").replace(/"/g,'""')+'"').join(",")).join("\r\n");
    const blob=new Blob(["\uFEFF"+csv],{type:"text/csv;charset=utf-8"});
    const url=URL.createObjectURL(blob);
    const link=document.createElement("a");
    link.href=url;
    link.download=type.toUpperCase()+"-DLR-Summary.csv";
    link.click();
    setTimeout(()=>URL.revokeObjectURL(url),1000);
}

/* COPY IMAGE - clipboard API first, then legacy fallback, then PNG download */
async function legacyCopyImage(canvas){
    const img=new Image();img.src=canvas.toDataURL("image/png");
    try{await img.decode();}catch(e){}
    const box=document.createElement("div");box.contentEditable="true";
    box.style.cssText="position:fixed;left:0;top:0;opacity:0;pointer-events:none";
    box.appendChild(img);document.body.appendChild(box);
    const range=document.createRange();range.selectNodeContents(box);
    const sel=window.getSelection();sel.removeAllRanges();sel.addRange(range);
    let ok=false;try{ok=document.execCommand("copy");}catch(e){}
    sel.removeAllRanges();box.remove();return ok;
}
async function copyImage(type){
    const msg=$("message");
    try{
        if(!reportData[type])throw new Error("Please generate the "+type.toUpperCase()+" report first.");
        updateReportInformation();
        msg.textContent="⏳ Copying "+type.toUpperCase()+" image ...";
        let done=false;
        if(navigator.clipboard&&window.ClipboardItem){
            try{
                const blobPromise=createReportCanvas(type).then(c=>new Promise(r=>c.toBlob(r,"image/png")));
                await navigator.clipboard.write([new ClipboardItem({"image/png":blobPromise})]);
                done=true;
            }catch(e){done=false;}
        }
        if(!done){
            const canvas=await createReportCanvas(type);
            done=await legacyCopyImage(canvas);
            if(!done){
                const a=document.createElement("a");a.download=type.toUpperCase()+"-DLR-Report.png";a.href=canvas.toDataURL("image/png");a.click();
                throw new Error("Browser blocked copy, so the PNG was downloaded instead.");
            }
        }
        flow[type].copied=true;setCopyBtn(type);renderFlow();
        msg.textContent="✔ "+type.toUpperCase()+" report image copied.";
    }catch(error){msg.textContent="Error: "+error.message;}
}

/* ============================================================
 * SECTION 9: HTTP 4xx/5xx REPORT
 * ------------------------------------------------------------
 * Reads the HTTP CSV, counts 4xx/5xx hits per status code and
 * per operator. Uses HTTP_STATUS_DESCRIPTIONS (Section 1) to
 * show the meaning of each code. Only operators with hits > 0
 * are listed (so the report is not cluttered with zeros).
 * Operator detection uses OPERATOR_ALIASES so full names like
 * "Grameenphone" or "Robi" are also matched.
 * ============================================================ */

/* Detect operator code from a raw value (case-insensitive).
 * Tries: exact match, prefix match, alias match, contains match. */
function detectOperator(rawValue){
    if(!rawValue) return null;
    const lower=String(rawValue).toLowerCase().trim();
    if(!lower) return null;
    /* 1. exact code match */
    for(const code of HTTP_OPERATORS){
        if(lower===code.toLowerCase()) return code;
    }
    /* 2. prefix match: "rb-proxy", "bl_proxy", "gp:server" */
    for(const code of HTTP_OPERATORS){
        const lc=code.toLowerCase();
        if(lower.startsWith(lc+"-")||lower.startsWith(lc+"_")||lower.startsWith(lc+" ")||lower.startsWith(lc+":")) return code;
    }
    /* 3. alias match: "grameenphone" -> GP, "robi" -> RB */
    for(const [code,aliases] of Object.entries(OPERATOR_ALIASES)){
        for(const alias of aliases){
            if(lower.includes(alias)) return code;
        }
    }
    /* 4. contains code anywhere */
    for(const code of HTTP_OPERATORS){
        if(lower.includes(code.toLowerCase())) return code;
    }
    return null;
}

/* Small note: which CSV fields are used for the 4xx/5xx report */
async function describeHttpFields(f){
 const el=$("httpFields");
 if(!f){el.textContent="";return;}
 try{
  const rows=parseCSV(await f.text());
  const h=rows[0].map(x=>x.trim().toLowerCase());
  const pick=n=>{const i=findColumn(h,n);return i>=0?rows[0][i].trim():null;};
  const t=pick(["@timestamp","timestamp"]),st=pick(["status","status.keyword","http.status_code","http_status"]),op=pick(["ans_type","ans_type.keyword","operator","mno","op","carrier","provider","ans type"]);
  const f2=v=>v?`<b>${escapeHTML(v)}</b>`:'<b style="color:#d04444">✖ not found</b>';
  el.innerHTML=`Fields used → time: ${f2(t)} · status: ${f2(st)} · operator: ${f2(op)} · ${rows.length-1} rows`;
 }catch(e){el.textContent="Could not read file fields.";}
}
/* Show selected file name under the HTTP upload box */
$("httpFile").addEventListener("change",function(){
    const f=this.files[0];Object.assign(flow.http,{up:!!f,gen:false,copied:false,name:f?f.name:""});reportData.http=null;
 $("httpFileStatus").textContent=f?`✔ Uploaded: ${f.name}`:"No file selected";renderFlow();describeHttpFields(f);
});

function generateHTTPReport(){
 try{
  const file=$("httpFile").files[0];
  if(!file) throw Error("Please select the HTTP 4xx/5xx CSV file.");
  file.text().then(text=>{
   const rows=parseCSV(text);
   if(rows.length<2) throw Error("CSV has no data rows.");

   /* Locate required columns: timestamp, status, operator */
   const headers=rows[0].map(x=>x.trim().toLowerCase());
   const ti=findColumn(headers,["@timestamp","timestamp"]);
   const si=findColumn(headers,["status","status.keyword","http.status_code","http_status"]);
   const oi=findColumn(headers,["ans_type","ans_type.keyword","operator","mno","op","carrier","provider","ans type"]);
   if(ti<0||si<0) throw Error("CSV must contain @timestamp and status columns.");

   /* Tally: counts per status, ops per operator, collect timestamps */
   const counts={},ops={},times=[];
   rows.slice(1).forEach(r=>{
    const status=String(r[si]||"").trim();
    if(!/^[45]\d\d$/.test(status)) return;   /* keep only 4xx/5xx */
    counts[status]=(counts[status]||0)+1;

    /* Detect operator using aliases (returns null if no match) */
    const rawOp=oi>=0?String(r[oi]||"").trim():"";
    const op=detectOperator(rawOp)||"UNKNOWN";

    ops[op]=(ops[op]||0)+1;
    if(!ops[op+"_STATUS"]) ops[op+"_STATUS"]={};
    ops[op+"_STATUS"][status]=(ops[op+"_STATUS"][status]||0)+1;

    const d=parseTimestamp(r[ti]);
    if(d) times.push(d);
   });

   if(!times.length) throw Error("No valid @timestamp values found.");
   times.sort((a,b)=>a-b);
   const hits=Object.values(counts).reduce((a,b)=>a+b,0);

   /* Format one operator line:
    *    "GP  : 15 hits (400 Bad Request-5, 404 Not Found-10)" */
   const formatOpLine=op=>{
    const n=ops[op]||0;
    const byStatus=ops[op+"_STATUS"]||{};
    const detail=Object.entries(byStatus)
      .sort((a,b)=>a[0].localeCompare(b[0],undefined,{numeric:true}))
      .map(([c,v])=>{
        const desc=HTTP_STATUS_DESCRIPTIONS[c]||"";
        return desc?`${c} ${desc}-${v}`:`${c}-${v}`;
      }).join(", ");
    return `${op.padEnd(4)}: ${n} hits${n?` (${detail})`:""}`;
   };

   /* Format one status summary line: "  404 Not Found: 10" */
   const formatStatusLine=code=>{
    const desc=HTTP_STATUS_DESCRIPTIONS[code]||"Unknown";
    return `  ${code} ${desc}: ${counts[code]}`;
   };

   const sortedStatuses=Object.keys(counts).sort((a,b)=>a.localeCompare(b,undefined,{numeric:true}));

   /* Only show operators that actually have hits (no zero-hit clutter) */
   const activeOps=HTTP_OPERATORS.filter(op=>ops[op]);
   if(ops.UNKNOWN) activeOps.push("UNKNOWN");

   /* Build the plain-text report (serial, clean layout) */
   /* Report format: timestamp window, operator hit lines, reporter, status */
   const opLine=op=>{
    const n=ops[op]||0;
    const detail=Object.entries(ops[op+"_STATUS"]||{}).sort((a,b)=>a[0].localeCompare(b[0],undefined,{numeric:true}))
      .map(([c,v])=>`${c} ${HTTP_STATUS_DESCRIPTIONS[c]||"Unknown"}-${v}`).join(", ");
    return `${op} : ${n} hits${n?` (${detail})`:""}`;
   };
   const extraOps=HTTP_OPERATORS.filter(op=>!REPORT_OPERATORS.includes(op)&&ops[op]);
   if(ops.UNKNOWN) extraOps.push("UNKNOWN");
   const lines=[
    `${formatTimestamp(times[0])} - ${formatTimestamp(times[times.length-1])}`,
    "",
    ...REPORT_OPERATORS.map(opLine),
    ...extraOps.map(opLine),
    "",
    `Reporter: ${getSelectedReporter()}`,
    `Status: ${$("httpReportStatus").value.trim()||"Normal"}`
   ];

   reportData.http={text:lines.join("\n")};
   $("httpReportPreview").textContent=reportData.http.text;
   $("httpReportExportActions").style.display="flex";

   /* Update the 4xx/5xx stat cards */
   const total4=Object.entries(counts).filter(([c])=>c.startsWith("4")).reduce((a,[,n])=>a+n,0);
   const total5=hits-total4;
   $("httpTotal").textContent=hits;
   $("http4xx").textContent=total4;
   $("http5xx").textContent=total5;
   $("httpOperatorsCount").textContent=activeOps.length-(ops.UNKNOWN?1:0);
   Object.assign(reportData.http,{hits,t4:total4,t5:total5,counts:{...counts},opHits:Object.fromEntries(Object.entries(ops).filter(([k])=>!k.endsWith("_STATUS")))});
   $("httpFields").innerHTML=$("httpFields").innerHTML.replace(/ · Processed.*$/,"")+` · Processed: ${hits} of ${rows.length-1} rows are 4xx/5xx`;flow.http.gen=true;flow.http.copied=false;renderFlow();
   $("httpFileStatus").textContent=`✔ Uploaded: ${file.name}  ·  ✔ Generated`;

   /* Bar chart - each bar shows code + description + count */
   const chartItems=Object.entries(counts).sort((a,b)=>b[1]-a[1]);
   const max=Math.max(1,...chartItems.map(x=>x[1]));
   $("httpChart").innerHTML=chartItems.map(([code,count])=>{
    const desc=HTTP_STATUS_DESCRIPTIONS[code]||"Unknown";
    return `<div style="display:grid;grid-template-columns:55px 1fr 55px;align-items:center;gap:10px">
      <strong>${escapeHTML(code)}</strong>
      <div>
        <div style="font-size:11px;color:#64748b;margin-bottom:3px">${escapeHTML(desc)}</div>
        <div style="height:18px;background:#edf0f7;border-radius:5px;overflow:hidden">
          <div style="height:100%;width:${count/max*100}%;background:${code.startsWith("5")?"#d04444":"#e3b400"};border-radius:5px"></div>
        </div>
      </div>
      <span style="text-align:right;font-weight:bold">${count}</span>
    </div>`;
   }).join("")||"No 4xx/5xx data";

   $("httpMessage").textContent="✔ HTTP 4xx/5xx report generated.";
  }).catch(e=>{$("httpMessage").textContent="Error: "+e.message;});
 }catch(e){
  $("httpMessage").textContent="Error: "+e.message;
 }
}

/* Live-update the Status line when user edits the HTTP report status */
$("httpReportStatus").addEventListener("input",function(){
 renderFlow();
 if(!reportData.http)return;
 const lines=reportData.http.text.split("\n");
 const i=lines.findIndex(line=>line.startsWith("Status:"));
 if(i>=0)lines[i]="Status: "+(this.value.trim()||"Normal");
 reportData.http.text=lines.join("\n");
 $("httpReportPreview").textContent=reportData.http.text;
});

/* Copy the HTTP report text to clipboard */
function copyHTTPReport(){
 if(!reportData.http){alert("Generate the HTTP report first.");return;}
 const text=reportData.http.text;
 if(navigator.clipboard && window.isSecureContext){
  navigator.clipboard.writeText(text).then(()=>{ flow.http.copied=true;renderFlow(); $("httpMessage").textContent="✔ Copied: 4xx/5xx report copied to clipboard."; }).catch(()=>fallbackCopyHTTP(text));
 }else fallbackCopyHTTP(text);
}
function fallbackCopyHTTP(text){
 const area=document.createElement("textarea"); area.value=text; area.style.position="fixed"; area.style.opacity="0"; document.body.appendChild(area); area.select();
 try{const ok=document.execCommand("copy"); if(ok){flow.http.copied=true;renderFlow();} $("httpMessage").textContent=ok?"4xx/5xx report copied to clipboard.":"Copy failed. Please select and copy the report manually.";}catch(e){$("httpMessage").textContent="Copy failed. Please select and copy the report manually.";}
 area.remove();
}

/* Download the HTTP report as a .txt file */
function downloadHTTPReport(){
 if(!reportData.http){alert("Generate the HTTP report first.");return;}
 const blob=new Blob([reportData.http.text],{type:"text/plain;charset=utf-8"});
 const url=URL.createObjectURL(blob);
 const a=document.createElement("a");
 a.href=url;a.download="HTTP-4xx-5xx-Report.txt";a.click();
 URL.revokeObjectURL(url);
}


/* ============================================================
 * SECTION 10: NAVIGATION (sidebar + tabs + home dashboard)
 * ============================================================ */
function setNavActive(view){
 document.querySelectorAll('.sidebar .nav').forEach(n=>n.classList.toggle('active',n.dataset.view===view));
}
function showDashboard(){
 document.getElementById('homeDashboard').style.display='flex';
 document.getElementById('reportContent').style.display='none';
 document.querySelector('.tabs').style.display='none';
 document.querySelector('.topbar').style.display='none';
 setNavActive('dashboard');renderFlow();
}
/* Switch between DLR and HTTP 4xx/5xx report tabs.
 * The reporter section stays visible in both tabs (used by both reports). */
function switchReportTab(tab){
 document.getElementById('homeDashboard').style.display='none';
 document.getElementById('reportContent').style.display='block';
 document.querySelector('.tabs').style.display='flex';
 document.querySelector('.topbar').style.display='flex';
 const content=document.getElementById('reportContent');
 const http=document.getElementById('httpReportSection');
 [...content.children].forEach(el=>{
   if(el===http) el.style.display=tab==='http'?'block':'none';
   else if(el.id==='reporterSection') el.style.display='';
   else el.style.display=tab==='http'?'none':'';
 });
 document.getElementById('tabHttp').classList.toggle('active',tab==='http');
 document.getElementById('tabDLR').classList.toggle('active',tab==='dlr');
 document.getElementById('pageTitle').innerHTML=tab==='http'?'HTTP <span style="color:#c49a00">4xx/5xx Report Generator</span>':'DLR <span style="color:#c49a00">Report Generator</span>';
 document.querySelector('.topbar strong').textContent=tab==='http'?'4xx/5xx Report':'DLR Report';
 setNavActive(tab);
}

/* ---- Home dashboard live clock ---- */
function updateHomeClock(){
 const now=new Date(),opts={timeZone:'Asia/Dhaka'};
 const t12=new Intl.DateTimeFormat('en-US',{...opts,hour:'2-digit',minute:'2-digit',second:'2-digit',hour12:true}).format(now);
 const t24=new Intl.DateTimeFormat('en-GB',{...opts,hour:'2-digit',minute:'2-digit',second:'2-digit',hour12:false}).format(now);
 const date=new Intl.DateTimeFormat('en-GB',{...opts,weekday:'long',day:'2-digit',month:'long',year:'numeric'}).format(now);
 document.getElementById('homeClock12').textContent=t12;
 document.getElementById('homeClock24').textContent=t24;
 document.getElementById('homeClockDate').textContent=date;
}
updateHomeClock();setInterval(updateHomeClock,1000);

/* ============================================================
 * SECTION 11: INITIALISE ON PAGE LOAD
 * ============================================================ */
loadSettings();
updateReportInformation();
showDashboard();
</script>
</body>
</html>
