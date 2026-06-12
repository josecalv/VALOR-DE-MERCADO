<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rastreador Valor Venal · JC Peritaciones</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0d0f14;
    --surface: #151820;
    --card: #1c2030;
    --border: #2a3045;
    --accent: #3b82f6;
    --accent2: #06b6d4;
    --gold: #f59e0b;
    --success: #10b981;
    --danger: #ef4444;
    --text: #e2e8f0;
    --muted: #64748b;
    --mono: 'DM Mono', monospace;
    --sans: 'Syne', sans-serif;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: var(--sans);
    min-height: 100vh;
    padding: 0;
  }

  /* HEADER */
  header {
    background: linear-gradient(135deg, #0d0f14 0%, #151c30 100%);
    border-bottom: 1px solid var(--border);
    padding: 20px 32px;
    display: flex;
    align-items: center;
    gap: 16px;
    position: sticky;
    top: 0;
    z-index: 100;
    backdrop-filter: blur(10px);
  }
  .logo-icon {
    width: 42px; height: 42px;
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    border-radius: 10px;
    display: flex; align-items: center; justify-content: center;
    font-size: 20px; flex-shrink: 0;
  }
  .logo-text { display: flex; flex-direction: column; }
  .logo-title { font-size: 17px; font-weight: 800; letter-spacing: -0.3px; }
  .logo-sub { font-size: 11px; color: var(--muted); font-family: var(--mono); }
  .badge-portales {
    margin-left: auto;
    display: flex; gap: 6px; flex-wrap: wrap;
  }
  .badge {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 4px 10px;
    font-size: 10px;
    font-family: var(--mono);
    color: var(--muted);
  }

  /* LAYOUT */
  .layout {
    display: grid;
    grid-template-columns: 380px 1fr;
    min-height: calc(100vh - 73px);
  }

  /* SIDEBAR FORM */
  .sidebar {
    background: var(--surface);
    border-right: 1px solid var(--border);
    padding: 28px 24px;
    display: flex;
    flex-direction: column;
    gap: 20px;
    overflow-y: auto;
  }

  .section-label {
    font-size: 10px;
    font-family: var(--mono);
    color: var(--accent2);
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 12px;
    display: flex; align-items: center; gap: 8px;
  }
  .section-label::after {
    content: '';
    flex: 1;
    height: 1px;
    background: var(--border);
  }

  .field-group { display: flex; flex-direction: column; gap: 14px; }

  .field { display: flex; flex-direction: column; gap: 6px; }
  .field label {
    font-size: 11px;
    font-family: var(--mono);
    color: var(--muted);
    letter-spacing: 0.5px;
    text-transform: uppercase;
  }
  .field input, .field select {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 10px 13px;
    color: var(--text);
    font-family: var(--mono);
    font-size: 13px;
    outline: none;
    transition: border-color 0.2s, box-shadow 0.2s;
    width: 100%;
    appearance: none;
  }
  .field input:focus, .field select:focus {
    border-color: var(--accent);
    box-shadow: 0 0 0 3px rgba(59,130,246,0.15);
  }
  .field input::placeholder { color: #374151; }

  .row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }

  .portales-check {
    display: flex; flex-direction: column; gap: 8px;
  }
  .portal-item {
    display: flex; align-items: center; gap: 10px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 9px 13px;
    cursor: pointer;
    transition: border-color 0.2s;
  }
  .portal-item:hover { border-color: var(--accent); }
  .portal-item input[type="checkbox"] {
    width: 15px; height: 15px;
    accent-color: var(--accent);
    cursor: pointer;
    margin: 0;
  }
  .portal-name { font-size: 12px; font-family: var(--mono); flex: 1; }
  .portal-dot { width: 7px; height: 7px; border-radius: 50%; }

  .btn-search {
    background: linear-gradient(135deg, var(--accent), var(--accent2));
    border: none;
    border-radius: 10px;
    padding: 14px 20px;
    color: #fff;
    font-family: var(--sans);
    font-size: 14px;
    font-weight: 700;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center; gap: 10px;
    transition: opacity 0.2s, transform 0.1s;
    width: 100%;
    letter-spacing: 0.3px;
  }
  .btn-search:hover { opacity: 0.9; }
  .btn-search:active { transform: scale(0.98); }
  .btn-search:disabled { opacity: 0.5; cursor: not-allowed; }

  /* MAIN CONTENT */
  .main {
    padding: 28px 32px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 24px;
  }

  /* ESTADO INICIAL */
  .empty-state {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    flex: 1;
    min-height: 400px;
    text-align: center;
    color: var(--muted);
  }
  .empty-icon { font-size: 56px; margin-bottom: 20px; opacity: 0.4; }
  .empty-title { font-size: 18px; font-weight: 700; margin-bottom: 8px; color: var(--text); opacity: 0.5; }
  .empty-sub { font-size: 13px; font-family: var(--mono); }

  /* LOADER */
  .loader-state {
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    flex: 1; min-height: 400px; text-align: center; gap: 20px;
  }
  .spinner {
    width: 48px; height: 48px;
    border: 3px solid var(--border);
    border-top-color: var(--accent);
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }
  .loader-label { font-family: var(--mono); font-size: 12px; color: var(--accent2); letter-spacing: 1px; }
  .loader-portales { display: flex; gap: 8px; flex-wrap: wrap; justify-content: center; }
  .loader-portal {
    font-family: var(--mono); font-size: 10px; color: var(--muted);
    background: var(--card); border: 1px solid var(--border); border-radius: 4px; padding: 3px 8px;
    animation: pulse 1.5s ease-in-out infinite;
  }
  .loader-portal:nth-child(2) { animation-delay: 0.2s; }
  .loader-portal:nth-child(3) { animation-delay: 0.4s; }
  .loader-portal:nth-child(4) { animation-delay: 0.6s; }
  @keyframes pulse { 0%,100%{opacity:0.4} 50%{opacity:1} }

  /* RESULTADO */
  .result-header {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 20px 24px;
    display: flex; align-items: center; gap: 16px;
    animation: fadeIn 0.4s ease;
  }
  .vehicle-info { flex: 1; }
  .vehicle-name { font-size: 20px; font-weight: 800; letter-spacing: -0.5px; }
  .vehicle-details { font-family: var(--mono); font-size: 11px; color: var(--muted); margin-top: 4px; }

  .valor-final-box {
    background: linear-gradient(135deg, rgba(59,130,246,0.15), rgba(6,182,212,0.1));
    border: 1px solid rgba(59,130,246,0.3);
    border-radius: 12px;
    padding: 16px 22px;
    text-align: center;
    flex-shrink: 0;
  }
  .valor-label { font-family: var(--mono); font-size: 9px; color: var(--accent2); letter-spacing: 2px; text-transform: uppercase; }
  .valor-amount { font-size: 28px; font-weight: 800; color: #fff; letter-spacing: -1px; margin: 4px 0 2px; }
  .valor-sub { font-family: var(--mono); font-size: 9px; color: var(--muted); }

  /* PORTALES GRID */
  .portales-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 16px;
    animation: fadeIn 0.5s ease 0.1s both;
  }

  .portal-card {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    overflow: hidden;
    transition: border-color 0.2s;
  }
  .portal-card:hover { border-color: var(--accent); }
  .portal-card-header {
    padding: 14px 16px;
    display: flex; align-items: center; gap: 10px;
    border-bottom: 1px solid var(--border);
  }
  .portal-logo {
    width: 32px; height: 32px; border-radius: 7px;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px; font-weight: 800;
    font-family: var(--mono);
    flex-shrink: 0;
  }
  .portal-card-name { font-size: 13px; font-weight: 700; }
  .portal-card-count { font-family: var(--mono); font-size: 10px; color: var(--muted); }
  .portal-avg {
    padding: 12px 16px;
    display: flex; justify-content: space-between; align-items: center;
    border-bottom: 1px solid var(--border);
  }
  .avg-label { font-family: var(--mono); font-size: 9px; color: var(--muted); text-transform: uppercase; }
  .avg-value { font-size: 17px; font-weight: 700; color: var(--gold); }
  .anuncios-list { padding: 10px 16px; display: flex; flex-direction: column; gap: 6px; }
  .anuncio-item {
    display: flex; justify-content: space-between; align-items: center;
    padding: 7px 10px;
    background: var(--surface);
    border-radius: 7px;
    font-family: var(--mono);
    font-size: 11px;
  }
  .anuncio-desc { color: var(--muted); flex: 1; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; padding-right: 8px; }
  .anuncio-price { color: var(--text); font-weight: 500; white-space: nowrap; }
  .anuncio-link {
    color: var(--accent); font-size: 10px; text-decoration: none;
    margin-left: 6px; opacity: 0.7;
  }
  .anuncio-link:hover { opacity: 1; }

  /* RESUMEN CALCULO */
  .calculo-box {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px 24px;
    animation: fadeIn 0.5s ease 0.2s both;
  }
  .calculo-title {
    font-family: var(--mono); font-size: 10px; color: var(--accent2);
    letter-spacing: 2px; text-transform: uppercase; margin-bottom: 14px;
  }
  .calculo-table { width: 100%; border-collapse: collapse; }
  .calculo-table td {
    padding: 8px 12px;
    font-family: var(--mono); font-size: 12px;
    border-bottom: 1px solid var(--border);
  }
  .calculo-table td:last-child { text-align: right; font-weight: 600; }
  .calculo-table tr:last-child td { border-bottom: none; }
  .calculo-total { background: rgba(59,130,246,0.08); }
  .calculo-total td { color: var(--accent2) !important; font-size: 13px !important; }

  /* TEXTO INFORME */
  .informe-box {
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 20px 24px;
    animation: fadeIn 0.5s ease 0.3s both;
  }
  .informe-header {
    display: flex; justify-content: space-between; align-items: center;
    margin-bottom: 14px;
  }
  .informe-title {
    font-family: var(--mono); font-size: 10px; color: var(--accent2);
    letter-spacing: 2px; text-transform: uppercase;
  }
  .btn-copy {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 6px;
    padding: 6px 12px;
    color: var(--muted);
    font-family: var(--mono);
    font-size: 10px;
    cursor: pointer;
    transition: all 0.2s;
    display: flex; align-items: center; gap: 6px;
  }
  .btn-copy:hover { border-color: var(--accent); color: var(--accent); }
  .informe-text {
    background: var(--surface);
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 16px;
    font-family: var(--mono);
    font-size: 12px;
    color: var(--text);
    line-height: 1.7;
    white-space: pre-wrap;
    word-break: break-word;
    max-height: 300px;
    overflow-y: auto;
  }

  /* ERROR */
  .error-box {
    background: rgba(239,68,68,0.1);
    border: 1px solid rgba(239,68,68,0.3);
    border-radius: 12px;
    padding: 20px 24px;
    color: var(--danger);
    font-family: var(--mono);
    font-size: 12px;
  }

  @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

  /* PRECISION INFO */
  .precision-info {
    background: rgba(6,182,212,0.07);
    border: 1px solid rgba(6,182,212,0.2);
    border-radius: 8px;
    padding: 9px 12px;
    display: flex; align-items: flex-start; gap: 8px;
    font-family: var(--mono); font-size: 10px; color: var(--muted);
    line-height: 1.5;
  }
  .prec-icon { font-size: 13px; flex-shrink: 0; margin-top: 1px; }

  /* ANUNCIO EXTENDIDO */
  .anuncio-item { flex-direction: row; align-items: flex-start; }
  .anuncio-main { flex: 1; display: flex; flex-direction: column; gap: 4px; overflow: hidden; }
  .anuncio-right { display: flex; align-items: center; gap: 4px; flex-shrink: 0; padding-left: 8px; }
  .anuncio-meta { display: flex; gap: 4px; flex-wrap: wrap; }
  .meta-tag {
    background: var(--border);
    border-radius: 4px;
    padding: 2px 6px;
    font-size: 9px;
    color: var(--muted);
    font-family: var(--mono);
  }
  .tag-descartado { background: rgba(239,68,68,0.15); color: var(--danger); }
  .anuncio-descartado { opacity: 0.45; }

  /* ALTO KM BADGE */
  .alto-km-badge {
    background: rgba(245,158,11,0.12);
    border: 1px solid rgba(245,158,11,0.35);
    border-radius: 7px;
    padding: 8px 11px;
    font-family: var(--mono);
    font-size: 10px;
    color: var(--gold);
    line-height: 1.5;
  }

  /* SCROLLBAR */
  ::-webkit-scrollbar { width: 5px; height: 5px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }

  /* API KEY BAR */
  .apikey-bar {
    background: #1a1f2e;
    border-bottom: 1px solid #f59e0b44;
    padding: 10px 32px;
    display: flex;
    align-items: center;
    gap: 12px;
    flex-wrap: wrap;
  }
  .apikey-bar label {
    font-size: 12px;
    font-family: var(--mono);
    color: var(--gold);
    white-space: nowrap;
  }
  .apikey-bar input {
    flex: 1;
    min-width: 260px;
    max-width: 480px;
    background: var(--card);
    border: 1px solid #f59e0b44;
    border-radius: 7px;
    padding: 7px 12px;
    color: var(--text);
    font-family: var(--mono);
    font-size: 12px;
    outline: none;
  }
  .apikey-bar input:focus { border-color: var(--gold); }
  .apikey-hint {
    font-size: 11px;
    font-family: var(--mono);
    color: var(--muted);
  }
  .apikey-hint a { color: var(--gold); }

  @media (max-width: 900px) {
    .layout { grid-template-columns: 1fr; }
    .badge-portales { display: none; }
  }
</style>
</head>
<body>

<header>
  <div class="logo-icon">🔍</div>
  <div class="logo-text">
    <span class="logo-title">Rastreador Valor Venal</span>
    <span class="logo-sub">JC Peritaciones · Zamora</span>
  </div>
  <div class="badge-portales">
    <span class="badge">autoscout24</span>
    <span class="badge">coches.com</span>
    <span class="badge">coches.net</span>
    <span class="badge">autocasion</span>
    <span class="badge">milanuncios</span>
    <span class="badge">wallapop</span>
    <span class="badge">flexicar</span>
    <span class="badge">motor.es</span>
    <span class="badge">autohero</span>
    <span class="badge">ocasionplus</span>
  </div>
</header>

<div class="apikey-bar">
  <label for="apiKey">🔑 API Key de Anthropic:</label>
  <input type="password" id="apiKey" placeholder="sk-ant-api03-..." autocomplete="off" spellcheck="false">
  <span class="apikey-hint">Necesaria para hacer búsquedas · <a href="https://console.anthropic.com/settings/keys" target="_blank" rel="noopener">Obtener clave →</a></span>
</div>

<div class="layout">
  <!-- SIDEBAR -->
  <aside class="sidebar">
    <div>
      <div class="section-label">Datos del vehículo</div>
      <div class="field-group">
        <div class="row-2">
          <div class="field">
            <label>Marca</label>
            <input type="text" id="marca" placeholder="Toyota" autocomplete="off">
          </div>
          <div class="field">
            <label>Modelo</label>
            <input type="text" id="modelo" placeholder="Corolla" autocomplete="off">
          </div>
        </div>
        <div class="field">
          <label>Versión / Acabado</label>
          <input type="text" id="version" placeholder="1.8 Hybrid Active Tech" autocomplete="off">
        </div>
        <div class="row-2">
          <div class="field">
            <label>Año matriculación</label>
            <input type="number" id="anyo" placeholder="2019" min="1990" max="2025">
          </div>
          <div class="field">
            <label>Combustible</label>
            <select id="combustible">
              <option value="gasolina">Gasolina</option>
              <option value="diésel">Diésel</option>
              <option value="híbrido">Híbrido</option>
              <option value="eléctrico">Eléctrico</option>
              <option value="GNC">GNC / GLP</option>
            </select>
          </div>
        </div>
        <div class="row-2">
          <div class="field">
            <label>Kilometraje</label>
            <input type="number" id="km" placeholder="85000" min="0" oninput="checkAltoKm()">
          </div>
          <div class="field" id="altoKmWarn" style="display:none">
            <div class="alto-km-badge">⚠️ Más de 200.000 km — se activará modo alto kilometraje: los portales agrupan estos vehículos sin filtro de km exacto</div>
          </div>
          <div class="field">
            <label>Potencia (CV)</label>
            <input type="number" id="cv" placeholder="122" min="0">
          </div>
        </div>
        <div class="field">
          <label>Cambio</label>
          <select id="cambio">
            <option value="manual">Manual</option>
            <option value="automático">Automático</option>
            <option value="CVT">CVT</option>
          </select>
        </div>
        <div class="field">
          <label>Motor / Cilindrada (opcional)</label>
          <input type="text" id="motor" placeholder="ej: 1.6 TDI · 2.0 HDi · 1.8T" autocomplete="off">
        </div>
        <div class="row-2">
          <div class="field">
            <label>Nº de puertas</label>
            <select id="puertas">
              <option value="">Indiferente</option>
              <option value="3">3 puertas</option>
              <option value="5">5 puertas</option>
              <option value="4">4 puertas (berlina)</option>
            </select>
          </div>
          <div class="field">
            <label>Color (opcional)</label>
            <input type="text" id="color" placeholder="Blanco Perla" autocomplete="off">
          </div>
        </div>
      </div>
    </div>

    <div>
      <div class="section-label">Portales a consultar</div>
      <div class="portales-check">
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="AutoScout24" checked>
          <span class="portal-dot" style="background:#ff6b00"></span>
          <span class="portal-name">AutoScout24.es</span>
        </label>
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="coches.com" checked>
          <span class="portal-dot" style="background:#0066ff"></span>
          <span class="portal-name">coches.com</span>
        </label>
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="coches.net" checked>
          <span class="portal-dot" style="background:#00aa44"></span>
          <span class="portal-name">coches.net</span>
        </label>
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="autocasion.com">
          <span class="portal-dot" style="background:#cc0000"></span>
          <span class="portal-name">autocasion.com</span>
        </label>
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="milanuncios.com">
          <span class="portal-dot" style="background:#f5a623"></span>
          <span class="portal-name">milanuncios.com</span>
        </label>
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="wallapop.com">
          <span class="portal-dot" style="background:#13c5a0"></span>
          <span class="portal-name">wallapop.com</span>
        </label>
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="flexicar.es">
          <span class="portal-dot" style="background:#e63329"></span>
          <span class="portal-name">flexicar.es</span>
        </label>
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="motor.es">
          <span class="portal-dot" style="background:#1a56db"></span>
          <span class="portal-name">motor.es</span>
        </label>
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="autohero.com">
          <span class="portal-dot" style="background:#7c3aed"></span>
          <span class="portal-name">autohero.com</span>
        </label>
        <label class="portal-item">
          <input type="checkbox" class="portal-cb" value="ocasionplus.com">
          <span class="portal-dot" style="background:#e8520f"></span>
          <span class="portal-name">ocasionplus.com</span>
        </label>
      </div>
    </div>

    <div>
      <div class="section-label">Precisión del rastreo</div>
      <div class="field-group">
        <div class="field">
          <label>Margen de kilometraje (±km)</label>
          <select id="margenKm">
            <option value="10000">±10.000 km — muy estricto</option>
            <option value="20000" selected>±20.000 km — recomendado</option>
            <option value="30000">±30.000 km — amplio</option>
            <option value="50000">±50.000 km — máximo</option>
          </select>
        </div>
        <div class="precision-info">
          <span class="prec-icon">⚡</span>
          <span>Solo se incluyen anuncios que coincidan en marca, modelo, versión, combustible, cambio, año y kilómetros</span>
        </div>
      </div>
    </div>

    <button class="btn-search" id="btnBuscar" onclick="iniciarBusqueda()">
      <span>🔍</span> Rastrear valor de mercado
    </button>
  </aside>

  <!-- MAIN -->
  <main class="main" id="mainContent">
    <div class="empty-state" id="emptyState">
      <div class="empty-icon">🚗</div>
      <div class="empty-title">Introduce los datos del vehículo</div>
      <div class="empty-sub">Rastreo en tiempo real en los principales portales<br>de compraventa de segunda mano en España</div>
    </div>
  </main>
</div>

<script>
function checkAltoKm() {
  const km = parseInt(document.getElementById('km').value) || 0;
  document.getElementById('altoKmWarn').style.display = km >= 190000 ? 'block' : 'none';
}

async function iniciarBusqueda() {
  const marca = document.getElementById('marca').value.trim();
  const modelo = document.getElementById('modelo').value.trim();
  const anyo = document.getElementById('anyo').value.trim();
  const km = document.getElementById('km').value.trim();

  if (!marca || !modelo || !anyo || !km) {
    alert('Por favor, rellena al menos: Marca, Modelo, Año y Kilometraje.');
    return;
  }

  const portalesSeleccionados = [...document.querySelectorAll('.portal-cb:checked')].map(cb => cb.value);
  if (portalesSeleccionados.length === 0) {
    alert('Selecciona al menos un portal.');
    return;
  }

  const version = document.getElementById('version').value.trim();
  const combustible = document.getElementById('combustible').value;
  const cv = document.getElementById('cv').value.trim();
  const cambio = document.getElementById('cambio').value;
  const color = document.getElementById('color').value.trim();
  const motor = document.getElementById('motor').value.trim();
  const puertas = document.getElementById('puertas').value;
  const margenKm = document.getElementById('margenKm').value;

  const btn = document.getElementById('btnBuscar');
  btn.disabled = true;

  mostrarLoader(portalesSeleccionados);

  try {
    const datos = { marca, modelo, version, anyo, combustible, km, cv, cambio, color, motor, puertas, margenKm };
    const resultado = await buscarEnPortales(datos, portalesSeleccionados);
    mostrarResultados(datos, resultado, portalesSeleccionados);
  } catch (err) {
    mostrarError(err.message);
  } finally {
    btn.disabled = false;
  }
}

function mostrarLoader(portales) {
  const main = document.getElementById('mainContent');
  main.innerHTML = `
    <div class="loader-state">
      <div class="spinner"></div>
      <div class="loader-label">Consultando portales de segunda mano...</div>
      <div class="loader-portales">
        ${portales.map(p => `<span class="loader-portal">${p}</span>`).join('')}
      </div>
    </div>`;
}

async function buscarEnPortales(datos, portales) {
  const kmNum = parseInt(datos.km);
  const margenKm = parseInt(datos.margenKm) || 20000;
  const anyoNum = parseInt(datos.anyo);
  const anyoMin = anyoNum - 1;
  const anyoMax = anyoNum + 1;

  // Detectar si el vehículo supera el límite de 200.000 km de los portales
  const altoKilometraje = kmNum >= 190000;
  const kmMin = altoKilometraje ? 150000 : Math.max(0, kmNum - margenKm);
  const kmMax = altoKilometraje ? 999999 : kmNum + margenKm;

  // Construir descripción completa del vehículo objetivo
  const vehiculoObjetivo = [
    datos.marca, datos.modelo,
    datos.version || '',
    datos.motor || '',
    datos.cv ? datos.cv + ' CV' : '',
    datos.combustible,
    datos.cambio,
    datos.puertas ? datos.puertas + ' puertas' : ''
  ].filter(Boolean).join(' ');

  const prompt = `Eres un perito tasador de vehículos de segunda mano en España. Tu misión es localizar anuncios REALES en portales de compraventa para determinar el valor de mercado de un vehículo concreto.

════════════════════════════════════════
VEHÍCULO A TASAR (REFERENCIA EXACTA)
════════════════════════════════════════
• Marca:              ${datos.marca}
• Modelo:             ${datos.modelo}
${datos.version  ? `• Versión/Acabado:    ${datos.version}`  : ''}
${datos.motor    ? `• Motor/Cilindrada:   ${datos.motor}`    : ''}
${datos.cv       ? `• Potencia:           ${datos.cv} CV`    : ''}
• Combustible:        ${datos.combustible}
• Cambio:             ${datos.cambio}
${datos.puertas  ? `• Nº Puertas:         ${datos.puertas}` : ''}
• Año matriculación:  ${datos.anyo}
• Kilometraje:        ${kmNum.toLocaleString('es-ES')} km

════════════════════════════════════════
CRITERIOS DE FILTRADO — OBLIGATORIOS
════════════════════════════════════════
Solo son válidos los anuncios que cumplan TODOS estos criterios:

1. MARCA Y MODELO exactos: "${datos.marca} ${datos.modelo}" — no aceptar variantes, carrozados distintos ni generaciones diferentes.
2. VERSIÓN/MOTOR: ${datos.version || datos.motor ? `debe coincidir con "${datos.version || ''} ${datos.motor || ''}".trim(). Rechazar versiones con diferente cilindrada, potencia o acabado.` : 'incluir la versión en la descripción del anuncio.'}
3. COMBUSTIBLE: solo "${datos.combustible}". Rechazar cualquier otra motorización.
4. CAMBIO: solo "${datos.cambio}". Rechazar el cambio alternativo.
${datos.puertas ? `5. CARROCERÍA/PUERTAS: solo ${datos.puertas} puertas. Rechazar berlina si se busca familiar o viceversa.` : ''}
6. AÑO: entre ${anyoMin} y ${anyoMax}. Rechazar años fuera de este rango.
7. KILOMETRAJE: ${altoKilometraje
  ? `El vehículo tiene ${kmNum.toLocaleString('es-ES')} km. IMPORTANTE: los portales de compraventa españoles limitan el filtro de km en 200.000 km, mostrando estos vehículos como "más de 200.000 km". Por tanto NO apliques filtro estricto de kilometraje. Acepta todos los anuncios con más de 150.000 km. Prioriza los que declaren km similares al vehículo tasado (${kmNum.toLocaleString('es-ES')} km). Incluye el km real del anuncio si lo indica, o "más de 200.000 km" si no lo especifica.`
  : `entre ${kmMin.toLocaleString('es-ES')} km y ${kmMax.toLocaleString('es-ES')} km. Rechazar si el kilometraje se desvía más del margen.`}
8. PRECIO: solo precios reales de anuncios activos. Rechazar concesionarios si el precio parece fuera de mercado particular.

Si un anuncio NO cumple todos los criterios anteriores (salvo la excepción de km para alto kilometraje), DESCÁRTALO. Es mejor devolver 2 anuncios válidos que 5 con datos incorrectos.

════════════════════════════════════════
PORTALES A CONSULTAR
════════════════════════════════════════
Busca en CADA UNO de estos portales por separado:
${portales.map((p, i) => `${i+1}. ${p}`).join('\n')}

Para cada portal:
- Realiza la búsqueda con los filtros más precisos posibles (marca, modelo, versión, año, combustible).
${altoKilometraje
  ? `- KILOMETRAJE: este vehículo supera los 200.000 km. En los portales usa el filtro "más de 200.000 km" o el máximo disponible (200.000 km). No descartes anuncios por km ya que todos los de este segmento aparecen agrupados bajo ese límite.`
  : `- KILOMETRAJE: aplica el filtro entre ${kmMin.toLocaleString('es-ES')} y ${kmMax.toLocaleString('es-ES')} km.`}
- Extrae entre 3 y 6 anuncios que cumplan los criterios.
- Anota el precio exacto, km reales (o "más de 200.000 km" si no se especifica), año y URL del anuncio.
- Calcula la MEDIA ARITMÉTICA de los precios válidos encontrados en ese portal.
- Si en un portal no encuentras anuncios que cumplan los criterios, indícalo claramente y NO lo incluyas en el cálculo final.

NOTAS ESPECÍFICAS POR PORTAL:
- AutoScout24 / coches.com / coches.net / autocasion.com: portales generalistas con particulares y profesionales.
- milanuncios.com: principalmente particulares, precios más bajos, verificar km declarados.
- wallapop.com: particulares y algún profesional, precios de mercado real, busca en sección Coches.
- flexicar.es: concesionario profesional con stock revisado y garantía — sus precios son de profesional (incluyen IVA y garantía). Inclúyelos pero indícalo en la nota del portal.
- ocasionplus.com: concesionario profesional con más de 13.500 vehículos en toda España — precios de profesional con garantía. Inclúyelos pero indícalo en la nota del portal.
- motor.es: portal generalista con anuncios de particulares y profesionales, buen volumen.
- autohero.com: concesionario online europeo con stock propio y garantía — sus precios son de profesional. Inclúyelos pero indícalo en la nota del portal.

════════════════════════════════════════
FORMATO DE RESPUESTA — SOLO JSON
════════════════════════════════════════
Devuelve ÚNICAMENTE el siguiente JSON válido, sin texto previo ni posterior, sin bloques de código markdown:

{
  "vehiculoObjetivo": "${vehiculoObjetivo}",
  "criterios": {
    "anyoMin": ${anyoMin},
    "anyoMax": ${anyoMax},
    "kmMin": ${kmMin},
    "kmMax": ${kmMax},
    "combustible": "${datos.combustible}",
    "cambio": "${datos.cambio}"
  },
  "portales": [
    {
      "nombre": "AutoScout24",
      "color": "#ff6b00",
      "inicial": "AS",
      "anuncios": [
        {
          "descripcion": "descripción real del anuncio con año y km",
          "anyo": ${datos.anyo},
          "km": ${kmNum},
          "precio": 12500,
          "cumpleCriterios": true,
          "url": "https://..."
        }
      ],
      "anunciosDescartados": 0,
      "media": 12500,
      "nota": "observación sobre la búsqueda en este portal"
    }
  ],
  "valorFinal": 12500,
  "nPortalesUsados": 3,
  "observaciones": "análisis breve del mercado para este modelo, tendencias de precio, observaciones para el informe pericial"
}

REGLAS FINALES:
- precios: números enteros en euros, sin símbolo ni puntos
- media de portal: media aritmética de sus anuncios válidos, redondeada a la centena
- valorFinal: media aritmética de las medias de los portales con datos válidos, redondeada a la centena
- cumpleCriterios: true/false por anuncio
- anunciosDescartados: cuántos anuncios encontraste pero descartaste por no cumplir criterios
- NO inventes anuncios ni precios — si no hay datos reales, dilo en la nota del portal`;

  const apiKey = document.getElementById('apiKey').value.trim();
  if (!apiKey) { throw new Error('Introduce tu API Key de Anthropic en la parte superior de la aplicación.'); }

  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': apiKey,
      'anthropic-version': '2023-06-01',
      'anthropic-dangerous-direct-browser-access': 'true'
    },
    body: JSON.stringify({
      model: 'claude-sonnet-4-5',
      max_tokens: 4000,
      tools: [{ type: 'web_search_20250305', name: 'web_search' }],
      messages: [{ role: 'user', content: prompt }]
    })
  });

  if (!response.ok) {
    const err = await response.json().catch(() => ({}));
    throw new Error(err.error?.message || `Error HTTP ${response.status}`);
  }

  const data = await response.json();

  // Extraer texto de la respuesta
  let textoRespuesta = '';
  for (const block of data.content) {
    if (block.type === 'text') {
      textoRespuesta += block.text;
    }
  }

  // Limpiar posibles bloques de código markdown
  const limpio = textoRespuesta
    .replace(/```json\s*/gi, '')
    .replace(/```\s*/gi, '')
    .trim();

  // Extraer JSON de la respuesta
  const jsonMatch = limpio.match(/\{[\s\S]*\}/);
  if (!jsonMatch) {
    throw new Error('No se pudo obtener el resultado de los portales. Inténtalo de nuevo.');
  }

  return JSON.parse(jsonMatch[0]);
}

