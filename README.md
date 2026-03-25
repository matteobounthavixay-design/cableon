<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no"/>
<meta name="apple-mobile-web-app-capable" content="yes"/>
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
<meta name="theme-color" content="#0f172a"/>
<title>CABLEON — Stock</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600&family=DM+Mono:wght@400;500&display=swap');
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
:root{
  --bg:#0f172a;--bg2:#1e293b;--bg3:#334155;--card:#1e293b;
  --border:#334155;--border2:#475569;
  --text:#f1f5f9;--text2:#94a3b8;--text3:#64748b;
  --accent:#38bdf8;--accent2:#0ea5e9;--accentbg:#0c4a6e;
  --green:#34d399;--greenbg:#064e3b;--greenborder:#065f46;
  --red:#f87171;--redbg:#450a0a;
  --amber:#fbbf24;--amberbg:#451a03;
  --radius:12px;--radius-sm:8px;--radius-xs:6px;
  --font:'DM Sans',sans-serif;--mono:'DM Mono',monospace;
}
html,body{height:100%;overflow:hidden;background:var(--bg);color:var(--text);font-family:var(--font)}
#app{display:flex;flex-direction:column;height:100%;max-width:480px;margin:0 auto;position:relative}

/* TOP BAR */
.topbar{padding:16px 20px 12px;background:var(--bg);border-bottom:1px solid var(--border);flex-shrink:0;display:flex;align-items:center;justify-content:space-between;gap:12px}
.topbar-brand{display:flex;align-items:center;gap:10px}
.topbar-logo{width:32px;height:32px;background:var(--accent);border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:600;color:#0f172a;letter-spacing:-0.5px}
.topbar-title{font-size:16px;font-weight:600;letter-spacing:-0.3px}
.topbar-sub{font-size:11px;color:var(--text3);margin-top:1px}
.topbar-stats{display:flex;gap:6px}
.badge{padding:4px 10px;border-radius:20px;font-size:11px;font-weight:500;font-family:var(--mono)}
.badge-green{background:var(--greenbg);color:var(--green);border:1px solid var(--greenborder)}
.badge-blue{background:var(--accentbg);color:var(--accent)}

/* SCROLLABLE CONTENT */
.content{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch;padding:16px 16px 100px}
.screen{display:none}.screen.active{display:block}

/* BOTTOM NAV */
.nav{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:480px;background:var(--bg2);border-top:1px solid var(--border);display:flex;padding:8px 8px calc(8px + env(safe-area-inset-bottom));z-index:100}
.nav-btn{flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;padding:8px 4px;border:none;background:none;color:var(--text3);font-family:var(--font);font-size:10px;cursor:pointer;border-radius:var(--radius-xs);transition:all .15s}
.nav-btn.active{color:var(--accent)}
.nav-icon{font-size:20px;line-height:1}
.nav-btn.active .nav-icon{transform:scale(1.1)}

/* SECTION TITLE */
.section-title{font-size:18px;font-weight:600;letter-spacing:-0.4px;margin-bottom:4px}
.section-sub{font-size:13px;color:var(--text3);margin-bottom:20px}

/* CARDS */
.card{background:var(--card);border:1px solid var(--border);border-radius:var(--radius);padding:16px;margin-bottom:12px}
.card-title{font-size:13px;font-weight:500;color:var(--text2);margin-bottom:12px;display:flex;align-items:center;gap:6px}
.card-title-icon{font-size:14px}

/* FORM */
.field{margin-bottom:12px}
.field-row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
label{display:block;font-size:11px;font-weight:500;color:var(--text3);margin-bottom:5px;text-transform:uppercase;letter-spacing:.05em}
select,input{width:100%;height:42px;padding:0 12px;background:var(--bg3);border:1px solid var(--border);border-radius:var(--radius-sm);color:var(--text);font-family:var(--font);font-size:14px;appearance:none;-webkit-appearance:none;cursor:pointer;transition:border-color .15s}
select:focus,input:focus{outline:none;border-color:var(--accent)}
select option{background:var(--bg3)}
.input-auto{color:var(--text3);font-size:13px}
.select-wrap{position:relative}
.select-wrap::after{content:'▾';position:absolute;right:12px;top:50%;transform:translateY(-50%);color:var(--text3);pointer-events:none;font-size:12px}

/* BUTTONS */
.btn{width:100%;height:48px;border:none;border-radius:var(--radius-sm);font-family:var(--font);font-size:15px;font-weight:600;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:8px;transition:all .15s;letter-spacing:-0.2px}
.btn:active{transform:scale(0.97)}
.btn-primary{background:var(--accent2);color:#fff}
.btn-primary:hover{background:var(--accent)}
.btn-danger{background:#b91c1c;color:#fff}
.btn-danger:hover{background:#dc2626}
.btn-sm{height:36px;font-size:13px;width:auto;padding:0 14px;border-radius:var(--radius-xs)}
.btn-outline{background:transparent;border:1px solid var(--border2);color:var(--text2);height:36px;font-size:13px;width:auto;padding:0 14px;border-radius:var(--radius-xs)}
.btn-outline:hover{border-color:var(--accent);color:var(--accent)}

/* DIVIDER */
.divider{border:none;border-top:1px solid var(--border);margin:14px 0;position:relative}
.divider-label{text-align:center;font-size:11px;color:var(--text3);margin:-8px auto 14px;background:var(--card);width:fit-content;padding:0 8px}

/* STATS GRID */
.stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-bottom:16px}
.stat{background:var(--bg2);border:1px solid var(--border);border-radius:var(--radius-sm);padding:12px 10px;text-align:center}
.stat-val{font-size:22px;font-weight:600;font-family:var(--mono);letter-spacing:-1px}
.stat-lbl{font-size:10px;color:var(--text3);margin-top:2px;text-transform:uppercase;letter-spacing:.05em}
.stat-val.green{color:var(--green)}
.stat-val.red{color:var(--red)}
.stat-val.blue{color:var(--accent)}

/* RACK GRID */
.rack-section{margin-bottom:20px}
.rack-name{font-size:12px;font-weight:600;color:var(--accent);text-transform:uppercase;letter-spacing:.08em;margin-bottom:10px;display:flex;align-items:center;gap:6px}
.rack-table{width:100%;border-collapse:collapse;border:1px solid var(--border);border-radius:var(--radius-sm);overflow:hidden;font-size:10px}
.rack-table th{background:var(--bg3);color:var(--text3);padding:5px 4px;text-align:center;border-bottom:1px solid var(--border);border-right:1px solid var(--border);font-weight:500;white-space:nowrap}
.rack-table th:last-child{border-right:none}
.rack-table td{padding:5px 4px;border-bottom:1px solid var(--border);border-right:1px solid var(--border);vertical-align:middle;text-align:center;min-height:36px;height:36px}
.rack-table td:last-child{border-right:none}
.rack-table tr:last-child td{border-bottom:none}
.rack-table .etage-label{background:var(--bg2);color:var(--text3);font-weight:500;text-align:center;font-size:9px;white-space:nowrap;width:44px;min-width:44px}
.cell-occupied{background:rgba(56,189,248,.08);border-radius:4px;padding:3px;color:var(--accent);font-size:9px;line-height:1.3;cursor:pointer}
.cell-occupied:hover{background:rgba(56,189,248,.15)}
.cell-nom{font-weight:500;color:var(--text);font-size:9px}
.cell-sec{color:var(--accent);font-family:var(--mono);font-size:8px}
.cell-empty{color:var(--text3);font-size:9px;opacity:.4}

/* TOAST */
#toast{position:fixed;top:20px;left:50%;transform:translateX(-50%) translateY(-80px);background:var(--bg2);color:var(--text);border:1px solid var(--border);border-radius:var(--radius-sm);padding:12px 20px;font-size:13px;font-weight:500;z-index:9999;transition:transform .3s cubic-bezier(.34,1.56,.64,1);white-space:nowrap;max-width:90vw;text-align:center;box-shadow:0 8px 32px rgba(0,0,0,.4)}
#toast.show{transform:translateX(-50%) translateY(0)}
#toast.success{border-color:var(--greenborder);background:var(--greenbg);color:var(--green)}
#toast.error{border-color:#7f1d1d;background:var(--redbg);color:var(--red)}

/* CONFIRM MODAL */
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:200;display:flex;align-items:flex-end;opacity:0;pointer-events:none;transition:opacity .2s}
.modal-overlay.open{opacity:1;pointer-events:all}
.modal{background:var(--bg2);border-radius:var(--radius) var(--radius) 0 0;padding:24px 20px calc(24px + env(safe-area-inset-bottom));width:100%;transform:translateY(100%);transition:transform .3s cubic-bezier(.34,1.56,.64,1)}
.modal-overlay.open .modal{transform:translateY(0)}
.modal-title{font-size:16px;font-weight:600;margin-bottom:8px}
.modal-body{font-size:14px;color:var(--text2);margin-bottom:20px;line-height:1.6}
.modal-actions{display:flex;gap:10px}
.modal-actions .btn{flex:1}

/* EMPTY STATE */
.empty{text-align:center;padding:40px 20px;color:var(--text3)}
.empty-icon{font-size:48px;margin-bottom:12px;opacity:.5}
.empty-text{font-size:14px}

/* HISTORY */
.history-item{display:flex;align-items:center;gap:12px;padding:12px 0;border-bottom:1px solid var(--border)}
.history-item:last-child{border-bottom:none}
.history-badge{padding:3px 8px;border-radius:4px;font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.05em;flex-shrink:0}
.hb-ajout{background:var(--greenbg);color:var(--green)}
.hb-sortie{background:var(--redbg);color:var(--red)}
.hb-deplacement{background:var(--accentbg);color:var(--accent)}
.history-info{flex:1;min-width:0}
.history-nom{font-size:13px;font-weight:500;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.history-detail{font-size:11px;color:var(--text3);margin-top:2px}
.history-time{font-size:10px;color:var(--text3);flex-shrink:0}

/* PRODUIT LIST */
.prod-item{display:flex;align-items:center;gap:12px;padding:10px 0;border-bottom:1px solid var(--border)}
.prod-item:last-child{border-bottom:none}
.prod-ref{font-family:var(--mono);font-size:11px;color:var(--accent);flex-shrink:0}
.prod-info{flex:1}
.prod-nom{font-size:13px;font-weight:500}
.prod-sec{font-size:11px;color:var(--text3)}

/* SEARCH */
.search-wrap{position:relative;margin-bottom:12px}
.search-wrap input{padding-left:36px;font-size:14px}
.search-icon{position:absolute;left:12px;top:50%;transform:translateY(-50%);color:var(--text3);font-size:14px;pointer-events:none}

/* Filter chips */
.chips{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:12px}
.chip{padding:5px 12px;border:1px solid var(--border);border-radius:20px;font-size:11px;color:var(--text3);cursor:pointer;transition:all .15s;white-space:nowrap;font-weight:500}
.chip.active{background:var(--accentbg);color:var(--accent);border-color:var(--accent2)}

@keyframes pulse{0%,100%{opacity:1}50%{opacity:.5}}
.saving{animation:pulse 1s infinite}
</style>
</head>
<body>
<div id="app">
  <div class="topbar">
    <div class="topbar-brand">
      <div class="topbar-logo">C</div>
      <div>
        <div class="topbar-title">CABLEON</div>
        <div class="topbar-sub">Gestion de stock</div>
      </div>
    </div>
    <div class="topbar-stats">
      <span class="badge badge-green" id="badge-occupes">0 occ.</span>
      <span class="badge badge-blue" id="badge-libres">0 lib.</span>
    </div>
  </div>

  <div class="content">
    <!-- AJOUT -->
    <div id="screen-ajout" class="screen active">
      <div class="section-title">Ajout de touret</div>
      <div class="section-sub">Enregistrer un nouveau touret en stock</div>
      <div class="card">
        <div class="card-title"><span class="card-title-icon">📦</span> Produit</div>
        <div class="field">
          <label>Référence</label>
          <div class="select-wrap">
            <select id="aj-ref" onchange="fillProduit('aj')">
              <option value="">Sélectionner une référence…</option>
            </select>
          </div>
        </div>
        <div class="field-row">
          <div class="field">
            <label>Nom</label>
            <input id="aj-nom" readonly class="input-auto" placeholder="Auto"/>
          </div>
          <div class="field">
            <label>Section</label>
            <input id="aj-sec" readonly class="input-auto" placeholder="Auto"/>
          </div>
        </div>
        <div class="field">
          <label>Longueur (m)</label>
          <input id="aj-long" type="number" placeholder="ex: 500 m" step="1"/>
        </div>
      </div>
      <div class="card">
        <div class="card-title"><span class="card-title-icon">📍</span> Emplacement destination</div>
        <div class="field-row">
          <div class="field">
            <label>Rack</label>
            <div class="select-wrap">
              <select id="aj-rack" onchange="updateSelects('aj')">
                <option value="">Rack…</option>
                <option>Rack 1</option><option>Rack 2</option>
              </select>
            </div>
          </div>
          <div class="field">
            <label>Étage</label>
            <div class="select-wrap"><select id="aj-etage"><option value="">Étage…</option></select></div>
          </div>
        </div>
        <div class="field-row">
          <div class="field">
            <label>Emplacement</label>
            <div class="select-wrap"><select id="aj-empl"><option value="">Empl.…</option></select></div>
          </div>
          <div class="field">
            <label>Compartiment</label>
            <div class="select-wrap">
              <select id="aj-compo">
                <option value="">Compo…</option>
                <option>Comp. A</option><option>Comp. B</option><option>Comp. C</option>
              </select>
            </div>
          </div>
        </div>
        <div id="aj-preview" style="margin-bottom:10px"></div>
        <button class="btn btn-primary" onclick="validerAjout()">✓ Valider l'ajout</button>
      </div>
    </div>

    <!-- DÉPLACEMENT -->
    <div id="screen-deplacement" class="screen">
      <div class="section-title">Déplacement</div>
      <div class="section-sub">Déplacer un touret d'un emplacement à un autre</div>
      <div class="card">
        <div class="card-title"><span class="card-title-icon">📤</span> Source</div>
        <div class="field-row">
          <div class="field">
            <label>Rack</label>
            <div class="select-wrap"><select id="ds-rack" onchange="updateSelects('ds');previewSource()">
              <option value="">Rack…</option><option>Rack 1</option><option>Rack 2</option>
            </select></div>
          </div>
          <div class="field">
            <label>Étage</label>
            <div class="select-wrap"><select id="ds-etage" onchange="previewSource()"><option value="">Étage…</option></select></div>
          </div>
        </div>
        <div class="field-row">
          <div class="field">
            <label>Emplacement</label>
            <div class="select-wrap"><select id="ds-empl" onchange="previewSource()"><option value="">Empl.…</option></select></div>
          </div>
          <div class="field">
            <label>Compartiment</label>
            <div class="select-wrap"><select id="ds-compo" onchange="previewSource()">
              <option value="">Compo…</option><option>Comp. A</option><option>Comp. B</option><option>Comp. C</option>
            </select></div>
          </div>
        </div>
        <div id="ds-preview"></div>
      </div>
      <div class="card">
        <div class="card-title"><span class="card-title-icon">📥</span> Destination</div>
        <div class="field-row">
          <div class="field">
            <label>Rack</label>
            <div class="select-wrap"><select id="dd-rack" onchange="updateSelects('dd')">
              <option value="">Rack…</option><option>Rack 1</option><option>Rack 2</option>
            </select></div>
          </div>
          <div class="field">
            <label>Étage</label>
            <div class="select-wrap"><select id="dd-etage"><option value="">Étage…</option></select></div>
          </div>
        </div>
        <div class="field-row">
          <div class="field">
            <label>Emplacement</label>
            <div class="select-wrap"><select id="dd-empl"><option value="">Empl.…</option></select></div>
          </div>
          <div class="field">
            <label>Compartiment</label>
            <div class="select-wrap"><select id="dd-compo">
              <option value="">Compo…</option><option>Comp. A</option><option>Comp. B</option><option>Comp. C</option>
            </select></div>
          </div>
        </div>
        <button class="btn btn-primary" onclick="confirmerDeplacement()" style="margin-top:4px">↔ Valider le déplacement</button>
      </div>
    </div>

    <!-- SORTIE -->
    <div id="screen-sortie" class="screen">
      <div class="section-title">Sortie de touret</div>
      <div class="section-sub">Retirer un touret du stock</div>
      <div class="card">
        <div class="card-title"><span class="card-title-icon">🚀</span> Emplacement à vider</div>
        <div class="field-row">
          <div class="field">
            <label>Rack</label>
            <div class="select-wrap"><select id="so-rack" onchange="updateSelects('so');previewSortie()">
              <option value="">Rack…</option><option>Rack 1</option><option>Rack 2</option>
            </select></div>
          </div>
          <div class="field">
            <label>Étage</label>
            <div class="select-wrap"><select id="so-etage" onchange="previewSortie()"><option value="">Étage…</option></select></div>
          </div>
        </div>
        <div class="field-row">
          <div class="field">
            <label>Emplacement</label>
            <div class="select-wrap"><select id="so-empl" onchange="previewSortie()"><option value="">Empl.…</option></select></div>
          </div>
          <div class="field">
            <label>Compartiment</label>
            <div class="select-wrap"><select id="so-compo" onchange="previewSortie()">
              <option value="">Compo…</option><option>Comp. A</option><option>Comp. B</option><option>Comp. C</option>
            </select></div>
          </div>
        </div>
        <div id="so-preview" style="margin-bottom:10px"></div>
        <button class="btn btn-danger" onclick="confirmerSortie()">✕ Valider la sortie</button>
      </div>
    </div>

    <!-- EMPLACEMENT -->
    <div id="screen-emplacement" class="screen">
      <div class="section-title">Emplacement</div>
      <div class="section-sub">Vue complète du stock en rayons</div>
      <div class="stats" id="stats-grid"></div>
      <div class="chips" id="rack-filter">
        <div class="chip active" onclick="filterRack(this,'all')">Tous</div>
        <div class="chip" onclick="filterRack(this,'Rack 1')">Rack 1</div>
        <div class="chip" onclick="filterRack(this,'Rack 2')">Rack 2</div>
        <div class="chip" onclick="filterRack(this,'occupied')">Occupés</div>
        <div class="chip" onclick="filterRack(this,'free')">Libres</div>
      </div>
      <div id="rack-grids"></div>
    </div>

    <!-- HISTORIQUE -->
    <div id="screen-historique" class="screen">
      <div class="section-title">Historique</div>
      <div class="section-sub">Journal des mouvements</div>
      <div class="search-wrap">
        <span class="search-icon">🔍</span>
        <input type="text" placeholder="Rechercher…" oninput="filterHistory(this.value)"/>
      </div>
      <div class="card" id="history-list"></div>
    </div>
  </div>

  <nav class="nav">
    <button class="nav-btn active" onclick="showScreen('ajout',this)">
      <span class="nav-icon">➕</span>Ajout
    </button>
    <button class="nav-btn" onclick="showScreen('deplacement',this)">
      <span class="nav-icon">↔️</span>Déplac.
    </button>
    <button class="nav-btn" onclick="showScreen('sortie',this)">
      <span class="nav-icon">🚀</span>Sortie
    </button>
    <button class="nav-btn" onclick="showScreen('emplacement',this)">
      <span class="nav-icon">📊</span>Stock
    </button>
    <button class="nav-btn" onclick="showScreen('historique',this)">
      <span class="nav-icon">📋</span>Historique
    </button>
  </nav>
</div>

<!-- CONFIRM MODAL -->
<div class="modal-overlay" id="modal">
  <div class="modal">
    <div class="modal-title" id="modal-title"></div>
    <div class="modal-body" id="modal-body"></div>
    <div class="modal-actions">
      <button class="btn btn-outline" onclick="closeModal()">Annuler</button>
      <button class="btn btn-primary" id="modal-confirm">Confirmer</button>
    </div>
  </div>
</div>

<div id="toast"></div>

<script>
const PRODUITS = [
  {ref:'10000001',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'6 mm²'},
  {ref:'10000003',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'16 mm²'},
  {ref:'10000004',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'25 mm²'},
  {ref:'10000005',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'35 mm²'},
  {ref:'10000006',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'50 mm²'},
  {ref:'10000007',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'70 mm²'},
  {ref:'10000008',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'13 mm²'},
  {ref:'10000009',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'95 mm²'},
  {ref:'10000010',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'150 mm²'},
  {ref:'10000011',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'185 mm²'},
  {ref:'10000012',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'240 mm²'},
  {ref:'10000013',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'300 mm²'},
  {ref:'10000014',nom:'SIF-POL 1/1 KV NOIR B2ca',section:'400 mm²'},
];

const RACKS = {
  'Rack 1':{
    etages:['Étage 3','Étage 2','Étage 1','Étage 0'],
    emplacements:['Empl. 1','Empl. 2','Empl. 3'],
    compos:['Comp. A','Comp. B','Comp. C']
  },
  'Rack 2':{
    etages:['Étage 4','Étage 3','Étage 2','Étage 1','Étage 0'],
    emplacements:['Empl. 1','Empl. 2','Empl. 3','Empl. 4','Empl. 5','Empl. 6','Empl. 7'],
    compos:['Comp. A','Comp. B','Comp. C']
  }
};

let stock = {};
let historique = [];
let currentFilter = 'all';

const STOCK_KEY = 'cableon_stock_v2';
const HIST_KEY  = 'cableon_hist_v2';

function load(){
  try{ stock = JSON.parse(localStorage.getItem(STOCK_KEY)||'{}'); }catch(e){ stock={}; }
  try{ historique = JSON.parse(localStorage.getItem(HIST_KEY)||'[]'); }catch(e){ historique=[]; }
}
function save(){
  localStorage.setItem(STOCK_KEY, JSON.stringify(stock));
  localStorage.setItem(HIST_KEY,  JSON.stringify(historique));
  updateBadges();
}

function cellKey(rack,etage,empl,compo){ return `${rack}||${etage}||${empl}||${compo}`; }

function getProduit(ref){ return PRODUITS.find(p=>p.ref===ref)||null; }

function fillProduit(pfx){
  const ref = document.getElementById(pfx+'-ref').value;
  const p = getProduit(ref);
  const nomEl = document.getElementById(pfx+'-nom');
  const secEl = document.getElementById(pfx+'-sec');
  if(nomEl) nomEl.value = p?p.nom:'';
  if(secEl) secEl.value = p?p.section:'';
}

function updateSelects(pfx){
  const rack = document.getElementById(pfx+'-rack').value;
  const r = RACKS[rack];
  const etageEl = document.getElementById(pfx+'-etage');
  const emplEl  = document.getElementById(pfx+'-empl');
  if(etageEl){
    etageEl.innerHTML = `<option value="">Étage…</option>` + (r?r.etages.map(e=>`<option>${e}</option>`).join(''):'');
  }
  if(emplEl){
    emplEl.innerHTML = `<option value="">Empl.…</option>` + (r?r.emplacements.map(e=>`<option>${e}</option>`).join(''):'');
  }
}

function gv(id){ const el=document.getElementById(id); return el?el.value.trim():''; }

function previewEmplacement(rack,etage,empl,compo){
  if(!rack||!etage||!empl||!compo) return '';
  const key = cellKey(rack,etage,empl,compo);
  const cell = stock[key];
  if(cell){
    return `<div style="background:rgba(251,191,36,.08);border:1px solid rgba(251,191,36,.3);border-radius:8px;padding:10px 12px;margin-bottom:10px">
      <div style="font-size:10px;color:#fbbf24;font-weight:600;text-transform:uppercase;letter-spacing:.05em;margin-bottom:4px">⚠️ Emplacement occupé</div>
      <div style="font-size:13px;font-weight:500">${cell.nom}</div>
      <div style="font-size:11px;color:#94a3b8">${cell.section}${cell.longueur?' — '+cell.longueur+'m':''}</div>
    </div>`;
  }
  return `<div style="background:rgba(52,211,153,.08);border:1px solid rgba(52,211,153,.2);border-radius:8px;padding:10px 12px;margin-bottom:10px;font-size:12px;color:#34d399">✓ Emplacement libre</div>`;
}

function previewSource(){
  const rack=gv('ds-rack'),etage=gv('ds-etage'),empl=gv('ds-empl'),compo=gv('ds-compo');
  const el=document.getElementById('ds-preview');
  if(!el) return;
  if(!rack||!etage||!empl||!compo){ el.innerHTML=''; return; }
  const key=cellKey(rack,etage,empl,compo);
  const cell=stock[key];
  if(cell){
    el.innerHTML=`<div style="background:rgba(56,189,248,.08);border:1px solid rgba(56,189,248,.2);border-radius:8px;padding:10px 12px;margin-bottom:10px">
      <div style="font-size:10px;color:#38bdf8;font-weight:600;text-transform:uppercase;margin-bottom:4px">Touret trouvé</div>
      <div style="font-size:13px;font-weight:500">${cell.nom}</div>
      <div style="font-size:11px;color:#94a3b8">${cell.section}${cell.longueur?' — '+cell.longueur+'m':''}</div>
    </div>`;
  } else {
    el.innerHTML=`<div style="background:rgba(248,113,113,.08);border:1px solid rgba(248,113,113,.2);border-radius:8px;padding:10px 12px;margin-bottom:10px;font-size:12px;color:#f87171">✕ Emplacement vide à cette position</div>`;
  }
}

function previewSortie(){
  const rack=gv('so-rack'),etage=gv('so-etage'),empl=gv('so-empl'),compo=gv('so-compo');
  const el=document.getElementById('so-preview');
  if(!el) return;
  if(!rack||!etage||!empl||!compo){ el.innerHTML=''; return; }
  const key=cellKey(rack,etage,empl,compo);
  const cell=stock[key];
  if(cell){
    el.innerHTML=`<div style="background:rgba(248,113,113,.08);border:1px solid rgba(248,113,113,.2);border-radius:8px;padding:10px 12px">
      <div style="font-size:10px;color:#f87171;font-weight:600;text-transform:uppercase;margin-bottom:4px">Touret à sortir</div>
      <div style="font-size:13px;font-weight:500">${cell.nom}</div>
      <div style="font-size:11px;color:#94a3b8">${cell.section}${cell.longueur?' — '+cell.longueur+'m':''}</div>
    </div>`;
  } else {
    el.innerHTML=`<div style="background:rgba(248,113,113,.08);border:1px solid rgba(248,113,113,.2);border-radius:8px;padding:10px 12px;font-size:12px;color:#f87171">✕ Emplacement vide — rien à sortir</div>`;
  }
}

function validerAjout(){
  const ref=gv('aj-ref'),rack=gv('aj-rack'),etage=gv('aj-etage'),empl=gv('aj-empl'),compo=gv('aj-compo');
  if(!ref||!rack||!etage||!empl||!compo){ toast('Veuillez remplir tous les champs','error'); return; }
  const key=cellKey(rack,etage,empl,compo);
  if(stock[key]){
    showModal('Emplacement occupé',
      `Cet emplacement contient déjà : <strong>${stock[key].nom}</strong> (${stock[key].section}).<br/>Voulez-vous le remplacer ?`,
      ()=>doAjout(ref,rack,etage,empl,compo,key));
    return;
  }
  doAjout(ref,rack,etage,empl,compo,key);
}

function doAjout(ref,rack,etage,empl,compo,key){
  const p=getProduit(ref);
  const long=gv('aj-long');
  stock[key]={ref,nom:p.nom,section:p.section,longueur:long||null};
  addHistory('ajout',p.nom,p.section,rack,etage,empl,compo);
  save();
  toast(`✓ Touret ajouté : ${p.nom} (${p.section})`,'success');
  resetForm('aj');
}

function confirmerDeplacement(){
  const rs=gv('ds-rack'),es=gv('ds-etage'),ls=gv('ds-empl'),cs=gv('ds-compo');
  const rd=gv('dd-rack'),ed=gv('dd-etage'),ld=gv('dd-empl'),cd=gv('dd-compo');
  if(!rs||!es||!ls||!cs||!rd||!ed||!ld||!cd){ toast('Remplissez tous les champs source et destination','error'); return; }
  const ks=cellKey(rs,es,ls,cs);
  if(!stock[ks]){ toast('Emplacement source vide !','error'); return; }
  const kd=cellKey(rd,ed,ld,cd);
  const cell=stock[ks];
  let body=`Déplacer <strong>${cell.nom}</strong> (${cell.section})<br/>de ${rs} › ${es} › ${ls} › ${cs}<br/>vers ${rd} › ${ed} › ${ld} › ${cd}`;
  if(stock[kd]) body+=`<br/><br/>⚠️ La destination est occupée et sera remplacée.`;
  showModal('Confirmer le déplacement', body, ()=>{
    stock[kd]=stock[ks];
    delete stock[ks];
    addHistory('deplacement',cell.nom,cell.section,rd,ed,ld,cd);
    save();
    toast(`✓ Déplacement effectué`,'success');
    resetForm('ds'); resetForm('dd');
    document.getElementById('ds-preview').innerHTML='';
  });
}

function confirmerSortie(){
  const rack=gv('so-rack'),etage=gv('so-etage'),empl=gv('so-empl'),compo=gv('so-compo');
  if(!rack||!etage||!empl||!compo){ toast('Remplissez tous les champs','error'); return; }
  const key=cellKey(rack,etage,empl,compo);
  if(!stock[key]){ toast('Emplacement déjà vide','error'); return; }
  const cell=stock[key];
  showModal('Confirmer la sortie',
    `Sortir <strong>${cell.nom}</strong> (${cell.section}) de ${rack} › ${etage} › ${empl} › ${compo} ?`,
    ()=>{
      addHistory('sortie',cell.nom,cell.section,rack,etage,empl,compo);
      delete stock[key];
      save();
      toast(`✓ Touret sorti du stock`,'success');
      resetForm('so');
      document.getElementById('so-preview').innerHTML='';
    });
}

function addHistory(type,nom,section,rack,etage,empl,compo){
  historique.unshift({type,nom,section,rack,etage,empl,compo,ts:Date.now()});
  if(historique.length>200) historique=historique.slice(0,200);
}

function resetForm(pfx){
  ['ref','nom','sec','long','rack','etage','empl','compo'].forEach(f=>{
    const el=document.getElementById(pfx+'-'+f);
    if(el){ el.value=''; }
  });
  const prev=document.getElementById(pfx+'-preview');
  if(prev) prev.innerHTML='';
}

function updateBadges(){
  const occ=Object.keys(stock).length;
  const total=4*3*3+5*7*3;
  document.getElementById('badge-occupes').textContent=occ+' occ.';
  document.getElementById('badge-libres').textContent=(total-occ)+' lib.';
}

// RACK GRID
function renderEmplacement(){
  const occ=Object.keys(stock).length;
  const total=4*3*3+5*7*3;
  document.getElementById('stats-grid').innerHTML=`
    <div class="stat"><div class="stat-val blue">${total}</div><div class="stat-lbl">Capacité</div></div>
    <div class="stat"><div class="stat-val red">${occ}</div><div class="stat-lbl">Occupés</div></div>
    <div class="stat"><div class="stat-val green">${total-occ}</div><div class="stat-lbl">Libres</div></div>
  `;

  let html='';
  for(const [rackName,r] of Object.entries(RACKS)){
    if(currentFilter==='Rack 1' && rackName!=='Rack 1') continue;
    if(currentFilter==='Rack 2' && rackName!=='Rack 2') continue;
    const nEmpl=r.emplacements.length;
    html+=`<div class="rack-section" id="rack-${rackName.replace(' ','')}">`;
    html+=`<div class="rack-name">⬛ ${rackName}</div>`;
    html+=`<div style="overflow-x:auto;-webkit-overflow-scrolling:touch"><table class="rack-table"><thead><tr>`;
    html+=`<th class="etage-label">Étage</th>`;
    r.emplacements.forEach(em=>{
      r.compos.forEach(co=>{
        html+=`<th style="font-size:9px">${em.replace('Empl. ','E')}<br/>${co.replace('Comp. ','')}</th>`;
      });
    });
    html+=`</tr></thead><tbody>`;
    r.etages.forEach(etage=>{
      let rowHasCells=false;
      let rowHtml=`<tr><td class="etage-label">${etage.replace('Étage ','É')}</td>`;
      r.emplacements.forEach(empl=>{
        r.compos.forEach(compo=>{
          const key=cellKey(rackName,etage,empl,compo);
          const cell=stock[key];
          if(currentFilter==='occupied' && !cell){ rowHtml+=`<td></td>`; return; }
          if(currentFilter==='free' && cell){ rowHtml+=`<td></td>`; return; }
          if(cell){
            rowHasCells=true;
            const shortNom=cell.nom.split(' ').pop();
            rowHtml+=`<td><div class="cell-occupied" onclick="showCellDetail('${key}')">
              <div class="cell-nom">${shortNom}</div>
              <div class="cell-sec">${cell.section}</div>
            </div></td>`;
          } else {
            rowHtml+=`<td><span class="cell-empty">·</span></td>`;
          }
        });
      });
      rowHtml+=`</tr>`;
      if(currentFilter==='occupied' && !rowHasCells){/* skip */}
      else html+=rowHtml;
    });
    html+=`</tbody></table></div></div>`;
  }
  document.getElementById('rack-grids').innerHTML=html||`<div class="empty"><div class="empty-icon">📭</div><div class="empty-text">Aucun résultat</div></div>`;
}

function showCellDetail(key){
  const cell=stock[key];
  if(!cell) return;
  const parts=key.split('||');
  showModal('Détail du touret',
    `<strong>${cell.nom}</strong><br/>${cell.section}${cell.longueur?'<br/>'+cell.longueur+' m':''}<br/><br/>📍 ${parts[0]} › ${parts[1]} › ${parts[2]} › ${parts[3]}`,
    null, 'Fermer');
}

function filterRack(el, filter){
  currentFilter=filter;
  document.querySelectorAll('.chip').forEach(c=>c.classList.remove('active'));
  el.classList.add('active');
  renderEmplacement();
}

// HISTORIQUE
function renderHistory(filter=''){
  const f=filter.toLowerCase();
  const items=historique.filter(h=>!f||(h.nom+h.section+h.rack).toLowerCase().includes(f));
  if(!items.length){
    document.getElementById('history-list').innerHTML=`<div class="empty"><div class="empty-icon">📋</div><div class="empty-text">Aucun mouvement enregistré</div></div>`;
    return;
  }
  const badges={ajout:'hb-ajout',sortie:'hb-sortie',deplacement:'hb-deplacement'};
  const labels={ajout:'Ajout',sortie:'Sortie',deplacement:'Déplac.'};
  const icons={ajout:'➕',sortie:'🚀',deplacement:'↔️'};
  document.getElementById('history-list').innerHTML=items.slice(0,100).map(h=>{
    const d=new Date(h.ts);
    const time=d.toLocaleDateString('fr-FR',{day:'2-digit',month:'2-digit'})+' '+d.toLocaleTimeString('fr-FR',{hour:'2-digit',minute:'2-digit'});
    return `<div class="history-item">
      <span class="history-badge ${badges[h.type]}">${icons[h.type]} ${labels[h.type]}</span>
      <div class="history-info">
        <div class="history-nom">${h.nom}</div>
        <div class="history-detail">${h.section} — ${h.rack} › ${h.etage} › ${h.empl}</div>
      </div>
      <div class="history-time">${time}</div>
    </div>`;
  }).join('');
}

function filterHistory(val){ renderHistory(val); }

// MODAL
let modalCallback=null;
function showModal(title,body,onConfirm,confirmLabel='Confirmer'){
  document.getElementById('modal-title').textContent=title;
  document.getElementById('modal-body').innerHTML=body;
  const btn=document.getElementById('modal-confirm');
  btn.textContent=confirmLabel;
  btn.onclick=()=>{ closeModal(); if(onConfirm) onConfirm(); };
  if(!onConfirm){ document.querySelector('.modal-actions .btn-outline').style.display='none'; }
  else { document.querySelector('.modal-actions .btn-outline').style.display=''; }
  document.getElementById('modal').classList.add('open');
}
function closeModal(){ document.getElementById('modal').classList.remove('open'); }

// TOAST
let toastTimer=null;
function toast(msg,type='success'){
  const el=document.getElementById('toast');
  el.textContent=msg; el.className=type;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer=setTimeout(()=>el.classList.remove('show'),3500);
}

// NAVIGATION
function showScreen(name,btn){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b=>b.classList.remove('active'));
  document.getElementById('screen-'+name).classList.add('active');
  btn.classList.add('active');
  if(name==='emplacement') renderEmplacement();
  if(name==='historique') renderHistory();
}

// INIT: populate prod selects
function initProdSelects(){
  const opts=PRODUITS.map(p=>`<option value="${p.ref}">${p.ref} — ${p.section}</option>`).join('');
  document.querySelectorAll('select[id$="-ref"]').forEach(s=>{
    s.innerHTML=`<option value="">Sélectionner une référence…</option>`+opts;
  });
}

// MODAL backdrop close
document.getElementById('modal').addEventListener('click',function(e){
  if(e.target===this) closeModal();
});

// INIT
load();
initProdSelects();
updateBadges();
</script>
</body>
</html>
