/* ─── Reset & Base ─── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

:root {
  --bg: #0a0a0f;
  --bg-card: #13131e;
  --bg-card-2: #1a1a2e;
  --border: rgba(255,255,255,0.07);
  --text: #f0f0f8;
  --text-muted: #7878a0;
  --text-dim: #4a4a6a;
  --gold: #f0c040;
  --gold-dim: rgba(240,192,64,0.15);
  --blue: #60a0ff;
  --blue-dim: rgba(96,160,255,0.15);
  --purple: #a060ff;
  --green: #40d080;
  --green-dim: rgba(64,208,128,0.12);
  --red: #ff5060;
  --red-dim: rgba(255,80,96,0.12);
  --orange: #e07820;
  --psa-color: #3080f0;
  --bgs-color: #a040e0;
  --radius: 18px;
  --radius-sm: 12px;
  --safe-top: env(safe-area-inset-top, 44px);
  --safe-bottom: env(safe-area-inset-bottom, 20px);
  font-size: 16px;
}

html, body {
  height: 100%;
  overflow: hidden;
  background: var(--bg);
  color: var(--text);
  font-family: 'DM Sans', sans-serif;
  -webkit-font-smoothing: antialiased;
  -webkit-tap-highlight-color: transparent;
}

/* ─── Screens ─── */
.screen { position: fixed; inset: 0; display: none; flex-direction: column; }
.screen.active { display: flex; }

/* ─── Setup Screen ─── */
#setup-screen {
  background: radial-gradient(ellipse at 30% 20%, rgba(96,160,255,0.08) 0%, transparent 60%),
              radial-gradient(ellipse at 70% 80%, rgba(240,192,64,0.06) 0%, transparent 60%),
              var(--bg);
  align-items: center;
  justify-content: center;
  padding: 24px;
  padding-top: calc(var(--safe-top) + 24px);
  padding-bottom: calc(var(--safe-bottom) + 24px);
}

.setup-inner { width: 100%; max-width: 400px; display: flex; flex-direction: column; gap: 40px; }

.logo-lockup { text-align: center; display: flex; flex-direction: column; align-items: center; gap: 12px; }

.logo-icon {
  width: 80px; height: 80px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 22px;
  display: flex; align-items: center; justify-content: center;
  box-shadow: 0 8px 32px rgba(0,0,0,0.4), 0 0 0 1px rgba(255,255,255,0.04);
}