function mostrarResultados(datos, resultado, portalesSeleccionados) {
  const main = document.getElementById('mainContent');
  const vehiculo = `${datos.marca} ${datos.modelo}${datos.version ? ' ' + datos.version : ''}`;
  const detalles = `${datos.anyo} · ${parseInt(datos.km).toLocaleString('es-ES')} km · ${datos.combustible} · ${datos.cambio}`;

  const portalesHTML = resultado.portales.map(portal => {
    const anunciosHTML = portal.anuncios.map(a => `
      <div class="anuncio-item ${a.cumpleCriterios === false ? 'anuncio-descartado' : ''}">
        <div class="anuncio-main">
          <span class="anuncio-desc">${a.descripcion}</span>
          <div class="anuncio-meta">
            ${a.anyo ? `<span class="meta-tag">${a.anyo}</span>` : ''}
            ${a.km ? `<span class="meta-tag">${Number(a.km).toLocaleString('es-ES')} km</span>` : ''}
            ${a.cumpleCriterios === false ? '<span class="meta-tag tag-descartado">Descartado</span>' : ''}
          </div>
        </div>
        <div class="anuncio-right">
          <span class="anuncio-price">${Number(a.precio).toLocaleString('es-ES')} €</span>
          ${a.url && a.url.startsWith('http') ? `<a class="anuncio-link" href="${a.url}" target="_blank" rel="noopener">↗</a>` : ''}
        </div>
      </div>`).join('');

    const descartados = portal.anunciosDescartados || 0;
    return `
      <div class="portal-card">
        <div class="portal-card-header">
          <div class="portal-logo" style="background:${portal.color}20; color:${portal.color}; border: 1px solid ${portal.color}40">${portal.inicial}</div>
          <div style="flex:1">
            <div class="portal-card-name">${portal.nombre}</div>
            <div class="portal-card-count">${portal.anuncios.length} anuncios válidos${descartados > 0 ? ` · <span style="color:var(--danger)">${descartados} descartados</span>` : ''}</div>
          </div>
        </div>
        <div class="portal-avg">
          <span class="avg-label">Media del portal</span>
          <span class="avg-value">${Number(portal.media).toLocaleString('es-ES')} €</span>
        </div>
        <div class="anuncios-list">${anunciosHTML}</div>
        ${portal.nota ? `<div style="padding:8px 16px 12px; font-family:var(--mono); font-size:10px; color:var(--muted)">ℹ️ ${portal.nota}</div>` : ''}
      </div>`;
  }).join('');

  // Tabla de cálculo
  const filasCalculo = resultado.portales.map(p =>
    `<tr><td style="color:var(--muted)">${p.nombre}</td><td>${Number(p.media).toLocaleString('es-ES')} €</td></tr>`
  ).join('');
  const sumaMedias = resultado.portales.reduce((acc, p) => acc + p.media, 0);
  const nPortales = resultado.portales.length;

  // Texto para el informe pericial
  const mediasTexto = resultado.portales.map(p => `${Number(p.media).toLocaleString('es-ES')} €`).join(', ');
  const portalesTexto = resultado.portales.map(p => p.nombre.toLowerCase()).join(', ');
  const textoInforme = `Comprobamos mediante búsqueda en internet en los portales especializados en la compraventa de vehículos (Anexo III), las ofertas existentes de vehículos de la misma marca, modelo, año de matriculación y kilometraje similares, en los mejores portales especializados en la compraventa de vehículos tales como ${portalesTexto}, dado que son los que tienen un mayor número de ofertas. De ellos obtenemos como valor medio ${mediasTexto} respectivamente.

Tomamos estos ${nPortales} valores y realizamos la media aritmética con lo que obtenemos un valor de ${Number(resultado.valorFinal).toLocaleString('es-ES')} €.${resultado.observaciones ? '\n\n' + resultado.observaciones : ''}`;

  main.innerHTML = `
    <div class="result-header">
      <div class="vehicle-info">
        <div class="vehicle-name">${vehiculo}</div>
        <div class="vehicle-details">${detalles}</div>
      </div>
      <div class="valor-final-box">
        <div class="valor-label">Valor de mercado</div>
        <div class="valor-amount">${Number(resultado.valorFinal).toLocaleString('es-ES')} €</div>
        <div class="valor-sub">Media aritmética · ${nPortales} portales</div>
      </div>
    </div>

    <div class="portales-grid">${portalesHTML}</div>

    <div class="calculo-box">
      <div class="calculo-title">📊 Resumen del cálculo</div>
      <table class="calculo-table">
        ${filasCalculo}
        <tr>
          <td style="color:var(--muted); font-size:10px">Suma</td>
          <td style="color:var(--muted)">${Number(sumaMedias).toLocaleString('es-ES')} €</td>
        </tr>
        <tr class="calculo-total">
          <td>Media aritmética (÷${nPortales}) = <strong>VALOR VENAL</strong></td>
          <td style="color:var(--gold)">${Number(resultado.valorFinal).toLocaleString('es-ES')} €</td>
        </tr>
      </table>
    </div>

    <div class="informe-box">
      <div class="informe-header">
        <div class="informe-title">📄 Texto listo para el informe pericial</div>
        <button class="btn-copy" onclick="copiarTexto('${encodeURIComponent(textoInforme)}')">📋 Copiar texto</button>
      </div>
      <div class="informe-text" id="textoInformeBox">${textoInforme}</div>
    </div>
  `;
}

function copiarTexto(encoded) {
  const texto = decodeURIComponent(encoded);
  navigator.clipboard.writeText(texto).then(() => {
    const btn = document.querySelector('.btn-copy');
    btn.textContent = '✅ Copiado';
    setTimeout(() => { btn.innerHTML = '📋 Copiar texto'; }, 2000);
  });
}

function mostrarError(msg) {
  const main = document.getElementById('mainContent');
  main.innerHTML = `
    <div class="error-box">
      ⚠️ Error al consultar los portales:<br><br>${msg}
    </div>`;
}
</script>
</body>
</html>
