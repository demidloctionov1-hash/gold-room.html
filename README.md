<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>СтройРасчёт — Калькуляторы для строительства</title>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/inter@5.0.0/index.min.css">
<style>
  * { box-sizing: border-box; }
  html, body { margin: 0; padding: 0; font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif; background: #f5f5f5; color: #1a1a1a; -webkit-font-smoothing: antialiased; }
  h1, h2, h3, h4, button, input, select, label, span, p, div, a { font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif; }

  .site-header { background: #ffffff; box-shadow: 0 1px 3px rgba(0,0,0,0.05); position: sticky; top: 0; z-index: 50; }
  .header-top { background: #ff6600; color: #ffffff; padding: 0.5rem 0; font-size: 0.75rem; }
  .header-main { padding: 1rem 0; }
  .nav-link { padding: 0.5rem 1rem; color: #666; font-size: 0.875rem; font-weight: 500; border-radius: 6px; transition: all 0.15s; cursor: pointer; border: none; background: transparent; }
  .nav-link:hover { color: #ff6600; }
  .nav-link.active { color: #ff6600; }

  .cart-btn { position: relative; display: inline-flex; align-items: center; gap: 0.5rem; padding: 0.625rem 1.125rem; background: #ff6600; color: #ffffff; border: none; border-radius: 8px; font-size: 0.875rem; font-weight: 600; cursor: pointer; transition: background 0.15s; font-family: inherit; }
  .cart-btn:hover { background: #e65c00; }
  .cart-btn .cart-count { position: absolute; top: -6px; right: -6px; background: #1a1a1a; color: #ffffff; font-size: 0.6875rem; font-weight: 700; min-width: 20px; height: 20px; border-radius: 10px; display: flex; align-items: center; justify-content: center; padding: 0 5px; border: 2px solid #ffffff; }
  .cart-btn .cart-count.hidden { display: none; }

  .page { display: none; }
  .page.active { display: block; }

  .breadcrumbs { padding: 1rem 0; font-size: 0.8125rem; color: #999; }
  .breadcrumbs a { color: #666; text-decoration: none; cursor: pointer; }
  .breadcrumbs a:hover { color: #ff6600; }
  .breadcrumbs span { margin: 0 0.5rem; }

  .product-card { background: #ffffff; border: 1px solid #e5e5e5; border-radius: 8px; overflow: hidden; cursor: pointer; transition: all 0.2s; }
  .product-card:hover { box-shadow: 0 4px 12px rgba(0,0,0,0.1); border-color: #ff6600; }
  .product-card-img { width: 100%; height: 180px; background: #fafafa; display: flex; align-items: center; justify-content: center; padding: 1rem; }
  .product-card-img svg { max-width: 100%; max-height: 100%; }
  .product-card-body { padding: 1rem; }
  .product-card-num { font-size: 0.6875rem; color: #999; font-weight: 500; margin-bottom: 0.5rem; }
  .product-card h3 { font-size: 0.9375rem; font-weight: 600; margin: 0 0 0.5rem; color: #1a1a1a; line-height: 1.3; }
  .product-card p { font-size: 0.8125rem; color: #666; margin: 0 0 1rem; line-height: 1.5; }
  .product-card-btn { width: 100%; padding: 0.625rem; background: #ff6600; color: #ffffff; border: none; border-radius: 6px; font-size: 0.875rem; font-weight: 600; cursor: pointer; transition: background 0.15s; }
  .product-card-btn:hover { background: #e65c00; }

  .form-label { display: block; font-size: 0.8125rem; font-weight: 500; color: #333; margin-bottom: 0.375rem; }
  .form-input { width: 100%; padding: 0.75rem; background: #ffffff; border: 1px solid #e5e5e5; border-radius: 6px; color: #1a1a1a; font-size: 0.9375rem; transition: border-color 0.15s; font-family: inherit; }
  .form-input:focus { outline: none; border-color: #ff6600; }
  .form-input::placeholder { color: #999; }
  select.form-input option { background: #fff; color: #1a1a1a; }

  .btn-primary { width: 100%; padding: 0.875rem 1rem; background: #ff6600; color: #ffffff; border: none; border-radius: 6px; font-size: 1rem; font-weight: 600; cursor: pointer; transition: background 0.15s; font-family: inherit; }
  .btn-primary:hover { background: #e65c00; }

  .btn-secondary { display: inline-flex; align-items: center; gap: 0.375rem; padding: 0.625rem 1.25rem; background: #ffffff; border: 1px solid #e5e5e5; border-radius: 6px; color: #333; font-size: 0.875rem; font-weight: 500; cursor: pointer; transition: all 0.15s; font-family: inherit; }
  .btn-secondary:hover { border-color: #ff6600; color: #ff6600; }

  .btn-danger { display: inline-flex; align-items: center; gap: 0.375rem; padding: 0.625rem 1.25rem; background: #ffffff; border: 1px solid #e5e5e5; border-radius: 6px; color: #d32f2f; font-size: 0.875rem; font-weight: 500; cursor: pointer; transition: all 0.15s; font-family: inherit; }
  .btn-danger:hover { background: #fef2f2; border-color: #d32f2f; }

  .btn-cart-add { display: inline-flex; align-items: center; justify-content: center; gap: 0.5rem; width: 100%; padding: 0.75rem 1rem; background: #ffffff; border: 2px solid #ff6600; border-radius: 6px; color: #ff6600; font-size: 0.9375rem; font-weight: 600; cursor: pointer; transition: all 0.15s; font-family: inherit; margin-top: 0.75rem; }
  .btn-cart-add:hover { background: #ff6600; color: #ffffff; }

  .result-card { background: #ffffff; border: 1px solid #e5e5e5; border-radius: 8px; padding: 1.5rem; margin-top: 1.5rem; }
  .result-label { font-size: 0.75rem; font-weight: 600; color: #666; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 0.5rem; }
  .result-value { font-size: 2.5rem; font-weight: 700; color: #1a1a1a; line-height: 1; letter-spacing: -0.02em; }
  .result-unit { font-size: 1.125rem; color: #666; font-weight: 500; margin-left: 0.25rem; }
  .result-detail { font-size: 0.875rem; color: #666; margin-top: 0.75rem; line-height: 1.5; }
  .result-price { margin-top: 1.5rem; padding-top: 1.5rem; border-top: 2px solid #f5f5f5; display: flex; justify-content: space-between; align-items: baseline; }
  .result-price-label { font-size: 0.9375rem; color: #666; font-weight: 500; }
  .result-price-value { font-size: 2rem; font-weight: 700; color: #ff6600; letter-spacing: -0.02em; }

  .estimate-row { display: grid; grid-template-columns: 2fr 1fr 1fr 1fr 1fr auto; gap: 0.5rem; align-items: center; margin-bottom: 0.5rem; }
  .estimate-row input { padding: 0.625rem; background: #ffffff; border: 1px solid #e5e5e5; border-radius: 6px; color: #1a1a1a; font-size: 0.875rem; font-family: inherit; }
  .estimate-row input:focus { outline: none; border-color: #ff6600; }
  .estimate-row .remove-btn { width: 36px; height: 36px; border-radius: 6px; background: transparent; border: 1px solid #e5e5e5; color: #999; cursor: pointer; font-size: 1.125rem; display: flex; align-items: center; justify-content: center; }
  .estimate-row .remove-btn:hover { background: #fef2f2; border-color: #d32f2f; color: #d32f2f; }

  .history-item { background: #ffffff; border: 1px solid #e5e5e5; border-radius: 8px; padding: 1rem 1.25rem; display: flex; align-items: center; gap: 1rem; }
  .history-type { font-size: 0.6875rem; font-weight: 600; color: #ff6600; text-transform: uppercase; letter-spacing: 0.05em; padding: 0.25rem 0.625rem; background: #fff5f0; border-radius: 4px; white-space: nowrap; }
  .history-text { flex: 1; font-size: 0.875rem; color: #333; min-width: 0; }
  .history-date { font-size: 0.75rem; color: #999; white-space: nowrap; }

  .cart-item { background: #ffffff; border: 1px solid #e5e5e5; border-radius: 8px; padding: 1.25rem; display: grid; grid-template-columns: auto 1fr auto; gap: 1.25rem; align-items: center; }
  .cart-item-img { width: 80px; height: 80px; background: #fafafa; border-radius: 6px; display: flex; align-items: center; justify-content: center; padding: 0.5rem; flex-shrink: 0; }
  .cart-item-img svg { width: 100%; height: 100%; }
  .cart-item-info { min-width: 0; }
  .cart-item-num { font-size: 0.6875rem; color: #999; margin-bottom: 0.25rem; }
  .cart-item-title { font-size: 1rem; font-weight: 600; color: #1a1a1a; margin-bottom: 0.25rem; }
  .cart-item-desc { font-size: 0.8125rem; color: #666; line-height: 1.4; }
  .cart-item-controls { display: flex; flex-direction: column; align-items: flex-end; gap: 0.75rem; }
  .cart-item-price { font-size: 1.25rem; font-weight: 700; color: #ff6600; white-space: nowrap; }
  .qty-control { display: inline-flex; align-items: center; border: 1px solid #e5e5e5; border-radius: 6px; overflow: hidden; }
  .qty-btn { width: 32px; height: 32px; background: #ffffff; border: none; color: #333; font-size: 1.125rem; cursor: pointer; display: flex; align-items: center; justify-content: center; }
  .qty-btn:hover { background: #f5f5f5; }
  .qty-value { min-width: 40px; height: 32px; padding: 0 0.5rem; background: #ffffff; border-left: 1px solid #e5e5e5; border-right: 1px solid #e5e5e5; display: flex; align-items: center; justify-content: center; font-size: 0.875rem; font-weight: 600; }
  .cart-item-remove { background: transparent; border: none; color: #999; font-size: 0.8125rem; cursor: pointer; padding: 0.25rem 0.5rem; }
  .cart-item-remove:hover { color: #d32f2f; }

  .cart-summary { background: #ffffff; border: 1px solid #e5e5e5; border-radius: 8px; padding: 1.5rem; position: sticky; top: 140px; }
  .cart-summary-title { font-size: 1.125rem; font-weight: 600; margin-bottom: 1rem; color: #1a1a1a; }
  .cart-summary-row { display: flex; justify-content: space-between; padding: 0.5rem 0; font-size: 0.875rem; color: #666; }
  .cart-summary-total { display: flex; justify-content: space-between; align-items: baseline; padding-top: 1rem; margin-top: 0.5rem; border-top: 2px solid #f5f5f5; }
  .cart-summary-total-label { font-size: 1rem; font-weight: 600; color: #1a1a1a; }
  .cart-summary-total-value { font-size: 1.75rem; font-weight: 700; color: #ff6600; }

  .modal-overlay { position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 100; display: none; align-items: center; justify-content: center; padding: 1rem; }
  .modal-overlay.show { display: flex; }
  .modal-box { background: #ffffff; border-radius: 8px; padding: 2rem; max-width: 420px; width: 100%; }
  .modal-title { font-size: 1.25rem; font-weight: 600; margin-bottom: 0.5rem; color: #1a1a1a; }
  .modal-text { color: #666; font-size: 0.875rem; line-height: 1.5; margin-bottom: 1.5rem; }
  .modal-actions { display: flex; gap: 0.5rem; justify-content: flex-end; }

  .toast { position: fixed; bottom: 1.5rem; left: 50%; transform: translateX(-50%) translateY(100px); background: #1a1a1a; color: #ffffff; padding: 0.875rem 1.5rem; border-radius: 8px; font-size: 0.875rem; font-weight: 500; z-index: 200; transition: transform 0.3s; box-shadow: 0 4px 12px rgba(0,0,0,0.15); }
  .toast.show { transform: translateX(-50%) translateY(0); }

  .section-heading { font-size: 1.125rem; font-weight: 600; color: #1a1a1a; margin: 2rem 0 1rem; }

  /* ===== РЕДАКТОР ===== */
  .editor-wrap { display: grid; grid-template-columns: 1fr 320px; gap: 1rem; }
  @media (max-width: 900px) { .editor-wrap { grid-template-columns: 1fr; } }

  .editor-canvas {
    background: #ffffff;
    border: 2px solid #e5e5e5;
    border-radius: 8px;
    overflow: hidden;
    position: relative;
    aspect-ratio: 4/3;
    touch-action: none;
  }
  .editor-canvas.mode-draw { cursor: crosshair; }
  .editor-canvas.mode-select { cursor: pointer; }
  .editor-canvas.mode-delete { cursor: not-allowed; }

  .editor-canvas svg {
    width: 100%;
    height: 100%;
    display: block;
    user-select: none;
    -webkit-user-select: none;
  }

  .editor-toolbar {
    display: flex;
    gap: 0.5rem;
    margin-bottom: 0.75rem;
    flex-wrap: wrap;
    align-items: center;
  }
  .tool-btn {
    padding: 0.5rem 0.875rem;
    background: #ffffff;
    border: 1px solid #e5e5e5;
    border-radius: 6px;
    color: #333;
    font-size: 0.8125rem;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.15s;
    font-family: inherit;
    display: inline-flex;
    align-items: center;
    gap: 0.375rem;
  }
  .tool-btn:hover { border-color: #ff6600; color: #ff6600; }
  .tool-btn.active { background: #ff6600; color: #ffffff; border-color: #ff6600; }

  .editor-panel {
    background: #ffffff;
    border: 1px solid #e5e5e5;
    border-radius: 8px;
    padding: 1rem;
    max-height: 600px;
    overflow-y: auto;
  }
  .editor-panel-title { font-size: 0.9375rem; font-weight: 600; margin-bottom: 0.75rem; color: #1a1a1a; }

  .wall-item {
    background: #fafafa;
    border: 1px solid #e5e5e5;
    border-radius: 6px;
    padding: 0.75rem;
    margin-bottom: 0.5rem;
    transition: all 0.15s;
  }
  .wall-item:hover { border-color: #ff6600; }
  .wall-item.selected { border-color: #ff6600; background: #fff5f0; box-shadow: 0 0 0 2px rgba(255,102,0,0.15); }
  .wall-item-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 0.5rem; }
  .wall-item-title { font-size: 0.8125rem; font-weight: 600; color: #1a1a1a; }
  .wall-item-del { background: transparent; border: none; color: #999; cursor: pointer; font-size: 1rem; padding: 0.125rem 0.375rem; border-radius: 4px; }
  .wall-item-del:hover { background: #fef2f2; color: #d32f2f; }
  .wall-item-info { font-size: 0.75rem; color: #666; line-height: 1.4; }
  .wall-item-price { font-size: 0.875rem; font-weight: 600; color: #ff6600; margin-top: 0.25rem; }

  .editor-summary {
    background: #fff5f0;
    border: 1px solid #ffd9b8;
    border-radius: 6px;
    padding: 0.875rem;
    margin-top: 1rem;
  }
  .editor-summary-row { display: flex; justify-content: space-between; font-size: 0.8125rem; color: #666; padding: 0.25rem 0; }
  .editor-summary-total { display: flex; justify-content: space-between; align-items: baseline; padding-top: 0.5rem; margin-top: 0.5rem; border-top: 1px solid #ffd9b8; }
  .editor-summary-total-label { font-size: 0.875rem; font-weight: 600; color: #1a1a1a; }
  .editor-summary-total-value { font-size: 1.25rem; font-weight: 700; color: #ff6600; }

  .hint-box {
    background: #f0f9ff;
    border: 1px solid #bae6fd;
    border-radius: 6px;
    padding: 0.75rem;
    font-size: 0.8125rem;
    color: #0369a1;
    line-height: 1.5;
    margin-bottom: 1rem;
  }
  .hint-box strong { color: #075985; }

  .status-bar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-top: 0.5rem;
    padding: 0.5rem 0.75rem;
    background: #fafafa;
    border: 1px solid #e5e5e5;
    border-radius: 6px;
    font-size: 0.75rem;
    color: #666;
  }
  .status-indicator {
    display: inline-flex;
    align-items: center;
    gap: 0.375rem;
  }
  .status-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: #d1d5db;
  }
  .status-dot.active { background: #10b981; animation: pulse 1.5s infinite; }
  @keyframes pulse {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.5; }
  }

  @media (max-width: 768px) {
    .cart-item { grid-template-columns: 1fr; gap: 1rem; }
    .cart-item-img { width: 100%; height: 120px; }
    .cart-item-controls { flex-direction: row; justify-content: space-between; align-items: center; width: 100%; }
  }
  @media (max-width: 640px) {
    .estimate-row { grid-template-columns: 1fr 1fr; }
    .estimate-row input:first-child { grid-column: 1 / -1; }
    .estimate-row .remove-btn { grid-column: 1 / -1; justify-self: end; }
    .result-value { font-size: 2rem; }
  }
</style>
</head>
<body>

<header class="site-header">
  <div class="header-top">
    <div class="max-w-7xl mx-auto px-4 flex items-center justify-between">
      <span>Калькуляторы для строительства и ремонта</span>
      <span>Бесплатно</span>
    </div>
  </div>
  <div class="header-main">
    <div class="max-w-7xl mx-auto px-4 flex items-center gap-4">
      <div class="flex items-center gap-2 cursor-pointer" onclick="showPage('home')">
        <div style="width: 32px; height: 32px; background: #ff6600; border-radius: 6px; display: flex; align-items: center; justify-content: center;">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="2">
            <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/>
          </svg>
        </div>
        <span class="text-lg font-bold">СтройРасчёт</span>
      </div>
      <nav class="flex items-center gap-1 flex-1 justify-end">
        <button class="nav-link hidden sm:block" data-nav="home" onclick="showPage('home')">Главная</button>
        <button class="nav-link hidden sm:block" data-nav="history" onclick="showPage('history')">История</button>
        <button class="cart-btn" onclick="showPage('cart')">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/>
            <path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/>
          </svg>
          <span class="hidden sm:inline">Корзина</span>
          <span class="cart-count hidden" id="cartCount">0</span>
        </button>
      </nav>
    </div>
  </div>
</header>

<main id="page-home" class="page active">
  <div class="max-w-7xl mx-auto px-4 py-6">
    <div class="breadcrumbs">
      <a onclick="showPage('home')">Главная</a>
      <span>/</span>
      <span>Калькуляторы</span>
    </div>

    <h1 class="text-2xl font-bold mb-2">Калькуляторы для строительства</h1>
    <p class="text-sm text-gray-600 mb-6">Расчёт материалов, площадей, объёмов, смет и геометрии</p>

    <div class="section-heading">Материалы</div>
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4 mb-8">
      <div class="product-card" onclick="showPage('brick')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><rect x="20" y="30" width="80" height="60" fill="#e5e5e5" stroke="#999" stroke-width="2"/><line x1="20" y1="50" x2="100" y2="50" stroke="#999" stroke-width="2"/><line x1="20" y1="70" x2="100" y2="70" stroke="#999" stroke-width="2"/><line x1="60" y1="30" x2="60" y2="90" stroke="#999" stroke-width="2"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 01</div><h3>Кирпич</h3><p>Количество кирпичей для стены заданной толщины</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
      <div class="product-card" onclick="showPage('concrete')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><path d="M 30 90 L 60 30 L 90 90 Z" fill="#e5e5e5" stroke="#999" stroke-width="2"/><circle cx="60" cy="70" r="10" fill="#d1d5db"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 02</div><h3>Бетон</h3><p>Объём бетона для фундамента, стяжки или колонны</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
      <div class="product-card" onclick="showPage('wallpaper')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><rect x="35" y="25" width="50" height="70" fill="#e5e5e5" stroke="#999" stroke-width="2" rx="2"/><line x1="50" y1="25" x2="50" y2="95" stroke="#999" stroke-width="1"/><line x1="65" y1="25" x2="65" y2="95" stroke="#999" stroke-width="1"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 03</div><h3>Обои</h3><p>Количество рулонов для оклейки комнаты</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
      <div class="product-card" onclick="showPage('paint')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><rect x="40" y="35" width="40" height="55" fill="#e5e5e5" stroke="#999" stroke-width="2" rx="2"/><rect x="50" y="25" width="20" height="12" fill="#d1d5db" rx="1"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 04</div><h3>Краска</h3><p>Расход краски по площади и количеству слоёв</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
      <div class="product-card" onclick="showPage('tile')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><rect x="25" y="35" width="30" height="30" fill="#e5e5e5" stroke="#999" stroke-width="2"/><rect x="65" y="35" width="30" height="30" fill="#e5e5e5" stroke="#999" stroke-width="2"/><rect x="25" y="75" width="30" height="30" fill="#e5e5e5" stroke="#999" stroke-width="2"/><rect x="65" y="75" width="30" height="30" fill="#e5e5e5" stroke="#999" stroke-width="2"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 05</div><h3>Плитка</h3><p>Количество плитки с учётом запаса на подрезку</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
      <div class="product-card" onclick="showPage('laminate')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><rect x="20" y="50" width="80" height="20" fill="#e5e5e5" stroke="#999" stroke-width="2"/><line x1="20" y1="60" x2="100" y2="60" stroke="#999" stroke-width="1"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 06</div><h3>Ламинат</h3><p>Количество пачек ламината для укладки пола</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
      <div class="product-card" onclick="showPage('plan')" style="border-color: #ff6600;">
        <div class="product-card-img" style="background: #fff5f0;"><svg viewBox="0 0 120 120" fill="none"><rect x="25" y="30" width="70" height="60" fill="none" stroke="#ff6600" stroke-width="2.5"/><line x1="60" y1="30" x2="60" y2="90" stroke="#ff6600" stroke-width="1.5"/><line x1="25" y1="60" x2="95" y2="60" stroke="#ff6600" stroke-width="1.5"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 11</div><h3>План помещения</h3><p>Нарисуйте планировку и рассчитайте стоимость стен</p><button class="product-card-btn">Нарисовать</button></div>
      </div>
    </div>

    <div class="section-heading">Инженерные расчёты</div>
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
      <div class="product-card" onclick="showPage('areas')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><rect x="25" y="35" width="70" height="50" fill="none" stroke="#999" stroke-width="2"/><line x1="25" y1="35" x2="95" y2="85" stroke="#999" stroke-width="1" stroke-dasharray="4,4"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 07</div><h3>Площади и объёмы</h3><p>Стены, полы, кровля, помещения, котлованы</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
      <div class="product-card" onclick="showPage('estimate')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><rect x="30" y="35" width="60" height="50" fill="#e5e5e5" stroke="#999" stroke-width="2" rx="2"/><line x1="40" y1="50" x2="80" y2="50" stroke="#999" stroke-width="2"/><line x1="40" y1="60" x2="80" y2="60" stroke="#999" stroke-width="2"/><line x1="40" y1="70" x2="80" y2="70" stroke="#999" stroke-width="2"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 08</div><h3>Смета</h3><p>Бюджет проекта: материалы, работа, расходы</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
      <div class="product-card" onclick="showPage('convert')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><path d="M 40 60 L 55 45 L 55 55 L 80 55 L 80 65 L 55 65 L 55 75 Z" fill="#e5e5e5" stroke="#999" stroke-width="2"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 09</div><h3>Единицы измерения</h3><p>Перевод длины, площади, объёма и массы</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
      <div class="product-card" onclick="showPage('geometry')">
        <div class="product-card-img"><svg viewBox="0 0 120 120" fill="none"><polygon points="35,85 85,85 60,35" fill="none" stroke="#999" stroke-width="2"/><line x1="60" y1="35" x2="60" y2="85" stroke="#999" stroke-width="1" stroke-dasharray="3,3"/></svg></div>
        <div class="product-card-body"><div class="product-card-num">Артикул: 10</div><h3>Геометрия</h3><p>Углы крыши, диагонали, пропорции растворов</p><button class="product-card-btn">Рассчитать</button></div>
      </div>
    </div>
  </div>
</main>

<!-- ===== РЕДАКТОР ПЛАНИРОВКИ ===== -->
<main id="page-plan" class="page">
  <div class="max-w-7xl mx-auto px-4 py-6">
    <div class="breadcrumbs">
      <a onclick="showPage('home')">Главная</a>
      <span>/</span>
      <a onclick="showPage('home')">Калькуляторы</a>
      <span>/</span>
      <span>План помещения</span>
    </div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 11</div>
      <h2 class="text-2xl font-bold mb-2">План помещения</h2>
      <p class="text-sm text-gray-600 mb-4">Нарисуйте планировку, выберите материал для каждой стены и получите расчёт стоимости</p>

      <div class="hint-box">
        <strong>Как рисовать:</strong> выберите инструмент «Рисовать стену», затем кликайте на сетке — первый клик задаёт начало стены, второй — её конец. Длина рассчитывается автоматически. Для удаления стены выберите «Удалить» и кликните по ней.
      </div>

      <div class="editor-toolbar">
        <button class="tool-btn active" id="tool-draw" onclick="setTool('draw')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 19l7-7 3 3-7 7-3-3z"/><path d="M18 13l-1.5-7.5L2 2l3.5 14.5L13 18l5-5z"/></svg>
          Рисовать стену
        </button>
        <button class="tool-btn" id="tool-select" onclick="setTool('select')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 3l7.07 16.97 2.51-7.39 7.39-2.51L3 3z"/></svg>
          Выбрать
        </button>
        <button class="tool-btn" id="tool-delete" onclick="setTool('delete')">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polyline points="3 6 5 6 21 6"/><path d="M19 6l-2 14a2 2 0 0 1-2 2H9a2 2 0 0 1-2-2L5 6"/></svg>
          Удалить
        </button>
        <div style="flex: 1;"></div>
        <button class="tool-btn" onclick="clearAllWalls()">Очистить всё</button>
      </div>

      <div class="editor-wrap">
        <div>
          <div class="editor-canvas mode-draw" id="editorCanvas">
            <svg id="editorSvg" viewBox="0 0 800 600" xmlns="http://www.w3.org/2000/svg">
              <!-- Сетка (статичная) -->
              <g id="gridLayer"></g>
              <!-- Стены -->
              <g id="wallsLayer"></g>
              <!-- Превью -->
              <g id="previewLayer"></g>
            </svg>
          </div>
          <div class="status-bar">
            <div class="status-indicator">
              <span class="status-dot active" id="statusDot"></span>
              <span id="statusText">Инструмент: Рисование стены</span>
            </div>
            <div>Стен: <strong id="wallsCountInfo">0</strong> · Длина: <strong id="totalLengthInfo">0 м</strong></div>
          </div>
        </div>

        <div class="editor-panel">
          <div class="editor-panel-title">Материал для новых стен</div>
          <select class="form-input mb-4" id="defaultMaterial" onchange="updateDefaultMaterial()"></select>

          <div class="editor-panel-title">Высота стен, м</div>
          <input type="number" class="form-input mb-4" id="defaultHeight" value="2.7" step="0.1" min="0.1" onchange="updateDefaultHeight()">

          <div class="editor-panel-title">Стены <span class="text-xs text-gray-500 font-normal" id="wallsCountLabel">(0)</span></div>
          <div id="wallsPanelList"></div>

          <div class="editor-summary" id="editorSummary" style="display: none;">
            <div class="editor-summary-row"><span>Всего стен</span><span id="sumWalls">0</span></div>
            <div class="editor-summary-row"><span>Общая длина</span><span id="sumLength">0 м</span></div>
            <div class="editor-summary-row"><span>Общая площадь</span><span id="sumArea">0 м²</span></div>
            <div class="editor-summary-total">
              <span class="editor-summary-total-label">Итого</span>
              <span class="editor-summary-total-value" id="sumPrice">0 руб.</span>
            </div>
          </div>

          <button class="btn-primary mt-4" id="addToCartBtn" onclick="addPlanToCart()" style="display: none;">
            Добавить в корзину
          </button>
        </div>
      </div>
    </div>
  </div>
</main>

<main id="page-brick" class="page">
  <div class="max-w-4xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Кирпич</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 01</div>
      <h2 class="text-2xl font-bold mb-2">Кирпич</h2>
      <p class="text-sm text-gray-600 mb-6">Расчёт количества кирпичей для стены</p>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
        <div><label class="form-label">Высота стены, м</label><input type="number" class="form-input" id="brick-h" placeholder="2.5" step="0.1"></div>
        <div><label class="form-label">Длина стены, м</label><input type="number" class="form-input" id="brick-l" placeholder="6" step="0.1"></div>
      </div>
      <div class="mb-4">
        <label class="form-label">Толщина кладки</label>
        <select class="form-input" id="brick-t">
          <option value="51">В 2 кирпича (51 см)</option>
          <option value="38">В 1.5 кирпича (38 см)</option>
          <option value="25" selected>В 1 кирпич (25 см)</option>
          <option value="12">В 0.5 кирпича (12 см)</option>
        </select>
      </div>
      <div class="mb-6"><label class="form-label">Цена за 1 кирпич, руб.</label><input type="number" class="form-input" id="brick-price" placeholder="18" step="0.01" value="18"></div>
      <button class="btn-primary" onclick="calcBrick()">Рассчитать</button>
      <div id="brick-result"></div>
    </div>
  </div>
</main>

<main id="page-concrete" class="page">
  <div class="max-w-4xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Бетон</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 02</div>
      <h2 class="text-2xl font-bold mb-2">Бетон</h2>
      <p class="text-sm text-gray-600 mb-6">Объём и стоимость бетона</p>
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4 mb-4">
        <div><label class="form-label">Длина, м</label><input type="number" class="form-input" id="conc-l" placeholder="10" step="0.1"></div>
        <div><label class="form-label">Ширина, м</label><input type="number" class="form-input" id="conc-w" placeholder="0.5" step="0.01"></div>
        <div><label class="form-label">Высота, м</label><input type="number" class="form-input" id="conc-h" placeholder="0.3" step="0.01"></div>
      </div>
      <div class="mb-6"><label class="form-label">Цена за 1 м³, руб.</label><input type="number" class="form-input" id="conc-price" placeholder="5500" step="1" value="5500"></div>
      <button class="btn-primary" onclick="calcConcrete()">Рассчитать</button>
      <div id="conc-result"></div>
    </div>
  </div>
</main>

<main id="page-wallpaper" class="page">
  <div class="max-w-4xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Обои</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 03</div>
      <h2 class="text-2xl font-bold mb-2">Обои</h2>
      <p class="text-sm text-gray-600 mb-6">Количество рулонов для комнаты</p>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
        <div><label class="form-label">Периметр комнаты, м</label><input type="number" class="form-input" id="wp-p" placeholder="14" step="0.1"></div>
        <div><label class="form-label">Высота потолка, м</label><input type="number" class="form-input" id="wp-h" placeholder="2.7" step="0.1"></div>
        <div><label class="form-label">Ширина рулона, м</label><input type="number" class="form-input" id="wp-rw" placeholder="0.53" step="0.01" value="0.53"></div>
        <div><label class="form-label">Длина рулона, м</label><input type="number" class="form-input" id="wp-rl" placeholder="10" step="0.1" value="10"></div>
      </div>
      <div class="mb-6"><label class="form-label">Цена за 1 рулон, руб.</label><input type="number" class="form-input" id="wp-price" placeholder="800" step="1" value="800"></div>
      <button class="btn-primary" onclick="calcWallpaper()">Рассчитать</button>
      <div id="wp-result"></div>
    </div>
  </div>
</main>

<main id="page-paint" class="page">
  <div class="max-w-4xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Краска</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 04</div>
      <h2 class="text-2xl font-bold mb-2">Краска</h2>
      <p class="text-sm text-gray-600 mb-6">Расход краски по площади</p>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
        <div><label class="form-label">Площадь, м²</label><input type="number" class="form-input" id="pt-a" placeholder="25" step="0.1"></div>
        <div><label class="form-label">Количество слоёв</label><input type="number" class="form-input" id="pt-l" placeholder="2" value="2" min="1"></div>
        <div><label class="form-label">Расход, г/м²</label><input type="number" class="form-input" id="pt-r" placeholder="150" value="150"></div>
        <div><label class="form-label">Цена за 1 литр, руб.</label><input type="number" class="form-input" id="pt-price" placeholder="450" step="1" value="450"></div>
      </div>
      <button class="btn-primary" onclick="calcPaint()">Рассчитать</button>
      <div id="pt-result"></div>
    </div>
  </div>
</main>

<main id="page-tile" class="page">
  <div class="max-w-4xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Плитка</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 05</div>
      <h2 class="text-2xl font-bold mb-2">Плитка</h2>
      <p class="text-sm text-gray-600 mb-6">Количество плитки с запасом</p>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
        <div><label class="form-label">Площадь, м²</label><input type="number" class="form-input" id="tl-a" placeholder="12" step="0.1"></div>
        <div><label class="form-label">Запас на подрезку, %</label><input type="number" class="form-input" id="tl-s" placeholder="10" value="10"></div>
        <div><label class="form-label">Длина плитки, см</label><input type="number" class="form-input" id="tl-l" placeholder="30" value="30"></div>
        <div><label class="form-label">Ширина плитки, см</label><input type="number" class="form-input" id="tl-w" placeholder="30" value="30"></div>
      </div>
      <div class="mb-6"><label class="form-label">Цена за 1 плитку, руб.</label><input type="number" class="form-input" id="tl-price" placeholder="120" step="0.01" value="120"></div>
      <button class="btn-primary" onclick="calcTile()">Рассчитать</button>
      <div id="tl-result"></div>
    </div>
  </div>
</main>

<main id="page-laminate" class="page">
  <div class="max-w-4xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Ламинат</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 06</div>
      <h2 class="text-2xl font-bold mb-2">Ламинат</h2>
      <p class="text-sm text-gray-600 mb-6">Количество пачек для пола</p>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
        <div><label class="form-label">Площадь пола, м²</label><input type="number" class="form-input" id="lm-a" placeholder="20" step="0.1"></div>
        <div><label class="form-label">Площадь в пачке, м²</label><input type="number" class="form-input" id="lm-p" placeholder="2.15" step="0.01" value="2.15"></div>
        <div><label class="form-label">Запас, %</label><input type="number" class="form-input" id="lm-s" placeholder="10" value="10"></div>
        <div><label class="form-label">Цена за 1 пачку, руб.</label><input type="number" class="form-input" id="lm-price" placeholder="1200" step="1" value="1200"></div>
      </div>
      <button class="btn-primary" onclick="calcLaminate()">Рассчитать</button>
      <div id="lm-result"></div>
    </div>
  </div>
</main>

<main id="page-areas" class="page">
  <div class="max-w-4xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Площади и объёмы</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 07</div>
      <h2 class="text-2xl font-bold mb-2">Площади и объёмы</h2>
      <p class="text-sm text-gray-600 mb-6">Стены, полы, кровля, котлованы</p>
      <div class="mb-4">
        <label class="form-label">Тип расчёта</label>
        <select class="form-input" id="area-type" onchange="updateAreaInputs()">
          <option value="walls">Площадь стен комнаты</option>
          <option value="floor">Площадь пола / потолка</option>
          <option value="roof">Площадь двускатной кровли</option>
          <option value="room">Объём помещения</option>
          <option value="pit">Объём котлована</option>
        </select>
      </div>
      <div id="area-inputs"></div>
      <button class="btn-primary mt-6" onclick="calcArea()">Рассчитать</button>
      <div id="area-result"></div>
    </div>
  </div>
</main>

<main id="page-estimate" class="page">
  <div class="max-w-5xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Смета</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 08</div>
      <h2 class="text-2xl font-bold mb-2">Смета</h2>
      <p class="text-sm text-gray-600 mb-6">Бюджет проекта</p>
      <div class="estimate-row" style="font-size: 0.6875rem; color: #999; text-transform: uppercase; letter-spacing: 0.05em; font-weight: 600; margin-bottom: 0.75rem;">
        <div>Наименование</div><div>Кол-во</div><div>Ед.</div><div>Цена, руб.</div><div>Сумма</div><div></div>
      </div>
      <div id="estimate-rows"></div>
      <button class="btn-secondary mt-3" onclick="addEstimateRow()">+ Добавить позицию</button>
      <div class="section-heading" style="margin-top: 1.5rem;">Работа и расходы</div>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
        <div><label class="form-label">Стоимость работ, руб.</label><input type="number" class="form-input" id="est-work" placeholder="50000" value="0"></div>
        <div><label class="form-label">Дополнительные расходы, руб.</label><input type="number" class="form-input" id="est-extra" placeholder="10000" value="0"></div>
      </div>
      <button class="btn-primary mt-6" onclick="calcEstimate()">Подсчитать итог</button>
      <div id="est-result"></div>
    </div>
  </div>
</main>

<main id="page-convert" class="page">
  <div class="max-w-4xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Единицы измерения</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 09</div>
      <h2 class="text-2xl font-bold mb-2">Перевод единиц</h2>
      <p class="text-sm text-gray-600 mb-6">Длина, площадь, объём, масса</p>
      <div class="mb-4">
        <label class="form-label">Тип величины</label>
        <select class="form-input" id="conv-type" onchange="updateConvUnits()">
          <option value="length">Длина</option>
          <option value="area">Площадь</option>
          <option value="volume">Объём</option>
          <option value="mass">Масса</option>
        </select>
      </div>
      <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
        <div><label class="form-label">Из</label><select class="form-input" id="conv-from"></select></div>
        <div><label class="form-label">В</label><select class="form-input" id="conv-to"></select></div>
      </div>
      <div class="mb-6"><label class="form-label">Значение</label><input type="number" class="form-input" id="conv-val" placeholder="100" value="1" step="any"></div>
      <button class="btn-primary" onclick="calcConvert()">Перевести</button>
      <div id="conv-result"></div>
    </div>
  </div>
</main>

<main id="page-geometry" class="page">
  <div class="max-w-4xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><a onclick="showPage('home')">Калькуляторы</a><span>/</span><span>Геометрия</span></div>
    <div class="bg-white rounded-lg p-6 border border-gray-200">
      <div class="text-xs text-gray-500 mb-2">Артикул: 10</div>
      <h2 class="text-2xl font-bold mb-2">Геометрия</h2>
      <p class="text-sm text-gray-600 mb-6">Углы крыши, диагонали, пропорции растворов</p>
      <div class="mb-4">
        <label class="form-label">Тип расчёта</label>
        <select class="form-input" id="geo-type" onchange="updateGeoInputs()">
          <option value="roof">Угол наклона крыши</option>
          <option value="diag">Диагональ фундамента</option>
          <option value="mix">Пропорции раствора</option>
        </select>
      </div>
      <div id="geo-inputs"></div>
      <button class="btn-primary mt-6" onclick="calcGeo()">Рассчитать</button>
      <div id="geo-result"></div>
    </div>
  </div>
</main>

<main id="page-cart" class="page">
  <div class="max-w-7xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><span>Корзина</span></div>
    <h2 class="text-2xl font-bold mb-6">Корзина</h2>
    <div id="cartContent"></div>
  </div>
</main>

<main id="page-history" class="page">
  <div class="max-w-5xl mx-auto px-4 py-6">
    <div class="breadcrumbs"><a onclick="showPage('home')">Главная</a><span>/</span><span>История расчётов</span></div>
    <div class="flex items-center justify-between mb-6">
      <div>
        <h2 class="text-2xl font-bold">История расчётов</h2>
        <p class="text-sm text-gray-600 mt-1">Все вычисления сохраняются локально</p>
      </div>
      <button class="btn-danger" id="clearHistoryBtn">Очистить</button>
    </div>
    <div id="history-list" class="space-y-2"></div>
  </div>
</main>

<div class="modal-overlay" id="confirmModal">
  <div class="modal-box">
    <div class="modal-title" id="modalTitle">Очистить историю?</div>
    <div class="modal-text" id="modalText">Все сохранённые расчёты будут удалены. Это действие нельзя отменить.</div>
    <div class="modal-actions">
      <button class="btn-secondary" onclick="closeModal()">Отмена</button>
      <button class="btn-danger" id="modalConfirmBtn" onclick="confirmClear()">Удалить</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
  // ===== МАТЕРИАЛЫ =====
  const defaultWallMaterials = {
    brick:    { name: 'Кирпич керамический', pricePerM3: 5500, pricePerM2: 2200, thickness: 0.38, unit: 'м³' },
    gasbeton: { name: 'Газобетон',           pricePerM3: 4200, pricePerM2: 1260, thickness: 0.30, unit: 'м³' },
    penoblock:{ name: 'Пеноблок',            pricePerM3: 3800, pricePerM2: 1140, thickness: 0.30, unit: 'м³' },
    brus:     { name: 'Брус',                pricePerM3: 14000, pricePerM2: 2800, thickness: 0.15, unit: 'м³' },
    frame:    { name: 'Каркасная стена',     pricePerM3: 0,    pricePerM2: 3200, thickness: 0.15, unit: 'м²' },
    sip:      { name: 'СИП-панели',          pricePerM3: 0,    pricePerM2: 2800, thickness: 0.174, unit: 'м²' },
    monolit:  { name: 'Монолит',             pricePerM3: 6500, pricePerM2: 1950, thickness: 0.20, unit: 'м³' }
  };

  let customMaterials = {};
  function loadCustomMaterials() {
    try { customMaterials = JSON.parse(localStorage.getItem('stroy_custom_materials') || '{}'); } catch (e) { customMaterials = {}; }
  }
  function saveCustomMaterials() {
    try { localStorage.setItem('stroy_custom_materials', JSON.stringify(customMaterials)); } catch (e) {}
  }
  function getAllMaterials() {
    return { ...defaultWallMaterials, ...customMaterials };
  }

  // ===== НАВИГАЦИЯ =====
  function showPage(id) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    const target = document.getElementById('page-' + id);
    if (target) target.classList.add('active');
    document.querySelectorAll('.nav-link').forEach(b => b.classList.toggle('active', b.dataset.nav === id));
    window.scrollTo({ top: 0, behavior: 'smooth' });
    if (id === 'history') renderHistory();
    if (id === 'cart') renderCart();
    if (id === 'areas') updateAreaInputs();
    if (id === 'convert') updateConvUnits();
    if (id === 'geometry') updateGeoInputs();
    if (id === 'plan') initEditor();
    if (id === 'estimate' && document.getElementById('estimate-rows').children.length === 0) {
      addEstimateRow(); addEstimateRow(); addEstimateRow();
    }
  }

  // ===== ФОРМАТИРОВАНИЕ =====
  function formatNumber(n, digits = 2) {
    if (!isFinite(n)) return '0';
    if (Math.abs(n) >= 1000) return n.toLocaleString('ru-RU', { maximumFractionDigits: digits });
    if (Math.abs(n) < 0.01 && n !== 0) return n.toExponential(2);
    return n.toFixed(digits).replace(/\.?0+$/, '');
  }
  function formatMoney(n) { return Math.round(n).toLocaleString('ru-RU') + ' руб.'; }

  // ===== ТОСТ =====
  let toastTimer = null;
  function showToast(text) {
    const toast = document.getElementById('toast');
    toast.textContent = text;
    toast.classList.add('show');
    if (toastTimer) clearTimeout(toastTimer);
    toastTimer = setTimeout(() => toast.classList.remove('show'), 2500);
  }

  // ===== МОДАЛКА =====
  let modalAction = null;
  function openModal(title, text, action) {
    document.getElementById('modalTitle').textContent = title;
    document.getElementById('modalText').textContent = text;
    modalAction = action;
    document.getElementById('modalConfirmBtn').textContent = 'Удалить';
    document.getElementById('confirmModal').classList.add('show');
    document.body.style.overflow = 'hidden';
  }
  function closeModal() {
    document.getElementById('confirmModal').classList.remove('show');
    document.body.style.overflow = '';
    modalAction = null;
  }
  function confirmClear() {
    if (modalAction) modalAction();
    closeModal();
  }
  document.getElementById('confirmModal').addEventListener('click', (e) => {
    if (e.target.id === 'confirmModal') closeModal();
  });
  document.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') closeModal();
  });

  // ===== ИСТОРИЯ =====
  function saveToHistory(type, title, summary) {
    try {
      const history = JSON.parse(localStorage.getItem('stroy_history') || '[]');
      history.unshift({ type, title, summary, date: new Date().toLocaleString('ru-RU', { day: '2-digit', month: 'short', hour: '2-digit', minute: '2-digit' }) });
      if (history.length > 50) history.pop();
      localStorage.setItem('stroy_history', JSON.stringify(history));
    } catch (e) {}
  }
  function renderHistory() {
    const list = document.getElementById('history-list');
    if (!list) return;
    let history = [];
    try { history = JSON.parse(localStorage.getItem('stroy_history') || '[]'); } catch (e) {}
    if (history.length === 0) {
      list.innerHTML = `<div class="bg-white border border-gray-200 rounded-lg p-12 text-center"><div class="text-sm text-gray-500 mb-1">История пуста</div><div class="text-xs text-gray-400">Выполните первый расчёт — он появится здесь</div></div>`;
      return;
    }
    list.innerHTML = history.map(h => `
      <div class="history-item">
        <span class="history-type">${h.title}</span>
        <span class="history-text">${h.summary}</span>
        <span class="history-date">${h.date}</span>
      </div>`).join('');
  }

  // ===== КОРЗИНА =====
  let cart = [];
  function loadCart() {
    try { cart = JSON.parse(localStorage.getItem('stroy_cart') || '[]'); } catch (e) { cart = []; }
  }
  function saveCart() {
    try { localStorage.setItem('stroy_cart', JSON.stringify(cart)); updateCartCount(); } catch (e) {}
  }
  function updateCartCount() {
    const countEl = document.getElementById('cartCount');
    const total = cart.reduce((sum, item) => sum + item.qty, 0);
    if (total > 0) { countEl.textContent = total; countEl.classList.remove('hidden'); }
    else { countEl.classList.add('hidden'); }
  }
  function addToCart(item) {
    const existing = cart.find(c => c.id === item.id);
    if (existing) existing.qty += 1;
    else cart.push({ ...item, qty: 1 });
    saveCart();
    showToast('Добавлено в корзину');
  }
  function removeFromCart(id) {
    cart = cart.filter(c => c.id !== id);
    saveCart();
    renderCart();
  }
  function updateCartQty(id, delta) {
    const item = cart.find(c => c.id === id);
    if (!item) return;
    item.qty += delta;
    if (item.qty <= 0) { removeFromCart(id); return; }
    saveCart();
    renderCart();
  }
  function clearCart() {
    openModal('Очистить корзину?', 'Все товары будут удалены.', () => {
      cart = [];
      saveCart();
      renderCart();
      showToast('Корзина очищена');
    });
  }
  function renderCart() {
    const content = document.getElementById('cartContent');
    if (!content) return;
    if (cart.length === 0) {
      content.innerHTML = `<div class="bg-white border border-gray-200 rounded-lg p-12 text-center">
        <svg width="64" height="64" viewBox="0 0 24 24" fill="none" stroke="#d1d5db" stroke-width="1.5" style="margin: 0 auto 1rem;"><circle cx="9" cy="21" r="1"/><circle cx="20" cy="21" r="1"/><path d="M1 1h4l2.68 13.39a2 2 0 0 0 2 1.61h9.72a2 2 0 0 0 2-1.61L23 6H6"/></svg>
        <div class="text-base font-semibold mb-1">Корзина пуста</div>
        <div class="text-sm text-gray-500 mb-4">Выполните расчёт и добавьте результат в корзину</div>
        <button class="btn-secondary" onclick="showPage('home')">Перейти к калькуляторам</button>
      </div>`;
      return;
    }
    let totalItems = 0, totalPrice = 0;
    const itemsHtml = cart.map(item => {
      const itemTotal = item.price * item.qty;
      totalItems += item.qty;
      totalPrice += itemTotal;
      return `<div class="cart-item">
        <div class="cart-item-img">${item.icon || ''}</div>
        <div class="cart-item-info">
          <div class="cart-item-num">Артикул: ${item.article}</div>
          <div class="cart-item-title">${item.title}</div>
          <div class="cart-item-desc">${item.desc}</div>
          <div class="cart-item-desc" style="margin-top: 0.25rem; color: #999;">${item.qty} ${item.unit} × ${item.price.toLocaleString('ru-RU')} руб.</div>
        </div>
        <div class="cart-item-controls">
          <div class="cart-item-price">${itemTotal.toLocaleString('ru-RU')} руб.</div>
          <div class="qty-control">
            <button class="qty-btn" onclick="updateCartQty('${item.id}', -1)">−</button>
            <div class="qty-value">${item.qty}</div>
            <button class="qty-btn" onclick="updateCartQty('${item.id}', 1)">+</button>
          </div>
          <button class="cart-item-remove" onclick="removeFromCart('${item.id}')">Удалить</button>
        </div>
      </div>`;
    }).join('');
    content.innerHTML = `<div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
      <div class="lg:col-span-2 space-y-3">
        <div class="flex items-center justify-between mb-2">
          <div class="text-sm text-gray-600">${totalItems} ${totalItems === 1 ? 'товар' : totalItems < 5 ? 'товара' : 'товаров'} в корзине</div>
          <button class="btn-danger" onclick="clearCart()">Очистить корзину</button>
        </div>
        ${itemsHtml}
      </div>
      <div>
        <div class="cart-summary">
          <div class="cart-summary-title">Итого</div>
          <div class="cart-summary-row"><span>Товары (${totalItems})</span><span>${totalPrice.toLocaleString('ru-RU')} руб.</span></div>
          <div class="cart-summary-total">
            <span class="cart-summary-total-label">К оплате</span>
            <span class="cart-summary-total-value">${totalPrice.toLocaleString('ru-RU')} руб.</span>
          </div>
          <button class="btn-primary mt-4" onclick="checkout()">Оформить заказ</button>
        </div>
      </div>
    </div>`;
  }
  function checkout() {
    if (cart.length === 0) return;
    const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
    openModal('Заказ оформлен', `Сумма заказа: ${total.toLocaleString('ru-RU')} руб. Это демонстрационный режим.`, () => {
      cart = [];
      saveCart();
      renderCart();
      showToast('Заказ оформлен');
    });
    document.getElementById('modalConfirmBtn').textContent = 'OK';
  }

  // ===== РЕДАКТОР ПЛАНИРОВКИ =====
  const GRID_SIZE = 40;
  const METERS_PER_CELL = 0.5;
  const SVG_W = 800, SVG_H = 600;

  let editorWalls = [];
  let editorWallIdCounter = 0;
  let currentTool = 'draw';
  let drawStart = null;
  let mousePos = null;
  let selectedWallId = null;
  let defaultMaterialKey = 'brick';
  let defaultWallHeight = 2.7;
  let editorInitialized = false;
  let rafId = null;

  function initEditor() {
    if (!editorInitialized) {
      loadCustomMaterials();
      drawGrid();
      setupEditorEvents();
      editorInitialized = true;
    }
    updateMaterialSelect();
    renderWallsLayer();
    renderPreviewLayer();
    renderWallsPanel();
    updateStatusBar();
  }

  function drawGrid() {
    const gridLayer = document.getElementById('gridLayer');
    let html = '<rect x="0" y="0" width="' + SVG_W + '" height="' + SVG_H + '" fill="#fafafa"/>';
    for (let x = 0; x <= SVG_W; x += GRID_SIZE) {
      const isMajor = (x / GRID_SIZE) % 5 === 0;
      html += '<line x1="' + x + '" y1="0" x2="' + x + '" y2="' + SVG_H + '" stroke="' + (isMajor ? '#cbd5e1' : '#e5e7eb') + '" stroke-width="' + (isMajor ? 1 : 0.5) + '"/>';
    }
    for (let y = 0; y <= SVG_H; y += GRID_SIZE) {
      const isMajor = (y / GRID_SIZE) % 5 === 0;
      html += '<line x1="0" y1="' + y + '" x2="' + SVG_W + '" y2="' + y + '" stroke="' + (isMajor ? '#cbd5e1' : '#e5e7eb') + '" stroke-width="' + (isMajor ? 1 : 0.5) + '"/>';
    }
    for (let x = GRID_SIZE * 5; x <= SVG_W; x += GRID_SIZE * 5) {
      const m = (x / GRID_SIZE) * METERS_PER_CELL;
      html += '<text x="' + x + '" y="14" text-anchor="middle" fill="#94a3b8" font-size="10" font-family="Inter">' + m + ' м</text>';
    }
    gridLayer.innerHTML = html;
  }

  function updateMaterialSelect() {
    const sel = document.getElementById('defaultMaterial');
    if (!sel) return;
    const all = getAllMaterials();
    let html = '<optgroup label="Стандартные">';
    Object.keys(defaultWallMaterials).forEach(k => {
      html += '<option value="' + k + '"' + (k === defaultMaterialKey ? ' selected' : '') + '>' + defaultWallMaterials[k].name + '</option>';
    });
    html += '</optgroup>';
    const customKeys = Object.keys(customMaterials);
    if (customKeys.length > 0) {
      html += '<optgroup label="Мои материалы">';
      customKeys.forEach(k => {
        html += '<option value="' + k + '"' + (k === defaultMaterialKey ? ' selected' : '') + '>' + customMaterials[k].name + '</option>';
      });
      html += '</optgroup>';
    }
    sel.innerHTML = html;
  }

  function updateDefaultMaterial() {
    defaultMaterialKey = document.getElementById('defaultMaterial').value;
  }

  function updateDefaultHeight() {
    defaultWallHeight = parseFloat(document.getElementById('defaultHeight').value) || 2.7;
  }

  function setTool(tool) {
    currentTool = tool;
    document.querySelectorAll('.tool-btn').forEach(b => {
      if (b.id && b.id.startsWith('tool-')) {
        b.classList.toggle('active', b.id === 'tool-' + tool);
      }
    });
    const canvas = document.getElementById('editorCanvas');
    canvas.classList.remove('mode-draw', 'mode-select', 'mode-delete');
    canvas.classList.add('mode-' + tool);
    drawStart = null;
    selectedWallId = null;
    renderWallsLayer();
    renderPreviewLayer();
    renderWallsPanel();
    updateStatusBar();
  }

  function updateStatusBar() {
    const statusText = document.getElementById('statusText');
    const statusDot = document.getElementById('statusDot');
    const toolNames = { draw: 'Рисование стены', select: 'Выбор стены', delete: 'Удаление стены' };
    if (statusText) {
      let text = 'Инструмент: ' + toolNames[currentTool];
      if (currentTool === 'draw' && drawStart) {
        text += ' · Кликните для завершения стены';
      }
      statusText.textContent = text;
    }
    if (statusDot) {
      statusDot.classList.toggle('active', currentTool === 'draw');
    }
  }

  function snapToGrid(v) {
    return Math.round(v / GRID_SIZE) * GRID_SIZE;
  }

  function getSvgPoint(evt) {
    const svg = document.getElementById('editorSvg');
    const rect = svg.getBoundingClientRect();
    const scaleX = SVG_W / rect.width;
    const scaleY = SVG_H / rect.height;
    const x = (evt.clientX - rect.left) * scaleX;
    const y = (evt.clientY - rect.top) * scaleY;
    return {
      x: snapToGrid(Math.max(0, Math.min(SVG_W, x))),
      y: snapToGrid(Math.max(0, Math.min(SVG_H, y)))
    };
  }

  function setupEditorEvents() {
    const svg = document.getElementById('editorSvg');
    if (svg.dataset.bound) return;
    svg.dataset.bound = 'true';

    // Mouse move для превью
    svg.addEventListener('mousemove', (e) => {
      mousePos = getSvgPoint(e);
      schedulePreviewRender();
    });

    svg.addEventListener('mouseleave', () => {
      mousePos = null;
      schedulePreviewRender();
    });

    // Touch events для мобильных
    svg.addEventListener('touchmove', (e) => {
      e.preventDefault();
      if (e.touches.length > 0) {
        const touch = e.touches[0];
        mousePos = getSvgPoint(touch);
        schedulePreviewRender();
      }
    }, { passive: false });

    svg.addEventListener('touchend', (e) => {
      e.preventDefault();
      if (mousePos) {
        handleCanvasClick(mousePos);
      }
    });

    // Click
    svg.addEventListener('click', (e) => {
      const pt = getSvgPoint(e);
      handleCanvasClick(pt);
    });
  }

  function handleCanvasClick(pt) {
    if (currentTool === 'draw') {
      if (!drawStart) {
        drawStart = { x: pt.x, y: pt.y };
        showToast('Начало стены задано. Кликните для завершения.');
        renderPreviewLayer();
        updateStatusBar();
      } else {
        if (pt.x === drawStart.x && pt.y === drawStart.y) {
          drawStart = null;
          renderPreviewLayer();
          updateStatusBar();
          return;
        }
        editorWallIdCounter++;
        editorWalls.push({
          id: editorWallIdCounter,
          x1: drawStart.x, y1: drawStart.y,
          x2: pt.x, y2: pt.y,
          material: defaultMaterialKey,
          height: defaultWallHeight
        });
        drawStart = null;
        renderWallsLayer();
        renderPreviewLayer();
        renderWallsPanel();
        showToast('Стена добавлена: ' + formatNumber(wallLengthM(editorWalls[editorWalls.length - 1]), 2) + ' м');
      }
    } else if (currentTool === 'delete') {
      const wall = findWallAt(pt.x, pt.y);
      if (wall) {
        editorWalls = editorWalls.filter(w => w.id !== wall.id);
        renderWallsLayer();
        renderWallsPanel();
        showToast('Стена удалена');
      } else {
        showToast('Кликните по стене для удаления');
      }
    } else if (currentTool === 'select') {
      const wall = findWallAt(pt.x, pt.y);
      selectedWallId = wall ? wall.id : null;
      renderWallsLayer();
      renderWallsPanel();
    }
  }

  function schedulePreviewRender() {
    if (rafId) cancelAnimationFrame(rafId);
    rafId = requestAnimationFrame(() => {
      renderPreviewLayer();
      rafId = null;
    });
  }

  function findWallAt(x, y) {
    const threshold = 12;
    for (let i = editorWalls.length - 1; i >= 0; i--) {
      const w = editorWalls[i];
      const dist = distanceToSegment(x, y, w.x1, w.y1, w.x2, w.y2);
      if (dist < threshold) return w;
    }
    return null;
  }

  function distanceToSegment(px, py, x1, y1, x2, y2) {
    const dx = x2 - x1, dy = y2 - y1;
    const lenSq = dx * dx + dy * dy;
    if (lenSq === 0) return Math.hypot(px - x1, py - y1);
    let t = ((px - x1) * dx + (py - y1) * dy) / lenSq;
    t = Math.max(0, Math.min(1, t));
    const cx = x1 + t * dx, cy = y1 + t * dy;
    return Math.hypot(px - cx, py - cy);
  }

  function wallLengthM(wall) {
    const dxPx = wall.x2 - wall.x1;
    const dyPx = wall.y2 - wall.y1;
    const lenPx = Math.hypot(dxPx, dyPx);
    return (lenPx / GRID_SIZE) * METERS_PER_CELL;
  }

  function calcWallCost(wall) {
    const all = getAllMaterials();
    const mat = all[wall.material];
    if (!mat) return { price: 0, matName: '—', area: 0 };
    const lenM = wallLengthM(wall);
    const area = lenM * wall.height;
    let price = 0;
    if (mat.pricePerM3 > 0) {
      price = area * mat.thickness * mat.pricePerM3;
    } else if (mat.pricePerM2 > 0) {
      price = area * mat.pricePerM2;
    } else if (mat.pricePerPcs > 0 && mat.pcsPerM2 > 0) {
      price = Math.ceil(area * mat.pcsPerM2) * mat.pricePerPcs;
    }
    return { price, matName: mat.name, area };
  }

  function renderWallsLayer() {
    const layer = document.getElementById('wallsLayer');
    if (!layer) return;
    let html = '';
    editorWalls.forEach(w => {
      const isSelected = w.id === selectedWallId;
      const color = isSelected ? '#ff6600' : '#1a1a1a';
      const width = isSelected ? 8 : 6;
      html += '<line x1="' + w.x1 + '" y1="' + w.y1 + '" x2="' + w.x2 + '" y2="' + w.y2 + '" stroke="' + color + '" stroke-width="' + width + '" stroke-linecap="round"/>';
      html += '<circle cx="' + w.x1 + '" cy="' + w.y1 + '" r="5" fill="' + color + '"/>';
      html += '<circle cx="' + w.x2 + '" cy="' + w.y2 + '" r="5" fill="' + color + '"/>';
      const midX = (w.x1 + w.x2) / 2;
      const midY = (w.y1 + w.y2) / 2;
      const lenM = wallLengthM(w);
      const angle = Math.atan2(w.y2 - w.y1, w.x2 - w.x1) * 180 / Math.PI;
      let rot = angle;
      if (rot > 90) rot -= 180;
      if (rot < -90) rot += 180;
      html += '<text x="' + midX + '" y="' + (midY - 10) + '" text-anchor="middle" fill="' + color + '" font-size="12" font-weight="600" font-family="Inter" transform="rotate(' + rot + ' ' + midX + ' ' + (midY - 10) + ')">' + formatNumber(lenM, 2) + ' м</text>';
    });
    layer.innerHTML = html;
    updateEditorInfo();
  }

  function renderPreviewLayer() {
    const layer = document.getElementById('previewLayer');
    if (!layer) return;
    let html = '';
    if (currentTool === 'draw' && drawStart) {
      // Точка начала
      html += '<circle cx="' + drawStart.x + '" cy="' + drawStart.y + '" r="7" fill="#ff6600" opacity="0.9"/>';
      html += '<circle cx="' + drawStart.x + '" cy="' + drawStart.y + '" r="12" fill="none" stroke="#ff6600" stroke-width="2" opacity="0.4"/>';

      if (mousePos) {
        const dx = mousePos.x - drawStart.x;
        const dy = mousePos.y - drawStart.y;
        const lenPx = Math.hypot(dx, dy);
        const lenM = (lenPx / GRID_SIZE) * METERS_PER_CELL;

        // Линия превью
        html += '<line x1="' + drawStart.x + '" y1="' + drawStart.y + '" x2="' + mousePos.x + '" y2="' + mousePos.y + '" stroke="#ff6600" stroke-width="6" stroke-linecap="round" stroke-dasharray="8,6" opacity="0.7"/>';

        // Точка конца
        html += '<circle cx="' + mousePos.x + '" cy="' + mousePos.y + '" r="6" fill="#ff6600" opacity="0.8"/>';

        // Подпись длины
        const midX = (drawStart.x + mousePos.x) / 2;
        const midY = (drawStart.y + mousePos.y) / 2;
        html += '<rect x="' + (midX - 30) + '" y="' + (midY - 28) + '" width="60" height="20" rx="4" fill="#ff6600" opacity="0.95"/>';
        html += '<text x="' + midX + '" y="' + (midY - 14) + '" text-anchor="middle" fill="#ffffff" font-size="12" font-weight="700" font-family="Inter">' + formatNumber(lenM, 2) + ' м</text>';
      }
    }
    layer.innerHTML = html;
  }

  function updateEditorInfo() {
    const countEl = document.getElementById('wallsCountInfo');
    const lenEl = document.getElementById('totalLengthInfo');
    if (countEl) countEl.textContent = editorWalls.length;
    if (lenEl) {
      const totalLen = editorWalls.reduce((s, w) => s + wallLengthM(w), 0);
      lenEl.textContent = formatNumber(totalLen, 2) + ' м';
    }
  }

  function renderWallsPanel() {
    const list = document.getElementById('wallsPanelList');
    const label = document.getElementById('wallsCountLabel');
    if (!list) return;
    if (label) label.textContent = '(' + editorWalls.length + ')';

    if (editorWalls.length === 0) {
      list.innerHTML = '<div class="text-center p-6 text-xs text-gray-500 bg-gray-50 rounded border border-dashed border-gray-300">Нарисуйте первую стену кликами на сетке</div>';
      document.getElementById('editorSummary').style.display = 'none';
      document.getElementById('addToCartBtn').style.display = 'none';
      return;
    }

    const all = getAllMaterials();
    list.innerHTML = editorWalls.map((w, idx) => {
      const lenM = wallLengthM(w);
      const area = lenM * w.height;
      const { price, matName } = calcWallCost(w);
      const isSelected = w.id === selectedWallId;

      let matOptions = '<optgroup label="Стандартные">';
      Object.keys(defaultWallMaterials).forEach(k => {
        matOptions += '<option value="' + k + '"' + (k === w.material ? ' selected' : '') + '>' + defaultWallMaterials[k].name + '</option>';
      });
      matOptions += '</optgroup>';
      const customKeys = Object.keys(customMaterials);
      if (customKeys.length > 0) {
        matOptions += '<optgroup label="Мои материалы">';
        customKeys.forEach(k => {
          matOptions += '<option value="' + k + '"' + (k === w.material ? ' selected' : '') + '>' + customMaterials[k].name + '</option>';
        });
        matOptions += '</optgroup>';
      }

      return '<div class="wall-item ' + (isSelected ? 'selected' : '') + '" onclick="selectWall(' + w.id + ')">' +
        '<div class="wall-item-header">' +
          '<div class="wall-item-title">Стена ' + (idx + 1) + '</div>' +
          '<button class="wall-item-del" onclick="event.stopPropagation(); deleteWall(' + w.id + ')">×</button>' +
        '</div>' +
        '<div class="wall-item-info">' +
          'Длина: ' + formatNumber(lenM, 2) + ' м · Высота: ' + w.height + ' м · Площадь: ' + formatNumber(area, 2) + ' м²<br>' +
          'Материал: ' + matName +
        '</div>' +
        '<div class="grid grid-cols-2 gap-2 mt-2">' +
          '<select class="form-input" style="padding: 0.4rem 0.5rem; font-size: 0.75rem;" onchange="event.stopPropagation(); changeWallMaterial(' + w.id + ', this.value)">' +
            matOptions +
          '</select>' +
          '<input type="number" class="form-input" style="padding: 0.4rem 0.5rem; font-size: 0.75rem;" value="' + w.height + '" step="0.1" min="0.1" placeholder="Высота, м" onclick="event.stopPropagation()" onchange="event.stopPropagation(); changeWallHeight(' + w.id + ', this.value)">' +
        '</div>' +
        '<div class="wall-item-price">' + formatMoney(price) + '</div>' +
      '</div>';
    }).join('');

    let totalPrice = 0, totalArea = 0, totalLen = 0;
    editorWalls.forEach(w => {
      const lenM = wallLengthM(w);
      const { price, area } = calcWallCost(w);
      totalPrice += price;
      totalArea += area;
      totalLen += lenM;
    });
    document.getElementById('sumWalls').textContent = editorWalls.length;
    document.getElementById('sumLength').textContent = formatNumber(totalLen, 2) + ' м';
    document.getElementById('sumArea').textContent = formatNumber(totalArea, 2) + ' м²';
    document.getElementById('sumPrice').textContent = formatMoney(totalPrice);
    document.getElementById('editorSummary').style.display = '';
    document.getElementById('addToCartBtn').style.display = '';
  }

  function selectWall(id) {
    selectedWallId = selectedWallId === id ? null : id;
    renderWallsLayer();
    renderWallsPanel();
  }

  function deleteWall(id) {
    editorWalls = editorWalls.filter(w => w.id !== id);
    if (selectedWallId === id) selectedWallId = null;
    renderWallsLayer();
    renderWallsPanel();
  }

  function changeWallMaterial(id, matKey) {
    const w = editorWalls.find(w => w.id === id);
    if (w) {
      w.material = matKey;
      renderWallsLayer();
      renderWallsPanel();
    }
  }

  function changeWallHeight(id, h) {
    const w = editorWalls.find(w => w.id === id);
    if (w) {
      w.height = parseFloat(h) || 2.7;
      renderWallsLayer();
      renderWallsPanel();
    }
  }

  function clearAllWalls() {
    if (editorWalls.length === 0) {
      showToast('План уже пуст');
      return;
    }
    openModal('Очистить план?', 'Все нарисованные стены будут удалены.', () => {
      editorWalls = [];
      selectedWallId = null;
      drawStart = null;
      renderWallsLayer();
      renderPreviewLayer();
      renderWallsPanel();
      showToast('План очищен');
    });
  }

  function addPlanToCart() {
    if (editorWalls.length === 0) return;
    let totalPrice = 0, totalArea = 0, totalLen = 0;
    const details = [];
    editorWalls.forEach((w, idx) => {
      const lenM = wallLengthM(w);
      const { price, matName, area } = calcWallCost(w);
      totalPrice += price;
      totalArea += area;
      totalLen += lenM;
      details.push('Стена ' + (idx + 1) + ': ' + formatNumber(lenM, 2) + ' м × ' + w.height + ' м (' + matName + ')');
    });
    addToCart({
      id: 'plan-' + Date.now(),
      article: '11',
      title: 'План помещения (' + editorWalls.length + ' стен)',
      desc: details.join(' · '),
      icon: '<svg viewBox="0 0 120 120" fill="none"><rect x="25" y="30" width="70" height="60" fill="none" stroke="#ff6600" stroke-width="2.5"/><line x1="60" y1="30" x2="60" y2="90" stroke="#ff6600" stroke-width="1.5"/><line x1="25" y1="60" x2="95" y2="60" stroke="#ff6600" stroke-width="1.5"/></svg>',
      price: totalPrice,
      qty: 1,
      unit: 'заказ'
    });
    saveToHistory('План', 'План помещения', editorWalls.length + ' стен · ' + formatNumber(totalArea, 2) + ' м² · ' + formatMoney(totalPrice));
  }

  // ===== ОСТАЛЬНЫЕ КАЛЬКУЛЯТОРЫ =====
  function calcBrick() {
    const h = parseFloat(document.getElementById('brick-h').value);
    const l = parseFloat(document.getElementById('brick-l').value);
    const t = parseInt(document.getElementById('brick-t').value);
    const price = parseFloat(document.getElementById('brick-price').value) || 0;
    if (!h || !l) { alert('Заполните все поля'); return; }
    const area = h * l;
    const perM2 = { '12': 51, '25': 102, '38': 153, '51': 204 };
    const count = Math.ceil(area * perM2[t] * 1.05);
    const total = count * price;
    const priceHtml = price > 0 ? '<div class="result-price"><span class="result-price-label">Стоимость</span><span class="result-price-value">' + formatMoney(total) + '</span></div>' : '';
    showResult('brick-result', '<div class="result-card"><div class="result-label">Количество кирпичей</div><div class="result-value">' + count + '<span class="result-unit">шт.</span></div><div class="result-detail">Площадь стены: ' + area.toFixed(2) + ' м² · Кладка: ' + t + ' см · Запас: 5%</div>' + priceHtml + '</div>', 'Кирпич', 'Кирпич', count + ' шт · ' + area.toFixed(2) + ' м²' + (price > 0 ? ' · ' + formatMoney(total) : ''));
  }

  function calcConcrete() {
    const l = parseFloat(document.getElementById('conc-l').value);
    const w = parseFloat(document.getElementById('conc-w').value);
    const h = parseFloat(document.getElementById('conc-h').value);
    const price = parseFloat(document.getElementById('conc-price').value) || 0;
    if (!l || !w || !h) { alert('Заполните все поля'); return; }
    const vol = l * w * h;
    const weight = vol * 2400;
    const total = vol * price;
    const priceHtml = price > 0 ? '<div class="result-price"><span class="result-price-label">Стоимость</span><span class="result-price-value">' + formatMoney(total) + '</span></div>' : '';
    showResult('conc-result', '<div class="result-card"><div class="result-label">Объём бетона</div><div class="result-value">' + formatNumber(vol) + '<span class="result-unit">м³</span></div><div class="result-detail">Масса: ' + Math.round(weight).toLocaleString('ru-RU') + ' кг · Размер: ' + l + '×' + w + '×' + h + ' м</div>' + priceHtml + '</div>', 'Бетон', 'Бетон', formatNumber(vol) + ' м³' + (price > 0 ? ' · ' + formatMoney(total) : ''));
  }

  function calcWallpaper() {
    const p = parseFloat(document.getElementById('wp-p').value);
    const h = parseFloat(document.getElementById('wp-h').value);
    const rw = parseFloat(document.getElementById('wp-rw').value);
    const rl = parseFloat(document.getElementById('wp-rl').value);
    const price = parseFloat(document.getElementById('wp-price').value) || 0;
    if (!p || !h || !rw || !rl) { alert('Заполните все поля'); return; }
    const strips = Math.ceil(p / rw);
    const stripsPerRoll = Math.floor(rl / h);
    const rolls = Math.ceil(strips / stripsPerRoll);
    const total = rolls * price;
    const priceHtml = price > 0 ? '<div class="result-price"><span class="result-price-label">Стоимость</span><span class="result-price-value">' + formatMoney(total) + '</span></div>' : '';
    showResult('wp-result', '<div class="result-card"><div class="result-label">Количество рулонов</div><div class="result-value">' + rolls + '<span class="result-unit">шт.</span></div><div class="result-detail">Полос: ' + strips + ' по ' + h + ' м · Рулон: ' + rw + '×' + rl + ' м</div>' + priceHtml + '</div>', 'Обои', 'Обои', rolls + ' рулонов · периметр ' + p + ' м' + (price > 0 ? ' · ' + formatMoney(total) : ''));
  }

  function calcPaint() {
    const a = parseFloat(document.getElementById('pt-a').value);
    const l = parseFloat(document.getElementById('pt-l').value);
    const r = parseFloat(document.getElementById('pt-r').value);
    const price = parseFloat(document.getElementById('pt-price').value) || 0;
    if (!a || !l || !r) { alert('Заполните все поля'); return; }
    const totalG = a * r * l;
    const liters = totalG / 1000;
    const total = liters * price;
    const priceHtml = price > 0 ? '<div class="result-price"><span class="result-price-label">Стоимость</span><span class="result-price-value">' + formatMoney(total) + '</span></div>' : '';
    showResult('pt-result', '<div class="result-card"><div class="result-label">Расход краски</div><div class="result-value">' + formatNumber(liters) + '<span class="result-unit">л</span></div><div class="result-detail">Площадь: ' + a + ' м² · Слоёв: ' + l + ' · Расход: ' + r + ' г/м²</div>' + priceHtml + '</div>', 'Краска', 'Краска', formatNumber(liters) + ' л · ' + a + ' м² · ' + l + ' слоёв' + (price > 0 ? ' · ' + formatMoney(total) : ''));
  }

  function calcTile() {
    const a = parseFloat(document.getElementById('tl-a').value);
    const s = parseFloat(document.getElementById('tl-s').value);
    const l = parseFloat(document.getElementById('tl-l').value);
    const w = parseFloat(document.getElementById('tl-w').value);
    const price = parseFloat(document.getElementById('tl-price').value) || 0;
    if (!a || !s || !l || !w) { alert('Заполните все поля'); return; }
    const tileArea = (l * w) / 10000;
    const count = Math.ceil((a * (1 + s/100)) / tileArea);
    const total = count * price;
    const priceHtml = price > 0 ? '<div class="result-price"><span class="result-price-label">Стоимость</span><span class="result-price-value">' + formatMoney(total) + '</span></div>' : '';
    showResult('tl-result', '<div class="result-card"><div class="result-label">Количество плиток</div><div class="result-value">' + count + '<span class="result-unit">шт.</span></div><div class="result-detail">Площадь: ' + a + ' м² · Плитка: ' + l + '×' + w + ' см · Запас: ' + s + '%</div>' + priceHtml + '</div>', 'Плитка', 'Плитка', count + ' шт · ' + a + ' м² · запас ' + s + '%' + (price > 0 ? ' · ' + formatMoney(total) : ''));
  }

  function calcLaminate() {
    const a = parseFloat(document.getElementById('lm-a').value);
    const p = parseFloat(document.getElementById('lm-p').value);
    const s = parseFloat(document.getElementById('lm-s').value);
    const price = parseFloat(document.getElementById('lm-price').value) || 0;
    if (!a || !p || !s) { alert('Заполните все поля'); return; }
    const packs = Math.ceil((a * (1 + s/100)) / p);
    const total = packs * price;
    const priceHtml = price > 0 ? '<div class="result-price"><span class="result-price-label">Стоимость</span><span class="result-price-value">' + formatMoney(total) + '</span></div>' : '';
    showResult('lm-result', '<div class="result-card"><div class="result-label">Количество пачек</div><div class="result-value">' + packs + '<span class="result-unit">шт.</span></div><div class="result-detail">Площадь пола: ' + a + ' м² · В пачке: ' + p + ' м² · Запас: ' + s + '%</div>' + priceHtml + '</div>', 'Ламинат', 'Ламинат', packs + ' пачек · ' + a + ' м² · запас ' + s + '%' + (price > 0 ? ' · ' + formatMoney(total) : ''));
  }

  function updateAreaInputs() {
    const type = document.getElementById('area-type').value;
    const box = document.getElementById('area-inputs');
    const configs = {
      walls: [
        { id: 'ar-l', label: 'Длина комнаты, м', ph: '5' },
        { id: 'ar-w', label: 'Ширина комнаты, м', ph: '4' },
        { id: 'ar-h', label: 'Высота потолка, м', ph: '2.7' },
        { id: 'ar-wnd', label: 'Площадь окон и дверей, м²', ph: '4', val: '4' }
      ],
      floor: [{ id: 'ar-l', label: 'Длина, м', ph: '5' }, { id: 'ar-w', label: 'Ширина, м', ph: '4' }],
      roof: [
        { id: 'ar-l', label: 'Длина дома, м', ph: '10' },
        { id: 'ar-w', label: 'Ширина дома, м', ph: '8' },
        { id: 'ar-h', label: 'Высота конька, м', ph: '3' },
        { id: 'ar-ov', label: 'Свесы, м', ph: '0.5', val: '0.5' }
      ],
      room: [
        { id: 'ar-l', label: 'Длина, м', ph: '5' },
        { id: 'ar-w', label: 'Ширина, м', ph: '4' },
        { id: 'ar-h', label: 'Высота, м', ph: '2.7' }
      ],
      pit: [
        { id: 'ar-l', label: 'Длина по верху, м', ph: '10' },
        { id: 'ar-w', label: 'Ширина по верху, м', ph: '8' },
        { id: 'ar-lb', label: 'Длина по дну, м', ph: '8' },
        { id: 'ar-wb', label: 'Ширина по дну, м', ph: '6' },
        { id: 'ar-h', label: 'Глубина, м', ph: '2' }
      ]
    };
    box.innerHTML = '<div class="grid grid-cols-1 md:grid-cols-2 gap-4">' +
      configs[type].map(c => '<div><label class="form-label">' + c.label + '</label><input type="number" class="form-input" id="' + c.id + '" placeholder="' + c.ph + '" step="0.01"' + (c.val ? ' value="' + c.val + '"' : '') + '></div>').join('') + '</div>';
  }

  function calcArea() {
    const type = document.getElementById('area-type').value;
    const get = id => parseFloat(document.getElementById(id).value);
    let html = '', summary = '';
    if (type === 'walls') {
      const l = get('ar-l'), w = get('ar-w'), h = get('ar-h'), wnd = get('ar-wnd') || 0;
      if (!l || !w || !h) { alert('Заполните все поля'); return; }
      const perimeter = 2 * (l + w);
      const gross = perimeter * h;
      const net = gross - wnd;
      html = '<div class="result-card"><div class="result-label">Чистая площадь стен</div><div class="result-value">' + formatNumber(net) + '<span class="result-unit">м²</span></div><div class="result-detail">Периметр: ' + formatNumber(perimeter) + ' м · Общая: ' + formatNumber(gross) + ' м² · Вычтено: ' + wnd + ' м²</div></div>';
      summary = 'Стены: ' + formatNumber(net) + ' м²';
    } else if (type === 'floor') {
      const l = get('ar-l'), w = get('ar-w');
      if (!l || !w) { alert('Заполните все поля'); return; }
      const area = l * w;
      html = '<div class="result-card"><div class="result-label">Площадь</div><div class="result-value">' + formatNumber(area) + '<span class="result-unit">м²</span></div><div class="result-detail">Размер: ' + l + '×' + w + ' м</div></div>';
      summary = 'Пол: ' + formatNumber(area) + ' м²';
    } else if (type === 'roof') {
      const l = get('ar-l'), w = get('ar-w'), h = get('ar-h'), ov = get('ar-ov') || 0;
      if (!l || !w || !h) { alert('Заполните все поля'); return; }
      const halfW = w / 2 + ov;
      const slope = Math.sqrt(halfW * halfW + h * h);
      const total = (l + 2 * ov) * slope * 2;
      const angle = Math.atan(h / (w/2)) * 180 / Math.PI;
      html = '<div class="result-card"><div class="result-label">Площадь кровли (2 ската)</div><div class="result-value">' + formatNumber(total) + '<span class="result-unit">м²</span></div><div class="result-detail">Угол наклона: ' + formatNumber(angle, 1) + '° · Длина ската: ' + formatNumber(slope) + ' м</div></div>';
      summary = 'Кровля: ' + formatNumber(total) + ' м²';
    } else if (type === 'room') {
      const l = get('ar-l'), w = get('ar-w'), h = get('ar-h');
      if (!l || !w || !h) { alert('Заполните все поля'); return; }
      const vol = l * w * h;
      html = '<div class="result-card"><div class="result-label">Объём помещения</div><div class="result-value">' + formatNumber(vol) + '<span class="result-unit">м³</span></div><div class="result-detail">Площадь пола: ' + formatNumber(l*w) + ' м² · Размер: ' + l + '×' + w + '×' + h + ' м</div></div>';
      summary = 'Помещение: ' + formatNumber(vol) + ' м³';
    } else if (type === 'pit') {
      const lt = get('ar-l'), wt = get('ar-w'), lb = get('ar-lb'), wb = get('ar-wb'), h = get('ar-h');
      if (!lt || !wt || !lb || !wb || !h) { alert('Заполните все поля'); return; }
      const vol = (h / 6) * (lt * wt + lb * wb + (lt + lb) * (wt + wb));
      html = '<div class="result-card"><div class="result-label">Объём котлована</div><div class="result-value">' + formatNumber(vol) + '<span class="result-unit">м³</span></div><div class="result-detail">По формуле усечённой пирамиды · Глубина: ' + h + ' м</div></div>';
      summary = 'Котлован: ' + formatNumber(vol) + ' м³';
    }
    showResult('area-result', html, 'Площади', 'Площади', summary);
  }

  let estRowId = 0;
  function addEstimateRow() {
    estRowId++;
    const row = document.createElement('div');
    row.className = 'estimate-row';
    row.innerHTML = '<input type="text" placeholder="Наименование" class="est-name"><input type="number" placeholder="1" step="any" class="est-qty" value="1" oninput="updateEstimateRowSum(this)"><input type="text" placeholder="шт" class="est-unit" value="шт"><input type="number" placeholder="0" step="any" class="est-price" oninput="updateEstimateRowSum(this)"><input type="text" readonly class="est-sum" value="0" style="background: #f9fafb; color: #666;"><button class="remove-btn" onclick="this.parentElement.remove()">×</button>';
    document.getElementById('estimate-rows').appendChild(row);
  }
  function updateEstimateRowSum(input) {
    const row = input.closest('.estimate-row');
    const qty = parseFloat(row.querySelector('.est-qty').value) || 0;
    const price = parseFloat(row.querySelector('.est-price').value) || 0;
    row.querySelector('.est-sum').value = (qty * price).toLocaleString('ru-RU');
  }
  function calcEstimate() {
    const rows = document.querySelectorAll('#estimate-rows .estimate-row');
    let items = [], total = 0;
    rows.forEach(r => {
      const name = r.querySelector('.est-name').value || 'Без наименования';
      const qty = parseFloat(r.querySelector('.est-qty').value) || 0;
      const unit = r.querySelector('.est-unit').value || 'шт';
      const price = parseFloat(r.querySelector('.est-price').value) || 0;
      const sum = qty * price;
      if (qty > 0 && price > 0) { items.push({ name, qty, unit, price, sum }); total += sum; }
    });
    const work = parseFloat(document.getElementById('est-work').value) || 0;
    const extra = parseFloat(document.getElementById('est-extra').value) || 0;
    const grand = total + work + extra;
    if (items.length === 0 && work === 0 && extra === 0) { alert('Добавьте хотя бы одну позицию'); return; }
    const itemsHtml = items.map(i => '<div class="flex justify-between text-sm py-2" style="border-bottom: 1px solid #f5f5f5;"><div class="text-gray-700">' + i.name + ' <span class="text-gray-400">(' + i.qty + ' ' + i.unit + ' × ' + i.price.toLocaleString('ru-RU') + ' руб.)</span></div><div class="font-medium">' + i.sum.toLocaleString('ru-RU') + ' руб.</div></div>').join('');
    showResult('est-result', '<div class="result-card"><div class="result-label">Материалы</div>' + (itemsHtml || '<div class="text-sm text-gray-400">—</div>') + '<div class="flex justify-between text-sm py-2 mt-2" style="border-top: 1px solid #e5e5e5;"><span class="text-gray-600">Работа</span><span class="font-medium">' + work.toLocaleString('ru-RU') + ' руб.</span></div><div class="flex justify-between text-sm py-2"><span class="text-gray-600">Доп. расходы</span><span class="font-medium">' + extra.toLocaleString('ru-RU') + ' руб.</span></div><div class="result-price"><span class="result-price-label" style="font-size: 1rem; font-weight: 500;">Итого</span><span class="result-price-value" style="font-size: 1.75rem;">' + grand.toLocaleString('ru-RU') + ' руб.</span></div></div>', 'Смета', 'Смета', 'Итого: ' + grand.toLocaleString('ru-RU') + ' руб.');
  }

  const units = {
    length: { 'мм': 0.001, 'см': 0.01, 'дм': 0.1, 'м': 1, 'км': 1000, 'дюйм': 0.0254, 'фут': 0.3048, 'ярд': 0.9144, 'миля': 1609.344 },
    area: { 'мм²': 0.000001, 'см²': 0.0001, 'м²': 1, 'сотка': 100, 'га': 10000, 'км²': 1000000 },
    volume: { 'см³': 0.000001, 'мл': 0.000001, 'л': 0.001, 'дм³': 0.001, 'м³': 1 },
    mass: { 'мг': 0.000001, 'г': 0.001, 'кг': 1, 'ц': 100, 'т': 1000 }
  };
  function updateConvUnits() {
    const type = document.getElementById('conv-type').value;
    const list = Object.keys(units[type]);
    const fromSel = document.getElementById('conv-from');
    const toSel = document.getElementById('conv-to');
    fromSel.innerHTML = list.map(u => '<option value="' + u + '">' + u + '</option>').join('');
    toSel.innerHTML = list.map(u => '<option value="' + u + '">' + u + '</option>').join('');
    if (list.length > 1) toSel.value = list[1];
  }
  function calcConvert() {
    const type = document.getElementById('conv-type').value;
    const from = document.getElementById('conv-from').value;
    const to = document.getElementById('conv-to').value;
    const val = parseFloat(document.getElementById('conv-val').value);
    if (isNaN(val)) { alert('Введите число'); return; }
    const result = (val * units[type][from]) / units[type][to];
    showResult('conv-result', '<div class="result-card"><div class="result-label">Результат</div><div class="result-value">' + formatNumber(result, 4) + '<span class="result-unit">' + to + '</span></div><div class="result-detail">' + val + ' ' + from + ' = ' + formatNumber(result, 4) + ' ' + to + '</div></div>', 'Единицы', 'Единицы', val + ' ' + from + ' → ' + formatNumber(result, 4) + ' ' + to);
  }

  function updateGeoInputs() {
    const type = document.getElementById('geo-type').value;
    const box = document.getElementById('geo-inputs');
    const configs = {
      roof: [{ id: 'geo-w', label: 'Ширина дома, м', ph: '8', type: 'number' }, { id: 'geo-h', label: 'Высота конька, м', ph: '3', type: 'number' }],
      diag: [{ id: 'geo-a', label: 'Длина фундамента, м', ph: '10', type: 'number' }, { id: 'geo-b', label: 'Ширина фундамента, м', ph: '8', type: 'number' }],
      mix: [{ id: 'geo-cem', label: 'Цемент, кг', ph: '50', type: 'number' }, { id: 'geo-ratio', label: 'Пропорция (цемент:песок)', ph: '1:4', val: '1:4', type: 'text' }]
    };
    box.innerHTML = '<div class="grid grid-cols-1 md:grid-cols-2 gap-4">' +
      configs[type].map(c => '<div><label class="form-label">' + c.label + '</label><input type="' + c.type + '" class="form-input" id="' + c.id + '" placeholder="' + c.ph + '"' + (c.type === 'number' ? ' step="0.01"' : '') + (c.val ? ' value="' + c.val + '"' : '') + '></div>').join('') + '</div>';
  }
  function calcGeo() {
    const type = document.getElementById('geo-type').value;
    const get = id => parseFloat(document.getElementById(id).value);
    let html = '', summary = '';
    if (type === 'roof') {
      const w = get('geo-w'), h = get('geo-h');
      if (!w || !h) { alert('Заполните все поля'); return; }
      const halfW = w / 2;
      const slope = Math.sqrt(halfW * halfW + h * h);
      const angle = Math.atan(h / halfW) * 180 / Math.PI;
      html = '<div class="result-card"><div class="result-label">Угол наклона ската</div><div class="result-value">' + formatNumber(angle, 1) + '<span class="result-unit">°</span></div><div class="result-detail">Длина стропила: ' + formatNumber(slope) + ' м</div></div>';
      summary = 'Крыша: угол ' + formatNumber(angle, 1) + '°';
    } else if (type === 'diag') {
      const a = get('geo-a'), b = get('geo-b');
      if (!a || !b) { alert('Заполните все поля'); return; }
      const diag = Math.sqrt(a * a + b * b);
      html = '<div class="result-card"><div class="result-label">Диагональ фундамента</div><div class="result-value">' + formatNumber(diag) + '<span class="result-unit">м</span></div><div class="result-detail">a² + b² = c² · ' + a + '² + ' + b + '² = ' + formatNumber(a*a + b*b) + '</div></div>';
      summary = 'Диагональ: ' + formatNumber(diag) + ' м';
    } else if (type === 'mix') {
      const cem = get('geo-cem');
      const ratio = document.getElementById('geo-ratio').value;
      if (!cem || !ratio.includes(':')) { alert('Введите корректные данные'); return; }
      const parts = ratio.split(':').map(s => parseFloat(s.trim()));
      if (parts.length !== 2 || isNaN(parts[0]) || isNaN(parts[1])) { alert('Пропорция должна быть вида 1:4'); return; }
      const sand = cem * (parts[1] / parts[0]);
      const water = cem * 0.5;
      html = '<div class="result-card"><div class="result-label">Пропорция ' + ratio + '</div><div class="grid grid-cols-3 gap-3 mt-3"><div class="p-3 border border-gray-200 rounded-lg"><div class="text-xs text-gray-500">Цемент</div><div class="text-lg font-semibold mt-1">' + cem + ' кг</div></div><div class="p-3 border border-gray-200 rounded-lg"><div class="text-xs text-gray-500">Песок</div><div class="text-lg font-semibold mt-1">' + formatNumber(sand, 1) + ' кг</div></div><div class="p-3 border border-gray-200 rounded-lg"><div class="text-xs text-gray-500">Вода</div><div class="text-lg font-semibold mt-1">' + formatNumber(water, 1) + ' л</div></div></div></div>';
      summary = 'Раствор ' + ratio + ': ' + cem + ' кг цемента';
    }
    showResult('geo-result', html, 'Геометрия', 'Геометрия', summary);
  }

  function showResult(containerId, html, type, title, summary) {
    const container = document.getElementById(containerId);
    if (container) {
      container.innerHTML = html;
      saveToHistory(type, title, summary);
    }
  }

  // Инициализация
  document.addEventListener('DOMContentLoaded', () => {
    const clearBtn = document.getElementById('clearHistoryBtn');
    if (clearBtn) {
      clearBtn.addEventListener('click', () => {
        const history = JSON.parse(localStorage.getItem('stroy_history') || '[]');
        if (history.length === 0) { showToast('История уже пуста'); return; }
        openModal('Очистить историю?', 'Все сохранённые расчёты будут удалены.', () => {
          try { localStorage.removeItem('stroy_history'); } catch (e) {}
          renderHistory();
          showToast('История очищена');
        });
      });
    }
    loadCart();
    loadCustomMaterials();
    updateCartCount();
  });
</script>

</body>
</html>