.app-title {
  font-family: 'Bebas Neue', cursive;
  font-size: 42px;
  letter-spacing: 4px;
  background: linear-gradient(135deg, #f0c040, #e07820);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.app-sub { color: var(--text-muted); font-size: 13px; font-weight: 300; letter-spacing: 0.5px; }

.setup-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 28px;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.setup-card h2 { font-size: 18px; font-weight: 600; }
.setup-card p { font-size: 13px; color: var(--text-muted); line-height: 1.6; }

.input-group { display: flex; flex-direction: column; gap: 6px; }
.input-group label { font-size: 12px; font-weight: 500; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.8px; }
.input-group input {
  background: var(--bg);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 13px 16px;
  color: var(--text);
  font-family: 'DM Mono', monospace;
  font-size: 13px;
  outline: none;
  transition: border-color 0.2s;
  -webkit-appearance: none;
}
.input-group input:focus { border-color: var(--blue); }

.btn-primary {
  background: linear-gradient(135deg, #f0c040, #e07820);
  color: #0a0a0f;
  border: none;
  border-radius: 12px;
  padding: 15px;
  font-family: 'DM Sans', sans-serif;
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 0.2s, transform 0.1s;
  width: 100%;
}
.btn-primary:active { opacity: 0.85; transform: scale(0.98); }

.btn-secondary {
  background: var(--bg-card-2);
  color: var(--text);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 15px;
  font-family: 'DM Sans', sans-serif;
  font-size: 15px;
  font-weight: 500;
  cursor: pointer;
  transition: opacity 0.2s;
  width: 100%;
}
.btn-secondary:active { opacity: 0.7; }

.link-small { color: var(--blue); font-size: 13px; text-align: center; text-decoration: none; }

/* ─── App Screen ─── */
#app-screen { background: var(--bg); }

.app-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  padding-top: calc(var(--safe-top) + 8px);
  padding-bottom: 12px;
  background: rgba(10,10,15,0.9);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
  position: sticky;
  top: 0;
  z-index: 50;
}

.header-left { display: flex; align-items: center; gap: 8px; }
.logo-small { display: flex; align-items: center; }
.header-title {
  font-family: 'Bebas Neue', cursive;
  font-size: 22px;
  letter-spacing: 3px;
  background: linear-gradient(135deg, #f0c040, #e07820);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.icon-btn {
  background: none;
  border: none;
  color: var(--text-muted);
  cursor: pointer;
  padding: 8px;
  border-radius: 8px;
  display: flex; align-items: center; justify-content: center;
  transition: color 0.2s, background 0.2s;
}
.icon-btn:active { background: var(--bg-card); color: var(--text); }

.app-main {
  flex: 1;
  overflow-y: auto;
  -webkit-overflow-scrolling: touch;
  padding-bottom: calc(var(--safe-bottom) + 24px);
}

/* ─── Capture Section ─── */
.capture-section { padding: 20px 20px 0; }

.capture-zone {
  background: var(--bg-card);
  border: 1.5px dashed rgba(255,255,255,0.12);
  border-radius: var(--radius);
  overflow: hidden;
  position: relative;
  cursor: pointer;
  min-height: 220px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: border-color 0.2s;
}
.capture-zone:active { border-color: var(--gold); }

.capture-preview {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 40px 20px;
  text-align: center;
}

.capture-idle { display: flex; flex-direction: column; align-items: center; gap: 12px; }

.capture-icon-wrap {
  width: 72px; height: 72px;
  background: var(--bg-card-2);
  border-radius: 18px;
  display: flex; align-items: center; justify-content: center;
  color: var(--text-dim);
}

.capture-hint { font-size: 15px; font-weight: 500; color: var(--text-muted); }
.capture-hint-sub { font-size: 12px; color: var(--text-dim); }

.card-preview-img {
  width: 100%;
  max-height: 320px;
  object-fit: contain;
  border-radius: var(--radius);
}

.capture-actions {
  display: flex;
  gap: 10px;
  margin-top: 12px;
}

.capture-btn {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-sm);
  padding: 13px 10px;
  color: var(--text);
  font-family: 'DM Sans', sans-serif;
  font-size: 13px;
  font-weight: 500;
  cursor: pointer;
  transition: background 0.2s, border-color 0.2s;
}
.capture-btn:active { background: var(--bg-card-2); }

.btn-analyze {
  background: linear-gradient(135deg, rgba(240,192,64,0.15), rgba(224,120,32,0.15)) !important;
  border-color: rgba(240,192,64,0.4) !important;
  color: var(--gold) !important;
}
.btn-analyze:active { background: var(--gold-dim) !important; }

/* ─── Loading Section ─── */
.loading-section { padding: 24px 20px; }

.loading-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 32px 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 24px;
}

.scan-animation {
  position: relative;
  width: 100px;
  height: 140px;
}

.scan-card-outline {
  position: absolute;
  inset: 0;
  border: 2px solid rgba(96,160,255,0.3);
  border-radius: 8px;
}

.scan-line {
  position: absolute;
  left: 4px; right: 4px;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--blue), transparent);
  border-radius: 1px;
  animation: scan 1.8s ease-in-out infinite;
  box-shadow: 0 0 12px var(--blue);
}

@keyframes scan {
  0% { top: 8px; opacity: 0; }
  10% { opacity: 1; }
  90% { opacity: 1; }
  100% { top: 122px; opacity: 0; }
}

.loading-label { font-size: 14px; color: var(--text-muted); font-weight: 500; }

.loading-steps { display: flex; flex-direction: column; gap: 8px; width: 100%; }
.step {
  font-size: 13px;
  color: var(--text-dim);
  padding: 8px 12px;
  border-radius: 8px;
  background: transparent;
  transition: all 0.3s;
}
.step.active {
  color: var(--text);
  background: var(--bg-card-2);
}
.step.done { color: var(--green); }

/* ─── Results ─── */
.results-section { padding: 20px; display: flex; flex-direction: column; gap: 16px; }

.result-card {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 20px;
}

/* Card Identity */
.card-identity { display: flex; gap: 16px; align-items: flex-start; }

.card-thumb-wrap {
  flex-shrink: 0;
  width: 80px;
  height: 112px;
  border-radius: 8px;
  overflow: hidden;
  background: var(--bg-card-2);
  border: 1px solid var(--border);
}
.card-thumb { width: 100%; height: 100%; object-fit: cover; }

.card-info { flex: 1; display: flex; flex-direction: column; gap: 6px; }

.card-badge {
  display: inline-block;
  font-size: 10px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  padding: 3px 8px;
  border-radius: 6px;
  background: var(--blue-dim);
  color: var(--blue);
  width: fit-content;
}

.card-name { font-size: 18px; font-weight: 600; line-height: 1.2; }
.card-details { font-size: 13px; color: var(--text-muted); }
.card-set { font-size: 11px; color: var(--text-dim); font-family: 'DM Mono', monospace; }

/* Grade Card */
.section-title {
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: var(--text-muted);
  margin-bottom: 16px;
}

.grade-systems { display: flex; flex-direction: column; gap: 20px; }

.grade-system { display: flex; flex-direction: column; gap: 10px; }

.grade-system-header { display: flex; align-items: center; justify-content: space-between; }

.grade-brand {
  font-family: 'Bebas Neue', cursive;
  font-size: 20px;
  letter-spacing: 2px;
  padding: 4px 10px;
  border-radius: 8px;
}
.grade-brand.psa { background: rgba(48,128,240,0.15); color: var(--psa-color); }
.grade-brand.bgs { background: rgba(160,64,224,0.15); color: var(--bgs-color); }

.grade-score-wrap { display: flex; align-items: baseline; gap: 8px; }
.grade-score {
  font-family: 'Bebas Neue', cursive;
  font-size: 36px;
  line-height: 1;
  color: var(--gold);
}
.grade-label { font-size: 12px; color: var(--text-muted); }

.grade-bar-wrap { display: flex; align-items: center; gap: 10px; }
.grade-bar {
  flex: 1;
  height: 6px;
  background: var(--bg-card-2);
  border-radius: 3px;
  overflow: hidden;
}
.grade-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--psa-color), var(--blue));
  border-radius: 3px;
  transition: width 1s cubic-bezier(0.4,0,0.2,1);
}
.bgs-fill { background: linear-gradient(90deg, var(--bgs-color), var(--purple)); }
.grade-max { font-size: 12px; color: var(--text-dim); font-family: 'DM Mono', monospace; }

.grade-subgrades { display: flex; flex-direction: column; gap: 6px; }
.subgrade-row {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
  color: var(--text-muted);
  padding: 6px 10px;
  background: var(--bg-card-2);
  border-radius: 8px;
}
.subgrade-val { font-family: 'DM Mono', monospace; color: var(--text); font-weight: 500; }

.condition-notes {
  margin-top: 16px;
  padding: 14px;
  background: var(--bg-card-2);
  border-radius: var(--radius-sm);
  font-size: 13px;
  color: var(--text-muted);
  line-height: 1.6;
  border-left: 3px solid var(--blue);
}

.grade-verdict {
  margin-top: 14px;
  padding: 14px;
  border-radius: var(--radius-sm);
  font-size: 13px;
  font-weight: 500;
  line-height: 1.5;
}
.grade-verdict.worthy {
  background: var(--green-dim);
  border: 1px solid rgba(64,208,128,0.2);
  color: var(--green);
}
.grade-verdict.not-worthy {
  background: var(--red-dim);
  border: 1px solid rgba(255,80,96,0.2);
  color: var(--red);
}
.grade-verdict.borderline {
  background: rgba(240,192,64,0.1);
  border: 1px solid rgba(240,192,64,0.2);
  color: var(--gold);
}

/* Value Table */
.value-table-wrap { overflow-x: auto; -webkit-overflow-scrolling: touch; }
.value-table { width: 100%; border-collapse: collapse; font-size: 13px; }
.value-table th {
  text-align: left;
  padding: 8px 12px;
  font-size: 11px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.8px;
  color: var(--text-dim);
  border-bottom: 1px solid var(--border);
}
.value-table td {
  padding: 10px 12px;
  border-bottom: 1px solid rgba(255,255,255,0.04);
  font-family: 'DM Mono', monospace;
  font-size: 12px;
}
.value-table tr:last-child td { border-bottom: none; }
.value-table tr.highlight-row td { background: rgba(240,192,64,0.06); }
.value-table tr.highlight-row td:first-child { color: var(--gold); font-weight: 500; }
.grade-gem td { color: var(--green); }
.grade-raw td:first-child { color: var(--text-muted); }

/* Comps */
.comps-source-tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 16px;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  scrollbar-width: none;
}
.comps-source-tabs::-webkit-scrollbar { display: none; }
.source-tab {
  flex-shrink: 0;
  background: var(--bg-card-2);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 7px 14px;
  font-family: 'DM Sans', sans-serif;
  font-size: 12px;
  font-weight: 500;
  color: var(--text-muted);
  cursor: pointer;
  transition: all 0.2s;
}
.source-tab.active {
  background: var(--gold-dim);
  border-color: rgba(240,192,64,0.3);
  color: var(--gold);
}

.comps-list { display: flex; flex-direction: column; gap: 8px; }
.comp-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 14px;
  background: var(--bg-card-2);
  border-radius: var(--radius-sm);
  border: 1px solid var(--border);
}
.comp-left { display: flex; flex-direction: column; gap: 3px; }
.comp-grade { font-size: 11px; font-weight: 600; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.5px; }
.comp-date { font-size: 11px; color: var(--text-dim); }
.comp-price { font-family: 'DM Mono', monospace; font-size: 15px; font-weight: 500; color: var(--text); }

.comps-disclaimer {
  margin-top: 12px;
  font-size: 11px;
  color: var(--text-dim);
  line-height: 1.5;
  font-style: italic;
}

/* Result Actions */
.result-actions { display: flex; flex-direction: column; gap: 10px; }

/* Modal */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.7);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  z-index: 100;
  display: flex;
  align-items: flex-end;
  padding: 0 0 var(--safe-bottom) 0;
}

.modal {
  width: 100%;
  background: var(--bg-card);
  border-radius: var(--radius) var(--radius) 0 0;
  border: 1px solid var(--border);
  padding: 24px 20px;
  animation: slideUp 0.3s cubic-bezier(0.32,0.72,0,1);
}
@keyframes slideUp {
  from { transform: translateY(100%); }
  to { transform: translateY(0); }
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 20px;
}
.modal-header h3 { font-size: 17px; font-weight: 600; }

.modal-body { display: flex; flex-direction: column; gap: 16px; }
.modal-divider { height: 1px; background: var(--border); }
.modal-note { font-size: 12px; color: var(--text-dim); line-height: 1.5; }

/* Utilities */
.hidden { display: none !important; }

/* Toast */
.toast {
  position: fixed;
  bottom: calc(var(--safe-bottom) + 20px);
  left: 50%;
  transform: translateX(-50%) translateY(20px);
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 20px;
  padding: 10px 20px;
  font-size: 13px;
  color: var(--text);
  z-index: 200;
  opacity: 0;
  transition: all 0.3s;
  white-space: nowrap;
  box-shadow: 0 8px 32px rgba(0,0,0,0.5);
}
.toast.show {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}
